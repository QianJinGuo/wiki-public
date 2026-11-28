---
title: "Claude Code 的 loop 实操 碎片化自动 架构师"
created: 2026-08-01
updated: 2026-11-28
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

> -> [[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md|原文存档]]

## 摘要

文章把 Claude Code 的 /loop 定位为"会话内观察员"——接管工程师日常的碎片化等待（等 CI、等部署、看 PR 评论、看队列深度、看第三方接口恢复），而非"全自动编程"。它有三种写法：固定间隔（/loop 5m <prompt>）、自适应间隔（不写间隔，由 Claude 根据观察节奏决定）和空跑 /loop（使用内置 maintenance prompt 继续处理当前会话未完成事项，项目里若有 .claude/loop.md 则优先使用其默认 prompt）。边界方面：/loop 跟随当前会话（新开会话会清掉、--resume 可恢复、递归任务 7 天自动过期），scheduled tasks 需要 Claude Code v2.1.72+，Bedrock/Vertex AI/Foundry 上空跑只打印用法说明；长期无人值守任务应改用 Routines、GitHub Actions 或自己的调度系统。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

工程方法上，文章给出三条实操原则。第一，先留状态少烧 token：用一个小状态文件（status/last_evidence/blocked_reason/check_count）让每轮醒来先读状态再决定轻查还是展开，每轮结果归为 changed/no_change/blocked/done 四类。第二，prompt 写成运行卡片而非愿望：说清状态（先读哪）、范围（只看什么）、证据（什么算有变化）、动作（何时允许处理）、停止（何时交还给人）五件事。第三，一旦 /loop 从观察走向执行（自动分派修复、开 PR、更新 Linear），就要补齐三样部件——Skill（沉淀重复流程）、隔离工作区（独立 worktree/分支）、验证者（测试/CI/reviewer subagent 与执行者分开）。文章还区分了 /loop 与 /goal：前者适合"隔一会儿看一次"，后者适合"持续推进到可验证条件成立"，且 /goal 的 evaluator 是一个小模型、只能看对话内证据，条件必须可证明（如测试退出码为 0）；loop.md 超 25,000 bytes 会被截断，提醒默认巡检 prompt 要短。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

## 关键要点

- 背景：Peter Steinberger 提出除了给 coding agent 写 prompt，还要练习设计能提示 agent 的 loop；Addy Osmani 随后写成 Loop Engineering 一文。
- 错过的触发不会补跑一堆，只会在空下来后跑一次；固定时间任务带一点 jitter，不适合精确到秒的调度。
- PR 评论监控示例：按文件和严重度分组新评论，标记不清或架构性问题为 needs-human，没有新评论就短回复——先归类再决定哪些自动处理。
- /loop 判断表：需要隔一会儿再看、检查成本低、证据明确（exit code/job status/comment）、失败能分类才适合；需要长期无人值守或直接改生产则不适合。
- loop.md 管的是空跑 /loop 时默认做什么，CLAUDE.md 管的是 Agent 进仓库前先知道什么，两者分工不同。

## 深度分析

### 循环机制：三种写法与会话内运行语义

/loop 的入口只有三种写法，对应三种不同的调度语义：固定间隔（/loop 5m <prompt>）把节奏交给人，适合周期明确的状态检查；自适应间隔（/loop <prompt>）把"下一次等多久"交给模型，构建临近收尾时缩短等待、PR 长时间无动静时拉长间隔，更贴近真实等待的非均匀分布；空跑 /loop 则交给内置 maintenance prompt，沿用当前会话上下文继续处理未完成事项，项目里存在 .claude/loop.md 时优先采用其默认 prompt。运行语义上它是严格会话内的：任务随会话生存，新开会话即清掉，--resume/--continue 可恢复未过期任务，递归任务 7 天后自动过期；Claude 正在回复时到点任务排队等当前 turn 结束，错过的触发只在空闲后补跑一次，固定时间触发带一点 jitter。scheduled tasks 需要 v2.1.72+、Bedrock/Vertex AI/Foundry 上空跑只打印用法说明——这些边界共同表明它被刻意设计成"轻量观察员"而非调度系统。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

### 碎片化任务的分解方式

分解的起点是把"单次不重、却反复打断注意力"的等待逐类收纳：等 CI、等部署、看 PR 评论、看队列深度、确认第三方接口恢复，每一类都满足单次成本低、需要隔一会儿再看、动作简单、风险可收四个特征。落到 prompt 层，分解单元是状态、范围、证据、动作、停止五件事：先读状态文件继承上轮结论，再限定本轮只看哪些对象，用 exit code、job status、评论、队列深度这类硬信号定义"什么算有变化"，并写明何时允许动手、何时交还给人。PR 评论监控示例进一步展示了粒度控制：按文件和严重度分组新评论，模糊或架构性问题标记 needs-human，无新评论一句话带过——先归类再决定自动化边界，而不是"有评论就改"。这正是 [[concepts/loop-engineering-methodology|Loop Engineering]]"人不必每轮亲手回来看状态"主张在单个工具里的最小落地。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

### 停止条件与反馈信号

停止设计分三层。第一层是每轮结果强制归入四类：changed（有新证据，先汇报再决定是否处理）、no_change（短回复继续等）、blocked（权限、凭证、生产配置或判断边界卡住，停下交给人）、done（条件满足，总结证据并终止循环），这个分类避免"每轮都写一堆分析、读完却说不清是否有进展"的失效模式。第二层是运行卡片里显式划出的人机交接线：凭证或权限失败、涉及生产配置、同一失败重复出现、下一步需要架构判断，四条触发任一即停。第三层是机制兜底：Esc 可随时停掉后续 wakeup，7 天过期与会话消亡构成硬上限。反馈信号的选择标准是"可证明"——exit code、job status、评论计数、队列深度，而不是模型的主观总结；/goal 的 evaluator 只能看对话内证据、条件必须可验证（如测试退出码为 0），是同一原则在另一种原语上的镜像。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

### 成本结构与同类方案的边界

成本判断的核心是"loop 的成本不在一次运行，而在重复运行"：若每轮从零解释背景、重读一堆文件，/loop 会退化成一个烧 token 的闹钟；解法是一个极小的状态文件（status/last_evidence/blocked_reason/check_count），让每轮先读状态再决定轻查还是展开，无变化短回复，有变化才多花 token。loop.md 超 25,000 bytes 即截断的限制是同一逻辑的制度化：默认巡检 prompt 必须短，复杂知识沉到 Skill、脚本或项目文档。与其他自动化路径的分工上：长期无人值守（每日报表、每周整理 issue、守护生产告警）应交给 [[entities/agent-nightshift-cron-task-scheduling|定时任务调度]]、GitHub Actions 或 Routines（会话内循环撑不住 7×24），确定性事件内联可参考 [[entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南|Claude Code hooks 实践]]，更长的自主周期则属于 [[concepts/long-running-agent-architecture|长周期 agent 架构]] 的议题；/loop 的生态位是会话内、临时性、观察型的碎片等待。一旦从观察走向执行（自动分派修复、开 PR、更新任务单），就要先补齐 Skill、隔离工作区（独立 worktree [[entities/面向-coding-agent-的多仓库-git-worktree]]）与独立验证者，把传统工程分工搬进循环。^[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md]

## 实践启示

1. 第一版只接读多改少的场景（等 CI、等部署、看 PR 评论），确认证据清楚、检查成本低、失败能分类之后，再谈让它动手改代码。
2. 每个循环先建一个小状态文件（status/last_evidence/blocked_reason/check_count），每轮醒来先读状态再决定轻查还是展开——这是压住重复运行 token 成本的第一杠杆。
3. prompt 写成运行卡片而非愿望：状态、范围、证据、动作、停止五件事说清，删掉"帮我看着办"式的松散表述。
4. 每轮结果强制归入 changed/no_change/blocked/done 四类并执行对应动作，避免"分析写了很多、却说不清有没有进展"的空转。
5. 停止条件显式写进 prompt：凭证/权限失败、涉及生产配置、同一失败重复出现、需要架构判断时立即交还给人；长期无人值守的任务不要硬撑会话内循环，直接上 cron、GitHub Actions 或 Routines。
6. 循环一旦要写真实系统（开 PR、更新任务单、发通知），先补齐 Skill、隔离工作区和独立验证者三样部件，再扩充动作清单。

## 来源

- 原文: [[raw/articles/2026-06-30-Claude-Code-的-loop-实操-碎片化自动-架构师.md|Claude Code 的 loop 实操 碎片化自动 架构师]]
