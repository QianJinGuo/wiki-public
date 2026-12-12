---

title: "ICML 2026 | PRISM: Parallel Residual Iterative Sequence Model"
description: "腾讯广告+北大提出 PRISM：在线性 O(n) 下实现 TTT 级别多步 rank-L 深度写入，吞吐量比 TTT 快 174 倍，匹配 TTT 质量且超越 GDN/Transformer"
created: 2026-06-11
updated: 2026-12-10
type: entity
tags: [icml-2026, linear-attention, gdn, ttt, parallel-scan, sequence-model, memory-writing, mixed-architecture, recommendation, tencent-ad-tech, peka, residual-iteration, rank-l]
sources: [raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model]
review_value: 9
review_confidence: 9
review_recommendation: strong
review_stars: 5
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# ICML 2026 | PRISM: Parallel Residual Iterative Sequence Model

> **核心洞察**：PRISM 揭示了 TTT-MLP 高表达力（"步长 × 残差 × 方向"多步迭代）与串行瓶颈是**同一根因的两面**，通过 anchor 代理消除 token 间串行 + 闭合式预计算消除 step 间串行，实现 TTT 级别质量 × GDN 级别速度。[[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model|原文存档]] ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

## 问题背景

### 无限背包 vs 有限背包

Transformer self-attention O(n²) → 推荐域被迫 cross-attention/截断/压缩，损失长程模式。线性复杂度模型（Linear Attention、RWKV、Mamba、GDN 等）用固定大小状态矩阵 S 压缩历史，O(n) 复杂度，是推荐域更匹配的底层架构。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

**背包有限，每次写一行**（rank-1 外积），多维语义信息压缩时丢失。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

### Rank-1 写入瓶颈

GDN 每步 ΔS = γ · (v · k^T)，两个向量的乘积，所有行都是同一方向缩放——相当于整个记忆矩阵只改动"一行"。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

### TTT 的突破与代价

TTT 把 S 升级为 MLP 权重，每 token 做多步 GD，实现 rank-L 写入，质量显著提升。但每步梯度依赖当前权重，打破 parallel scan 前提——实测比 GDN 慢 **174 倍**。根源不在 FLOPs，而在 HBM↔SRAM 搬运次数从 O(n) 退化到 O(n²)。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

## 关键洞察：高表达力与串行是同一根因的两面

驱动"步长 × 残差 × 方向"模式的是**权重每步更新**——同一根因产生两面： ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]
- 正面：方向每步变（width/depth），残差递减（优化深度）→ 高表达力
- 反面：每步更新打破 parallel scan 前提 → 串行瓶颈

### 三个串行瓶颈

1. **Token 间串行 A**：遗忘/写入耦合，recurrence 无法写为线性形式 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]
2. **Token 间串行 B**：残差需读前一个 token 精确状态 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]
3. **Step 间串行 C**（最核心）：第 l+1 步方向/残差必须等 l 步更新完——同时是 rank-L 表达力的载体和步间串行根源 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

## PRISM 设计

### 核心迭代形式

ΔS = Σ_{l=0}^{L-1} α_l · r_l · u_l · v^T ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

- α_l: 更新步长
- r_l: 显式残差迭代
- u_l: learned key projection（L 个方向补回 TTT-MLP hidden layer 提供的多方向）
- v: 基础方向
- 第一步自然退化为 GDN 标准写入

### 消除 Token 间串行

- **遗忘/写入分离**：遗忘项与 GDN 一致，非线性操作限写入项内
- **局部 Anchor 代理**：ShortConv 计算局部历史状态替代全局 S，token 间迭代同时启动
- 复用 Mamba scan kernel

### 消除 Step 间串行

- **Direction chain 解耦**：anchor 预先给定，所有 L 方向同时算出
- **Residual chain 线性化**：GELU 吸收进 preconditioner，迭代退化为纯 element-wise 线性递推，**闭合式单步计算**

### 架构全貌

ΔS = ΔS_gdn + ΔS_residual（GDN + 非线性修正项） ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

L=1 时精确退化为 GDN。后续步以不到 10% 参数增量叠加低秩修正。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

## 实验结果

### 序列推荐（Amazon 基准, 16K 序列长度）

| 模型 | Books H@200 | Movies H@200 | Elec H@200 | Throughput |
|------|-------------|--------------|------------|------------|
| GLA | 0.0879 | 0.1193 | 0.1196 | 57.4K tok/s |
| GDN | 0.1214 | 0.1241 | 0.1333 | 57.2K tok/s |
| TTT | 0.1255 | 0.1288 | 0.1344 | 0.34K tok/s |
| **PRISM** | **0.1258** | **0.1411** | **0.1409** | **57.3K tok/s** |
| HSTU (Transformer) | 0.1224 | 0.1399 | 0.1407 | 18.2K tok/s |

- PRISM 质量接近 Transformer，超大多数线性注意力方法
- 吞吐量比 TTT 快 **174 倍**，与 GDN 同级

### 语言建模（SlimPajama 2B tokens, 130M 参数）

PRISM 在 WikiText PPL、LAMBADA PPL、9 项 Zero-Shot 平均准确率上均最优，领先 GDN 3.2%。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

### 消融：rank-L 的真实价值

- 单步 solver (L=1) 训练 PPL ≈ 完整版，但 Avg ACC 跌 2.9 个百分点
- **rank-L 价值不在 next-token prediction，而在精确长程检索**
- Shared-K vs base-K：solver 复用 GDN base key 则大幅退化（-1.5）→ **solver 需独立方向空间**

## 混合架构是必然

PRISM 用 ShortConv（窗口 3-4 token）近似残差，跨数千步长程依赖近似质量必然下降。穿插 Transformer 层后，后者充当全局非线性历史状态精确计算器——补偿 anchor 近似误差。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

**Transformer 就是 ShortConv anchor 的全局升级版**：前者精确算，后者近似算。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

这解释了 Jamba、Zamba、Griffin 等最强长序列模型均用混合架构的原因：有限背包（O(n) 高速+压缩）+ 无限背包（精确长程检索）在架构层面互补。 ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]

## 线性注意力的 LoRA

PRISM 结构"基础迭代 + low rank 旁路"与 LoRA 形式相似——启发了线性注意力/SSM 的参数高效微调： ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]
- 冻结基础迭代，写入支路加 PRISM 残差旁路
- 第一步退化为原模型标准写入（不破坏预训练知识）
- 闭合式（不增加训练时间）
- 满足 LoRA 两个关键要求：参数高效 + 不损害原模型能力

## 与 TTT-MLP 的对应关系

| TTT-MLP（隐式） | PRISM（显式） |
|-----------------|---------------|
| hidden layer 提供方向 | learned key projection |
| 更新步长 | α_l 更新步长 |
| 随 W₂ 更新递减的残差 | 显式残差迭代 r_l |
| 方向残差同步耦合（不可并行） | 方向残差解耦（可并行） |

## 深度分析

### 1. 同根诊断的工程化：三重串行，逐项破解

TTT-MLP 的表达力来自「步长 × 残差 × 方向」的多步迭代结构，而这份表达力的每一分都以权重逐步更新为代价：方向每步变化、残差逐步递减，恰恰也是它们把计算锁死在串行里。原文据此把笼统的「TTT 慢」拆解为三层串行——遗忘/写入耦合（A）、残差需要读取前一 token 的精确状态（B）、以及最核心的步内方向-残差耦合（C），问题由此从单体性能难题变成三个可分别攻击的子问题。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:47-54]

PRISM 的应对是对症下药而非整体加速：对 A，遗忘项保持与 GDN 完全一致，把全部非线性关进写入项内；对 B，用 ShortConv 计算的局部历史状态充当 anchor 替代全局 S，所有 token 的迭代得以同时启动，并直接复用 Mamba 现成的 scan kernel；对 C，anchor 是预先给定的统计量，L 个方向一次并行算出，GELU 非线性被吸收进 preconditioner，残差迭代退化为存在闭合式的 element-wise 线性递推。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:71-73] ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:77-78] 解耦的实质，是把「必须读最新状态」的依赖替换成「读一个预先算好的近似」——串行随之消失，而迭代结构本身原样保留。

### 2. 174 倍差距的本质是访存而非算力

Parallel scan 有明确前提：递推系数只依赖当前输入、不依赖累积状态。满足前提时，N 步串行可改写为结合律运算，以 O(log N) 深度并行完成；TTT 的每步梯度却依赖当前权重，前提被打破，每个 token 只能串行跑完整个梯度内循环。代价并不体现在 FLOPs，而在 HBM↔SRAM 搬运次数从 O(n) 恶化到 O(n²)。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:33-33] ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:43-43] 由此得到一个判断改进是否有意义的先验：序列模型在 GPU 上的真实成本由访存主导，先看方案是否恢复或保持了 scan 可用性，再谈算力。

吞吐量表是这一诊断的干净验证：PRISM 57.3K tok/s 与 GDN 57.2K 同级，TTT 仅 0.34K，快 174 倍；同时在 Amazon 三个数据集的 H@200 上匹配乃至超过 TTT，并领先 GDN 1-2 个百分点。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:90-98] 恢复 scan 资格即换回 GDN 级速度，rank-L 表达力并未折损——在该框架内，速度与表达力不再是对立选项。

### 3. 消融揭示 rank-L 的真实价值：精确长程检索

信息量最大的是消融：L=1 单步 solver 的训练 PPL 几乎追平完整版，Avg ACC 却下跌 2.9 个百分点——多步深写对 next-token prediction 几乎没有贡献，其价值集中在精确长程检索上。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:106-106] 这为实践者提供了评估口径：判断是否值得引入深写机制，应看检索/回忆型指标而非困惑度。Shared-K 消融则显示 solver 若复用 GDN 的 base key 会退化 1.5 个百分点，说明 L 个 learned 方向构成独立的方向空间，并非基础方向的精修微调。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:107-107]

深写收益同样外溢到推荐域之外：在 SlimPajama 2B、130M 参数的语言建模设定下，PRISM 于 WikiText PPL、LAMBADA PPL 与 9 项 Zero-Shot 平均准确率上全部最优，领先 GDN 3.2 个百分点。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:100-102] 「写入前思考」是架构级增益，不依赖推荐场景的特殊性。

### 4. 终态是混合架构，LoRA 是顺带得到的微调接口

ShortConv anchor 的窗口只覆盖最近 3-4 个 token，跨数千步的长程依赖近似质量必然衰减——有限背包终究有限。穿插少量 Transformer 层后，attention（见 [[concepts/transformer-architecture|Transformer 架构]]）充当全局、非线性、精确的历史状态计算器，补偿 anchor 的长程误差；换言之，此处的 Transformer 不是遗留组件，而是局部 anchor 的全局升级版。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:113-113] ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:115-115] 这也为 Jamba、Zamba、Griffin 等最强长序列模型集体收敛到混合架构给出了解释：O(n) 高速处理与精确长程检索在架构层面互补，与 [[entities/olmo-hybrid-gdn-wave-2026|Olmo Hybrid 与 GDN 混合浪潮]] 记录的工业趋势相互印证。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:117-117]

「基础迭代 + low rank 旁路」的形式与 LoRA 同构，顺带得到一个面向存量模型的微调接口：冻结基础迭代，只在写入支路挂 PRISM 式残差旁路——第一步退化为原模型的标准写入（不破坏预训练知识），计算保持闭合式（不增加训练时间），恰好满足参数高效与不损害原模型能力这两个 LoRA 关键要求。^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md:121-121] PRISM 因此不只是新架构，也是已有线性注意力/SSM 检查点的参数高效改造路径。

## 实践启示

- **推荐系统场景**：PRISM 在 16K 序列上直接可用，质量匹配 Transformer 但吞吐量是其 3 倍+
- **混合架构优先**：PRISM 层 + 少量 Transformer 层 > 纯 PRISM（补偿长程锚点近似误差）
- **参数高效微调**：PRISM 形式天然适配 LoRA 式微调，冻结基线 + 残差旁路
- **不是纯 Linear Attention 的终结**：混合架构（有限+无限）可能才是长期路线

## 相关实体

- [[entities/olmo-hybrid-gdn-wave-2026|Olmo Hybrid and the Hybrid Architecture Wave (2026)]] — 同一架构趋势下 GDN 3:1 混合的工业实践
- [[entities/interconnects-latest-open-artifacts-20-new-orgs-new-types-of-models-with-nemotron-super-sarvam.md|最新开放模型快照]] — Nemotron 3 Nano 线性架构对比

→ [[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md|原文存档]] ^[raw/articles/icml-2026-prism-parallel-residual-iterative-sequence-model.md]
