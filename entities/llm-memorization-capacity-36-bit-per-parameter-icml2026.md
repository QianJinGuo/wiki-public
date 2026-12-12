---
title: "LLM 记忆容量：ICML 2026 获奖论文揭示每个参数约 3.6 bit"
created: 2026-07-08
updated: 2026-12-10
type: entity
tags: [llm, memorization, scaling-law, icml-2026, capacity, generalization, double-descent, membership-inference, data-privacy]
sources: [raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026]
confidence: 0.85
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# LLM 记忆容量：ICML 2026 获奖论文揭示每个参数约 3.6 bit

> ICML 2026 杰出论文荣誉提名（Outstanding Paper Honorable Mention）— Meta、DeepMind、Cornell、NVIDIA 联合研究，回答了一个基础问题：语言模型的参数中究竟存储了多少训练数据信息？核心发现：GPT 类 Transformer 的经验记忆容量约为 **每个参数 3.5–3.6 bit**。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]

## 方法：信息压缩视角

传统研究从训练数据抽取（extraction）和成员推断（membership inference）入手，但难以区分样本级记忆与泛化能力。该论文转向**信息压缩视角**：^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]

- 如果有模型作为参考，一个样本可以被压缩成更短编码，就说明模型提供了关于这个样本的部分信息
- 样本编码长度减少多少，对应模型提供了多少样本信息
- 使用算术编码 + 模型似然来近似压缩长度，将 Kolmogorov 复杂度转为可操作估计

这一方法将**非预期记忆**（模型对具体样本保留的信息）与**泛化**（从整体分布中学到的通用规律）分开测量。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]


## 关键实验发现

| 发现 | 细节 |
|------|------|
| **容量线性缩放** | 容量与参数量之间近似线性：$\text{Capacity} \approx \alpha \cdot N_{\text{params}}$ |
| **bfloat16 容量** | 平均约 3.51 bit/参数 |
| **fp32 容量** | 平均约 3.83 bit/参数（位宽增加但容量仅小幅上升） |
| **平台效应** | 非预期记忆先随数据量上升，达到容量上限后进入平台 |
| **双下降** | 数据-容量比接近 1 时测试损失先升后降，模型从记忆转向泛化 |

^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]

实验在 500K 到 1.5B 参数的 GPT 类 Transformer 上完成，使用合成随机数据排除泛化干扰。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]


## 记忆 vs 泛化的关系

**核心理念**：在真实文本（FineWeb）实验中，当训练数据规模超过模型容量时，非预期记忆下降，**泛化开始占据更大比例**。模型迫于容量限制在样本之间共享信息以节省容量，进而表现出更强泛化。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]

> 背不下去，才会泛化。

## 成员推断与数据安全

论文给出成员推断（Membership Inference）的经验缩放律：^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]

- 关键变量：**Capacity(θ)/∣D∣** — 模型容量与数据集的比值
- 模型容量越大，平均样本越容易被成员推断区分
- 训练数据越大，单个样本被识别越难（∣D∣ 足够大时 F1 → 0.5）
- 成员推断通常比直接抽取更容易，即使抽取率为 0 仍可能有效

**稀有 token 风险更高**：TF-IDF 分析显示，高 TF-IDF 样本（日文、中文、希伯来文等非英语文本）更容易被记住。稀有、重复、异常的样本需要单独关注数据隐私风险。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md]


## 局限

- 仅测试了特定 GPT 类架构和训练设置
- 梯度下降不保证全局最优，因此测量更接近容量**下界**而非上界
- 样本细节、通用规律和训练过程统计痕迹在参数中混合，难以完全分离

## 与现有知识体系的关系

- 与 Scaling Laws 直接相关 — 模型容量（而非参数量）可能是预测泛化行为的更根本变量
- 为 Dario Amodei 的 scaling 论述 提供微观理论基础
- 与 [[entities/loop-engineering-feedback-control-system|Loop Engineering]] 中评估器设计的隐含联系：如果模型记忆容量有限且受数据-容量比驱动，那么"模型是否记住了测试数据"就不是一个 binary 问题，而是 continuum 问题
- 在双下降现象上的发现补充了 ML 理论的核心认知

## 深度分析

### 1. "3.6 bit/参数"衡量的是训练实际写入的信息，而非数值存储能力

bfloat16 每个参数有 16 个物理比特，实测容量却只有约 3.51 bit；fp32 位宽翻倍到 32 bit，容量仅升至约 3.83 bit，增益不到 10%。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:38] 位宽翻倍只换来微小提升，说明瓶颈不在数值编码格式，而在梯度下降实际找到的解只覆盖了参数空间表达能力的一小部分。论文自己明确把这组数字限定为特定 GPT 类架构、训练设置和压缩估计方法下的**经验容量**，并因梯度下降不保证全局最优而强调它更接近容量**下界**而非上界。^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:60] 因此 3.6 bit 不宜当作所有大模型的物理极限引用；但作为"参数量 → 可存信息量"的折算锚点（容量、数据规模、样本稀有度与参考分布共同决定实际记住多少^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:62]），它比任何模糊的定性表述都更可操作。

方法论上值得注意的是测量如何隔离泛化干扰：作者构造的随机序列数据没有可复用规律，模型在这类数据上的似然提升基本只能来自对样本本身的记忆^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:34]，随后随训练集增大出现的记忆平台期被直接定义为容量^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:36]。整个实验覆盖 500K 到 1.5B 参数的 Transformer 语言模型^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:21]，"容量 ≈ α·参数量"的线性关系因此是在受控合成设定下建立的——外推到真实语料和更大规模时应保持谨慎。

### 2. Scaling Law 的解释变量可以从参数量 N 替换为容量 C

若 C ≈ α·N 在受控设定下近似线性，则常规缩放律可整体改写为以容量为自变量的形式。这不只是记号游戏：不同精度、架构、优化器下相同的 N 未必对应相同的 C——fp32 与 bfloat16 的对比已经证明参数量相同而容量不同^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:38]——容量才是跨配置可比的"有效自由度"计数。这给 [[concepts/scaling-laws|Scaling Laws]] 在架构更迭时频繁失灵提供了一个候选解释：它们隐含假设了容量与参数量成正比，而这个比例恰恰随精度和架构漂移。结合 [[entities/model-size-scaling-in-2023-2031|Model Size Scaling in 2023-2031]] 的历史外推，未来参数量增长对应的"可存信息量"增长应以约 3.6 bit/参数折算，而非默认 N 与信息承载能力一一对应。

这一替换还有概念上的红利：论文的问题重构——从"模型能否输出这段文本"转向"模型关于某个数据点到底多知道了多少 bit"^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:19]——本质上是把 Kolmogorov 复杂度的不可操作定义换成了算术编码 + 模型似然的可估计代理。抽取式定义之所以不充分，是因为语言模型可以被提示诱导输出很多字符串，没见过的内容也可能由已有规律推出^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:28]；压缩视角则把"提供信息"变成编码长度的减少量^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:30]，使样本级记忆与分布级泛化在同一量纲下可分。

### 3. 双下降获得机制性解释：容量耗尽迫使信息共享

论文把双下降精确锚定在数据规模越过模型容量的时刻：在合成比特串实验中，当数据规模开始超过容量，双下降现象出现^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:44]。在此框架下可以拆出三段机制：|D| < C 时模型逐样本记忆；接近 C 时测试损失随数据增加不降反升（记住的是无法共享的噪声细节）；|D| > C 后参数装不下逐条样本，模型被迫在样本之间共享信息以节省容量，泛化随之占据更大比例^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:42]。真实文本（FineWeb）实验与合成实验的结论方向一致，说明该机制不依赖随机数据的特殊性质。

这个解释的力度在于：泛化不是"更好的记忆"，而是容量不足的**必然产物**——"背不下去，才会泛化"从格言升级为可检验的机制命题。它的可检验性来自容量本身可独立测量（合成数据 + 压缩增益），因此可以预先计算任何一个模型-数据组合落在双下降曲线的哪一段，而不必事后拟合损失曲线。

### 4. 泄露风险的正确度量是比值而非绝对量

成员推断的经验缩放律以 **Capacity(θ)/|D|** 为关键变量：模型容量越大，平均样本越容易被成员推断区分；训练数据越大，单个样本越难被识别；当 |D| 足够大时成员推断逐渐退化为随机猜测^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:50-52]。这意味着同一个十亿参数模型，训练在 1B token 与 100B token 上泄露风险截然不同——隐私审计的分级变量是比值而非参数量本身。

两条攻击通道的不对称性更关键：成员推断通常比直接抽取更容易，一些情况下即便抽取率已经为 0，成员推断仍可能有效^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:54]。抽取检验的是输出端能否复现原文，成员推断利用的是似然信号，而似然层面的记忆残留正是压缩增益方法所量化的东西——防御效果评估若只看"能不能背出原文"，会系统性低估残留风险。样本侧的分布也不均匀：TF-IDF 最高的一批样本（日文、中文、希伯来文等非英语文本）都被判为已记忆，稀有、重复、异常或更易区分的样本需要单独关注^[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026.md:56]。这与 [[entities/selective-unlearning-amazon-nova-2026|Selective Unlearning]] 类遗忘工作的评测思路相通：遗忘是否成功同样应放在容量框架下用压缩增益量化，而不是只看输出端复现。与 [[entities/loop-engineering-feedback-control-system|Loop Engineering]] 中评估器设计的联系也在此闭合——"模型是否记住了测试数据"由数据-容量比决定，天然是 continuum 问题而非 binary 问题。

## 实践启示

- **隐私审计先算 C/|D| 再定级。** 用 参数量 × 3.6 bit 估算模型容量，与训练 token 数求比值；比值接近或超过 1 的模型-数据组合列为高风险，优先做成员推断红队与重复样本检测，而不是对全部模型无差别扫描。
- **稀有样本单独脱敏。** TF-IDF 高的样本（非英语语料、含 PII、重复异常模式）被判为"已记忆"的比例显著更高；在数据配比阶段对稀有 token 密集的文档做降采样或加噪，比全库统一处理性价比更高。
- **评测集污染按 continuum 监控。** "是否记住了测试数据"取决于训练时的数据-容量比：小模型 + 小评测语料组合最危险。可用论文的算术编码压缩增益方法量化单条评测样本被记忆的程度，替代 binary 的命中/不命中判断。
- **预算固定时优先扩数据而非加轮次。** 容量由参数量决定，加 epoch 只会提高记忆占用、不新增容量；当数据规模跨过 C 之后，继续堆数据的收益才从记忆转向泛化——小模型场景尤其应把预算花在数据量上。

---

→ [[raw/articles/llm-memorization-capacity-36-bit-per-parameter-icml2026|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
- 相关: Agent 架构

