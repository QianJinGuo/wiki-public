---


description: Auto-generated placeholder
title: "Gepa Optimize Anything"
type: entity
url:
ingested: 2026-05-08
review_product: 64
sha256: 9460c2e897c5a40f380db306b3eb5fd38d564e3e575b003fc36440656e1aca04
created: 2026-05-10
updated: 2026-12-06
tags: [agent, llm, architecture, ai, hermes, skill-evolution, gepa]
review_value: 8
sources: [raw/articles/gepa-optimize-anything-universal-text-optimization, raw/articles/hermes-agent-skill-co-evolution-gepa-optimize-anything-case]
review_confidence: 8
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

→ [[raw/articles/gepa-optimize-anything-universal-text-optimization|原文存档]]

# GEPA optimize_anything — 通用文本优化 API
**来源：** GEPA 官方博客   ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:20-23]
**发布时间：** 2026-02-18   ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:20-23]
**代码：** https://github.com/gepa-ai/gepa   ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:20-23]

## 一句话总结
GEPA `optimize_anything` 通过 ASI + Pareto 前沿搜索，用一个声明式 API 优化任何文本制品（代码/prompt/Agent 架构/配置），8 个领域验证 SOTA。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:24-25]

## 核心问题
传统 LLM 进化框架（AlphaEvolve, OpenEvolve, ShinkaEvolve）的局限： ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:43-45]

- 只支持 Single-Task Search 模式
- 需要 mutation prompts、island configurations、EVOLVE-BLOCK 等框架特定配置
- ASI 未被抽象为一等概念，诊断信息被压缩为单一标量

## 核心方案
### 声明式 API
```python
oa.optimize_anything(
    seed_candidate=...,     # 初始制品（或 None）
    evaluator=...,          # 评分 + ASI
    dataset=...,            # 训练集（Multi-Task / Generalization 模式）
    valset=...,             # 验证集（Generalization 模式）
    objective=...,          # 自然语言目标
    background=...,         # 领域知识
    config=...,
)
```

### 三种优化模式
| 模式 | 触发条件 | 可表达问题 | 先前框架 |
|------|----------|-----------|---------|
| Single-Task | 仅 seed_candidate + evaluator | Circle Packing、Optuna 匹敌 | ✅ 支持 |
| Multi-Task | + dataset | CUDA Kernel 跨操作迁移 | ❌ **独有** |
| Generalization | + dataset + valset | Agent 架构发现、Skill 迁移 | ❌ **独有** |

### 关键机制 1：ASI（Actionable Side Information）
ASI = 诊断反馈的一等 API 概念，类似数值优化中的**梯度**： ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:38-41]

- 梯度告诉数值优化器向哪个方向移动
- ASI 告诉 LLM proposer 候选为何失败及如何修复
- 支持文本、结构化数据、**图像**（via `gepa.Image`）多种模态
- `oa.log()` 捕获诊断信息作为 ASI

### 关键机制 2：Pareto 前沿搜索
问题：平均化分数会隐藏强项和弱项，proposer 试图同时改进一切。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:54-56]
解决方案： ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:55-57]
1. **Pareto frontier 保留**：任何在某一维度最优的候选都存活，即使平均分不高 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:54-57]
2. **Reflection minibatch**：每次反射只展示 2-3 个示例，专注靶向改进 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:56-56]
3. **跨迭代保留互补优势**：强项不被平均化过程抹除 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:57-57]

## 实验结果
| 任务 | 模式 | 核心结果 |
|------|------|---------|
| Claude Code Skill 优化 | Generalization | 通过率 +47% 速度，Haiku 79.3%→100% |
| CloudCast 云调度 | Generalization | 成本降低 **40.2%** |
| Can't Be Late 调度 | Generalization | 成本降低 7.8% |
| ARC-AGI Agent 进化 | Generalization | 32.5%→**89.5%**（+57pp） |
| CUDA Kernel 生成 | Multi-Task | 跨任务迁移优于专用单任务 |
| Circle Packing | Single-Task | 超越 AlphaEvolve |
| 黑箱数学优化 | Single-Task | 匹敌 Optuna |
| 3D Unicorn | Single-Task | 从零生成 |

## 延伸概念
- （暂无 wiki 中已收录的相关概念页）

## 相关框架对比
| 框架 | ASI | Pareto | Multi-Task | Generalization |
|------|-----|--------|-----------|---------------|
| AlphaEvolve | 文本反馈 | ❌ | ❌ | ❌ |
| OpenEvolve | 文本反馈 | ❌ | ❌ | ❌ |
| GEPA optimize_anything | ✅ 多模态 | ✅ | ✅ | ✅ |

## 5th source: Hermes Agent skill 互优化实战（KK大叔 2026-06）
KK大叔用 `optimize_anything` 框架在 Hermes Agent 上落地了一个 4 轮互优化实验，对象是两个 skill 自身：

- **darwin-skill**（来自 alchaincyf GitHub，灵感源自微软 SkillLens 论文）：9 维评估体系 + 棘轮机制（只涨不跌自动回滚）+ 独立评审（打分 AI ≠ 改 skill AI，因为 AI 给自己打分准确率仅 46.4%）。
- **skill-evolver**（清华 SkillEvolver 论文落地版）：角色分离（作者 AI 不知道执行者怎么理解）+ 三阶段（策略多样化 / 对比式分叉点补丁 / 独立审计）+ 吸收 EmbodiSkill 论文的"四类失败归因"（技能缺陷 vs 执行失误分流处理，避免错改说明书）。

**注入流向**：
- darwin → skill-evolver：棘轮机制 + 探索性重写 + results.tsv 版本追踪
- skill-evolver → darwin：四类失败归因 + 补丁式修订 + CHECKPOINT 检查点
- EmbodiSkill → 两者：技能体/附录分离约束

**4 轮迭代结果**（同一模型、零参数调整、仅改 skill）：
- skill-evolver: 61 → 81 → 85.8 → 86.0 → 79.1（最后一轮 dim8 权重修正）
- darwin-skill: 81.5 → 84.7

**核心洞察**（与框架精神高度一致）：AI 智能体能力提升可通过外部 skill 自进化实现，无需重新训练大模型。**这一案例直接对应本 entity 表格"Claude Code Skill 优化"行（Haiku 79.3%→100%）的工程实现** — 棘轮 = 单调进步保证 / 评估-进化双 skill 互审计 = 多 evaluator 视角下的 Pareto 前沿探索 / 分叉点补丁式修订 = Reflection minibatch 的工程化呈现。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:61-61]

**互补关系总结**：
- darwin = 评估标准（WHEN to stop, HOW to score）
- skill-evolver = 进化方法论（HOW to improve, WHAT to change）
- EmbodiSkill = 失败归因（WHY it failed）
- 三者 = 评估 + 改进 + 诊断的完整自进化闭环

**延伸引用论文**：清华 SkillEvolver（角色分离闭环进化）、微软 SkillLens（9 维评估 + 棘轮）、南大+微软+清华 AIR EmbodiSkill（技能体/附录分离 + 四类归因）。

## 相关概念
- [[concepts/llm-artifact-optimization|LLM Artifact Optimization]] — 文本/制品进化优化专题
- [[entities/alphaevolve-deepmind-discovery-agent|AlphaEvolve]] — DeepMind 代码进化型科学发现 Agent
- [[entities/agent-memory-modular-framework|Agent Memory 模块化框架与评测]] — ICLR 2026 评测基准
- [[entities/skill-rag-tsinghua-sra|Skill RAG 清华 SRA]] — 技能增强型检索

## 深度分析
1. **ASI 即文本优化的梯度**：`evaluate()` 返回单一标量 → `oa.log()` 记录诊断信息作为 ASI，是从"告诉 LLM 打几分"到"告诉 LLM 怎么改"的信息升维。这一机制与数值优化中梯度的角色完全对称：梯度指示方向，ASI 指示修复路径。传统进化框架将诊断上下文压缩为单一标量，相当于丢弃了梯度信息。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:49-53]
2. **Pareto 前沿搜索打破平均分掩盖效应**：平均分聚合多维指标时，互补优势被相互抵消（如某候选 A 维度第一、B 维度垫底，平均后与双中等的候选无异）。Pareto frontier 保留所有非劣解，使 ARC-AGI Agent 进化从 32.5% 跃至 89.5% 成为可能。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:54-57] ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:64-64]
3. **三模式递进映射 LLM 进化的三种计算粒度**：Single-Task = 朴素变异搜索（AlphaEvolve 级别）；Multi-Task = 跨任务模式迁移（任务共享 skill 抽象）；Generalization = 构建可迁移到未见问题的 skill library。GEPA 的创新在于用同一个 API 从 Single-Task 渐进到 Generalization，无需重写框架。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:43-47]
4. **声明式 API 的计算不可约性权衡**：用户声明 artifact + evaluator，系统内部选择搜索策略——这是 DSPy"编程而非提示"原则的延续。但 ASI 的存在让搜索过程并非完全黑箱：诊断信息可审计，proposer 的失败原因可被记录。这种透明性对于生产级优化至关重要。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:71-72]
5. **全栈制品空间 vs. prompt-only 优化的相变临界**：当优化范围从 prompt 扩展到代码+架构+控制流，10 行种子可以膨胀为 300+ 行系统。代码结构决定了 LLM 可操控的执行粒度，prompt 只能在给定架构内调优。这一相变解释了为什么"全栈优化"能取得 prompt engineering 无法达到的效果。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:74-75]

### 先前进化框架的能力边界与 GEPA 的升维
AlphaEvolve、OpenEvolve 等先前进化框架的能力边界停在 Single-Task Search：针对单一难题做变异搜索，Multi-Task 与 Generalization 两种问题形态在它们的模式表里是 ❌ ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:45-47]。GEPA 把前者做成搜索原语——CUDA Kernel 生成实验中，跨任务迁移的结果优于专用单任务优化 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:65-65]——把后者定义为"构建可迁移到未见问题的技能"。这不是参数调优层面的渐进改良，而是搜索对象的升维：优化目标从"一个更好的解"升级为"可复用的解题能力"。评价一个文本优化框架的表达力，因此多了一条标准：它能否在不重写框架的前提下，从单点搜索渐进到跨任务迁移与技能沉淀。

### Generalization 模式的实证证据链
Generalization 模式的旗舰结果构成一条一致的证据链：Claude Code Agent Skills 通过率 79.3%→100% 且速度 +47% ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:61-61]，CloudCast 云调度成本降低 40.2%（超专家启发式） ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:62-62]，Can't Be Late 调度成本降低 7.8% ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:63-63]，ARC-AGI Agent 架构发现 32.5%→89.5%（+57pp） ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:64-64]。共同点有二：优化对象都不是 prompt 而是完整系统（调度策略、Agent 架构、skill 文件），评估也都是多维的（通过率/速度/成本）。这正是 Pareto 前沿搜索与全栈制品空间两个机制的联合作用域——在单点分数聚合下，这些跨维度互补的改进很可能在早期迭代中被误判为退化而丢弃。

### 与 Skill 自进化实践的机制映射
本 entity 的 Hermes Agent skill 互优化案例（[[entities/hermes-agent-skill-crossover-optimization]]，KK大叔 4 轮实验）为上述机制提供了工程侧的独立印证：棘轮机制（只涨不跌自动回滚）承担了 Single-Task 模式下单调性保障的角色；独立评审（打分 AI ≠ 改 skill AI）补充单一 evaluator 的视角盲区，相当于多评估视角下的隐式 Pareto 探索；四类失败归因（技能缺陷 vs 执行失误分流）则是 ASI 结构化诊断的工程化呈现——把"为什么失败、属于哪一类、应该改哪里"从 evaluator 侧显式给出，而非让 proposer 从标量分数反推。差距同样清晰：该实验缺少 Multi-Task/Generalization 的跨任务迁移层，也未把诊断做成 oa.log() 式的 API 契约。关键洞察"Multi-Task 让不同任务的优化模式互相迁移" ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:75-75] 预示了 skill 自进化的下一阶段：多个 skill 的进化经验互相迁移，而非各自独立迭代——这也是 [[concepts/llm-artifact-optimization]] 框架下"声明式优化基础设施"与"手工编排进化实验"的分界线。


### ASI：从标量分数到梯度式诊断
`optimize_anything` 的最小调用由 seed_candidate 与 evaluator 构成：evaluator 接受候选文本、返回分数，`oa.log()` 把诊断文本捕获为 ASI ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:29-34]。ASI 被定位为文本优化中的梯度：梯度告诉数值优化器向哪个方向移动，ASI 告诉 LLM proposer 候选为何失败、如何修复 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:41-41]。传统优化把诊断上下文压缩为单一标量，等价于让搜索在丢失梯度的条件下盲跑——这是 GEPA 与 AlphaEvolve/OpenEvolve 的本质分野 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:72-72]。ASI 也不限于文本：结构化数据与 `gepa.Image` 封装的图像都是合法形态，VLM 因此能"看到"自己输出的渲染结果再改进 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:51-52]。

### Pareto 前沿对抗平均分掩盖
平均分聚合是多目标优化的经典陷阱：某维度第一、另一维度垫底的候选，平均后与双中庸候选无法区分。GEPA 追踪每个任务/指标单独的分数并维持 Pareto 前沿，任何非劣解都存活，互补优势不被平均化抹除 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:55-55]；每个 reflection 步只展示 2-3 个示例，逼使反思聚焦单点靶向改进 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:56-56]。ARC-AGI Agent 架构发现从 32.5% 到 89.5% 的跃迁是这一机制的直接受益者：跨维度互补的架构改动在标量聚合下会被误判为退化而丢弃 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:64-64]。

### 三模式递进：同一 API 的三种计算粒度
Single-Task 解决单个难题（AlphaEvolve/OpenEvolve 已支持）、Multi-Task 跨任务交叉迁移、Generalization 构建可迁移到未见问题的技能——后两者是 GEPA 独有的表达力 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:45-47]。三模式不是三套框架，而是同一声明式 API 上的粒度递进：只给 seed_candidate + evaluator 是单点搜索；加入 dataset 打开跨任务迁移；再进一步则构建可迁移到未见问题的技能。这与 DSPy"编程而非提示"一脉相承——用户声明 what（artifact + evaluator），系统负责 how（搜索策略）^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:71-71]。

### 全栈制品空间的相变
Artifact 定义为一切可序列化为文本的内容：代码、prompt、Agent 架构、配置，直到向量图形 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:39-39]。当优化范围从 prompt 扩展到代码+架构+控制流，优化性质发生相变：10 行种子可长成 300+ 行系统，代码结构决定 LLM 可操控的执行粒度，prompt 只能在给定架构内回旋 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:74-74]。全栈优化的超额收益不是搜索更努力，而是搜索空间本身升维。

### 单点实验带：与专用工具打平或胜出
旗舰结果之外，Single-Task 在传统地盘上与专用工具打平或胜出：Circle Packing 超越 AlphaEvolve，黑箱数学优化匹敌 Optuna，3D Unicorn 从零生成 3D SVG ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:67-69]。本 entity 实验表省略的一行同样关键：Prompt 优化（GPT 数学推理提升）是 GEPA 作为 prompt 优化器的本源形态，optimize_anything 是它向通用制品的扩展 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:25-25] ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:66-66]。

### 同族 entity 与去重考古
wiki 中 GEPA 一族共四个页面，本 entity 是唯一存活的实体主页面：[[entities/gepa-reflective-prompt-evolution-iclr2026-oral|GEPA 反思式 Prompt 进化（ICLR 2026 oral）]] 记录方法本源——反思进化提示词的样本效率超过强化学习，对应 raw 中 Generalization 模式标注的"原 GEPA prompt 优化" ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:47-47]；[[entities/gepa-service-prompt-self-evolution-taotian-2026|GEPA Prompt 自进化服务（淘天 gepa-service）]] 是同一方法论在生产 prompt 系统上的服务化形态（Pareto + llm-judge + reward-hacking 防护），与本 entity 的通用 API 视角互补；而 [[entities/gepa-optimize-anything-universal-text-optimization|同名原始 entity]] 已于 2026-09-07 质量闭环以 dup-0.85 归档为重定向壳，其 archived_to 指针保留完整归档件——三页合一后，"通用 API（本 entity）→ 方法本源（ICLR oral）→ 生产服务化（淘天）"构成 GEPA 谱系的完整阅读路径。

## 实践启示
1. **在 `evaluate()` 中用 `oa.log()` 记录结构化 ASI**，而非仅返回分数：将具体错误行、参数值、中间状态记录为诊断上下文，等同于为优化器提供反向传播的梯度信息。  技能缺陷与执行失误的分流归因（EmbodiSkill 四类归因）正是 ASI 的工程化实现：将失败诊断从"打了多少分"升级为"为什么失败、属于哪一类、应该改哪里"。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:31-31] ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:49-53]
2. **多模态 ASI 使用 `gepa.Image` 封装 VLM 可视化反馈**：当制品是图像、SVG 或 UI 时，用 `gepa.Image` 让 VLM 直接"看到"自己输出的渲染结果，ASI 从文本描述升级为视觉对比，这是差异化于纯文本进化框架的关键能力。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:51-52]
3. **Multi-Task 模式构建 dataset 时注重任务多样性而非数量**：跨任务迁移的核心是捕获模式共性，相似任务过多会导致过拟合。数据集应覆盖不同问题结构，让 Pareto 前沿发现互补的优化策略。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:45-46]
4. **Pareto reflection batch 严格控制在 2-3 个示例**：这是避免平均化效应的工程保障——batch 过大时 proposer 收到过多信号导致注意力分散，2-3 个示例保证每次聚焦单一维度的靶向改进。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:56-56]
5. **优先在 Generalization 模式构建可迁移 skill library**：对于需要在新问题上快速适配的场景（如 Agent skill 自动化），先用 Generalization 模式将优化结果固化为 skill，再用 Multi-Task 模式让 skill 在任务间互相增强。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:46-47]


## 相关实体
- [[entities/2026年最值得关注的15款开发者工具你用过几个]]

- [[entities/gepa-service-prompt-self-evolution-taotian-2026|GEPA Prompt 自进化服务（淘天 gepa-service）]] — prompt 优化在生产系统的服务化落地（Pareto + llm-judge）
- [[entities/腾讯研究院ai速递-20260429]]
- [[entities/karpathy-ai-agent-7-bits-value-decline-2026-allentan]]
- [[entities/kasra-blog-llm-hacking-empirical-test]]
- [[entities/hermes-agent-v014-architecture-shugex]]
## 与 Hermes Agent Skill 互优化的关联

**[[entities/hermes-agent-skill-crossover-optimization|Hermes Agent Skill 互优化]]**（KK大叔 4 轮互优化实验，2026-06）是 GEPA 通用优化方法论在 **Skill 自进化场景**的具体落地。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:25-25]

**互验证（4 维高度互补）**： ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:39-57]

| 维度 | GEPA optimize_anything | Hermes 互优化 |
|---|---|---|
| **优化对象** | **任意文本制品**（prompt / skill / code / agent workflow） | **Skill 文件**（Darwin 9 维 rubric / SkillEvolver 进化方法论） |
| **核心机制** | **Pareto 反思 + ASI** — LLM 反思 + 结构化诊断替代纯梯度 | **双向注入 + 棘轮 + 四类失败归因** — 角色分离闭环进化 |
| **评估** | `evaluate()` 分数 + `oa.log()` 结构化 ASI | 9 维 rubric 独立评分 + 棘轮（分数只能涨不能跌） |
| **跨任务** | **Multi-Task 模式 + Pareto 前沿** | **EmbodiSkill 4 类失败归因** |

**核心互补点**： ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:43-57]
- **GEPA 提供** = 优化方法论的**通用基础设施**（Pareto + ASI + Multi-Task + Generalization）
- **Hermes 互优化提供** = Skill 自进化的**具体实验范式**（角色分离 + 棘轮 + 四类归因）
- **GEPA 缺**：业务领域专家编码、棘轮防退化、跨 Skill 互优化机制
- **Hermes 缺**：结构化 ASI 诊断、Pareto 多目标优化、Generalization 模式

**结合路径**：把 GEPA 的 Pareto 反思 + ASI 机制注入到 SkillEvolver 的 3 阶段流程中，把"独立审计"升级为 GEPA 风格的"oa.log() 结构化诊断 + Pareto reflection"，用棘轮防退化，用 Multi-Task 让 skill 在任务间互相增强 — 工业级 Skill 自进化的完整方案。 ^[raw/articles/gepa-optimize-anything-universal-text-optimization.md:49-57]
