---
title: "Claude Code /checkup 功能：清理 Skills/MCP 提升性能"
created: 2026-07-10
updated: 2026-12-01
type: entity
tags: [claude-code, anthropic, agent-tooling, coding-agent, agent]
sources: [raw/articles/claude-code-推出-checkup-功能能给爹省钱]
confidence: 0.7
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Claude Code /checkup 功能：清理 Skills/MCP 提升性能

> **/checkup** 是 Claude Code 团队在 2026 年 7 月推出的新命令，用于对 Claude Code 环境进行全面体检（healthcheck），清理积灰的 Skills、MCP 服务器、插件和过度膨胀的 CLAUDE.md。由 Claude Code 之父 Boris Cherny 亲自宣布，旨在解决 Agent 工具生态快速膨胀带来的"配置腐烂"问题。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

## 摘要

重度使用 Claude Code 的用户通常会积累大量 Skills、MCP 工具、插件和 hooks。每次开启新 session 时，所有这些配置都会被加载，其中不少已经过时或不再使用。这些"数字灰尘"不仅拖慢启动速度，还可能导致冲突和意外行为。/checkup 命令正是为了解决这一系统性问题而设计的——它扫描完整环境，识别并帮助清理冗余配置，为每个 session 省下可观的上下文空间。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

## 背景

### 配置腐烂（Configuration Rot）问题

2025-2026 年间，Skills、MCP、subagents 的生态膨胀速度极快。开发者见到有用的东西就安装，安装后很快遗忘。每个人的 Claude Code 配置都在悄悄"腐烂"——过时的 Skill 定义、不再使用的 MCP 服务器连接、重复加载的大型 CLAUDE.md、相互冲突的插件配置。每个新 session 都要原封不动地加载这些冗余配置，白白消耗上下文窗口。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

### Boris Cherny 的亲自验证

Boris 本人第一时间运行了 /checkup，结果令人警醒：^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

- `claude` 命令本身已经损坏（一次测试把启动器覆盖了）
- 38 个项目 Skills 在 2345 个 session 中一次都没被用过
- CLAUDE.md 每个 session 要白白加载约 10K tokens

清理完毕后，每个 session 能节省约 **5.5K tokens**。连 Claude Code 之父自己的安装都已经"烂成了这样"，普通用户的情况可想而知。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

## 核心功能：七项体检清单

运行一次 /checkup，它会完整扫描环境配置，帮助用户执行以下七项操作：^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

1. **清理未使用的 Skills / MCP / 插件**：找出那些从未被使用的配置项并将其移除，释放上下文空间
2. **CLAUDE.md 去重**：将本地的 CLAUDE.md 和仓库中签入的版本做一次去重，消除重复指令
3. **拆分大型 CLAUDE.md**：将根目录中越来越大的 CLAUDE.md 拆分成嵌套的 CLAUDE.md + Skills 结构，实现按需加载
4. **停用慢速 Hooks**：识别并关闭那些每次运行都在拖累响应速度的 hooks
5. **自动升级**：将 Claude Code 升级到最新版本
6. **默认启用 Auto Mode**：不再需要每次手动确认操作
7. **智能预批准**：将那些经常被用户拒绝但实际上无害的只读命令添加到预批准列表

所有改动都会先与用户确认，不会自作主张。CLAUDE.md 的修改会保留在工作区中，用户可以先用 `git diff` 检查再提交。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

## 用户实测体验

一位开发者自行测试了 /checkup，结果如下：^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

- 一个残留的重复安装
- 4 个从未使用过的个人 Skills
- 20 个仅在本地禁用的 Lark 系列 Skills
- 一个闲置的 WeChat MCP 连接

清理完毕后每个 session 约节省 830 tokens。相比之下，Boris 的 5.5K 节省量说明重度的配置腐烂远比表面看到的更严重。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

## 深度分析

### 配置腐烂是 Agent 原生环境的结构性债务

/checkup 之所以"来的也正是时候"（原文措辞），是因为它点名了一种传统开发工具链中不存在的债务形态：Skills、MCP、插件装了一堆，CLAUDE.md 越写越长，hooks 越挂越多，而每开一个新 session，这些东西都要原封不动地塞进上下文里，占地方、费 token、拖慢速度。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:20-22,66-70] 与代码依赖不同，这类债务不会报错——它只是静默消耗上下文，"只是没人回头去看罢了"。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:70] 这正是 Agent 原生环境与 [[concepts/harness-engineering-framework|Harness Engineering]] 视角下的核心张力：配置面扩张的速度远超人工维护的速度，必须由工具自身承担诊断职责。

### 七项清单的内在分层：减法、去重与默认值

逐条读体检清单可以发现它不是平铺的七件事，而是三层动作的叠加。第一层是纯减法：清理没用过的 skills/MCP/插件、关掉拖累响应的慢 hooks（清单第 1、4 项）；第二层是结构重组：本地与仓库签入的 CLAUDE.md 去重、把越长越大的根目录 CLAUDE.md 拆成嵌套的 CLAUDE.md 加 skills（第 2、3 项）——这一层把上下文从"全量加载"改为"按需加载"；第三层是默认值调校：升级到最新版、把 auto mode 设为默认开启、把经常被拒但只读无害的命令加入预批准列表（第 5、6、7 项）。所有改动都会先跟你确认，不会自作主张——原文在清单末尾专门强调了这一点。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:30-44] 其中第 7 项尤其值得注意：/checkup 不只做清理，还在学习用户的拒绝行为并据此调校权限策略，体检行为外溢到了安全配置优化。

### 两份体检报告的距离：5.5K 与 830 的两极

Boris 的自测结果是整篇文章最有信息量的数据点：`claude` 命令本身已是坏的（一次测试覆盖了启动器）、38 个项目 skills 在 2345 个 session 里零使用、CLAUDE.md 每个 session 白白加载约 10k tokens，清理后每 session 省约 5.5k tokens。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:56-60] 而作者本人实测只查出四组问题（一个重复安装、4 个没用过的个人 skills、20 个本地禁用的 lark 系 skills、一个闲置 wechat MCP 连接），每 session 省约 830 tokens——并且明确限定了"在当前项目下"。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:82] 两个数字的距离说明：配置腐烂的程度与使用强度和项目跨度正相关，/checkup 的收益没有统一预期值，重度多项目用户的上限远高于轻度用户。38/2345≈1.6% 的零使用率则给出了一个可复用的量化基准：低于这个比例的环境尚属健康，远高于它就该立即体检。

### 克制的产品边界：报告优先、改动可逆

/checkup 的交互设计与"自动清理器"刻意保持了距离：给出的选项是全部清理（推荐）、挑着来、或只看报告不动手；所有改动可逆，CLAUDE.md 的修改留在工作区，用户可以先 git diff 看一眼再提交。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md:62] "只看报告不动手"模式意味着 /checkup 可以作为只读审计工具运行，先诊断、后处置；而 git diff 集成把 Agent 配置变更纳入了既有代码审查流程——这与版本化管理 Agent 配置的思路（如 [[entities/hermes-agent-operator上手-把一个-agent-养成可运营系统-若飞|Hermes Agent]] 的 profile 体系）指向同一方向：配置即代码，变更须可审可回滚。
## 实践启示

1. **定期运行 /checkup**：建议每周至少运行一次 /checkup，或在新项目开始时运行。配置腐烂是渐进式的，定期检查比大规模清理更轻松。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

2. **采用模块化 CLAUDE.md 设计**：避免将所有指令塞进一个 CLAUDE.md。将其拆分为多个 Skills，每个 Skills 聚焦一个职责领域，利用 Claude Code 的按需加载机制降低基线上下文消耗。

3. **追踪 MCP/Skills 的实际使用频率**：定期检查哪些工具从未被使用，果断移除。Boris 本人有 38 个 Skills 在 2345 个 session 中零使用，这个数据说明"安装后遗忘"是普遍现象。

4. **利用 Git 管理 Agent 配置**：将 CLAUDE.md、Skills 配置纳入版本控制，这样 /checkup 的改动可以方便地 review（`git diff`）和回滚。这也是 [[entities/hermes-agent-operator上手-把一个-agent-养成可运营系统-若飞|Hermes Agent]] profile 系统的核心设计思路。

5. **关注 Session 启动后提示的 Context 使用率**：如果启动后上下文使用率接近 30-40%，说明环境中有大量冗余配置，应立即运行 /checkup 诊断。^[raw/articles/claude-code-推出-checkup-功能能给爹省钱.md]

6. **企业用户应建立 Agent 配置审计制度**：在多开发者团队中，建立定期的 Agent 环境审计（检查 Skills/MCP 的使用情况和兼容性），可以避免团队间配置碎片化和冲突。

## 相关实体

- [[entities/hermes-agent-operator上手-把一个-agent-养成可运营系统-若飞|Hermes Agent 上手]]
- [[entities/conardli-skills-7k-star-open-source-agent-2026|ConardLi Skills 开源项目]]
- [[entities/mcp-tool-design-tradeoffs-anthropic-2026|MCP Tool Design Tradeoffs]]
- [[entities/agent-harness-context-management-working-set|Agent Harness Context Management]]
- [[concepts/harness-engineering-framework|Harness Engineering 框架]]
- Agent Tools 生态系统

→ [[raw/articles/claude-code-推出-checkup-功能能给爹省钱|原文存档]]
