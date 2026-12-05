---

title: "从零构建 LLM 七阶段实战教程"
created: 2026-05-20
updated: 2026-12-05
tags: [llm, transformer, gpt, pretraining, fine-tuning, pytorch, 教程]
rating: 8.0
confidence: 7.5
review_value: 6
sources: [raw/articles/build-llm-from-scratch-7-chapters-zion]
related:
  - "Transformer（LLM 基础架构）"
  - "GPT-2（本文实现的目标模型）"
  - "fine-tuning（分类微调与指令微调方法）"
  - "attention-mechanism（自注意力机制）"
abstract: 从零构建 LLM 的七阶段 PyTorch 教程，覆盖数据预处理、注意力机制、GPT 架构、预训练、分类微调、指令微调全流程，Makeling LLM 风格，所有代码可在笔记本运行。
type: entity

provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
## 核心框架：七阶段构建计划
| 阶段 | 内容 | 关键产出 |
|------|------|---------|
| Stage 1 | 数据准备 + 注意力机制 | 分词器、token 嵌入、位置编码 |
| Stage 2 | 构建 LLM + 预训练 | 1.63 亿参数模型、困惑度从 48,725 → 0.39 |
| Stage 3 | 微调（分类 + 指令） | 分类准确率 95.67%、Alpaca 格式指令微调 |

## Stage 1：数据预处理
### BPE（Byte Pair Encoding，分词算法）
GPT-2 采用 Byte Pair Encoding，词汇表 **50,257 个 token**。核心优势：永不遇到 unknown token——任何词都可以拆成子词甚至单个字符。 ^[raw/articles/build-llm-from-scratch-7-chapters-zion.md]
```python

# GPT-2 BPE 词汇表大小
VOCAB_SIZE = 50257
```

### 词嵌入 + 位置编码
- GPT-2 Small 嵌入维度：**768**
- GPT-3 最大版：12,288
- 位置编码：可训练的位置嵌入，直接加到 token 嵌入上

### 滑动窗口制造训练数据
stride=1 时，输入 [1,2,3] → 输出 [2,3,4]，从一篇短篇小说可造出海量的训练样本对。 ^[raw/articles/build-llm-from-scratch-7-chapters-zion.md]

## Stage 2：GPT 架构实现
### GPT-2 Small 配置（1.24 亿参数）
| 参数 | 值 |
|------|-----|
| 词汇量 | 50,257 |
| 上下文长度 | 1,024 |
| 嵌入维度 | 768 |
| 注意力头数 | 12（每头 64 维） |
| Transformer 层数 | 12 |
| Dropout | 0.1 |
| 参数量 | **1.63 亿**（621 MB @ float32） |

### Transformer Block 结构（Pre-LayerNorm）
```
LayerNorm → Multi-Head Attention → Dropout → Shortcut
LayerNorm → FeedForward → Dropout → Shortcut
```
关键设计：

- **Pre-LayerNorm**：先归一化再进子层，比 Post-LayerNorm 训练更稳定
- **GELU 激活**：比 ReLU 温柔，负数区域也保留非零梯度
- **Shortcut（残差连接）**：给梯度修"高速公路"，无 shortcut 时第一层比第五层梯度小 25 倍
- **FeedForward**：Linear(768 → 3072) → GELU → Linear(3072 → 768)，先扩大 4 倍再缩小

### 因果注意力（不许"开天眼"）
在注意力权重矩阵**右上角加一个上三角掩码**（softmax 前设为 -inf），确保预测第 N 个词时只能看到前 N-1 个词。 ^[raw/articles/build-llm-from-scratch-7-chapters-zion.md]

### 预训练结果
- 训练数据：The Verdict 短篇小说（5,145 tokens）
- 优化器：AdamW
- 10 epochs 后：训练 loss 0.39，验证 loss 6.45（**过拟合**——数据集太小）
| Epoch | Loss | 生成质量 |
|-------|------|---------|
| 1 | 9.78 | "Every effort moves you,,,,,,,,,,"（逗号复读机） |
| 2 | 6.66 | "Every effort moves you, and, and, and..."（"and"复读机） |
| 9 | 0.54 | 开始输出语法正确的句子 |
| 10 | 0.39 | 能写出通顺的英文句子 |

### 解码策略
- **Greedy**：选概率最高 token，安全但无聊
- **Temperature**：temperature=0.1 像严谨科学家，temperature=5 放飞自我
- **Top-k**：只保留概率最高的 k 个 token 再采样

## Stage 3：微调
### 分类微调（专才）
- 数据集：SMS Spam Collection（5,572 条短信），平衡至 747 spam / 747 not-spam
- 冻结大部分参数，只训练：输出层 + 最后一个 Transformer block + 最后的 LayerNorm
- **只用最后一个 token 的输出做分类**（因果注意力掩码保证该 token 看到全部信息）
- 学习率 5e-5，5 epochs，M3 MacBook Air 上跑 **5.65 分钟**
| 指标 | 数值 |
|------|------|
| 训练集准确率 | 97.21% |
| 验证集准确率 | 97.32% |
| 测试集准确率 | **95.67%** |

### 指令微调（通才）
- 数据集：1,100 条指令-回答对（Alpaca 格式）
- 使用 GPT-2 medium（**3.55 亿参数**），因为指令微调任务复杂，小模型撑不住
- **target padding 技巧**：padding token 在 target 中对应位置设为 -100，PyTorch 交叉熵损失自动忽略
- 学习率 5e-5，2 epochs，A100 GPU 上 **52 秒**
- 用 Llama 3 8B 做自动化评估，110 条测试集平均分 **50.32**

## 关键工程细节
1. **涌现能力（emergent behavior）**：GPT-3 96 层、1750 亿参数，没专门学过翻译但能翻译
2. **预训练成本**：GPT-3 花了 **460 万美元**云计算费用
3. **数据规模**：GPT-3 训练了 **3000 亿 token**（9.5 万年阅读量）
4. **节省计算**：每个 batch 各自填充到当前 batch 最长长度，而不是整个数据集最长长度

## 深度分析
### 三阶段脚手架的正确性验证链：从分词计数到官方权重交叉验证

这篇教程最容易被低估的设计，是把庞大的工程问题切成三个可独立验收的阶段：Stage 1（第2-3章）交付分词器与注意力机制，Stage 2（第4-5章）交付可生成的 GPT 模型，Stage 3（第6-7章）交付两种微调范式。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:48-52] 每一环都有可断言的检查点：分词把《The Verdict》的 20,479 个字符切成 4,690 个 token；^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:58] 训练前随机权重输出乱语反而是正确信号——结构已搭好、只是尚未学习；^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:121] 训练后由 loss 曲线与生成文本双轨验收。关键的交叉验证是加载 OpenAI 官方 GPT-2 权重：输入 "Every effort moves you" 能续写出通顺英文，才证明自研架构与官方实现语义对齐。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:146] 这等价于把"实现对不对"与"训练好不好"解耦成两个独立问题——前者用权威权重做单元测试，后者用损失与样本做集成测试。

### 规模不变蓝图：从 5 分钟笔记本到 355 个 V100 年的同一架构

教程的深层主张是 GPT 结构尺度不变：1.24 亿参数的 GPT-2 Small 与 96 层、1750 亿参数的 GPT-3 形状同构，差异只在超参数与数据量——GPT-3 在单张 V100 上要训 355 年。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:95-104] GPT-3 端消耗 3,000 亿 token、460 万美元算力；^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:29-43] 教程端 1.63 亿参数小模型约 5 分钟跑完 10 个 epoch，但验证 loss 停滞在 6.45、训练 loss 降到 0.39 的剪刀差说明：小数据下过拟合是必然事件，**参数量与数据量的配伍才是第一设计变量**，失败是规模信号而非实现错误。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:119-134] 三件结构性装备——残差 shortcut、Pre-LayerNorm、GELU 前馈——让同一蓝图跨数量级稳定堆叠；^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:107-116] 涌现能力则只在另一端出现：GPT-3 没专门学过翻译却能翻译。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:45-46]

### 因果掩码的双重身份：训练约束与自回归生成的同源机制

自注意力是对 RNN"传话走样"缺陷的回应：让每个位置直接回看全部位置，经 Q、K、V 投影、√d_k 缩放、softmax 归一化与加权求和算出上下文向量。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:71-87] 复用率最高的机制是上三角掩码：softmax 前把未来位置设为 -inf，训练时看不到"未来的词"。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:89] 推理时同一掩码让"预测一词、拼回输入、再预测下一词"的自回归循环天然无需防泄漏逻辑。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:45] 它还反向决定微调设计：分类只取最后一个 token 的输出，因为掩码保证它已聚合全部上下文。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:158-159] 注意力权重上的 Dropout（0.1-0.2）把正则化直接作用在相关性分布上。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:90-92] 训练后，top-k 先收缩候选池、温度再调整分布形状，两个旋钮把"学到了什么"与"生成多保守"解耦。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:136-138]

### 微调分工与评估外包：专才、通才与度量权的不对称

Stage 3 是一组刻意安排的对照实验。分类微调把 50,257 维输出头换成 2 类、冻结绝大部分参数只训输出层与最后一个 block，在 M3 MacBook Air 上 5.65 分钟拿到 95.67% 测试准确率且无过拟合。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:152-167] 指令微调用 1,100 条 Alpaca 指令对，^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:170-176] 以 -100 padding 让交叉熵自动忽略填充位，在 A100 上 52 秒把 loss 从 2.637 压到 0.300。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:178-180] 两条路线最深的分野在度量权：分类任务自带真值，测试集即裁判；指令任务没有唯一标准答案——第 1 个 epoch 的改写已语法语义皆通、只是用词与标准答案不同——于是教程把打分权外包给 Llama 3 8B（110 条均分 50.32），这实质是 LLM-as-judge 的前身演练，分数只宜作相对基线。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:181-184] 而"不微调的预训练模型只是复读机"的诊断则划清边界：先用小数据验证架构，再按任务有无唯一真值选择微调范式与评估方式。^[raw/articles/build-llm-from-scratch-7-chapters-zion.md:154]

## 实践启示
1. **小数据集验证流程**：在本地用小数据集验证整个流程（数据处理→模型训练→推理），确认 pipeline 正确后再迁移到大数据集。The Verdict 实验完美承担了这个角色。
2. **参数冻结策略**：微调时冻结大部分参数是工程上常见的选择，可以将分类头视为一个"适配器"（adapter），这与 LoRA 等轻量化微调方法的思想一脉相承。
3. **Batch 内动态 padding**：每个 batch 填充到当前 batch 最长长度而非数据集最长长度，可以显著节省计算资源。这个优化在长上下文场景下尤为重要。
4. **预训练权重加载**：教程直接加载 OpenAI 的 GPT-2 权重验证模型正确性，这是一个重要的工程技巧——先确保模型架构实现正确，再用自己的数据训练。
5. **涌现能力的工程启示**：GPT-3 在 96 层、1750 亿参数时才出现涌现能力，这意味着如果只是在 GPT-2 级别（12 层、1.63 亿参数）工作，很多"神奇能力"可能不会出现，需要有合理的预期管理。

## 相关资源
- [[raw/articles/build-llm-from-scratch-7-chapters-zion]] — 原始文章存档
## 相关实体
- [[entities/karpathy-llm-wiki-v2-2026]]
- [[entities/aws-reinforcement-fine-tuning-llm-as-judge]]
- "LLM Fine-Tuning Cost Breakdown"
- [[entities/how-llms-actually-work-0xkato]]
- [[entities/chatgpt小心翼翼回复风格技术原因]]
- [[entities/huggingface-torch-mlp-fusion-profiling-2026|profiling in pytorch (part 2): from nn.linear to a fused mlp]]

