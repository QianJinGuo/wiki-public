---

title: "深度解析 OpenClaw 在 Prompt / Context / Harness 三个维度中的设计哲学与实践"
created: 2026-04-25
updated: 2026-12-11
type: entity
tags: [agent, architecture, openclaw, prompt, context, harness, skill, memory]
sources: [raw/articles/openclaw-prompt-context-harness]
review_value: 8
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---
# 深度解析 OpenClaw 在 Prompt / Context / Harness 三个维度中的设计哲学与实践


## Prompt Engineering：动态组装与文件驱动
System Prompt由buildAgentSystemPrompt()构建，23个模块按固定顺序搭积木般拼装。三种提示词模式：full（完整）/ minimal（精简）/ none（极简）。六个核心.md文件（AGENTS.md/SOUL.md/IDENTITY.md/USER.md/TOOLS.md/HEARTBEAT.md等）构成Agent的"灵魂"与"骨架"，通过Markdown文件驱动实现配置与代码解耦。 ^[raw/articles/openclaw-prompt-context-harness.md]

## Context Engineering：扩展、压缩和记忆
- **Skills渐进式披露**：默认只注入名称描述，任务需要时才读取SKILL.md，避免上下文爆炸
- **自适应分块压缩**：BASE_CHUNK_RATIO=0.4，分层摘要三函数（summarizeInStages→summarizeChunks→summarizeWithFallback）
- **修剪策略**：头尾保留中间省略，KV Cache时间窗口优化
- **双层Memory**：MEMORY.md长期记忆（每次对话注入，截断200行）+ memory/日期.md每日笔记（BM25+向量双路召回，时间衰减e^(-λt)）

## Harness Engineering：约束与引导控制
Workflow（主导权在人）vs Harness（主导权在AI）的本质区别。OpenClaw的Harness实践： ^[raw/articles/openclaw-prompt-context-harness.md]

- **Hook全生命周期**：before_prompt_build / before_tool_call（参数校验拦截）/ after_tool_call / before_compaction / after_compaction / message_received / message_sending
- **三层安全沙箱**：文件系统沙箱 + 命令执行沙箱（白名单+Ask模式+safeBins）+ 网络访问沙箱
- **防注入/防越权/防泄露/防篡改**：操作系统最小权限兜底
- **人在环路**：高风险操作暂停等待人工确认 ^[raw/articles/openclaw-prompt-context-harness.md]

## 深度分析

### 三层分离的操作学意义

原文的框架是从 Prompt、Context 和 Harness 三个维度展开、提炼可复用方法论 ^[raw/articles/openclaw-prompt-context-harness.md:15]，三者分别对应"如何说"、"让AI看什么"、"构建怎样的运行环境" ^[raw/articles/openclaw-prompt-context-harness.md:18]。

三层分离在操作上成立，关键在于每层的**变化频率、责任主体和失败代价**不同：Prompt 层变化最快，调整人格是日常操作且可由非工程师完成；Context 层由运行时状态驱动，只能交给代码自动管理；Harness 层最稳定，沙箱边界、白名单是安全契约，改动需要评审。混层系统的典型病症是"不敢改 System Prompt"——三层关注点纠缠在同一段文本里，改一处即牵动其他两层。

### Prompt 层：模块化组装与文件驱动的双重解耦

Prompt 层核心是 `buildAgentSystemPrompt()`：接收几十个参数，按固定顺序把模块像搭积木一样拼装 ^[raw/articles/openclaw-prompt-context-harness.md:20]。23 个模块的编排暗含优先级：身份标识永远存在 ^[raw/articles/openclaw-prompt-context-harness.md:26]，技能与记忆召回是条件加载模块 ^[raw/articles/openclaw-prompt-context-harness.md:31-32]——组装函数并不静态决定全部内容，而是把部分决定权让渡给运行时。三种模式（full/minimal/none）把模块体系变成可裁剪档位：主 Agent 全加载、子 Agent 只留核心、极简只剩身份标识 ^[raw/articles/openclaw-prompt-context-harness.md:21-24]。

文件驱动是第二重解耦：AGENTS.md 总纲、SOUL.md 人格、IDENTITY.md 身份、USER.md 主人档案、TOOLS.md 工具清单、HEARTBEAT.md 定时任务，六个核心文件构成 Agent 的"灵魂"与"骨架" ^[raw/articles/openclaw-prompt-context-harness.md:49-55]。它与组装互为表里：组装解决"纵向裁剪"，文件驱动解决"横向解耦"（换人格不改代码）。条件加载模块是两层间的合页，Prompt 层在此向 Context 层移交控制权。

### Context 层：有限窗口内的注意力预算分配

Context 层三大核心是 Skills 机制、动态压缩修剪、分层记忆 ^[raw/articles/openclaw-prompt-context-harness.md:59]，本质是为有限窗口分配注意力预算：信息放盘上、窗内还是会话之外。

- **盘上（渐进式披露）**：Skill 默认只注入名称和描述，任务需要时才读取 SKILL.md ^[raw/articles/openclaw-prompt-context-harness.md:60-61]，未加载信息零 token 成本。
- **窗内（压缩与修剪）**：手动 `/compact` 加 token 超限自动触发，分块比例自适应（BASE_CHUNK_RATIO=0.4）并分层降级 ^[raw/articles/openclaw-prompt-context-harness.md:62-66]；修剪做头尾保留、中间省略，配合 KV Cache 时间窗口优化 ^[raw/articles/openclaw-prompt-context-harness.md:67-70]。
- **会话之外（双层 Memory）**：MEMORY.md 承载高价值持久事实，每次新对话注入 System Prompt、截断 200 行；每日笔记按 BM25+向量双路召回，衰减系数 e^(-λ×天数)，λ=ln(2)/30，30 天衰减一半 ^[raw/articles/openclaw-prompt-context-harness.md:71-74]。

双层记忆的策略差异：长期记忆用"粗暴截断"是因为它必须每次对话在场；每日笔记用指数衰减是因为低频历史只需"近亮远暗"。Context 工程不是选一种压缩算法，而是先分类信息，再为每类选寿命模型。

### Harness 层：把"可控"做成结构而不是提示词

Harness 的核心使命是让模型"可控地做（How Controlled）" ^[raw/articles/openclaw-prompt-context-harness.md:76]。它与 Workflow 的分界在主导权：Workflow 中人是主导、路径固定；Harness 中主导权在模型，运行环境只做辅助约束 ^[raw/articles/openclaw-prompt-context-harness.md:77-79]。约束必须在不剥夺自主性的前提下生效，故"可控"必须是结构而非提示词。

OpenClaw 的结构性手段有三组。其一，全生命周期 Hook：before_prompt_build、before_tool_call、after_tool_call、压缩前后、消息收发共 7 个节点 ^[raw/articles/openclaw-prompt-context-harness.md:81-86]，其中 before_tool_call 用正则拦截错误参数、迫使模型重新发起 tool_call 修正 ^[raw/articles/openclaw-prompt-context-harness.md:87-89]，把约束转译成自我修正循环。其二，三层纵深沙箱：文件系统沙箱限制 Workspace 范围，命令执行沙箱提供白名单+Ask 人工确认+safeBins 豁免，网络沙箱白名单域名加防泄露 ^[raw/articles/openclaw-prompt-context-harness.md:90-93]，四类威胁收口 ^[raw/articles/openclaw-prompt-context-harness.md:94]。其三，强制例行项：HEARTBEAT.md 强制定期任务，BOOTSTRAP.md 强制身份确认与环境检查，高风险操作暂停等待人工指令 ^[raw/articles/openclaw-prompt-context-harness.md:95-98]。控制强度递增：观察→修正→否决，安全预算按风险分配。

### 层间补偿的四种失败模式

1. **用 Prompt 补 Context**：把全部文档塞进 System Prompt 以求"什么都知道"。渐进式披露正是对此的否定——Skill 全集常驻必然上下文爆炸，清单常驻、正文按需才是正解 ^[raw/articles/openclaw-prompt-context-harness.md:60-61]。
2. **用 Prompt 补 Harness**：只在安全准则模块里写"不要删除文件" ^[raw/articles/openclaw-prompt-context-harness.md:29]。提示词是请求而非强制，模型仍可能越权；真强制必须落在拦截或沙箱白名单上 ^[raw/articles/openclaw-prompt-context-harness.md:87-93]。安全准则适合做"引导"，不能做"边界"。
3. **用 Harness 补 Context**：对每次调用都人工确认。Ask 模式只用于命令执行沙箱 ^[raw/articles/openclaw-prompt-context-harness.md:92]，因为过度拦截会让自主 Agent 退化成逐步审批的 Workflow，违背主导权定义 ^[raw/articles/openclaw-prompt-context-harness.md:77-79]。
4. **用 Context 补 Harness**：把记忆召回当安全审计。双层 Memory 解决的是连续性 ^[raw/articles/openclaw-prompt-context-harness.md:71-74]，审计追溯需要 Hook 观察点与不可篡改日志，两者不可互换。

### 迁移判断：可搬与必须重建

原文结尾点明目的：理解设计哲学，迁移到自己的业务系统 ^[raw/articles/openclaw-prompt-context-harness.md:99]。按迁移成本排序：文件驱动的人格配置零成本可搬；渐进式披露需先有 Skill 清单结构；Hook 生命周期要求可插拔调用链，自研系统通常要重构主循环；沙箱收益取决于执行环境——若 Agent 已在容器内运行，应用层只需保留分级审批。这与 [[entities/from-agent-protocol-to-harness-skill]] 的"协议向上收敛为 Harness 能力"趋势一致，也与 [[entities/thin-harness-fat-skills]] 的"薄 Harness、厚 Skills"分工互证：三层分离做对了，各层才能独立演进。

## 实践启示
**1. 构建自己的"积木式Prompt库"** ^[raw/articles/openclaw-prompt-context-harness.md]
不追求一个完美的System Prompt，而是将23个模块按职责分离到独立文件。每个模块独立测试、独立版本控制。需要完整能力时全加载，需要轻量执行时只加载核心模块。这种思路比"一个巨大Prompt打天下"更易于维护和调试。 ^[raw/articles/openclaw-prompt-context-harness.md]
**2. 渐进式披露的上下文管理** ^[raw/articles/openclaw-prompt-context-harness.md]
任何长期运行的AI系统都面临上下文膨胀问题。OpenClaw的解法——默认只注入名称描述、任务需要时才读取完整Skill——可以迁移到自己的系统：建立"能力清单+按需加载"的文档机制，而不是把所有文档一股脑塞进上下文。 ^[raw/articles/openclaw-prompt-context-harness.md]
**3. 设计"人在环路"的触发条件** ^[raw/articles/openclaw-prompt-context-harness.md]
不是所有AI操作都需要人工介入。参考OpenClaw的分级策略：低风险操作（读文件、数据查询）直接执行；中风险操作（写文件、修改配置）用Hook做参数校验后执行；高风险操作（网络请求、系统命令）才暂停等待确认。提前定义分级标准，比事后打补丁更有效。 ^[raw/articles/openclaw-prompt-context-harness.md]
**4. 用文件沙箱替代代码沙箱** ^[raw/articles/openclaw-prompt-context-harness.md]
如果你的AI系统需要访问文件系统，不必实现完整的Linux容器隔离。可以学习OpenClaw的"严格限制Workspace访问范围"策略：在应用层定义可访问路径白名单，路径外访问直接拒绝。这比容器方案轻量得多，且足以应对大多数场景。 ^[raw/articles/openclaw-prompt-context-harness.md]
**5. Hook是调试AI的利器** ^[raw/articles/openclaw-prompt-context-harness.md]
before_tool_call阶段的参数校验不仅能防止错误，还能作为"AI行为观察点"。在这个节点记录AI的原始意图（tool name + arguments），可以帮助分析AI的思考路径，定位Prompt或Instruction的歧义点。 ^[raw/articles/openclaw-prompt-context-harness.md]

## 相关维度深度分析
- **[[entities/claude-code-prompt-context-harness]]**（飞樰）侧重 Claude Code 的 Prompt/Context/Harness 三维度，与本文同作者互补
- **[[entities/claude-code-agent-engineering]]**（SooKool）侧重 StreamingToolExecutor/主循环/压缩/小模型
- **[[concepts/openclaw-architecture]]**（800行架构）侧重 Tool/MessageBus/SubagentManager/REPL 主循环，与本文互补
- **[[concepts/hermes-agent]]** Hermes的Self-Evolving与OpenClaw的Memory机制对照

## 相关实体

- [[entities/agent-harness-context-management-working-set|Agent Harness 上下文管理：工作集视角]]
- [[entities/from-prompt-to-harness-claude-official|从 Prompt 到 Harness：最小实操指南]]
- [[entities/agent-memory-architecture-ruofei|Agent Memory 架构解析]]
- [[entities/claude-code-prompt-source-analysis|Claude Code Prompt 提示词体系源码解析]]
- [[entities/读完-claude-code-和-openclaw-的-memory-源码我对agent记忆需要向量数据库这件事产生了怀疑|Claude Code vs OpenClaw 记忆系统 — 向量数据库必要性反思]]
- [[entities/from-agent-protocol-to-harness-skill|From Agent Protocol to Harness Skill]]
- [[entities/agent-harness-architecture|Agent Harness 架构]]
- [[entities/agent-self-improvement-six-mechanisms|Agent 自我改进的六条路]]
- [[queries/agent-memory-system-design|Agent Memory System 设计指南]]
- [[entities/skillclaw|SkillClaw]]
- [[entities/hermes-skill-system-winty|Skill 系统：Agent 如何把经验沉淀成可复用能力]]
- [[entities/agent-architecture-harness-new-backend|Agent架构关键变化：Harness正在成为新后端]]
→ [[raw/articles/openclaw-prompt-context-harness|原文存档]] ^[raw/articles/openclaw-prompt-context-harness.md]

- [[entities/thin-harness-fat-skills|Thin Harness Fat Skills]]
- [[entities/hermes-agent-memory-system-vs-openclaw|Hermes Agent 记忆系统深度拆解]]
- [[entities/claude-code-deep-architecture-analysis|Claude Code 架构深度解析]]
- [[entities/agentcore-harness|AgentCore Managed Harness]]
- [[entities/cong-30-fen-zhong-shou-gu-agent-dao-harness-cheng-wei-xin-hou-duan|从 30 分钟手搓 Agent，到 Harness 成为"新后端"]]
- [[entities/harness-engineering-systematic-explainer|harness-engineering-systematic-explainer]]
- [[entities/claude-code-7-layer-memory-architecture|claude-code-7-layer-memory-architecture]]
- [[entities/ai-agent-engineer-capability-map|AI Agent 工程师能力地图]]
- [[entities/aliyun-end-to-end-business-requirements-agent-multica-2026|阿里云端到端业务需求专家 agent：multica 平台 + superai-* 技能集群 + tdd/pre-pus]]
- [[entities/fanling-company-as-agent-ai-org-reflection-v2|fanling company as agent ai org reflection v2]]
