---

title: "从零复刻 Claude Code：Harness 构建学习笔记"
type: entity
tags: [agent, claude, coding, harness]
created: 2026-05-21
updated: 2026-12-03
review_value: 7
review_confidence: 8
sources: [raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 准备开一个新坑：从零复刻一个 Claude Code。

目标是在这个过程中和大家一起学习 Claude Code 的 Harness 是如何做的。

Claude Code 源码泄漏后本来想根据它的代码直接出一个分析解读的内容，但是写着写着感觉太干了，对小白可能不太友好。

既然有了源码，不如我们直接从零一步步复刻一个，我们在复刻的过程中可以逐步去学习如何实现一个企业级的 Agent。

最终目标是要复刻出 Claude Code 大部分的核心功能。

同时我会把实现的整个过程沉淀为一套完整的技术教程，每个章节都包含详细的实现步骤和可复现的代码。

大家也可以跟着这个这个教程（直接把每个章节的内容和关键代码发给你的 Coding Agent）从零完成复刻，你也能一步步实现一个完整的企业级 Agent。

仓库在这：https://github.com/ConardLi/easy-agent

大家感兴趣可以提前 Star 支持一下。

预计前期会先实现下面的功能，后面会根据这些功能的实现情况再逐步完善更多功能：

0. 项目脚手架搭建
1. 最简 LLM 通信层
2. React/Ink 终端交互界面
3. Tool 接口设计与第一个工具
4. 核心 Agentic Loop
5. 完善工具集
6. System Prompt 与上下文工程
7. 权限控制系统
8. QueryEngine 多轮编排
9. 会话持久化与恢复
10. 项目记忆系统
11. 上下文压缩
12. Token 预算精细管理
13. Plan Mode（计划模式）
14. 任务管理系统
15. MCP 协议支持
16. Skills 技能系统
17. 沙箱机制（Sandbox）
18. Sub-Agent
19. 自定义 Agent 系统
20. 多 Agent 协作（进阶）
21. Hooks 生命周期系统
22. 终端 UI 升级
23. 配置系统完善
24. 文件历史与回滚
25. 错误处理与韧性
26. 管道模式（非交互式）
27. Auto Mode（AI 分类器自动执行）
28. 多 Provider 支持
29. 打包发布与文档

大家感兴趣的话可以点个 Star：https://github.com/ConardLi/easy-agent

## 深度分析

原文信息量很低：30 项待办清单、一句"边复刻边学"、一个仓库地址。可分析的不是条目而是**排序**——顺序暴露依赖，依赖就是架构。原文没写的机制细节，下文标为推演。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

### 排序即依赖图

0 到 2 是"能跑"的最小面：脚手架、最简通信层、React/Ink 界面。第 3 项"Tool 接口与第一个工具"排在第 4 项"Agentic Loop"之前，多数人会把顺序做反：先写 `while (true)` 再塞工具，循环体里就会长出 `if (tool === 'read_file')`，工具从插件退化成 case。第 8 项 QueryEngine 在 loop 之后，说明 loop 只管一次 query 内的"模型—工具"往复，跨 query 的历史、取消、并发属于外壳。第 9 项持久化紧跟其后：要序列化的是 QueryEngine 状态，不是裸消息数组。第 10 项记忆先于第 11 项压缩、压缩先于第 12 项 Token 精算，这不是难度递进而是因果——压缩丢信息，所以先要有存事实的地方；只有压缩存在，预算才有花费与回收的账。第 15 项 MCP 在任务系统后、沙箱前也合理：MCP 是工具注册表的第二个来源，外部工具一进场执行面就得收窄，沙箱遂成前置条件而非可选加固。第 18 项 Sub-Agent 在沙箱之后：子 agent 继承父级权限与执行边界。

### Loop 的最小闭包

循环体只有四步：发消息数组给模型；取回 assistant 内容块；遇到 `tool_use` 就分发执行，并把结果以 `tool_result` 追加为一条 user 消息；再调用。两个不变量决定复杂度：每轮都要重发**全部**历史，上下文是每轮重建的输入而非缓存，成本随轮次超线性上升；终止条件是"这一轮没有 tool_use 块"而非"模型说完了"，把结束语当信号会在模型边说边继续时提前退出。推论：工具异常必须在分发层被捕获并转成 `is_error: true` 的结果，让模型看见失败并改策略；异常冒泡出循环，一次权限拒绝就终结整条链。所以第 25 项"错误处理与韧性"看着靠后却难补：它要求分发层从第一天就返回结构化结果。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

### 工具 Schema 是契约

工具三件套：name、description、参数 schema。最易写错的是 description——它常被当文档写给同事，实际是给模型的路由信号，决定它在"读文件 vs 搜索""编辑 vs 写入"间选谁。分发器的责任链比想的更长：解析参数（可能有非法 JSON）、按 schema 校验、走 [[concepts/claude-code-tool-design-evolution|工具设计演化]] 里那类权限判定、执行、**截断输出**（工具输出直接进上下文预算，一个 `cat` 大文件能吃掉半窗）、转 tool_result。原文只给了一句"Tool 接口设计与第一个工具"，上述是按 [[concepts/coding-agent-architecture|编码 Agent 架构]] 反推的最小实现；截断放在分发器而非工具内，是让所有工具共享同一条预算策略的关键。

### 上下文是预算，不是容器

当容器会一直塞到溢出，当预算才会问"值不值"。按增速排：工具输出 > 文件读取 > 对话历史 > system prompt。压缩因此分层：微压缩把陈旧 tool_result 换成占位摘要（留下"读过什么"，丢掉内容）；中压缩把早期对话折叠成摘要；宏压缩重建会话。风险在于压缩点之后模型会忘记推理链，摘要必须刻意保留**未完成的意图**（正在改哪个文件、下一步验证什么），否则 resume 后会重复劳动。第 10 到 12 项的排列已隐含这套层级，[[concepts/context-window-economics|上下文窗口经济学]] 提供了把"值不值"量化的口径。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

### 三道不同粒度的闸门

第 7 项权限紧接工具集：它是工具层属性而非模型自觉，输入是（工具名，参数模式），输出 allow/ask/deny，挂在分发器上。第 17 项沙箱是权限的执行端——权限决定"要不要问人"，沙箱决定"即使允许也只能碰到什么"；被批准的 `rm` 也不该能删家目录，两者不可互替。第 27 项 Auto Mode 用分类器替人回答 ask，改的不是权限模型而是判定者，引入误判风险，故排在末段。第 21 项 Hooks 是第四个接缝：在 PreToolUse 否决调用，等于把策略从代码搬到配置，让 [[concepts/agent-sandbox|沙箱]] 与权限规则可按项目覆写。

### 会话是状态机

要存的不是消息，而是可重放的决策序列：消息、工具结果、压缩点、文件改动。第 24 项文件历史与回滚必须与会话绑定，否则会出现最隐蔽的不一致——resume 后模型记得改过某文件，磁盘却不是那个状态，于是它基于幻觉的现状继续编辑。第 26 项管道模式把人从循环摘掉，此时 ask 必须降级为 deny 或预授权，否则一条等输入的请求会把进程挂死。会话边界因此不是"存盘"，而是"哪些副作用需要一起回放"。

### 复刻教得了文档教不了的东西

文档给接口，复刻给顺序和代价。三个只有写出来才知道的点：工具输出的体积控制主要是 harness 的事而非模型的；压缩后的摘要质量决定长任务能否收敛；子 agent 的成本是双份上下文（父级 prompt 加子级完整轨迹），收益只在"子任务上下文用完即弃"时成立，与 [[concepts/subagent-spawning-pattern|子 agent 派生模式]] 的适用条件一致。原文还有层元设计：教程每章带可复现代码，读者可把章节直接喂给 Coding Agent 完成复刻——用一个 agent 去造 agent，学习闭环本身被自动化了。这也解释了 MCP 为何进核心清单：[[concepts/model-context-protocol-mcp|MCP]] 是这套 harness 对外的标准扩展缝，缺了它就只是个自娱自乐的工具箱。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

## 实践启示

1. **采用"Learning by Building"学习 Agent 开发**：与其被动阅读源码或文档，不如设定一个复刻目标，在实现过程中遇到的具体问题会倒逼你深入理解每个模块的设计原理。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

2. **优先掌握 Agentic Loop 和 Tool 接口设计**：这两个模块是 Agent Harness 的心脏，决定了 Agent 与外界交互的基本模式。建议在前几个功能点就聚焦于此，而非被周边功能（如 UI、配置系统）分散注意力。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

3. **利用 AI 作为学习协作伙伴**：将教程内容直接输入给 Coding Agent，让 AI 协助你完成代码编写，同时通过提问来验证你对每一行代码的理解。这种"与 AI 结对编程"的学习方式能同时提升你对 Agent 原理的理解和 AI 工具使用熟练度。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

4. **关注系统的可扩展性设计**：从 30 个功能模块的规划可以看出，优秀的 Agent Harness 应该在架构层面支持功能扩展。在复刻学习过程中，应该思考每个模块如何与其他模块解耦，以及新增功能如何不影响既有系统。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

5. **分阶段验收，循序渐进**：作者列出的 30 个功能点并非随意排列，而是遵循从基础到高级的递进关系。建议学习者也按此顺序分阶段验收自己的实现成果，每完成一个阶段就进行测试和总结，确保基础稳固后再进入复杂功能。 ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

## 相关实体
- [[entities/claude-code-harness-deep-understanding]]
- [[entities/claude-code-harness-deep-dive-founder-park]]
- [[entities/claude-code-founder-harness-100-lines.md]]
- [[entities/anthropic-claude-code-large-codebase-best-practices-50002a089323]]
- [[entities/from-prompt-to-harness-claude-official]]

→ [[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-|原文存档]] ^[raw/articles/准备开一个新坑从零复刻一个-claude-codenn目标是在这个过程中和大家一起学习-claude-code-的-harness-是如何做的nnclaude-.md]

## 关联

- 同题异语种孪生页：[[entities/claude-code-large-codebase-team-deployment-agent-harness]]（归并候选，提案卡 #11 批1）
