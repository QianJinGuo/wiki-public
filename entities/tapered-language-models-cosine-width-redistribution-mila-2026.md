---
title: "Tapered Language Models：锥形参数分配的免费午餐"
created: 2026-06-29
updated: 2026-12-08
type: entity
tags: [architecture, parameter-efficiency, transformer, tapering, zero-cost-improvement, moe]
sources:
  - raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026
confidence: 0.85
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Tapered Language Models：锥形参数分配的免费午餐

## 摘要

Mila（魁北克人工智能研究所）、康奈尔大学、蒙特利尔大学的联合研究，提出 Tapered Language Models（TLMs）：沿深度方向对 FFN 宽度进行余弦递减分配，前段 1.5x、后段 0.5x，平均宽度不变，总参数量和计算量完全不变。在 440M Transformer 上实现困惑度从 16.28 到 14.44 的改善（-1.84 点），零额外参数和 FLOPs。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]

论文：[arXiv:2606.23670](https://arxiv.org/abs/2606.23670)^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]


## 核心要点

### 问题动机：层重要性的不均匀性

Transformer 及几乎所有后续架构都采用均匀层结构——每层参数量完全相同。但大量实验证据表明层重要性并不均匀：^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]


- **提前退出实验**：模型未到最后一层答案已定型
- **层剪枝**：砍掉后面层，表现几乎不受影响
- **可解释性研究**：浅层抓语法，深层处理语义

核心疑问：既然层重要性不均匀，为什么"脑容量"要均匀分配？^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]

### TLMs 的技术方案

选定模型中决定参数量的维度（如 FFN 宽度），沿深度方向单调递减，保证平均宽度等于原固定值。总参数量和计算量完全不变，分布形状从"长方形"变"楔形"。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]


### 三种递减曲线对比

| 曲线类型 | 形状特征 | 直觉类比 |
|----------|----------|----------|
| 线性递减 | 匀速下降 | 匀速关店 |
| S 形递减 | 中段急速收缩 | 突然集中闭店 |
| **余弦递减** | 两头平缓，中段渐收 | **最优配置** |

余弦递减之所以最优，在于它在浅层保留充足容量（用于特征提取），在深层平滑缩减（避免突然丢容量导致的性能断崖），同时在中段实现最大的容量重新分配。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md]


## 深度分析

### 实验验证：单一配置的跨架构泛化力

**基准实验（440M Transformer）**：余弦递减最优配置为前段 1.5x、后段 0.5x，困惑度 16.28 → 14.44，改善 **1.84 个点**，零额外参数和 FLOPs——纯粹的"免费午餐"。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:47-49] 值得注意的是 1.84 点在语言建模基准上属于显著量级：通常需要数倍的参数或数据增量才能换取同幅度的困惑度下降，而这里总容量严格守恒，收益完全来自分配形状。

**跨架构验证的关键含义**：同一配置（余弦递减 1.5/0.5）不做任何重调，直接搬到带门控机制的注意力模型、Hope-attention（自我修改记忆）、Titans（神经长期记忆）三种架构，在 760M 和 1.3B 两个规模上形成 4×2=8 组对比，锥形化模型全部提升。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:51-58] 这说明"深层容量冗余"不是某个特定架构的偶然现象，而是均匀层设计这一共同假设的系统性缺陷。配置跨规模、跨架构的零重调迁移也暗示：最优递减形状对超参搜索的敏感度较低，工程上可以直接作为默认起点，而非每次都要重新调参。

**长上下文能力验证**：Needle-in-a-Haystack 测试确认锥形化不牺牲长上下文检索。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:58-61] 这排除了一个重要疑虑——后段宽度减半可能损害深层对远距离信息的整合能力；实测并未发生，与"深层在重复强调而非新造表征"的机制解释自洽。

### 原因解释：深层冗余假说的直接证据

研究者的机制测量针对 GPT-2 逐层进行：计算每层 FFN 输出与已有信息流的相似度，发现越往深处，新写入内容与已有信息越像——后段层更多在"重复强调"而非"创造"新理解。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:62-66] 这一发现与三条独立证据链互相印证：^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:27-34]

- **提前退出实验**：模型未到最后一层答案已定型；
- **层剪枝**：砍掉后段层，表现几乎不受影响；
- **可解释性研究**：浅层抓语法，深层处理语义。

三者从行为、结构、表征三个互补角度指向同一结论：均匀层结构隐含地假设了各层价值均等，而实际的计算负荷前重后轻。TLMs 的做法是把容量分配显式对齐到真实的层间价值分布——把资源从"重复强调"的层挪给真正"创造理解"的层。这与彩票假说（Lottery Ticket Hypothesis）中"网络含大量冗余参数"的观点一致，但 TLMs 提供了更直接的工程解法：不需要事后剪枝再重训练，而是在初始化时就把冗余预算省下来。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:68-70]

### 与相关技术的对比：零成本范式的定位

| 方法 | 思路 | 是否改变总参数 | 是否改变计算量 |
|------|------|----------------|----------------|
| **TLMs** | 重分配宽度形状 | ❌ 不变 | ❌ 不变 |
| MoE（混合专家） | 稀疏激活专家 | ✅ 增加 | ❌ 不变（稀疏） |
| 知识蒸馏 | 压缩到小模型 | ✅ 减少 | ✅ 减少 |
| 剪枝 | 移除冗余参数 | ✅ 减少 | ✅ 减少 |
| 量化 | 降低数值精度 | ❌ 不变 | ❌ 不变（但单次运算更快） |

与 [[entities/moe-architecture|MoE]]、[[entities/quantization-techniques|量化]]、蒸馏、剪枝相比，TLMs 的独特之处在于参数量、计算量、数值精度三者全部守恒，性能提升完全来自"形状"这一个自由度。这是与量化并列的"零成本"优化范式，但两者作用于正交维度：量化压缩单次运算的精度，TLMs 重塑容量沿深度的分布。与 MoE 的组合尤其值得期待——MoE 在宽度维度引入稀疏专家，TLMs 规定总宽度的深度轮廓，两种"同算力下更高效"的范式在原理上并不冲突，理论上可叠加。

放在 [[concepts/scaling-laws|Scaling Laws]] 的视角下，TLMs 的意义是改写"参数预算如何转化为能力"的分配函数：同样的参数总账换一种花法，等效于在相同 FLOPs 下获得略优的模型。推理侧还有一个隐含收益：前段 1.5x / 后段 0.5x 意味着后段层的 FFN 权重访存与计算相应下降，前段相应上升，这种负载轮廓对流水线并行与显存规划有实际影响。该结论对 [[concepts/transformer-architecture|Transformer]] 主管线之外的变体（门控注意力、Titans 类记忆层）同样成立，表明其适用面超出标准 Transformer。^[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026.md:51-58]

### 技术边界与开放问题

- **架构迁移的边界**：验证集中在 Transformer 变体上，对 SSM 等状态空间架构的效果待确认——若状态更新机制改变了各层"新颖写入"的比例，最优曲线形状可能随之不同。
- **最优形状的规模依赖**：1.5x/0.5x 在 440M 到 1.3B 之间保持有效，但更大规模下深层冗余是否加剧（从而允许更陡的锥度）仍是开放问题，最优递减曲线和比例可能随模型规模变化。
- **宽度以外的自由度**：论文只调 FFN 宽度；注意力头数、KV 维度、残差宽度等其他决定参数量的维度能否同样锥形化，尚未系统检验。
- **下游任务差距**：1.84 点困惑度改善的绝对量级明确，但对推理、代码、长文等下游能力的实际提升幅度需要单独评估——困惑度与下游表现并非恒等映射。


## 实践启示

### 工程落地建议

1. **新模型训练**：在初始化阶段就采用锥形宽度分配，无需修改训练流程
2. **已有模型改造**：对于已训练好的均匀模型，可以尝试逐层宽度调整 + 微调
3. **与 MoE 结合**：TLMs 重分配宽度、MoE 稀疏激活——两种"同算力下更高效"的范式可能叠加
4. **超参数选择**：余弦递减 + 前段 1.5x/后段 0.5x 是经过充分验证的默认配置

### 局限性

- 论文主要在 Transformer 变体上验证，对非 Transformer 架构（如 SSM）的效果待确认
- 1.84 点困惑度改善在绝对值上显著，但对下游任务的实际提升幅度需要进一步评估
- 最优递减曲线和比例可能随模型规模变化

### 与现有知识库的关联

- MoE（混合专家）：MoE 通过稀疏激活压成本，TLMs 通过重分配宽度——两种"同算力下更高效"的互补范式
- DeepSeek V3：DeepSeek 的 MLA 也是在参数效率上做文章，TLMs 提供更底层的维度
- Transformer 架构：对 Transformer 均匀层假设的根本性挑战

→ [[raw/articles/tapered-language-models-cosine-width-redistribution-mila-2026|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

