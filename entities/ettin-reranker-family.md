---

title: Ettin Reranker Family
type: entity
tags: [reranker, cross-encoder, sentence-transformers, huggingface, modernbert, distillation, ml, nlp, information-retrieval]
created: 2026-05-21
updated: 2026-12-11
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
sources: [raw/articles/ettin-reranker-family]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Ettin Reranker Family

## 模型概览

该系列包含六个尺寸变体，均采用相同的模块化架构，仅在 backbone 规模上有所区别 ： ^[raw/articles/ettin-reranker-family.md]

| 模型 | Backbone | Hidden size | Layers | 参数量 |
|------|----------|-------------|--------|--------|
| [`cross-encoder/ettin-reranker-17m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-17m-v1) | [`jhu-clsp/ettin-encoder-17m`](https://huggingface.co/jhu-clsp/ettin-encoder-17m) | 256 | 7 | 17.6M |
| [`cross-encoder/ettin-reranker-32m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-32m-v1) | [`jhu-clsp/ettin-encoder-32m`](https://huggingface.co/jhu-clsp/ettin-encoder-32m) | 384 | 10 | 32.8M |
| [`cross-encoder/ettin-reranker-68m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-68m-v1) | [`jhu-clsp/ettin-encoder-68m`](https://huggingface.co/jhu-clsp/ettin-encoder-68m) | 512 | 19 | 68.6M |
| [`cross-encoder/ettin-reranker-150m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-150m-v1) | [`jhu-clsp/ettin-encoder-150m`](https://huggingface.co/jhu-clsp/ettin-encoder-150m) | 768 | 22 | 150.9M |
| [`cross-encoder/ettin-reranker-400m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-400m-v1) | [`jhu-clsp/ettin-encoder-400m`](https://huggingface.co/jhu-clsp/ettin-encoder-400m) | 1024 | 28 | 401.6M |
| [`cross-encoder/ettin-reranker-1b-v1`](https://huggingface.co/cross-encoder/ettin-reranker-1b-v1) | [`jhu-clsp/ettin-encoder-1b`](https://huggingface.co/jhu-clsp/ettin-encoder-1b) | 1792 | 28 | 1.00B |

所有模型均支持最高 **8192 tokens** 的上下文长度，这得益于 ModernBERT 的 long-context 预训练设计 。 ^[raw/articles/ettin-reranker-family.md]

## 核心设计

### Architecture

每个 reranker 的分类头包含 4 个模块 ： ^[raw/articles/ettin-reranker-family.md]

```
1. Transformer(FA2)        # 基础 Transformer，使用 Flash Attention 2
2. Pooling(cls)             # CLS pooling 策略（实验证明优于 mean pooling）
3. Dense(H, H, bias=False, GELU)  # 中间非线性层
4. LayerNorm(H)            # 层归一化
5. Dense(H, 1, scores)     # 输出单标量 relevance score
```

与标准的 `AutoModelForSequenceClassification` 不同，该架构使用 `AutoModel` 加载 Transformer（即 "headless" Transformer），这一设计允许 **sequence unpadding** 以适配 Flash Attention 2，在中等文档长度下可获得 **1.7x-8.3x** 的速度提升 。 ^[raw/articles/ettin-reranker-family.md]

### 训练方法：Pointwise MSE Distillation

Ettin Reranker 采用 **pointwise MSE 蒸馏** 而非传统的对比学习或 pairwise loss ： ^[raw/articles/ettin-reranker-family.md]

- **Teacher**: [`mixedbread-ai/mxbai-rerank-large-v2`](https://huggingface.co/mixedbread-ai/mxbai-rerank-large-v2)（1.54B 参数量）
- **Loss**: [`MSELoss`](https://sbert.net/docs/package_reference/cross_encoder/losses.html#mseloss)，直接拟合教师模型的原始 logits（范围约 [-12, 22]）
- **Training data**: ~143M `(query, document, teacher_score)` 三元组

作者选择蒸馏而非传统对比学习的原因在于：人工标注的正样本成本高且规模受限，而 MSE 蒸馏可以直接利用教师模型的细粒度相关性分数进行学习 。 ^[raw/articles/ettin-reranker-family.md]

### 训练数据

数据集 [`cross-encoder/ettin-reranker-v1-data`](https://huggingface.co/datasets/cross-encoder/ettin-reranker-v1-data) 包含约 143M 三元组，来源于两个部分 ： ^[raw/articles/ettin-reranker-family.md]

1. **LightOn 预训练数据**（[`lightonai/embeddings-pre-training`](https://huggingface.co/datasets/lightonai/embeddings-pre-training)）：32 个 broad-domain 细分，涵盖 MTP、FW-EDU、Reddit、PAQ、S2ORC、Amazon、Wikipedia、MS MARCO 等领域，约 110M 三元组 ^[raw/articles/ettin-reranker-family.md]
2. **重排序的检索数据**（[`lightonai/embeddings-fine-tuning`](https://huggingface.co/datasets/lightonai/embeddings-fine-tuning)）：7 个细分（msmarco、hotpotqa、trivia、nq、squadv2、fiqa、fever），每个 query 有 2048 个候选文档，用教师模型重排序后按 quantile-anchor 方法采样 64 个 ^[raw/articles/ettin-reranker-family.md]

## 性能表现

### MTEB(eng, v2) Retrieval Benchmark

在 [MTEB](https://github.com/embeddings-benchmark/mteb) 英文检索基准上，Ettin Reranker 家族在各自参数量级上均达到 **state-of-the-art** ： ^[raw/articles/ettin-reranker-family.md]

| Reranker | 参数量 | MTEB NDCG@10 |
|----------|--------|--------------|
| [`Qwen/Qwen3-Reranker-4B`](https://huggingface.co/Qwen/Qwen3-Reranker-4B) | 4.02B | 0.6367 |
| [`mixedbread-ai/mxbai-rerank-large-v2`](https://huggingface.co/mixedbread-ai/mxbai-rerank-large-v2)（教师） | 1.54B | 0.6115 |
| **[`cross-encoder/ettin-reranker-1b-v1`](https://huggingface.co/cross-encoder/ettin-reranker-1b-v1)** | **1.00B** | **0.6114** |
| **[`cross-encoder/ettin-reranker-400m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-400m-v1)** | **401M** | **0.6091** |
| **[`cross-encoder/ettin-reranker-150m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-150m-v1)** | **151M** | **0.5994** |
| **[`cross-encoder/ettin-reranker-68m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-68m-v1)** | **68.6M** | **0.5915** |
| **[`cross-encoder/ettin-reranker-32m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-32m-v1)** | **32.8M** | **0.5779** |
| **[`cross-encoder/ettin-reranker-17m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-17m-v1)** | **17.6M** | **0.5576** |

值得注意的是，1B 模型与教师模型的差距仅 **0.0001**，400M 与教师的差距也只有 0.0024 。 ^[raw/articles/ettin-reranker-family.md]

### 速度基准

在 H100 GPU（bf16 + FA2 + unpadding）上的吞吐量对比 ： ^[raw/articles/ettin-reranker-family.md]

| 模型 | 参数量 | pairs/second |
|------|--------|--------------|
| [`cross-encoder/ettin-reranker-17m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-17m-v1) | 17M | 7517 |
| [`cross-encoder/ettin-reranker-32m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-32m-v1) | 32M | 6602 |
| [`cross-encoder/ettin-reranker-68m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-68m-v1) | 68M | 4913 |
| [`cross-encoder/ettin-reranker-150m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-150m-v1) | 150M | 3237 |
| [`cross-encoder/ettin-reranker-400m-v1`](https://huggingface.co/cross-encoder/ettin-reranker-400m-v1) | 400M | 1738 |
| [`cross-encoder/ettin-reranker-1b-v1`](https://huggingface.co/cross-encoder/ettin-reranker-1b-v1) | 1B | 928 |

相比同尺寸的 `ms-marco-MiniLM-L*-v2` 系列，Ettin Reranker 在质量和速度上均有显著优势 。 ^[raw/articles/ettin-reranker-family.md]

## 使用方法

### 基本调用

```python
from sentence_transformers import CrossEncoder

model = CrossEncoder("cross-encoder/ettin-reranker-32m-v1")
scores = model.predict([
    ("Where was Apple founded?", "Apple Inc. was founded in Cupertino, California in 1976 by Steve Jobs, Steve Wozniak, and Ronald Wayne."),
    ("Where was Apple founded?", "The Fuji apple is an apple cultivar developed in the late 1930s."),
])

# [11.393298  2.968891]  <- larger means more relevant
```

### 推荐配置（最高吞吐量）

```python
from sentence_transformers import CrossEncoder

model = CrossEncoder(
    "cross-encoder/ettin-reranker-32m-v1",
    model_kwargs={
        "dtype": "bfloat16",
        "attn_implementation": "flash_attention_2",
    },
)
```

需要安装 `kernels` 包以获得 Flash Attention 2 支持 。 ^[raw/articles/ettin-reranker-family.md]

### Retrieve-then-Rerank 流水线

典型生产部署采用两阶段架构 ： ^[raw/articles/ettin-reranker-family.md]

```python
from sentence_transformers import SentenceTransformer, CrossEncoder

# 阶段1：快速 embedding 检索（亚毫秒级）
embedder = SentenceTransformer("sentence-transformers/static-retrieval-mrl-en-v1")
reranker = CrossEncoder("cross-encoder/ettin-reranker-68m-v1")

# 编码 + 检索 top-100
query_emb = embedder.encode_query(query, convert_to_tensor=True)
corpus_emb = embedder.encode_document(corpus, convert_to_tensor=True)
scores = embedder.similarity(query_emb, corpus_emb)[0]
top_k_idx = scores.topk(min(100, len(corpus))).indices.tolist()

# 阶段2：精排序
top_k_docs = [corpus[i] for i in top_k_idx]
ranked = reranker.rank(query, top_k_docs, top_k=5, return_documents=True)
```

## 与其他模型的关系

- **Ettin encoders**：Ettin Reranker 的 backbone，来源于 JHU CLSP 的 [Ettin](https://huggingface.co/collections/jhu-clsp/encoders-vs-decoders-the-ettin-suite) 项目，是 ModernBERT 风格的编码器
- **mxbai-rerank-large-v2**：蒸馏的教师模型，Ettin Reranker 1B 与其差距仅 0.0001
- **ms-marco-MiniLM-L*-v2**：传统的 reranker 基线，Ettin Reranker 在所有尺寸上均显著优于该系列

## 技术亮点总结

1. **蒸馏优先**：选择 MSE 蒸馏而非对比学习，避免了 hard negative 标注成本高、false negative 多的缺点 ^[raw/articles/ettin-reranker-family.md]
2. **模块化架构**：使用 headless Transformer + Flash Attention 2 + unpadding 实现高效注意力，相比 AutoModelForSequenceClassification 有显著速度优势 ^[raw/articles/ettin-reranker-family.md]
3. **超大规模预训练数据**：143M 三元组覆盖 broad-domain 和检索特定任务，single-stage 训练即可在不同尺寸间迁移 ^[raw/articles/ettin-reranker-family.md]
4. **全尺寸 SoTA**：17M 到 1B 每个尺寸级别均达 state-of-the-art，1B 模型几乎追平教师 ^[raw/articles/ettin-reranker-family.md]

## 深度分析

### 蒸馏 vs 对比学习：成本结构决定上限

主流 reranker 配方（对比/pointwise/pairwise/listwise loss）都建立在人工标注三元组上，瓶颈是结构性的：正样本标注贵、跨领域难扩展；模型只能见到被标注过的极小 (query, document) 子集，hard negative mining 又在其中制造大量 false negative（Hard Negatives, Hard Lessons 有实证）；二值标签还违背"相关性是连续谱"的真实语义。^[raw/articles/ettin-reranker-family.md:428-430] MSE 蒸馏用一次交换绕开全部三个缺陷：让教师对未标注语料批量产出连续分数，学生以 pointwise MSE 直接拟合原始 logits（约 [-12, 22]，不做重缩放），监督信号从"昂贵、稀疏、二值"变成"免费、稠密、连续"——143M 级训练集只有这条路铺得出来。[[concepts/model-distillation-compression]] ^[raw/articles/ettin-reranker-family.md:432-436]

结果在 1B 档近乎理想：学生以 54% 的参数差距把 NDCG@10 追到只差 0.0001。^[raw/articles/ettin-reranker-family.md] 蒸馏的另一面是上限封顶：Qwen3-Reranker-4B 仍比 1B 学生高 0.025，继续涨分需要更强的教师——教师代际升级是唯一涨分路径，同一脚本即可持续产出更强学生。^[raw/articles/ettin-reranker-family.md:278-278] ^[raw/articles/ettin-reranker-family.md:683-683]

### Hard negative 的经济学：从"挖掘"到"分层采样"

传统 mining 的隐含成本正是 false negative：被检索器判为难例的文档可能其实相关，当作负样本训练等于给学生喂噪声。^[raw/articles/ettin-reranker-family.md:430-430] Ettin 把挖掘问题转化为教师重排序后的分层采样：每个 query 的 2048 个候选经教师重打分后取 64 个——32 个来自分数头部（正样本+最难负例），32 个取自排序中段的"中等难度"负例。^[raw/articles/ettin-reranker-family.md:443-443] 头部样本保证信号强度，中段样本保住难度梯度与分数方差；昂贵的"挖掘"由此变成教师推理的一次批处理开销。

### Encoder 对 Decoder：学生为什么比教师快 2.4 倍

教师 mxbai-rerank-large-v2 是 Qwen2 系 decoder，每个 pair 都要套 prompt 模板；学生 backbone 是 ModernBERT 式 encoder（RoPE+GeGLU、2T tokens 预训练、8192 上下文），双向注意力直接编码 pair，无模板开销。^[raw/articles/ettin-reranker-family.md:167-167] 于是 1B 学生继承教师的校准与判断、甩掉运行时包袱：928 vs 387 pairs/s（2.4x）。^[raw/articles/ettin-reranker-family.md:318-318] 这揭示了 reranker 蒸馏的独特形态——教师的价值在"判断"而非"架构"，判断可以蒸进一个推理便宜得多的 encoder 壳里。Decoder 路线的扩展极限也可见：Qwen3-Reranker-4B 原生上下文在单张 H100 80GB 放不下，评测只能截断到 8192，分数还被低估。^[raw/articles/ettin-reranker-family.md:244-244]

边界：训练数据全部为英文语料（MS MARCO、Wikipedia、Reddit、S2ORC 等），模型卡明确 language=en——纯英文 reranker，所有对比只在 MTEB(eng, v2) 英文基准上成立，中文/多语言场景不能外推。^[raw/articles/ettin-reranker-family.md:565-565] ^[raw/articles/ettin-reranker-family.md:194-196]

### 基准定位：参数归一化后的错位竞争

把主表按参数归一化，Ettin 每一档都挤进"上一代大模型的分数带"：32M（0.5779）以 17 倍参数差距超过 568M 的 bge-reranker-v2-m3（0.5526）；68M（0.5915）几乎打平 596M 的 Qwen3-Reranker-0.6B（0.5940），是生产选型的质量甜蜜点；150M（0.5994）是 600M 以下最强；2.44B 的 jina-reranker-m0（0.5856）被 68M 学生以约 1/35 的参数超过。^[raw/articles/ettin-reranker-family.md] ^[raw/articles/ettin-reranker-family.md:224-233] ^[raw/articles/ettin-reranker-family.md:272-274] 这不是小模型魔法，而是两代配方的代差：MiniLM/bge-v1 一代由二值标注训练，Ettin 由 143M 连续教师分数蒸出，同等参数下监督信号密度不同。边际递减同样真实：150M→400M→1B 增量从 +0.0097 收窄到 +0.0023，400M 后质量曲线趋平，堆参数买到的更多是"追平教师"。^[raw/articles/ettin-reranker-family.md:222-224]

### 速度的来源：三层乘子与 padding 陷阱

Table 2 消融把加速拆成三层乘子：bf16（1B 独享 5.6x——显存减半让 auto-batch 搜到更大 batch）、FA2 内核、unpadding 再乘 1.78x-2.45x。反直觉的一行：bf16+FA2+padding 在所有尺寸上都比 bf16+SDPA 慢——FA2 偏好 unpadded 格式，喂 padded 输入既付格式转换的记账开销，又继续为 padding token 算注意力。^[raw/articles/ettin-reranker-family.md:380-391] gte-reranker-modernbert-base 与 granite 两个 150M 同 backbone 对手恰好卡在这一档，2.3x 差距不是架构差异，而是 AutoModelForSequenceClassification 加载器保住了 padding；模块化 Transformer 则把 unpadded 输入穿透到每一层。^[raw/articles/ettin-reranker-family.md] ^[raw/articles/ettin-reranker-family.md:314-316] 这套加速只对模块化 Transformer 构建的 CrossEncoder 成立；CPU 场景完全反转，bf16/FA2/unpadding 全部失效，速度回归参数量排序。^[raw/articles/ettin-reranker-family.md:409-409] ^[raw/articles/ettin-reranker-family.md:372-372]

消费者 GPU 上：17M 在 RTX 3090（9008 pairs/s）反超 H100（7517），极小尺寸下算力不是瓶颈；中段排名洗牌（MiniLM 反超 32M/68M，1B 落后 mxbai-rerank-base-v2 的 189 vs 221），但教师替换叙事不变——1B 对教师仍有 2.7x。^[raw/articles/ettin-reranker-family.md] ^[raw/articles/ettin-reranker-family.md:327-347]

### 配方可复制性：一次收敛、单脚本、数据换 epoch

六个尺寸共用同一单阶段配方，仅 LR 与 global batch size 随尺寸变化；LR 用最终数据约 15% 子集做小网格搜索后干净迁移到全量。^[raw/articles/ettin-reranker-family.md] ^[raw/articles/ettin-reranker-family.md:422-424] num_train_epochs=1 的注释直言"用更多数据换更多 epoch"，配合 143M 三元组把扩展轴从训练轮数转移到数据规模。^[raw/articles/ettin-reranker-family.md:453-453] 评估侧，NanoBEIR 每 5% 步评一次、单 run 评估 20 次充当 metric_for_best_model，最终 checkpoint 再以完整 MTEB 择优（NanoBEIR 选中者除 68m 外全部胜出）。^[raw/articles/ettin-reranker-family.md:485-485] 整个训练脚本是 ~150 行单文件，切尺寸只改 ENCODER_SIZE 一个变量，配方刻意简单是给社区留改进空间。^[raw/articles/ettin-reranker-family.md:489-489] 对 [[entities/rag-chunk-embedding-rerank-pipeline]] 一类管线，这意味 reranker 升级可独立于 embedder 迭代，且不消耗人工标注预算。

## 实践启示

**1. 立即替换 MiniLM 基线**：对于仍在使用 `ms-marco-MiniLM-L*-v2` 系列的生产系统，17M 和 32M 是零风险的 drop-in 替换。17M 比 MiniLM-L12-v2 快 2.3 倍且 NDCG@10 高 +0.051；32M 比 568M 的 BAAI/bge-reranker-v2-m3 快 17 倍且更准确。只需修改模型名称，所有现有调用代码无需改动 。 ^[raw/articles/ettin-reranker-family.md]

**2. 生产部署务必启用 bf16+FA2 组合**：标准配置应为 `model_kwargs={"dtype": "bfloat16", "attn_implementation": "flash_attention_2"}`，并通过 `pip install kernels` 安装预编译 FA2 kernels。bf16 对大模型的加速贡献最大（1B 模型：bf16+SDPA 比 fp32+SDPA 快 5.6 倍），FA2 unpadding 再叠加 1.78x-2.45x。小模型（17M/32M）尤其推荐开启，32M 在该配置下达到 6602 pairs/s 。 ^[raw/articles/ettin-reranker-family.md]

**3. 高 QPS 场景优先考虑 68M 而非 150M**：68M 在 4913 pairs/s 速度下提供 0.5915 NDCG@10，与 150M 的 0.5994 仅差 0.008，但速度快 1.5 倍。在 retrieve-then-rerank 流水线中，reranker 的作用是对 top-100 做精排，NDCG@10 的微小差距在 top-5 结果中几乎不可感知，而吞吐量差异直接影响单实例支持的并发量 。 ^[raw/articles/ettin-reranker-family.md]

**4. 使用 NanoBEIR 作为快速实验评估集**：NanoBEIR（13 个数据集子集，50 queries/dataset）比完整 MTEB（10 个任务）评估速度快数倍，但与完整 MTEB 的 checkpoint 选择高度一致（20 次/训练-run 的 eval 可行）。在进行模型尺寸选择、LR 超参搜索或架构消融时，先在 NanoBEIR 上快速迭代，最终用完整 MTEB 验证，可显著缩短实验周期 。 ^[raw/articles/ettin-reranker-family.md]

**5. 关注 embedding model + reranker 配对效应**：单独比较 reranker 质量不够——6 个 embedding model 搭配 Ettin Reranker 家族产生 36 种组合。固定 reranker 切换 embedder，或固定 embedder 切换 reranker，组合效果差异可能超过单个组件的升级收益。生产选型时应以端到端 pipeline（NDCG@10）为评估指标，而非孤立的模型 benchmark 。 ^[raw/articles/ettin-reranker-family.md]

## 相关实体
- [[entities/introducing-the-ettin-reranker-family]]
- [[entities/claude-code-openclaw-usage-ettin]]
- [[entities/gemma-4-multi-token-prediction-drafters]]
- [[entities/continuousasync]]
- [[entities/continuous-async]]

→ [[raw/articles/ettin-reranker-family|原文存档]] ^[raw/articles/ettin-reranker-family.md]
- [[entities/lmsys-dflash-speculative-decoding-2026-06|the next generation of speculative decoding: dflash and spec]]

## 参考文献

- [Ettin Reranker Blog Post](https://huggingface.co/blog/ettin-reranker)（Tom Aarsen, 2026-05-19）
- [cross-encoder/ettin-reranker-v1-data](https://huggingface.co/datasets/cross-encoder/ettin-reranker-v1-data)（训练数据集）
- [Ettin Encoders Collection](https://huggingface.co/collections/jhu-clsp/encoders-vs-decoders-the-ettin-suite)
