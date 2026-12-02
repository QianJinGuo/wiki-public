---
title: "Agentic AI Infrastructure Practice Series 9: Context Engineering"
created: 2026-06-11
updated: 2026-12-03
type: entity
tags: [context-engineering, aws, bedrock, agentic-ai, llm, architecture, context-window, strands-agents]
sources: [raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering]
provenance_state: extracted
review_value: 5
confidence: 0.7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Agentic AI Infrastructure Practice Series 9: Context Engineering

→ [[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering|原文存档]] ^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

## 摘要

这是 AWS 官方博客"Agentic AI 基础设施实践经验系列"的第九篇，系统性地分析了 Agentic AI 时代上下文管理的范式转变。文章从传统聊天应用的简单上下文模型出发，论证了 Agent 系统中上下文复杂度的指数级增长，并结合 AWS Bedrock AgentCore 和 Strands Agents 展示了从上下文检索、处理到管理的完整框架。核心观点：**Context Engineering 不是 RAG 的升级版，而是 Agentic AI 时代独立的技术方法论，需要从架构层面系统性解决上下文窗口限制、成本压力、性能衰减和个性化偏好四大挑战。** ^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

## 核心要点

### 1. 从聊天到 Agent：上下文的质变

**传统聊天应用**的上下文模型极其简单：模型本身无状态，应用层维护对话历史，每次请求携带完整上下文。这是一个"消息队列"模式。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]


**Agent 系统**的上下文发生了结构性变化，新增了多个关键模块：^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

- 工具定义（Agent 需要知道自己能调用什么）
- 工具调用历史（每次请求参数和返回结果）
- 多步推理链
- 任务分解执行过程
- 多 Agent 协作状态

### 2. 上下文增长的量级

文章用一个具体例子说明了增长的量级：一个任务被分解成 10 个子任务，每个子任务需要调用 2 次工具。总上下文增长：^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]


```
1（任务分解思考）+ 10 × 4（2次调用 × 2条记录）= 41 条新增上下文记录
```

多 Agent 场景下，每个 Agent 持有完整上下文还要协作共享，总量呈倍增关系。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]


^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

### 3. 四大核心挑战

| 挑战 | 描述 | 影响 |
|------|------|------|
| **上下文窗口物理限制** | 即使超长上下文模型也无法一次加载 500 页 PDF | 功能受限 | ^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]
| **成本压力** | 定价与 token 数成正比，高频场景成本累积不可忽视 | 经济不可持续 |
| **性能/准确率隐性下降** | 更长上下文中模型更难聚焦关键信息 | 用户体验劣化 |
| **个性化偏好保存** | 多次访问时如何保存用户偏好并降低冗余 | 架构复杂度 |

### 4. 性能衰减的隐性陷阱

这是文章最具洞察力的观点：**当上下文 token 数增长时，成本线性增加，但性能（准确率）可能隐性下降**。这不是一个可以用"加大模型"或"扩展窗口"解决的问题——它是一个结构性矛盾，需要在架构层面做优化。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]


^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

## 深度分析

### 一次检索 vs 持续驻留

把 Context Engineering 当作"更好的 RAG"是误解：RAG 管理**静态知识**，它管理**运行时状态**。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

判据：**RAG 决定"检索什么、检索一次"；上下文工程决定"什么留在窗口里、留多久、何时离开"。**

| 维度 | RAG | Context Engineering |
|------|-----|---------------------|
| 管理对象 | 外部文档 | 运行时状态 |
| 数据特征 | 静态、结构化 | 动态、多类型、持续增长 |
| 核心操作 | 检索 + 注入 | 选择、压缩、缓存、共享、淘汰 |
| 优化目标 | 相关性 | 成本、延迟、准确率的多目标平衡 |
| 架构位置 | 数据层 | 系统层 |

差别可检验：前者产物是一次注入的文本，后者是每一步的窗口快照；Context Optimizer 在平均 50 步中持续决定压缩、丢弃、写记忆、回填。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

### 五个原语，各防一类故障

- **select** 只放入当前子任务需要的工具与片段，防窗口溢出；AgentCore Gateway 的语义工具搜索即此。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]
- **compress** 摘要、结构化、全文外置只留 metadata，防注意力稀释。
- **cache** 稳定前缀命中而非重算，防单位成本失控。
- **share** 按需传状态，用错方向即跨 Agent 泄漏。
- **evict** 显式移除被推翻的结论，防陈旧上下文中毒——一条过时"事实"比缺失更危险。

### 工作集：真正的设计单位

工作集是完成当前子任务必须同时持有的事实、工具输出与指令集合，是历史与记忆的投影而非历史本身。以它为设计单位会强制回答三个问题：进入条件、驻留期限、退出方式（摘要、外置、丢弃）。41 条记录的例子说明，不显式管理则工作集随子任务线性膨胀。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

工作集易失、任务作用域；长期记忆持久，只在检索时短暂进入。混淆二者是多 Agent 最常见的架构错误，见 [[concepts/working-set-vs-long-term-memory|工作集 vs 长期记忆]]。

### 参考实现的边界：AgentCore Memory + Strands

Strands 管会话内编排，三种策略是 evict 的三种取值：Null 全量保留、SlidingWindow 按轮次滑动并截断超长工具结果、Summarizing 按 summary_ratio 摘要并保留最近若干轮。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

跨会话挂 hooks：MessageAddedEvent 按 namespace（/users/{actorId}）检索注入，AfterInvocationEvent 写回。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md] AgentCore Memory 管存储：短期存会话事件，长期分偏好、语义事实、摘要三类，托管多租户隔离。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md] 参见 [[entities/strands-agents|Strands Agents]]。

分工：框架给原语与钩子，服务给存储与隔离，策略归开发者。

### Prompt Cache：前缀即契约

缓存读取单价约为标准输入的十分之一，Agent 输入输出比可达 100:1，命中率超 90% 时成本可降约 80%。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md] 杠杆不是"少说几句"，而是"前缀长且不变"。

Converse API 按工具配置、系统提示、消息历史、当前消息排列，顺序因此是架构决策。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md] cachePoint 表示"从此往前可复用"：易变内容插到前面，失效的是其后全部前缀——system prompt 顶部加日期，命中率可从 90% 掉到 0。做法是稳定块前置、缓存点后移，盯 cacheRead/cacheWrite 比值。参见 [[concepts/context-window-economics|上下文窗口经济学]]。

### 多 Agent：边界与交接契约

问题是共享什么形状：过度共享耦合成分布式单体，过度隔离则重复检索与失败。做法是把 handoff 定成契约，只传**目标**、**已定决策**、**产物引用**（路径与 ID）、**开放问题**。完整 transcript 是噪声；MCP、A2A、ANP 只解决传输，不解决"传什么"。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

测试：换掉上下文仍能正确执行说明边界划对；必须回读 transcript 才干活说明划错。参见 [[concepts/multi-agent-context-isolation|多 Agent 上下文隔离]]。

### 上下文即 Schema：失效与观测

上下文有版本、有类型、有 owner；有版本就要有回归：改一次提示或摘要比例，用固定任务集验证准确率。

四类失效：**poisoning** 错误事实进记忆被反复检索（坚持过时结论；写入校验+溯源）；**distraction** 上下文过长致偏离（答上一个问题；压缩+工作集重置）；**confusion** 指令或工具定义冲突（调用不存在的参数；工具语义过滤）；**clash** 多来源给出不同值（多轮摇摆；显式优先级）。

四者都不报错，只让准确率缓降，故可观测性是前提：每轮 token 与命中率、每任务成本与延迟、任务集准确率。最优是内点，而非"能塞多少塞多少"。^[raw/articles/agentic-ai-infrastructure-practice-series-nine-context-engineering.md]

## 实践启示

1. **把系统提示与工具定义冻结成缓存前缀**：为 system 与 toolConfig 各设一个 cachePoint，易变内容只放 messages 末尾；改动前缀后对比 cacheReadInputTokens / cacheWriteInputTokens，命中率跌破 80% 视为回归。
2. **给每个子任务显式声明工作集**：写下进入条件、驻留期限、退出方式三栏；子任务结束强制 evict，结论写回摘要、原始工具输出外置。
3. **按场景选对话管理策略**：客服类用 SlidingWindow（window_size 约 20），代码助手类用 Summarizing（summary_ratio 0.3、保留最近 10 轮），诊断与合规场景才用 Null。
4. **多 Agent 只传四元组**：目标、已定决策、产物引用、开放问题；用"换掉上下文还能否正确执行"检验契约完整性。
5. **把上下文当 schema 治理**：系统提示与记忆 namespace 定 owner 与版本，任何改动跑一次固定任务集，准确率下降即回滚。
6. **监控四个指标找内点**：每轮 token、每任务成本、P95 延迟、任务集准确率；画成本-准确率曲线取边际收益归零处，而不是把窗口填满。

## 相关实体

- [[concepts/context-engineering|Context Engineering]]
- [[entities/ai-coding-入门指南-如何更好地让ai真正帮你干活|AI Coding 入门指南]]
- [[concepts/harness-engineering-framework|Harness Engineering]]
- [[moc/memory-context-systems|MOC]]
