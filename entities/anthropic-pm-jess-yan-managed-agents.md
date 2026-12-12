---
type: entity
title: "Anthropic PM Jess Yan 的三个 Claude Agent 实践"
review_value: 7
review_confidence: 7
review_recommendation: neutral
created: 2026-04-30
updated: 2026-12-08
sources:
  - raw/articles/anthropic-pm-jess-yan-managed-agents
tags: [anthropic, managed-agents, claude, agent]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# Anthropic PM Jess Yan 的三个 Claude Agent 实践

## 核心观点
**PM 的手艺回来了。** 过去大半时间花在协调（跨部门会议、汇报、backlog），真正的手艺（craft）反而被挤掉。借助 Claude，压缩协调时间，把时间还给手艺。   ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
**API 设计：从文档评审 → 先跑原型。** 不写 spec 写原型，在 Claude Code 里直接拿 pre-production API spec 跑 agent，一个下午从 hello world 到端到端原型。产品发布前就把 API abstraction 和 Claude Console UX 改了几轮。 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
**Claude 三件套分工：** ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

- **Claude**：开放式研究和探索，持续对话
- **Cowork**：其他知识工作（邮件、收件箱、待办、slides、翻 Slack）
- **Claude Code**：想清楚要解决什么问题，定制 agent 
**METR 测出 41x 提升：** 从 Sonnet 3.5 (new) 的 21 分钟 → Opus 4.6 的 12 小时，16 个月人类等价时长。 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
> "能拿自己的产品做实验，这件事抬升了你能想象出来的下个版本的天花板。" ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md] 

## PM 自己开的三个 Agent
1. **数据分析 agent**（Adoption analytics）—— 接进内部数据库，配了理解数据 schema 的 skill，带 memory，跑过的发现沉淀，下一轮在上一轮基础上推进 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
2. **开发者舆情监控 agent**（Developer sentiment monitoring）—— 带内置 web search，按域名清单扫开发者反馈，fan-out 到多个 agent 并行 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
3. **Demo 构建 agent**（Demo building）—— 接进 GitHub 仓库、品牌素材、活动 deck，生成会议版/客户版 demo ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
三个 agent 都在云上跑，Jess 可以走开做别的事，回来发现已经做完发布了。 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

## Claude Managed Agents 核心能力
2026 年 4 月 8 日公开 beta，四个核心能力： ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
| 能力 | 说明 |
|------|------|
| **生产级 agent sandbox** | 鉴权、工具执行替你处理 |
| **长会话** | 自主跑几小时，掉线保留进度和输出 |
| **多 agent 协作** | agent 可以拉起其他 agent 并行（research preview） |
| **可信治理** | scoped 权限、身份管理、tracing 默认配 |

## Memory for Managed Agents
2026 年 4 月 23 日开 beta，给 agent 加跨 session 学习能力： ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

- 底层是文件系统型 memory，agent 用 bash 和 code execution 直接读写
- 开发者可以 export 独立管理
- 所有改动有 audit log
**客户案例数字（Rakuten）：** ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

- first-pass 错误 -97%
- 成本 -27%
- 延迟 -34% 
其他 case：Wisedocs 文档校验效率 +30%；Netflix 跨会话保留上下文（包括多轮才能挖出的洞察）；Notion 团队几十个任务并行跑；Sentry Seer 从 bug 定位到可 review PR 一气呵成。 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

## 定价
消费量计费，标准 Claude Platform token 单价之外，加 **$0.08 / session-hour** 的 active runtime。 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]

## 深度分析

### PM 角色再定位：协调时间与手艺时间的再分配
Jess Yan 把 PM 工作拆成两类时间：协调（会议、汇报、backlog）与手艺（需求洞察、体验与架构判断），前者占掉大半，craft 反而被挤掉 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。agent 化不是"替代 PM"，而是把协调时间整块转移给云上自主运行的 agent——人走开做别的事，回来发现已经做完甚至发布 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:24]。由此得到再分配公式：枚举日程里的协调性事务，判断哪些可枚举、可交给 agent（数据查询、舆情扫描、demo 组装），把手艺时间当作不可让渡的保留项。API 设计同理——从"写 spec → 评审"改为"拿 pre-production spec 直接跑原型"，一个下午从 hello world 到端到端原型，发布前 abstraction 和 Console UX 改了几轮 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:13]：判断力花在假设验证上，机械劳动交给 agent ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。这与 [[entities/cat-wu-claude-code-pm]]、[[entities/anthropic-claude-cowork-task-boundary-5-signals-6-stages]] 等 PM 实践收敛到同一套"协调外包、判断自留"的分工。

### Agent 即同事：三个 Agent 揭示的委派设计模式
三个 agent 不是同一模板的三次复制，而是三种委派拓扑 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:21-23]：

- **数据分析 agent**：stateful 长线任务——接内部数据库、配 schema skill、带 memory，上轮发现沉淀为下轮起点，委派的是"持续探究" ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]；
- **舆情监控 agent**：stateless fan-out——带内置 web search，按域名清单多 agent 并行扫描，委派的是"批量枚举" ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]；
- **Demo 构建 agent**：多源聚合——GitHub 仓库、品牌素材、活动 deck 汇成会议版/客户版输出，委派的是"素材编排" ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。

对应 [[concepts/agent-orchestration-patterns]] 与 [[concepts/agent-role-specialization]] 的模式谱系，设计规则是：先判定任务的 memory 读写模式（累积 vs 一次性），再决定单 agent 长会话还是 fan-out 并行 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。三件套入口（Claude / Cowork / Claude Code）也是一层委派分诊 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:14-17]：探索、知识工作、agent 定制各走各的通道。METR 的 41x 测量（Sonnet 3.5 (new) 的 21 分钟 → Opus 4.6 的 12 小时，约 16 个月人类等价时长 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:18]）是委派的前提：agent 已能独立扛住长周期任务 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]，委派设计从提示词技巧变成任务拓扑设计。

### Memory：Managed Agents 的产品护城河
四个核心能力（sandbox、长会话、多 agent 协作、治理）里，前三个竞品大概率会补齐；memory 才是结构性差异 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:26-32]。实现取向：底层是文件系统型 memory，agent 用 bash 和 code execution 直接读写 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:35]，开发者可 export 独立管理、所有改动有 audit log ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:36-37]——记忆是可编程、可审计、可带走的工件，而非黑盒向量检索，与 [[concepts/agent-memory-architecture]]、[[concepts/agent-memory-substrate-three-layer]] 的分层一致 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。商业含义有两层：其一，memory 让 agent 从每次从零开始变成资产累积，Rakuten 的 first-pass 错误 -97%、成本 -27%、延迟 -34% ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:38-41] 与 Netflix / Notion / Sentry 案例 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:42] 都把价值锚在跨会话上下文 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]；其二，用得越久沉淀越多、迁移成本越高——memory 才是平台锁定的真正来源 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]，见 [[entities/anthropic-claude-managed-agents-platform-2026]]。

### 定价与平台栈：session-hour 计费与 Claude Code 的分工
定价在 token 单价外加 $0.08 / session-hour 的 active runtime ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:44]，引入新成本维度：token 成本随任务复杂度走，session-hour 成本随自主运行时长走 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]。委派越彻底、人走开越久，账单越偏向 runtime——部署方必须筛选"值得跑长会话的任务"，成本优化从"省 token"升级为"省挂机时间"，与 [[concepts/ai-cost-optimization-framework]] 的分层思路一致。在平台栈上，Managed Agents 与 Claude Code 互补分层：前者是运行侧托管（sandbox、长会话、多 agent 拉起、治理），Claude Code 是开发侧 harness（原型验证、定制 agent）。Jess 的实践横跨两端——在 Claude Code 里一个下午造出原型，再放到云上托管长跑 ^[raw/articles/anthropic-pm-jess-yan-managed-agents.md:13-24]，参见 [[entities/anthropic-claude-managed-agents-guide]] 与 [[entities/claude-managed-agents]]。

## 实践启示
1. **以用促学**：像 Jess 一样用自己公司的产品做实验，能突破团队对产品能力边界的想象上限^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
2. **重构 PM 工作流**：识别哪些是协调性事务（可 agent 化），哪些是需要深度判断的手艺（保留人力）^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
3. **Memory 设计是核心**：设计 agent 时，先思考 memory 的读写模式——stateless fan-out vs stateful 累积^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
4. **定价模型关注 session-hour**：除了 token 成本，active runtime 成本是部署规模的关键变量^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
5. **多 agent 协作时机**：当任务可分解为独立子任务时（如舆情监控按域名列表 fan-out），优先考虑并行 agent 而非串行单一 agent^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]
## 相关实体
- [[entities/anthropic-claude-managed-agents-platform-2026]]
- [[entities/anthropic-managed-agents-scaling]]
- [[entities/anthropic-claude-managed-agents-platform-launch]]
- [[entities/anthropic-claude-managed-agents-guide]]
- [[entities/claude-managed-agents-self-hosted-sandbox-mcp-tunnels-enterprise]]

→ [[raw/articles/anthropic-pm-jess-yan-managed-agents.md|原文存档]]^[raw/articles/anthropic-pm-jess-yan-managed-agents.md]