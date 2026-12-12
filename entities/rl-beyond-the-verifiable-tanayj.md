---
title: "RL Beyond the Verifiable: 当奖励信号无法自动验证时"
created: 2026-06-30
updated: 2026-12-08
type: entity
tags: [rl, rlvr, reinforcement-learning, training, alignment, reward-model]
sources: [raw/articles/rl-beyond-the-verifiable]
confidence: 0.85
review_value: 8
review_confidence: 8
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# RL Beyond the Verifiable: 当奖励信号无法自动验证时

> Dario Amodei 认为 90% 概率十年内出现"数据中心里的天才国家"，但最大的不确定性来自无法验证的任务——写小说、规划火星任务、基础科学发现。本文探讨 RLVR（可验证奖励强化学习）的边界与替代方案。^[raw/articles/rl-beyond-the-verifiable.md:1-20]

## 摘要

RLVR（Reinforcement Learning with Verifiable Rewards）在数学和代码领域取得了显著成功——OpenAI 和 Google DeepMind 在 2025 年均达到国际数学奥赛金牌水平。但 Jason Wei 提出的"验证者定律"揭示了一个根本限制：训练 AI 完成任务的难度大致与任务的可验证性成正比。本文系统分析 RLVR 的边界，探讨 Rubrics as Rewards、生成式奖励模型、过程奖励模型等替代方案，以及三家创业公司在不可验证领域的不同打法。^[raw/articles/rl-beyond-the-verifiable.md:1-82]

## 核心论点

### 验证者定律（Verifier's Law）

OpenAI 的 Jason Wei 提出：训练 AI 完成任务的难度大致与任务的可验证性成正比。^[raw/articles/rl-beyond-the-verifiable.md:34-36]

可快速客观检查的任务可以通过 RL 反复优化直至成功：^[raw/articles/rl-beyond-the-verifiable.md]

- **数学**：答案可自动验证（对/错）^[raw/articles/rl-beyond-the-verifiable.md:30-32]
- **代码**：测试用例可自动运行（pass/fail）^[raw/articles/rl-beyond-the-verifiable.md:30-32]
- **扩展**：SWE-bench 上的持续进步证明"爬山"效应真实存在^[raw/articles/rl-beyond-the-verifiable.md:30-32]

但大多数有价值的工作并不容易验证：
- **写作**：没有测试套件判断备忘录质量^[raw/articles/rl-beyond-the-verifiable.md:36-38]
- **设计**：主观质量判断难以自动化^[raw/articles/rl-beyond-the-verifiable.md:36-38]
- **科学发现**：长期反馈循环，无法即时验证^[raw/articles/rl-beyond-the-verifiable.md:36-38]
- **商业决策**：真实世界反馈延迟，因果链条复杂^[raw/articles/rl-beyond-the-verifiable.md:36-38]

### Dario Amodei 的不确定性

在与 Dwarkesh 的播客中，Anthropic CEO Dario Amodei 表示 90% 确信十年内会出现"数据中心里的天才国家"。但剩余的 10% 不确定性集中在一个问题上：无法验证的任务。^[raw/articles/rl-beyond-the-verifiable.md:18-20]

> "对于编码，除了不可约的不确定性，我认为我们会在一两年内达成目标。从端到端编码能力来看，十年内我们肯定会达成。我在长期尺度上的基本不确定性在于**无法验证的任务：规划火星任务；进行 CRISPR 这样的基础科学发现；写小说。这些任务很难验证**。" ^[raw/articles/rl-beyond-the-verifiable.md]

### 核心问题

当无法轻松检查答案时，奖励信号从何而来？这是整个"不可验证领域"游戏的核心问题。^[raw/articles/rl-beyond-the-verifiable.md:40-42]

## 现有方案的局限

### RLHF（人类反馈强化学习）

- **机制**：在人工偏好上训练单独的奖励模型，然后优化模型以获得高分^[raw/articles/rl-beyond-the-verifiable.md:43-45]
- **局限**：在主观领域产生了能力提升，但远不及 RLVR 在数学/代码领域的突破^[raw/articles/rl-beyond-the-verifiable.md:46-47]
- **副作用**： arguably 优化了参与度而非能力提升^[raw/articles/rl-beyond-the-verifiable.md:46-47]

### Constitutional AI

- **机制**：Anthropic 在每代 Claude 模型中使用，用书面原则指导的 AI 反馈替代部分人类反馈^[raw/articles/rl-beyond-the-verifiable.md:44-46]
- **局限**：同样优化的是对齐而非能力提升^[raw/articles/rl-beyond-the-verifiable.md:46-47]

这两个方案的核心问题是：它们回答的是"没有检查器时该怎么办"，但并未产生 RLVR 在可验证领域那样的能力跃升。^[raw/articles/rl-beyond-the-verifiable.md:42-47]

## 前沿解决方案

当无法程序化创建检查器时，可以通过创建多个 Rubric 来近似一个检查器——比较最终输出或中间阶段，使用 LLM 或类似模型进行评分。^[raw/articles/rl-beyond-the-verifiable.md:62-64]

### 1. Rubrics as Rewards（评分标准作为奖励）

**机制**：
- 为每个提示生成实例特定的评分标准（Rubric）——好答案应满足的检查清单，通常以人类专家为锚点^[raw/articles/rl-beyond-the-verifiable.md:52-56]
- LLM Judge 根据检查清单为每次尝试打分，该分数成为奖励^[raw/articles/rl-beyond-the-verifiable.md:52-56]

**有效性原理**：
将验证困难答案的问题分解为多个较小的可检查问题。不问"这是否好"并获得噪声大的 1-10 分，而是问"是否提到 X、避免 Y、处理 Z"——每个都接近可检查。^[raw/articles/rl-beyond-the-verifiable.md:56-57]

**实证结果**：
Scale AI 在 2025 年中发布的论文显示，在医疗基准 HealthBench 上相比纯 Judge 评分获得最高 31% 的相对提升。^[raw/articles/rl-beyond-the-verifiable.md:52-57]

**后续发展**：
OpenRubrics 等工作现在专注于规模化生成这些评分标准。这是法律、医疗、金融等领域许多数据提供商采用的方法。^[raw/articles/rl-beyond-the-verifiable.md:56-57]

### 2. 生成式奖励模型（Generative Reward Models）

**机制**：
类似 LLM-as-Judge 方法，但奖励模型先进行推理，然后给出分数。^[raw/articles/rl-beyond-the-verifiable.md:58-60]

**与判别式模型的区别**：
- 判别式：直接输出分数（黑盒）
- 生成式：展示推理过程再输出分数（可解释）

### 3. 过程奖励模型（Process Reward Models）

**机制**：
评分推理的每一步，而非仅最终答案。对于长期和更难验证的任务更为关键。^[raw/articles/rl-beyond-the-verifiable.md:60-62]

**核心价值**：
- 提供细粒度的学习信号^[raw/articles/rl-beyond-the-verifiable.md:60-62]
- 帮助识别推理链中的错误步骤^[raw/articles/rl-beyond-the-verifiable.md:60-62]
- 对于多步复杂任务尤为重要^[raw/articles/rl-beyond-the-verifiable.md:60-62]

## 创业公司的三种打法

有三类公司在不同方向上攻破不可验证领域的问题：^[raw/articles/rl-beyond-the-verifiable.md:64-78]

### 打法一：向实验室出售验证器和数据

**代表公司**：Mercor、Surge、Micro1、Taste Labs^[raw/articles/rl-beyond-the-verifiable.md:68-68]

**商业模式**：
- 在这些领域构建程序化验证器和 RL 环境，出售给大模型实验室^[raw/articles/rl-beyond-the-verifiable.md:68-68]
- 标准配方：专家人类为任务编写 Rubric，每个 Rubric 项目足够具体以程序化检查^[raw/articles/rl-beyond-the-verifiable.md:68-69]
- 将模糊判断转化为可规模化评分的东西^[raw/articles/rl-beyond-the-verifiable.md:68-69]

**细分领域**：
- **Mercor、Surge、Micro1**：医疗、法律、金融等领域的 Rubric 方法^[raw/articles/rl-beyond-the-verifiable.md:68-68]
- **Taste Labs**：更主观的领域，如设计和"品味"^[raw/articles/rl-beyond-the-verifiable.md:68-70]
  - 明确讨论 RLHF 为何停滞——平均所有人的偏好会让你毫无品味^[raw/articles/rl-beyond-the-verifiable.md:70-70]

### 打法二：形式化领域

**代表公司**：Pramaana Labs^[raw/articles/rl-beyond-the-verifiable.md:71-73]

**核心思想**：
将有些模糊的领域转化为机器可直接检查的东西，然后在该垂直领域销售端到端解决方案。^[raw/articles/rl-beyond-the-verifiable.md]


**数学中的先例**：
用 Lean 等形式语言编写的证明会自我检查，这就是 DeepMind 的 AlphaProof 无需人工介入即可获得奖励的原因。^[raw/articles/rl-beyond-the-verifiable.md:70-72]

**Pramaana Labs 的扩展**：^[raw/articles/rl-beyond-the-verifiable.md]

将这一理念推向更混乱、更高风险的工作——使用形式化验证使税务、法律、医疗等领域的答案可证明。^[raw/articles/rl-beyond-the-verifiable.md:71-73]

**价值**：
每个成功形式化的领域都会从"不可验证"列中移除。^[raw/articles/rl-beyond-the-verifiable.md:72-73]

### 打法三：拥有完整闭环

**代表公司**：Periodic Labs、Isomorphic Labs、Lila Sciences^[raw/articles/rl-beyond-the-verifiable.md]

**适用场景**：
答案难以验证但可以被验证——只是无法在计算机上验证。无法通过 Rubric 或证明来检查新材料或药物，必须运行实验。^[raw/articles/rl-beyond-the-verifiable.md:74-76]

**商业模式**：
- AI 提出假设
- 物理实验室测试
- 结果成为奖励信号^[raw/articles/rl-beyond-the-verifiable.md:74-76]

**具体案例**：
- **Periodic Labs**（前 OpenAI 和 DeepMind 研究人员创办）：运行机器人实验室发现新材料^[raw/articles/rl-beyond-the-verifiable.md:76-76]
- **Isomorphic Labs**（DeepMind 药物发现分拆）：将预测锚定在湿实验室和最终的临床现实中^[raw/articles/rl-beyond-the-verifiable.md:76-76]
- **Lila Sciences**：构建跨越生命和材料科学的自主实验室^[raw/articles/rl-beyond-the-verifiable.md:76-77]

**核心洞察**：
这些系统的验证发生在现实世界中，可能缓慢且昂贵，但通过拥有完整闭环，可以将奖励锚定在物理现实中。^[raw/articles/rl-beyond-the-verifiable.md:76-78]

## 深度分析

### 验证不对称性：训练效率由检查成本决定

验证者定律的深层含义是：RL 能否规模化取决于每次采样的"检查成本"，而非任务的生成难度。数学与代码是 RLVR 的完美靶场，因为奖励干净、廉价、可运行数百万次，爬山效应在 SWE-bench 上真实可见，OpenAI 与 Google DeepMind 更是在 2025 年双双达到 IMO 金牌水准（各得 35/42）。^[raw/articles/rl-beyond-the-verifiable.md:41-45] 反之，一旦每样本验证成本上升（真实世界的长周期反馈）或判定标准不存在（备忘录与设计的质量），同一套 RL 循环就失去燃料——这正是"不可验证领域"的全部游戏所在：无法轻松检查答案时，奖励信号从何而来。^[raw/articles/rl-beyond-the-verifiable.md:47-51] Dario 把剩余 10% 的不确定性完全押在不可验证任务上，与该定律自洽：火星任务规划、CRISPR 级科学发现、写小说的共同点不是"难生成"，而是"难判定"。^[raw/articles/rl-beyond-the-verifiable.md:29-31] 由此得到一个分诊规则：评估任何 AI 训练或应用机会时，先估算每一样本的验证成本与判定标准的明确度，再谈模型能力本身。

### 四条近似路径的统一逻辑：拆成可判定的子问题

Rubrics as Rewards、生成式奖励模型、过程奖励模型表面是三种技术，实则共享一个母题——当无法程序化造出一个检查器时，用一堆接近可判定的子判定去近似它。Rubric 的做法是为每个提示生成实例特定的检查清单（通常锚定人类专家），把"这个答案好吗"这类噪声极大的 1-10 打分，拆成"是否提到 X、避免 Y、处理 Z"的是否问题；Scale AI 的实证显示该方案在医疗基准 HealthBench 上比纯 Judge 打分获得最高 31% 的相对提升，OpenRubrics 则把清单生成本身规模化，法律、医疗、金融领域的数据提供商普遍采用此路。^[raw/articles/rl-beyond-the-verifiable.md:63-67] 生成式奖励模型在打分前先推理（可解释），过程奖励模型按步评分而非只看最终答案（适配长视野难题），文章对三者共同点的概括是：用 LLM 对最终输出或中间阶段逐条对照打分，近似一个原本不存在的检查器。^[raw/articles/rl-beyond-the-verifiable.md:69-73] 其本质是把验证"分辨率"调到 LLM 判定可靠性之上：谓词越细越可判定，但清单构建成本与判定链长度随之上升。

### 三种创业打法的分层：验证基础设施、域形式化、物理闭环

三类公司构成一个按"验证手段"分层的市场，资产门槛依次抬高。第一层把验证能力本身商品化：Mercor、Surge、Micro1 请专家把模糊判断写成可程序化检查的 Rubric，作为 RL 环境卖给实验室；Taste Labs 走向设计与"品味"等更主观的领域，并点破 RLHF 停滞的机理——平均所有人的偏好等于没有品味。^[raw/articles/rl-beyond-the-verifiable.md:79] 第二层做域形式化：Lean 等形式语言写就的证明能自检，AlphaProof 才能无人工介入地获得奖励；Pramaana Labs 把同一逻辑推进税务、法律、医疗等受监管领域——每成功形式化一个领域，它就从"不可验证"列中除名。^[raw/articles/rl-beyond-the-verifiable.md:81-83] 第三层拥有物理闭环：新材料与药物无法用清单或证明检查，只能运行实验——Periodic Labs 的机器人材料实验室、Isomorphic Labs 将预测锚定湿实验与临床现实、Lila Sciences 建设自主实验室，遵循"AI 提假设、物理实验室检验、结果即奖励"的循环；验证缓慢昂贵，但奖励被锚定在物理现实中。^[raw/articles/rl-beyond-the-verifiable.md:85-87]

| 方法 | 验证手段 | 奖励质量 | 成本结构 |
|------|----------|----------|----------|
| RLVR | 程序化检查 | 高（确定性） | 低 |
| Rubric as Reward | LLM 对照清单 | 中（结构化） | 中（专家编写+判定） |
| 生成式/过程奖励 | LLM 推理后评分 / 按步评分 | 中（可解释/细粒度） | 中偏高 |
| 域形式化 | 机器自检（Lean 类） | 高（可证明） | 高（工程投入） |
| 物理闭环 | 现实实验 | 高（真实） | 极高（实验室资产） |

### 可验证性是状态而非属性：开放问题与未占领区

文章以一张按价值与可验证性划分经济的图表收尾，其隐含视角值得展开：可验证性不是领域的固有属性，而是当前的技术状态——数学证明曾依赖人工评审，形式化之后即可机器自检；税务与法律正在被 Pramaana 式形式化蚕食，每退出一块，"不可验证"的疆域就缩小一分。^[raw/articles/rl-beyond-the-verifiable.md:81-83] 当前 RLVR 及其近似方法能否泛化到经济其余部分、还是需要全新突破，是文中点名的重大开放问题：若泛化成功则影响巨大，若需新突破则时间线大幅延长。^[raw/articles/rl-beyond-the-verifiable.md:89-91] 这也回扣 Dario 的 10%：高价值、低可验证的象限正是地图上尚未被任何一条路径占领的区域，[[concepts/rlvr-reinforcement-learning-verified-reasoning|RLVR]] 的现有成功都在对角线另一侧；谁先在该象限建成可靠的奖励信号，谁就解锁下一级能力跃升。^[raw/articles/rl-beyond-the-verifiable.md:29-31] （参见[[concepts/verifier-paradox|验证者悖论]]与[[concepts/verifier-driven-development|验证器驱动开发]]。）

## 实践启示

1. **RLVR 是当前最有效的训练范式，但适用范围有限**
   - 在数学、代码领域优先采用 RLVR^[raw/articles/rl-beyond-the-verifiable.md:30-32]
   - 不要期望 RLVR 直接泛化到所有领域^[raw/articles/rl-beyond-the-verifiable.md:36-38]

2. **对 Agent 系统而言，可验证子任务分解是关键设计模式**
   - 尽可能将任务分解为可自动验证的单元^[raw/articles/rl-beyond-the-verifiable.md:36-38]
   - 使用 Rubric 为不可验证单元提供结构化反馈^[raw/articles/rl-beyond-the-verifiable.md:52-57]

3. **长期需要新的奖励信号设计方法**
   - 关注生成式奖励模型和过程奖励模型的发展^[raw/articles/rl-beyond-the-verifiable.md:58-62]
   - 探索领域形式化的可能性^[raw/articles/rl-beyond-the-verifiable.md:70-73]
   - 考虑物理验证闭环的商业模式^[raw/articles/rl-beyond-the-verifiable.md]

4. **创业机会分布**
   - **数据层**：垂直领域的 Rubric 构建和验证服务（Mercor 模式）^[raw/articles/rl-beyond-the-verifiable.md:68-68]
   - **工具层**：形式化验证和自动证明系统（Pramaana 模式）^[raw/articles/rl-beyond-the-verifiable.md:71-73]
   - **应用层**：拥有完整验证闭环的 AI+Science 公司（Periodic Labs 模式）^[raw/articles/rl-beyond-the-verifiable.md]

## 相关实体

- [[entities/self-taught-rlvr|Self-Taught RLVR]] — 自监督 RLVR 训练方法
- [[entities/aws-grpo-rlvr-sagemaker-math-reasoning|AWS GRPO RLVR]] — AWS 在 SageMaker 上实现的 RLVR
- [[entities/overcoming-reward-signal-challenges-verifiable-rewards-based-reinforcement-learn|Verifiable Rewards RL]] — 可验证奖励 RL 的技术细节

→ [[raw/articles/rl-beyond-the-verifiable|原文存档]]
