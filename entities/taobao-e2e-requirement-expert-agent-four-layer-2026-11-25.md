---
title: "端到端业务需求专家 Agent：四层架构与项目记忆→长期 wiki 的结项蒸馏闭环"
created: 2026-12-02
updated: 2026-12-03
type: entity
tags: [taobao, requirement-expert-agent, four-layer, context-input, orchestration, tool-execution, feedback-learning, multica, wiki-codemap, distill]
sources: [raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25]
review_value: 8
review_confidence: 9
review_recommendation: strong
---

# 端到端业务需求专家 Agent（大淘宝 用户&内容技术）

## 一句话结论

"AI 写代码本身已不再是主要瓶颈，真正贵的是**代码之外的串联成本**"——需求澄清、方案确认、CR、验收、发布观察、结项沉淀这些环节若散落在不同对话与工具里，最后负责串起来的还是人。解法是把需求研发组织成**四层闭环系统**（上下文输入→业务专家编排→工具执行→反馈学习），已在真实业务需求跑通澄清到结项全链路。核心机制：**三仓库制**（代码仓/项目记忆仓 feature 分支/长期 wiki master）+"不直接升级"——过程事实留项目记忆层，结项审视人工确认才蒸馏进长期知识。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md]

## 一、四层架构

**①上下文输入层**（"Agent 靠什么理解业务"）：不一次性塞 prompt，按阶段拉取长期业务知识（LLM Wiki/codemap/历史口径/系统边界）+当前需求材料（Aone 工作项/钉钉 PRD/issue 评论/用户补充）+代码事实+运行证据——"上下文错了，后面越努力越偏"。**②业务专家编排层**（"下一步该做什么"）：需求处于澄清/方案/实现哪一阶段、哪些必须停等人工确认、哪些可自主推进、证据不足时回退补上下文还是请求人工——"这些判断靠人盯着成本很高，而且不可复现"。**③工具执行层**：Aone/Code CR/配置平台/SLS/HSF/监控/钉钉文档按阶段调用，不再人手动切平台（每多切一次多一次上下文丢失）。**④反馈学习层**（"下次能不能更好"）：CR 评论/issue 对话/验收记录/自恢复日志/人工修正——结项时稳定知识沉淀长期 wiki/codemap、反复流程问题变 skill/prompt 改进候选、一次性材料归档；"没有这一层，系统就是无状态的，每个需求都得从零开始"。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md]

## 二、三仓库制与结项蒸馏

代码仓库与项目记忆仓库按需求拉 feature 分支，长期 wiki 始终在 master。需求进入时从长期 wiki 加载业务知识；推进中 requirements/plan/progress/CR 评论/验收证据在项目记忆 feature 分支持续积累；**结项时从过程材料筛选稳定业务知识蒸馏回长期 wiki**。关键在"**不直接升级**"：项目过程事实先留项目记忆层，经结项审视+人工确认才选择性进入长期知识——既防噪声污染长期 wiki，又保证沉淀的都是真有复用价值的。背后用 superai-memories/superai-aone/dingtalk-doc-rw 等能力。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md]

## 三、三工程问题与纵向流程

横向四层回答"系统由什么组成"，纵向流程回答"一个需求实际怎么走完"：需求进入（上下文快照）→澄清→方案→实现→验收→结项（蒸馏回收），各阶段按需调用横向各层。三个被解决的工程化问题：上下文能不能被组织起来（"Agent 表现不好往往不是模型不会推理，而是拿到的上下文就不完整"）/工具能不能被串起来/反馈能不能产生复利（"澄清里问错的、CR 里反复被指出的，只留在聊天记录里，下个需求大概率再犯一次"）。落地选 Multica：独立 issue 工作区上下文隔离、Agent 与 skill 绑定免手动拼装、多运行时与沙箱让需求不依赖本地开发机在线持续推进。方案不绑定特定平台，核心是 skill 组合编排与提示词设计。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md]

## 深度分析

### 串联成本：瓶颈为什么不在代码生成

立论是一个排除法：AI 写代码"已不再是主要瓶颈"，代码生成只是 PRD 到上线链条中最标准化的一段，真正贵的是澄清、方案、CR、验收、发布观察、结项沉淀之间的串联成本——能力散落在不同对话与工具里时，缝合的仍是人。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:26-27] 由此收拢出三个工程问题：上下文组织（"Agent 表现不好往往不是模型不会推理，而是拿到的上下文就不完整"）、工具串联（每多切一次平台就多一次上下文丢失）、反馈复利（问错的、被反复指出的只留在聊天记录里，下个需求大概率再犯）。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:31-35] "业务需求专家"而非"更聪明的代码生成器"的立意正在于此。

### 四层闭环：依赖单向，输入质量决定上限

四层不是并列模块：输入层按阶段拉取长期业务知识+需求材料+代码事实+运行证据，"上下文错了，后面越努力越偏"，是 [[concepts/context-engineering|上下文工程]] 的落地；编排层判断阶段归属、停等节点与证据不足时的回退；工具层把 Aone/CR/SLS/HSF/监控变成按阶段调用的能力；反馈层缺失则"每个需求都得从零开始"。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:45-54] 纵向流程印证单向依赖：需求进入主要在输入层工作，实现与验收密集调用工具层，反馈层贯穿始终。Multica 只是基础设施选择（工作区隔离/skill 绑定/沙箱）；方案不绑定平台，核心是 [[concepts/agent-orchestration-patterns|编排]] 与提示词设计，层间接口（上下文快照、requirements/plan 基准、验收证据）才是可移植资产。

### 三仓库制与"不直接升级"：给蒸馏设闸

代码仓与项目记忆仓按需求拉 feature 分支，长期 wiki 始终 master；requirements/plan/progress/CR 评论/验收证据在项目记忆分支持续积累，结项时筛选稳定知识蒸馏回 wiki。"不直接升级"是关键：过程事实先留项目记忆层，经结项审视+人工确认才选择性进入长期知识——防噪声污染，也保证沉淀真有复用价值。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:64-65] 两个配套机制：反馈落在 Aone/Code 平台评论体系而非对话框，为结项留可分析材料；requirements 由 Agent 在澄清阶段生成，是项目记忆的第一份文件。对照 [[concepts/agent-memory-substrate-three-layer|记忆三层基座]] 与 [[concepts/memory-consolidation-decay|固化与衰减]]：三仓库制把工作记忆/长期知识分层落成仓库与分支的具体治理。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:73-74]

### 硬门禁、证据验收与结项蒸馏

实现阶段的核心决策是 TDD：AI 写测试最常见的失败是"为了覆盖率而写"；有价值的 TDD 反过来，先按 plan 定好的验收标准写测试，让测试定义"什么是对的"。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:94-95] 质量门禁被刻意做成绕不过去的硬规则：git pre-push hook 注入 PMD 与覆盖率检查，失败直接拒绝 push，配合 diff-to-test 映射与 Agent 自 review——典型的 [[entities/harness-engineering|harness 卡口]] 思路。验收以真实证据为准：独立环境部署 feature 分支，用 HSF 泛化调用、SLS 日志、监控指标代替"人肉点一下"，覆盖正例/反例/回归三类，证据写入 progress/verification；发布前仍设人工确认门。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:123-133]

结项蒸馏回答三分法：稳定知识（经 CR 确认进长期 wiki 与 codemap）、流程改进（被反复纠正处成为 skill/提示词迭代候选）、仅归档材料（closeout raw log 作审计底稿）；蒸馏结果成为下个需求的背景来源，"每做一个需求，基线就高一点"。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:149-157] 边界同样坦率：接入成本偏高（鉴权只有网页授权）；缺效果度量体系，[[concepts/agent-self-improvement-loops|自我迭代闭环]] 无从判断每轮改动是改进还是退化；多 Agent 是规划而非现状。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:165-186]

## 实践启示

1. **为串联成本立项**：评估 AI 研发系统先定位"人在哪些环节缝合"，把消除缝合动作设为目标，而非先比生成能力。
2. **人机反馈落平台评论而非对话框**：既推进当前需求，又为结项留素材；只留聊天框的反馈随需求结束蒸发。
3. **硬规则优先于提示词**：必须发生的过程约束（PMD、覆盖率、diff-to-test）做成绕不过去的 hook 门禁。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:95,104]
4. **验收标准前置到方案阶段**：验收方式、正反例与验证入口写进 plan，配置类需求提前建 schema 并校验。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:83,87-88]
5. **为自我迭代配度量基线**：迭代需有人力投入、返工率、一次通过率、线上问题数等观测维度，否则无从判断改进还是退化。^[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25.md:169-179]

## 与相关实体的关系

- [[entities/qwen-ai-platform-kb-self-evolution-friction-traces-2026-12-02|千问 摩擦轨迹知识库自进化]]：同为阿里系需求研发 Agent 闭环——千问篇从摩擦数据驱动知识库演进（识别层），本篇从需求全流程四层架构（承载层），互补；两篇都强调"结项/晋升时人工确认才入长期资产"。
- [[entities/aliexpress-marketing-multi-agent-harness-evolution-2026-12-01|AE 营销 Multi-Agent]]：同为大淘宝系第一方，AE 篇是营销场景主子 Agent 演进，本篇是研发场景需求承接系统。
- [[entities/tencent-octop-memory-five-stage-2026-11-27|腾讯 Octop Memory]]：记忆治理五环节 vs 本篇三仓库结项蒸馏——"过程材料→人工确认→长期知识"的同一原则两种实现。
- [[entities/harness-engineering]]：四层架构是 harness 分层的研发流程实例。

→ [[raw/articles/taobao-e2e-requirement-expert-agent-four-layer-2026-11-25|原文存档]]
