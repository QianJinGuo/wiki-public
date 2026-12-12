---
title: "Design Patterns for AI Agents 2026：4 大执行模式 + 5 步选型决策树 + Reflection 完整 Demo"
created: 2026-05-20
updated: 2026-12-07
type: entity
tags: [agent, design-pattern, architecture, llm, harness, 2026, react, plan-and-execute, reflection, multi-agent, agentscope, decision-tree, 5-step-selection, dialog-agent, self-critique, frontend-t]
sources: [raw/articles/design-patterns-for-ai-agents-2026, raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026]
confidence: high
provenance_state: inferred
review_value: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Design Patterns for AI Agents 2026：4 大执行模式 + 5 步选型决策树 + Reflection 完整 Demo

→ （无原始来源） 

## 核心内容
### 主流架构模式
2026 年 Agent 架构已经收敛到若干成熟模式：    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
**ReAct 循环模式**      ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
Thought → Action → Observation 循环，仍是大多数单步任务的基础范式    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
**Plan-and-Execute 规划执行模式**      ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
先由 Planner 生成完整或部分计划 (DAG/步骤列表)，再由 Executor 按序执行，支持 Replanning ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
**Harness 模式**      ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
将 Agent 与工具/知识库/验证器解耦，通过配置而非代码组合能力    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
**多 Agent 协作模式**      ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
角色分解 + 消息传递 + 结果聚合，解决复杂任务分解    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
**Reflection 反思/自评估模式**      ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
完成单步或整体任务后，Agent 对自身输出进行批判性评估 (Self-Critique)，识别错误/不足并迭代优化，常配合 Verifier/Critic 模块。**适合对质量/准确性要求极高、可容忍多次迭代与延迟的任务**。^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

### 新兴模式
2026 年新出现的设计模式：    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

- **Meta-Agent**：Agent 负责调度和路由子 Agent
- **Memory Graph**：结构化记忆与向量记忆的混合架构
- **Constitutional AI Guardrails**：内置原则约束而非外部过滤
- **Tool Contract**：工具接口版本化与契约测试 

### 工程实践要点
| 模式 | 核心价值 | 失败模式 |    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
|------|----------|----------|    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| ReAct | 简单可解释 | 长程推理丢失 |    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Harness | 可配置性 | 配置复杂度 |    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Multi-Agent | 任务分解 | 协调死锁 |    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Meta-Agent | 动态路由 | 路由震荡 |    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

## 深度分析
1. **Harness 模式正在成为 Agent 架构的"操作系统层"**。传统的 Agent 实现将工具调用、知识检索、输出验证都耦合在 prompt 和代码中；Harness 模式将这些能力抽象为可配置组件，Agent 本身变成声明式描述而非过程式代码。这一转变使得 Agent 的能力升级可以从"重写 Agent"变为"更新 Harness 配置"，大幅提升迭代效率。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
2. **Multi-Agent 协作模式从"固定流水线"演进到"动态组织"**。2025 年的 Multi-Agent 主要是固定角色（研究员、写作、审核）的顺序 pipeline；2026 年的新模式允许 Agent 根据任务动态决定角色数量、协作拓扑和消息协议。这带来更高的灵活性的同时，也引入了协调复杂性和通信开销的新挑战。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
3. **Constitutional AI Guardrails 标志着"内置约束"取代"外部过滤"的范式转移**。传统的安全方案是在输出后加一层内容过滤器（被动防御）；Constitutional AI 将安全原则编码进 Agent 的推理过程本身（主动约束）。这不仅提升安全性，还减少了后置过滤器带来的延迟和假阳性问题。2026 年这一模式已从研究进入生产部署阶段。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
4. **Tool Contract 的引入解决了 Agent 与工具集成的版本兼容问题**。当工具 API 发生 Breaking Change 时，依赖该工具的 Agent 可能集体失效。Tool Contract 模式为每个工具定义版本化的接口契约，配合契约测试（Contract Testing）确保 Agent 与工具版本的兼容性。这对大规模 Agent 部署的企业场景尤为重要。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
5. **四模式并非互斥，而是可组合的"控制流原语"**。前端 T 站明确指出 ReAct、Plan-and-Execute、Reflection、Multi-Agent "并非互斥，而是解决不同复杂度、不同约束条件任务的设计范式，实际系统中常组合使用"。从互补关系表可以抽象出四者的正交性：ReAct 提供**动态控制流**（边推理边行动）、Plan-and-Execute 提供**先验结构**（DAG 计划 + Replanning）、Reflection 提供**质量反馈回路**（Self-Critique 迭代）、Multi-Agent 提供**并发与专业化**（角色分工 + 交叉验证）。典型组合如：主 Agent 用 ReAct 决策、子 Agent 专业化执行；Plan 后每步接 Reflection 评估，作为 Replanning 的触发条件；ReAct 每步后接 Reflection 以避免错误累积。理解这种正交性后，选型问题就从"四选一"变成"按需叠加哪几层"，也解释了为何 [[entities/agent-orchestration|Agent 编排]]框架都以这四种原语为基本构造块。
6. **Reflection 的成本结构与失败模式需要显式护栏**。从 AgentScope Demo 可以量化 Reflection 的代价：每轮迭代 = 一次 Generator 生成 + 一次 Critic 评估，token 成本至少翻倍，且 Critic 的评估标准本身也要消耗大量 prompt；`max_iters=3` 的硬上限是必要的成本熔断，而非可选参数。其失败模式有三：一是**共谋偏差**——Generator 与 Critic 若共用同一模型，模型的系统性盲区会被自己放过，Self-Critique 沦为形式；二是**指标应试**——当评估标准可被 Generator 直接"应试"（如字数、关键词覆盖），score 提升并不等于真实质量提升；三是**反馈遗忘**——迭代 prompt 必须显式携带历史草稿与历史意见（Demo 中 `历史草稿` + `历史意见` 字段正是为此），否则后期迭代会震荡或丢失早期约束。Critic 返回结构化 JSON（score/issues/suggestions/passed）是保证反馈可解析、可审计的关键设计。
7. **选型决策树的工程化落地：把"问句"变成可观测指标，把"单次判定"变成"运行时策略"**。5 步决策树的判据在落地时必须转为可度量信号："步骤是否可提前明确"需要前置任务分类器或人工 review 通道；"容错率 <5%"应挂接到在线评测集；"延迟 <3s / Token 预算"应转化为 SLO 预算监控。更重要的是，决策树在原文中是静态的一次性判定，而生产系统中的第 5 步（资源约束触发降级：关闭 Reflection、砍掉多角色）本质是**运行时熔断策略**而非设计期选择——同一系统应在高峰期降级运行、低谷期恢复全量模式。工程上建议把决策树固化为 Harness 的声明式配置：每个 Agent 声明其模式组合与触发阈值，使模式切换成为配置变更而非代码重写。
8. **模式迁移的反模式：从 ReAct "跳级"直上 Multi-Agent**。最常见的迁移反模式是把"效果不好"归因于模式太简单，直接从 ReAct 跳到 Multi-Agent，而根因往往是 prompt 质量差、工具契约不清晰或上下文管理缺失——这些在 Multi-Agent 中不但不会消失，还会被放大为协调死锁与路由震荡（对应工程实践要点表中的失败模式），把单点调试问题升级为分布式调试问题。正确路径是沿决策树逐级引入：先 ReAct 验证任务可行性 → 确认步骤可固定后迁移 Plan-and-Execute 换取可审计性 → 质量不达标再加 Reflection → 最后才为跨领域并行引入 Multi-Agent。每次升级都应保留降级开关，并验证新模式的失败模式（而非收益）是否可控。这一逐级路径与 [[entities/twelve-agent-design-patterns-yunduojun-datastudio|12 Agent 设计模式底层逻辑]]中"模式复杂度应与任务复杂度匹配"的原则一致。

### 模式即编排层契约
Demo 揭示支持度梯度：ReAct 有开箱 `ReActAgent`^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md:47-80]；Plan-and-Execute 需手工编排两 DialogAgent^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md:82-101]；Reflection 是用户态循环函数、Generator/Critic 只差 sys_prompt^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md:103-125]——四模式差异在编排层而非模型，同一 qwen-max 可扮演任何角色。

### 决策树的提问顺序即优先级
先结构性、再反应性，先质量后规模，资源约束是末位一票否决的降级出口^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md:127-149]；第3问"否"分支给出终点"单代理+简单Prompt"；第5问可推翻上游结论，决策树自带运行时降级语义。

## 实践启示
1. **新 Agent 项目从 Harness 模式入手，而非从零实现 ReAct 循环**。直接使用 Agent SDK（如 LangChain Agents、LlamaIndex Agent、AutoGen）的 Harness 层，可以快速获得工具调用、知识检索、对话管理等基础能力，将开发精力聚焦在核心业务逻辑上。只有当现有 Harness 无法满足需求时，才考虑自定义实现。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
2. **Multi-Agent 协作的首选拓扑是"星型"而非"网状"**。星型拓扑：中央调度 Agent 负责任务分解和结果聚合，子 Agent 各自独立执行子任务。网状拓扑中每个 Agent 都可以直接与其他 Agent 通信，虽然更灵活但容易产生循环依赖和状态不一致。建议先用星型拓扑验证业务流程，再根据需要升级到网状协作。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
3. **为所有外部工具实现 idempotency（幂等性）保证**。Agent 的重试机制会导致同一 tool_call 被多次执行。幂等工具设计（携带 request_id、结果缓存、状态判断）可以防止重复操作导致的副作用。2026 年的 Tool Contract 规范已将 idempotency 列为必须项而非推荐项。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
4. **Memory Graph 的实现优先于向量存储的直接使用**。很多团队直接从向量数据库查询历史对话作为 Agent 记忆，但这种方式缺乏语义关系的推理能力。建议先建立实体-关系图结构存储重要事实（实体、事件、结论），再用向量存储作为图查询的补充检索通道。这种混合记忆架构在长程任务中的表现显著优于纯向量方案。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
5. **在生产环境部署前，必须定义 Agent 的行为边界（Boundary）而非仅定义能力（Capability）**。Capability 描述 Agent 能做什么，Boundary 描述 Agent 不应该做什么或何时应该拒绝。Constitutional AI Guardrails 提供了原则驱动的边界定义方法。将"不应该"转化为"在什么条件下应该"的结构化规则，比单纯在 prompt 中说"不要做 X"更可靠。    ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

## 相关实体
- [[entities/code-as-agent-harness-survey|Code as Agent Harness 综述]]
- [[entities/cong-30-fen-zhong-shou-gu-agent-dao-harness-cheng-wei-xin-hou-duan|从 30 分钟手搓 Agent，到 Harness 成为"新后端"]]
- [[entities/harness-engineering-让-coding-agent-可靠完成长程任务-v2|Harness Engineering: 让 Coding Agent 可靠完成长程任务]]
- [[entities/agent-harness-architecture-deep-dive-aksahy|Agent Harness 解析：智能体架构深度拆解]]
- [[entities/from-agent-protocol-to-harness-skill|From Agent Protocol to Harness Skill]]
- [[entities/agent-memory-architecture-ruofei|Agent Memory 架构解析]]
- [[entities/martin-fowler-ai-rd-harness-nondeterminism|Martin Fowler AI 研发 Harness：非确定性承重层]]
- [[entities/ai-native-时代-研发组织何去何从|AI Native 时代 —— 研发组织何去何从]]
- [[entities/long-running-agent-ralph-loop-handover-harness-ruofei|长周期 Agent 详解：从 Ralph Loop 到可接管 Harness]]
- [[entities/agent-reliability-context-drift-tool-hallucination|Agent Reliability: Context Drift & Tool Calling Hallucination]]
- [[entities/从多智能体编排到ai自主决策资损防控体系的架构演进|从多智能体编排到AI自主决策：资损防控体系的架构演进]]
- [[entities/deepseek-v4|DeepSeek-V4深度拆解：一篇论文同时做了五件大事]]
- [[entities/harness-engineering-long-term-agent-tasks|Harness Engineering：让 Coding Agent 可靠完成长程任务]]
- [[concepts/transformer-architecture|Transformer Architecture]]
- [[concepts/agent-backend-unification|Agent 与后端统一架构]]
- [[queries/harness-peer-review-framework|Harness Design Peer Review Framework]]

- [[entities/thin-harness-fat-skills|Thin Harness Fat Skills]]
- [[entities/agent-principle-architecture-engineering-practice|你不知道的 Agent 原理架构与工程实践]]
- [[concepts/harness-engineering-framework|Harness Engineering 框架]]
- [[entities/ai-agent-engineer-capability-map|AI Agent 工程师能力地图]]

- [[moc/multi-agent-coordination|MOC]]
## 第 2 来源：前端 T 站 4 模式选型决策树（2026-06-07）

tabzhan / 前端T站 2026-06-07 发布的 4 执行模式对比 + 5 步选型决策树 + AgentScope 3 完整 Demo — 补齐了第 1 来源（综合设计模式概览）**只列模式不教选型** 的缺口。 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

> **作者提示**："内容由AI生成" + 决策树参考其他博主分享。

### 5 步选型决策树

``` ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
1 任务步骤是否可提前明确？ ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   ├─ 是 → 走 Plan-and-Execute (流程固定、易审计) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   └─ 否 → 进入 2 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

2 下一步是否高度依赖实时环境反馈？ ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   ├─ 是 → 走 ReAct (边做边看、动态探索) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   └─ 否 → 进入 3 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

3 对输出准确性/合规性要求是否极高？(容错率 <5%) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   ├─ 是 → 引入 Reflection (生成→评估→迭代) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   └─ 否 → 单代理+简单Prompt即可 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

4 任务是否跨多个专业领域？或需并行处理/角色分工？ ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   ├─ 是 → 升级为 Multi-Agent (角色化协作) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   └─ 否 → 保持单代理架构 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

5 资源约束是否严格？(延迟<3s / Token预算有限 / 无专职AI运维) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   ├─ 是 → 降级：ReAct 或 轻量 Plan，关闭 Reflection/多角色 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
   └─ 否 → 按上述匹配执行 ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
``` ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

### 5 个关键阈值

| 阈值 | 触发模式 | 含义 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
|------|---------|------| ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| 步骤可提前明确 | Plan-and-Execute | 流程固定易审计 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| 下一步依赖实时反馈 | ReAct | 边做边看 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| 容错率 <5% | Reflection | 高质量需求 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| 跨多领域 | Multi-Agent | 角色化分工 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| 延迟 <3s / Token 受限 | 降级 | 资源约束 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

### AgentScope 3 完整 Demo

#### Demo 1: ReAct — 天气查询
关键配置：`ReActAgent`, `max_iters=5` (ReAct 最大循环次数) ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
工具：`get_weather(city) -> ToolResponse` ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

#### Demo 2: Plan-and-Execute — 查询+建议
- Planner (DialogAgent) 输出 JSON 数组计划：`[{"step":1, "tool":"工具名", "input":"参数"}]`
- Executor (DialogAgent) 严格按计划逐步调用工具

#### Demo 3: Reflection — 产品文案迭代
- Generator Agent：产品文案专家，<100字描述
- Critic Agent：严格主编，评估标准 (提及容量/材质/智能功能/目标人群; <100字; 专业有吸引力)
- Critic 返回 JSON：`{"score": 0-10, "issues": [], "suggestions": "...", "passed": true/false}`
- `run_reflection(task, max_iters=3)`：生成→评估→解析反馈→迭代

### 4 模式互补关系

| 模式 | 与其他组合 | 组合场景 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
|------|----------|---------| ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| ReAct | + Multi-Agent | 主 Agent 用 ReAct 决策，子 Agent 专业化执行 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Plan-and-Execute | + Reflection | Plan 后每步 Reflection 评估，Replanning 触发条件 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Reflection | + ReAct | ReAct 每步后接 Reflection，避免错误累积 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]
| Multi-Agent | + Plan-and-Execute | Planner 协调者 + Executor 角色群 | ^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]

### 与第 1 来源的关系

- **第 1 来源**（综合设计模式，2026-05）：7 大模式 (4 主流 + 4 新兴) + 4 条工程实践要点 + 5 条实践启示
- **第 2 来源（本篇，2026-06）**：4 执行模式详解 + 5 步选型决策树 + 3 完整 AgentScope Demo + 4 模式互补关系

两个来源构成"模式概览 → 选型决策"完整闭环。^[raw/articles/react-plan-execute-reflection-multi-agent-selection-guide-frontend-t-2026.md]