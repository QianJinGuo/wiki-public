---
description: Auto-generated placeholder
title: "基于Strands SDK 构建的企业智能问数解决方案实践 | 亚马逊AWS官方博客"
created: 2026-05-14
tags: [aws-china-blog, strands-sdk]
sources: [raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk]
review_value: 8
review_confidence: 8
review_recommendation: strong
publish_date: 2026-02-24
updated: 2026-12-04
type: entity
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
## 概述
基于Strands SDK 构建的企业智能问数解决方案实践 by awschina on 21 11月 2025 in Artificial Intelligence Permalink Share 引言 作为长期深耕数据智能的 AWS Partner，聚云立方在与众多客户共创数据问答场景时发现：传统 BI 的模板化与线性分析流程已难以支撑业务节奏。DecisionAI 基于最新的 Strands Agent 框架和 Amazon Bedrock 生态，面向 AWS 企业客户推出全新的问数 2.0 方案，希望把“问、思、判、行”全链路沉淀为可复制、可运营的智能资产。 企业问数痛点 配置穷尽困境 ：传统平台需要预设大量指标与看板，但对于“连续 3个月复购用户占比”“跨站点退货率”一类动态问题仍无法覆盖，陷入永远扩表的工程泥沼。 复杂查询失控 ：面对“旺季空调退货率为何上涨”这样的多维问题，人 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]

## 核心技术
Strands Agent SDK、Amazon Bedrock、AgentCore ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]

## 来源
> [AWS China Blog 原文](https://aws.amazon.com/cn/blogs/china/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk/)

## 相关实体
- [[entities/ci-t-based-on-amazon-bedrock-agentcore-openclaw-enterprise-intelligent-operations-best-practices|CI&amp;T基于 Amazon Bedrock AgentCore 与 OpenClaw 的企业级智能运维最佳实践 | 亚马逊AWS官方博客]]
- [[entities/strands-agents-sdk-build-analytics-layer-vqr-amazon-bedrock-practice|用 Strands Agents SDK 构建确定性数据分析：语义层 + VQR 在 Amazon Bedrock 上的实践 | 亚马逊AWS官方博客]]
- [[entities/strands-agent-sdk-resource-intelligent-inspection-agent-innovation|从0到1:联想基于Strands Agent SDK的资源智能巡检Agent创新 | 亚马逊AWS官方博客]]
- [[entities/claude-code-open-source-model-enterprise-practice|Claude Code 接入自建开源模型：企业私有化与降本实践 | 亚马逊AWS官方博客]]
- [[entities/amazon-quick-accelerating-the-path-from-enterprise-data-to-ai-powered-decisions|Amazon Quick: Accelerating the path from enterprise data to AI-powered decisions]]
- [[entities/building-enterprise-level-with-bedrock-agentcore-and-strands|基于Bedrock AgentCore+Strands构建企业级智能搜索平台实践 | 亚马逊AWS官方博客]]

## 深度分析

### 一、传统 BI 的"模板化陷阱"：当智能被前置到配置期

文章对传统 BI 的诊断抓住了这类平台的根本结构性缺陷：它把"智能"前置到了配置期。指标看板、报表模板、查询条件都必须在需求出现之前由工程团队预设完毕，而业务问题天然是一个开放集——"连续 3 个月复购用户占比""跨站点退货率""旺季空调退货率为何上涨"这类动态问题永远无法被预先穷举^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。结果就是文中所说的"配置穷尽困境"：每出现一个新问题就产生一个新需求排期，指标体系永远在扩表，工程团队疲于奔命，业务侧的等待成本不断累积。这套模式在报表时代尚可维持，因为彼时业务问题的增速还算温和；而当企业数字化程度加深、跨角色问数需求爆发——业务高管要"指标高亮 + 异常解释 + 行动建议"，营销运营要多维交叉下钻，数据分析师要可复用的问数脚本——预设速度与问题增速之间的剪刀差只会越拉越大，"永远扩表的工程泥沼"由此成为结构性宿命而非执行不力^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。

更隐蔽的代价是文中所列的第二、第三个痛点："复杂查询失控"与"深层分析断裂"。即便看板成功呈现出异常趋势，库存、竞品、偏好迁移等根因验证依然依赖人工展开多维分析，决策往往停留在讨论层而无法自动闭环^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。也就是说，传统 BI 缺的不只是查询能力，而是从"看到异常"到"解释异常"再到"给出行动建议"的完整推理链——这正是线性分析流程与业务节奏脱节的本质。

DecisionAI 的解法不是给 BI 加更多模板，而是把范式从"预设指标"翻转为"即时生成"：用 LLM 解析自然语言问题，提取指标、维度、时间与行动目标，再由 Agent 动态生成 SQL 并验证^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这一翻转的实质是把智能从配置期后置到执行期——配置期只需要维护语义清晰、口径一致的指标库，而"如何回答一个从未被问过的问题"这件事交给运行时的推理引擎完成。这解释了为什么这套方案必须建立在 Agentic 框架而非传统 BI 的规则引擎之上：没有意图理解与多步推理能力，"即时生成"就无从谈起。值得注意的是，这条路径成立有一个隐含前提——自动生成的 SQL 必须经过验证才可信，否则只是把"配置穷尽困境"换成了"幻觉穷尽困境"，这正是下文 Verifier 机制存在的理由，也是两种范式博弈的真正焦点。

值得把文章列出的四类问数需求场景与这一范式对照来看：业务高管要的是例会上的"指标高亮 + 异常解释 + 行动建议"，营销运营要的是多维交叉下钻与客群流转追踪，数据分析师要的是可保存、可复用的"问数脚本"，IT/数据平台团队要的是能嵌入既有架构的标准组件——四类角色对"问数"的期望各不相同，但共同点是他们的需求都随业务动态变化，任何预先穷举的模板都无法同时覆盖^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这从需求侧再次印证了范式翻转的必然性：当问数的主体从"数据团队"扩展为"全组织"，配置期的智能供给在数学上就不可能跟上执行期的问题增速。

### 二、Agent-as-Tool：为什么"工具包装"胜过 Agent 间直接对话

DecisionAI 的五 Agent 体系分工明确、各守一环：Master Agent 使用大语言模型解析自然语言问题，提取指标、维度、时间与行动目标，为后续规划提供清晰语义；Planner Agent 基于 REACT 策略先推理后行动，并引入 Tree/Graph of Thoughts 评估多个解题路径、制定执行序列；Tool Agent 通过 MCP 调用指标库、SQL 生成器、模型推理、统计检验等工具，执行计划中的具体任务；Verifier Agent 对执行结果进行自检和反思；Narrator Agent 将可信结果转化为结构化文本、图表及语音输出，并写入 S3/知识库以便历史复用^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这条"问、思、判、行"链路中，每一步都有明确的职责归属与下游交接物，任何一环都可以单独度量与替换。

在协作机制的选型上，文章给出了一个值得所有多 Agent 系统建设者细看的决策：DAI 选用的是 Strands SDK 的 Agent-as-Tool 模式——通过简单的代码调用，用 `@tool` 装饰器把子 Agent 包装为工具注册给主 Agent，从而实现协作，而不是让 Agent 之间直接点对点对话^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这个选择的深层理由在于上下文复杂度的控制。如果五个 Agent 直接互相通信，消息拓扑是 O(n²) 的图，每个 Agent 都要理解其他 Agent 的语言习惯、中间状态和沟通协议，上下文窗口会被互相转发的中间过程迅速淹没，主控 Agent 也难以对全局状态形成一致认知。而 Agent-as-Tool 把协作收敛为星型结构：主 Agent 只看到子 Agent 返回的 JSON 结果，子 Agent 的全部推理中间过程被封装在工具边界之内^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。

这个模式带来三个工程红利。其一，接口契约极简——一个装饰器加函数签名就是全部协议，借助 Strands 的工具注册和发现机制，新工具可以零改造接入并被不同 Agent 复用；其二，权责边界清晰，每个子 Agent 可独立开发、独立测试、独立替换，故障排查时问题域天然隔离，某个子 Agent 的模型升级不会波及其余链路；其三，Strands 统一的 SessionManager 会话机制保证主 Agent 与子 Agent 在同一会话上下文中协同，实现了文章所强调的"每个 Agent 既保持独立专长，又能在统一上下文中完成复杂问数"。这与 [[concepts/orchestrator-worker-architecture]] 的编排者-工人模式、[[concepts/multi-agent-collaboration-patterns]] 中"生成者与验收者分离"的原则互相印证，也再次佐证了 [[concepts/agent-role-specialization]] 的核心论断：多 Agent 系统的价值不在于 Agent 数量堆叠，而在于每个 Agent 在窄域内的专业深度与清晰的交接接口。Master/Planner/Tool/Verifier/Narrator 五个角色恰好构成了一个最小完备的分工闭环——理解、规划、执行、验证、表达——缺任何一环，链路都会退化为单 Agent 的长上下文独角戏。

从工程实践的角度看，Agent-as-Tool 还有一个容易被忽视的好处：它让"多 Agent"变成了主 Agent 的实现细节而非架构承诺。业务方看到的始终是一个统一的问数入口，内部是三个 Agent 还是五个 Agent、某个子 Agent 是否要被拆分重构，都不影响对外契约。这种"内部可自由重构、外部契约稳定"的性质，正是系统能够长期演化的前提——对比那些把多 Agent 通信协议暴露给业务侧的设计，后者的每一次内部调整都会变成一次集成 breaking change。

### 三、MCP 作为工具输出的标准接口：把点对点集成变成总线式生态

文章在工具层的设计上反复强调同一个关键词："以 MCP Server 为标准输出"。Tool Agent 调用指标库、SQL 生成器、模型推理、统计检验等工具走的是 MCP 协议；工具执行层的职责就是以 MCP Server 形式输出 SQL 生成、指标计算、异常检测、可视化渲染等能力，并安全地调用企业内部数据源与服务^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。更重要的是产品层面的定位：通过 MCP Server 协议输出，DecisionAI 本身可以作为智能问数基础组件融入客户现有的生成式 AI 应用，以组件形式嵌入现有数据湖、数据仓库和企业 API，接入周期显著缩短，同时保持架构标准化^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。

这一设计对集成成本的影响是数量级的。没有标准协议时，每接入一个新工具或新系统都是一次点对点的定制开发：数据格式、鉴权方式、错误语义、超时重试都要逐一对齐，N 个工具意味着 N 套适配代码，且任何一侧升级都可能击穿集成层。MCP 把这些差异收敛到协议层——工具只要实现一次 MCP Server 接口，就能被任何支持 MCP 的 Agent 框架发现和调用，集成从"N×M 的点对点矩阵"降为"N+M 的总线拓扑"^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这也解释了为什么文章把"接入周期显著缩短"与"架构标准化"并列为企业客户的直接收益：标准化不只是技术洁癖，它直接决定了问数能力从单点试点走向规模化复制的速度。IT/数据平台团队之所以被列为四类核心用户之一，正是因为 MCP 组件化让他们不必为每个业务方重造问数入口，而是把既有数据平台能力一次性协议化。

对数据团队而言，这是一个清晰的行动信号：按照 [[concepts/model-context-protocol-mcp]] 的协议规范把数据平台能力封装为 MCP 工具，等于把自家数据能力接入一个正在快速扩张的 Agent 工具生态，遵循 [[concepts/tool-use-patterns-ai-agents]] 中"工具即接口、协议即契约"的设计取向，未来无论更换哪个 Agent 框架都无需重做集成。反过来，MCP 的普及也在改变工具的形态——异常检测、统计检验这类过去内嵌在 BI 产品里的"隐形能力"，一旦以 MCP Server 独立输出，就变成了可被组合、可被计价、可被替换的标准件，数据能力的供给方式正因此从"产品套件"转向"服务目录"。

MCP 的另一层价值在治理侧。文章强调 DecisionAI 为数据与 IT 团队提供"可追溯、可运维的治理体系"，而这一承诺的技术支点正是 MCP：所有工具调用都经过统一的协议入口，意味着每次 SQL 生成、每次指标计算、每次异常检测都天然留有结构化的调用记录，审计与排障有了确定的抓手。对比之下，工具调用散落在各处定制代码里的系统，连"谁在什么时候用了哪份数据"这个问题都难以回答——当企业数据的合规审查日益收紧，协议化的工具入口已经不只是效率问题，而是准入问题。

### 四、Verifier 自检反思闭环：直面 40% 人工 SQL 错误率的可信度问题

文章给出了一个足够刺痛的数字：面对"旺季空调退货率为何上涨"这样的多维问题，人工作业时 SQL 错误率高达 40%^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这个数字解释了传统 BI 时代数据可信度为何"摇摆不定"——错误不是异常态而是常态，业务决策实际上长期建立在大量未被发现的错误查询之上。人工流程的兜底手段是评审和交叉核对，但这类手段既慢又不可复制，恰恰构成"业务难以快速决策"的直接原因之一：越是重要的多维分析，越需要层层人工把关，而层层把关又把洞察的时效性消耗殆尽。

Verifier Agent 的设计正是对这一风险的结构性回应：它对执行结果进行自检和反思，一旦发现异常就反馈给 Planner Agent 重新规划，形成自我闭环，而不是把存疑结果直接抛给业务侧^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这个机制的价值要放在整条流水线里看：Planner 的 REACT 推理与 Tree/Graph of Thoughts 多路径评估解决的是"怎么把查询想周全"，Verifier 解决的是"想错了怎么办"。两者组合体现了 [[concepts/agent-self-improvement-loops]] 所刻画的"生成-验证分离 + 失败反馈回炉"模式——错误不再依赖外部评审者发现，而是在系统内部形成检测、回退、重规划的自动回路。对 40% 这个量级的错误率而言，这一点尤为关键：若验证靠人，40% 的错误率意味着人工校验根本不可能规模化；若验证靠机器且失败可自动回炉，错误率才第一次成为可以被工程手段持续压低的指标。

更深一层看，Verifier 把 AI 输出的可信度承诺从"尽力而为"升级为"可验证可靠"：业务侧拿到的每个结果都附带过一道机器验证，这是 Agentic 问数敢于替代人工 SQL 的信心来源，也是 Narrator 敢于把结果写入知识库作为长期资产的先决条件——未经验证的结果一旦沉淀进知识库，污染的将是一次问答，而是一批后续复用。当然，Verifier 本身的判据质量决定了闭环的上限：如果验证规则粗糙，可能出现"通过验证但口径错误"或"反复回炉无法收敛"两类失效。前者要求验证层持续积累领域校验规则（指标口径、量纲、时间窗口合理性），后者要求给反思回路设置重试上限与人工升级通道——这也是"智能编排层"需要与"可追溯、可运维的治理体系"配套的原因。

这一闭环还支撑了文章描述的另一类高价值场景：智能巡检机器人。业务人员用语音或文本触发巡检任务，Agent 自动拉取近 24 小时的关键指标（延迟、故障率、库存异常），与阈值或历史窗口比对，结合异常检测模型给出影响评估和处理建议，并生成巡检报告归档——实现从被动值守到主动预警^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。巡检之所以能无人值守地跑起来，前提正是验证闭环足够可靠：定时自动执行的查询没有人工审核环节，错误的 SQL 会直接生成错误的巡检结论甚至触发错误的处理动作。可以说，Verifier 机制决定了这套系统能否离开"人在环上"的问答场景，进入真正的自动化运营场景。

### 五、四层架构与可插拔模型：弹性和不锁定的来源

DecisionAI 的整体架构分为四个层次，各层职责单一、边界清晰：接入与会话层统一 Web、移动端、语音终端等多入口的授权、会话与权限管理；智能编排层驻留 Strands Agent，依托 Amazon Bedrock Agent Runtime 的 Memory/Knowledge Base 实现多 Agent 的协作调度；工具执行层以 MCP Server 为标准输出各类工具；结果交付层把分析内容以结构化报告、图形化组件或 API 推送至业务系统，沉淀为可复用的知识资产^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。分层设计的弹性在于：新增语音入口只动接入层，业务指标口径调整只动工具层，交付形态演进只动交付层——变化被局部化在单层之内，不需要重构全链路。对维护这套系统的团队来说，这意味着技术选型的更替（换模型、换存储、换入口）与业务需求的演进（加指标、加场景）被解耦成两条互不阻塞的工作流。

模型层同样刻意保持开放与可插拔：公有云部署时对接 Amazon Bedrock 的基础模型；需要本地化时切换到中国区域可用的硅基流动托管模型；强调专属合规或性能的客户则可通过 Amazon SageMaker AI 构建私有化训练与推理环境，并借助 Pipeline、Model Monitor 等能力持续治理模型^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。这三种模式分别对应公有云合规、本地化监管、私有化性能与数据主权三类企业诉求，使模型选型成为部署策略的一部分而非架构约束——这正是 Agentic 系统区别于上一代 AI 平台的重要特征：智能来源可替换，而编排、工具、验证逻辑保持稳定。

最后值得指出四层架构对文章所述"运营链路割裂"痛点的收束。传统模式下业务与数据团队之间只有工单和排期这一个狭窄通道，知识无法沉淀复用，问数周期被被动拉长^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。四层架构把协作通道重建了三遍：接入层让业务直接以自然语言表达意图，编排层让理解与规划在语义层面完成对齐，交付层则通过 Narrator 把每一次问答结果写入 S3 与知识库——高频问题的解法沉淀为可复用资产，下一次同类提问不必从零推理。运营链路由此从"工单驱动的一次性交付"变成"资产驱动的滚动复利"，这也正是文章把"可复制、可运营的智能资产"作为方案最终落点的含义所在。

支撑这一切的云原生底座同样值得记录：生产环境运行于 Amazon EKS，借助弹性伸缩与滚动升级保证稳定；RDS 承载结构化指标体系；ElastiCache 管理会话态与热点查询，保证复杂问答的响应速度；S3 通过分层存储与多区域冗余存放海量原始数据、模型素材与分析报告；Amazon Transcribe 与 Polly 分别支撑语音问数的实时转写与回播；CloudWatch 统一采集全链路指标，配合 AWS Config 审计配置演进^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md:12-13]。合起来看，这套方案回答了 Agentic 数据应用从 demo 走向生产的完整清单：推理引擎、验证闭环、标准工具协议、分层架构、可插拔模型、可观测运维缺一不可——任何一环缺席，"分钟级自动洞察"都只能是演示态而非可运营态；而全链路贯通之后，企业问数才能真正从"依赖人工 SQL"跃迁到"可复制、可运营的智能资产"。

## 实践启示
1. **以 MCP Server 协议封装数据平台工具能力**：将 SQL 生成、指标计算、异常检测等能力以 MCP Server 形式输出，供 Agent 安全调用企业数据源，同时保持架构标准化，显著缩短接入周期。参考 DecisionAI 工具执行层设计，数据团队可快速构建可运营的 MCP 工具生态。 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]
2. **构建"问数脚本"资产库实现知识沉淀**：将高频业务问题（如"跨站点退货率分析"）封装为可复用脚本，配合自动 SQL 生成与验证逻辑，使数据分析师从重复劳动中解放，专注于策略验证与实验设计。这是将个人经验转化为组织资产的直接路径。 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]
3. **引入 Verifier Agent 建立结果自检机制**：在多 Agent 流水线中加入验证 Agent，对 SQL 正确性、指标合理性、异常检测结论进行自检，发现异常自动回退重新规划。在人工作业 SQL 错误率高达 40% 的场景下，机器验证是降低业务决策风险的有效手段。 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]
4. **采用四层架构隔离关注点，降低系统耦合**：接入与会话层（多入口统一）、智能编排层（Agent 协作）、工具执行层（MCP 工具）、结果交付层（结构化输出）的分层设计，使技术选型变化时系统仍保持弹性。业务变化只需改对应层级，无需重构全链路。 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]
5. **模型层保持可插拔架构以适配多样化部署需求**：通过 Amazon Bedrock（公有云）、硅基流动（本地化）、Amazon SageMaker AI（私有化）三种部署模式的灵活切换，满足企业公有云合规、私有化性能、本地化监管等差异化需求，避免模型锁定。 ^[raw/articles/enterprise-intelligent-data-query-solution-practice-based-on-strands-sdk.md]

