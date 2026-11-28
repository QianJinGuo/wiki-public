---
title: "01"
created: 2026-08-01
updated: 2026-11-28
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

> -> [[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md|原文存档]]

## 摘要

阿里技术公众号系统化解析 Loop Engineering（循环工程）概念的文章。背景是大佬密集发声：Claude Code 负责人 Boris Cherny 表示已不手写 Prompt 而是编写 Loop 驱动工作流，OpenClaw 创始人 Peter Steinberger 主张通过设计 Loop 引导 Agent 行为，Karpathy 强调"你必须把你自己从 Loop 的执行过程中移除出去"，Google AI 总监 Addy Osmani 2026 年 6 月正式定义该概念——"Loop Engineering 就是把你从'给 Agent 提示词的人'这个位置上替换掉，转而设计一套能自动完成这件事的系统"。文章辨析 Agent Loop（底层执行循环，ReAct/Ralph Loop 等变种，已是默认基础设施）与 Loop Engineering（构建在 Harness 之上、面向需求验收的外部 Loop）的本质区别：后者把原本"人在循环（HITL）"里催促模型"继续/报错/回滚"的环节自动化掉，从 Vibe Coding 的"提一个需求"进化为"提一套闭环流程"^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]

文章按 Addy Osmani 的定义梳理 Loop 六大核心部分：Automations（定时循环，Codex 的 /goal 持续跑到条件满足、Claude Code 靠 Cron/Hook 的 /loop）、Worktrees（Git 工作树隔离解决多 Agent 文件冲突）、Skills（可自我沉淀的"活的知识"）、Connectors/Plugins（MCP 接入外部工具）、Sub Agents（验收 Sub Agent 与主 Agent 解耦、用角色隔离打破"当局者迷"，但并非越多越好）、State（Markdown 或 Linear 追踪完成状态）。实践部分用文本分类任务演示 Loop 写法（准确率 ≥95% 写入 Loop 定义让 Agent 自主打磨），并给出务实建议：固定流程沉淀为脚本、需动态判断的做成 Skill（避免重跑 Loop 费 token 和结果漂移）；提醒 Loop 不是银弹——需求和验证标准必须比 HITL 时代写得更明确，写不清楚时回到人工迭代反而更稳妥 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]

## 关键要点

- Loop vs Agent Loop：底层 Agent Loop（Function Call 循环 + Validation Agent/Max Steps 兜底）是基础设施；Loop Engineering 是面向需求验收的上层外部 Loop，把"继续/报错/回滚"的人工催促自动化。
- 概念演进链条：Coding（写代码）→ Vibe Coding（提需求）→ Loop Engineering（提一套闭环流程：开发→测试→验收→调优→反馈迭代全链路定义好）。
- Loop Pipeline 两种触发方式：人工触发（写一个 Loop 形式的 Pipeline 逐步自动执行）与定时触发（每日 PR 评审合并、周报日报汇总、股票盯盘等周期性任务）。
- 六大核心部分：Automations、Worktrees、Skills、Connectors/Plugins、Sub Agents、State；验收类 Sub Agent 务必独立，避免"既当运动员又当裁判员"。
- 落地心法：Loop 对使用者描述需求和验证的能力要求更高——人退出中途纠偏后，模糊的需求会让 Loop 从一开始就跑偏、白烧 token；需求模糊时回到 HITL 更稳妥。

## 深度分析

### Agent Loop 是基础设施，Loop Engineering 是范式跃迁

两个"Loop"常被混为一谈，但文章开篇就强调"此 Loop 非彼 Loop"：Agent Loop 是大模型得以持续运行的底层机制——单次推理只会"输入一段话、输出一段话"，必须把关键步骤都设计成 Function Call、把工具结果回喂为输入，才能形成完整的 Agent 轨迹；其中断、幻觉、死循环等失控情形早有 Validation Agent 拉起与 Max Steps 强制跳出等成熟兜底，ReAct、Ralph Loop 都只是这一循环的变种，如今已是默认基础设施，没有再单独强调的必要 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。大佬们密集讨论的其实是后者：构建在 Agent 之上、确切说是 Harness 之上、面向需求验收的外部 Loop，是一种由人来设计和控制 Agent 使用方式的新范式 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。文章用"固定按钮"的梗点破动机：当"继续""还是报错""你改了啥""回滚"成为使用 AI 的高频指令，"催促"这个动作本身就该被自动化掉 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。这与 [[concepts/agent-harness-engineering-paradigm]] 的视角一致——工程重心从单次交互转移到循环编排层。由此演进链条也清晰了：从 Coding 到 Vibe Coding 是"写代码"变"提需求"，从 Vibe Coding 到 Loop Engineering 则是"提一个需求"变"提一套闭环流程"，开发、测试、验收、调优、反馈迭代全链路预定义，模型在流程里自己转 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]（参见 [[concepts/ai-coding-paradigm-evolution]]）。

### 六大核心部分：从定时调度到状态追踪的闭环拼图

按 Addy Osmani 的定义，完整 Loop 由六块拼图构成。Automations 解决"只跑一次"的问题：Codex 可创建定时任务执行每日问题分类、CI 失败总结、排查上周引入的 Bug，其 /goal 命令在多轮对话中持续工作、直到设定条件真正满足；Claude Code 靠 Cron 调度与 Hook 触发实现同等能力，且 /goal 在每轮交互后由独立小模型检查完成度——写代码的 Agent 不是给自己打分的那个 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。Worktrees 用 Git 工作树化解多 Agent 并行的文件冲突：独立目录、独立分支、共享仓库历史，Codex 直接内置，Claude Code 用 --worktree 参数或给子 Agent 配 isolation: worktree，各自拿到用完自动清理的副本 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。Skills 若具备自我沉淀能力，就能在每次循环中更新、积累经验，成为"活的知识"，Agent 不在同一个坑里反复跌倒 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]，这与 [[concepts/agent-self-improvement-loops]] 的 Skill 自进化方向同源。Connectors/Plugins 即 MCP 及其延伸，负责把外部 API 工具接入 Agent——没有它 Agent 只是封闭的推理引擎，有了它才有触达现实服务的行动能力 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。Sub Agents 的关键设计是验收角色与主 Agent 完全解耦：自己写完代码总觉得完美无缺，独立验收 Agent 用角色隔离制造"博弈"、打破"当局者迷"；但文章同时警告 Sub Agent 并非越多越好，缺乏主 Agent 有效调度时多个子 Agent 会各干各的、失去一致性 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。最后的 State 管理追踪"哪些事已经做完"，可用 AGENTS.md 或专门进度文件，也可经 MCP 连接器对接 Linear 由 Agent 自动同步 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。

### 触发模式与 HITL 迁移路径

Loop Engineering 本质上是一种可以循环起来的 Pipeline，触发方式有两种：人工触发，像提需求一样写一个 Loop 形式的 Pipeline 让其逐步自动执行，现阶段已完全可实现；定时触发，适配周期性任务——每日拉取 PR、Review、审核、合并分支，周报日报按预设数据源自动抽取汇总，乃至股票盯盘的定时抓取、选股、交易，都可以写成 Loop 定时完成 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。从 HITL 向 Loop 迁移的路径在文本分类实践中演示得最具体：传统方式是写提示词让模型分类、人工检查准确率、手动反馈调整、最后把调好的提示词沉淀成 Skill，全程依赖人在中间反复校验；Loop 方式则把"验证"和"迭代"直接写进 Loop 定义——要求 Agent 严格按标准自评、发现错误主动修正分类逻辑，并设定"100 条测试数据上准确率 ≥95%"的量化目标，Agent 自主循环打磨逼近指标，无需人工中途干预 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。文章特别辨析了它与 EvoSkill、SkillOpt 等 Skill 自进化框架的形似神不同：整个过程完全由 Agent 自主驱动的 Loop 完成，不依赖任何外部开源框架或预置代码，Agent 在 Loop 运行中自己构建验证与优化机制、自己跑测试、自己沉淀能力 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。这背后是一个值得注意的趋势：AI 时代未必需要先造一个新框架才能实现高级能力，用 Claude Code 或 Codex 写一个结构化 Loop，很多原本需要工程化封装的能力可以直接"跑"出来 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]；Loop 在编码场景的工程化深潜，wiki 内另有专文 [[entities/loop-engineering-deep-dive-mengzhaosixi-2026]] 可对照阅读。

### 失效模式与 Token 经济学

文章对 Loop 的适用边界同样直言。第一类失效源于需求模糊：HITL 时代提需求模糊一点无妨，模型先出初版，人在中途不断纠偏；Loop 去掉人工环节后，开头没写清楚需求、没定义明白验证逻辑，就会从一开始跑偏，验证也不按预想来，跑一大圈、烧掉大量 token，产出仍与预期差十万八千里 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。第二类失效是实现路径漂移：大模型每次跑 Loop 的实现路径不一定一样，哪怕需求没变，今天和明天的代码与实现方式也可能有较大差别，结果容易漂移、不好复现 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。由此引出 token 经济学：让成熟任务每天重开 Loop 有双重代价——token 消耗不低，漂移又带来返工；更优解是把固定流程直接写成脚本、把确需模型每天介入做动态判断的部分做成可复用 Skill，既用上 Loop 思路又保证稳定与成本可控 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]（成本视角可参照 [[concepts/context-window-economics]]）。文章的结论并非否定 Loop：需求和验证标准都明确时，它是省下大量时间和成本的提效神器；两者都模糊时，人在中间不停反馈校正反而更稳妥、更经济 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。更深一层，Loop 对使用者能力的要求其实是抬升了：模型失去中途确认的机会后，其"自己发挥"与真实意图之间的 gap 只能靠事前更明确的描述弥合——这正是顶尖用户用得飞起、而多数人把控不住效果的根源 ^[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md]。

## 实践启示

1. 上 Loop 前先把验收标准写成可量化目标（如"100 条测试数据准确率 ≥95%"或"test/auth 下所有测试通过且 lint 无误"）并写进 Loop 定义；没有清晰验证标准的任务不要交给 Loop 自主运行。
2. 固定流程沉淀为脚本、需动态判断的部分做成可复用 Skill——避免每天重开 Loop 既费 token，又因实现路径漂移导致结果不可复现。
3. 验收类 Sub Agent 务必与主 Agent 独立，配专属 Prompt 与验证标准，避免"既当运动员又当裁判员"；Claude Code /goal 由独立小模型打分即是同款设计。
4. 多 Agent 并行前先配 Git Worktree 隔离（--worktree 参数或 isolation: worktree），否则两个 Agent 同时改同一个文件会让并行任务互相"打架"、以失败告终。
5. Sub Agent 并非越多越好：探索、分析类子任务可大胆拆分并行，但结果必须汇总回主 Agent 整合，且必须有主 Agent 的有效调度，否则各干各的、结果分崩离析。
6. 需求和验证写不清楚时，回到 HITL 先人工迭代几轮更稳妥也更经济——盲目让模型自主跑一大通拿不到想要的结果，是时间和钱的双重浪费；Loop 的真正门槛是对描述需求与验证能力的要求更高。

## 来源

- 原文: [[raw/articles/2026-06-18-Loop-Engineering-概念解析-思考与实践-阿里技术.md|01]]
