---

type: entity
title: "小米AI — ICML 2026 论文矩阵（11篇）"
created: 2026-05-15
updated: 2026-12-07
tags: [icml-2026, xiaomi, gui-agent, video2gui, wildgui, guievalkit, come, led, veritime, visual-para-thinker, video-opd, mec, gad, r3, spark, mixture-of-experts, latent-exploration-decoding, neural-architecture-search, multimodal, audio-understanding, llm-reasoning, distillation, autonomous-agent]
review_value: 7
review_confidence: 7
sources:
  - raw/articles/xiaomi-icml-2026-11papers-da769794d77c
related_pages:
  - "[[raw/articles/xiaomi-icml-2026-11papers-da769794d77c]]"
provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 小米AI — ICML 2026 论文矩阵（11篇）

## 概述
小米及合作单位11篇论文入选 ICML 2026，构成完整 AI 能力进化体系： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
| 层级 | 论文 | 合作单位 |
|------|------|---------|
| **应用-GUI Agent** | Video2GUI | 北京大学 |
| **应用-GUI Agent** | GUIEvalKit | — |
| **应用-GUI Agent** | CoME | 人大/武大/南洋理工/港中文 |
| **能力-推理增强** | LED | 人大/Unimore |
| **能力-推理增强** | VeriTime | 中山大学/NUS |
| **能力-多模态** | Visual Para-Thinker | 浙大/湖大 |
| **能力-多模态** | Video-OPD | 浙大/人大 |
| **能力-多模态** | GAD | 武大/巴黎综合理工 |
| **能力-多模态** | MECAT | 港中文 |
| **底座-训练** | R3 | 北京大学 |
| **底座-训练** | SPARK | 西安交大/北方工大 |
---

## GUI Agent 全栈
### Video2GUI → WildGUI
从5亿条互联网视频中提炼出全球最大开源 GUI 预训练数据集： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- **Pipeline**：元信息粗筛 + Gemini-3-Pro 细筛 → 结构化轨迹
- **WildGUI**：1270万轨迹、1.245亿截图、1500+应用/网站、五大平台
- **效果**：MiMo-VL-7B 预训练后 ScreenSpot-Pro 准确率 +38%；Scaling 未饱和 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

### CoME（Channel-of-Mobile-Experts）
面向 GUI Agent 的多专家推理架构：屏幕总结→子任务规划→动作决策→函数调用四阶段，每阶段配置专门专家。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 面向输出的专家激活（替代传统面向输入的激活）
- 信息增益筛选有效推理轨迹
- 更少激活参数，优于 Dense/Sparse MoE GUI Agents

### LED（Latent-Exploration-Decoding）
恢复 RL 训练后推理模型的测试时探索多样性： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- **问题**：entropy collapse——温度↑但 pass@k 不涨，hidden states 仍保留 uncertainty
- **解法**：利用多层隐状态聚合概率分布采样，不改模型/不加参数/不需训练
- **效果**：5模型×6基准验证，RL 训练效果也同步提升

### VeriTime：Token 省71%
时序推理数据合成 + 两阶段强化微调： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- **TSRgen**：首个过程可验证标注的时序-文本多模态推理数据集
- **效果**：3B-4B 模型达/超越更大规模专有 LLM，Token 消耗 **-71%**
---

## 多模态理解
### Visual Para-Thinker
首个 LMM 并行推理框架： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 基于块的分区 + 基于扫描顺序的分区
- 路径感知注意力机制 + 可学习并行旋转位置编码
- 3B/7B 模型均持续超越顺序推理和多数投票基线

### Video-OPD
时序视频定位 GRPO 改进： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 细粒度逐词元监督信号替代稀疏序列级奖励
- 教师验证差异聚焦训练课程策略
- 超越 GRPO 17%+，计算开销大幅降低

### GAD（Geometry-Aware Distillation）
蒸馏后恢复对初始噪声的敏感性： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 问题：蒸馏后不同随机种子生成趋同（多样性↓）
- 解法：Jacobian 响应对齐（替代点对点输出对齐），恢复局部敏感性
- 效果：布局/低级控制任务显著恢复教师性能

### MECAT
细粒度音频理解评测： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 多专家标注流水线（20000条，8个音频域）+ DATE 指标
- 当前最强模型（Gemini系列）在细粒度音频描述仅53.1%——巨大提升空间
---

## 训练底座
### R3（Rollout Routing Replay）
解决 MoE + RL 训练的"路由器错配"问题： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 推理阶段记录路由分布，训练阶段重放
- "谁干活，谁收反馈"
- 避免训练崩溃，仅3.45%速度下降

### SPARK
LLM 驱动的神经架构搜索： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- 问题：功能纠缠（算子和调用方式被同时改动→频繁报错）
- 解法：Operator / Action 互斥分区，结构化逐块编辑
- 相同计算量下，更低成本+更高准确率
---

## 技术演进判断
小米 AI 正在从"单点突破"迈向"体系化能力建设"： ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- **GUI Agent**：数据规模（5亿视频→420万教程）是可规模化的数据生产配方
- **推理增强**：LED 揭示了 RL 训练后 hidden states 仍保留探索能力这一重要观察
- **端侧落地**：VeriTime（Token -71%）+ CoME（更少激活参数）= 端侧小模型实用路径

## 深度分析
小米这批 ICML 2026 论文在 raw 原文中依次覆盖推理增强、多模态理解、训练底座三大板块（02/03/04 章节），标题则以"5亿视频炼出全球最大GUI开源数据集、推理Token省71%小模型反超大模型"领衔——应用侧成果被放在最显眼的位置，这本身就是一份能力建设优先级的宣言。把 11 篇论文放回一张图上看，它们不是 11 个孤立点，而是一条"应用牵引 → 能力沉淀 → 底座反哺"的闭环链路：GUI Agent 应用层产生数据与评测需求，能力层的推理与多模态方法为应用层补短板，训练底座层同时托住上两层。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:35-89] ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:1-5]

### 数据飞轮与评测闭环：GUI Agent 的工业化打法

GUI Agent 路线的起点是把数据生产工业化。实体「GUI Agent 全栈」节记录了完整流水线与规模：5 亿条互联网视频经元信息粗筛与 Gemini-3-Pro 细筛提炼结构化轨迹，WildGUI 达 1270 万轨迹、1.245 亿截图、1500+ 应用、五大平台，MiMo-VL-7B 预训练后 ScreenSpot-Pro 准确率 +38% 且 Scaling 未饱和——「视频挖掘→轨迹结构化→预训练」的飞轮尚未到达收益递减点。原文标题则把「5亿视频炼出全球最大GUI开源数据集」列为开门第一成果，可见这一数据配方在官方叙事中的权重。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:1-5]

架构侧由 CoME 补齐：面向输出的专家激活（屏幕总结→子任务规划→动作决策→函数调用四阶段各配专门专家）配合信息增益筛选有效推理轨迹，以更少激活参数优于 Dense/Sparse MoE GUI Agents。数据侧（WildGUI）、架构侧（CoME）、评测侧（GUIEvalKit）三者构成闭环，与其后快手 MobileForge 的免标注 GUI 数据生产、KnowAct-GuiClaw 的自进化 GUI Agent 属于同一条主战线——GUI Agent 竞争的重心已从模型本身转向数据与评测基础设施。 [[entities/mobileforge-annotation-free-gui-agent-kuaishou-zju-2026]] [[entities/knowact-guiclaw-self-evolving-gui-agent-harbin-hitsz]]

### 能力层的两个杠杆：探索多样性恢复与过程级监督

推理增强论文共享一条方法论主线：把稀疏的结果奖励换成密集的过程信号。LED 处理的是 RL 训练的隐性代价——entropy collapse，提高温度只制造噪声、无法产生多样路径；LED 仅聚合模型内部多层隐状态的概率分布采样即可恢复探索多样性，不改模型、不加参数、不需训练。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:36-42] 这是典型的训练-推理解耦洞察：RL 压掉的并非能力本身，而是解码时调用能力的机会窗口。

VeriTime 与 Video-OPD 从数据与奖励两端补过程监督：前者以 TSRgen 自动合成流水线 + TSRBench（首个过程可验证标注的时序-文本多模态推理数据集）+ 细粒度过程级奖励的两阶段强化微调，让 3B-4B 模型达到/超越更大规模专有 LLM，推理 Token 平均降低 71%； ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:43-49] 后者针对 GRPO 稀疏序列级奖励的信用分配困难，以细粒度逐词元监督信号 + 教师验证差异聚焦训练课程，平均超越 GRPO 17%+ 且计算开销大幅降低。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:58-63] 加上 Visual Para-Thinker 以路径感知注意力 + 可学习并行旋转位置编码破解垂直扩展的固定思维模式， ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:52-57] 可以判断：小米在"小模型如何逼近大模型"上押注的是过程信号密度而非算力堆叠，与标题"Token 省 71% 小模型反超大模型"的定位完全一致。

### 两个隐藏损失发现：蒸馏压掉多样性，评测暴露盲区

GAD 与 MECAT 提供了两个容易被忽视的负向发现。GAD 指出蒸馏后模型对初始噪声失去敏感性、不同随机种子生成结果趋同，解法是以 Jacobian 响应对齐替代点对点输出对齐来恢复局部敏感性，作为正则项可无缝集成于多种蒸馏范式，在布局/低级控制任务中显著恢复教师性能并缓解多样性-保真度权衡。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:64-68] 对所有"教师→端侧小模型"的蒸馏管线这是普适警示：点对点对齐在逼近教师输出均值的同时，会连带压掉输出分布的方差，而方差正是多样性的载体。

MECAT 从评测侧暴露同类盲区：当前最强模型（Gemini 系列）在细粒度音频描述任务上仅 53.1%；其多领域专家模型 + LLM Chain-of-Thought 推理 + 多级质量控制的自动化标注流水线（20000 条、8 个音频域）与 DATE 指标，把"细粒度"从模糊概念变成可测量维度。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:69-74] 两个发现合并解读：能力会在压缩（蒸馏）与度量（评测）两个环节隐性流失，且只有细粒度基准能让流失可见——这解释了小米为何把评测套件（GUIEvalKit、MECAT）与模型论文放进同一矩阵：没有自建的评测，就无法验证自建的数据配方。

### 底座层的协同设计："先对齐，再动手"

训练底座两篇论文处理的是规模化 RL/NAS 的稳定性内核。R3 针对 MoE + RL 的路由器错配——路由器在训练和推理阶段可能做出不同专家选择，导致训练极不稳定；解法是推理阶段记录路由分布、训练阶段重放（"谁干活，谁收反馈"），多个 MoE 模型族训练稳定性显著提升、避免崩溃，而训练速度仅下降 3.45%。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:77-82] SPARK 处理 LLM 驱动神经架构搜索的功能纠缠——算子和调用方式被同时改动导致候选架构频繁报错；解法是"先定位、再修改"的结构化编辑：代码切成 Operator/Action 两块互斥区域，每轮只动其中一块。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:83-89]

两篇共享同一设计哲学：先让执行时的真实状态（路由分布、改动区域）可对齐、可追溯，再施加更新。结合小米 MiMo 系在 RL 训练基础设施与推理系统上的持续投入，这套底座不是通用开源跟风，而是明确服务自身端侧 Agent 产品线的定向工程。 [[entities/mimo-v2-6-rl-training-livestream-economics-xiaomi-2026]] 综合三层看，11 篇论文的矩阵价值在于层间互相供给：应用层供数据与场景，能力层供过程监督与效率方法，底座层保训练稳定性——这正是"体系化能力建设"区别于"单点突破"的实质，也与其评测基准框架的建设逻辑一致。 [[concepts/agent-evaluation-benchmark-frameworks]]

## 实践启示
1. **GUI Agent 场景优先考虑视频数据挖据方案**：小米的 WildGUI 数据生产配方（5亿视频→420万教程）是可规模化的路径。如果你在构建 GUI Agent，先思考大规模预训练数据的来源问题。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
2. **推理效率优化是端侧部署的关键**：VeriTime（Token -71%）展示了通过训练方法（时序推理数据合成 + 两阶段强化微调）而非模型压缩来提升效率的路径。在评估端侧方案时，关注这类"原生效率优化"而非仅依赖量化。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
3. **MoE + RL 训练注意路由器错配问题**：如果你在 MoE 上做 RL 训练，关注 R3 揭示的路由器问题——"推理阶段记录的路由分布"和"训练阶段实际的路由分布"可能不一致，导致 expert collapse。建议加入路由分布重放机制。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
4. **多模态评测关注细粒度任务**：MECAT 揭示当前最强模型在细粒度音频描述仅53.1%，意味着细粒度多模态理解还有巨大提升空间。如果你的场景需要细粒度（布局控制、音频描述、视频定位），当前模型普遍不足，需要专门的微调或数据。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
5. **架构搜索关注功能纠缠问题**：SPARK 的 Operator/Action 互斥分区思路值得借鉴——在自动化架构搜索时，把"算子选择"和"调用方式"分开处理，可以避免频繁报错。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]
6. **蒸馏/压缩管线要做多样性回归测试**：GAD 表明点对点蒸馏会让不同随机种子生成趋同（初始噪声敏感性丧失）。蒸馏后加入多种子一致性检查，必要时引入 Jacobian 响应对齐类正则恢复局部敏感性。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:64-68]
7. **细粒度评测先行于能力宣称**：MECAT 显示最强模型在细粒度音频描述上仅 53.1%。宣称多模态能力前先用细粒度基准定位盲区——评测基础设施与模型本身同等重要。 ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md:69-74]

## 相关实体
> [[queries/chinese-ai-ecosystem-silicon-valley-differences-agent-development-impact|主题导航]]

- [[entities/doubao-seed-2-lite|豆包 Seed 2.0 Lite — Agent 前置多模态感官层]]
- [[entities/sensnova-u1|SenseNova-U1 — 商汤原生统一多模态模型]]


→ [[raw/articles/xiaomi-icml-2026-11papers-da769794d77c|原文存档]] ^[raw/articles/xiaomi-icml-2026-11papers-da769794d77c.md]

- [[entities/deepseek-visual-primitives|DeepSeek Visual Primitives：视觉原语作为思考媒介]]
- [[entities/icml-2026-position-turing-completeness-context-management-ruc-wei-2026|icml 2026 position paper — transformer 图灵完备性高度依赖上下文管理 (ruc 魏]]
- [[entities/icml-2026-prism-parallel-residual-iterative-sequence-model|icml 2026 | prism: parallel residual iterative sequence mode]]
