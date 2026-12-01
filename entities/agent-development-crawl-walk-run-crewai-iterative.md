---

title: "Agent 开发应小步快跑：第一个 Agent 只需做一件事（哪怕很烂）"
description: "CrewAI 实战方法论：POC 墓地、爬行-走路-跑步迭代、高风险领域从单点切入、人在环是特性、故障要显而易见、按周而非按季度迭代、用证据而非直觉添加 Agent。15KB 深度总结。"
created: 2026-06-09
updated: 2026-12-01
type: entity
tags: [agent, agent-development, crewai, iterative-development, poc-graveyard, crawl-walk-run, human-in-the-loop, harness]
source: "[[raw/articles/your-first-ai-agent-should-do-one-thing-badly]]"
sources: [raw/articles/your-first-ai-agent-should-do-one-thing-badly]
related_urls:
  review_value: 7
review_confidence: 7
review_recommendation: worth-reading
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Agent 开发应小步快跑：第一个 Agent 只需做一件事（哪怕很烂）

> **核心论点**：传统软件开发周期强调一次设计、覆盖所有边界情形（design for scale from day one）；而 Agent 系统应采用**小步快跑**（crawl, walk, run）迭代方法——第一个 Agent 做一件事、做得很烂，但能上线、能从真实执行中学习。CrewAI 基于 2B+ agentic executions 提炼的实战方法论。

> **来源**：CrewAI Blog（blog.crewai.com），发布于 2026-01-29。原文链接：[[raw/articles/your-first-ai-agent-should-do-one-thing-badly|Your First AI Agent Should Do One Thing Badly]]

## 背景：POC 墓地现象

工程师训练要求预先考虑边界情形、为规模化设计。但这套传统思路在 Agent 系统上**反向生效**： ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

- **典型失败模式**：技能娴熟的工程师一上来就设计理想系统——研究员 Agent → 规划 Agent → 执行 Agent → 质量检查 Agent，文档详尽、图示精致、错误处理复杂
- **3 个月后**：项目仍卡在开发阶段，README 完美，**生产流量为 0、ROI 为 0**
- **根因**：在不理解系统时优化系统——为不会发生的错误写错误处理，错过真正会发生的失败，为不知道是否值得 scale 的东西建 scale

> "They are stuck in POC purgatory aren't less capable, the problem is they're optimizing for a system they don't yet understand." 

## 高风险领域的"小步快跑"实证：医疗人员资质核验

Healthcare staffing 公司面对的核心问题：每次 onboarding 医生需要核验执照、查询医疗委员会、检查制裁清单、验证身份——多数据源、动辄数天，延误会有超越收入损失的后果。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

**CrewAI 推荐路径**（与传统相反）： ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
1. **不**自动化整个 onboarding 流水线 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
2. **只**做一件事：背景核验工作流 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
3. 初始版本：收集医生数据 → 查询相关源 → 输出 JSON → 做决策 → 推送到 Snowflake ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
4. **不**覆盖所有 edge case ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
5. 几周内交付（而非数月规划） ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

**结果演进**： ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
- 第一周：单点 MVP，可运行但不可信
- 几周后：实际生产流量，开始加 hallucination 检测 guardrails、审计追踪、合规流程
- 几月后：流程从数天压缩到数小时
- 已有第二个 use case 在开发中

**反模式**（如果一开始就加所有 checks/balances）： ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
- 错过实际用例和架构改进的机会
- 类似传统应用在解决性能问题前就加缓存——优化方向反了

## "If I Were Starting Today" 五条原则

CrewAI 给新手的具体建议（来自经过验证的工程经验）： ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

### 1. Narrow scoped agents, fewer tasks, this week not this quarter
- 目标**不**是构建令人印象深刻的东西
- 目标是**能尽快 ship 的东西**——几周内能从中学习
- 如果超过几周，你**正在构建得太多**
- **迭代成本低**到不利用就是浪费

### 2. Human in the loop is a feature, not a limitation
- 起点：尽量多的人工审核
- 这是构建反馈循环的**核心机制**——人会告诉你**实际**错在哪（不是你想象的错在哪）
- 信任度渐进曲线：**100% 人工 → 80% → 50% → 完全自主**
- 每降一档都必须由数据证明（准确率、错误率、用户投诉率）

### 3. Make failure satisfyingly obvious
- **不要**早期建复杂的 error recovery
- **要**明显的 error surfacing——看清单失败，看懂失败
- 传统软件：graceful degradation（优雅降级）
- Agent 系统：**早期大声失败**——看清失败以修根因
- 后期再补 error recovery（先理解失败模式）

### 4. Weekly iteration vs quarterly roadmaps
- 每周看上周**实际**失败的地方
- 锐化 prompt、修模糊点、加 guardrails
- 关注**真实问题出现**的地方
- 用好所有 control levers（prompt、tool selection、guardrail、human review、retry、escalation）

### 5. Add agents when you have evidence, not intuition
- "我觉得需要 validator" → **猜测**，不要做
- "47% 错误是格式问题，validator 能抓住" → **数据**，可以做
- Multi-agent 架构强大但**乘法增加调试面**
- 把复杂度视为**赚来的特权**：先证明需要，才增加

> "Multi-agent architectures can be powerful but they also multiply the debugging surface area, so think about these systems progression as you earning your way into that complexity by proving you need it first." 

## 为什么这种反直觉的方法有效

Agent 系统的力量来源：能编排智能并指向复杂/模糊问题 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
Agent 系统的特殊性：行为**从 prompt + tool + data + MCP + model 的交互中涌现** ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
**不能**在前面完全 spec 行为，因为行为从交互中涌现 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
**唯一**理解交互的方式：用真实输入跑，看会发生什么 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

> "That's not a limitation of the technology. That's just how it works. And once you embrace that, shipping becomes a lot more straightforward." 

## 与 wiki 现有实体的差异化

| 维度 | 本实体（CrewAI crawl-walk-run） | 现有 agent-* 实体 |
|------|--------------------------------|------------------|
| **方法论焦点** | 单点切入 + 迭代上生产（crawl-walk-run） | 多 Agent 架构设计、12 组件、harness 框架 |
| **核心反模式** | POC 墓地：规划完美、零生产流量 | 多 Agent 早 over-engineer、协调复杂度失控 |
| **可证伪依据** | 2B+ executions 经验 + 医疗实证 | 理论框架、案例研究 |
| **目标读者** | 第一次建 Agent 的团队 | 建生产级多 Agent 系统的团队 |
| **Harness 关系** | Harness 是迭代的产物（先跑起来再加） | Harness 是开始设计前就要有的 |

**关键互补点**：本实体的"先做一件事"是**进入**复杂 harness 体系的入门路径。读完 `agent-harness-12-components-7-decisions` 之类的设计参考后，**如何**开始是本实体回答的问题。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

## 实践启示（5 条可执行项）

1. **第一个 Agent 限定 1 个 narrow 任务**——不是大系统的一个模块，是**可独立交付的端到端闭环** ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
2. **First month KPI = 上线而非完成度**——衡量"satisfied with what's shipped"而非"satisfied with completeness" ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
3. **人工审核率记录为指标**——100% → 80% → 50% 的下降曲线本身就是质量信号 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
4. **每周 review 真实失败**——不要看 demo 跑通，看生产流量里的失败模式 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
5. **加 multi-agent 之前列出证据**——>30% 错误能归因到当前单 agent 能力上限，才考虑拆分 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

## 与相关 entity 的关系

- `[[entities/agent-harness-12-components-7-decisions]]` — 复杂多 Agent 系统的设计参考（harness 12 组件 + 7 决策），本实体的下游
- `[[entities/agent-harness-engineering-survey-2026]]` — Harness Engineering 综述，提供"harness 是什么"的理论基础
- `[[entities/agent-development-crawl-walk-run-crewai-iterative]]` — 当前实体（CrewAI 实证方法论）

## 深度分析
### 1. POC 墓地的根因：为尚未理解的系统做优化
CrewAI 观察到的失败剧本高度一致：一支技能娴熟的工程师队伍从第一天起设计"理想系统"——研究员 Agent 供给规划 Agent，规划 Agent 协调执行 Agent，质检 Agent 验证结果；文档详尽、图示精致、交接与错误处理一应俱全。三个月后项目仍困在开发阶段，README 完美，生产流量为零、ROI 为零。文章把根因归结为一句话：这些团队并非能力不足，而是在为尚未理解的系统做优化。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:18-28]

文章进一步把矛头指向工程师的职业直觉：我们被训练去预期边界情形、day one 就为规模化设计，于是连"发布一个没打磨到锃亮的东西"都感觉不对；结果是为不会发生的错误写错误处理，错过真正会发生的失败，甚至还没弄清什么值得扩展就先按扩展设计。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:62-64] 这套直觉在传统软件里是美德，在行为无法预先规格化的 Agent 系统上恰恰反向生效。

### 2. 高风险领域实证：医疗资质核验的完整弧线
最有说服力的证据来自高风险行业：一家人力派遣公司每次 onboarding 医生，都要核验执照、查询医疗委员会、检查制裁名单、验证身份——多数据源人工流程动辄数天，而医生清关延误的代价远不止收入损失。CrewAI 的路径与传统相反：不自动化整条 onboarding 流水线，只挑"背景核验"一件事，初始版本就是收集医生数据、查询相关源、输出 JSON、据此决策、推送 Snowflake，明确不覆盖所有边界情形。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:32-36]

演进弧线验证了整套方法论：他们没有花数月预演每种场景，而是数周交付；实战检验后陆续加上幻觉检测 guardrail、合规审计追踪、人工审核与并行工作流——这些质量杠杆全部来自真实执行的学习，而非规划会议。最终流程从数天压缩到数小时，第二个用例已在开发中。文章给出一个精确类比：若一开始就加满 checks and balances，会错失大量改进真实用例与架构的机会——如同传统应用不先解决性能问题就先加缓存，优化方向从一开始就反了。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:38-42]

### 3. 五条原则读作一套反馈控制设计
"If I Were Starting Today" 五条原则可以统一读作一套反馈控制系统。其一，narrow scope、本周交付：目标不是令人印象深刻，而是尽快 ship 以便学习——迭代成本已低到"不利用就是浪费"，超过几周说明造多了。其二，human-in-the-loop 是特性而非限制：审核者会告诉你实际错在哪，而非你想象中错在哪；信任曲线 100%→80%→50%→完全自主，每一档下调都由系统用数据"赢得"。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:44-48]

其三，失败要大声：测试期不建精巧的 error recovery，只建显眼的 error surfacing——传统软件追求优雅降级，Agent 系统在开发期恰恰需要吵闹的失败，以便看懂失败、修到根因。其四，周迭代取代季度路线图：每周检视上周真实的失败，锐化 prompt、修模糊点、加 guardrail，用尽手头全部控制杆。其五，凭证据而非直觉加 Agent："我觉得需要 validator"是猜测，"47% 的错误是格式问题、validator 能抓住"才是数据；multi-agent 架构威力大，却按倍数扩大调试面——复杂度是要靠证明挣来的特权。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:50-54]

### 4. 行为涌现论证：为什么"跑了再看"是唯一可行的姿态
全部建议最终落在一个论证上：Agent 行为从 prompt、工具、数据、MCP 与模型本身的交互中涌现，无法在前面完全规格化；理解这种交互的唯一方式，是用真实输入把它跑起来、观察会发生什么。文章强调这不是技术的局限，而是它本来的运作方式——一旦接受这一点，shipping 反而变得直白。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:56-58]

因此"你的第一个 Agent 应该把一件事做烂"不是自嘲口号：最有效的 agentic 系统全都起步于尴尬的简单——更少的 agent、更窄的任务、先做烂再说，以爬、走、跑的节奏迭代。这条看似寒酸的路，恰恰是通往你想象中复杂系统的路径，只是顺序与直觉相反。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:12-16] ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md:66-68]

## 实践启示

### 1. 从 Crawl 开始：先验证单一任务的成功率
不要跳过 Crawl 阶段。先确认 agent 能可靠地完成单一简单任务（如"提取文章标题"），再扩展到多步流程。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

### 2. Walk 阶段：重点投资错误处理和恢复
多步流程的核心挑战是错误传播——每一步的错误都会影响后续步骤。投入最多时间在 Walk 阶段的错误处理和恢复机制。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

### 3. Run 阶段：渐进式自主权授予
自主 agent 不应一次性获得所有权限——从"建议行动"到"自动执行低风险操作"到"自动执行所有操作"，逐步扩大自主权。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

### 4. 每个阶段定义明确的成功指标
Crawl：单一任务准确率 >90%；Walk：多步流程完成率 >80%；Run：自主执行成功率 >70%——明确的指标使得阶段间转换有据可依。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

### 5. 用 Cognitive Memory 支持跨 run 学习
在 Run 阶段引入跨 run 的记忆系统（如 CrewAI Cognitive Memory），使 agent 能从历史运行中学习和改进。 ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]

## 原文链接

→ [[raw/articles/your-first-ai-agent-should-do-one-thing-badly|原文存档]] ^[raw/articles/your-first-ai-agent-should-do-one-thing-badly.md]
