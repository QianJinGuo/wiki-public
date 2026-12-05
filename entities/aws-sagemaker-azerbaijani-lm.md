---
title: "AWS SageMaker 阿塞拜疆语 LLM 训练：BBPE 分词 + FSDP + Liger 三阶段方案"
description: "Azercell 与 AWS GAIC 合作，在 6 周内通过自定义 BBPE 分词器（2× 编码效率）、FSDP 分布式训练和 Liger Kernel 优化，在 ml.p5.48xlarge 上实现 23% 吞吐量提升和 58% 内存降低"
created: 2026-06-07
updated: 2026-12-04
type: entity
tags: [aws, sagemaker, llm, low-resource-language, distributed-training, tokenizer]
source: [[raw/articles/aws-sagemaker-azerbaijani-lm]]
sources: [raw/articles/aws-sagemaker-azerbaijani-lm]
confidence: 0.85
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# AWS SageMaker 阿塞拜疆语 LLM 训练：BBPE 分词 + FSDP + Liger 三阶段方案

> 原文存档：[[raw/articles/aws-sagemaker-azerbaijani-lm|原文存档]]

> **Core insight**: 低资源、高形态复杂度语言（如阿塞拜疆语）的 LLM 训练需解决三个相互依赖的瓶颈：编码效率（BBPE 自定义分词器将 fertility 从 3.22 降至 1.59 tokens/word）、GPU 内存利用率（FSDP 将梯度/优化器状态分片，Liger Kernel 融合算子减少中间内存分配）和参数高效微调（两阶段 CPT + LoRA）。三阶段流水线 tokenizer→CPT→LoRA 可复用于任何低资源语言^[raw/articles/aws-sagemaker-azerbaijani-lm.md]

## 自定义 BBPE 分词器设计
阿塞拜疆语形态丰富，单词通过后缀编码语法含义，标准英语优化分词器将其拆解为多个子词碎片。BBPE（Byte-Level Byte-Pair Encoding）从原始字节而非预定义字符集开始迭代合并最频繁字节对，完全覆盖阿塞拜疆语特殊字符。实验了 50k-100k 词汇量，100k 最终选中。评估指标采用 BPB（Bits-Per-Byte）而非 perplexity，因 BPB 以字节级归一化消除词汇差异影响：自定义 tokenizer BPB 0.5795 vs baseline 0.6830，证明效率提升未牺牲建模质量^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

## 阶段二：FSDP + Liger 的 CPT 分布式训练
继续预训练（CPT）阶段主要瓶颈是 GPU 显存：DDP 在 ml.p4d.24xlarge 每 GPU 最高 batch_size=2，FSDP 将参数/梯度/优化器状态分片后降至每 GPU 1.17 GB 模型状态（从 9.23 GB），batch_size 可提升至 14。Liger Kernels 是 LinkedIn 开源的 Triton 实现融合核，将多层 fused 成单次 GPU kernel 发射，进一步减少中间显存分配，ml.p5.48xlarge 上峰值显存从 64GB 降至 27GB（-58%），每 GPU 吞吐量从 63,771 升至 78,319 tokens/s（+23%）^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

## 两阶段 CPT 配置
新增词汇的 CPT 采用两阶段方法：第一阶段冻结主干模型，仅训练 embedding 层，使新 token 表征适应模型已有内部空间；第二阶段解冻全部参数进行完整训练。配置：Phase 1 learning_rate=0.0032，5,000 steps ~3.2 小时；Phase 2 learning_rate=0.0024，15,000 steps ~11.9 小时。使用 2,048 token 上下文窗口（覆盖 90%+ 训练样本），有效 batch_size=224（14 per GPU × 16 GPUs），每步约处理 450k tokens^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

## 阶段三：LoRA 参数高效微调
CPT 后模型可流畅预测阿塞拜疆语 token，但缺乏对话结构概念。LoRA 冻结预训练权重，注入低秩分解矩阵至注意力层（q/k/v/o 投影和 gate/up/down 投影），将可训练参数降至总量一小部分。配置：rank=64，alpha=28，dropout=0.05，max_seq_len=1024。在单卡 ml.g5.8xlarge（A10G）上数分钟完成，使用 Llama-style chat template，assistant-only loss masking 仅惩罚助手响应 token 和 EOT token^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

## 关键数据/实践启示
- 自定义 tokenizer 效果：fertility 从 3.22 降至 1.59 tokens/word，128k 上下文窗口内容容量翻倍^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- BPB 验证：0.5795 vs baseline 0.6830，确认编码效率提升无质量代价^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- FSDP on ml.p4d.24xlarge：batch_size 从 2→14（7×），模型状态 9.23GB→1.17GB^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- FSDP + Liger on ml.p5.48xlarge：batch_size 4→18（4.5×），峰值显存 64GB→27GB（-58%），吞吐量 63,771→78,319 tok/s/GPU（+23%）^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- 两阶段 CPT：Phase 1 仅 embedding adaptation（lr=0.0032，5k steps）→ Phase 2 full training（lr=0.0024，15k steps）^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- LoRA 微调：单卡 A10G 数分钟完成，rank=64, alpha=28, dropout=0.05^[raw/articles/aws-sagemaker-azerbaijani-lm.md]
- 规模可扩展性：1B 模型分布式配置经验证，扩展至更大模型仅需配置变更^[raw/articles/aws-sagemaker-azerbaijani-lm.md]

## 深度分析

### 1. 低资源语言 LLM 的分词器困境
阿塞拜疆语（约 3000 万母语者）形态高度复杂，"kitablardan"（从那些书）一个词携带英语需多词表达的语法信息，英语优化分词器将其切成多个子词碎片，等比压缩固定上下文窗口的实际内容容量^[raw/articles/aws-sagemaker-azerbaijani-lm.md:34-42]。真正的困境在于词表规模是三元权衡：太小则碎片化复活，太大则稀有 token 训练信号不足——原教程在 50k–100k 区间扫描后选定 100k。评估口径同样关键：perplexity 无法跨词表比较，BPB 在字节级归一化才使"效率提升未牺牲质量"成为可验证命题（0.5795 vs 0.6830）。分词器因此不是预处理细节，而是同时锁定训练成本、上下文容量与注意力覆盖上限的一级决策。

### 2. FSDP + Liger Kernel 的分布式训练优化：一条可测的内存阶梯
显存是 CPT 阶段的第一瓶颈：模型状态不止权重，还有梯度、优化器状态与激活，8B 级模型混合精度下可超 100GB，显存利用率直接决定硬件投入能转化为多少吞吐^[raw/articles/aws-sagemaker-azerbaijani-lm.md:46-65]。实测阶梯（ml.p4d.24xlarge，每 GPU 最大 batch）：DDP 2 → FSDP 4 → FSDP+Liger 14（7×）；每 GPU 模型状态 9.23GB → 1.17GB。ml.p5.48xlarge 上叠加 Liger 后峰值显存 64→27GB（-58%）、吞吐 63,771→78,319 tokens/s（+23%）。两者正交是组合成立的前提：FSDP 分片参数/梯度/优化器状态、按需 gather，攻击状态内存；Liger 用 Triton 将多个算子融合为单次 kernel 发射且数值等价，攻击中间激活内存——单函数补丁即可接入、不改分布式设置。而"1B 上验证、放大只改配置"的策略把分布式风险前置消化，是计划扩规模团队可直接复用的工程路径。

### 3. 低资源语言模型的经济价值
Azercell 的动机是电信客服聊天机器人这类明确商业场景，六周与 AWS GenAIIC 合作交付可运行框架；训练以 SageMaker job 形式运行，实例用完即释放、只为实际计算付费，无闲置集群成本——这把"小语种值不值得训"从情怀问题变成可核算的 ROI 问题。对 AWS 的战略回报则是方法论复用（中亚、非洲等低资源语言市场）与生态锁定^[raw/articles/aws-sagemaker-azerbaijani-lm.md:14-26]。

### 4. Fertility 是计算经济学变量：BBPE 如何改写成本账本
fertility 3.22→1.59 tokens/word 在三个层面传导为成本变化。推理侧：同样内容输出 token 减半，按 token 计费场景下单次请求成本直接减半。训练侧：同一语料按自定义分词器计约 2.5B tokens，按 fertility 比例推算基线分词器约需两倍 token 量；有效 batch 224 × 2048 上下文每步约处理 45 万 tokens，单 epoch 约 4.3 小时——fertility 减半意味着每个内容单元的训练算力同步减半。能力侧：128k 窗口从约 4 万词扩到约 8 万词，助手一次可见的对话史与文档翻倍。两个约束需记住：词表扩到 100k 使 embedding 参数变大、Phase 1 适配成本上升；fertility 收益是语言特定的，方法可迁移而数字不可迁移^[raw/articles/aws-sagemaker-azerbaijani-lm.md:69-83]。

### 5. 两阶段 CPT + LoRA 是一套课程设计：表征对齐 → 知识注入 → 行为塑形
把三阶段读成课程序列更能看清意图。Phase 1 冻结主干、只训 embedding（lr=0.0032，5k steps）：10 万个新 token 以随机初始化向量进入，先让它们在不扰动已有知识的前提下找到座位——先识字、不动语法。Phase 2 全参解冻但 lr 降至 0.0024（15k steps）：刻意降学习率以保住适配阶段获得的知识，再深度注入阿塞拜疆语模式——这与常见"先小后大"的 warmup 直觉相反，理由是知识保持而非收敛速度。LoRA 是最后一层行为课：rank=64、alpha=28 注入注意力与 FFN 投影，lr=1e-4 比 CPT 高一个量级——适配器矩阵随机初始化、需要更强梯度；配合 chat template 与 assistant-only loss masking，把学习容量全部花在生成恰当回复而非记忆用户输入上。三阶段各自锁定不同的参数子集、目标与学习率量级，这种分幕设计才是六周时间表可行的真正原因^[raw/articles/aws-sagemaker-azerbaijani-lm.md:73-83]^[raw/articles/aws-sagemaker-azerbaijani-lm.md:87-95]。

## 实践启示

### 1. 低资源语言 LLM：优先投资数据而非模型架构
在训练数据有限的情况下，更先进的架构带来的边际收益远小于更多高质量数据。优先建立数据收集和清洗流程^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

### 2. 分词器选择：BBPE 对低资源语言更优
如果训练语料 <10B tokens，BBPE 通常比标准 BPE 产生更紧凑的 token 序列，训练效率更高^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

### 3. 分布式训练：FSDP + Liger 是 SageMaker 最佳实践
中小团队在 SageMaker 上训练 LLM 时，FSDP + Liger Kernel 组合提供了最佳的性能/复杂度比——无需手动配置 ZeRO 阶段和梯度检查点^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

### 4. 不要低估文化适配的难度
语言模型不只是翻译工具——文化背景、礼仪规范、禁忌话题都需要在对齐阶段处理。邀请本地社区参与评估是必须的^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

### 5. 用教程作为起点而非终点
AWS 教程提供了可运行的基础流水线，但生产化需要自行补齐：持续数据更新、用户反馈循环、A/B 测试框架和监控告警^[raw/articles/aws-sagemaker-azerbaijani-lm.md]。

## 相关实体
- [[entities/aws-reinforcement-fine-tuning-llm-as-judge]]
- [[entities/fine-tune-llm-with-databricks-unity-catalog-and-amazon-sagemaker]]
- [[entities/aws-sagemaker-capacity-aware-inference-fallback]]
- [[entities/aws-sagemaker-ai-agent-guided-workflows-finetuning]]
- [[entities/aws-grpo-rlvr-sagemaker-math-reasoning]]

## 相关引用
^[raw/articles/aws-sagemaker-azerbaijani-lm.md]