---
title: "Mellum 2 (JetBrains open-weight 12B MoE code LLM)"
created: 2026-06-03
updated: 2026-12-03
type: entity
tags: [llm, code-model, moe, open-weight, jetbrains, post-training, speculative-decoding, rlvr]
source: [[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model]]
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
confidence: 0.9
provenance_state: extracted
sources:
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Mellum 2 (JetBrains open-weight 12B MoE code LLM)

> **Background**: JetBrains 在 2026-05-29 发布 Mellum 2 技术报告（arXiv:2605.31268），是其代码补全 4B dense Mellum 的继任者。12B 总量 / 2.5B active 的 MoE 架构，64 experts / 8 active + Sliding Window + Multi-Token Prediction 双用（pretrain 辅助目标 + speculative decoding draft），FP8 + Muon + 3-phase 课程 10.6T tokens 训练，128K YaRN 扩展，SFT + RLVR 后训练出 Instruct + Thinking 两版本。Apache 2.0 全套权重释放。

## 核心架构特征

| 维度 | 选择 | 含义 | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
|------|------|------| ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| 总量/激活 | 12B / 2.5B | 64 experts × 8 active per token | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| Attention | GQA 4 KV heads + Sliding Window (3/4 layers) | 长上下文友好 + 推理 KV cache 节省 | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| MTP head | 单一 Multi-Token Prediction head | 同时用作 pretrain 辅助 loss + speculative decoding draft model | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| Pre-training | 10.6T tokens，3-phase 课程 (web -> code+math) | Muon + FP8 + Warmup-Hold-Decay | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| Context | 128K via layer-selective YaRN | 不全层 RoPE 缩放，按层选择性应用 | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
| Post-training | SFT -> RLVR | 出 Instruct + Thinking 两 checkpoint | ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

## 三个独有贡献

1. **MTP head 一体两用** — 单一 Multi-Token Prediction head 同时承担预训练 auxiliary objective 和推理阶段 speculative decoding 的 draft model。这是把训练目标和推理加速器合并的工程化设计，避免单独 draft model 的训练/维护成本。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
2. **设计约束驱动消融** — "在 commodity GPU 上 inference efficiency" 作为 ablation 硬约束，验证每个架构选择。不是性能优先而是 **部署成本优先** 的设计哲学。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]
3. **Thinking + Instruct 双 checkpoint** — 同一 base 出两版（直接回答 vs 显式 reasoning trace 后回答），让用户在 latency/cost/能力之间做 trade-off 而不必切换 vendor。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

## 与现有 code-LLM entity 的差异化

- **vs Qwen-Coder / DeepSeek-Coder 系列** — Mellum 2 强在 Apache 2.0 + JetBrains IDE 集成生态，弱在通用 reasoning benchmark
- **vs Codestral** — Mistral 的 22B dense，Mellum 2 是 MoE 路线 + 显式 speculative decoding 设计
- **vs StarCoder 2** — BigCode 主导的 15B dense 社区驱动，Mellum 2 是单 vendor 主导 + MoE 工程化
- **vs OpenCoder / Yi-Coder** — 中小规模（1.5B-9B），Mellum 2 的 2.5B active 介于中间偏小但 MTP 设计让推理吞吐可期

## 评测覆盖

- **Code generation**: 4B-14B open-weight 范围内对标有竞争力
- **Math/Reasoning**: 与同档位 base 比
- **Tool use / Function calling**: agentic coding 关键能力
- **Knowledge / Safety**: 安全 bench 与同类对齐
- **核心卖点**: 12B 总量 + 2.5B dense 等效计算成本 + 128K context

## 知识库定位

- 属"开源代码 LLM 工程化" 主题
- 与 2026-05 月多个 MoE code model 趋势（DeepSeek-V3 / Qwen3-MoE / Codestral 系列）形成 **Apache 2.0 + JetBrains IDE 集成** 的差异化生态位
- 对 harness / agent / tool-use 场景：MTP 双用是值得注意的 inference trick
- 对 post-training 工程：RLVR 两阶段（先 SFT 再 RLVR）是当前 open-weight 主流

## 深度分析

### 一、MTP head 的双重身份：辅助目标与 draft 合并

MTP 的常规用法是预训练辅助目标：在 t+1 之外再预测 t+2、t+3，迫使隐状态编码更长的未来信息。Mellum 2 的不同在于把这个 head 在推理期复用为 speculative decoding 的 draft，与被验证主模型共享同一套权重，而非像 EAGLE/Medusa 那样另训草稿头。

工程上省三件事：省一次训练（draft 无需单独语料与收敛曲线）、省一份显存（不额外加载 draft 权重）、省一次版本对齐（主模型更新时 draft 自动同步，不存在分布漂移导致接受率衰减）。代价是接受率上限受制于该 head 本身——它优化的是"辅助表征"而非"最大化草稿命中率"，两者最优解并不重合。报告只声明双用事实，未给接受率、平均接受长度或端到端加速比，因此"吞吐可期"仍是推断。对比 [[entities/hspec-hybrid-speculative-decoding-astralord-2026]] 这类专门优化 draft-target 协同的工作，Mellum 2 走"零额外组件"路线，牺牲峰值加速换取系统简单性。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 二、12B/2.5B 的经济学：算力按激活付，显存按总量付

64 experts / 8 active 是 8 倍路由稀疏：每 token 只走 1/8 专家，per-token FLOPs 对标 2.5B dense；但权重显存按 12B 计，FP8 下约 12GB 量级，单卡 24-48GB 可容纳，这正是"commodity GPU 上的推理效率"这条硬约束能成立的前提。

易被误读之处：总参数更大并不带来 KV cache 优势。KV cache 由层数、KV head 数（此处 GQA 仅 4 个）、head_dim 与上下文长度决定，专家只扩大 FFN 侧权重，不扩大 attention 的 KV 张量。12B 相对 2.5B dense 换来的是同等算力下更大的知识容量，真正压 KV 的是 GQA 4 KV heads 与 3/4 层滑动窗口。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 三、两次"层选择性"：同一直觉的两种应用

长上下文上做了两次同类操作。attention 侧每四层有三层用 sliding window、一层保留全局，形成 3:1 配比：全局层做跨段汇聚，局部层做廉价高分辨率邻域建模。YaRN 侧则只对部分层施加 RoPE 频率缩放，而非全层统一。

两者共享同一直觉：窗口截断与 RoPE 缩放都会损伤原分布能力，全层施加等于所有层一起付代价，按层施加则把代价集中到少数层。这与 [[concepts/attention-mechanism]] 中的 local/global 交替是同一族思路。风险同样明确：3:1 配比、哪些层设为全局、YaRN 落在哪几层都是必须消融才能定的超参，而报告只有"validated each architectural choice via ablation"一句结论，未披露消融矩阵，无法判断该配比接近最优还是仅"够用"。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 四、双 checkpoint 是延迟定价，不是能力分层

Instruct 与 Thinking 同 base、同 SFT→RLVR 流水线，差别仅在推理时是否先输出 reasoning trace。把它读成"快模型/强模型"是误读：参数量、单 token 成本完全相同，差异在生成 token 数——Thinking 先写 trace，输出长度可达数倍，端到端 latency 与计费 token 随之放大。

价值在于把"要不要付推理税"交还调用方，而非由 vendor 在服务端一刀切。IDE 补全这类毫秒级场景只能用 Instruct；多文件重构、debug 这类多步任务，Thinking 的额外 token 可摊销。这是"部署成本优先"的延伸：不是给一个最强模型，而是给一条成本可调的曲线。报告未给两版分项 benchmark 差异与 latency 数据，"Thinking 更强、Instruct 更快"仍属机制推断。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 五、以部署约束倒推架构：ablation 前置的收益与代价

常规是先定架构再测效率；Mellum 2 把"commodity GPU 上的推理效率"设为消融硬约束，等于把部署预算做成设计输入。这会系统性排除一类选项：benchmark 更优但单卡跑不动的配置在筛选阶段即被淘汰。

代价是可能错过"贵但显著更强"的架构，收益是模型从第一天对准真实部署。判断成败需两个数：单卡吞吐与单位 token 成本。报告只给"per-token compute of a 2.5B dense model"这一相对量，没有绝对吞吐、显存曲线、batch 与并行配置，因此可确认"设计意图达成"，不能确认"部署效率领先"。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 六、窄生态位：Apache 2.0 加 IDE 分发

base/instruct/thinking 三套权重同时以 Apache 2.0 释放，是 open-weight 里最宽松的一档：可商用、可改、可蒸馏。对 JetBrains 而言真正的分发渠道不是下载量，而是 IDE 内的默认模型位——补全对延迟极敏感、对通用 reasoning 不敏感，恰好对应 2.5B active + Instruct 的组合。

这也解释了"在 4B-14B 范围内有竞争力"为何足够：它不必打赢前沿模型，只需在 IDE 这个封闭场景打赢同价位替代品。同样解释了评测为何选 code generation、math、tool use、knowledge、safety 这组"够用即可"的组合，而非长上下文检索或超长 agentic 轨迹这类更贵、也更贴近其差异化卖点的项目。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

### 七、评测证明了性价比，没证明长上下文与加速比

已证明：在 4B-14B 档 open-weight 基线中不落下风，且成本按 2.5B dense 计，即性价比维度成立。未证明至少四项：（1）128K 的实际有效性——无 needle-in-haystack 或仓库级 retrieval 结果，而 layer-selective YaRN 恰恰最需要长上下文证据；（2）MTP speculative decoding 的真实加速比与接受率；（3）Thinking 相对 Instruct 的增益幅度，以及 RLVR 在代码任务上可验证奖励如何构造；（4）与 14B 以上 dense 或更大 MoE 的正面比较——"4B-14B 范围内"这个限定本身已把最强对手排除。

含义：当作低延迟、可商用、单卡可跑的补全与轻量 agent 基座是合理的；当作通用 reasoning 或长上下文代码库理解主力则缺乏证据。对照 [[entities/deepseek-v3-moe-architecture]] 等同代 MoE 的披露密度，Mellum 2 更接近产品发布文档而非完整技术报告——这本身是一条关于"开放权重"与"开放方法"差距的信息。

## 实践启示

1. **代码 LLM 项目优先评估"活跃参数成本"而非"总量参数"** — 12B 总量 / 2.5B active 意味着 per-token 计算成本与 2.5B dense 模型相当，但总参数量更大可能带来 KV cache 容量优势。在做代码模型选型时，active parameter 才是实际推理成本的精确度量。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

2. **设计 MoE 代码模型时将 speculative decoding draft 纳入训练目标联合设计** — MTP head 一体两用证明，把 draft model 的训练目标合并到主模型的 auxiliary objective 中是可行的。这可以省去独立训练 draft model 的成本，适合资源有限的团队参考。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

3. **后训练阶段优先 SFT 再 RLVR 的两阶段流程** — Mellum 2 的 post-training 路线（Supervised Fine-Tuning → RLVR）是当前 open-weight 主流范式 。对于做代码模型 post-training 的团队，先 SFT 建立基础能力再 RLVR 增强的流程风险较低。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

4. **长上下文代码模型优先考虑层选择性 RoPE 缩放而非全局缩放** — layer-selective YaRN 通过不全层应用 RoPE 缩放避免所有层的质量损失 。对于需要 100K+ 上下文的应用（如代码库分析），按层选择性扩展比全局扩展的精度损失更小。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

5. **开源代码模型差异化竞争聚焦"部署成本+许可证+IDE 集成"三角** — Mellum 2 选择 Apache 2.0 + JetBrains IDE 集成生态位，而非在 benchmark 上硬刚。中小团队如果无法在性能上超越头部，可以借鉴此思路，通过许可证友好、工具链集成、或特定场景优化建立自己的 niche。 ^[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model.md]

## 来源

- [arXiv:2605.31268](https://arxiv.org/abs/2605.31268) — 原始技术报告
- → [[raw/articles/mellum-2-jetbrains-open-12b-moe-code-model|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
- 相关: Agent 架构

