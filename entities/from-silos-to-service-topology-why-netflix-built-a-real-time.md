---
title: "From Silos to Service Topology: Why Netflix Built a Real-Time Service Map"
created: 2026-06-10
updated: 2026-12-12
tags: [architecture, observability, netflix, distributed-systems, graph-database, ebpf, microservices, service-topology]
review_value: 7
review_confidence: 7
type: entity
sources:
  - raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time
confidence: 0.9
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# From Silos to Service Topology: Why Netflix Built a Real-Time Service Map

> **Background**: Netflix 构建了 Service Topology——一个实时更新的服务依赖拓扑图，整合三种互补数据源（eBPF 网络流、IPC 指标、分布式追踪），为数千微服务提供统一的依赖可视化和故障排查能力。 ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

## 摘要

Netflix 面对数千微服务组成的分布式基础设施，传统可观测性工具（metrics、logs、traces）各自只展示碎片信息，工程师在凌晨 3 点故障排查时需要在多个工具间手动拼接信息。Service Topology 通过三层互补数据源（eBPF 网络流提供全覆盖、IPC 指标提供应用上下文、分布式追踪提供实际请求路径）构建实时更新的服务依赖图，支持亚秒级多跳查询、时间旅行和 blast radius 分析。 ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

## 核心要点

### 问题定义：三个工程师必问的问题

在分布式系统故障排查中，工程师本质上需要理解三种关系：^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

1. **哪些服务相互依赖？** 不是配置文件中的理论依赖，而是基于实际流量的运行时连接
2. **爆炸半径有多大？** 当某个服务故障或需要维护时，哪些服务会受影响？需要通知哪些团队？
3. **问题源头在哪？** 是上游问题导致的，还是我的服务是根因并级联到其他服务？

Netflix 分析了四年的数千个支持请求，模式一致："What are my upstream and downstream dependencies?""Is this failure in my service, or is something I depend on broken?""Which services will be impacted if I take this down for maintenance?" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

### 三源互补架构：No Single Source Tells the Complete Story

Service Topology 的核心设计决策是使用三个独立数据源构建三个独立的依赖图：^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

| 数据源 | 层级 | 覆盖范围 | 优势 | 局限 |
|---|---|---|---|---|
| **eBPF 网络流** | Network Layer | 所有服务（无论是否插桩） | 全覆盖，集群级+应用级拓扑 | 缺乏应用上下文（不知调用了哪个 API） |
| **IPC 指标** | Application Layer | 已插桩服务 | 丰富应用上下文（endpoint、错误率、延迟） | 仅覆盖已插桩服务 |
| **分布式追踪** | Request Layer | 采样请求 | 展示实际请求路径（含条件逻辑和 feature flags） | 采样导致可能遗漏低频路径 |

三个图物理独立存储（网络层在图数据库分区、IPC 层在另一分区、追踪层在列式存储），可独立查询或并行合并——合并时返回所有请求层的节点和边的并集，保持各层独立属性。 ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

### 从流日志到图：数据管道架构

**多区域摄取**：从多个 AWS 区域的 Kafka 消费流日志，持续处理数百万流记录。 ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

**三阶段分布式聚合**（解决核心挑战：网络流日志只展示单跳，非真实应用连接）：^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]


- **Stage 1**：从 Kafka 初始聚合
- **Stage 2**：解析网络中间件——将"App A → Load Balancer → App B"的两条独立跳转重建为"App A → App B"的直接应用连接
- **Stage 3**：最终聚合 + 健康状态集成，然后持久化到图数据库

使用 Apache Pekko Streams（Akka fork）构建分布式、容错的处理管道，自动分区工作负载并提供背压处理。 ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]

**图存储**：Netflix 自研图数据库（构建在分布式 KV 存储之上的抽象层），专为高吞吐图操作设计，支持快速多跳遍历。^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]


**gRPC API**：支持多跳遍历、按可用性层级和业务域过滤、大结果集分页、亚秒级查询响应。^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md]


## 深度分析

### The Real Gap: Connectivity, Not Signals

Netflix never lacked telemetry — metrics, logs, and traces each show "fragments of this picture," but none shows the steady-state dependency topology underlying the architecture ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:35], so the 3am on-call must stitch fragments across tools — "slow, error-prone, and stressful" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:37]. Four years of support requests surface the same dependency questions — upstream/downstream dependencies, "is this failure in my service, or is something I depend on broken," what maintenance will impact, what changed in the call path ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:47-53].

The spec is a checklist against prior dependency-map failures: real-time updates ("yesterday's topology map is archaeology, not observability") ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:83]; sub-second traversal, since a troubleshooting engineer "can't wait minutes for a query to return" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:85]; health, tier, domain, and ownership metadata overlaid on connections; and programmatic access for blast radius calculators and resilience frameworks.

### Three Sources of Truth as Risk Hedging

The pivotal decision — "no single source tells the complete story" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:97] — hedges three structural blind spots. eBPF flows see every service "regardless of whether applications are instrumented" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:109] but carry no application context: connected to B's IP, not which endpoint was called ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:111]. IPC metrics add endpoint detail, error rates, and latency ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:117] but cover only instrumented services. Tracing shows what actually happened — feature flags included: "Service A did call Service B as part of serving this specific member request" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:125] — yet sampling can drop rarely-used paths from the aggregate ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:127].

Architecturally this means three physically separate graphs — network, IPC, columnar storage — evolving independently, querying in parallel, and merging into a unified view that preserves per-layer properties at sub-second latency ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:101], the union "comprehensive, accurate, and contextualized" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:148-154].

### Where Real-Time Actually Comes From

Real-time is an end-to-end pipeline property: multi-region Kafka ingestion of millions of flow records ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:162], Apache Pekko Streams for distributed, fault-tolerant processing with backpressure ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:164]. The hard problem is intermediary masking — flow logs show single hops (App A → Load Balancer → App B), not application-level edges ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:166] — so Stage 2 resolves load balancers, NAT gateways, API gateways, and proxies into direct App A → App B relationships while preventing hot spots when intermediaries "see 100x more traffic than others" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:168-170]. Persistence uses Netflix's in-house graph database over distributed KV storage, built for high-throughput multi-hop traversal ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:172] (analyzed in [[entities/high-throughput-graph-abstraction-at-netflix-part-i|graph DB deep-dive]]), served through a gRPC API with tier/domain filtering and sub-second responses ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:174].

### Correctness Over Immediacy

The iteration history is a list of negative results: maps "hours old are useless" with multiple daily deployments ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:65]; modest-scale solutions "hit fundamental walls at Netflix scale" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:67]; and incorrect dependency data is worse than none — it "leads to wrong conclusions during incidents" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:71]. This drives the living map's traffic-based semantics — edges appear when calls start and fade when they stop ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:202-203] — and the claim that it "reflects reality, not someone's idea of what the architecture should be" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:209].

### Derived Capabilities: Time Travel and Blast Radius

Time travel uses layer-specific aggregators over time windows rather than per-slice storage, reconstructing history "without exploding storage costs" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:196]. Blast radius works because edges reflect real traffic: before maintenance, engineers see what will be impacted and which teams to notify ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:186]. Health overlays distinguish local failures from upstream propagation, and the same data feeds automation — verifying Live services carry proper availability-tier classifications across dependency chains ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:190].

### Trajectory: Toward Automated Root Cause

A change event overlay will pair deployments and config changes with the topology — you can "see both the dependencies and what changed when" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:215]. The longer arc is automated root cause analysis: an agent crawling the graph, correlating failures and surfacing root causes — the topology framed as "the knowledge graph foundation that makes this kind of intelligent automation possible" ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:219]. None of this is member-visible, yet it decides how fast incidents resolve and how confidently changes land ^[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time.md:223-227].

## 实践启示

1. **多源互补是分布式可观测性的正确路径**：网络层、应用层、请求层各有覆盖盲区，单一数据源不够
2. **三阶段聚合解决中间件遮蔽**：负载均衡器、NAT 网关、API 网关会隐藏真实的服务间连接，需要解析逻辑重建直接路径
3. **图数据库是拓扑存储的天然选择**：多跳遍历、关系查询、过滤等操作在图数据库上高效且自然
4. **实时性需要端到端设计**：从 Kafka 摄取到图持久化到 API 服务，每个环节的延迟都影响"实时"体验
5. **时间旅行能力对故障排查价值巨大**：投入存储优化（时间窗口聚合）换取历史拓扑查询能力
6. **gRPC API 比纯 UI 更有战略价值**：自动化系统（韧性框架、blast radius 计算器、事件响应自动化）需要编程接口

## 相关实体

- [[moc/data-infrastructure|MOC]]
- 分布式追踪
- 爆炸半径分析

→ [[raw/articles/from-silos-to-service-topology-why-netflix-built-a-real-time|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

