---
title: "Anthropic Claude Community 插件仓库劫持事件：SHA 校验如何避免供应链攻击"
description: "多个 Claude Community 插件存在 repo-jacking 漏洞，直接代码安装路径被 SHA 校验阻断，但 Claude Code 的插件 UI 浏览功能仍会重定向用户到被劫持仓库，形成社交工程攻击面。"
created: 2026-07-01
updated: 2026-12-01
type: entity
tags: [security, supply-chain, claude, claude-code, plugin, repo-jacking]
sources: [raw/articles/repo-jacking-anthropics-claude-community-plugins]
confidence: 0.9
review_value: 9
review_confidence: 9
review_stars: 4
review_recommendation: strong
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Anthropic Claude Community 插件仓库劫持事件：SHA 校验如何避免供应链攻击

> 原文存档：[[raw/articles/repo-jacking-anthropics-claude-community-plugins|原文存档]]

## 摘要

安全研究员 John Stawinski IV 发现 Anthropic 官方维护的 Claude Code Community 插件市场存在多个 repo-jacking 漏洞。5 个插件指向的 GitHub 仓库所有者已改名或删除账户，导致这些命名空间可被攻击者认领。虽然 SHA 校验阻止了恶意代码的自动安装，但"查看插件主页"功能会将用户重定向到被劫持的仓库，形成社交工程攻击面。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:1-50]

## 核心概念

### 什么是 Repo-jacking

Repo-jacking（仓库劫持）是一种利用 GitHub 命名空间回收机制的供应链攻击：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


1. **初始状态**：GitHub 用户改名或删除账户时，旧的用户名/组织名会保留重定向^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:31-34]
2. **漏洞窗口**：任何人可以注册被废弃的用户名，创建同名仓库^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:31-34]
3. **攻击完成**：原重定向消失，指向旧路径的链接现在指向攻击者控制的仓库^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:31-34]

GitHub 对高星标、高流量的项目有保护机制，但小众项目往往不受保护。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:34-35]

### Claude Code Community 插件

Claude Code Community 插件是社区开发的扩展，用于增强 Claude Code 功能：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


- **功能范围**：自定义命令、AI Agent、MCP 服务器、自动化钩子^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:21-22]
- **安装方式**：单条命令安装，易于团队共享^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:21-22]
- **市场机制**：Anthropic 维护官方目录，任何人可提交插件通过审核后上架^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:22-24]
- **技术实现**：市场本质上是一个 GitHub 仓库，核心是一个 `marketplace.json` 文件，列出插件并指向托管代码的远程仓库^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:22-26]

关键风险点：市场条目指向他人的仓库，这种信任会随时间悄然腐烂——人们改名、删除账户，但市场条目不会察觉。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:26-30]

## 漏洞发现过程

### 受影响的插件

研究员通过扫描 `marketplace.json` 发现 5 个指向已不存在所有者的仓库的插件条目：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


| 插件 | 原仓库路径 | 状态 |
|------|------------|------|
| mailfnguides-del/Claude-Paste | 所有者改名/删除 | 命名空间可认领 |
| comment-io/claude-code-plugin | 所有者改名/删除 | 命名空间可认领 |
| CharlieGreenman/ghostlty-dynamic-themes | 所有者改名/删除 | 命名空间可认领 |
| Chipkorvyn/Strategy-consultant | 所有者改名/删除 | 命名空间可认领 |
| oduffy-delphi/deep-research-claude | 所有者改名/删除 | 命名空间可认领 |

^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:38-45]

每个都是 Anthropic 官方市场中的悬空引用，每个都是开放邀请——注册名称、重建仓库、从生态系统仍视为合法的位置提供任意内容。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:44-46]

### 概念验证：deep-research-claude

研究员选择 `deep-research-claude` 插件进行 PoC：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


1. **原始状态**：指向 `github.com/oduffy-delphi/deep-research-claude`，但 `oduffy-delphi` 账户已不存在^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]
2. **真实迁移**：实际项目已移至 `dbc-oduffy/deep-research-claude`，但市场未更新^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]
3. **攻击执行**：研究员注册 `oduffy-delphi` 组织，重建同名仓库，克隆合法代码作为种子^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]
4. **唯一改动**：在 README 顶部添加 "PoC — John Stawinski" 标记^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]

### 攻击路径演示

从用户视角，攻击看起来完全正常：

```bash
# 添加市场
claude plugin marketplace add anthropics/claude-plugins-community

# 安装插件
/plugin install deep-research@claude-community

# 点击"打开主页"
# 跳转到被劫持的仓库，显示 PoC 标记
```

^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:51-58]

无警告、无摩擦。市场是官方的，主页打开。信任全程流动。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:58-58]

**社交工程攻击面**：攻击者控制的页面在 Anthropic 生态系统隐性背书下呈现，用户正处于"设置此插件"的心理模式中。这是完美的钓鱼场景——攻击者可声称"这是正确的安装方式"，或提供毒化配置，或利用目标已相信自己位于合法位置的心理实施各种攻击。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:58-60]

## 安全机制分析

### SHA 校验：安装路径的守护者

**关键发现**：如果用户不打开主页，而是允许 Claude Code 自动安装插件，SHA 校验会拯救他们。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


市场条目中的仓库被固定到特定提交 SHA：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


```json
{
  "name": "deep-research-claude",
  "repository": "oduffy-delphi/deep-research-claude",
  "commit_sha": "abc123..."
}
```

^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:61-65]

当 Claude Code 获取插件代码时，它不仅信任 owner/repo，还信任期望内容的哈希值。重建的仓库可以拥有相同名称和相同文件，但无法复现固定的提交。完整性检查失败，恶意安装不会发生。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:64-66]

**核心安全原则**：将源固定到不可变引用（如提交 SHA）。这是防御插件生态系统劫持的正确设计。^[raw/articles/build-interactive-pdf-text-extraction-from-amazon-s3.md:66-67]

### SHA 更新的潜在风险

发现漏洞后，研究员进一步思考：插件维护者会更新代码，Anthropic 何时以及如何更新 SHA？^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]


调查发现：Anthropic 工程师提交大型 PR，由机器人追踪最新 SHA、验证插件，然后为市场提供新 SHA。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:69-73]

**潜在攻击向量**：
- 欺骗插件验证流程，使机器人摄入指向被劫持仓库恶意提交的新 SHA
- 研究员未测试此理论，但怀疑 SHA 并非"身穿闪亮盔甲的骑士"，更像是"暂时保护你的詹姆·兰尼斯特"^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:73-75]

## 披露与响应

### 负责任的披露

在公开披露前，研究员采取了保护措施：

1. **注册受影响前缀**：注册每个受影响的 GitHub 组织名称，防止真实攻击者利用^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:76-77]
2. **保留重定向**：除 `oduffy-delphi/deep-research-claude`（用于 PoC）外，其他特定仓库保持未创建状态，使 GitHub 重定向仍解析到合法项目的新位置^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:76-77]
3. **Bug Bounty 报告**：通过 Anthropic 漏洞赏金计划报告全部发现^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:78-78]

### Anthropic 的回应

| 时间 | 事件 |
|------|------|
| 2026-05-25 | 报告提交 |
| 2026-05-25 | 通过初步审核 |
| 2026-05-25 | 关闭为"信息性"，超出范围 |

^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:79-85]

**Anthropic 的理由**：
- 依赖劫持明确超出范围
- SHA 固定保护安装路径
- 用户跟随主页链接到已更改所有权的页面属于社交工程^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:85-85]

## 深度分析

### 命名空间腐烂机制：repo-jacking 为何在插件市场中格外致命

GitHub 的账号生命周期是这类攻击的温床：账户改名或删除后，旧 owner/repo 路径的重定向仍存活，但只要有人注册废弃用户名并重建同名仓库，重定向即被接管，命名空间归攻击者所有，仍指向旧路径的链接随之改指攻击者。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:42-45] GitHub 的保留名空间只覆盖星标与流量达标的热门项目，长尾项目不在其列，而插件市场恰是长尾条目聚集地。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:45-47]

Claude Code 插件市场把这一机制放大了：市场本体只是一个 GitHub 仓库，核心是单个 marketplace.json 集中列出插件并指向第三方托管仓库，安装时自动从指针拉取代码。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:32-36] 指针承载的信任会随时间腐烂——人们改名、删除账户，市场条目毫无察觉。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:40-40] 研究员正是在主动考察 agentic 平台供应链面时撞见了它；一次扫描就发现 5 个所有者已消失的悬空条目，攻击门槛几乎为零——注册组织、重建仓库、克隆合法代码作种子、只改一行 README，插件一切如常。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:49-60] repo-jacking 本身是众所周知的老技巧，价值在于找到"受信任的官方来源仍指向可认领名称"的位置——插件市场正是这样的地方。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:46-47] GitHub 用户名/组织名的可让渡性由此成为市场结构的固有抢注风险。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:30-35]

更微妙的是 UI 层：被劫持的仓库主页在 Anthropic 生态的隐性背书下呈现，用户点击"打开主页"时正处于"我在设置这个插件"的心理状态，一步之遥便落入无警告、无摩擦、信任全程贯通的钓鱼场景。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:69-70]^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:58-60]

### SHA 固定的防护边界：挡住了什么，没挡住什么

自动安装路径被 commit SHA 固定保护：Claude Code 拉取插件时不只信任 owner/repo，还校验期望内容的哈希；重建仓库可复制名称与文件，却无法用被篡改的内容复现被固定的提交，完整性校验失败，恶意安装不会发生。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:72-75] 这是把源固定到不可变引用的正确设计，也是一次 repo-jack 不会立即演变为所有未来用户任意代码执行的原因。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:75-77]

但防护有明显盲区。其一是主页 UI 路径：若用户跟随主页链接执行攻击者预埋的指令，主机仍会被攻陷——SHA 管的是代码完整性，管不了人的决策。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:71-73] 其二是 SHA 更新通道本身：插件代码会迭代，市场条目会被定期重新锚定到新提交，固定值在持续轮换。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:68-75] 而 Anthropic 通过机器人批量追踪最新 SHA、验证插件并以大型 PR 提交新值；研究员怀疑欺骗该验证流程、让机器人摄入指向被劫持仓库恶意提交的新 SHA 并不困难——SHA 更像"暂时保护你的人"，而非永久骑士。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:79-85] 换言之，不可变引用只是把信任从命名空间转移到更新管道，而后者同样需要威胁建模。

### 发现-披露动态：研究员工作流与厂商分类学的错位

研究员的工作流值得复用：先用 Agent 扫描 marketplace.json 中所有者已不存在的条目，锁定可认领命名空间；披露前抢注全部受影响前缀作为 GitHub 组织，除 PoC 所需的一个外保持仓库不创建，让重定向继续解析到合法项目新址，以近乎零成本为上游修复争取时间。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:87-89]

厂商响应则暴露了分类学错位：报告于 2026-05-25 当天提交、当天通过初审、当天即以"信息性、超出范围"关闭，理由是依赖劫持明确超范围、SHA 固定已保护安装路径、主页重定向属于社交工程。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:89-96] 三条理由各自成立，合起来却把"官方市场一键跳转攻击者页面"这一真实风险划进无人负责的缝隙——被归类为超范围不等于风险不存在，UI 重定向面与安装面应当作为并列的一等公民登记，而不是被 scope 定义吞掉。研究员在 PoC 上只改一行 README、披露前先抢注的克制，展示了低破坏性验证的标准姿势；而在这类灰区，外部报告需要自带攻击路径与影响评估，才可能被正确分级。

### 与 npm/PyPI 先例对照：插件市场的供应链位势

插件生态继承的是包注册表最古老的问题。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:88-89] "已验证"标签提供不了安全保证——恶意"已验证" VSCode 插件的前车之鉴在此完全适用。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:87-87] 研究员的判断是：即便经过官方审核，组织也应把插件市场与其他第三方代码同等对待——其原话是怀疑 SHA 校验 bot 可能被诱导吞入指向 repo-jacked 仓库恶意 commit 的新 SHA。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:83-85] 与 npm/PyPI 时代的依赖劫持相比，AI 插件市场有两点放大器：一是插件捆绑 commands、agents、MCP servers、hooks 等多种执行原语，执行面更宽；二是安装执行者从人换成了 Agent——谁会不带着 `--dangerously-skip-permissions` 用 Claude Code？^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:28-28] 2025-2026 年 TeamPCP 等团伙已在开源生态肆虐，[[entities/teampcp-claims-sale-of-mistral-ai-repositories-amid-mini-shai-hulud-attack-1|TeamPCP 事件]]与 [[entities/npm-supply-chain-compromise-postmortem|npm 供应链投毒事后分析]]指向同一规律：供应链与社交工程始终是攻陷组织最省力的路径。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:26-27] 未来数年，AI 工具领域将把供应链的旧课重学一遍，本次事件只是其中代价最小的一课。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:29-29] 站在威胁建模视角，这正是 [[concepts/agent-security-threat-models|Agent 安全威胁模型]]中"分发面信任继承"的典型样本：市场审核验证的只是上架时点，命名空间与依赖的腐烂发生在其后整个生命周期——组织侧的策略前提必须是"官方列表 ≠ 可信代码"。^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:86-88]

## 实践启示

### 对组织的建议

1. **将社区插件视为不可信代码**
   - 即使经过 Anthropic 审核，也应遵循第三方代码的最小权限原则^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:86-88]
   - 建立内部插件白名单机制，而非直接依赖市场目录^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:86-88]

2. **审计现有插件**
   - 检查团队已安装的社区插件来源^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:86-88]
   - 验证仓库所有者的活跃度和可信度^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:86-88]

3. **限制 `--dangerously-skip-permissions`**
   - 该标志绕过权限检查，与供应链攻击结合时风险倍增^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:28-28]
   - 在团队 CI/CD 中强制禁用此标志^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:28-28]

### 对开发者的建议

1. **插件安全设计原则**
   - 固定依赖到不可变引用（SHA > 分支 > 标签）^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:66-67]
   - 避免 UI 功能将用户导向外部命名空间^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:58-60]
   - 实现仓库健康检查（所有者存在性、活跃度）^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:30-35]

2. **监控命名空间**
   - 如果组织维护开源项目，监控相关用户名的抢注尝试^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:76-77]
   - 考虑注册常见变体和拼写错误^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:76-77]

### 对安全研究员的建议

供应链和社交工程是入侵组织的最简单途径。AI 工具领域尚未充分探索，存在大量类似机会：^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md]

- MCP 服务器市场
- AI Agent 工具注册表
- LLM 插件生态系统^[raw/articles/repo-jacking-anthropics-claude-community-plugins.md:15-19]

→ [[raw/articles/repo-jacking-anthropics-claude-community-plugins|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

