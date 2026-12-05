---
title: "Exploiting vulnerabilities in Johnson & Johnson web apps"
description: "Real-world vulnerability disclosure: J&J campus recruiting app exposed student data via hardcoded API key; internal audit system had admin takeover via IDOR"
source: "[[raw/articles/eaton-works-jnj-webapp-vulnerabilities]]"
sources:
  - raw/articles/eaton-works-jnj-webapp-vulnerabilities
type: entity
tags: [security, web-security, vulnerability, penetration-testing, enterprise, idor, authentication-bypass]
provenance_state: inferred
created: 2026-06-26
updated: 2026-12-04
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Exploiting vulnerabilities in Johnson & Johnson web apps

## 摘要

Eaton Works 安全研究员公开披露了强生（Johnson & Johnson）两个 Web 应用中的真实漏洞。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md] 第一个是校园招聘系统，因后端使用硬编码 API 密钥而非 MSAL token 验证，导致近 1000 名学生信息泄露；第二个是内部审计跟踪管理系统（ATMS），被 20 家关联公司使用，通过 IDOR（不安全的直接对象引用）实现管理员接管。两个漏洞均于 2025 年 10 月报告给强生，但修复进展缓慢，直到 2026 年 6 月文章发布时仍在协调中。

## 核心要点

### 漏洞一：校园招聘系统 — MSAL 认证绕过

强生的校园招聘网站使用 Microsoft Authentication Library (MSAL) 进行前端认证，但 **后端从未验证 MSAL token**。后端 AWS API 实际使用硬编码 API 密钥进行身份验证。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md]

**攻击路径**：
1. 修改前端 MSAL 代码，使其始终返回「已登录」状态
2. 直接访问招聘人员路由和后端 API
3. 后端使用硬编码密钥验证，完全忽略 MSAL token
4. 获取所有学生信息、面试评分和招聘人员笔记

**根本原因**：前端唯一认证（frontend-only authentication）— 后端不验证 token 有效性，静态 API 密钥无法区分用户身份。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md]


### 漏洞二：内部审计系统 — IDOR 管理员接管

ATMS（Audit Tracking Management System）是强生及 20 家关联公司（包括 LifeScan、Ethicon、Janssen、Abiomed 等）使用的内部审计管理 Web 应用。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md]

**攻击路径**：
1. 访问网站时立即重定向到 Microsoft SSO 登录页，但 ReactJS 应用已下载，暴露所有 API 端点
2. 调用 `getAllUsers` API，无需认证即返回 13,600 名强生员工数据 — 这证明所有 API 均无认证保护
3. 从帮助页面获取系统管理员的用户名和 WWID
4. 通过 MSAL 代码 patch 停止登录重定向，在 localStorage 中硬编码管理员凭据
5. 调用会话创建 API（GET 请求）获取有效 session GUID
6. 完成管理员接管，可切换 20 家公司的审计数据

**额外发现**：系统使用了幼稚的客户端加密方案来混淆某些秘密值，但这种安全性仅是表面文章。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md]


## 深度分析

### 前端委托认证：一个被低估的系统性反模式

原始文章里最有教学价值的判断是作者那句轻描淡写的方法论：只需「把 MSAL 黑进始终认为有人已登录」，就能快速探明后端是否真的在验证 token。这个客户端技巧之所以屡试不爽，正是因为 MSAL 在这类应用里的真实职责只有 UI 层的渲染控制——决定导航菜单显隐、把未登录用户重定向到 Microsoft SSO 登录页——而不承担任何后端安全义务。校园招聘系统的 /recruiter 路由在跳转登录墙之前，就已经把整套 React 代码连同招聘人员路由表发给了浏览器：攻击者看到登录页的同时，也拿到了完整的 API 地图。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:26-32]

后端的真实认证形态则更为糟糕：MSAL token「实际上没有在任何地方被使用」，对 AWS API 的身份验证靠的是一个硬编码 API 密钥。静态密钥在身份语义上等价于「知道这个秘密的人」而非「哪个具体用户」——它无法区分学生、招聘人员与任意互联网访客，任何人只要拿到（或从打包产物里提取出）这个密钥，就是系统的「合法调用方」。近 1000 名学生的个人信息、面试评分与招聘人员内部笔记随之暴露。这不是 MSAL 集成出错，而是集成方式本身就错了：把「前端装了认证库」误当成「系统完成了认证」。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:35-44]

值得记录的是正确姿势的实证：披露时校园招聘站点已把 API 密钥认证替换为 Bearer token（MSAL）认证，这意味着后端终于开始独立回答「请求方是谁、凭证是否有效、权限范围多大」这三个只有服务端才能回答的问题。前端库的登录状态只应被视为渲染提示；认证决策的每一环——验签、有效期、受众、身份提取、权限判定——都必须落在服务端代码里。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:44-46]

```
[反模式：认证即前端]
浏览器 → MSAL 登录态检查 → UI 显隐控制
浏览器 → API + 硬编码 API key → 后端（无身份归属、无验证、无审计线索）

[正确模式：认证即服务端]
浏览器 → MSAL 登录态检查 → UI 显隐控制（仅为体验层）
浏览器 → API + Bearer token → 网关/后端逐请求验证
         （签名、有效期、受众、用户身份、权限范围 → 通过后才进入业务逻辑）
```

### IDOR 的企业级升级链：从信息泄露到管理员接管

IDOR 在 OWASP 榜单上长年居高不下，ATMS 案例则把它在企业内部系统中的「标准升级路径」完整演示了一遍。第一步是信息泄露：作者在登录重定向发生前就拿到了已下载的 ReactJS 应用与其中的 API 清单，随手访问 getAllUsers 端点即返回 13,600 名强生员工的数据。这个端点的意义远超数据本身——它证明所有 API 都没有认证保护，剩下的工作「只是改客户端代码」。内部系统的攻击面评估由此多了一条铁律：登录墙之后的 API 清单对未登录访问者未必是秘密。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:74-82]

第二步是权限提升。要伪造一个可信身份，需要真实员工的用户名与 WWID，且最好是高权限者。讽刺的是，系统的帮助页面直接公开了系统管理员的资料；把这个名字放进 getAllUsers 的返回结果里交叉检索，伪造所需的全部字段就凑齐了。随后的 patch 只是阻止登录重定向、把硬编码的管理员凭据写进 localStorage，让应用「以为」一次正常登录刚刚发生。身份验证在这里退化成了「客户端声明的两个字段匹配数据库记录」，而这两个字段本身就可以从公开页面和同一个无认证端点里捡到。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:85-91]

第三步是横向移动。以管理员身份进入后，界面下拉框即可在 20 家关联公司（LifeScan、Ethicon、Janssen、Abiomed 等）的审计数据之间自由切换，没有服务端租户隔离阻止这种跨公司访问；管理员菜单进一步放大了可触碰的数据范围。一个设计上服务「整个强生体系审计合规」的系统，其自身却从未被审计——作者点破了这层讽刺：如果发布的代码里会出现幼稚的客户端加密混淆，说明它大概率没走过自己管辖的那种安全评审。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:106-114]

### 信任边界错位：token、session 与客户端状态都放在了墙外

ATMS 的会话机制暴露了第二类结构性问题：信任边界被画在了客户端状态上，而不是服务端验证上。前端认证代码把 MSAL 登录后的若干值写进 localStorage，且「看不到任何使用 Bearer token 的迹象」——也就是说，服务端判断「你是谁」的依据，是浏览器自己声明并持久化的那几个字段。攻击者因此不需要攻破任何密码学，只需要往 localStorage 写入预期格式的内容，就完成了身份注入。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:82-91]

会话创建同样形同虚设：所谓「登录」不过是向一个 API 发 GET 请求换取一个 session GUID，再用时间戳计算过期时间。这个端点本身没有认证，任何人访问都能拿到有效会话 ID；作者手填一个有效时间戳、刷新页面，就直接进入了系统。会话有效期被实现为「客户端声称的时间戳与服务器时间的比对」，会话身份被实现为「客户端声称的 GUID」——两个本应由服务端签发并校验的凭证，全部退化成了可自由取用的流水号。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:94-103]

系统甚至用一套「相当愚蠢的客户端加密方案」来混淆部分秘密值。这是典型的安全剧场：加密发生在攻击者完全可控的运行环境里，密钥与密文同处一端，混淆只能挡住最浅层的静态检查，挡不住任何动态分析。这类装饰性防护的危害在于制造虚假安全感——开发者以为「值被加密了」就等于「秘密被保护了」，从而跳过了本应部署的服务端访问控制。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:114]

### 为什么非核心业务系统总是认证最弱的一环

两个受害系统有高度相似的组织学特征：都远离公司的核心产品线，都为短期业务目标快速搭建，都把「企业边界内的 Microsoft SSO」当成了安全模型本身。校园招聘系统的业务语境是招聘季的活动管理——学生拿活动 key 提交信息、招聘人员现场评分——在需求评审里，「安全」很容易被压缩成「接上 MSAL、加个登录页」。作者只需修改前端代码让 MSAL 永远返回「已登录」，招聘人员路由即刻全部可达；这类探针在成熟的安全开发生命周期里本应是上线前的标准动作，却在两个真实上线的系统里都一击即中。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:20-38]

ATMS 的处境更值得警惕：它管理的恰恰是审计与合规材料——强生体系里监管压力最重的数据类别之一——但它的访问控制模型却假设「能被重定向到 SSO 的访问都会被拦下」，而重定向发生前，ReactJS 应用与 API 清单早已完整落入访问者手中。作者从远在俄罗斯的网络环境直接进入了塞满机密会议纪要与转录文本的系统，只是出于保密义务选择不公开具体内容。这印证了一个反复出现的规律：数据敏感度最高的内部工具，往往因为「反正在内网」「反正有 SSO」的假设跳过了最基本的后端验证，安全投入与数据价值严重倒挂。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:74-82]^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:112]

### 披露时间线的启示：漏洞响应能力是会退化的组织能力

作者明确对比了两次报告体验：2024 年报告强生移动端漏洞时得到「stellar — immediate action」的评价，而 2025 年 10 月报告的这两个漏洞，直到 2026 年 6 月文章发布时仍在协调之中，历时八个月。同一家公司、同一类漏洞、同一个报告渠道，响应质量出现断崖式差异，说明漏洞响应不是静态的组织属性，而是会随安全团队扩张、内部优先级冲突、流程层级增加而退化的能力——「有大厂 VRP」本身并不构成修复进度的保证。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:116-120]

这条时间线对披露策略也有实操含义：当厂商修复周期以季度计时，披露决策就必须把「漏洞在野存在八个月」计入影响评估。值得注意的是两个漏洞的修复进度并不对称——校园招聘系统在披露时已完成 API 密钥到 Bearer token 的替换，而数据敏感度更高的 ATMS 却没有公开的修复确认。响应资源的分配同样可能被组织惯性扭曲：面向公众的系统有品牌压力驱动修复，内部系统缺少这种外部可见性，反而成为漏洞滞留区。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:44-46]

### 后端验证的工程落点：把「每个请求都验证」写成可测试的代码

这个案例最有价值的部分，是把抽象原则映射成了一份可执行的检查清单。第一层是逐请求服务端鉴权：修复方向原文已经给出——用绑定用户身份的 Bearer token 取代静态 API key，并在 API 网关或服务端代码里验证签名、有效期与受众声明。落到实现上，每个业务处理入口先解析并验证 token，再从验证结果（而非请求参数或 localStorage）中提取用户身份；身份永远来自服务端验证过的凭证，绝不接受客户端自报的 username、WWID 这类可伪造字段——ATMS 的管理员接管正是靠自报身份字段完成的。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:85-103]

第二层是对象级所有权检查：IDOR 的根治手段不是隐藏端点，而是在每个返回对象的查询里显式加入「当前用户是否有权访问该对象」的判定。getAllUsers 这类批量端点则要有角色门槛——员工名册本身就应该只对具备人事权限的角色可见，而不是对整个互联网开放。把这两类检查收敛为统一的中间件或数据访问层约定，比在每个 handler 里手工判断更不容易漏。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:77-80]

第三层是租户隔离测试：当 20 家公司共享一套审计系统时，服务端必须在数据访问层强制 tenant_id 过滤，并用自动化测试持续验证「A 公司的合法会话拿不到 B 公司的数据」。这类测试完全可以照作者的攻击手法自动化——用低权限租户的会话去请求高权限租户的对象，断言返回 403/404 而非数据；Burp Autorize 类插件接入 CI 后即成为回归防线。多租户系统省掉这一层，等于把任何一次认证绕过直接放大成全量跨公司数据泄露。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:48-72]

第四层是把「客户端代码是公开代码」当作设计公理：在这两个案例的完整攻击链里，前端混淆、客户端加密、路由隐藏没有提供过任何一分钟的实质阻滞。安全设计的正确提问方式因此变成——「假设攻击者已完整阅读全部前端代码、并能任意修改客户端状态与 localStorage，我的后端还剩下哪些防线？」如果答案是「没有」，那么无论集成了多标准的认证库，系统在互联网上的实际暴露程度都与没有认证相同。^[raw/articles/eaton-works-jnj-webapp-vulnerabilities.md:26-38]

## 安全工程启示

1. **前端认证 ≠ 认证**：MSAL 检查仅影响 UI 渲染，后端必须独立验证 token 的有效性、过期时间和权限范围
2. **硬编码 API 密钥 = 无认证**：静态密钥无法区分用户身份，应使用短期 token（如 OAuth2 Bearer token）并绑定用户上下文
3. **IDOR 仍是 #1 Web 漏洞**：在 2026 年的企业应用中仍然频发，说明安全开发生命周期（SDL）的执行力度不足
4. **多租户隔离必须在服务端强制执行**：20 家公司共享系统而无租户隔离，意味着任何一次认证绕过都是全量数据泄露
5. **客户端代码是公开代码**：React/JS 应用的所有代码均可被逆向工程，任何依赖客户端逻辑的安全机制都不可信
6. **安全审计应覆盖第三方依赖**：使用 MSAL 不等于安全，需要验证集成方式是否正确

## 实践启示

对于企业 Web 应用开发者：
- 在 API 网关层统一实施 token 验证，不依赖各服务自行验证
- 使用 零信任架构 原则，每个 API 调用都必须携带并验证认证凭证
- 实施自动化 IDOR 检测（如 Burp Suite 的 Autorize 插件）作为 CI/CD 流水线的一部分
- 对涉及多租户的系统，必须在数据库查询层强制 tenant_id 过滤

## 相关实体

- [[entities/how-harnesses-and-post-training-close-the-open-weight-bug-finding-gap-20260606|Harness and post-training closing open-weight bug-finding gap]]
- Zero Trust Architecture

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

