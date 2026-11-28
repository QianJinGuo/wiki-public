---
title: "1. 定义你的输出（这是合约，不是建议）"
created: 2026-08-01
updated: 2026-11-28
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

> -> [[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md|原文存档]]

## 摘要

文章解读 FastAPI 之父 Samuel Colvin 的 Agent 框架 PydanticAI：既然 LLM 的概率采样本质决定了 prompt 无法保证输出格式（作者实测 prompt-only 输出结构化 JSON 跑 100 次完全合规率仅 73%，27 次失败中字段漂移 11 次、类型不对 9 次、嵌套缺失 7 次），正确解法是把 FastAPI 的"类型声明可执行"哲学搬进 Agent——用 result_type 声明 Pydantic 输出模型，框架自动校验、失败即发 ModelRetry 让模型重来。核心设计是泛型 Agent[DepsT, OutputT]：每次调用编译为三节点有向图——UserPromptNode（拼装 system prompt、注入输出 schema 与工具定义）、ModelRequestNode（封装 25+ provider，优先用 native structured output API）、CallToolsNode（两阶段 validator pipeline：Pydantic 校验失败发 ModelRetry 控制流信号，默认重试 1 次最多可配 5 次，配套 UsageLimits 硬截断防 token 失控）。文章给出踩坑经验（schema 过严让模型变笨、缺多 Agent 协作、UsageLimits 易被忽略）与选型对比（LangChain 哲学是"链"、CrewAI 是"团队"但多耗 15-20% token、PydanticAI 是"合约"），并提到 2026 年 1 月发布的 Monty Python-in-Rust VM 冷启动 6 微秒、任务成本从 2 美元降到 4 美分，PydanticAI v2.0 正在 beta（6 月 10 日 beta 7）。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md]

## 关键要点

- 问题根源：temperature + 概率采样 = 非确定输出，prompt 只能调概率分布、无法 guarantee 字段名与类型；实测 prompt-only 结构化 JSON 合规率 73%，每 4 次调用约 1 次炸下游
- 核心抽象 Agent[DepsT, OutputT]：DepsT 依赖注入进 RunContext（同 FastAPI 的 Depends，无全局状态）；OutputT 支持 Pydantic model、TypedDict、primitive、Union
- 三节点执行图：UserPromptNode（拼 prompt + 注入 schema/工具定义）→ ModelRequestNode（25+ provider 优先 native structured output，切换模型只改一个字符串）→ CallToolsNode（tool_call 循环 + final output 两阶段校验）
- ModelRetry 是控制流信号而非异常：把校验失败信息作为 RetryPromptPart 注回模型（"confidence 应为 float"），默认重试 1 次、最多 5 次；UsageLimits（request_limit + total_tokens）做硬截断
- 踩坑三条：核心字段用精确类型、辅助字段用 str 容错（过严 regex 让 LLM 分心凑格式）；PydanticAI 无多 Agent 协作（仅 agent_as_tool 串联），CrewAI 角色系统灵活但多耗 15-20% token 且社区报告过单次运行 $414 的失控案例
- 框架选型：单 Agent 输出接下游选 PydanticAI、多 Agent 角色协作选 CrewAI、复杂图编排选 LangGraph、OpenAI 生态绑定选 OpenAI Agents SDK；Pydantic 2026 年 2 月突破 10 亿下载，PydanticAI GitHub 17.6k stars（MIT）

## 深度分析

### 输出即合约：从"文本建议"到"逻辑约束"的范式翻转

文章最有价值的视角不是介绍又一个框架，而是指出行业默认解法的错位：Agent 输出不可靠时，主流反应是把 prompt（另见 [[concepts/prompt-engineering-fundamentals]]）写得像保险合同——加规则、加示例、加"请确保输出合法 JSON"，本质上是在用文本建议解决逻辑约束问题。概率采样决定了 prompt 只能调概率分布，无法 guarantee 字段名与类型，这解释了为什么同一套规则换个模型就失效。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] Samuel Colvin 的做法是把方向翻过来：Agent 输出应当像 API 返回值一样可预期，给模型一份格式合约，不按合约来就自动打回修正。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] 这条哲学在他八年的工程轨迹里一以贯之——FastAPI 用 type hints 校验请求输入（user_id 不是 int 就 422），PydanticAI 用 result_type 校验模型输出（不符合就 ModelRetry），同一条"类型声明可执行"原则覆盖了请求周期的两端。

### 类型参数即架构：DepsT 与 OutputT 的分工

对泛型签名 Agent[DepsT, OutputT]，这篇文章的解读更接近架构设计而非语法便利：DepsT 把数据库连接、API 客户端等依赖注入进 RunContext，与 FastAPI 的 Depends 同构，没有全局状态，测试时可整体替换；OutputT 则接受 Pydantic model、TypedDict、primitive 甚至 Union——Union 输出本身携带分支语义，模型在多个合约之间"选择"，校验器逐个尝试。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] 真正的杠杆在 Field 定义：Field(ge=0, le=10, description=...) 一条定义三处生效——IDE 类型检查、注入给 LLM 的 JSON Schema 提示、运行时 Pydantic 校验。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] 输出合约的成本是一次性的，收益却在开发、推理、验证三个环节同时兑现，这正是"定义时锁死形状"优于"运行时修 bug"的经济学。

### 三节点编译与 provider 无关性

每次调用编译成的三节点有向图不是运行时魔法，而是确定性流水线：UserPromptNode 负责拼装（system prompt + 输出 schema 注入 + 工具定义注入），ModelRequestNode 封装 25+ provider 并优先使用 native structured output API（OpenAI response_format、Anthropic tool_use 等），仅当 provider 不支持时才退化为 prompted JSON parsing；CallToolsNode 跑 tool-calling 循环（工具结果送回模型，模式参见 [[concepts/tool-use-patterns-ai-agents]]），final output 进入两阶段 validator pipeline。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] 两个设计点值得展开：其一，合约与模型选择完全解耦——切换 provider 只改一个字符串，result_type 不动，下游解析代码零改动；其二，优先 native structured output 意味着校验失败是异常路径而非常态，ModelRetry 默认重试 1 次、上限 5 次只是兜底，配合 UsageLimits 硬截断构成"自由度 + 硬边界"的工程习惯。作者以工厂在线质检作比：不是出货后抽检，而是每件产品都过质检传送带，不合格当场退回重做。类似的结构化输出合约思路，可对照 [[entities/microsoft-agent-framework-structured-output]] 的独立实践。

### 合约的边界：什么时候"一个 Agent 一件事"不够

PydanticAI 的短板同样出自哲学：它刻意不做多 Agent 角色协作，agent 之间只有 agent_as_tool 手动串联一种组合方式；五个 Agent 各自扮演角色、互相传递 context 的场景不是它的主场。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] 对照 CrewAI，角色系统（role/goal/backstory 每次请求都随请求发送）灵活但多耗 15-20% token，且缺少 UsageLimits 类保护，社区报告过单次运行 $414 的失控案例。多 Agent 协作模式（[[concepts/multi-agent-collaboration-patterns]]）的谱系里，四大框架路线分野清晰：LangChain 是"链"、CrewAI 是"团队"、LangGraph 是"图编排"、PydanticAI 是"合约"——合约路线输出最可靠但编排最弱，官方给出的补法是把 PydanticAI Agent 注册为 LangGraph 的 node，类型安全与图编排各取一半。^[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md] v2.0 beta 把方向定为更深的 multi-agent 支持与 durable execution，说明合约阵营正向编排侧扩张而非收缩。

## 实践启示

1. 先写 OutputT 再写 prompt：把期望输出形状先用 Pydantic Field + description 表达，格式约束全部交给 schema 注入，prompt 只承担任务语境与领域知识。
2. 核心字段精确类型、辅助字段 str 容错：枚举/float/int 锁死决策字段，摘要建议类字段放宽为 str——过严的 regex 约束会让模型把注意力耗在凑格式上，内容质量反降。
3. 给业务规则留 validator 位置：类型校验之上挂 @output_validator 处理语义规则（如满分但总结太短），ModelRetry 会把业务抱怨原样带回模型重新生成。
4. 第一天就设 UsageLimits：request_limit + total_tokens 硬上限先行，跑通后再按真实用量调高；重试风暴与 tool 循环失控时这是唯一的止损闸。
5. 合约与模型解耦：result_type 写进架构而不是绑死 provider，切换或降级模型只改一个字符串，下游系统零感知。
6. 多 Agent 需求外置：需要角色协作或复杂图编排时，用 agent_as_tool 串联或注册为 LangGraph node，不要在单 Agent 框架里硬造协作层。

## 来源

- 原文: [[raw/articles/2026-06-29-FastAPI-之父的-PydanticAI-是真的夯--数据STUDIO.md|1. 定义你的输出（这是合约，不是建议）]]
