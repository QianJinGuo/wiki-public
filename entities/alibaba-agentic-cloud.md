---

type: entity
id: 17356434
title: 阿里云 Agentic Cloud
updated: 2026-12-03
slug: alibaba-agentic-cloud
tags: [cloud, agent, alibaba, qwen, maas, bailian, skill]
source: 极客公园
source_url:
author: 郑玄
published: 2026-05-25
rating: 8
confidence: 0.8
types: [agent-infrastructure, cloud-platform, llm-platform]
review_value: 8
review_confidence: 8
created: 2026-05-25
sources:
  - raw/articles/alibaba-agentic-cloud
  - raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 阿里云 Agentic Cloud

阿里云在520峰会上发布 Agentic Cloud 战略，将整朵云按 Agent 需求重做，目标是让 Agent 成为云的一等公民。产品、API、计费、文档、官网全部围绕 Agent 重新设计。 ^[raw/articles/alibaba-agentic-cloud.md]

## 四层架构

### 芯片层（平头哥）
- 真武 AI 芯片累计出货 56 万片
- 覆盖 20+ 行业、400+ 客户
- 30+ 车企智驾研发已上线
- 倚天 Arm CPU + 镇岳存储主控 + 磐脉 400G 网卡 → 芯云模一体化

### 基础设施层（Agentic Cloud）
两件事： ^[raw/articles/alibaba-agentic-cloud.md]
1. **Agent Infra**：任务级运行环境隔离 + 多 Agent 编排 + 任务级身份鉴权 + 多模态记忆存储 ^[raw/articles/alibaba-agentic-cloud.md]
   - 关键转变：传统云=资源调度（稳态 QPS），Agent 云=任务调度（突发+长尾+高并发）
2. **Agentic Products**：56 款产品 Skill 化，Agent 可直接调用 ^[raw/articles/alibaba-agentic-cloud.md]
   - 已落地：OSS Agent、StarOps、Dataworks Agent
   - 本质：把云产品接口重做一遍，从读文档/调 API → 任务级/交互式对话

### 模型层（千问 Qwen）
- Qwen3.7-Max：Arena 全球盲测总榜第一梯队，超越 Kimi-K2.6、DeepSeek-v4-pro、GLM-5.1
- Hugging Face 衍生模型破 20 万个，下载量过 10 亿次
- 全球开源模型采用率 53%，超越 Meta-Llama 和 Google-Gemma
- 主流编程 Agent（Cursor、Claude Code、Qwen Code、OpenCode、Cline）已全部支持 Qwen

### 平台层（百炼）
- 冷启动降低 90%+
- 每分钟拉起 10000 Pod
- SLA 4 个 9
- 四种计费形态：按 Token / PTU / MU / Batch API
- Prompt Caching：重复上下文计算降低 98%（Claude Code 场景）

## 千问云新官网
- 定位：AI 时代版 Stripe/Linear
- 200+ 主流模型 API（Qwen、GLM、Kimi、DeepSeek、Wan）
- 模型服务打包成 Skills 和 CLI → Agent 可直接调用
- 战略含义：阿里云公开承认"云的用户不再只是人"

## 商业模式重构

### 从卖 Token 到卖结果
| 维度 | 传统云 | Agentic Cloud | ^[raw/articles/alibaba-agentic-cloud.md]
|------|--------|--------------| ^[raw/articles/alibaba-agentic-cloud.md]
| 销售指标 | GPU 销量、客户迁移量 | 付费 Token 企业客户数、Agent 自主完成闭环比例 | ^[raw/articles/alibaba-agentic-cloud.md]
| 客户对象 | IT 负责人 | 董事长/CEO/业务负责人 | ^[raw/articles/alibaba-agentic-cloud.md]
| 定价 | 按资源/量 | 按 Token → 结果付费（演进中） | ^[raw/articles/alibaba-agentic-cloud.md]
| 组织 | 现有云销售团队 | 独立 MaaS 销售团队 | ^[raw/articles/alibaba-agentic-cloud.md]

### 财务表现（FY26 Q4）
- 云外部收入增速：40%
- AI 收入占比：首破 30%
- AI 产品收入：连续 11 季度三位数同比增长
- 年化 AI 收入：358 亿

## 关键洞察

1. **Agentic Cloud 本质**：云厂商从"卖计算资源"变成"卖 Agent 工作流能力" ^[raw/articles/alibaba-agentic-cloud.md]
2. **Skill 化是最大工作量**：56 款产品接口重做，比发新品难得多 ^[raw/articles/alibaba-agentic-cloud.md]
3. **结果付费是终极形态**：但需技术成熟到一定程度才能实现 ^[raw/articles/alibaba-agentic-cloud.md]
4. **Qwen 开源生态价值**：53% 全球采用率意味着大量第三方 Agent 默认接入，形成推理平台锁定 ^[raw/articles/alibaba-agentic-cloud.md]

## 深度分析

### Agentic Cloud 的战略意图

阿里云发布 Agentic Cloud 战略，核心判断是**"云的用户不再只是人"**。这一判断意味着人机交互范式正在发生根本性转变——AI Agent 将替代人类成为云服务的主要消费者。对于云厂商而言，这意味着： ^[raw/articles/alibaba-agentic-cloud.md]

四层架构（芯片→基础设施→模型→平台）的排布并非产品清单，而是一条自上而下的因果链：真武芯片累计出货 56 万片、覆盖 20+ 行业 400+ 客户，解决算力"从哪来"；Agent Infra 的任务级运行环境隔离、任务级身份鉴权与多模态记忆存储，解决"怎么跑"；Qwen 模型层解决"谁来思考"；百炼的冷启动降低 90%+ 与每分钟拉起 10000 Pod，回答"如何规模化" ^[raw/articles/alibaba-agentic-cloud.md:26-53]。全栈咬合的完整度才是战略意图的真正分量——单一环节领先会被快速追平，芯片到计费的闭环则构成时间维度的护城河。

客户对象的迁移同样说明问题：销售指标从 GPU 销量、客户迁移量，换成了"付费 Token 企业客户数"与"Agent 自主完成闭环比例"，客户直指董事长/CEO/业务负责人，竞争随之从实例价格战升维到"谁能承接最多 Agent 流量"的生态之争 ^[raw/articles/alibaba-agentic-cloud.md:63-69]。这与 [[entities/aliyun-agent-native-cloud|阿里云 Agent Native Cloud]]（让智能体成为企业原生能力）互为印证：阿里系在两条叙事线上同时推进，Agentic Cloud 是其对外基础设施叙事的旗舰表达。

### Skill 化战略的关键意义

56 款产品 Skill 化是本次发布中最具技术深意的一环。传统云产品的使用门槛在于：人类需要理解 API 文档、掌握调用方式、处理错误异常。Skill 化后，Agent 可以用自然语言描述任务，系统自动解析意图、调用合适的产品组合、处理边界情况。这意味着云厂商从"提供工具"变成"提供完成任务的代理"。^[raw/articles/alibaba-agentic-cloud.md]

工程视角下，这可能是整个战略中工作量最大的部分——原文的关键洞察直言"Skill 化是最大工作量"，56 款产品接口重做「比发新品难得多」 ^[raw/articles/alibaba-agentic-cloud.md:80]；已落地的 OSS Agent、StarOps、Dataworks Agent 只是头部产品，长尾产品的 Skill 化进度才是战略兑现的真实刻度 ^[raw/articles/alibaba-agentic-cloud.md:38-40]。方法论上，这正是 [[concepts/skill-engineering-principles|Skill 工程原则]] 所述"Skill 是 Agent 的可复用能力单元"在云产品维度的实践：把每个云产品的调用知识封装成 Agent 可直接执行的单元，相当于在云上重演一次 SDK/CLI 的抽象升级，只是使用者从人换成了模型。

配套信号是千问云新官网把 200+ 主流模型 API（含 GLM、Kimi、DeepSeek 等竞方模型）打包成 Skills 与 CLI 供 Agent 直接调用——连竞品模型都纳入自己的分发层，说明卡位目标不是模型本身，而是「Agent 调用云」的入口位置 ^[raw/articles/alibaba-agentic-cloud.md:55-59]。

### 千问开源生态的护城河

53% 的全球开源模型采用率意味着 Qwen 已经成为了 AI Agent 时代的"基础设施"之一。当主流编程 Agent（Cursor、Claude Code、Qwen Code 等）全部支持 Qwen 时，任何基于这些 Agent 的开发都会形成对阿里云推理平台的隐性依赖。这种锁定比任何商业合同都更牢固。 ^[raw/articles/alibaba-agentic-cloud.md]

数字底座：Hugging Face 衍生模型破 20 万个、下载量过 10 亿次，Arena 盲测总榜第一梯队（超越 Kimi-K2.6、DeepSeek-v4-pro、GLM-5.1） ^[raw/articles/alibaba-agentic-cloud.md:43-46]。其经济逻辑是开源模型不直接产生收入，但每一份第三方部署都是推理请求的漏斗——第三方 Agent 默认接入 Qwen 后，推理流量与微调需求自然回流阿里云计费体系，与 [[concepts/open-source-ai-ecosystem|开源 AI 生态]] 描述的「单点工具→完整平台」演进同构。需保持的审慎是：53% 的统计口径原文未说明，护城河的实际深度应以后续季度的推理收入占比验证，而非停留在采用率数字本身。

### 财务数据的战略密码

FY26 Q4 数据显示 AI 收入占比首破 30%、年化 AI 收入 358 亿，这些数字背后是阿里云对 AI 商业化的押注正在兑现。连续 11 季度三位数同比增长说明 AI 产品已经进入正循环——客户用得越多、留存越好、续费越高。云厂商从"增长放缓的传统业务"转向"高速增长的 AI 业务"，这是资本市场最希望看到的叙事。 ^[raw/articles/alibaba-agentic-cloud.md]

三个数字的内部关系值得拆开：云外部收入增速 40% 是底盘，AI 收入占比 30% 说明增量结构已经切换，而四种计费形态（按 Token / PTU / MU / Batch API）是让这些增量可计量、可对比的前提——按 Token 计费把不可比的任务执行折算成可加总单位，是「从卖资源到卖能力」在财务报表上的映射 ^[raw/articles/alibaba-agentic-cloud.md:48-75]。「按结果付费」仍被官方标注为「演进中」 ^[raw/articles/alibaba-agentic-cloud.md:68]，意味着终极计价单位（一个任务值多少钱）尚无公允度量，效果衡量与责任界定是先于定价的技术问题。观察「Agent 自主完成闭环比例」何时被数值化披露，比收入增速更能预示结果付费的落地时点。「从卖 Token 到卖结果」的战略从来不只是产品叙事：当计价单位从资源变成任务，交付定义权随之上移，云厂商与客户的界面被重新绘制，行业分层的游戏规则面临重新洗牌——这正是 [[entities/agent-从能用到管好中间差了什么]]（从能用到管好）所刻画的行业断层。

**与既有 wiki 知识的关系**：本实体与 [[entities/oz-multi-harness-cloud-agent-orchestration]]（多 Harness 云端编排）、[[entities/看-agentrun-如何玩转记忆存储最佳实践来了]]（AgentRun 记忆存储实践）分别覆盖编排与记忆两个单点，本篇提供的是阿里云全栈战略的顶层框架；基础设施层的任务级隔离与身份鉴权设计，又与 [[entities/cong-anthropic-dao-googleagent-skills-zhengzai-jinru-sheji-moshi-jieduan]]（Skills 设计模式）形成互证。

## 实践启示

### 对于企业技术负责人

1. **重新评估云厂商选择标准**：不再只看价格和稳定性，要看 Agent 友好度——有多少产品支持 Skill 化？Agent 编排能力如何？ ^[raw/articles/alibaba-agentic-cloud.md]
2. **关注 MaaS 团队能力**：阿里云已经独立 MaaS 销售团队，这意味着其 AI 产品服务能力正在专业化。企业采购时应该找对人、问对话。 ^[raw/articles/alibaba-agentic-cloud.md]
3. **Prompt Caching 成本优化**：在 Claude Code 等编程场景中，重复上下文计算降低 98%，这意味着高频 Agent 场景下的成本结构正在发生巨变。 ^[raw/articles/alibaba-agentic-cloud.md]

### 对于 AI 应用开发者

1. **优先接入千问生态**：53% 的开源采用率意味着主流模型生态已经形成。围绕 Qwen 开发的应用可以获得更好的互操作性和性能优化。 ^[raw/articles/alibaba-agentic-cloud.md]
2. **利用百炼平台冷启动能力**：冷启动降低 90%+、每分钟 10000 Pod，这意味着可以低成本试错、快速验证想法。 ^[raw/articles/alibaba-agentic-cloud.md]
3. **关注结果付费演进**：从按 Token 计费到按结果付费是行业趋势，提前理解这一商业模式的变化有助于在定价谈判中占据主动。 ^[raw/articles/alibaba-agentic-cloud.md]

### 对于行业观察者

1. **盯着 Skill 化进度**：56 款产品 Skill 化只是开始，真正的考验是这些 Skill 是否真正可用、是否真正降低了 Agent 的使用门槛。 ^[raw/articles/alibaba-agentic-cloud.md]
2. **观察结果付费落地**：阿里云声称要"从卖 Token 到卖结果"，但结果付费需要解决效果衡量、责任界定等难题。这一模式能否真正落地是判断 Agentic Cloud 成败的关键。 ^[raw/articles/alibaba-agentic-cloud.md]
3. **关注 Qwen 开源生态的持续性**：20 万个衍生模型、10 亿次下载，这些数字的增长或停滞可以反映阿里云在开源社区的真正影响力。 ^[raw/articles/alibaba-agentic-cloud.md]

## 相关实体
- [[entities/oz-multi-harness-cloud-agent-orchestration]]
- [[entities/看-agentrun-如何玩转记忆存储最佳实践来了]]
- [[entities/cong-anthropic-dao-googleagent-skills-zhengzai-jinru-sheji-moshi-jieduan]]
- [[entities/agent-从能用到管好中间差了什么]]
- [[entities/从-anthropic-到-googleagent-skills-正在进入设计模式阶段]]

→ [[raw/articles/alibaba-agentic-cloud.md|原文存档]]^[raw/articles/alibaba-agentic-cloud.md]

## STAROps Agentic Ops 闭环升级（阿里云云原生 2026-10-13，v=6/c=9/54 SUPP）

STAROps 全域智能运维平台升级公告（第一方，无量化 benchmark）：把**统一运维上下文、跨域分析诊断、持续闭环处置**结合，运维模式从「人不断提问推进」走向「Agent 围绕目标持续工作、人负责关键决策」。^[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13.md]

- **统一运维上下文（Connector+Fabric，零覆盖）**：Connector 统一连接（云上直连+Satellite 代理；鉴权/资源发现/健康检查；范围到代码/CI-CD/工单/自动化）；Fabric 统一建模（指标/日志/链路 ↔ 应用/实例/容器/数据库实体关系+动态拓扑——接口出错须知道所属服务/实例/依赖库/最近变更）。^[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13.md]
- **闭环执行层（零覆盖）**：长期任务 **Missions**（设定业务范围与策略后持续观察→调查→产生 Finding，不依赖用户新提问）+ 问题发现 **Findings**（现象/证据/影响/根因/处置建议/进展/结果在同一问题对象持续更新，多轮介入后沿同一上下文推进）+ 经验沉淀（工具调用成功≠问题解决，处置轨迹与验证结果供复用）。^[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13.md]
- **分级执行**：自动执行（低风险查询/分析/报告）/ 人工确认（配置修改/重启/扩缩容）/ 强制拦截（禁止规则）；执行前再校验策略与资源权限，人工确认不能突破原权限边界；执行后验证恢复，未达预期按预设方案回退或转人工。^[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13.md]
- 与姊妹能力层的关系：本文是平台级闭环层（[[entities/starops-host-intelligent-inspection|主机巡检]] 基础设施层、[[entities/starops-rum-intelligent-inspection|RUM 体验层]]、[[entities/starops-umodel-digital-twin-openapi-embedding-jingchen-2026-08-04|UModel 数字孪生层]] 之上的执行与处置编排）。诊断输出=根因+业务影响+传播路径+证据+处置建议。^[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13.md]

→ [[raw/articles/starops-agentic-ops-closed-loop-aliyun-2026-10-13|原文存档]]
