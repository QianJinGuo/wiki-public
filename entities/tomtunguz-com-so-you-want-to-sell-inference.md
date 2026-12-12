---
title: "So You Want to Sell Inference"
created: 2026-06-25
updated: 2026-12-12
type: entity
tags: [inference, business, ai-infrastructure, tom-tunguz, economics, llm, cloud, pricing, value-based-pricing]
source: "[[raw/articles/tomtunguz-com-so-you-want-to-sell-inference]]"
sources:
  - raw/articles/tomtunguz-com-so-you-want-to-sell-inference
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# So You Want to Sell Inference

## 摘要

Tom Tunguz 深入分析 LLM 推理市场的商业经济学。核心论点：AI 增长最快的公司要么在卖推理，要么在转售推理。但推理转售是**零毛利业务**——本质上是支付通道而非软件公司。文章系统性地拆解了三种定价策略：cost-plus markup、value-based pricing、cost optimization，并指出 **value-based pricing 是唯一可持续的模型**。^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

## 核心要点

### 三种定价策略

#### 1. Cost-plus Markup

在推理成本之上加价：^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

- **原理**：客户价格 = 推理成本 × 1.3（30% 毛利）
- **前提**：harness（产品、工作流、UX）必须足够好，才能证明溢价合理
- **致命缺陷**：客户会将你的价格与 raw API 对比，然后绕过你
- **趋势**：随着推理 commoditize，markup 向零压缩

这是最简单的模型，但也是最脆弱的。本质上是**支付处理器 + 仪表板**。^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]


#### 2. Value-based Pricing

按结果收费：^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

- **原理**：按解决的 ticket 数、完成的任务数、生成的报告数收费——创造价值的一个比例
- **案例**：Sierra 只在 agent 解决 ticket 时收费，失败不收费
- **案例**：Devin 卖 Agent Compute Units（ACU），不是 token——与 Databricks、Snowflake 的 credit 模型相同
- **优势**：毛利与推理成本**完全解耦**，客户看不到你的推理成本
- **持久性**：这是真正的软件商业模式

#### 3. Cost Optimization

降低推理成本以扩大毛利：^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

- **Model routing**：根据任务复杂度路由到不同模型（战术性，可复制）
- **Caching**：缓存重复查询的推理结果（战术性，可复制）
- **Distillation**：用 frontier 模型生成训练数据，蒸馏到 sub-8B 参数的专有小模型（**可防御**）

Distillation 是唯一可持续的优化策略：生产流量通过 frontier teacher 模型，蒸馏到学生模型，部署在便宜硬件上。最终你拥有竞争对手无法复制的专有模型。^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]


### Bring Your Own Key 的影响

当客户自带 API key 时：^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

- **Cost-plus 崩溃**：客户在云账单上看到原始推理成本，markup 变成可见的税
- **Value-based 存活**：客户直接付推理费，为你为结果付费
- **Optimization 存活**：客户带 key 不带引擎，你收平台费

结论：**卖平台，不卖 token**。^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]


### 董事会应该问的问题

每个推理转售业务的董事会都应该问：**你在运行哪种定价模型？**^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md]

- Cost-plus = 带仪表板的支付处理器
- Value-based = 软件公司

答案决定了你在构建什么。

## 深度分析

### The Payment-Rail Trap: why reselling inference has no durable margin

Tunguz's opening diagnosis: a company that resells inference at cost is "a payment rail, not a software company."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:13] Inference trades at transparent token prices, so a reseller who merely forwards tokens is doing interchange — moving value and taking a spread. Payment clearing survives on that spread because it is regulated and network-locked; inference resale has no such moat — switching costs are one environment variable away, and every provider runs a competing first-party storefront. So "how do you keep 30 points of gross margin or more?"^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:15] is a category question: the margin must come from a layer the token provider cannot replicate, and only three places can hide it — markup above the inference line, optimization below it, or pricing decoupled from the line entirely.

### Reading the chart: two lines and a missing third

The article's diagram encodes the argument in two curves. The solid line (cost-plus) rides a constant ~30% above the inference cost line — it moves only where the inference line moves, inheriting every price war beneath it. The dotted line (optimization) starts near that line and falls away from it "as the engine compounds"^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:21] — delivered cost of $0.70 per dollar of raw inference, widening margin without touching customer price. The crucial observation is the absence: value-based pricing is "not on the chart — decoupled from the inference line entirely."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:21] Cost-plus and optimization are mechanics; value-based is a business model. Precedent agrees: compute (datacenters → IaaS → price wars → value in PaaS/SaaS) and storage (disk → S3 → platform layer) both ran this path, and inference is running it a third time — value lands in the layer above the commodity, though inference remains the "first derivative" powering the stack.^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:13]

### Harness: product surface versus wrapper

The harness — product, workflow, and UX around the model — must "be superior enough to justify a premium."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:23] This aligns with [[concepts/harness-engineering-framework|Harness Engineering]] and [[concepts/harness-as-product-surface|harness as the product surface]]. Yet the same paragraph refutes itself: cost-plus "caps willingness to pay at the inference cost," and the customer "compares your price to the raw API & routes around you."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:23] A harness that merely wraps adds cost; one that solves a specific problem creates value the raw endpoint cannot. The test is whether it changes what the customer is buying: tokens mean the markup is a visible tax; completed work means the price is judged against human labor and legacy software, not the token meter.

### BYOK as the litmus test

BYOK removes information asymmetry rather than adding a feature. When the customer supplies their own key, raw inference cost appears on their own cloud bill — the markup becomes "a visible tax on something they already buy," and they route around it.^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:31] Cost-plus dies outright. Value-based survives — the customer pays inference direct and pays you for the outcome; so does optimization — they "bring the key, not the engine" while you charge a platform fee for making their budget go further.^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:31] The survivors are exactly those whose value proposition never referenced the token price: "you sell the platform, not the token."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:31]

### Distillation: the only defensible cost strategy

The article grades the optimization levers by copyability. Routing and caching are "tactical & copyable" — table stakes within quarters. Distillation is "defensible for a while."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:27] The mechanism: run production traffic through frontier teachers, distill into a proprietary sub-8B student, deploy on cheap hardware — "a proprietary model competitors can't replicate, at a fraction of the cost."^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:27] It is defensible because the student is trained on your traffic distribution: a competitor can copy the technique but not the data, which turns [[concepts/model-distillation-compression|model distillation]] from a cost cut into a moat. It also pairs with value-based pricing: work-based pricing drives volume, volume feeds the teacher-student loop, the loop widens margin.

### Sierra and Devin: two blueprints for decoupling price from cost

The two cases are the archetypes. [[entities/sierra-hyper-tau-bench-agents-that-build-agents|Sierra]] charges per resolved ticket and zero for failures^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:25]: the customer buys outcomes, failed attempts are the vendor's cost, and incentives align — every point of resolution-rate improvement flows to vendor margin. Risk shifts to the vendor, which makes the offer credible to buyers and the margin durable. [[entities/devin-fusion-multi-model-harness-cognition|Devin]] sells Agent Compute Units rather than tokens^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:25] — the same abstraction Databricks and Snowflake use with credits to decouple pricing from raw compute; ACU keeps a consumption metric legible while hiding the mapping to underlying inference, preserving pricing power as models change. Both share the decisive property: "the customer buys work & never sees your inference cost"^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:25] — margin decoupled from the inference line, and "Durable."

### The board question and the investor heuristic

The closing question for any inference-reselling business: which pricing model are you running? Cost-plus is "a payment processor with a dashboard"; value-based is software.^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:33] As an investment filter: pure resale is zero-margin and uninvestable; cost-plus wrappers compress toward zero as inference commoditizes; value-based platforms are the durable software business; the strongest position pairs value-based pricing with distillation — revenue decoupled from token prices AND a proprietary asset competitors cannot buy. One sentence — "the answer determines which one you're building"^[raw/articles/tomtunguz-com-so-you-want-to-sell-inference.md:33] — is the cleanest due-diligence question in AI infrastructure today.

## 实践启示

- **定价策略**：如果你在卖推理，立即转向 value-based pricing
- **Distillation**：投资专有小模型的能力，这是可防御的竞争优势
- **Harness 设计**：确保你的 harness 创造价值而非仅增加成本
- **BYOK 策略**：支持客户自带 key，但确保你的价值不依赖于 markup
- **指标选择**：用业务指标（resolved tickets、completed tasks）而非技术指标（tokens）定价

## 相关实体

- [[concepts/harness-engineering-framework|Harness Engineering]] — harness 的价值与陷阱
- [[entities/agentcore-harness|AgentCore]] — 平台层产品的定位参考
- Inference Economics — 推理经济学的更广泛讨论
- Sierra — value-based pricing 的案例
- Devin — ACU 定价模型的案例
- Model Distillation — cost optimization 的核心策略

→ [[raw/articles/tomtunguz-com-so-you-want-to-sell-inference|原文存档]]
