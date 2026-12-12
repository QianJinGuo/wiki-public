---
title: "Flow2Spec：开发过程自然长出知识图谱的 Agent 工程框架"
created: 2026-07-01
updated: 2026-12-10
type: entity
tags: [flow2spec, ctrip, knowledge-graph, agent, structured-knowledge, routing-protocol, intent-recognition, open-source]
sources: [raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026]
review_value: 9
review_confidence: 9
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Flow2Spec：开发过程自然长出知识图谱的 Agent 工程框架

携程（Lands）开源的 Flow2Spec 是一个让项目在开发过程中自然长出知识图谱的 Agent 工程框架。核心设计：知识库不是一个大文档而是一套路由协议，Agent 通过 manifest→matcher→topic→dependencies→docs 的渐进式路径获取精确上下文，每次开发产生的新知识通过 f2s-kb-distill/f2s-kb-sync 反哺回知识库，形成知识演进闭环。   ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]

## 核心洞察

### 「上下文越多 Agent 越笨」悖论与 Flow2Spec 的解法

Flow2Spec 直面一个根本矛盾：你希望 AI 多了解项目，但上下文越多，它越容易读不完、读偏、忘掉重点。传统方案不断加规则（先读这个、再读那个、这个不能改），最后上下文变成膨胀的说明书。 ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]

Flow2Spec 的解法是**把知识从扁平文档变成有边有路由的图**：不是让 Agent 一次读更多，而是让 Agent 每次只拿该拿的知识，并在依赖链上确保不遗漏前置约束。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]


### 知识路由协议：manifest→matcher→topic→dependencies→docs

Flow2Spec 对知识库暴露的不是"文件"，而是"怎么找到正确知识"的接口：^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]


1. `manifest-routing.json` — 告诉 Agent 有哪些主题
2. `matchers/*.json` — 告诉 Agent 这个需求可能命中哪些主题 ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]
3. `topics/*.md` — 给 Agent 短摘要和硬约束
4. `topicDependencies` — 告诉 Agent 哪些前置规则必须一起读
5. `stock-docs/` / `req-docs/` — 只在需要时下钻

### 渐进式读取四步：match → expand → verify → act

1. **match**：先读 manifest，按任务缩小候选范围 ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]
2. **expand**：topicDependencies 展开依赖主题
3. **verify**：确认覆盖度、缺依赖、是否需要反问
4. **act**：确认可执行后才进入实现

### 知识从开发过程中长出而非预先建设

Flow2Spec 不要求先做大规模文档工程。知识在使用过程中自然生长：init 空骨架 → 生成架构说明 → Agent 按现有知识路由 → 实现后同步确认事实回知识库。知识是需求澄清→技术方案→代码实现→修复→知识同步→提交过程中逐步长出来的。 ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]

### 五层约束系统

入口层（读取顺序）→ 配置层（先读开关）→ 路由层（先读 manifest）→ 技能层（前置检查）→ 门禁层（checklist/知识检查/知识覆盖检查）。目标不是完全消除遗忘，而是让"绕过规则"在每个阶段都更难发生。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]


## 与现有知识库的关联

- [[entities/hermes-agent|Hermes Agent]] — Flow2Spec 的 .Knowledge/ 路由协议与 Hermes 的 Skill 系统形成互补：Hermes 管理 Agent 能力单元（Skills），Flow2Spec 管理项目层面的知识路由和开发流程
- [[entities/skill-design-patterns|Skill 设计模式]] — Flow2Spec 的 f2s-* 命令本质上是预定义的 Skill，但其知识路由协议是比 Skill 更高一层的组织抽象
- [[entities/skill-system-design-taobao-technology-2026|AI Agent Skill 系统设计：淘宝技术工程实践]] — Flow2Spec 的 HARD-GATE 等价物是五层约束，前向测试等价于 verify 步骤
- [[entities/loop-engineering-addy-osmani-challengehub|Loop Engineering]] — Flow2Spec 的开发闭环（req→clarify→tech→kb→code→sync→commit）是 Loop Engineering 在产品工程场景的具体实现
- [[entities/memory-in-the-llm-era-iclr2026|Memory in the LLM Era]] — Flow2Spec 的 f2s-kb-distill 和 memory 系统中的抽取模块本质上是同一件事的不同抽象层级

## 深度分析

### 路由协议的分层设计：.Knowledge/ 为什么不是文档目录

Flow2Spec 的知识库目录结构本身就是一份「索引的索引」：manifest-routing.json 是机读路由清单，matchers/ 存放关键词分片，topics/ 存放主题摘要，stock-docs/ 与 req-docs/ 才是真正的长文档。Agent 的读取顺序被协议化地固定为 manifest → matcher 分片 → topic 摘要 → topicDependencies → stock-docs/req-docs → 源码兜底。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md:23-34]

这个设计的巧妙之处在于**每一层都是上一层的索引**：manifest 只回答「有哪些主题」，matcher 只回答「这个需求可能命中哪些」，topic 只给短摘要和硬约束，长文档只在必要时下钻。任何一层都不需要承载全部知识，因此单层膨胀不会导致上下文爆炸。而「源码兜底」这一层意味着协议明确承认知识库允许不完备——但通过分层路由，不允许 Agent 在未检查知识的情况下直接盲目全仓搜索。

### 渐进式读取四步中 verify 是真正的分水岭

match → expand → verify → act 四步中，前两步解决「读什么」的问题，而 verify 解决「读得够不够」：检查知识覆盖是否足够、是否缺关键依赖、是否需要先反问用户。只有确认可执行后才进入 act。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md:36-41]

工程含义是：多数 Agent 失败的根因不是读得太少，而是**没有验证覆盖度就行动**。Flow2Spec 把「反问用户」变成 verify 步骤的合法出口之一——知识不足以支撑任务时，承认不知道并回问，比基于残缺上下文硬做更可取。这与「上下文越多 Agent 越笨」的悖论呼应：路由协议的目标不是让 Agent 读得更多，而是让它先判断已有的读取是否已经足够。

### 依赖显式化与知识正确性验证：源码是事实源，知识库是缓存

topic 之间显式声明依赖关系，Agent 命中主主题时必须先展开依赖，确保不读到「一半规则」。更有意思的是知识库的正确性验证机制：Agent 从源码中找到答案后，要判断该事实是否已写入 topic——没写或不够细，就提示用 f2s-kb-distill 提取入库，不让新知识只留在本次聊天里。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md:43-47]

这实质上把知识库定位为**源码的缓存**：源码是最终事实源，知识库可能过期或遗漏，而校验发生在每次使用过程中——Agent 的日常源码问答本身就是缓存一致性检查。知识库的维护因此不需要专人专项投入，它被分解进了开发流程的每一次读与答。

### 意图识别与五层约束：把纪律写进流程而非提示词

f2s-intent 开关把任务分流为四类：高置信新增→feat、高置信修复→fix、需求不清→req-clarify、询问讨论→普通对话。分流之后，五层约束（入口层声明读取顺序和禁止项、配置层要求执行技能前先读开关、路由层要求所有任务先读 manifest、技能层定义前置检查和确认点、门禁层用 checklist 和提交前知识覆盖检查收口）在各环节逐一设卡。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md:49-59]

对比常见的做法——在系统提示词里堆一段「你必须遵守规则」——Flow2Spec 的选择是把纪律**分散到五个不同层次**，让「绕过规则」在读取、配置、路由、执行、提交每个阶段都更难发生。这与 [[entities/hermes-agent|Hermes Agent]] 的 Skills 门禁思路同构：约束的可靠性来自流程结构，而非模型的自觉。

### 开发闭环的价值在资产连续性而非单步能力

需求 → f2s-req-clarify → f2s-req-tech → Agent 渐进读取 → 实现 → changeTracking → f2s-kb-sync → f2s-git-commit——闭环中每一步都留下可追踪资产。^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md:61-63]

单独看每个环节（澄清、方案、实现、同步、提交）都不新鲜，组合起来的关键差异是**资产的连续性**：上一步的产出是下一步的输入，需求澄清的结论进入技术方案，实现的变更被 changeTracking 记录，最终经 kb-sync 沉淀为知识。断掉任何一环（比如实现后不做知识同步），闭环退化为普通开发流程；串起来，才形成「开发产生知识、知识反哺开发」的累积效应——这也是「知识长出而非建设」这一核心主张能够成立的结构前提。

## 实践启示

1. **对中大型项目，使用 Flow2Spec 替代 AGENTS.md/CLAUDE.md**：AGENTS.md 单一文件无法承载 dependency 关系和渐进式读取。Flow2Spec 的路由协议更适合有复杂业务规则的项目
2. **知识从开发中长出，不要在开发前强行建设**：先用 init 创建空骨架，然后在使用过程中通过 kb-distill/kb-sync 逐步积累
3. **五层约束比 HARD-GATE 更系统**：Flow2Spec 的入口→配置→路由→技能→门禁五层设计比单点 HARD-GATE 更适合项目级约束管理 ^[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026.md]
4. **开启意图识别 + 任务持久化**：intentRecognition + changeTracking 两个开关能让 Agent 自动分流，跨会话续接任务
5. **提交前知识覆盖检查是防止知识腐蚀的关键**：f2s-git-commit 在提交前检查知识是否需要更新，是防止文档与代码不同步的最后防线

## 原始存档
→ [[raw/articles/flow2spec-structured-knowledge-routing-ctrip-2026|原文存档]]
