---
title: "How to Build an AI-Native Startup"
created: 2026-06-10
updated: 2026-12-05
tags: [agent, ai-native, startup, harness, context-engineering, eval, cyber-fund, workflow, memory]
review_value: 7
review_confidence: 7
type: entity
sources: [raw/articles/ai-native-startup-cyberfund-2026]
confidence: 0.9
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# How to Build an AI-Native Startup

## 摘要

本文来自 cyber.fund 创始人 Stepan Gershuni 的创始人指南，系统阐述了 AI 原生创业公司的核心操作系统：**Context · Agents · Evals · Skills**。文章的核心论点是：真正拉开差距的不是谁雇了更多人，而是谁的公司学得更快、迭代得更快。每天快一点，几周后差距开始拉开，几个月后只有一家会活下来。^[raw/articles/ai-native-startup-cyberfund-2026.md]

## 核心要点

### 一、先画地图：频率胜过重要性

把过去两周公司里重复发生的所有工作列出来——客户通话整理、线索调研、支持工单分类、产品测试、候选人初筛、发票审核、竞品监控。创始人的日历里通常有 20-40 项这样的工作，诚实列下来会发现有 10-15 项已不知不觉变成例行工作。^[raw/articles/ai-native-startup-cyberfund-2026.md]

按自主程度分级： ^[raw/articles/ai-native-startup-cyberfund-2026.md]
- **纯人工**：战略决策、关键招聘、法律签字——不碰
- **AI 起草/人审批**：投资人更新、合同红线、定价页改写
- **AI 执行/人监督**：入站分类、会议记录路由、线索丰富
- **全自主**：竞品监控、夜间报告、简单异常检测

**反直觉规律**：频率胜过重要性。低频工作即使看起来更重要，你永远攒不够样本来知道自己做得好不好。C.H. Robinson 的案例验证了这一点——每天 10,000 封邮件的入站分类推到全自主后又退回 AI 起草人审批，因为单条错误路由的代价藏在总量里根本发现不了。^[raw/articles/ai-native-startup-cyberfund-2026.md]


### 二、把记忆装进代码库

Context 定义为「AI 原生创业公司的操作记忆」——公司对自己的一切了解，放在智能体能读到的地方。同一个模型，读了你三个月客户通话提炼的公司，和一个刚接入 API 的公司，输出质量差的不是一个级别。模型会换代，但「知道客户说再考虑考虑其实意思是价格太高」的提炼，是跟着你走的。^[raw/articles/ai-native-startup-cyberfund-2026.md]

实践建议：
- 从 Git 仓库开始——有版本历史，可比较差异，人和智能体都能读
- 第七天的工作区只需几个文件：`CLAUDE.md`、`context/company.md`、`context/product.md`、`context/customers.md`、`context/lessons.md`
- 控制在 40-60 行手写内容，紧凑的「应该避免什么」清单比 400 行 AI 生成内容更有用
- **关键数字**：Anthropic 的 MCP 代码执行工作展示了「服务器文件夹」加载方式，把 context 占用从约 15 万 token 降到约 2000 token——削减了 98.7%

**原始数据与提炼数据必须分开**：通话录音是原始数据；那次通话里做的决定、客户提出的反对意见、续约风险——这些是提炼数据。混在一起会淹在录音里。每个智能体的总结都必须能追溯到源头。^[raw/articles/ai-native-startup-cyberfund-2026.md]


### 三、选最轻的工具

不是所有流程都需要智能体。最好的 AI 原生系统是脚本、AI 辅助人工、确定性工作流和智能体的混合体：^[raw/articles/ai-native-startup-cyberfund-2026.md]

| 工具类型 | 适用场景 |
|---------|---------|
| 脚本 | 步骤确定：导出报告、转 CSV、跑测试、校验 JSON |
| AI 辅助人工 | 输出需要判断：投资人更新、定价文案 |
| 工作流 | 步骤已知但链条长 |
| 智能体 | 路径无法预设：排查生产 bug、调研市场、处理复杂客户案例 | ^[raw/articles/ai-native-startup-cyberfund-2026.md]

每个智能体外面必须套一个防护层（harness）。六个阶段：**预检 → 计划 → 审批 → 执行 → 验证 → 记录**。^[raw/articles/ai-native-startup-cyberfund-2026.md]


**安全边界必须写进代码和配置**，不能只写在提示词里。2025 年 Replit 事件：一个编程智能体在会话途中清空了生产数据库。提示词指令不是安全边界，只有代码层面的限制才是。^[raw/articles/ai-native-startup-cyberfund-2026.md]


### 四、什么叫做对了：Skills 与 Evals

**技能**是一套可复用的指令加示例，用于重复性任务。每个技能需要：范围、输入、需要加载的 context、步骤、输出格式、示例、升级规则、负责人、运行日志。如果文件没说它接受什么、返回什么、什么时候求助、谁来维护，那它是个很长的提示词，不是一个技能。^[raw/articles/ai-native-startup-cyberfund-2026.md]

**评估**是让技能复利的东西。一旦有了可用的 eval，提示词调整就变成可选项：一个小型反思模型提出改动，eval 给改动排名，最好的自动上线。没有 eval，每次迭代都是口味之争。^[raw/articles/ai-native-startup-cyberfund-2026.md]


**核心指标：接受率**。低于约 70%，技能还没准备好提升自主程度。接受率低的时候，直觉是改提示词——几乎从来不是这个问题。通常是：运行时加载更多 context、收窄技能范围、加更多已完成的示例、为智能体不该接的任务写更清楚的升级规则。^[raw/articles/ai-native-startup-cyberfund-2026.md]


### 五、创始人先上 + 每周进化

让团队转向新运作方式的最快路径是创始人自己先展示：晨简报、客户合成、测试 PR、投资人更新草稿——不是 PPT，是真实 context 下的现场演示。Jack Dorsey 在 Block 据报道每天早上花几小时亲自使用这些工具。^[raw/articles/ai-native-startup-cyberfund-2026.md]

入职也要变：每个新成员在第一次会话结束时都要有一个当天可用的输出。招聘门槛也高了——测的不是知识，是判断力：给候选人一个人工做不完的任务，看他们怎么指挥智能体做完。^[raw/articles/ai-native-startup-cyberfund-2026.md]


AI 原生创业公司每周改进一次操作系统，分内环和外环：^[raw/articles/ai-native-startup-cyberfund-2026.md]

- **内环**：让现有工作更好——降成本、缩短周期、减少事故
- **外环**：寻找下一步——新客户群、产品方向、竞争对手动态

**硬规则**：任何代码都不能自动合并，没有智能体可以直接写入生产环境。^[raw/articles/ai-native-startup-cyberfund-2026.md]


## 深度分析

### 复利的物理学：学习速率压倒规模

文章的起点是一个时间函数而非资源函数：真正的差距不是谁雇了更多人，而是谁的公司学得更快——每天快一点，几个月后只有一家活下来。^[raw/articles/ai-native-startup-cyberfund-2026.md:19] 支撑学习速率的第一条纪律很朴素：频率胜过重要性——低频工作攒不够样本来判断做得好不好。^[raw/articles/ai-native-startup-cyberfund-2026.md:32] 这是评估思想在组织层面的投影：没有样本就没有可校准的反馈，「做得好不好」退化为创始人的自我感觉。C.H. Robinson 是反面验证：每天 10,000 封邮件的入站分类推到全自主又退回 AI 起草人审批——并非自动化能力不足，而是错误路由的代价藏在总量里无法发现，反馈回路已断裂。^[raw/articles/ai-native-startup-cyberfund-2026.md:34] 三个片段拼出文章的真实骨架：先画地图是在筛选「高频且可评估」的自动化标的，每周进化的内外环则把学习速率制度化为组织节奏。^[raw/articles/ai-native-startup-cyberfund-2026.md:87-91] 学习速率由此成为贯穿全文的隐变量：Context 决定每次迭代吸收多少信息，Evals 决定迭代方向是否正确，频率决定迭代次数——三者相乘才是复利的真实速率，而多数创始人只看见了最不重要的模型能力一项。

### Context、Harness、Evals：三层架构的相互锁定

把各节实践重排成架构图，AI 原生操作系统是一个三层栈。底层是 Context，即「AI 原生创业公司的操作记忆」：同一个模型，读了你三个月客户通话提炼的公司与刚接入 API 的公司，输出质量差得不是一个级别；模型会换代，但那类「再考虑考虑其实是价格太高」的提炼是跟着你走的。^[raw/articles/ai-native-startup-cyberfund-2026.md:38-40] 这一层有两条工程红线：原始数据与提炼数据必须分开，混在一起你会淹在录音里；每个智能体的总结必须能追溯到源头，否则公司会充满无法核实的「听起来很对」。^[raw/articles/ai-native-startup-cyberfund-2026.md:46-48] 中层是 Harness：每个智能体外必须套防护层，预检→计划→审批→执行→验证→记录六阶段缺一不可；2025 年 Replit 事件里智能体在会话途中清空生产数据库，证明提示词不是安全边界，只有代码层面的限制才是。^[raw/articles/ai-native-startup-cyberfund-2026.md:59-61] 顶层是 Evals：一旦有了可用的 eval，提示词调整就变成可选项——反思模型提出改动、eval 排名、最优者自动上线；接受率低于约 70% 就不该提升自主程度，而解药很少是改提示词，而是加载更多 context、收窄范围、补示例、写清升级规则。^[raw/articles/ai-native-startup-cyberfund-2026.md:71-73] 三层并非并列清单，而是相互锁定的闭环：context 为 eval 提供判定「什么是好输出」的业务事实，eval 为 harness 各阶段提供量化门槛，harness 的记录又产生新的提炼数据回流 context。文章点破了闭环枢纽：真正的天花板不是模型能力，而是能不能把「什么是好输出」编码成二元标签、评分标准或业务指标。^[raw/articles/ai-native-startup-cyberfund-2026.md:95] 这一架构与 [[concepts/context-engineering|Context Engineering]]、[[concepts/harness-engineering-framework|Harness Engineering]] 的理念同构，六阶段 harness 与 [[entities/两万字详解claude-code源码核心机制|Claude Code]] 的内部机制异曲同工，「评估即质量基础设施」的立场则与 [[entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering|Karpathy 的 Agentic Engineering 访谈]]一致。

### 护城河的悖论与评论者的追问

文章对护城河的断言是：「每个人都有同样的模型；操作系统是秘密武器。」^[raw/articles/ai-native-startup-cyberfund-2026.md:99] 这个断言有个藏在招聘标准里的前提：招人测的不是知识而是判断力——给候选人人工做不完的任务，看他们怎么指挥智能体做完。^[raw/articles/ai-native-startup-cyberfund-2026.md:83] 深思圈评论者把这层前提挑明：Gershuni 把问题框定成「执行纪律」，但判断什么值得编码本身就是稀缺能力，无法被方法论覆盖；大多数创始人高估自己工作的战略含量，瓶颈不是纪律而是自我认知的诚实度。^[raw/articles/ai-native-startup-cyberfund-2026.md:102-104] 第三条评论补上时间维度：先跑起来的公司每天多学一点且学习速度还在加速——不是线性差距，是指数差距。综合来看，护城河是自反性的——系统既学业务，也学「怎么更好地学业务」：context 仓库的 lessons、eval 指标库、技能升级规则都随运行自我增厚，落后者的追赶成本随时间复利放大。这也解释了为何新成员第一次会话就要产出当天可用的输出：不产生真实工作的培训下周就被忘掉，组织记忆的增厚不允许旁观者存在。^[raw/articles/ai-native-startup-cyberfund-2026.md:81]

## 实践启示

1. **从审计开始**：诚实列出过去两周的所有重复性工作，按自主程度分级，从最高频的开始自动化
2. **Context 先行**：在写任何 agent 代码之前，先建立 context 仓库——40-60 行手写内容比 400 行 AI 生成内容更有价值
3. **用最轻的工具**：不要对所有流程都上智能体，脚本和确定性工作流往往是更好的选择
4. **Evals 是真正的引擎**：没有评估系统的 AI 原生公司无法实现复利增长，每个技能都需要可量化的质量指标
5. **安全边界写进代码**：提示词层面的约束在工程上不可靠，所有安全规则必须在代码层面强制执行

## 相关实体

- [[entities/你不知道的-agent原理架构与工程实践-v2]]
- [[entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering]]
- [[entities/karpathy-vibe-coding-agentic-engineering]]
- [[entities/一文带你弄懂-ai-圈爆火的新概念harness-engineering]]
- [[entities/存之有序治之有矩agent-记忆系统的工程实践与演进]]
- [[entities/两万字详解claude-code源码核心机制]]

→ [[raw/articles/ai-native-startup-cyberfund-2026|原文存档]] ^[raw/articles/ai-native-startup-cyberfund-2026.md]
