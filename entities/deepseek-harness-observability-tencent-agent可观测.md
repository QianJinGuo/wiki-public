---

title: "DeepSeek Harness 规模化踩坑实录：Agent 可观测方案"
created: 2026-08-30
updated: 2026-12-09
type: entity
tags: [harness, observability, deepseek, agent, monitoring, tracing]
sources: [raw/articles/deepseek-harness-observability-tencent-agent可观测]
confidence: 0.8
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# DeepSeek Harness 规模化踩坑实录：Agent 可观测方案

## 摘要

腾讯云日志服务团队分享了 DeepSeek Harness（DSH）规模化使用中的可观测经验，提供一套以"插件采集 + 结构化调用链 + 控制台分析"为核心的全景 Agent 可观测方案。核心洞察是：DSH 原生能力解决的是**本机、单会话、实时**的调试问题，规模化运维需要补充**跨会话聚合、跨机汇聚、长期留存与告警**能力。^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]

## 核心要点

- **DSH 架构**：Cordis 律内核 + 全插件化——内核只负责按 profile 装配插件与管理生命周期，模型适配器、工具集、沙箱策略、会话持久化均为可插拔插件；web / tui / headless 三种形态共用同一内核 ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]
- **规模化三大痛点**：耗时分析（模型推理 vs 工具执行）、成本追踪（token 集中在哪些会话/模型）、失败回溯（失败与中断发生在哪一步、是否可回溯）^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]
- **DSH 插件的形态**：以原生插件形态挂载，将执行过程还原为结构化调用链，覆盖任务与推理轮次、模型调用、工具调用、会话关联 ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]
- **多种上报方式**：DSH 插件之外，还支持通用 Agent 框架（LangChain、OpenAI Agent SDK 等）与 Coding Agent（CodeX、Claude Code 等），全部写入同一套数据模型，可在同一控制台横向对比 ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]
- **控制台五类分析能力**：应用列表、仪表盘、调用链、会话、告警 ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md]

## 深度分析

### 1．同一批事件、两种消费场景：可观测边界重画的关键

原文的分界线划得很干净：DSH 原生的轨迹视图与事件流落盘，面向"本机、单会话、实时"的调试场景；规模化运维要的则是跨会话聚合、跨机汇聚、长期留存与告警。但真正值得注意的不是这两组能力的对照，而是它们的衔接方式——云侧方案没有引入第二套埋点，而是把 DSH 已经产生的同一批运行时事件重新还原为结构化的五层调用链。这个设计把采集成本压成接入期的一次性投入：本地调试与中心化运维消费同一份数据，差别只在查询窗口、聚合维度与留存周期。对自建 Harness 的团队而言，这是一条可以直接复用的架构判断：采集层一次成形，消费层按场景分叉，不要为了"上中心化观测"再把同一批执行路径插一遍桩。^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:39-39]

### 2．五层下钻是排障动线的镜像，不只是功能清单

控制台的应用列表、仪表盘、调用链、会话、告警五个模块，按功能清单读只是一份特性列表；按事故处置流程读，则是一条完整的下钻路径。应用列表以昨日写入量与 Token 总数给出"谁在跑、量多大"的规模基线；仪表盘把请求数、错误数、模型调用次数与 P50/P90/P99 耗时分位摆到总览层，其中 Agent 与模型 Top10 这类集中度视图直接指向成本与耗时的归因对象；调用链用 Traces/Span 双视图加状态与错误类型筛选，下钻到单次调用的调用树与节点 Input/Output；会话按 Session 聚合 Trace，把散落的单次调用还原回多轮对话上下文；告警最后把"每次都要人工翻面板"的重复排查变成主动触发。层次顺序本身就是排障动线：发现→定位→复盘→预警，五层各答一个问题，缺任何一层，闭环都会断在对应环节。^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:16-16] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:20-20] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:24-24] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:28-28] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:32-32]

### 3．Agent 语义的错误分类学，是与传统 APM 分道的地方

调用链筛选项里的四类错误——工具调用失败、LLM 调用失败、Root span 状态码异常、Agent 执行失败——表面是筛选条件，实质是一套贴着 Agent 循环环节走的错误分类学。传统 APM 以 HTTP 状态码为中心，分不清"模型推理出了问题"还是"工具执行出了问题"；而 Agent 故障的处置动作恰恰由这个区分决定：工具失败要查沙箱与参数，LLM 失败要查配额与上下文长度，执行失败要查编排逻辑。错误类型与故障域一一对应，意味着定位可以直接从错误分类出发，而不必从协议层状态码反推。自建观测体系时，这四类应当被当作错误分类的最小集合继承下来，再按自己的工具面扩展。^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:24-24]

### 4．接入面的宽度决定数据模型的地位：收敛才是护城河

DSH 插件只是接入形态之一：通用框架（LangChain、OpenAI Agent SDK）与 Coding Agent（CodeX、Claude Code）在陆续接入中，还提供用 Langfuse SDK 直接上报 Trace 到 CLS 的路径，SDK 本身也开源在 TencentCloud/tencentcloud-agentobs-sdk-dsh。所有上报收敛到同一套数据模型、在同一控制台横向对比——这说明这套方案的护城河不在采集端 SDK，而在共享数据模型与控制台本身。尤其值得注意的是存在专门的 AI Coding Agent 接入指南（Onesuite-Pilot）：观测对象不止自研 Agent，开发者日常使用的交互式编码 Agent 也被纳入同一观测面。对多框架并存的团队，选型时应把"数据模型是否统一、能否跨框架对比"排在"SDK 是否覆盖我的框架"之前，否则每接一个框架就多一座数据孤岛。^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:10-10] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:12-12] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:42-42] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:53-53] ^[raw/articles/deepseek-harness-observability-tencent-agent可观测.md:60-60]

## 实践启示

1. **先划清"单机调试"与"规模化运维"的边界**：如果 Agent 还在个人开发阶段，DSH 原生的轨迹视图与事件流落盘就够用；一旦进入团队协作或多机部署，就要立刻补齐跨会话聚合、跨机汇聚、长期留存与告警能力，而不是继续依赖单机会话视图。
2. **可观测采集点优先选插件形态**：能原生挂载就原生挂载，让采集与执行路径对齐；对外部无法插桩的框架，再考虑通用 SDK 上报，并保证写入同一套数据模型以便横向对比。
3. **按"应用→仪表盘→调用链→会话→告警"五层建设观测体系**：先有应用总览与仪表盘（发现异常），再靠调用链与会话下钻（定位根因），最后用告警把重复的排查变成主动预警。
4. **错误分类要贴合 Agent 语义**：工具调用失败、LLM 调用失败、Root span 状态码异常、Agent 执行失败——这些错误类型是 Agent 场景特有的，比通用的 HTTP 状态码更能快速定位失败环节。
5. **规模化前先定义成本与耗时的聚合口径**：token 集中在哪些会话、哪些模型，耗时花在推理还是工具执行——这两类问题在单会话里看不出价值，必须在接入第一天就确定聚合维度，否则后续无法追溯。

## 相关实体

- [[entities/agent-harness-production|Agent Harness 生产化]]
- [[entities/harness-engineering-core-patterns-claude-code|Harness Engineering 核心模式]]
- [[concepts/harness-engineering-framework|Harness Engineering 框架]]
- [[entities/on-device-harness-qwen38-27b-portable-computer|端侧模型专用 Harness]]

→ [[raw/articles/deepseek-harness-observability-tencent-agent可观测|原文存档]]

## 关联

- 同题异语种孪生页：[[entities/agent-plan-x-deepseek-harness-dsh-practice-guide]]（归并候选，提案卡 #11 批1）
