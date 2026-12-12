---
title: "Client-Side Load Balancing at a Million Requests Per Second"
created: 2026-06-25
updated: 2026-12-11
type: entity
tags: ["load-balancing", "distributed-systems", "performance", "engineering", "infrastructure"]
provenance_state: inferred
source: "[[raw/articles/zalando-client-side-load-balancing-million-rps]]"
confidence: 0.8
review_value: 8
review_confidence: 8
review_recommendation: strong
review_stars: 4
sources:
  - raw/articles/zalando-client-side-load-balancing-million-rps
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Client-Side Load Balancing at a Million Requests Per Second

Zalando 在百万 RPS 级别的客户端负载均衡工程实践，从服务发现到连接管理的完整技术栈。^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


## 核心内容

![Image 1: Client-Side Load Balancing](https://img01.ztat.net/engineering-blog/posts/2026/06/images/cslb-consistent-hash-load-balancing-after.png?imwidth=1320#previewimage)^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


Our busiest API ran its high-volume internal traffic through the cluster's shared edge ingress load balancer. For years we could never be sure whether a latency spike came from our own code or from reusing that shared edge router internally.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


In a [previous post](https://engineering.zalando.com/posts/2025/03/event-driven-to-api.html), we described how we built Zalando's Product Read API (PRAPI), serving millions of requests per second with single-digit-millisecond latency across 25 European markets. Every product page, search result, and checkout depends on it. A brief degradation has measurable impact on sales, resulting in high performance and availability requirements. The low latency is achieved through consistent-hash routing: [Skipper](https://github.com/zalando/skipper), the cluster's edge load balancer, routes the same product ID to the same pod(s), helping to leverage pod-local caches in the underlying application. The routing infrastructure for this API matters.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


On launch, Skipper handled both edge routing and the internal traffic between our batching and single-get components. It was always my intention that client-side load balancing (CSLB) would replace the latter, and I had hoped it would be a fast-follow. But Skipper was fast, adding only a couple of hundred microseconds to each request, and the team was understandably reluctant to introduce significant change to a working system. Over the years, as incidents accumulated where the root cause was never quite clear (Skipper, or PRAPI?), it became harder to ignore the structural problem. For a single batch-of-100 request, PRAPI had a 100x exposure to Skipper. When Skipper sneezed, PRAPI got the flu.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


Some of those incidents, it would later turn out, were neither Skipper nor PRAPI. But we had no way to see that until we owned the routing decision, and the detailed logs that came with it.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


## Skipper and the Fan-Out Problem

Skipper is Zalando's open-source Kubernetes ingress controller and HTTP router. It handles edge load balancing brilliantly: consistent-hash routing, bounded load protection, fade-in for new pods. We contributed key features to Skipper ourselves, including [minimising cache loss during scaling](https://github.com/zalando/skipper/issues/1712) and [preventing overload from hyped products](https://github.com/zalando/skipper/issues/1769). We still use Skipper for all single-product GET requests today.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


The problem was our batch endpoint. PRAPI's product-sets component unpacks a single batch request into up to 100 parallel downstream calls to individual products pods. Each of those 100 calls transits Skipper. Skipper adds only a couple of hundred microseconds per hop, but a batch waits on up to a hundred of those hops at once, so its latency tracks the slowest of the hundred, not the typical one. And Skipper is shared infrastructure: we run on the same fleet as the rest of our cluster, on a global configuration we inherit rather than set.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


![Image 2: Product-sets fan-out diagram](https://img01.ztat.net/engineering-blog/posts/2026/06/images/cslb-consistent-hash-load-balancing-before.png?imwidth=1320#center)^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


Product-sets fan-out through the ingress load balancer^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


During incidents, we could never be certain whether latency spikes originated in Skipper or in our own code. It sat in the hot path of every request, we did not run it, and we could not cleanly separate its behaviour from ours. Even when Skipper was fast, that shared fate was the problem.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


We decided that for high fan-out internal traffic, the routing decision should live inside the calling process itself. Edge traffic, where Skipper excels, should stay exactly where it is. We were not replacing Skipper; we were graduating the internal fan-out path to a client-side load balancer that runs inside the process.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


![Image 3: Direct routing diagram](https://img01.ztat.net/engineering-blog/posts/2026/06/images/cslb-consistent-hash-load-balancing-after.png?imwidth=1320#center)^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


Product-sets routing directly to products pods^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


## Building the Same Hash Ring

We did not need client-side balancing in the abstract, we needed the exact same ring as Skipper, in our own process. The most critical constraint was therefore hash parity. During migration, both Skipper and our client-side load balancer would route requests to the same pool of products pods. If the hash rings disagreed, a product that Skipper routes to pod A might be routed to pod B by our library. That would split caches and double DynamoDB load, exactly the opposite of what we wanted.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


We implemented the same algorithm Skipper uses: [xxHash64](https://github.com/zalando/skipper/blob/master/loadbalancer/algorithm.go) on a configurable virtual-node ring. Each endpoint URL is placed at 100 positions on a 64-bit hash ring, matching Skipper's default. When a request comes in, the product ID is hashed and a binary search on the ring finds the nearest endpoint clockwise.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


This means that adding or removing an endpoint remaps only about 1/N of keys, minimising cache churn. And because both Skipper and our library use the same hash function and the same number of virtual nodes, they produce identical rings for the same set of pods. A bank of unit tests pins this down: they assert our ring places the same keys on the same endpoints as Skipper's algorithm for any pod set, and run on every build, so a later change cannot silently drift from Skipper. We confirmed it held in production too, during the canary: cache hit ratios stayed identical on both paths.^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


We wrote it as a standalone, framework-free JVM module with the long-term intention of lifting it out of this service. Its only real dependency is a small zero-allocation hashing library, for the xxHash64 that matches Skipper; everything else, the ring, the occupancy accounting, the bounded-load ^[raw/articles/zalando-client-side-load-balancing-million-rps.md]


## 深度分析

### 扇出放大的尾部数学

低扇出下单跳几百微秒几乎不可见；扇出却把尾部延迟变成结构性成本。product-sets 把一个 batch 请求拆成最多 100 个并行调用，每路都过 Skipper，batch 的完成时间由最慢一路而非典型一路决定。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:21-21] 一阶估算：单跳 1% 概率踩尾时，100 路并行至少一路踩尾的概率为 1−0.99¹⁰⁰≈63.4%；即便完全独立，batch 完成时间中位数也落在单跳分布约 99.3 分位。共享基础设施进一步击穿独立性——Skipper 的抖动同时作用于全部 100 跳，尾部相关性把 63% 推向必然。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:13-13] 优化铁律：压单跳均值的收益被扇出稀释，有效杠杆只有消除共享跳本身。

### 设计空间的排除法

PRAPI 的低延迟依赖一致哈希缓存亲和：同一 product ID 稳定落到同一 pod。传统方案逐一被排除：DNS/VIP 只工作在实例级，无法以请求内容为哈希键，TTL 惰性跟不上 pod 级拓扑；而一致哈希环要求 pod 增减只重映射约 1/N 的键，缓存搅动才最小。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:41-41] 共享 L7 代理能做 per-key 哈希但代价是扇出放大；设计空间只剩一个合法点——把环放进调用进程：per-key 路由、无共享跳、pod 级实时发现（watch 而非轮询、2 秒去抖）三约束同时满足。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:47-49] 排除法论证更有解释力：CSLB 不是更快的负载均衡器，而是唯一同时满足三约束的放置位置。

### 过滤链模式的移植

Skipper 的能力来自过滤链架构，一致哈希、bounded load、fade-in 都是链上可组合的过滤器。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:19-19] 团队没有抛弃这套机制，而是把每个过滤器重写为库内组件。代表是 fade-in：Skipper 的概率预过滤器会把新 pod 预热成 fade 完成后未必服务的商品；N-ring 方案让每次扩容生成旧环的超集环，按 t^2.5 曲线 30 秒内独立淡入，pod 在所有环中位置相同，淡入期收到的流量恰好等于稳态将服务的流量，缓存只预热"对"的商品。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:112-131] 可复用判断：迁移共享基础设施要迁移的是机制语义而非部署位置。

### 负载信号的三次迭代

in-flight 是瞬时快照：分不清每秒跑完一千次 1ms 缓存命中的热缓存 pod 与堆着慢缺失的卡顿 pod，只能把 balance factor 压在 1.10。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:141-141] 第一次重试用吞吐量修正，却在缓存命中主导的负载下系统性高估：每秒一千次各 1ms 的请求实际并发只有约 1，walk 持续触发、命中率崩塌。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:155-157] 最终解引用 Little's Law：累计服务时长除以窗口得到占用率，首次画出就暴露 0.40-1.30 极差。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:143-145] 配合 150ms 滑窗、max(inflight, occupancy) 信号、延迟权重（5 倍封顶），占用率收紧到 0.60-0.90，balance factor 放松到 1.25，HPA 阈值 50%→65% CPU，pod 数减少超 25%。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:175-185] 信号正确性是分阶段杠杆：先看见真实分布，才谈得上放松保护。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:219-223]

### 基线相对控制的类缺陷

zone-affinity 试验中 DynamoDB 读从约 5 万暴涨到 40 万，肇事者恰是 bounded load，分母错了：全区域路由的合理基准是全局 pod 数，纯本地路由是本地 pod 数，淡入期两者都不是，本地 pod 合法地服务两个环的份额，用全局平均做分母时都"显得过载"。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:251-263] 这是一类可命名的缺陷："相对均值触发"的控制机制在系统被有意推离对称状态时会系统性误判——不对称是特性而非异常时，阈值必须跟随结构模型。同试验还暴露机制接缝问题：zone 淡入与扩容淡入叠加处的细微 bug 每次都以生产告警现形，团队最终暂停该特性。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:271-275] 两个各自正确的机制，接缝往往比机制本身更难。

### 归属权的双向账本

迁移把重试、超时、过载决策的所有权交还团队。最平庸的改变最有说服力：在出站错误日志记录目标 pod IP 与所在节点后，团队发现此前被当作噪声的节点级网络冻结——一个节点 2 秒产生 1909 个超时，入站出站同时中断、数秒自愈，既不是 Skipper 也不是应用层。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:287-293] 架构不再依赖这个答案：延迟加权信号让流量自动绕开冻结节点，FIFO 缓冲与 in-flight 硬顶防止冻结放大为重试风暴。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:295-297] 代价面：环可能过期、数百 pod 常驻 watch、读取需要独立 RBAC、lock-free 热路径的 CPU 成本归自己。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:305-309] 共享基础设施隐藏的是等价交换：用别人的运维换自己的不可见性。

### 向高扇出 Agent 系统的迁移

编排 agent 并行发起数十个工具/子代理调用时，完成时间同样由最慢一路决定，与 [[concepts/agentic-workflow-patterns|Agentic 工作流模式]] 的扇出编排是同一数学。可迁移点按强度排序：(1) 拥有路由决策权=拥有 telemetry：给每次工具调用记录目标端点与实例，把"模型慢还是工具慢"变成可判定问题，即 [[concepts/llm-observability-4-layer-model|LLM 可观测性四层模型]] 的基础设施层对应物，同源于"有些事故既不是 Skipper 也不是 PRAPI"的教训；^[raw/articles/zalando-client-side-load-balancing-million-rps.md:15-15] (2) 负载信号选占用率：Little's Law 与负载类型无关，适合延迟差异大的工具端点；(3) 十跳上限对应工具路由的"有界改道"，防止限流演变为全局重试风暴；(4) MoE 专家路由是同一问题的另一实例（[[entities/ultaep-moe-expert-load-balancing-300us]]）；(5) 最弱的是自建冲动：除非真处在单路径百万 RPS、共享跳百倍放大的边缘，否则不要自建。^[raw/articles/zalando-client-side-load-balancing-million-rps.md:321-323] 对多数编排场景，成熟网关加每调用 telemetry 是更优第一步；这与 [[entities/agent-as-distributed-system-three-stage-evolution-2026|Agent 即分布式系统]] 框架互相印证。

## 实践启示

1. **高扇出请求不应经过共享负载均衡器**：当请求扇出比 >10 时，应考虑客户端负载均衡，避免共享基础设施的尾部延迟被扇出放大。
2. **迁移时保持算法一致性**：使用相同的哈希函数和虚拟节点数量确保新旧系统路由决策一致，通过单元测试固化这一约束，支持渐进式迁移。
3. **CSLB 的核心价值是可观测性而非延迟**：拥有路由决策权使得故障诊断从"互相排查"变为"精确定位"，这在生产 incident 中的价值远超微秒级延迟改善。
4. **边缘流量和内部流量应使用不同路由策略**：边缘流量需要全局负载均衡、安全防护、协议转换等能力，内部流量更关注延迟和故障隔离。
5. **基础设施组件应设计为框架无关**：最小依赖、独立模块的设计使得组件可以在多个服务间复用，避免框架版本锁定。

→ [[raw/articles/zalando-client-side-load-balancing-million-rps|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

