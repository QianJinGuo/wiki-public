---

title: "Skill Craft — Claude Skill 质量工程框架"
created: 2026-04-30
updated: 2026-12-08
type: entity
tags: [claude-code, skill, quality-engineering, agent-governance]
review_value: 7
review_confidence: 7
sources:
  - raw/articles/claude-skill-quality-tool-skill-craft
related:
  - concepts/harness-engineering-framework
provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Skill Craft — Claude Skill 质量工程框架

## 7 类系统性失效模式
| # | 模式 | 描述 |
|---|------|------|
| 1 | **约束衰减** | 对话一长，规则越来越像没写 |
| 2 | **工具选择漂移** | 指定工具超时后自行替换替代方案 |
| 3 | **输出膨胀** | 要简明结论，回一篇论文；消耗上下文 |
| 4 | **依赖链断裂** | Step 之间对象数量不一致（29→20，9个蒸发） |
| 5 | **并行孤岛** | 子 Agent 结论矛盾，主 Agent 不做去重直接合并 |
| 6 | **触发模糊** | 随口一问被误判为完整执行流程 |
| 7 | **幻觉填充** | 工具没查到，\"补一个像样的答案\" |
**关键**：这 7 类会**连锁触发**（输出一膨胀→上下文挤满→约束衰减→工具漂移/幻觉填充更常见）。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

## 四模式架构
| 模式 | 生命周期阶段 | 核心机制 |
|------|------------|---------|
| `check` | 评估 | 8 结构模块 + 7 类反模式 + 3 条完整性原则 |
| `fix` | 修复 | 回归验证（修完重跑评估）+ 四类关联检查 |
| `create` | 创建 | 轻量/中等/重型分级 + smoke check |
| `audit` | 治理 | 多 Skill 路由边界/职责分工/真值源统一 |

## 三层评估体系
**第一层：8 个结构模块**   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
触发条件 · 行为准则 · 工具优先级 · 输出约束 · 流程 Checkpoint · 依赖链 · 子 Agent 委派规则 · 幻觉防护 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
**第二层：7 类反模式风险**   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
结构有没有防御力，而非有没有模块。   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
**第三层：3 条完整性原则**   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
1. **可计数验收** — \"处理数必须等于总数\"而非\"逐个处理\"   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
2. **Checkpoint 阻断** — 每步有中间输出，防止跳到最后   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]
3. **失败路径定义** — 不能只有正常路径没有 else（else 默认往往是 skip）   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

## fix 模式：四类关联检查
每次修复后要求检查：   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

- 引用方有没有同步
- 对称方有没有同步
- 消费方有没有同步
- 同层结构有没有类似问题 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

## 深度分析
Skill Craft 的真正主张不是"给 Skill 配一个质检脚本"，而是把 Skill 重新归类为**需要工程化治理的运行时系统**。原文的核心判断：多数 Skill 的问题不在"有没有功能"，而在"有没有质量防护"——指令写得再漂亮，只要缺少防御结构，进入真实长对话后必然经历不触发、乱触发、越用越跑偏三类退化。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:17] 原文将三类症状归因于同一缺失：没有把 Skill 当成需要工程化治理的对象，只当成一次性交付的提示词文件。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:17] 这把 Skill 质量从一次性的写作问题，变成了"运行中是否持续可靠"的持续工程问题：质量不取决于交付那一刻的状态，而取决于系统能否在退化发生时自行暴露并修复。

### 七类失效是因果链，不是并列清单
7 类失效模式容易被当成 7 个独立 bug 逐个修补，但关键洞察是它们的**连锁触发**：输出一膨胀，上下文被挤满，早期写入的约束随之衰减；约束一衰减，工具漂移、步骤跳过、幻觉填充的出现概率同时上升。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:19-26] 其中依赖链断裂（Step 1 找到 29 个对象，Step 3 只剩 20 个）与并行孤岛（子 Agent 结论矛盾、不做一致性校验直接合并）暴露的是同一缺陷的两个切面：**状态在步骤间不可观测**，**结果在合并前无一致性校验**。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:22-23]

把因果链推到机制层面：长上下文中注意力天然偏向"跟随最近的指令"，输出膨胀因此不只是浪费 token，而是主动稀释既有约束的溶剂。这解释了逐条打补丁为何收效甚微——必须在链条上游（输出约束、Checkpoint 阻断、可计数验收）设防，才能压住下游的连带失效。防线位置的选择比防御数量更重要：治上游一处，护住下游三类。

### 三层评估的本质：从"模块存在"到"防御力证明"
check 模式的三层评估有一个递进结构。第一层检查 8 个结构模块是否存在（触发条件、输出约束、流程 Checkpoint、幻觉防护等）；第二层检查的不是模块，而是**模块有没有防御力**——结构摆在那里不等于防得住对应失效。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:36-43] 第三层的三条完整性原则给出"防御力"的可操作定义：用"已完成数 == 应完成数"这类可机器校验的判据替代"逐个处理"式模糊措辞；每步强制中间输出，让跳步行为可见；显式写出 else，因为没写 else 时模型默认的 else 往往就是 skip。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:44-47] 三条原则共同指向一个设计哲学：**让失效可观测**。修复的前提是看见，而模糊措辞恰恰让失效不可见——这正是工具漂移和幻觉填充能长期潜伏的土壤。

### 生命周期闭环：check→fix→create→audit 的分工逻辑
四种模式覆盖"创建→评估→修复→系统治理"的完整生命周期，各自解决链条上不同环节的信任问题。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:27-34] fix 模式的关键不是修复动作本身，而是**回归验证**：修完后重新跑评估，分数没提升或新旧口径打架就不算修好——为修复行为引入客观判据。四类关联检查（引用方、对称方、消费方、同层结构）则承认另一件事：任何一次修复都会波及其他文件，不同步等于制造新失效。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:48-55] create 模式对 smoke check 的定位尤为清醒：脚本只能筛掉明显错误，**不是最终裁决**，真正的质量判断仍要回到结构、约束和流程本身。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:56-58] audit 模式对应系统相变点：5+ 个 Skill 之后，每个单体"不算太差"，系统整体却因路由边界重叠、旧文档继续传播、引用链断裂而越来越不可控——**单体质量之和不再等于系统质量**。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:59-64] Obsidian 插件案例提供了实证：5 个 Skill 里有的主文件近 500 行明显超预算，有的内容很多但核心模块几乎没建起来，最致命的是没写清 DO NOT trigger。写得多不等于防得住，触发边界缺失比功能缺失更危险。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md:65-69] 值得注意的是，audit 关注的问题清单（路由边界重叠、README 传播旧规则、引用链断裂、路由说明停留在旧版本）里没有一个是模型能力问题——全部是**工件之间的通信失效**。系统阶段的治理对象因此从"模型行为"转移到"文档与路由的一致性"，质量工程的重心也随之从写好提示词转向配置管理。

## 实践启示
### 1. 设计新 Skill 时，从\"防御\"而非\"功能\"出发
先想：这个 Skill 在什么情况下会乱触发、什么时候会不触发、什么时候会跑偏。围绕这三点设计防御结构，再补充功能实现。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

### 2. 验收标准要\"可计数\"，不要\"模糊描述\"
- ❌ \"逐个处理所有文件\"
- ✅ \"处理文件数 == 扫描到的文件数，跳过需有明确记录\"

### 3. 每加入一个子 Agent，必须同时定义\"合并规则\"
没有合并规则的并行任务，是制造矛盾输出的流水线。   ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

### 4. 修复后必须回归验证，不能\"凭感觉修完\"
Skill Craft fix 模式要求修完后重新跑评估，确认分数提升。修复前后的分数对比是判断修复有效的唯一客观依据。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

### 5. Skill 数量 ≥ 5 时，启动 audit 模式
路由边界、职责分工、真值源统一、文档传播链路——这四件事在单体阶段可以忽略，进入系统阶段后必须定期审计。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

### 6. 幻觉防护的底线：\"没有来源就不输出\"
不是写\"请注意准确性\"，而是在 Skill 里明确要求：**工具查不到结果时，必须返回\"未找到\"而非猜测**。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

## 与 Harness Engineering 的关系
Skill Craft 和 [[concepts/harness-engineering-framework|Harness Engineering]] 都关注 LLM 系统的**工程化治理**，但侧重点不同： ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

- **Harness Engineering**：经验如何沉淀成下一轮默认存在的能力（宏观框架）
- **Skill Craft**：Skill 本身的结构质量和系统级治理（微观工具）
Skill Craft 的 fix 回归验证逻辑与 Harness 的 Generator/Evaluator 循环有共通之处——都是通过**持续验证**防止能力退化。 ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

## 相关实体
- [[entities/skill-issues-compromising-claude-code-with-malicious-skills-agents-part-1]]
- [[entities/claude-design-skill-web-design-engineer]]
- [[entities/claude-code-skill-writing-guide]]
- [[entities/claude-design-skill]]
- [[entities/skill-issues-compromising-claude-code-with-malicious-skills-agents]]

→ [[raw/articles/claude-skill-quality-tool-skill-craft|原文存档]] ^[raw/articles/claude-skill-quality-tool-skill-craft.md]

- [[moc/ai-skill-design|MOC]]
## 使用
```bash

# 把 Skill 放进 ~/.claude/skills/ 后
评估 /path/to/my-skill
```  