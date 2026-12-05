---
title: "SFT 数据准备进阶策略：学习曲线 / 子集筛选 / 增强 / 混合"
created: 2026-08-27
updated: 2026-12-04
type: entity
tags: [sft, fine-tuning, data-preparation, data-strategy, machine-learning, aws]
sources: [raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da]
confidence: 0.72
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# SFT 数据准备进阶策略：学习曲线 / 子集筛选 / 增强 / 混合

> AWS ML blog《Preparing data for supervised fine-tuning》系列 Part 2——数据清理与格式化完成后的进阶问题：数据量到底需要多少？该多采集还是选更好子集？人类标注无法规模化时如何生成高质量样例？如何特化模型而不抹掉通用能力？本文覆盖四种进阶策略：学习曲线分析、数据子集选择与过滤、数据增强、数据混合。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md]

## 四种进阶策略

- **学习曲线分析（data readiness）**：用学习曲线评估数据是否足够支撑有效训练——在继续采集或改子集前先判断当前数据集的信号充足度。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md]
- **数据子集选择与过滤**：在「收集更多」与「选择更优子集」之间权衡，通过过滤低信号样例提升训练效率。
- **数据增强**：当人工标注无法规模化时，用合成/增强手段生成高质量训练样例。
- **数据混合**：特化模型的同时不抹掉通用能力——在领域数据与通用数据间做混合配比。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md]

文章引用 Amazon Nova customization 的实践发现，但明确说明「guidance applies to any model you choose」——方法论不绑定特定平台。Part 1 覆盖数据格式化与质量检查（对话格式、低信号样例识别、训练/评估分割防泄漏）。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md]

## 深度分析

### 学习曲线：一次训练读出的数据饱和诊断

学习曲线分析的本质是省掉多次全量训练：对完整数据集只跑一次并保存中间 checkpoint（每 10–20% 训练一档），在留出评估集上逐个打分，即可近似画出「性能 vs 训练 token 量」的扩展曲线。关键是读每次数据翻倍带来的增益，而非只看最终分数——当翻倍数据对主指标提升不足 1–2 个百分点时，同类数据边际收益已枯竭。SFT 不遵循预训练那种单调的 power-law 扩展，数据量本身不保证等比增益，真正起作用的是指令集的覆盖度与深度。反直觉的证据是数据重复可以胜过扩展：固定算力下对 400 条推理样例训练 128 epochs，比单 epoch 训练 51,200 条样例在 AIME/GPQA 上高出 12–26 个百分点。

### 子集选择：少即是多的双重收益

当学习曲线显示饱和时，智能选子集（DEITA、DELIFT、coreset selection）可匹配甚至超过全量训练，收益沿两条独立路径展开：一是剔除冗余与低质量样例提供更干净的梯度信号——AlpaGasus 证明过滤到质量前 20% 的训练更快且得分更高；二是更少的梯度更新让模型更少偏离预训练能力，从而缓解灾难性遗忘。因此子集选择天然是数据混合的互补手段：既能任务特化，又减少遗忘，甚至可能降低对混合本身的依赖。

### 增强数据：风格多样性与验证不可谈判

当标注无法规模化时，增强的三种主流来源各有适用场景——从更强教师模型蒸馏（验证最终答案后保留正确样本）、基础模型自生成后按正确性/自洽性过滤（STaR 的核心）、以及在高风险领域用专家手写样例放大（改写为多风格但保留逻辑步骤）。但增强数据受两条质量原则约束：多样性在于风格而非内容（两条结构不同但都正确的解优于两条相同的解）；验证不可谈判——合成生成是重复与微妙错误最常见的来源，每条增强样本必须通过与人工数据相同的质量门槛并去重过滤。

### 混合的本质是保险而非性能增强

数据混合的首要目的是特化之外保留通用能力，而非提升目标任务指标——混入通用数据往往以牺牲领域指标为代价，因为每条通用 token 都会挤占领域 token。正迁移确实存在：当数据源共享底层推理模式时，Qwen2.5-Coder 的 70:20:10（代码/文本/数学）在编程基准上优于 100% 代码。更隐蔽的是 token 长度失衡：按样本计数仅 5% 的通用数据，若序列更长，按 token 计数可能占据 80% 以上梯度信号——须监控 token 级而非样本级配比。实践框架建议：从指令微调模型出发，先不带混合短训并评估 checkpoint，用两个问题裁决——是否过拟合目标任务、是否回退了需要的通用能力。

### 自动配比优化：DoReMi / RegMix / Dynamic 三法与场景决策表

当候选数据源多到无法手工扫全部组合时，自动化方法以少量算力找到近优权重，三条路线各有分工：DoReMi 训练一个小代理模型，按 excess loss 给高损失域上权，所得权重可可靠迁移到全量训练；RegMix 用多次小规模训练拟合回归，从配比预测性能，适合关心特定下游基准的场景；Dynamic Data Mixing 在训练过程中按各数据源仍在贡献多少动态调权，通常胜过最佳静态配比 2–5%。场景决策表：2–3 个数据源且优先级清晰→手动试 3 个固定比例选最优；超过 5 个源且交互不明→RegMix 用约 50 次小规模运行拟合回归；大规模训练且有代理模型预算→DoReMi；周期性重训、数据持续演进→Dynamic 每次运行中调权。对多数起步者，手动已足够：选 3–5 个反映不同优先级的候选配比短训评估、放大胜者；数据源超过五个或进入定期重训循环时再升级到自动化。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:90-92]^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:94-101]

### 算法级抗遗忘：OSFT 是混合之外的第二条路

数据混合并非对抗灾难性遗忘的唯一手段。OSFT 等算法级方法从权重空间入手：限制每次训练只沿不破坏既有知识的权重方向更新，从机制上防止特化侵蚀预训练能力，且在 Hugging Face PEFT 中可作为即插即用选项直接启用。它尤其适合模型需要随时间反复更新的场景——每轮增量微调都在累积遗忘风险，此时算法级约束比每轮重新调混合配比更省心；而混合与 OSFT 并不互斥，可以叠加使用。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:126]

### 实证配比发现：比例敏感、学习率陷阱与两阶段混合

配比没有普适最优值，实证证据给出几个可迁移的锚点。Amazon Nova 实验显示 50/50 分割在特化与能力保留之间提供强平衡；任务越特化配比越偏目标数据（如医学编码可到 80% 目标），轻量适配（如语气调整）则接近均分，两种情形均掺 5–10% 安全数据。Dong et al. 发现每个技能的绝对数据量比类别间精确比例更关键——某技能偏弱时先补数据，再谈重平衡；Dual-stage Mixed Fine-Tuning 证明先特化、再在通用数据中掺少量特化数据的两阶段训练，优于会遗忘的顺序训练与相互干扰的扁平混合；Cao et al. 则提醒最优配比随模型规模与数据预算变化，必须计划实验。另一个常被忽视的坑是学习率敏感性：SFT 带混合训练时以 LoRA 1e-5、全参 5e-6 为默认起点；多模态数据集中视频占比保持在 20% 以上有助于维持通用基准表现。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:88]^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:105-111]

### 混不混合的裁决细节：过拟合信号、修复顺序与基础模型例外

裁决框架的两个问题由同一次无混合短训回答。过拟合信号有二：训练 loss 持续下降而验证 loss 停滞或回升，或目标任务验证性能在中途 checkpoint 达峰后退化；几千条样例的小数据集风险更高，但没有硬性阈值——取决于 epochs、学习率以及 LoRA 还是全参。修复顺序是先用训练配置止损：更少 epochs、更早停止、降低学习率；若过拟合仍在，混入通用数据以增加梯度多样性可充当进一步的正则。第二个问题是通用技能是否回退：若生产所需的指令遵循、对话或数学/编码能力稳定，则不混合直接上线、省下训练成本；回退超容忍再加混合，并按回退严重度上调通用数据比例。重要例外：从仅做过预训练的基础 checkpoint 出发时总是混合——那里没有可保留的指令遵循或安全行为。数据规模与领域内多样性不能替代测量：2 万条多样的医疗数据集仍可能侵蚀应用依赖的数学/编码能力，框架因此靠测量而非假设。^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:115-120]^[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da.md:124]

## 实践启示

1. **先建评估基准，再谈数据量。** 学习曲线分析的先决条件是代表生产流量的评估集与指标；多数团队发现建基准比备数据更难，基准缺失时先补基准。
2. **用单次训练读饱和点。** 对完整数据集跑一次并保存中间 checkpoint，绘制性能 vs token 曲线；翻倍数据提升不足 1–2% 时，同类数据已无增益，可提前停止省算力。
3. **按饱和方向选择对策。** 曲线早饱和时，用质量/多样性过滤精选高价值子集作为长期训练集（每个重训周期更快，且常比全量得分更高）；若在 100% 处仍在上升，则针对失败案例分析补数据，而非补同分布数据。
4. **增强数据必须过验证关。** 每条合成样本与人工数据同标质检并去重过滤——合成生成是重复与微妙错误的头号来源；同时优先多样化风格而非重复内容。
5. **按 token 而非样本监控混合配比。** 通用数据序列通常更长，样本级 5% 的配比可能在 token 级占据 80% 以上梯度信号；把混合当作通用能力的保险，而非目标任务性能的助推器。
6. **先试无混合，再决定是否混合。** 从指令微调模型出发不带混合短训：若过拟合目标数据或通用能力回退超容忍度，再混入通用数据并按回退严重度调节配比；若两者稳定，不混合以节省训练成本。

## 关系与对比

- [[entities/aws-sagemaker-sft-dpo-tool-calling|SageMaker SFT/DPO 工具调用]] 是 SFT 平台落地实例
- [[entities/exploring-self-distilled-reasoning-for-supervised-fine-tunin|自蒸馏推理用于 SFT]] 是数据增强的一个方向（合成推理数据）
- [[entities/amazon-nova-lite-fine-tuning-cost-effective-vision-detection-model-tuning-case-and-practice|Nova Lite 微调案例]] 提供具体模型微调数据实践
- [[entities/fine-tune-amazon-nova-models-for-accurate-email-data-extract|Nova 邮件数据抽取微调]] 是领域特化数据准备的工程案例

→ [[raw/articles/preparing-data-for-supervised-fine-tuning-part-2-advanced-da|原文存档]]
