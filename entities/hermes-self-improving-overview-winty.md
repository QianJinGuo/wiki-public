---
description: Auto-generated placeholder
title: "Hermes Agent 自我改进机制概述"
created: 2026-05-12
updated: 2026-12-12
source: "[[raw/articles/hermes-self-improving-overview-winty|原文存档]]"
type: entity
value: 7
tags: [agent]
review_value: 8
sources: [raw/articles/hermes-self-improving-overview-winty]
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Hermes Agent 自我改进机制概述

→ [[raw/articles/hermes-self-improving-overview-winty|原文存档]] ^[raw/articles/hermes-self-improving-overview-winty.md]

点击上方 前端Q，关注公众号 ^[raw/articles/hermes-self-improving-overview-winty.md]
回复加群，加入前端Q技术交流群
我跟很多做 Agent 的朋友聊过一个话题：Agent 真的能"自我进化"吗？^[raw/articles/hermes-self-improving-overview-winty.md]

大家给的答案多半是：
▸ "可以啊，模型越来越强嘛"
▸ "可以啊，prompt 越调越好啊"^[raw/articles/hermes-self-improving-overview-winty.md]

▸ "可以啊，加点 RAG 不就行了"
听起来好像都对。但你仔细一想会发现，这些都是外部在帮 Agent 变强，不是 Agent 自己在变强。 ^[raw/articles/hermes-self-improving-overview-winty.md]
模型迭代是 OpenAI 的事，prompt 调优是工程师的事，RAG 是知识库的事。Agent 自己呢？它一直在原地，每次任务都从零开始。 ^[raw/articles/hermes-self-improving-overview-winty.md]
Hermes 的"Self-Improving"不一样。它说的是：Agent 自己能从工作中学到东西，自己写下来，自己下次复用，自己持续修补。 ^[raw/articles/hermes-self-improving-overview-winty.md]
整个闭环不依赖人，也不依赖模型升级。
这一篇我把这个闭环拆开讲清楚。

## 先给"自进化"做一个工程定义
同一个用户，让同一个 Agent，在不同时间点做同类任务，后做的明显比先做的更准更快。^[raw/articles/hermes-self-improving-overview-winty.md]

三个关键词：

- 同一个用户：排除 prompt 优化的影响
- 同一个 Agent 实例：排除模型版本升级的影响
- 同类任务：排除任务难度变化的影响
按这个标准，市面上 95% 的 Agent 不算自进化。Hermes 算。^[raw/articles/hermes-self-improving-overview-winty.md]


## 自进化要靠 4 件事配合
第 1 件事：能记住事（Memory）— 事实级别的认知，写到 markdown 文件里，下次自动加载到 system prompt。 ^[raw/articles/hermes-self-improving-overview-winty.md]
第 2 件事：能沉淀做法（Skill）— 操作级别的经验，写成有 step 的 markdown 文件，下次按攻略执行。 ^[raw/articles/hermes-self-improving-overview-winty.md]
第 3 件事：能主动触发学习（Nudge Engine）— 到了某个时间点/事件/轮次，强制提醒"该学习了"。 ^[raw/articles/hermes-self-improving-overview-winty.md]
第 4 件事：能客观地复盘（Review Agent）— 专门 fork 一个独立 Agent 来复盘，它没有完成任务的执念，只看快照判断什么值得记。 ^[raw/articles/hermes-self-improving-overview-winty.md]

## 闭环是怎么转起来的
任务执行 (主 Agent + Trajectory 落盘) → Nudge 触发 (轮数/事件/时间) → Review Agent fork (读 Trajectory，做判断) → 落盘 (Memory 加事实 / Skill 创建或 Patch) → 下次任务 (Prompt Assembly 把 Memory + Skill 拽进 system prompt) → 执行更顺、更快、更准 → 回到任务执行 ^[raw/articles/hermes-self-improving-overview-winty.md]
这是一个真正意义上的反馈环 (feedback loop)。^[raw/articles/hermes-self-improving-overview-winty.md]


## 为什么闭环必须包含"主动触发"
被动学习有个致命问题：用户大多数时候不会反馈。用户的诉求是"把活干完"，不是"教 Agent 怎么干得更好"。 ^[raw/articles/hermes-self-improving-overview-winty.md]
Nudge Engine 解决的就是这件事 —— 不依赖用户反馈，到时间了/轮次了/事件了，Agent 自己提醒自己复盘。 ^[raw/articles/hermes-self-improving-overview-winty.md]

## 为什么"复盘"必须由独立 Agent 来做
主 Agent 自己 review 的偏差："刚才这事我做得不错" → 不学；"刚才那步有点尴尬，先别提" → 不记；"用户没说不满意" → 不改。 ^[raw/articles/hermes-self-improving-overview-winty.md]
独立 Review Agent 没有"我做得好"的滤镜，只看快照不看情绪，唯一任务就是判断"什么值得保存"。 ^[raw/articles/hermes-self-improving-overview-winty.md]

## "进化速度"不是越快越好
Memory 是有上限的，新事实进来要挤旧事实。Skill 是有触发条件的，无关任务不会触发新 Skill。Review Agent 是会"否决"的，没价值的快照不会变成新内容。 ^[raw/articles/hermes-self-improving-overview-winty.md]
好的自进化系统不是"无限学习一切"，是只学真正有复用价值的东西，并且持续修剪。^[raw/articles/hermes-self-improving-overview-winty.md]


## 自进化的"反例"
反例 1：所有对话都进 Memory → 几小时就爆了，模型注意力被无关聊天淹没^[raw/articles/hermes-self-improving-overview-winty.md]

反例 2：让模型 fine-tune 进基模 → 成本巨高，时延巨长，rollback 不可能^[raw/articles/hermes-self-improving-overview-winty.md]

反例 3：用大向量库存历史，每次检索 → 检索精度不够，Skill 不适合用 embedding 召回 ^[raw/articles/hermes-self-improving-overview-winty.md]
反例 4：让用户每次手动告诉 Agent 学了啥 → 用户 99% 不会写^[raw/articles/hermes-self-improving-overview-winty.md]


## 自进化的"加速度"
第 1 周：每完成 5-6 个任务，沉淀 1 个 Skill^[raw/articles/hermes-self-improving-overview-winty.md]

第 2 周：Skill 之间"互相调用"，新 Skill 站在已有 Skill 上构建^[raw/articles/hermes-self-improving-overview-winty.md]

第 3 周：Memory 和 Skill 开始对照，发现过时事实，自动 patch 修订^[raw/articles/hermes-self-improving-overview-winty.md]

第 4 周：Agent 先扫现有 Skill 再看有没有可借鉴的^[raw/articles/hermes-self-improving-overview-winty.md]

学习不是线性的，是复利的。

## 自进化和"模型升级"是两件事
模型升级是 OpenAI/Anthropic 给你的能力上限。自进化是你的 Agent 在你这个特定环境下的"熟练度增长"。 ^[raw/articles/hermes-self-improving-overview-winty.md]
Hermes 不试图改基模，它试图让你这个 Agent 在你这个用户、团队、项目里越来越好用。^[raw/articles/hermes-self-improving-overview-winty.md]


## 我的看法
真正的"自进化"不是一项能力，是一种结构。是由 4 个独立角色 (Memory、Skill、Nudge、Review) 协作出来的反馈环。 ^[raw/articles/hermes-self-improving-overview-winty.md]
每个角色单看都很简单，组合起来才产生"持续变强"的效果。^[raw/articles/hermes-self-improving-overview-winty.md]

Memory ≈ 团队 wiki，Skill ≈ 流程 SOP，Nudge Engine ≈ 周会复盘提醒，Review Agent ≈ 同事 code review。 ^[raw/articles/hermes-self-improving-overview-winty.md]
Hermes 的设计哲学，不是 AI 哲学，是组织学。^[raw/articles/hermes-self-improving-overview-winty.md]


## 深度分析
1. **"自进化"的工程定义是一个三变量对照实验** — 原文没有下哲学定义，而是给出可证伪标准：同一用户 × 同一 Agent 实例 × 同类任务，比较不同时间点的执行质量^[raw/articles/hermes-self-improving-overview-winty.md:24-28]。三个约束各排除一个混淆变量：同一用户排除 prompt 优化的功劳、同一实例排除模型升级的功劳、同类任务排除难度变化^[raw/articles/hermes-self-improving-overview-winty.md:26-28]。"市面上 95% 的 Agent 不算自进化"^[raw/articles/hermes-self-improving-overview-winty.md:29] 由此成为必然推论：多数 Agent 的内部状态在两次任务之间是空白的（无持久化 Memory、无可复用 Skill），测得提升恰好为零。

2. **外部增强与内生学习的分界线：状态由谁写入** — 原文把三种流行答案（模型迭代、prompt 调优、RAG）逐一归因到外部角色^[raw/articles/hermes-self-improving-overview-winty.md:15-19]，其共同点是知识可从外部注入或撤销，Agent 本身没有持久变化——"它一直在原地，每次任务都从零开始"^[raw/articles/hermes-self-improving-overview-winty.md:19]。Hermes 的标准换成状态归属：内容由 Agent 自己提取、自己写、自己复用、自己修补，"整个闭环不依赖人，也不依赖模型升级"^[raw/articles/hermes-self-improving-overview-winty.md:21]。架构含义在于写入主体的转移：RAG 知识库由人维护、更新节奏由人决定，而 Hermes 的 Memory/Skill 由 Review Agent 在任务间隙自动写入修订

3. **四角色架构同时对应认知科学的记忆二分与组织学的职权分离** — Memory 存"事实级别的认知"、Skill 存"操作级别的经验、写成有 step 的 markdown"^[raw/articles/hermes-self-improving-overview-winty.md:31-32]，对应陈述性知识与过程性知识的区分：事实注入 prompt 影响判断，操作经验按步骤影响执行，两者失效模式不同，必须分库。Nudge 与 Review 解决的是非认知问题：Nudge 解决激励错位——"用户的诉求是把活干完，不是教 Agent 怎么干得更好"，触发必须由 Agent 侧的时间/事件/轮次条件自驱^[raw/articles/hermes-self-improving-overview-winty.md:39-40]；Review 解决委托-代理冲突——主 Agent 复盘的三种偏差（做得不错→不学、尴尬→不记、用户没说不满意→不改）是"完成任务"这个目标函数的必然产物，解法是把裁判权交给"没有完成任务的执念、只看快照"的独立 fork^[raw/articles/hermes-self-improving-overview-winty.md:34,42-43]。四者缺一：缺 Memory/Skill 无介质，缺 Nudge 环不启动，缺 Review 沉淀的是自美化噪声。组件映射（Memory≈wiki、Skill≈SOP、Nudge≈周会提醒、Review≈code review^[raw/articles/hermes-self-improving-overview-winty.md:64]）是设计指南而非修辞：每个角色的失败模式与补救机制都能从人类组织照搬。

4. **markdown 落盘是被反例逼出来的介质选择** — 原文用四个反例排除主流替代方案：全量对话进 Memory"几小时就爆了，注意力被无关聊天淹没"^[raw/articles/hermes-self-improving-overview-winty.md:48]；fine-tune 进基模"成本巨高、时延巨长、rollback 不可能"^[raw/articles/hermes-self-improving-overview-winty.md:49]；大向量库"检索精度不够，Skill 不适合用 embedding 召回"^[raw/articles/hermes-self-improving-overview-winty.md:50]；依赖用户手动输入"用户 99% 不会写"^[raw/articles/hermes-self-improving-overview-winty.md:51]。排除逻辑指向介质约束：fine-tune 把经验烧进权重，不可 diff 的介质无法参与需要持续 patch 修订的反馈环；向量检索适合语义模糊的事实召回，但 Skill 是带触发条件的过程性攻略，markdown 恰好满足全部约束：人机共读（用户可审计 Agent 学了什么）、可 diff/可 patch（支持第 3 周的交叉修订）、可按文件粒度注入 system prompt。明文还附赠人在回路的紧急制动：用户可随时手动删改错误的"学习成果"。

5. **节流、否决与遗忘是学习系统的一等公民** — 原文反对"进化速度越快越好"，三道闸门各守一路：Memory 有上限、"新事实进来要挤旧事实"；Skill 有触发条件、"无关任务不会触发"；Review 有否决权、"没价值的快照不会变成新内容"^[raw/articles/hermes-self-improving-overview-winty.md:45-46]。背后的稀缺资源是注意力：system prompt 容量固定，无节制学习反而稀释执行质量——这正是反例 1 的机理。更深一层，"持续修剪"使学习曲线成为带遗忘的动态平衡：知识库始终向"当前环境最有复用价值的内容"收敛，与人类组织的知识管理同构——好的 wiki 不是越写越厚，而是有人持续删过时页面，Review Agent 扮演的正是"编辑部"。

6. **复利动力学的四周路径对应组合性、一致性维护与检索前置** — 第 1 周线性积累（每 5-6 个任务沉淀 1 个 Skill）^[raw/articles/hermes-self-improving-overview-winty.md:53]；第 2 周质变——"Skill 互相调用，新 Skill 站在已有 Skill 上构建"^[raw/articles/hermes-self-improving-overview-winty.md:54]，这是组合性（compositionality），与库复用同构：n 个可组合原语生成远多于 n 的能力，曲线由线性拐入超线性；第 3 周"Memory 和 Skill 对照，发现过时事实，自动 patch 修订"^[raw/articles/hermes-self-improving-overview-winty.md:55]，即跨库一致性维护——事实变了，引用它的 Skill 攻略随之失效，两个库必须交叉修订，这是单一知识库做不到的；第 4 周"先扫现有 Skill 再看有没有可借鉴的"^[raw/articles/hermes-self-improving-overview-winty.md:56]，复用前置到执行之前——从"做完再学"进化到"动手先查"。"学习不是线性的，是复利的"^[raw/articles/hermes-self-improving-overview-winty.md:57] 由此有了机制解释：复利是三个机制在第 2-4 周依次上线的结果。

7. **自进化与模型升级正交，且前者是后者的放大器** — "模型升级是 OpenAI/Anthropic 给你的能力上限，自进化是 Agent 在特定环境下的熟练度增长"^[raw/articles/hermes-self-improving-overview-winty.md:59]，Hermes"不试图改基模，它试图让你这个 Agent 在你这个用户、团队、项目里越来越好用"^[raw/articles/hermes-self-improving-overview-winty.md:60]。自进化沉淀的是环境特定知识——用户偏好、团队工作流、项目的坑——模型厂商永远无法提供。两者相互放大：基模升级后同一份 Skill 被更强的执行兑现得更好；换基模无需迁移学习成果，Memory/Skill 是模型无关的明文文件。而拒绝 fine-tune 的另一半理由正在于此：它把环境知识烧进权重，换基模即归零，明文沉淀却在模型迭代中无损存活——介质可迁移性是生存性需求，而非工程偏好。

## 实践启示## 实践启示
1. **先实现 Trajectory 持久化，再谈自进化** — 在设计任何自进化机制之前，必须先确保任务执行过程能以结构化快照的形式落盘。没有 Trajectory，Review Agent 无快照可读，自进化闭环无法闭合。推荐用 JSONL 文件按"时间戳 + 任务类型 + 执行步骤 + 结果"格式存储每次任务轨迹，这是整个反馈环的原材料。
2. **Nudge Engine 的触发条件要分层设计** — 不要只用单一触发条件，推荐三层：时间驱动（如每完成 3 个任务强制复盘）、事件驱动（如任务失败率超过阈值）、轮次驱动（如连续 5 轮同类任务后触发）。多层触发能避免单一条件失效导致整个学习回路停转，同时也要设计退避机制防止高频任务场景下 Nudge 过于频繁。
3. **Review Agent 必须是独立进程，而非主 Agent 的一个工具调用** — 在工程实现上，Review Agent 应该以完全独立的 Agent 实例运行，有独立的 context window，不继承主 Agent 的 system prompt。只有这样才能真正切断"我做得不错"的自我美化循环。如果只是主 Agent 调用一个 `review()` 函数，两者的利益冲突问题依然存在。
4. **Skill 的检索不用向量数据库，用规则匹配** — 原文明确指出 Skill 不适合用 embedding 召回，原因是 Skill 是有触发条件的过程性知识，而不是事实性陈述。推荐实现方式：用 YAML/JSON 清单注册每个 Skill 的触发条件（任务类型、前置上下文、适用场景），在 Prompt Assembly 阶段用规则引擎匹配，而非向量相似度检索。
5. **给 Memory 容量设定硬性上限，并设计淘汰策略** — 新事实进来必然触发旧事实的挤出，推荐设定 Memory 上限（如最多保留 50 条事实），并让 Review Agent 显式负责淘汰决策而非依赖 LLM 的隐式注意力。淘汰标准：低复用频率、过时、与新事实矛盾。定期运行 Memory 压缩任务，把多个相关事实合并为一个高层面概括。

## 相关实体
- [[entities/hermes-self-improving-loop-winty]]
- [[entities/hermes-9-module-architecture-winty]]
- [[entities/hermes-agent-self-evolving-source-analysis]]
- [[entities/p-ai-pms-guide-to-claude]]
- [[entities/hermes-skill-system-winty]]
