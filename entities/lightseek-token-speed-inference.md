---
title: "TokenSpeed: A Speed-of-Light LLM Inference Engine for AI Agents"
type: entity
name: "TokenSpeed: A Speed-of-Light LLM Inference Engine for AI Agents"
description: LightSeek Foundation 开源的 LLM 推理引擎，专为 Agentic 工作负载设计，通过编译器建模、高性能调度器、KV 缓存安全复用和分层内核系统实现光速推理。
review_value: 7
sources: [raw/articles/lightseek-tokenspeed]
review_confidence: 7
review_verdict: strong
stars: 4
source: newsletter
source_url: ""
ingested: 2026-05-08
updated: 2026-12-04
created: 2026-05-10
tags: [llm, inference, engineering, mla, blackwell, agentic, open-source, kv-cache, scheduler, tokenspeed]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# TokenSpeed: A Speed-of-Light LLM Inference Engine for AI Agents

## 摘要

**TokenSpeed** 是 LightSeek Foundation 开发的开源 LLM 推理引擎，专为 Agentic 工作负载（如 [[concepts/ai-coding-agent-from-helloworld-to-production|Claude Code]]、Codex、Cursor 等 Coding Agent）从第一性原理设计。其核心创新包括：编译器支持的并行建模机制、C++/Python 混合的高性能调度器、编译时 KV 缓存安全管理、可插拔分层内核系统，以及与 SMG 集成的低开销 CPU 请求入口。在 NVIDIA Blackwell 上，TokenSpeed 对标 TensorRT-LLM，在 Coding Agent 场景下 Pareto 前沿全面领先约 9-11%。^[raw/articles/lightseek-tokenspeed.md]

## 核心要点

### 为什么需要专门的 Agentic 推理引擎？

Agentic Coding 已从 Demo 阶段进入规模化生产。Claude Code、Codex、Cursor 等系统产生了海量 token 需求，推动了数十 GW 级数据中心建设。在这个规模下，推理编排效率至关重要——即使 GPU 吞吐量的小幅提升，也能在整个生产集群中转化为显著的容量节省。 ^[raw/articles/lightseek-tokenspeed.md]

Coding Agent 的推理负载特征与传统 LLM 服务截然不同：^[raw/articles/lightseek-tokenspeed.md]

- **上下文长度**：常规超过 50K tokens
- **多轮对话**：单次会话往往跨越数十轮
- **延迟敏感**：生成速度直接影响用户体验
- **目标函数**：最大化每 GPU TPM（tokens/minute），同时保持每用户 TPS（tokens/second）下限（通常 70 TPS，有时 200+ TPS）

### 四大核心组件

#### 1. 编译器建模层（Modeling Layer）

采用**局部 SPMD**（Single Program, Multiple Data）设计，在性能和可用性之间取得平衡：^[raw/articles/lightseek-tokenspeed.md]


- 开发者在模块边界指定 I/O 放置注解（placement annotations）
- 轻量级静态编译器自动生成所需的集合操作（collective operations）
- 消除手动实现通信逻辑的需要
- 支持异构加速器

#### 2. 高性能调度器（TokenSpeed Scheduler）

**控制平面与执行平面解耦**：

- **控制平面**（C++ 实现）：有限状态机 + 类型系统，在编译时而非运行时强制安全的资源管理。请求生命周期、KV 缓存资源、重叠时序通过显式 FSM 转换和所有权语义表示
- **执行平面**（Python 实现）：保持开发效率，支持更快的特性和更低的认知负担

关键设计：KV 缓存状态转移和使用在编译时验证，正确性由可验证的控制系统而非约定来保证。 ^[raw/articles/lightseek-tokenspeed.md]

#### 3. 可插拔分层内核系统（TokenSpeed Kernel）

将内核从核心引擎中分离，作为一等公民的模块化子系统：^[raw/articles/lightseek-tokenspeed.md]


- 可移植的公共 API
- 集中式注册和选择模型
- 有组织的实现
- 可扩展的异构加速器插件机制
- 精选依赖
- 统一的快速迭代基础设施

**TokenSpeed MLA（Multi-head Latent Attention）** 是亮点之一：^[raw/articles/lightseek-tokenspeed.md]

- **Prefill 内核**：二进制版本使用 NVIDIA 内部调优参数微调 softmax 实现，在所有五种典型 Coding Agent prefill 工作负载上超越 TensorRT-LLM
- **Decode 内核**：将 q_seqlen 轴折叠到 head 轴以更好填充 BMM1 M tile，提升 Tensor Core 利用率（在某些用例中 num_heads 较小）
- **已被 vLLM 采纳**：TokenSpeed MLA 已合并到 vLLM 主线

#### 4. SMG 集成

与 PyTorch SMG（Static Memory Graph）集成，提供低开销的 CPU 侧请求入口点。^[raw/articles/lightseek-tokenspeed.md]


## 深度分析

### 为什么 Agentic 推理需要一台专用引擎

通用推理栈的核心抽象——请求无状态、上下文短、吞吐优先——是为传统 ChatBot 与搜索类流量设计的，而 Coding Agent 的负载画像几乎在每个维度上都与之相反：上下文常态超过 50K tokens，单次会话跨数十轮，生成速度直接构成用户体感，且多数公开基准无法完整刻画这种行为。^[raw/articles/lightseek-tokenspeed.md:38] TokenSpeed 团队把这组差异提炼成一条明确的目标函数：**最大化每 GPU TPM，同时守住每用户 TPS 下限**——通常 70 TPS，部分场景要求 200 TPS 以上。^[raw/articles/lightseek-tokenspeed.md:38] 这是带硬延迟约束的吞吐优化问题：TPS 跌破下限，"盯着 Agent 逐字产出代码"的体验即告失败；只保 TPS 不拉 TPM，则无法消化 [[concepts/ai-coding-agent-from-helloworld-to-production|Agentic Coding]] 带来的海量 token 需求——原文明确指出单 GPU 吞吐的小幅提升在整个生产集群上会转化为可观的容量节省。^[raw/articles/lightseek-tokenspeed.md:30]

这决定了专用引擎的立足点不是"把通用引擎实现得更好"，而是**优化目标本身不同**。原文明确表示，在 Agent 工作负载与通用负载的收益不一致之处，TokenSpeed 会刻意偏离 TensorRT-LLM（当前 Blackwell 上的 SOTA）的做法。^[raw/articles/lightseek-tokenspeed.md:39] 它的验收标准是 Pareto 曲线：以 TPS/User 为横轴（延迟）、TPM/GPU 为纵轴（吞吐），扫并发描出整条曲线再与对手逐点比较——通用栈很少把"每用户 TPS 下限"写进调度与内核优化的目标函数里。

目标函数的每一项都会向下游传导。TPS 下限是硬约束，意味着单纯堆大 batch 的吞吐策略不可行——batch 越大，每用户生成越慢；而 TPM 上限又要求尽可能填满 GPU，两者只能靠更精细的调度与更快的内核同时逼近。传统引擎报告往往只对齐其中一个指标：要么报峰值吞吐（大 batch、忽略尾部延迟），要么报单请求延迟（batch 1、忽略集群经济学）。Pareto 曲线之所以成为验收标准，正是因为它拒绝用单一数字总结性能，而把"每档延迟下能榨出多少吞吐"完整呈现；配套地，基准配置随引擎一起开源在仓库的 test/agentic_benchmark 路径下，对比结论可按相同脚本复验，而非仅存于博客图片。^[raw/articles/lightseek-tokenspeed.md:39]

评估方法同样是为 Agent 定制的：团队与 EvalScope 合作，用 SWE-smith traces 而非公开基准做评估，理由是它们贴近生产 Coding Agent 流量；用短上下文基准得出的结论会系统性误导 Agent 场景的优化方向。^[raw/articles/lightseek-tokenspeed.md:38] 对实践者的启示是：评估推理方案时先检查基准 trace 是否来自真实 Agent 流量，否则数字没有决策价值。

把规模变量放回公式，还能解释为什么这个领域在 2026 年集中爆发。原文给出的背景是：Claude Code、Codex、Cursor 等系统获得海量用户采纳，产生异常庞大的 token 量，为满足增长而兴建的数据中心需要数十 GW 级电力、背靠数千亿美元投资。^[raw/articles/lightseek-tokenspeed.md:29] 在这个量级上，推理编排效率是少数还存在数量级改善空间的环节——模型训练的一次性成本已定，而 serving 效率按月按 fleet 复利：9-11% 的吞吐差在千卡集群上等于省出近百卡的永久容量，足以覆盖一个引擎团队的全年成本。这解释了为何多家头部厂商愿意为两个月工期投入跨公司的联合工程。

### 编译器建模层：把并行从"手写通信"变成"边界上的声明"

建模层采用局部 SPMD（Single Program, Multiple Data）设计：开发者只在模块边界标注 I/O placement，轻量级静态编译器在模型构建时自动生成所需的集合通信操作，免除手工实现通信逻辑。^[raw/articles/lightseek-tokenspeed.md:33] 关键在"局部"二字：它不追求全自动并行搜索这个通用难题，而是把工程师对并行的判断保留在模块边界这一抽象层级，编译器只做机械但易错的通信代码生成——性能与可用性的平衡点被显式放在这里，而非依赖运行时的自动切分启发式。^[raw/articles/lightseek-tokenspeed.md:33]

通信生成发生在模型构建期，意味着执行计划在运行前完全确定：不存在运行时并行策略搜索的开销与不确定性。调度器随后在此契约上叠加编译期验证的 overlap 时序（见下节），两层的静态假设相互咬合。对比之下，依赖运行时自动切分的方案把并行决策推迟到请求到来之后，优化空间更大，但可预测性更差——TokenSpeed 选择可预测性优先，这与它"在权衡更优处偏离 TensorRT-LLM"的总体姿态一致。^[raw/articles/lightseek-tokenspeed.md:39]

对 Agent 工作负载，编译器建模的真正价值是**跨组件联合调优变得便宜**。实测最优部署配置是 Attention TP4 + MoE TP4——attention 与 MoE 使用不同的并行度，这种混合并行结构在手写通信的世界里意味着每种组合都是一份独立的通信实现与调试负担；有了 placement 注解加编译器生成，扫并发、扫配置、找 Pareto 前沿就退化为常规系统实验。^[raw/articles/lightseek-tokenspeed.md:41] 这也直接回应了已知短板：原文坦承"多数公开基准无法完整刻画 Agent 行为"^[raw/articles/lightseek-tokenspeed.md:38]，而可自动重配的建模层正是复验这类非标负载的工具前提。异构加速器支持同样在这一层被显式纳入：placement 注解与自动集合通信生成不绑定单一厂商的通信实现，AMD Triton 的平台协作与 GPT-OSS on AMD 的模型优化都建立在该层的结构空间之上，这对避免单供应商锁定的团队是比事后移植内核更关键的设计位置。^[raw/articles/lightseek-tokenspeed.md:52]

把建模层与调度器放在一起看，TokenSpeed 的方法论是完整的"编译器建模"路线：模型的并行被编译器建模（SPMD 加 placement 注解），调度器的资源安全同样被编译器建模（FSM 加类型系统，见下节）。decode 时序、attention 内核执行、通信插入都发生在构建/编译期而非运行期——传统上散落在运行时的不确定性（通信时机、资源所有权、重叠时序）被前置为可静态验证的约束。这也是它敢自称"建模 decode/调度/attention 于一体"的底气：三者共享同一套编译期假设，而不是各优化各的。

### 调度器：C++ 控制平面与编译时 KV 缓存安全

调度器把控制平面与执行平面解耦：控制平面用 C++ 实现为有限状态机，与类型系统配合，把 KV 缓存的状态转移与使用约束**在编译时而非运行时**强制执行；请求生命周期、KV 缓存资源、重叠时序都通过显式 FSM 转换与所有权语义表达，"正确性由可验证的控制系统而非约定来保证"。执行平面保留 Python，以维持研发效率、更快的特性迭代与更低的认知负担。^[raw/articles/lightseek-tokenspeed.md:34]

这个取舍值得展开。Agent 会话是**长寿命的有状态请求**：一个会话跨数十轮，KV 缓存要在轮与轮之间存活、转移、复用；任何一轮的调度失误（块被复用却未转移所有权、overlap 时序竞争）都直接产生错误输出而非显式崩溃，这类 bug 在运行时极难归因。把所有权语义编码进 C++ 类型系统后，"KV 块何时归谁、何时可复用"成为编译器可以拒绝的非法状态，引擎因此敢于做激进的连续批处理与重叠调度——安全性不再依赖开发者记住约定，而是由类型系统兜底。^[raw/articles/lightseek-tokenspeed.md:34]

原文把三类资源同时纳入 FSM 表达：请求生命周期、KV 缓存资源、重叠时序。^[raw/articles/lightseek-tokenspeed.md:34] 第三项常被忽略：让不同执行阶段的等待相互隐藏的重叠时序是性能的关键，也是竞态的高发区——时序对象的创建、消费、失效如果只靠注释约定，几乎必然在快速迭代中腐化。TokenSpeed 把它提升为类型系统中的一等公民，等于把"谁在什么时候允许碰哪个时序对象"也交给编译器裁决。为什么不用纯 Python 实现？因为类型级保证需要静态类型系统；为什么不全用 C++？因为推理引擎的执行逻辑迭代极快，Python 的研发效率与低认知负担对研究者更友好。^[raw/articles/lightseek-tokenspeed.md:34] 这是一次刻意的双层妥协：把"正确性"和"迭代速度"分别交给最擅长的工具。

执行平面保留 Python 还有更深一层理由：执行平面的高频改动对象是采样与生成逻辑本身。贡献者名单中"语法与采样（Grammar and sampling）"是独立条目，而采样策略与语法约束正是 Agent 流量的关键杠杆——与代码生成强相关的语法约束采样直接决定 Agent 产出的可执行性。^[raw/articles/lightseek-tokenspeed.md:51] 把这部分留在 Python 层，等于把最常变的维度放在最易改的层。值得记录的是风险面：MLA 与调度器等核心模块的署名集中在 NVIDIA、Mooncake 等少数机构的具体工程师名下（如 MLA 两位、调度器三位）^[raw/articles/lightseek-tokenspeed.md:51]，Bus factor 是评估这个年轻引擎供应链韧性的必查项，好在多家共建的格局天然提供了接续力量。这个分层账最终成立：C++ 控制平面沉淀不变式，Python 执行平面吸收变化，变更成本被精确地放在变化频率最高的地方。

对连续批处理与 Agent 会话状态的交互，这套设计的含义是：批处理决策可以更激进，因为会话的 KV 资源边界在编译期已经封闭；长多轮上下文的复用（见下节）不会引入悬垂引用。控制平面/执行平面分离还意味着**变更半径的分离**——影响正确性的调度核心被冻结在高保证的 C++ 层，研究者的 Python 执行平面可以快速迭代而不触碰安全边界。这一模式可迁移到任何长寿命有状态请求的系统（Agent 网关、会话存储、多轮工具编排）；更广的优化背景参见 [[concepts/inference-optimization|LLM 推理优化]]。

### KV 缓存与长上下文：前缀复用是 Agentic 场景的第一性优化

细读性能章节会发现一个反复出现的限定词：五个典型 prefill 工作负载全部是"带长前缀 KV 缓存的 prefill"，投机解码 decode 工作负载（batch 4/8/16）同样全部带长前缀 KV 缓存。^[raw/articles/lightseek-tokenspeed.md:42] 这暴露了 Coding Agent 推理的真实结构：每一轮输入等于系统提示加仓库上下文加前面几十轮历史再加少量新增内容，"prefill"的大部分工作是在重新处理早已算过的前缀。前缀 KV 缓存的复用效率因此直接决定 TPM/GPU——它是 Agent 场景的第一性优化对象，而非锦上添花。

TokenSpeed MLA 的两个内核优化都要放在这个背景下理解。Prefill 侧：二进制版本内核使用 NVIDIA 内部调优参数微调 softmax 实现，在全部五个典型 Agent prefill 工作负载上超过 TensorRT-LLM 的 MLA。^[raw/articles/lightseek-tokenspeed.md:42] Decode 侧：把 q_seqlen 轴折叠进 head 轴以填满 BMM1 的 M tile——因为 Agent 的投机解码用例中 num_heads 往往很小，head 轴不足以喂饱 Tensor Core；配合其他优化，典型 decode 工作负载延迟相对 TensorRT-LLM **几乎减半**。^[raw/articles/lightseek-tokenspeed.md:42] 这是典型的"负载画像驱动内核设计"：先确认 Agent decode 的真实形状（小 head 数、长前缀、投机解码），再针对形状重排计算，而不是做与负载无关的通用微调。

还有一层架构选择值得点出：被重点优化的 Kimi K2.5 与 DeepSeek V4 都是 MLA（Multi-head Latent Attention）架构模型。^[raw/articles/lightseek-tokenspeed.md:52] MLA 通过潜在向量压缩 KV 缓存，天然契合长上下文场景——上下文越长，KV 体积对显存与带宽的挤压越严重。引擎、内核与模型架构三层在同一个负载假设（超长上下文、多轮、前缀复用）下对齐，是 TokenSpeed 与"先有引擎再适配模型"的传统路径最本质的区别。

系统层面的 KV 安全（上一节）与内核层面的前缀复用（本节）互为前提：只有编译时保证了 KV 块所有权与状态转移的正确性，跨轮、跨请求的前缀复用才敢做激进调度；只有复用真正命中，50K 以上上下文的多轮会话才能在 70 TPS 下限之上跑出高 TPM。KV 管理在通用讨论中常被当作实现细节，TokenSpeed 的证据链说明它恰恰是 Agentic 引擎的主战场，也是 [[concepts/inference-optimization|LLM 推理优化]] 议题里权重最高的一块。

### 可插拔内核层的经济学：一次优化、两个生态受益

内核层被设计为独立于核心引擎的一等模块化子系统：可移植的公共 API、集中式注册与选择机制、有组织的实现、面向异构加速器的可扩展插件机制、精选依赖、统一的快速迭代基础设施。^[raw/articles/lightseek-tokenspeed.md:35] 这份清单本质上是把内核当作**有独立生命周期与消费者的产品**来治理，而不是引擎源码树里的私有函数。最直接的证据：TokenSpeed MLA 已被 [[entities/vllm|vLLM]] 主线采纳合并。^[raw/articles/lightseek-tokenspeed.md:35]

而动态 batching 的经济性在 Agent 负载下变得更微妙：解码阶段占比远高于短上下文负载，解码又是典型的访存受限（memory-bound）阶段，吞吐由有效 batch size 决定，而有效 batch size 被两条线同时挤压——显存里膨胀的长前缀 KV 占据驻留容量，压低可并发会话数；TPS 下限压低单请求可接受的排队延迟。更快的 decode 内核直接放松这两条约束（同样显存能驻留更多会话、同样 TPS 下限允许更深队列），因此"decode 延迟几乎减半"^[raw/articles/lightseek-tokenspeed.md:42] 对集群 TPM 的贡献是超线性的：它同时抬高并发上限与调度自由度，而非仅缩短单个请求的等待。这也是为什么 TokenSpeed 把 MLA decode 内核单独列为核心优化而非通用内核微调。

注册与选择模型同样重要：集中式 registry 意味着同一 API 下可以按硬件与工作负载挑选最优实现，Blackwell 专用内核与 AMD 实现并存而互不污染。"精选依赖"直指生产化痛点——推理引擎的内核依赖链一旦失控，生产加固的成本会成倍上升。结合"统一的快速迭代基础设施"，内核层的完整闭环是：改一个内核、跑统一基准、出对比数字、合并、再经由公共 API 与 registry 外溢给整个生态。^[raw/articles/lightseek-tokenspeed.md:35]

这改变了内核优化的投资回报模型：同一个 Blackwell MLA 内核，闭源引擎里只服务自家部署，而这里的实现同时惠及 vLLM 的庞大用户面；反过来，上游采纳也让 TokenSpeed 的负载特定技巧（q_seqlen 折叠、softmax 微调）成为社区事实标准的一部分，摊薄后续异构硬件适配的边际成本。对评估推理引擎的团队，"内核层是否可插拔、优化是否会回流上游"应进入选型标准。

### 生态位与竞合：SMG 入口、TensorRT-LLM 与 vLLM

SMG（Static Memory Graph）集成为引擎提供低开销的 CPU 侧请求入口点。^[raw/articles/lightseek-tokenspeed.md:32] 在数十 GW 集群的叙事下，这个组件容易被低估：入口路径的 CPU 开销决定单个前端节点能承载多少并发 Agent 会话，是与 TPM/GPU 同样按 fleet 放大的常数项。分布式运行时集成 NVIDIA Dynamo，基准框架用 EvalScope——引擎把外围组件交给生态，自己收敛在建模、调度、内核三个核心层。^[raw/articles/lightseek-tokenspeed.md:53]

与 TensorRT-LLM 的关系是教科书级的竞合：一方面在 Blackwell 上把后者当作 SOTA 逐点对比，Pareto 前沿全面占优——batch size 1 最小延迟快约 9%，100 TPS/User 附近吞吐高约 11%；^[raw/articles/lightseek-tokenspeed.md:41] 另一方面在致谢中明确承认许多优化"受 TensorRT-LLM 启发"，包括 one-CUDA-graph 优化与前向 pass 优化，并感谢 Triton、FlashInfer、SGLang、vLLM 等更广的开源推理社区"抬高了生产级 LLM 服务的天花板"。^[raw/articles/lightseek-tokenspeed.md:45] 竞争者与被致谢者高度重叠，说明推理栈各层的竞合是常态而非例外。

对使用者而言，这组信号的选型含义是具体的：负载跑在 NVIDIA Blackwell 上且可接受较新引擎，TokenSpeed 的 Pareto 数字可直接用作基线；停留在 vLLM 生态，其 MLA 内核已上游可用，能直接复用一部分同源优化；深度绑定 TensorRT-LLM，则值得检查自己的 trace 是否覆盖 50K 上下文、多轮、长前缀的真实形状——原文正是声称在这些维度上"存在更优权衡"才选择偏离。^[raw/articles/lightseek-tokenspeed.md:39] 通用引擎未必输在峰值，而可能输在目标函数从未为你的负载形状调过。

### 成熟度与协作时间线读出的信号

时间线本身有信息量：开发始于 2026 年 3 月中旬，发布这篇性能预览时引擎与内核"仍在积极开发中"，生产级加固计划在未来一个月内完成，且"未来数周还有大量 PR 会合入"。^[raw/articles/lightseek-tokenspeed.md:37] 换言之，9-11% 的 Pareto 优势是在开工约两个月的工程时间内取得的，尚未包含生产加固；PD 分离（Prefill-Decode 分离）支持仍在清理中，作者预告将有专门续篇——这几乎明示了下一波性能增幅的来源，也提示当前数字是单机（非分离）部署下的结果。^[raw/articles/lightseek-tokenspeed.md:40] 对依赖 PD 分离形态（prefill/decode 资源画像异质、前缀大量共享）的部署，当前数字还不能直接外推，应把 PD 续篇列为跟踪项。

协作名单的广度同样值得读：NVIDIA DevTech、AMD Triton、Qwen Inference、Together AI、Mooncake、LongCat、FluentLLM、EvalScope、NVIDIA Dynamo 多方共建，算力支持来自 OpenAI、NVIDIA、AMD、Verda、Nebius。^[raw/articles/lightseek-tokenspeed.md:44-46] 贡献者名单按子系统划分——调度器、内核、建模、MLA、语法与采样、MoE、VLM、分布式运行时、投机解码、AsyncLLM 与 SMG、指标、基准——覆盖面远超单一内核项目的规格，说明项目按完整引擎立项；对两个月工期而言，这个覆盖面的交付速度本身就是多方协作（每方出人出算力）成立与否的信号。^[raw/articles/lightseek-tokenspeed.md:51] 模型优化线（Kimi K2.5 speed-of-light、Qwen 3.6、DeepSeek V4、GPT-OSS on AMD、Minimax M2.7）则提示：引擎与头部模型厂商的协同调优是常态，选型时应确认自己的模型在优化名单上。^[raw/articles/lightseek-tokenspeed.md:52]

## 实践启示

1. **推理优化是 Agent 落地的关键瓶颈**：选择 LLM 服务商或部署方案时，推理延迟应作为核心评估维度，尤其在 Coding Agent 场景
2. **MLA 内核优化价值巨大**：对于使用 DeepSeek V4、Kimi K2.5 等 MLA 架构模型的场景，TokenSpeed MLA 可带来显著的延迟降低 ^[raw/articles/lightseek-tokenspeed.md]
3. **编译时安全 > 运行时检查**：将资源管理约束编码到类型系统中，可以在不牺牲性能的前提下保证正确性
4. **控制平面/执行平面分离是好模式**：C++ 控制平面保证正确性，Python 执行平面保持灵活性，这种分离适用于其他高性能系统
5. **关注 PD 分离支持**：TokenSpeed 的 PD（Prefill-Decode）分离支持正在开发中，这将是下一个重要的性能提升点
6. **开源推理引擎的竞争格局**：TensorRT-LLM、vLLM、SGLang、TokenSpeed 形成四方竞争，用户应根据工作负载特征选择

## 相关实体

- [[entities/nvidia-agentic-systems-extreme-co-design|NVIDIA Agentic Systems Co-Design]]
- [[concepts/ai-coding-agent-from-helloworld-to-production|Agentic Coding]]
- [[concepts/inference-optimization|LLM 推理优化]]
- [[entities/vllm|vLLM]]
- [[moc/llm-research-frontiers|MOC: LLM 研究前沿]]
