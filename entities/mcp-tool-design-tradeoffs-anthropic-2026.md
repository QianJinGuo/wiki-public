---
title: "MCP tool design: Practical approaches and tradeoffs"
created: 2026-07-10
updated: 2026-12-03
type: entity
tags: [mcp, tool-design, agent, claude, harness]
sources: [raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs]
confidence: 0.75
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# MCP tool design: Practical approaches and tradeoffs

> MCP tool design requires balancing expressiveness, safety, and discoverability. This article from AWS's blog covers practical patterns and tradeoffs in designing tools for Claude/MCP agents, addressing the core challenges of **bloat** (tool definitions consuming too much context) and **confusion** (poor tool choices leading to retries). ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

## 摘要

当 MCP（Model Context Protocol）工具表现不佳时，问题通常不在协议本身，而在工具设计。许多团队直接将现有 API 暴露给 Agent，期望 LLM 自行理解——这在简单场景下可行，但在复杂系统中经常导致调用失败、参数错误和重试消耗上下文。本文系统性地探讨了 6 种 MCP 工具设计策略，从简单的描述增强到完整的 Agent-as-Tool 架构，并通过一个 K-12 教育资源搜索的后端示例进行了对比验证。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

## 核心挑战：Bloat 与 Confusion

MCP 工具设计面临两个核心问题：^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

1. **Bloat（膨胀）**：工具定义每次调用都加载到 LLM 的上下文中，无论工具是否被使用。多个连接的 MCP 服务器可能会在用户提出一个问题之前就消耗大量上下文。随着上下文填满，LLM 的推理能力会下降。
2. **Confusion（混淆）**：当推理能力下降，LLM 做出更差的选择——调用错误的工具、选择不正确的参数。后续重试进一步加剧膨胀。工具之间的语义相似性、太多选项和模糊的命名也会加剧混淆。

**关键洞察**：解决 bloat 和 confusion 是**上下文工程（context engineering）**问题——塑造 LLM 看到的内容以及何时看到，从而产生更好的结果。改善两者中的任何一个都是一项复杂的平衡行为。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

## Key Design Dimensions

The article identifies several key dimensions in MCP tool design:^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

| Dimension | Spectrum | Tradeoff |
|-----------|----------|----------|
| **Tool granularity** | Fine-grained ↔ Coarse-grained | Fine-grained gives more control but increases planning overhead |
| **Parameter design** | Required ↔ Optional | Strict typing reduces errors but increases definition size |
| **Naming conventions** | Technical ↔ Natural language | Descriptive names help LLM understanding but add bloat |
| **Error handling** | Minimal ↔ Informative | Helpful errors guide retries but increase response size |

## 六种 MCP 工具设计策略详解

### V1: Raw Passthrough（原始透传）—— 反模式基线

将后端 API 直接暴露为 MCP 工具。工具定义包含 14 个参数，使用内部的字段名（如 `discipline`、`media_type`、`content_bucket`），一行文档字符串。LLM 完全不知道什么值有效——尝试输入 "quiz" 可能对应的是有效值 "Assessment"，"math" 可能字段期望的是 "Math"。每次错误选择都会触发重试，消耗更多上下文。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**成本真相**：V1 的基线 token 成本看起来最低，但 confusion 带来的重试 churn 使实际成本远高于表面。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]


### V2: Rich Descriptions（丰富描述）—— 最快见效

保持相同结构，零后端重构。文档字符串中列出每个字段的有效值和同义词映射。例如 `discipline` 显示 `Valid: Math, Science, Literacy/ELA…`，`media_type` 映射 `'quiz'/'test' → Assessment`。删除 3 个罕用参数，错误信息返回应添加哪些过滤器的指导。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**Tradeoff**：准确率立刻提升，但工具定义显著变大——每次调用都要支付这个成本，无论工具是否被使用。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]


### V3: Schema + Defaults（模式约束 + 默认值）—— 结构为王

重命名参数以匹配 LLM 的思维模式（`discipline` → `subject`，`content_bucket` → `resource_class`），通过 `Literal` 类型在 Schema 中直接约束有效值。设置合理的默认值（`language='en'`、`resource_class='Student Resource'`），将详细查询拆分到独立的 `get_resource_detail` 工具。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**优势**：Enum 在协议层面阻止了错误值，默认值意味着 LLM 只需要指定变化的部分。工具定义比 V2 更小——名称和 enum 完成了之前冗长描述的职责。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]


### V4: Lazy Loading with Restructuring（延迟加载）—— 精益基线

将 enum 和详细描述移到独立的工具中。搜索工具只保留简短的提示描述（如 `Subject area, e.g. 'Math', 'Science'`），新增 `get_taxonomy` 工具按需返回字段有效值和自然语言映射。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**亮点**：对于模糊查询，LLM 先调用 `get_taxonomy` 再搜索；对于明确查询，可以跳过 taxonomy 直接搜索。所有前置交互都不携带 taxonomy 的上下文成本。在多工具、复杂 schema 的环境中，这种节省会显著累积。Anthropic 报告这种方案可节省高达 85% 的 token。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

### V5: LLM Introspection（LLM 内省）—— 服务器端智能

增加一个由 Amazon Nova 2 Lite（或任选模型）驱动的 `introspect_query` 工具。它接收用户的自然语言问题，返回推荐的过滤值及其选择理由。例如 "TEKS-aligned content for kids working on dividing in middle school" → 推荐 `subject: Math`、`grades 6-8`、`state_standard: TX-TEKS`。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**Tradeoff**：为每次查询支付推理成本，但结果一致性显著提升——无论客户端使用什么模型，服务器端的 LLM 内省都使用经过测试的提示工程。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]


### V6: Agent-as-Tool（Agent 即工具）—— 最高控制

整个 MCP 服务器后端由一个 Strands Agents 代理驱动，对外暴露一个简单接口：`agentic_search_content(question: str)`。客户端 LLM 只需描述需求，服务器端的 Agent 处理 taxonomy 查询、搜索、详情检索和响应格式化，使用自己的内部工具（客户端 LLM 不可见）。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

**终极 Tradeoff**：最高基础设施成本 + 最高延迟，换取完全可控的行为一致性。对话历史跨调用持久化，支持自然的追问。切换客户端模型不影响结果质量。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]


## 策略对比总览

| 版本 | 方法 | 核心 Tradeoff |
|------|------|---------------|
| V2 | 丰富描述 | 准确率上升，定义变大 |
| V3 | Schema + 默认值 | 准确率上升，定义更小 |
| V4 | 重构 + 懒加载 | 基线最精简，增加额外轮次 |
| V5 | 服务器端内省 | 处理歧义，需支付推理成本 |
| V6 | Agent 即工具 | 直接控制，最高基础设施成本 |

^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

## 深度分析

### 上下文工程：Bloat 与 Confusion 是同一约束的两面

本文的核心判断是：MCP 工具设计不是协议缺陷，而是**上下文工程**问题——决定 LLM 看到什么、何时看到。Bloat 与 confusion 是一个正反馈环：定义常驻推高占用，占用削弱推理，错选与重试再把更多输出写回上下文。只朝"描述更清楚"一个方向用力，必然缓解 confusion 却加重 bloat。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:16-20]

这推翻了"不够就多给"的直觉：**更多上下文不等于更好上下文**，每个 token 都在与决策所需的注意力竞争。这与 [[concepts/context-engineering]] 及 [[entities/agent-harness-context-management-working-set|Agent Harness Context Management]] 一致：上下文工程是调度而非堆叠。

### 六级阶梯：每级修掉什么失败、引入什么成本

V1 到 V6 不是并列选项，而是一条**成本转移的阶梯**：每级把成本从"运行时重试"搬到定义体积、网络往返、服务器推理或基础设施上。

| 级别 | 修掉的失败 | 引入的新成本 |
|---|---|---|
| V1 原始透传 | 无（基线） | 错选→重试的 churn |
| V2 丰富描述 | 值域不明 | 定义常驻变大 |
| V3 Schema+默认值 | 猜值、必填项过多 | 一次契约重构 |
| V4 懒加载 | 定义过重 | 多一次发现往返 |
| V5 服务器内省 | 弱模型不一致 | 查询推理账单 |
| V6 Agent 即工具 | 跨客户端漂移 | 基础设施成本最高 |

V1 的基线成本具欺骗性：定义最小，但 "quiz" 对不上 "Assessment" 只能靠空结果反复猜。V2 零重构、最快见效，代价是有效值全塞进常驻定义。V3 反直觉地"准确率升、定义更小"，因为名称与 enum 接管了描述的职责 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:115-133]。V4 让明确查询跳过发现调用，只有模糊查询多一轮；V5 用小模型推理换跨客户端一致性；V6 把整条编排收进服务器 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:139-157]。没有版本全维胜出，选择取决于字段数、词表稳定性、延迟预算与跨客户端一致性 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:171]。

### Tool bloat 的五种形态与减法对策

原文把 confusion 来源归为三类：语义相似、选项过多、命名模糊 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:18]。bloat 至少有五种形态：**命名混淆**（`content_bucket` 要求模型懂内部约定）、**语义重叠**、**schema 噪声**（罕用字段稀释注意力）、**参数过多**，以及**过期示例**——描述里的值映射一旦与后端数据漂移，就从帮助变成误导。对症手段是减法：重命名到模型语汇、删罕用字段、把重叠工具拆成职责单一者、参数维持在 8 个左右或更少 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:40-45]。

"8 个或更少"不是审美偏好，而是**协议层约束**——约束契约形状，而非靠提示词提醒"尽量少用"。同理，用 `Literal`/enum 表达有限值域，与在描述里罗列有效值本质不同：前者让非法值在 schema 校验阶段被拒，后者只是请求模型自觉遵守 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:131-133]。提示词层是可忽略的概率引导，协议层是确定性的门；描述只应留给无法形式化的部分——用途、边界、反例。

### 错误信息是工具表面的一部分

"no results" 不给任何可操作信息；"search requires 2 or more terms" 精确指出下一次怎么改 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:34]。**一条指导性错误消灭一次重试往返，降低的是总上下文开销**。于是判据很直接：错误文本比一次失败重试便宜，就该写。

### Agent-as-Tool 是 MCP 的 Backend-for-Frontend

动机很直白：你无法控制哪个模型解读你的说明，为一个模型调好的描述可能让另一个困惑，穷举测试所有客户端模型并不现实 ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:57-59]。这正是 BFF 要解决的——消费方异构时（不同模型、上下文窗口、工具预算），让服务端持有编排与适配，对外只暴露稳定接口。V5 把"解释"做成 BFF，V6 把整条链路做成 BFF ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:63]。代价同 BFF：服务端承担推理成本与延迟，编排维护面转移到自己身上。

### 与 Skills 的收敛、与 harness 的分工及安全维度

Skills 被定位为"懒加载的客户端实现"：本地文件只在相关时读入，分发成本更低；软肋是**无法保证需要时真被加载，也无法保证安装后不被改动** ^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md:53]。它与 MCP 侧懒加载收敛，但分歧清晰：Skills 是客户端可编辑的提示资产，MCP 工具是协议级能力——前者灵活，后者可验证。[[entities/anthropic-mcp-revisited-tool-search-code-orchestration]] 与 [[concepts/harness-tool-design-evolution]] 正展示这两条线在 Anthropic 内部的合流。

文章未正面讨论安全，但 V5/V6 顺带给出被低估的收益：服务器持有解释与编排，天然成为可校验、可过滤的关口，异常调用意图在触达后端前被拦下——这常是企业选它的真实理由。


## 实践启示

1. **从 V2 开始，不要从 V1 开始**：即使是最简单的最优化——改进文档字符串、提供有效值列表、添加指导性错误信息——也能显著提升准确率。这是零后端重构的"最低果实"。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

2. **用 Enum 替代 Description**：对于有限值字段，使用 Schema 层面的 `Literal`/`Enum` 约束比在描述中列出有效值更可靠、更精简。Enum 在协议层面阻止错误，无需 LLM 自行"猜测"映射关系。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

3. **将罕用信息移出基线上下文**：高复杂度、低使用频率的字段定义应该通过独立的发现工具延迟加载，而不是塞在每次调用都加载的工具定义中。这是减少 bloat 最有效的手段。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

4. **工具参数控制在 8 个以内**：AWS Prescriptive Guidance 推荐的参数上限，超过此数量应拆分工具或使用结构化输入。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

5. **为多客户端场景选择 V5/V6**：如果您的 MCP 服务器会被不同配置的客户端（不同模型、不同上下文窗口）调用，服务器端推理层能保证一致的行为体验，值得为之支付推理成本。

6. **错误信息是工具设计的一部分**：返回"no results"让 LLM 只能继续猜测；返回"search requires 2 or more terms in query"则精确指导下一次尝试。好的错误信息减少重试轮次，间接降低 bloat。^[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs.md]

## 相关实体

- [[entities/conardli-skills-7k-star-open-source-agent-2026|ConardLi Skills 开源项目]]
- [[entities/hermes-agent-operator上手-把一个-agent-养成可运营系统-若飞|Hermes Agent 上手]]
- [[entities/agent-harness-context-management-working-set|Agent Harness Context Management]]
- [[concepts/harness-engineering-framework|Harness Engineering 框架]]
- [[entities/claude-code-checkup-feature-boris-cherny-2026|Claude Code /checkup 功能]]
- MCP 协议生态系统

→ [[raw/articles/mcp-tool-design-practical-approaches-and-tradeoffs|原文存档]]
