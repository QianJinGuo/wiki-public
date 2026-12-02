---
title: "The next big breakthrough will be AIs learning on the job"
created: 2026-08-01
updated: 2026-12-02
type: entity
tags: ['raw', 'article']
sources: [raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---
# The next big breakthrough will be AIs learning on the job
> -> [[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md|原文存档]]

## 摘要

Dwarkesh Patel 在这篇长文中质疑实验室的主流押注——通过在数千个 RL 环境中训练 AI 完成数百万可验证任务（RLVR）来造出 AGI。核心论据是：一个领域不仅要"可验证"，还必须"可反复研磨"（grindable）——即能对确定性、可重放的模拟器跑大量并行 rollout。编程满足这个条件，而 computer use 不满足（无法让一千个 Agent 同时在 Amazon 上跑结账流程），更做不到的领域包括创业、打官司、赢选举等——这些 rollout 必须与真实世界交互，验证回路可能长达数月数年。模型在训练中样本效率比人类低百万倍，而大多数领域的真实数据稀疏、不可重放，因此"除非能为一个领域建造可重放的训练目标，否则模型很难取得进展"。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md]

作者进而论证样本效率与持续学习（continual learning）是深度关联的问题：靠上下文学习虽样本高效，但 KV cache 每 token 增长 320KB（Llama 3 70B），内存上不可扩展，也不是人类的学习方式；而梯度更新又极度样本低效，现有在线学习（如 Cursor Tab 模型每天对 4 亿+ 请求学同一目标）无法针对特定部署学习专属知识。他提出的解法是 on-policy self-distillation（OPSD）：把长会话中积累了上下文的"老师"模型的预测蒸馏回基座模型权重——无需外层可验证奖励，且提供比 RL 更密集的监督信号，同时保留 RL 稀疏更新的优点（只改必要的部分，不覆盖已有知识）。更投机性的方向是"dreaming"：模型自建世界模拟来排练技能，若可行将成为预训练、RL、推理时算力之后的第四条 scaling 轴（可称 test-time training）。他预测到 2027 年底：RLVR 先造出足够胜任真实部署的 Agent，一周墙钟时间的协作后用户一个点赞/点踩，基座模型用 OPSD 等技术把会话所学蒸馏回权重，AI 的主要提升将来自部署后的在职学习——"每次你与 AI 交互，它都会更聪明"。Dario 在播客中"训练上下文长度与服务上下文长度不一致会导致退化"的表述被作者引为短程 RL 训练未必泛化到长程表现的暗示。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md]

## 关键要点

- 约 30-50% 的实验室算力用于推理，这些算力目前对改进模型没有产出，而最有价值的学习信息恰恰只在部署时才被揭示。
- 一小时视频约消耗 100 万 token 文本的上下文，这是 computer use 进展慢的原因之一。
- EfficientZero 用 2 小时 Atari 游戏经验打败人类新手，靠的是每步在脑内跑几十局模拟对局——"dreaming"思路的原型。
- 用 Llama 3 70B 计算：上下文学习每 token 存储 320KB 信息，而预训练每 token 只存 0.075 bit，相差约 3500 万倍。
- 作者不看好"给自己写 Markdown 笔记"式的持续学习，比喻是：学生学萨克斯的方式是弹一遍、记笔记、把琴和笔记交给下一个初学者。

## 深度分析

### 一、"可验证"只是入场券，"可研磨"才是 [[concepts/rlvr-reinforcement-learning-verified-reasoning|RLVR]] 的真正门槛

全文最有解释力的概念区分是 verifiable 与 grindable：一个领域不仅要能判断对错，还必须能对确定性、可重放的模拟器跑大量并行 rollout。编程满足此条件——一千个 Agent 各拿一份容器副本同时攻同一个缺失特性；computer use 表面上"可验证"（订单是否下成、报税是否提交），进展却远慢于编程，正因无法让一千个 Agent 同时在 Amazon 跑结账流程。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:38-44] 推广到更难的领域：创业、打官司、赢选举的 rollout 必须与真实世界交互，验证回路长达数月数年，也无法并行扰动动作来归因哪一步起了作用——这类 reset-free 非平稳环境本就是 RL 公开难题。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:46-50] 由此得出全文最硬的判断：除非能为一个领域造出可重放的训练目标，模型很难进步。作者引 Dario"训练与服务上下文长度不一致会导致退化"一语，暗示短程 RL 训练未必泛化到长程表现，遑论从白领任务泛化到白手起家。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:62-66]

### 二、样本效率与持续学习是同一个问题的两面

文章把两个常被分开讨论的问题焊在一起。模型训练时样本效率比人类低百万倍，而多数领域数据稀疏、不可重放，只能靠部署时揭示的信息学习：机构如何运转、你常犯什么错。可约 30-50% 的实验室算力花在推理上，对改进模型毫无产出，最有价值的学习信息却只在部署时出现。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:68-70] 持续学习又不能靠上下文堆：KV cache 每 token 增长 320KB（Llama 3 70B），与预训练每 token 仅存 0.075 bit 相差约 3500 万倍，内存上不可扩展；人类的学习是把观察压缩成直觉刻回权重，而非全量记忆。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:72] 梯度更新则极度样本低效：Cursor Tab 模型每天对 4 亿+ 请求学同一个目标，无法针对单一部署学专属知识。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:74-76] 结论：在职数据太少，消化它必须样本高效——上下文内做得到但存不下，进权重存得下但学不动，两者是同一枚硬币；架构（稀疏注意力、KV 压缩）已有诸多方案，真正的瓶颈更可能在损失函数。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:78]

### 三、OPSD：不需要外部奖励的蒸馏路线

[[concepts/model-distillation-compression|蒸馏]]思路下，OPSD 的机制是：让长会话中积累上下文的"老师"模型与基座"学生"解同一真实任务，把老师的预测蒸馏回学生权重。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:80] 相比 RLVR 两大优势：不需要外层可验证奖励，只要模型能在上下文内学对东西即可；监督信号更致密——RL 把单个奖励投射到整条轨迹，OPSD 直接训练师生间逐 token 概率差。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:82] 相比朴素 SFT 的优势在学习目标：SFT 复现会话全部 token 等于要求完美背转录，真正的进步是巩固少数关键洞见；而 RL 式稀疏更新保留"只改达成结果所必需的部分"的性质，避免覆盖已有知识——对持续学习，这是防遗忘的关键属性。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:84-88] 这一"自蒸馏"路线在实践界的对应讨论见 [[entities/self-distillation-agentic-rl-reality-check-grpo-2026]]。

### 四、dreaming 与 2027 图景：第四条 scaling 轴

更投机的方向是 dreaming：模型自建世界模拟来排练技能、强化有效策略，同一墙钟时间体验高几个数量级的模拟样本。原型是 EfficientZero——2 小时 Atari 经验打败人类新手，靠每步在脑内并行跑几十局模拟对局；难点是模拟整个世界远难于模拟围棋。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:90-92] 若可行，它将成为预训练、RL、推理时算力之后的第四条 scaling 轴（test-time training）：不是 /compact 式摘要，而是烧大量算力构建"世界游戏版"环境来训练。^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:94] 作者的 2027 预测构成递进闭环：RLVR 先造出足以胜任真实部署的 Agent（这正是 RLVR 的真正贡献——提供能上岗积累经验的合格员工），一周墙钟协作后用户一个点赞/点踩，基座模型用 OPSD/dreaming 把会话所学蒸馏回权重，能力圈从可验证域逐层外扩。届时 AI 的主要提升来自部署后的在职学习："每次你与 AI 交互，它都会更聪明。"^[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md:96-100] 这一路径与 [[entities/anthropic-dreaming-claude-managed-agents-ovz5v7jjkqdksu9xmxwt8w|Anthropic 的 dreaming 机制]]、[[entities/rsi-to-continual-learning-compounding-intelligence-overseas-unicorn-2026-10-20|持续学习→复利智能的推演]]相互印证。

## 实践启示

1. 评估 Agent 落地方向时先问"能否搭出可重放的模拟器"：能（编程、克隆应用）则 RLVR 路线可行；不能（线下业务、诉讼、增长）则应押注部署后学习，而非堆训练环境。
2. 推理算力不是纯成本：30-50% 的推理算力是未开采的学习数据矿。已规模部署 Agent 的组织，其会话日志与反馈信号就是未来模型的差异化原料，值得刻意留存与标注。
3. "写 Markdown 笔记"式记忆（萨克斯比喻）只能承载信息、不能承载技能，技能必须回到权重——什么进上下文、什么进 [[concepts/agent-memory-architecture|记忆架构]]、什么进微调，会成为 Agent 架构的核心设计题。
4. 数据稀疏的垂直领域别用海量合成 rollout 硬灌；参照 OPSD，让"带完整上下文的老手"与"白板模型"解同一任务、蒸馏差距，是不需要可验证奖励的密集监督来源。
5. 持续学习的正确形态是稀疏而非全量：只改必要部分、不覆盖已有能力。任何在线学习机制都应先回答"如何防止这次更新毁掉模型已会的 99%"。
6. 2027 押注的可观察信号：有效上下文能否支撑一周墙钟协作、单次点赞/点踩能否驱动权重更新。若这两个基础设施到位，模型迭代将从"版本发布"变成"每次交互都在变好"，产品与安全策略都需为此重设。

## 来源

- 原文: [[raw/articles/the-next-big-breakthrough-will-be-ais-learning-on-the-job.md|The next big breakthrough will be AIs learning on the job]]
