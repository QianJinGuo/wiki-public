---
title: "Your AI Agents Are Already Inside the Perimeter. Do You Know What They're Doing?"
type: entity
tags: [agent, security, identity-management, iam, zero-trust, orchid-security, gartner, guardian-agents, identity-dark-matter]
created: 2026-05-21
updated: 2026-12-07
review_value: 8
review_confidence: 8
provenance_state: extracted
sources: [raw/articles/ai-agents-inside-perimeter-hackernews]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Your AI Agents Are Already Inside the Perimeter. Do You Know What They're Doing?

## 背景：AI 代理部署速度超过治理成熟度

Gartner 在其首份 **Market Guide for Guardian Agents** 中指出："企业 AI 代理的采用正在加速，超过了治理策略控制的成熟度。"  这一判断与 Orchid Security 的市场观察一致——企业正在快速部署 AI 代理，但相应的安全管理框架仍处于早期阶段。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

Gartner 将 **Guardian Agents** 定义为：负责"管理 AI 代理身份/访问并以零信任策略进行治理"的供应商类别。 这是 Gartner 首次将该领域正式纳入研究体系，标志着 AI 代理安全已成为企业安全的独立赛道。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

## 核心问题：身份黑暗物质（Identity Dark Matter）

传统 IAM 系统设计时假设身份主体是人类用户——登录、执行操作、登出。而 AI 代理的运作模式截然不同： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- **持续运行**：AI 代理不"登录-登出"，而是长期驻留持续执行任务
- **跨应用跨越**：单一代理可同时操作多个系统，权限获取具有机会主义特征
- **机器速度**：活动以自动化节奏生成，传统监控无法匹配
- **分布式身份**：身份和控制在应用内部本地化，而非集中于 IAM 目录

这些特性导致 **"身份黑暗物质"** 现象——一种在传统 IAM 平台雷达下隐形运作的无管理层身份活动层。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**关键数据点**：Orchid Security 分析显示，约**一半**的企业身份活动已发生在集中式 IAM 可见性之外。 原因在于：虽然许多身份存在于集中式目录中，控制也在集中式 IAM 工具中可用，但同等数量的身份和控制实际上驻留在应用本身。这是 IAM 的核心悖论——**如何管理你甚至看不到的东西？** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 身份黑暗物质的技术根因

传统身份工具在**登录事件处停止**——它们不观察认证后在应用内部发生的事情。 这形成了结构性差距： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

1. **本地认证**：应用自行处理用户认证，凭证验证在应用层完成 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
2. **嵌入式服务账户**：服务账户密码和 API 令牌硬编码于应用配置 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
3. **影子身份**：AI 代理被授予新身份，但这些身份从未在中央 IAM 注册 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
4. **横向活动盲区**：代理在应用间的行为无法被传统 SIEM 或 IAM 系统追踪 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

## 企业身份团队现在在问的三个关键问题

Orchid Security 的 **Ask Orchid** 平台通过在应用内部（二进制和配置层）应用身份可观测性来回答自然语言查询。 以下是三个典型场景： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 问题1：我们的环境中有哪些 AI 代理在运行？

这是大多数企业尚无法回答——却可能是最重要的问题。AI 代理正在各业务单元、SaaS 平台、API 集成和内部开发团队中涌现，但许多组织缺乏对其运营的集中清单，更不用说对其行为、数据访问或所用身份的可见性。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**Ask Orchid** 的响应包括：自动发现 AI 代理及其可能目的和风险画像；识别确认未使用 AI 代理的区域以获得完整图景；以及建立适当监督的推荐操作。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

对于治理、风险和合规（GRC）负责人而言，这项能力代表了**管理 AI 采用**与**被 AI 采用所管理**之间的区别。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 问题2：我们现在对 NIST 身份要求的合规性如何？

对于企业 CISO 而言，监管合规是双重义务——既是法律要求也是安全基线。但随着应用资产不断演化，在任何给定时刻了解 NIST 合规的实际状态历来需要第三方外部审计。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

Ask Orchid 可直接在应用内部检查身份控制在**二进制级别**的实际实现方式，并与 NIST CSF 要求（涵盖 1.1 和更新的 2.0 版本）进行对比。输出包括： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- 哪些控制已正确实施及差距所在
- **应用级别详情**，而非平台或工具级别的汇总
- 带可操作下一步的优先修复路线图 

这使得 CISO 可以在**审计前**评估和解决合规态势，而非等到审计后才发现漏洞。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 问题3：我们是否有应立即轮换的静态凭证？

静态凭证是身份安全中最古老且最持久的问题之一。服务账户、API 访问、机到机令牌、"break glass" 凭证——它们在各企业积累，通常因合法原因发放然后被遗忘。若不管理，它们既成为攻击者最高价值目标，也是 AI 代理利用身份黑暗物质的最常见立足点。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

Ask Orchid 可检查跨每个应用（云、本地及本地账户）的凭证，提供：整个环境的静态凭证完整清单；它们的位置及需要轮换的原因；以及风险分级优先级，识别哪些凭证构成最紧迫的暴露。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

## Orchid Security 的解决路径

Orchid Security 通过**二进制分析和动态插桩**直接在应用内部检查原生认证和授权逻辑——无需 API、源代码更改或冗长集成。这使其能够看到传统 IAM 可见性之外的那一半企业身份活动，包括跨整个资产的每个 AI 代理。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

Gartner 在其首份 **Market Guide for Guardian Agents** 中将 Orchid Security 列为代表厂商，描述为"以零信任策略和治理管理 AI 代理身份/访问"的供应商。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 技术方法：全谱身份权威（Full-Spectrum Identity Authority）

Orchid 将其方法论称为**全谱身份权威**，涵盖从可观测性到编排的完整链条： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- **二进制层面检查**：在编译后的应用二进制中直接分析身份逻辑
- **动态插桩**：运行时监控实际的身份验证和授权行为
- **无需集成**：不依赖 API 或源代码修改，直接对接运行中的应用

这使得 Orchid 能够发现： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
1. 应用内嵌的本地账户（传统 IAM 看不到） ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
2. 未注册的 AI 代理身份 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
3. 硬编码的服务账户凭证 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
4. 跨越多个应用的横向权限路径 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

### 安全 AI 代理采用的五项原则

Orchid 的方法论建立在五个核心原则之上： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

| 原则 | 描述 | 企业价值 |
|------|------|----------|
| **Human-to-Agent Attribution** | 每个 AI 代理操作都链接到负责任的人类所有者 | 确保对机器驱动活动的问责，便于审计追溯 |
| **Comprehensive Activity Audit** | 完整链记录：Agent → Tool/API → Action → Target | 支持合规报告和事件响应 |
| **Dynamic, Context-Aware Guardrails** | 访问决策基于实时上下文、目标资源敏感性和人类所有者授权 | 取代静态粗粒度权限，实现精细化控制 |
| **Least Privilege** | JIT 提升取代 AI 代理和机器身份上持久的"god-mode"访问 | 减少攻击面，防止权限滥用 |
| **Automated Remediation** | 风险行为触发自动响应，包括凭证轮换和会话终止 | 消除响应延迟，实现零信任闭环 |



## 深度问题：身份黑暗物质正在加速

上述三个场景并非边缘案例。它们代表当今企业安全团队面临的核心挑战：身份资产已增长至远超传统 IAM 平台设计可见范围。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

根本困难在于差距的**结构性性质**。这不仅仅是在现有 IAM 平台上添加更多连接器的问题——大多数身份工具的设计假设在登录事件处停止，不观察认证后在应用内部发生的事情。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**扩展中的风险**： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- AI 代理正以匹配或超过 AI 本身采用的速度扩展身份黑暗物质
- 每个新部署的 AI 代理都可能引入新的未管理身份
- 攻击者正在利用这些无管理身份作为持久化立足点

**解决路径认知转变**： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- 从"扩展 IAM 平台"转向"在应用内部署身份可观测性"
- 从"集中式身份控制"转向"分布式身份治理"
- 从"定期审计"转向"持续实时评估"

## Gartner Market Guide for Guardian Agents 背景

这是 Gartner 首份针对 AI 代理身份管理的 Market Guide，反映了该领域的成熟度已达到独立研究阶段。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**Gartner 对 Guardian Agents 的定义核心要素**： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
1. 管理 AI 代理的身份生命周期 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
2. 实施零信任策略 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
3. 提供 AI 代理特定的风险治理框架 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

该报告由 Orchid Security 资助免费发布，属于厂商赞助研究，但 Gartner 明确声明"出版物反映 Gartner 研究机构的观点，不应被解释为事实陈述"。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

## 深度分析

本文最值得深挖的不是 Orchid Security 的产品叙事，而是它精确刻画的一个正在成型的结构性断层：**企业身份权威的物理位置（集中式 IAM 平台）与身份活动的实际发生位置（应用内部）已经分离，且分离速度随 AI 代理的普及而加快**。理解这个断层，比评估任何单一厂商的方案更重要。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:49-52]

### 架构错位：为什么"再多加几个连接器"无法收敛问题

传统 IAM 的设计契约建立在两个如今已失效的假设之上。其一，身份主体是人类用户，行为模式是"登录—操作—登出"，认证事件因此成为最有价值的观测点；其二，身份控制可以集中于中央平台，应用只是被动的消费方。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:51]

AI 代理同时击穿了这两个假设：它们持续运行而不登出、以机器速度生成活动、在多应用之间机会主义地获取权限。更关键的是，约一半的企业身份活动（身份与控制）实际驻留在应用本身——本地认证逻辑、硬编码的服务账户、从未在中央目录注册的代理身份——而不在集中式 IAM 的管辖范围内。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:52]

这就是"身份黑暗物质"一词的技术含义：它不是修辞，而是对可见性边界的字面描述。文章点出了要害——**大多数身份工具在登录事件处停止观测，不观察认证之后应用内部发生了什么**。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:80] 这解释了为什么给现有 IAM 平台增加更多连接器无法收敛问题：连接器扩展的是"平台能看到的端点数量"，而盲区位于端点内部的认证与授权逻辑。差距是**结构性的**（架构分层错位），不是**覆盖性的**（接入数量不足）——前者无法靠后者的手段解决。

由此可推出一个反直觉结论：黑暗物质的膨胀不是可线性追平的欠账。每个新部署的代理都可能引入新的未注册身份与未记录的横向权限路径，其扩张速度"匹配甚至在许多情况下超过 AI 采用本身的速度"，治理欠账以复利累积，晚动手的代价逐季上升。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:79]

### 非人类身份治理：从"认证边界"到"行为边界"的范式转换

文章最有操作价值的部分，是它为非人类身份治理给出了可落地的三层锚点，恰好对应文章列出的五项原则中的前三项： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:85-89]

1. **归属层（Human-to-Agent Attribution）**：每个代理操作链接到负责任的人类所有者。这是整个体系的问责地基——没有归属链，任何审计结论与合规陈述都缺少主语，事件响应无从定责。
2. **行为层（Comprehensive Activity Audit）**：完整记录 Agent → Tool/API → Action → Target 链路，使合规报告与事件响应在机器速度下仍拥有可追溯的证据链。
3. **授权层（Dynamic Guardrails + Least Privilege）**：访问决策以实时上下文、目标资源敏感度和人类所有者权限为输入做连续评估，用 JIT 提升取代持久"god-mode"访问，风险行为直接触发凭证轮换与会话终止。

这一三层结构与零信任的"持续验证"原则同构，但验证对象从人类会话换成了非人类身份。一个值得注意的细节是 Orchid 的覆盖声明明确写为"every identity, human and non-human"——非人类身份在这里不是 IAM 的边缘分支，而是与人类身份平级的治理对象。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:83] 对照"三个问题"的问法也能看到同一转换：企业问的不再是"谁能登录"，而是"此刻正在发生什么"——哪些代理在运行、合规状态当前如何、哪些静态凭证需立即轮换。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:55] 三个问题中最应优先处置的是静态凭证：它们既是攻击者的高价值目标，也是代理利用身份黑暗物质的最常见立足点，且其清理收益（缩小可被代理继承的持久权限）对整个治理体系有杠杆效应。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:72]

### Guardian Agents 市场成型的信号与解读时的立场折扣

Gartner 首份 Guardian Agents Market Guide 的行业信号在于：AI 代理身份治理被认证为独立供应商类别——意味着它是可采购、可比较、可进入厂商路线图的真实市场需求，而非 IAM 厂商的宣传话术。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:49] 对企业身份团队而言，这提供了采购评估的共同语言：管理代理身份生命周期、实施零信任策略、提供代理特定的风险治理框架。

但引用该报告时需要打一个明确的立场折扣：报告由 Orchid Security 资助免费发布，Orchid 本身是其中的代表厂商（Representative Vendor），而这篇文章即是厂商供稿的营销内容。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:83] Gartner 的免责声明——"出版物反映 Gartner 研究机构的观点，不应被解释为事实陈述"——在此语境下不是套话，而是解读边界。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:94]

更稳健的读法是把文中信息拆成两类：一类是可独立对照的结构性事实（约半数身份活动在中央 IAM 可见性之外、身份工具止步于登录事件、代理部署快于治理成熟度），无论谁资助研究，这些观测都与普遍的行业经验一致；另一类是方案性叙事（二进制分析与动态插桩可无 API 接入运行中的应用、合规检查可下探到二进制级别），这类主张应作为候选技术路线进入自有环境的 POC 验证，而非当作已被证明的能力。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:82] 文章结尾"无需等待一次泄露事件让它们显形"的表述，恰好给出了 Guardian Agents 采购的验收标准：任何方案都应能在不发生安全事件的前提下回答"现在有什么代理、什么凭证、什么差距"。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:92]

## 实践启示

基于本文分析，企业在应对 AI 代理带来的身份安全管理挑战时，应关注以下五个实践方向： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**1. 建立 AI 代理资产清单是首要任务** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
大多数企业无法回答"我们环境中运行着哪些 AI 代理"这一基本问题。在考虑复杂的技术解决方案之前，组织需要首先获得对其 AI 代理资产的完整可见性。这包括业务单元部署的代理、SaaS 平台内置的代理、API 集成的代理以及内部开发团队构建的代理。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**2. 将身份可观测性部署到应用内部** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
传统的"在 IAM 平台上添加更多连接器"的思路已被证明不足以覆盖应用内部的本地身份活动。企业需要采用能够在应用层面（二进制和配置层）直接检查身份实现的工具，而非依赖集中式 IAM 平台的间接视图。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**3. 优先处理静态凭证风险** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
静态凭证是 AI 代理利用身份黑暗物质的最常见立足点。企业应立即着手：建立跨云、本地和本地账户的静态凭证完整清单；根据风险优先级制定轮换计划；实施 JUST-IN-TIME 提升机制，减少持久的高权限访问。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**4. 以 NIST CSF 2.0 为基准进行持续合规评估** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
监管合规不应依赖年度外部审计，而应通过自动化工具实现持续评估。企业应采用能够在应用二进制级别检查身份控制实际实现情况的解决方案，并将结果与 NIST CSF 2.0 要求进行实时对比。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**5. 建立人类到 AI 代理的归属链路** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
每个 AI 代理操作都应链接到负责任的人类所有者。这不仅是审计追溯的要求，也是确保对机器驱动活动问责的关键机制。在 AI 代理自主性日益增强的背景下，这一点至关重要。 ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

**6. 为非人类身份建立"归属—行为—授权"三层治理链路** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:85-89]
参照代理安全五原则中最可落地的三条：为每个代理指定人类所有者（Human-to-Agent Attribution）、记录 Agent → Tool/API → Action → Target 的完整操作链、以 JIT 提升取代持久高权限访问。三层齐备之后，机器速度下的代理活动才具备可审计性与可定责性。

**7. 引用 Gartner Guardian Agents 研究时标注资助方与立场** ^[raw/articles/ai-agents-inside-perimeter-hackernews.md:94]
该 Market Guide 由 Orchid Security 资助发布且 Orchid 为代表厂商，引用其结论（如"代理采用快于治理成熟度"）时应区分可独立验证的结构性事实与厂商方案叙事，采购决策以自有环境 POC 的验证结果为准。

**Orchid Security 的五项原则作为实施框架**： ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]

- **Human-to-Agent Attribution**：建立人类责任归属
- **Comprehensive Activity Audit**：完整操作链记录
- **Dynamic, Context-Aware Guardrails**：动态上下文感知防护栏
- **Least Privilege**：最小权限原则
- **Automated Remediation**：自动化修复能力

## 相关实体

- [[entities/1-million-exposed-ai-services-hackernews|We Scanned 1 Million Exposed AI Services]] — 同一来源的后续大规模 AI 安全扫描报道
- [[entities/thehackernews-com-the-new-phishing-click-how-oauth|新型 OAuth 网络钓鱼]] — 身份黑暗物质与钓鱼攻击的关联
- [[concepts/agent-security-architecture|AI 代理安全架构]] — AI 代理治理的安全架构原则
- [[concepts/agent-security-threat-models|AI 代理安全威胁模型]] — 相关的威胁建模概念
- [[moc/security-privacy-landscape|MOC]]

→ [[raw/articles/ai-agents-inside-perimeter-hackernews|原文存档]] ^[raw/articles/ai-agents-inside-perimeter-hackernews.md]
