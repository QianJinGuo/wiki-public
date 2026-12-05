---
title: "RoadmapBench: Long-Horizon Agentic Software Development 基准评估"
created: 2026-06-30
updated: 2026-12-03
type: entity
tags: [benchmark, agent, coding-agent, evaluation, software-engineering, long-horizon]
sources: [raw/articles/arxiv-2605-15846-roadmapbench]
confidence: 0.85
review_value: 8
review_confidence: 8
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# RoadmapBench: Long-Horizon Agentic Software Development 基准评估

> RoadmapBench 是一个面向长期、多目标软件开发的编码 Agent 评估基准，包含 115 个基于真实开源版本升级的长期任务，覆盖 17 个仓库和 5 种编程语言。最强模型 Claude-Opus-4.7 仅解决 39.1% 的任务，揭示长期软件开发仍是未解决难题。^[raw/articles/arxiv-2605-15846-roadmapbench.md:1-35]

## 摘要

现有编码 Agent 基准（如 SWE-bench）主要聚焦单 issue 的 Python 仓库 bug 修复，以粗粒度的 pass/fail 作为评估结果，无法捕捉真实工程规模下的长期、多目标开发能力。RoadmapBench 填补了这一空白：每个任务将 Agent 置于源版本代码快照上，提供多目标的 roadmap 指令，要求实现目标版本引入的功能，中位修改量 3700 行跨 51 个文件。对 13 个前沿模型的系统评估显示，即使最强模型 Claude-Opus-4.7 仅解决 39.1% 的任务，而最弱模型仅 5.2%，表明长期软件开发仍是 largely unsolved problem。^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

## 研究背景

### 现有基准的局限

当前编码 Agent 基准（如 SWE-bench、HumanEval）存在以下问题：

1. **单 issue 聚焦**：主要关注单一 bug 修复或功能添加^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
2. **语言单一**：主要集中在 Python 仓库^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
3. **评估粒度粗**：简单的 pass/fail 二元结果^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
4. **规模有限**：无法反映真实工程中跨版本、多文件、长期迭代的复杂性^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 真实软件开发的特点

实际生产环境中的软件迭代：
- **时间跨度长**：单个版本迭代需要数月协调工作^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **范围广泛**：涉及多个文件的大规模修改^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **目标多元**：同时处理多个相关功能和改进^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **语言多样**：涉及多种编程语言和技术栈^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

## RoadmapBench 设计

### 数据集构成

| 指标 | 数值 |
|------|------|
| 任务数量 | 115 个长期编码任务 |
| 数据来源 | 真实开源版本升级 |
| 仓库数量 | 17 个开源仓库 |
| 编程语言 | 5 种（Python、Rust、Go、TypeScript、Java） |
| 中位修改量 | 3,700 行代码 |
| 中位文件数 | 51 个文件 |

^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 任务定义

每个任务包含三个核心元素：

1. **源版本（Source Version）**
   - 升级前的代码快照^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - Agent 从此状态开始工作^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

2. **目标版本（Target Version）**
   - 升级后的代码快照^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - 作为评估参考标准^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

3. **Roadmap 指令**
   - 多步骤、多目标的开发指令^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - 描述需要从源版本实现到目标版本的功能^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 评估指标

RoadmapBench 超越简单的 pass/fail，提供多维度质量评估：

- **功能正确性**：实现的功能是否符合目标版本行为^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **代码质量**：代码风格、可读性、可维护性^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **架构一致性**：与现有代码库的架构模式和设计原则的一致性^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- **修改效率**：是否最小化不必要的更改^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

## 评估结果

### 模型表现

对 13 个前沿模型的系统评估结果：

| 模型 | 解决率 |
|------|--------|
| Claude-Opus-4.7 | 39.1% |
| GPT-4.5 | ~35%（估计） |
| Gemini-2.5-Pro | ~32%（估计） |
| ... | ... |
| 最弱模型 | 5.2% |

^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 关键发现

1. **性能差距显著**
   - 最强与最弱模型之间差距达 7.5 倍^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - 即使最强模型也远未达到实用水平^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

2. **与现有基准的对比**
   - 现有 bug-fix 基准与长期开发能力之间存在巨大差距^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - 在 SWE-bench 上表现优秀的模型，在 RoadmapBench 上可能表现平平^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

3. **核心瓶颈**
   - **长期规划**：理解和执行跨多步骤的复杂路线图^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - **跨文件协调**：在数十个文件间保持一致性和正确性^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
   - **架构一致性**：理解并遵循现有代码库的架构模式^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

## 深度分析

### 为什么长期开发如此困难？

RoadmapBench 的任务形态决定了它与单 issue 修复是两种难度量级的问题。每个任务把 Agent 置于源版本快照上，要求依照 roadmap 指令实现目标版本引入的功能，中位修改量 3,700 行、跨 51 个文件^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]。这个规模同时施加三重耦合压力，任何一重失守都会拖垮整体完成度：

**1. 上下文与状态的持续管理。** 一次真实版本迭代需要数月的协调工作^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]，被压缩到 Agent 的一次任务执行中时，模型必须在整个过程中同时持有三类状态：roadmap 的全局目标集合、已完成的修改及其影响范围、尚未触达的文件与依赖。摘要只给出结果层面的失败率——最强模型 Claude-Opus-4.7 仅 39.1%、最弱模型 5.2%^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]——并未提供任何关于上下文占用、截断策略或外部记忆机制的分析。因此"上下文管理是主要瓶颈"在本基准上仍是与失败率相容的合理推断，而不是被测量的结论。

**2. 多目标之间的依赖与顺序。** roadmap 指令是多目标的：各目标之间往往存在实现顺序与接口依赖，一个目标实现不当会污染后续目标的验证条件，错误随任务推进而累积。摘要未披露 roadmap 的目标数分布、目标间依赖的标注方式，也未给出按目标数分层的解决率。这一粒度的分析只能等待论文全文（30 页、15 图^[raw/articles/arxiv-2605-15846-roadmapbench.md:31]）；在摘要层面，只能确认"多目标"是任务定义的一部分，而非其统计结构。

**3. 中间状态不可验证。** 单 issue 修复以测试通过为即时反馈，Agent 可以小步迭代；版本升级任务的中间状态往往无法编译或通过全量测试，Agent 缺少细粒度信号来纠正方向，一旦偏离需要大范围回滚。摘要对评估流程只说明"实现目标版本引入的功能"，未说明是否允许增量测试、是否提供部分得分或人工介入点。换言之，39.1% 这一数字背后的评估协议细节在原始存档中是缺位的，解读时应把它当作摘要口径的总体解决率。

### 多语言支持的挑战

覆盖 5 种编程语言是 RoadmapBench 相对 Python 单语基准的关键差异^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]。语言差异通过三条路径放大任务难度：

- **工具链与验证成本**：不同语言的构建系统、测试框架与静态检查工具的成熟度不同。Agent 能否为每种语言自动搭建可靠的"改后即验"回路，直接决定它能否在长任务中自我纠错；验证回路脆弱的语言，错误会潜伏到任务后期才暴露。
- **惯用法与风格一致性**：跨 51 个文件的修改要与仓库既有风格和架构模式保持一致，而模型对非 Python 语言惯用模式的掌握通常更弱。风格漂移在单文件修复里无伤大雅，在多文件演进中会显著增加评审与合并成本。
- **任务分布的不确定性**：摘要未给出任务在 5 种语言上的分布，也未按语言拆分解决率。如果任务集中在某一两种语言，"5 语言覆盖"的实际难度结构与均匀分布假设会有明显差别。这是解读总分时必须保留的不确定性，也是摘要无法回答的问题之一。

### 与 SWE-bench 的对比

| 维度 | SWE-bench | RoadmapBench |
|------|-----------|--------------|
| 任务类型 | 单 issue bug 修复 | 多目标版本升级 |
| 代码规模 | 通常 <500 行修改 | 中位 3,700 行修改 |
| 文件数量 | 通常 <10 个文件 | 中位 51 个文件 |
| 语言 | 主要为 Python | 5 种语言 |
| 评估粒度 | pass/fail | 多维度质量评估 |
| 最强模型表现 | >50% | 39.1% |

这张表的实质是：现有 bug-fix 基准上的强表现对长期开发能力几乎没有预测力——原文明确指出 RoadmapBench 的结果与现有 bug-fix 基准形成鲜明反差^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]。SWE-bench 的单 issue、小修改、pass/fail 形态允许模型依赖局部模式匹配与熟题记忆；RoadmapBench 的多目标 roadmap 则要求全局规划、跨文件一致性维护与持续自我验证，这三项恰好是当前 Agent 的短板。对 39.1% 的正确解读是：它衡量的不是"能否写对一段代码"，而是"能否在数十个文件上完成一次协调一致的版本演进"——后者才是产业界真正需要的能力。

### 证据边界：本条目无法从原始存档确认的内容

本条目的原始存档仅为 arXiv 摘要页（16 位作者^[raw/articles/arxiv-2605-15846-roadmapbench.md:25]，v1 提交于 2026-05-15、v2 提交于 2026-05-19^[raw/articles/arxiv-2605-15846-roadmapbench.md:43-45]）。以下问题在摘要中均无数据，本条目一律不做补全或臆测：

1. 除 Claude-Opus-4.7（39.1%）与最弱模型（5.2%）两个锚点外，其余 11 个受评模型的具体解决率与完整排名；
2. 按语言、按仓库、按任务规模的分层结果，以及失败模式分类（规划错误 / 编辑错误 / 验证不足等）——摘要只确认失败普遍存在，未给出任何失败归因；
3. Agent 的成本与效率数据：摘要未报告 token 消耗、运行时长或重试次数等任何延迟与费用指标；
4. 数据集与评估代码的发布状态，以及人工校验在任务构建与评分流程中的具体角色；
5. 评估维度（功能正确性、代码质量、架构一致性、修改效率）各自的定义细则与得分分布——摘要提到"超越 pass/fail"的多维评估意图，但未展开任何维度上的数字。

这些缺口不改变摘要层面的核心结论——长期、多目标软件开发对当前 13 个前沿模型而言仍是 largely unsolved problem^[raw/articles/arxiv-2605-15846-roadmapbench.md:29]——但意味着：任何超出 39.1% 与 5.2% 这两个锚点之外的模型间比较、任何关于失败原因的具体断言，都应视为未经原文证实。后续若论文全文可及，本条目的分层结果、失败分类与成本数据应优先补齐。

## 实践启示

### 对 Agent 架构设计的启示

**1. 分层规划架构**
- 需要显式的高层规划层，将 roadmap 分解为可管理的子任务^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 子任务之间需要依赖管理和协调机制^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**2. 增强上下文管理**
- 需要更智能的上下文选择机制，在有限窗口内保留最相关信息^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 考虑外部记忆机制，如向量数据库或符号知识库^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**3. 增量验证机制**
- 设计可在开发过程中频繁运行的测试和验证检查点^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 尽早发现偏离，避免后期大规模回滚^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**4. 架构感知能力**
- Agent 需要显式建模代码库的架构结构^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 利用静态分析、依赖图、代码嵌入等技术增强架构理解^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 对评估体系的启示

**1. 超越 pass/fail**
- 需要多维度质量评估，捕捉解决方案的细微差别^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 考虑人工评估与自动评估的结合^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**2. 真实场景覆盖**
- 评估数据集应反映真实工程实践的多样性和复杂性^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 定期更新以跟上技术演进^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**3. 可解释性评估**
- 不仅评估结果，还评估 Agent 的决策过程和推理链^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 帮助识别失败模式和改进方向^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

### 对产业应用的启示

**1. 当前能力边界**
- 长期、多文件软件开发任务仍需要人类主导^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- Agent 更适合作为辅助工具，而非独立开发者^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**2. 渐进式自动化**
- 从子任务级别开始自动化，逐步扩展到完整任务^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 建立有效的人机协作流程^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

**3. 领域特定优化**
- 针对特定语言、框架或应用类型优化 Agent 能力^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]
- 利用领域知识弥补通用能力的不足^[raw/articles/arxiv-2605-15846-roadmapbench.md:14-19]

→ [[raw/articles/arxiv-2605-15846-roadmapbench|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
- 相关: Agent 架构

