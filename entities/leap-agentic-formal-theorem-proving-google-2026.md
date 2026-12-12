---
title: "LEAP：Google Agentic Framework 攻克形式化数学证明"
created: 2026-07-07
updated: 2026-12-08
type: entity
tags: [agent, google, deepmind, mathematics, formal-proof, agentic-framework, lean]
sources: [raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026]
confidence: 0.85
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

> Google Cloud AI Research 与 DeepMind 联合提出的 LEAP（Language-model Agentic Proof-framing）框架，用 Agentic 方式攻克形式化数学证明。核心洞察：LLM 在形式化证明上的弱点不是数学能力不足，而是缺少与验证器的结构化交互。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

## 核心创新

传统方法依赖专门的 prover model 微调，默认通用 LLM 不够适合 formal theorem proving。LEAP 证明了另一条路：**不改模型，改交互方式**。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

LEAP 将形式化证明过程设计为 **Agentic 循环**：生成证明提议 → Lean 验证器反馈错误 → 根据错误修正提议 → 循环直到验证通过。这种"提出-验证-修正"的结构化交互让通用 LLM 在不用微调的情况下达到甚至超过专门微调模型的水平。

## 关键结果

| 基准 | 结果 |
|------|------|
| **Lean-IMO-Bench** | 形式化求解率 **70%**（无需专用微调） |
| **Putnam 2025（普特南数学竞赛）** | **12 题全对，100%** 胜率 |

过去认为通用模型在 Lean 这种严苛的机械验证语言面前，一次性写出完美证明的通过率不足 10%，导致学术界走向高成本的专用微调路线。LEAP 彻底打破了这一迷思。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

## 方法论意义

LEAP 对 Agent 工程有重要启示：^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

1. **结构化交互 > 一次生成** — Agent 框架引入的"提出-验证-修正"循环比任何 one-shot 方法效果都好
2. **验证器作为环境** — Lean 验证器充当 Agent 的"环境"（Environment），提供结构化反馈。这与 [[harness-engineering|Harness 工程]]中"沙箱即环境"的理念一致
3. **无需专用微调** — Agentic 方式在通用模型上即可达到甚至超过专用模型，降低了领域门槛
4. **可迭代的"施工图"** — 用大模型把数字证明拆成可迭代的子步骤，逐步逼近完整证明

## 与 wiki 已有知识的关联

- [[loop-engineering-addy-osmani-challengehub|Loop Engineering]] — LEAP 的"提出-验证-修正"循环是 Loop Engineering 在形式化证明领域的实例
- [[code-is-cheap-harness-water-flow-wuyue-aliyun-2026|Code is Cheap：Harness 方法论]] — 结构化交互与可验证过程的设计哲学共鸣
- [[skill-hell-agent-skill-engineering-ruofei|Skill Hell]] — LEAP 展示了 agentic 框架在非编码领域的扩展能力

## 深度分析

### 归因重构：从"能力不足"到"交互缺失"

LEAP 的出发点不是提出新算法，而是重新诊断一个被广泛接受的失败归因。在 Lean 这类机械验证语言面前，顶尖通用模型一次性生成完整证明的通过率不足 10%，业界由此默认"通用 LLM 的数学底层能力不行"，进而转向高成本、重度依赖微调的专用 prover 路线。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:17-21] LEAP 论文的核心反驳在于：同一批通用 foundation 模型，换一种使用方式（Agentic 框架 + 与验证器的结构化交互），就能在 Lean-IMO-Bench 上把形式化求解率从 <10% 拉升到 70%，并在 Putnam 2025 上拿到 12 题全对的满分——模型没换，换的是交互结构。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:29-43]

这个数十个百分点的量级差几乎无法用"能力不足"解释，只能用"使用方式不当"解释。这与 wiki 中 [[entities/cursor-harness-model-production-floor|"模型决定能力上限、Harness 决定生产下限"]] 的判断互相印证：当任务失败时，第一个该检查的变量往往不是模型，而是模型所处的交互环境。LEAP 的价值在于它把这一直觉在一个可严格判定的领域（Lean 的通过/不通过）做成了难以辩驳的实验，也让 [[concepts/harness-engineering-framework|Harness Engineering]] 的"脚手架优先于换模型"原则获得了一个最硬核的实证场景。

### AND-OR DAG：从线性重试到结构化证明规划

LEAP 不一次性综合完整证明，而是"逐步绘制蓝图"：先尝试直接形式化；失败后生成 informal blueprint，把大问题拆成一串支持性引理，并将这些依赖组织成 AND-OR DAG。论文强调这个 DAG 不只是进度记录，还承担"交错非正式-形式规划"与"预见引理规划"两项职能。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:31-35]

AND-OR 结构的选择值得细看：OR 边对应同一目标的多个备选证明策略（这条路走不通就换另一条），AND 边对应一个证明必须同时落实的多个子引理（缺一不可）。这正是经典问题归约与任务分解在证明场景下的自然形态。相比"整段证明生成失败 → 原样重试"的线性循环，DAG 让 Agent 能把失败定位到具体引理上做局部修复；"预见引理规划"则意味着先看清下游需要什么、再决定上游证明什么——把证明从生成问题变成了规划问题。

还有一个隐含的分层设计：规划层保持非正式（发挥通用模型的海量常识与宏观规划长处），只有叶子节点才进入 Lean（收窄模型必须精确处理的语法面）。失败发生在哪一层，修复动作就在哪一层，两层各自迭代而不互相污染。

### Lean-IMO-Bench：为未饱和空间重新校准测量尺

LEAP 容易被忽视的一个贡献是基准本身。作者明确不愿"在已经饱和的基准上做表面文章"，于是把 IMO-Bench 的挑战题正式化到 Lean，新建 Lean-IMO-Bench：60 道题，覆盖代数、数论、几何等方向，题目短但证明长、绕、非套路，并由专家手工形式化后再复核一次。团队对它的期望是成为"对形式化定理证明更尖锐的测量尺"，而不是简单换个题库。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:37-41]

外部效度由 Putnam 2025 补上：传统单发生成模型在这场竞赛中全军覆没（0 分），LEAP 凭 DAG 蓝图拿到 12 题全对；论文将其与近期前沿形式推理系统并列看待，且在 Lean-IMO-Bench 上把此前号称达到 IMO 金牌标准的专用系统 Aristotle"远远甩在身后"。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:43-47]

这组对照揭示了 harness 层面的一个元问题：当测量工具饱和或失真时，"进步"本身变得不可检验。为真实能力边界重新构造校准过的测量尺，与优化模型本身是同一种工程工作——这与 [[concepts/evaluation-harness-design|评测 Harness 设计]] 关注的问题同构。方法论上值得复制的配方是：保留源基准的难度特征（短题面、长而绕的证明路径）、引入更强的外部约束（机器可验证）、由专家复核标注质量。

### 通用模型与专用微调：不是替代，而是分工

LEAP 直接质疑了"是否要倾注所有资源去无限微调那些极度偏科、缺乏泛化能力的专用小模型"，并给出否定答案：通用 foundation 模型蕴含着未被完全开发的浩瀚空间——海量常识、出色的宏观规划能力和长文本逻辑留存，搭配恰当的"学术支架"，完全可以在专业壁垒极高的领域上演从无到有的逆袭。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:53-55]

但论文并未走向"专用模型已死"的极端。作者给出的未来方向恰恰是混合架构：将通用基础模型的高层结构推理，与精细调优的专业模型中"专注、形式化的步骤生成"相结合，将是极为高效的设计。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md:57] 换句话说，通用模型当规划器（决定证明的整体走向与分解），专用模型当执行器（把单个引理翻译成精确的 Lean 代码）——这与编程 Agent 中"主 Agent 规划、子 Agent 执行"的分工模式一致，也预示 Agentic 脚手架将成为连接两类模型的接口层。LEAP 最有分量的结论正在于此：即便管线两端都不换，只把中间的交互结构设计好，就能从 <10% 走到 70%。

## 实践启示

1. **先优化交互方式，再升级模型**：LEAP 证明，在通用模型上的结构化交互（Agentic 框架）可以超越专用模型的 one-shot 表现。在遇到模型能力瓶颈时，应首先检查当前交互方式是否充分利用了现有模型的能力。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

2. **构建"提出-验证-修正"的迭代闭环**：对于任何复杂推理任务，设计一个带有验证环境的迭代闭环可能比追求一次生成的成功率更有效。Lean 验证器的角色可以类比为任何能提供结构化反馈的系统（如编译器的错误信息、测试框架的断言结果）。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

3. **使用结构化规划（DAG）而非线性试错**：LEAP 的 AND-OR DAG 规划设计可以迁移到其他复杂任务分解场景。当一次性解决任务失败时，使用蓝图将任务分解为子目标并维护子目标间的依赖关系，比盲目的局部重试更系统化。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

4. **验证器的质量决定了 Agent 的上限**：在 Agentic 系统中，环境反馈的丰富度直接影响 Agent 的修正能力。LEAP 的成功部分归功于 Lean 验证器提供了高质量的失败反馈信号——在构建自己的 Agent 系统时，应投入同等精力设计验证/反馈机制，而非仅仅优化模型推理。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

5. **Agentic 框架在非编码领域的扩展潜力**：LEAP 证明了 Agentic 框架在形式化数学这一"硬"领域的可行性，意味着同样的模式可以扩展到其他需要结构化推理和验证的领域（如程序合成、法律推理、科学发现）。^[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026.md]

→ [[raw/articles/raw-leap-agentic-formal-theorem-proving-google-2026|原文存档]]
