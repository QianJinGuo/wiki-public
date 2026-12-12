---
title: "Netflix Kueue 迁移：百万级 Batch Job 从 CMB 到 Kubernetes 原生调度"
created: 2026-06-23
updated: 2026-12-07
type: entity
tags: [kueue, kubernetes, batch-compute, netflix, titus, job-scheduling, fair-sharing, preemption, infrastructure-migration, platform-engineering]
sources:
  - raw/articles/how-netflix-simplified-batch-compute-with-kueue
review_value: 7
review_confidence: 8
review_recommendation: worth-reading
review_stars: 4
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Netflix Kueue 迁移：百万级 Batch Job 从 CMB 到 Kubernetes 原生调度

## 摘要

Netflix 将自研的 Compute Managed Batch (CMB) 系统迁移到 Kubernetes 原生的 [Kueue](https://kueue.sigs.k8s.io/)，实现了百万级 batch job 的调度队列替换。CMB 创建于 2018 年，随着 Kubernetes 生态的成熟，其自研的 fair sharing、容量管理等功能已被开源方案覆盖。Kueue 的引入不仅替代了 CMB 的队列和调度逻辑，还带来了 preemption、全生命周期 fair sharing、多维度资源管理等 CMB 无法实现的能力。整个迁移对终端用户完全透明，零改动完成，生产迁移仅耗时 4 周。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:11-15]

→ [[raw/articles/how-netflix-simplified-batch-compute-with-kueue|原文存档]]

## 核心要点

### CMB 架构与局限

CMB 是 Netflix 的托管批处理解决方案，允许用户和应用执行运行到完成的工作负载。其核心是 **Tenant 层级模型**：^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:15-26]


- **Internal Tenant**：树形结构的内部节点，不直接接受 job，其容量在子树间 fair-share 分配
- **Leaf Tenant**：叶节点，接受 job 提交，关联独立 queue
- **Reserved Capacity**：租户独占容量，不与其他租户共享，确保吞吐量
- **Shared Capacity**：全局共享池，所有租户可 burst into，通过 weight 进行 fair-share

CMB 的关键局限在于：fair sharing 仅在 admission 阶段生效，一旦 job 被 admitted 就运行到底（无 preemption）；资源管理维度单一；与底层 Kubernetes 集群的距离使得新功能开发（如 preemption）极其困难。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:40-52]

### 为什么选择 Kueue

Netflix 评估了多个方案后选择 Kueue，关键决策因素：^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:54-60]


1. **不替换 kube-scheduler**：不同于 YuniKorn 或 Volcano，Kueue 不替换 pod 调度，保留了 Titus 的调度配置，避免 job placement 碎片化影响效率
2. **采用势头和创新速度**：Kueue 作为 CNCF 项目，社区活跃度高
3. **多租户配额管理**：支持异构硬件上的多租户配额
4. **原语兼容性**：支持 `v1.Pod`、`batch/v1.Job` 等原语，也支持 RayJob/RayCluster 等高级抽象
5. **内建高级特性**：preemption、all-or-nothing scheduling、topology aware scheduling

### CMB → Kueue 语义变化

| 维度 | CMB（旧） | Kueue（新） |
|------|-----------|------------|
| Fair sharing | 仅 admission 阶段 | 全生命周期动态调整 |
| Preemption | 无（admitted 后运行到底） | 支持（低优先级可被抢占） |
| 资源维度 | 单维度 | 多维度（CPU/Memory/GPU/自定义） |
| 生态 | 自研封闭 | Kubernetes 原生，CNCF |
| 容量借用 | 不支持 | 未使用 reserved capacity 可借给其他租户 |

## 深度分析

### 迁移架构设计

迁移的核心原则是 **API 不变 + 底层替换**。用户提交 job 的接口完全不变，变化发生在 Titus 内部：^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:66-76]


```
旧流程：User → CMB API → CMB Queue/Scheduler → Titus Cells
新流程：User → CMB API → Kueue Router → Kueue-enabled Titus Cells
```

关键组件映射：
- Internal Tenant → Kueue Cohort
- Leaf Tenant → ClusterQueue + LocalQueue
- 容量配置 → ResourceFlavor + NominalQuota

Titus 的 federation 层负责将 job 路由到启用了 Kueue 的 cell，用户无需感知底层 cell/cluster 拓扑。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:76-76]

### Fair Sharing 与 Preemption 的实际效果

Kueue 的 [Preemption-based Fair Sharing](https://kueue.sigs.k8s.io/docs/concepts/fair_sharing/#preemption-based-fair-sharing) 带来两个关键改进：^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:96-98]


1. **容量借用**：当某租户的 reserved capacity 未使用时，其他租户可以借用这些资源，显著提高整体利用率
2. **优先级抢占**：高优先级 job 可以抢占低优先级 job 的资源，确保业务关键工作负载的快速周转

Preemption 配置示例：
```yaml
apiVersion: kueue.x-k8s.io/v1beta2
kind: ClusterQueue
metadata:
  name: "team-a-cq"
spec:
  preemption:
    reclaimWithinCohort: Any
    withinClusterQueue: LowerPriority
```

部署这些特性后，Compute 团队观察到平均资源利用率显著提升。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:112-112]

### 迁移中的工程挑战

**高吞吐量调优**：Netflix 的 batch 规模远超 Kueue 的默认配置。团队需要将 Kueue 的 QPS、Burst 和 groupKindConcurrency 调高到远超默认值的水平。通过在模拟 Titus 的开发环境上提前运行负载测试来验证。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:88-88]

**迁移策略**：团队做出了一个违反直觉的决策——先迁移最大最复杂的客户。这建立了后续迁移的信心，最终生产迁移仅耗时 4 周。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:87-87]

### 配额语义转换：从 weight 到 ResourceFlavor 与 NominalQuota

CMB 的租户容量配置由 weight（用于 fair sharing）与资源维度组成。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:21-21] 其中 Reserved Capacity 在层级内独占、不与其他租户共享，为对应叶租户保证吞吐；Shared Capacity 则是全局共享池，租户甚至可以完全依赖它运行而无需任何预留。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:30-42] 但这套公平共享只在 admission 阶段生效一次：job 一旦被 admitted，无论后续 fair-share 需求如何变化都会运行到底。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:40-40]

迁移到 Kueue 后，这套配置模型被整体替换：enroll 时租户的 capacity configuration 转换为 ResourceFlavor 与 NominalQuota，internal tenant 转换为 Cohort，leaf tenant 转换为 ClusterQueue + LocalQueue。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:82-82] Kueue 还支持在异构硬件上进行多租户配额管理^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:58-58]，弥补了 CMB 单一资源维度的局限。Preemption-based Fair Sharing 进一步改变了两类容量的语义：租户未使用的预留可以出借给其他租户，客户因此能够使用更多来自预留的空闲容量、提交更多 job 而不必担心饥饿，业务关键工作负载的周转也更快。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:98-98]

### Enroll 机制：一键迁移与可回滚的操作面

对操作者而言，迁移一个租户就是在 UI 上针对该租户点击一次按钮完成 enroll，这同样意味着出问题时可以快速回滚。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:80-80] 整个迁移遵循三条关键原则：终端用户零改动且完全透明、容器启动速率与整体最大吞吐无回归、用 Kueue 完全替换 CMB 的排队与调度逻辑。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:66-70] 让这套机制低风险落地的是与现有系统保持 API parity 的决策：不暴露新的 API 面而是先迁移底层组件，通过解耦下注为项目降风险，同时确保客户体验不被扰动。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:86-86]

### 迁移后现状与经验外溢

Kueue 目前已在 Netflix 生产环境完全铺开，管理着数以百万计的 batch workload；团队还在持续生产化更多 fair sharing 与 preemption 能力以提升预留容量的利用率。^[raw/articles/how-netflix-simplified-batch-compute-with-kueue.md:94-94] 这些迁移经验也正在外溢：包括构建 Kubernetes 原生训练基础设施在内的其他内部团队，正在借鉴其结论来设计自己的 job 调度与排队配置。

## 实践启示

1. **API 兼容性优先**：保持对外 API 不变，仅替换底层实现，是大规模基础设施迁移的黄金法则。这降低了迁移风险，将技术风险与用户体验风险解耦
2. **先啃硬骨头**：先迁移最复杂的用例，而非从简单的开始。简单的成功不能证明复杂的也能成功，反之则可以
3. **提前压测**：在类生产环境提前发现性能瓶颈，避免生产事故
4. **CNCF 生态复用**：Kueue 替代了 CMB 的大量自研代码，维护成本大幅降低，同时获得了社区的持续创新
5. **渐进式迁移**：通过 UI 上的按钮一键 enroll/rollback，降低了操作风险

## 相关实体

- [[entities/netflix-notification-slow-fast-hierarchical-rl|Netflix 分层通知系统]] — 同属 Netflix 工程实践，关注 RL 驱动的个性化
- [[entities/netflix-vmaf-v1-video-quality-metric-upgrade|VMAF v1]] — Netflix 视频质量度量升级
- [[concepts/harness-engineering-framework|Harness Engineering Framework]] — 平台工程约束与验证框架
