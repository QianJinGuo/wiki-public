---
title: "Motus 2：自进化通用世界模型（策略/仿真/评估三接口共享权重）"
created: 2026-09-12
updated: 2026-11-30
type: entity
tags: [world-model, embodied-ai, dexterous-manipulation, self-evolution, mbrl, test-time-planning, video-action-model, agent-planning, model-based-rl, shengshu, arxiv]
sources: [raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026]
confidence: 0.7
---

# Motus 2：自进化通用世界模型

## 一句话定位

生数科技在外滩大会发布的 Motus 2 是面向灵巧操作的「自我演化型通用世界模型」：它把**策略、仿真、评估三种能力压进同一套「视频—动作」共享权重**，用「动作优先」因果掩码保证不剧透未来，再以基于模型的强化学习（MBRL）+ 推理时规划把推演结果变成训练信号，从而让机器人「在自己的脑海里试验」。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

## 为什么需要「第三个接口」：评估器

过去机器人通用灵巧操作常被视作「观测→动作」的端到端映射，行为克隆靠死记硬背，既无物理常识，也无法评判动作优劣，遇到微小扰动不能从自身交互中改进。世界模型的出现补上了「仿真器」这一环——能预测动作之后的画面；但仅会「预言」并不够：预测出的未来画面本身不告诉你结果好不好。Motus 2 的关键推进就是把**价值评估与策略改进接进这条链路**，补上缺失的评估器（价值模型）。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

> 「策略回答『尝试什么动作』，仿真器回答『会发生什么』，评估器回答『这个结果好不好』。」

三个角色共用一套参数，靠不同输入方式切换：普通控制只需生成动作，需要规划或策略优化时再调用预测与评估能力。这与清华朱军团队通用世界模型（GWM）的核心原则同构——动作不是附加的辅助输出，而必须是物理交互的因果接口。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

## 架构：一个模型，三个功能接口

Motus 2 彻底改掉了上一代把「策略模型 + 仿真器」并列的架构，把三种能力融进同一个视频—动作共享权重模型：^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

- **策略（世界-动作模型，WAM）**：看指令、机器人状态和视觉历史，生成动作。
- **仿真器（动作条件世界模型，AC-WM）**：给定当前状态和动作，预测未来画面。
- **评估器（价值模型，VM）**：看动作及其推演结果，判断任务进展。

要让同一个模型既能预测未来又能真实控制机器人，关键是**动作不能提前看到执行之后才会出现的信息**。Motus 2 设计了「动作优先」（Action-first）因果流与掩码机制：块内自回归，中/后训练中动作优先掩码阻止当前未来视频信息进入动作预测，而未来视频 token 可以读取动作，价值查询则可以同时读取两者，把因果链条固化为「生成动作 → 基于动作推演未来 → 评估未来价值」。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

## 闭环自进化：把试错搬进「脑子」

Motus 2 从推理与训练两个阶段实现自进化闭环，避免真实机器人千万次物理试错的成本：^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

- **推理阶段（Best-of-N + 测试时规划）**：先生成 N 个候选动作，在脑内模拟器里全部推演一遍，价值评估器给每种未来打分，选最高分执行；每执行一段再回到真实世界重新规划。机制上类似 AlphaGo 的推演规划。
- **训练阶段（MBRL 反哺策略）**：世界模型推演出的未来与评分反向作为强化学习奖励信号，直接微调动作策略；高分动作被强化、低分动作被抑制。

由此得到一个观念级转变：**失败轨迹从「工业废料」变成无价数据**——它能教会模型「为什么这个动作会让世界变成糟糕的局面」。候选生成、后果预测与价值评估共同提供策略学习信号，规划改变本次选择，MBRL 改变后续候选动作的生成分布。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

## 数据金字塔：13 万小时人类日常

针对机器人遥操作数据稀缺且昂贵的「数据死穴」，Motus 2 走了一条以人类经验补机器人数据的路线，构筑人类数据金字塔：第一阶段用单目 Ego 视频预训练建立基础世界知识；第二阶段加入双目观测与人类动作做视频—动作联合预训练；第三阶段做机器人领域适配。此外，模型通过**记忆机制与轻量级触觉专家**处理单帧视觉难以完整观察的状态。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

## 实测数字

在放置小球、多指操作、贴合橡皮、拧灯泡、放置手机五项主要真机任务中，Motus 2 平均成功率达到 **84%**。在单独评测的放置手机、多指操作两项高难度真机任务中，仅用基础策略平均成功率 **65%**，引入 MBRL 后升至 **72.5%**，再叠加推理时规划达到 **75%**，累计提升 10 个百分点——即在无人类外部干涉的情况下，依靠自身推演与评价实现策略持续进化。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

- 项目页：<https://motus-robotics.github.io/motus2/>
- 论文：<https://arxiv.org/abs/2608.30237>

## 深度分析

### 五级路线坐标：从 L3 行动迈向 L4 自主智能体

朱军团队五级路线——生成世界、与世界交互、在世界中行动、自主世界智能体、世界组织者——以「与环境互动、利用反馈、自主完成任务」为进阶依据。前代 Motus 攻克 L3「在世界中行动」，Motus 2 则向 L4「自主世界智能体」抢滩：它不再只是长出双手的世界模型，而是第一次让「行动→预测→评估→反馈→再学习」构成完整生命周期闭环。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:257-277] 横向对照同期竞争者更能看清差异点：DeepMind 以 Genie 探索可交互环境生成，李飞飞 World Labs 用「渲染器/模拟器/规划器」分梳功能边界，二者都还停留在「生成/模拟」层；Motus 2 的增量是让生成的未来直接参与动作比较、让对结果的评价反过来改写策略分布——世界模型第一次同时扮演了环境与裁判两个角色。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:263-269] 这也解释了生数产品线的内在逻辑：Vidu 积累世界动态的生成能力，Vidu S1 探索实时交互，Motus/Motubrain 把预测与机器人可执行动作挂钩，Motus 2 再补上评估与改进——各代产品环环相扣，指向同一张五级坐标系。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:267-273]

### 消融证据的两根支柱：人类数据 Scaling 与感知补丁

深度分析必须落在消融数字上。第一根支柱是数据结构：双目人类数据从 2,000 增至 20,000 小时，模型对人类动作的预测误差平滑持续下降，说明 [[concepts/scaling-laws|Scaling Law]] 在具身数据上并未失效；更关键的是迁移对照——仅用人类数据预训练，真机平均成功率只有 51%，叠加 100 多小时领域对齐即达 84%（+33 个百分点）。人类数据供物理常识，机器人数据管身体适应，最贵的数据被压缩到最后一环，这为行业提供了一条「两头便宜中间贵」的数据配方。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:205-217] 第二根支柱是感知补丁：单帧视觉「没有过去、看不见受力」，两个缺陷各有数字背书。记忆侧默认有界滑动窗口，对比全历史自回归与 MemoryWAM 式混合记忆（近期帧+锚点帧+压缩 token），长上下文版成功率 57.5%；触觉侧轻量专家复用主模型中间计算，在抽纸杯/撕纸等接触力敏感任务上把成功率从 60% 提到 72.5%（+12.5 个百分点）。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:219-255] 两根支柱共同说明：84% 不是端到端黑箱的偶然成绩，而是每个设计选择都能被单独摘出来验证的工程结果。

### 评估器即瓶颈：共享权重 critic 的结构含义

把价值评估压进共享权重而不做外挂 critic，是一个比「省参数」深得多的架构决策。三个角色共用同一套参数、按输入方式切换：普通控制只生成动作，需要规划或策略优化时才调用预测与评估能力^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:106-124]——这意味着评判与行动共享同一套世界理解，评估器打的分天然对齐策略所面对的动力学，避免了外挂 reward model 与策略「两张图景」造成的评分漂移。但硬币的另一面同样结构性：Best-of-N 的收益上限受价值评估器可靠性约束，若打分系统性失真，推理时规划会以高置信度选错动作；MBRL 的奖励又全部来自模型推演，推演偏离真实物理时，错误会直接进入策略梯度^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:144-176]。因此「评估器即瓶颈」：自进化的天花板等于世界模型的保真度，而非算力或数据量。这一判断与 [[entities/parallelworld-test-time-scaling-agentic-embodied-reasoning-2026|ParallelWorld 测试时规划]] 的前提一致——推演环境必须足够可信，测试时扩展才有意义。

### 冷静面：自进化闭环的边界条件

团队自己点出两块硬骨头：触觉跨本体迁移、长时程预测的绝对稳定性。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:279-281] 顺着这两条可以推出闭环的适用边界：其一，推演误差随推演步数复利放大，长时程规划的可靠性受限于世界模型的绝对稳定性，故闭环天然偏好短时程、可频繁回到真实世界重规划的工况；其二，触觉专家目前绑定特定本体的接触传感，跨本体迁移未解，意味着「自进化」的可移植性仍以本体为界。不过 65%→72.5%→75% 的阶梯已经证明了范式本身：在没有人类外部干涉的条件下，机器人依靠自己的推演与评价实现了策略的持续进化^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:172-176]。从这个意义上说，Motus 2 的最大贡献不是某一百分比的成功率，而是给出了「评估器作为第三接口」这一可复制的架构原语——世界模型由此从「能预言」升级为「能判断好坏并据此改进自己」。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md:279-285]

## 实践启示

1. **评估器做成第三接口而非外挂**：critic 与执行器共享权重、按输入切换，成本低，评判与行动共享同一套世界理解，避免评分漂移。
2. **动作优先掩码是「决策不得偷看未来」的通用写法**：任何 plan-then-execute 架构都可用因果掩码固化「生成计划→推演→评估」次序。
3. **失败轨迹入账而非丢弃**：把失败转成「为什么这个动作导致糟糕局面」的学习信号，是推演变训练收益的关键。
4. **数据策略两头便宜中间贵**：廉价人类 Ego 视频打底建常识，最贵的领域对齐压到最后 100 小时量级——51%→84% 说明对齐数据价值密度最高。
5. **先画规模-误差曲线再投入采集**：2,000→20,000 小时误差平滑下降提示，数据加码前先验证 Scaling 曲线，避免撞上收益递减。
6. **同一闭环复用两次**：推理期 Best-of-N 改变「这次选什么」，训练期 MBRL 改变「下次生成什么」；Agent 系统同样可把运行期评估信号回流策略更新，参见 [[entities/lerobot-v060-imagine-evaluate-improve|LeRobot 想象-评估-改进循环]]。

## 与既有世界模型工作的关系

Motus 2 落在「生成式世界模型 → 可交互世界模型 → 可评估世界模型」这条演化线的第三段：[[entities/currentworld-0-cross-embodiment-multimodal-physical-world-model|CurrentWorld-0]] 与 [[entities/lingbot-va-20-embodied-video-action-pretrain-ant-lingbo-2026|LingBot-VA 2.0]] 代表「跨本体统一表征 + 视频—动作预训练」的路线，而 Motus 2 的增量在于**把价值评估显式建模为模型的第三个接口**，使世界模型从「能预测」升级为「能判断好坏并据此改进策略」。这与 [[concepts/world-models|世界模型]] 综述中「世界模型作为 Agent 内部模拟器」的定位一致，也与 [[entities/ropedia-homie-gen2-experience-scaling-law-embodied-ai-2026|Homie Gen2 经验 Scaling Law]] 所强调的「用真实交互经验驱动进化」互补：Motus 2 把经验获取环节前移到了模型内部的推演。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

对 AI Agent 系统设计的可迁移启发有三点：其一，**评估器与执行器共享权重、按输入切换**是一种低成本的「自我评判」实现，可类比 Agent 运行时的 critic 角色；其二，**动作优先掩码**是保证「决策不使用未来信息」的通用因果约束写法，可用于任何带前瞻的 plan-then-execute 架构；其三，**把失败轨迹转化为奖励信号**而非丢弃，是把推理期推演变成训练期收益的关键机制，对应 [[concepts/rlvr-reinforcement-learning-verified-reasoning|RLVR]] 之外的另一条「自监督信号」来源。^[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026.md]

相关工作见 [[concepts/embodied-intelligence-frontier|具身智能前沿]]、[[concepts/llm-rl-algorithms-ppo-dpo-grpo-marl-evolution-2026|LLM 强化学习算法演化]]。

→ [[raw/articles/motus-2-self-evolving-world-model-dexterous-manipulation-2026|原文存档]]
