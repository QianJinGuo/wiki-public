---
title: "UltraEP：300微秒实时 MoE 专家负载均衡"
type: entity
tags: [moe, ultraep, load-balancing, xiaohongshu, dots-infra, distributed-training, inference, gpu]
created: 2026-07-29
updated: 2026-11-29
rating: v8c7
sources:
  - raw/articles/ultaep-moe-expert-load-balancing-300us
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# UltraEP：实时 MoE 专家负载均衡

小红书 Dots Infra 团队 + 北京大学提出的 UltraEP，首次将 MoE 专家负载均衡变为逐 microbatch、逐层实时执行的系统能力。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

> → [[raw/articles/ultaep-moe-expert-load-balancing-300us|原文存档]]

## 问题

MoE 热点专家导致负载倾斜，实际吞吐与理想状态可达 2 倍差距。热点难提前猜准——随输入/网络层/routing bias 快速变化。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

## 核心设计

Gate 完成后获取当前层真实负载，在 token dispatch 前完成副本求解和分流。关键路径额外开销 ~300µs。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]


### GPU-native 在线求解器
- 引入 Quota（额度）联合求解专家复制+token分配
- 最低 quota 1024，避免低收益副本
- 优先本地实例，配额耗尽后按剩余额度发远程^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

### 通信 Kernel
- **Persistent Tile Streaming**：权重切 tile，持久化 Kernel 持续领取任务
- **Chunk Streaming Relay**：热点多播选中继 rank 分摊流量，chunk 边收边转发
- 双缓冲流水线掩盖控制开销^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

### 共享冗余 Slot
跨 MoE 层复用。Qwen3-235B 每 rank 仅 108MB（vs 每层独立 9.9GB）。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

## 结果

| 指标 | 数值 |
|------|------|
| 理想性能达成率 | 94.3%（106B-671B MoE） |
| 相比 Megatron-LM/SGLang | 平均 1.49x |
| 最忙 rank 负载比 | 4.01x → 1.04x |
| 前向开销 | ~300µs |
| 反向开销 | 近零 |
| 均衡后不均衡度 | 1.01 |

^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

## 深度分析

### 为什么专家负载不均衡主导 MoE 延迟尾部

MoE 层的 token dispatch/combine 依赖 EP 域内的 all-to-all 通信，整层推进速度由最慢的 rank 决定——一个 rank 收到热点专家的过量 token，就成为同步点上的 straggler，把其余 GPU 全部拖入等待。这正是"实际吞吐与理想状态 2 倍差距"的结构性来源：平均负载看似正常，但尾部 rank 4.01x 的过载使每次 all-to-all 都按最坏情况对齐。与 TP/DP 的静态切分不同，这种倾斜无法提前消除——专家热度随输入内容、网络层深度和 routing bias 逐 microbatch 漂移，离线统计出的"热点"在下一次迭代就可能失效。UltraEP 把最忙 rank 从 4.01x 压到 1.04x、不均衡度降到 1.01，本质是把 all-to-all 的完成时间分布从长尾压成窄带，让 EP 并行度真正转化为吞吐。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

### 300µs 预算为什么难

均衡决策必须嵌在 Gate 计算完成到 token dispatch 开始之间的缝隙里——这个窗口只有几百微秒量级，却要完成"读真实负载 → 联合求解复制+分配 → 驱动数据面"整个控制面流程。难点有三：其一，求解器必须 GPU-native，任何回传 CPU 的决策都会被 PCIe 往返与 kernel 启动开销吃掉预算；其二，求解结果要被通信 Kernel 立即消费（Persistent Tile Streaming 的 tile 领取、Relay 的中继选择），控制面与数据面之间不能有全局同步；其三，反向传播复用同一方案，"反向开销近零"意味着控制面必须在前向就把方案做对、两次使用。与 [[entities/deepseek-moe-parallel-strategy|DeepSeek MoE 并行策略]] 所代表的静态并行规划相比，300µs 的本质是把均衡从训练间隔期的批处理作业压缩为逐层流水线中的一个 stage——与 DeepSeek 系列在 all-to-all 通信上的重叠优化（overlapped comm）处在同一条"压缝隙"路线上，但压的是计算图内的控制面而非通信本身。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

### 副本放置与再均衡的策略空间

应对专家倾斜的策略大致三档：静态预分配（按统计副本放置，Megatron-LM 式）、纯 token 重路由（不复制只分流，SGLang 式）、以及 UltraEP 式的复制+路由联合求解。第三档的关键洞察是二者不可分步优化：只复制不重路由，副本闲置；只重路由不复制，远程 token 淹没在 all-to-all 流量里。Quota 机制把两者统一为同一约束下的分配问题——最低 quota 1024 意味着低于阈值的副本不值得创建（加速收益抵不过显存与通信成本），本地额度优先耗尽、剩余流量按额度发远程，天然形成"近优先、远兜底"的梯度。跨层共享冗余 Slot 解决了放置的另一约束：若每层独立预留副本位，Qwen3-235B 需 9.9GB/rank，而各层热点模式不同步、冗余需求总量稳定，跨层复用后仅 108MB，空间成本降约 91 倍——复制策略因此在显存上可行。这组设计共同说明：实时再均衡的可行性不取决于算法，而取决于把求解、复制、通信三项成本同时压进 300µs 和百 MB 级预算。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

### 对 PD 分离与推理集群的启示

在 prefill/decode 分离架构中，负载倾斜的影响不对称：prefill 批量大、专家热度由 prompt 分布决定、相对可预期；decode 逐 token 生成、批次构成每步变化、热点漂移最快——恰是"离线预测最失效、实时求解最受益"的场景。UltraEP 的逐 microbatch 粒度与 decode 天然契合，说明实时均衡应视为 PD 分离集群中 decode 侧 EP 域的标配能力，而非训练专属——这与 [[entities/disaggregated-prefill-decode-llm-inference-sagemaker|PD 分离推理]] 和 [[entities/750b-moe-pd-disaggregation-aws-efa-vs-roce|大规模 MoE PD 分离网络选型]] 的实践互为补充：它们解决实例间与网络层的倾斜，UltraEP 解决 EP 域内专家粒度的倾斜。对推理集群运营的更广含义是：EP 域利用率上限不再由路由算法的静态质量决定，而由均衡系统的收敛速度决定——94.3% 理想性能达成率把"均衡损耗"压到个位数百分比，使容量规划可以按理想吞吐而非实测吞吐进行。^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

## 实践启示

1. **动态负载均衡的成本可控性验证**：300µs 前向开销和近零反向开销表明，实时 MoE 负载均衡不仅是可行的，而且是高效的。这个延迟放大比（约前向时间的 0.01% 级别）为其他动态调度方案提供了参考基准。

2. **联合求解优于分步优化**：将专家复制和 token 分配放在同一优化过程中（通过 Quota 统一建模）比分步优化（先决定复制哪些专家，再分配 token）产生了更优的整体解。

3. **中继架构是大规模多播的关键**：Chunk Streaming Relay 的中继模式在 MoE 场景被证明有效，这一模式可推广到其他需要高效多播的分布式系统场景。

4. **跨层资源共享的价值被低估**：UltraEP 的跨层共享冗余 slot 设计说明，在 MoE 架构中，垂直（跨层）资源共享往往比水平（层内）扩展更具效率优势。

5. **开源验证加速系统采纳**：UltraEP 的完整开源为社区提供了可复现的基准，其 94.3% 的理想性能达成率为 MoE 推理和训练系统的负载均衡建立了一个新的参考标准。

## 相关实体

- [[entities/moe-architecture|MoE 架构]] — MoE 基础架构概念
- [[entities/llm-inference-pipeline-internals|LLM Inference Pipeline]] — LLM 推理流水线
- [[entities/msa-sparse-attention-three-kingdoms-huashu|MSA 稀疏注意力]] — 稀疏注意力相关优化

## 开源

GitHub: https://github.com/Dots-Infra/UltraEP^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

技术报告: https://arxiv.org/pdf/2606.04101^[raw/articles/ultaep-moe-expert-load-balancing-300us.md]

