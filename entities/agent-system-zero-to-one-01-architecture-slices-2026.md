---

title: "《从零实现 Agent 系统》连载 01｜Agent 系统是什么：问题空间与架构切片"
type: entity
tags: [agent, architecture, prompt]
created: 2026-05-21
updated: 2026-12-13
review_value: 8
review_confidence: 8
sources: [raw/articles/agent-system-zero-to-one-01-architecture-slices-2026]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 《从零实现 Agent 系统》连载 01｜Agent 系统是什么：问题空间与架构切片
## 先分清一件事：你在接模型，还是在做一套能跑的「系统」
接一次大模型，本质是换一段上下文、拿回一段文字。它不管上一秒会话里承诺过什么，也不管这次要不要写库、能不能调外部接口、出了问题谁来背锅。业务一旦变成多步、带副作用、多人多租户、还要事后追责，你就得按**长期在线的程序**来设计——靠在同一 HTTP 里多打几次推理，补不齐这些窟窿。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]
大家口语里叫 Agent 系统，名字随便。关键是：你有没有把**状态、编排、工具怎么出门、策略与记账、运维能不能伸手**当成正经架构问题，而不是堆在 prompt 里。**多平面**听起来玄，其实就是几类责任不要糊成一锅：谁在算、谁在管风险、谁接人、谁管后台与存储，彼此用清晰的依赖方向约束，以后才改得动。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

## 三个借来的「尺子」：操作系统、控制论、容器思维

## 深度分析

**1. 接模型 ≠ 做系统：根本范式转变**  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

单次 LLM 调用本质是「换上下文 → 取回文字」，它不保留会话承诺、不管写库调接口、出问题无人负责。一旦业务进入多步、带副作用、多人租户、事后追责场景，就必须按**长期在线的程序**来设计。靠同一 HTTP 里反复调用推理，补不上状态丢失、边界不清的窟窿。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

**2. 多平面架构：分离关注点是防御性设计核心**  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

"多平面"不是什么玄学，而是要求把**状态管理、编排逻辑、工具出口、策略记账、运维介入**当作正经架构问题。核心是搞清楚：谁在算、谁在管风险、谁接人、谁管后台存储，彼此依赖方向要清晰，未来才改得动。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

**3. 三把架构尺子各有分工：OS 视角管运行时边界，控制论管闭环与合规，容器思维管配额与隔离**  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

- **OS 尺子**：谁在跑、能否优雅打断、出口是否走固定入口 → 对应网关、会话编排、沙箱、工具契约
- **控制论尺子**：目标=给定值，工具执行是真正能动手的过闸方 → 合规审批、内容检查应是并联闭环
- **容器尺子**：配额、不可变配置快照、默认收紧出站 → 类比租户硬隔断、分层镜像

**4. 薄门面 + 厚中间层：依赖方向约束是包结构的灵魂**  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

HTTP/CLI 只是字节翻译器，真正业务逻辑在协调与治理层。包名分层不是为了炫技，而是用语言层面说死**谁不许反向依赖谁**——领域模型不沾数据库类型，编排层不把业务叙事写死在路由里。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

**5. Demo 到 Production 差的不是 prompt，是整层治理**  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

最小 demo：进来 → 过网关 → 跑 loop → 碰工具。企业级还需：治理与安全、异步后台、控制面、可替身存储。治理、评测、审计、预算这些「苦活」不做，系统只是玩具。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

### 三把尺子的价值：给架构争论提供白板上的共同语言 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:20-29]

原文说得很直白：借操作系统、控制论、容器这些旧理论，不是为了掉书袋，而是为了让团队开会时能把图画在同一张白板上、指着同一块东西讨论。三把尺子各自拆出一份可操作的问题清单。**OS 尺子**追问三件事——谁在跑、能否被优雅打断、写盘与出站是否只能走固定入口；并进一步指出前台聊天与后台定时任务可以共享同一套会话语义，但**入口与配额必须分开**，否则成本账算不清。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:23] **控制论尺子**把目标当成给定值，把一次运行拆成对象侧（外部世界被改动）、观测（日志/账单/评测/人工插嘴）、调节（策略/限流/编排）与真正能动手的过闸工具执行四类角色，由此推出审批、发布门、内容检查应当是与推理路径**并联的闭环**，接口写清楚，而不是「模型更懂事」就能省掉的装饰。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:26] **容器尺子**给出三件可落地的事：租户与预算占多少配额（行业类比 cgroup/namespace 硬隔断）、每次运行固化一份路由与白名单配置当快照用（类比不可变镜像）、默认收紧出站与高风险能力。三把尺子最后收敛成四个关键词：**边界、闭环、配额与快照**。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:28-29]

### 装配与运行两阶段分离：依赖接线一次完成，请求处理循环执行 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:72-105]

分层伪代码揭示了一个容易被忽略的结构事实：Agent 系统的生命周期天然分成两段。**装配阶段**（boot）把 [[concepts/agent-sandbox|沙箱]]、工具注册表、记忆、网关、账本、审计等所有该单例化的对象一次性接线，再装进运行时对外暴露的几个大壳子里；**运行阶段**（handle_request）则是「建会话 → 取 Turn → 分派」的循环：工具调用交给沙箱执行并回填会话，终结 Turn 直接返回响应，普通推理交给 core 处理。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:93-105] 尤其值得注意的是构造参数的注入关系：Ledger 与 AuditLog 同时注入 core 与 governance，网关与记忆注入 coordination——**记账与审计不是事后补记的日志，而是系统一启动就存在的依赖**，这正是「治理是横切能力」在代码层面的体现。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:83-85] 与之呼应的是多平面的部署观：对话主线、后台、运维控制面、评测演练可以同时存在，共用一套领域故事，只在部署上分开； ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:34] 不必每个「面」都对应一台机器，要紧的是依赖箭头朝哪、谁不该知道谁。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:36]

### 依赖方向是硬约束：分层图与四句逆耳话点名的反模式 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:107-111]

分层盒子图给出唯一允许的依赖方向：facade → app 装配 → 运行与业务能力 → 治理与安全 → 基础设施，且明确 core 不反向依赖 coordination、governance 是横切能力。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:61] 原文结尾的四句「逆耳的话」恰好一一对应四种典型反模式：把多轮对话当「多调几次模型」，上线后必然遇到状态丢失、重复执行；不写 governance 与 evaluation，系统只能算玩具 demo；架构图不画基础设施层，上线后迟早被存储选型绑架业务逻辑；包依赖方向一乱，说明业务边界也没想清楚。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:108-111] 另一个容易被误读的细节是治理平面的位置：在一笔请求的完整路径里，请求要穿过 Governance（安全/评测/限流）之后才落到 INFRA（存储/消息/遥测）——[[concepts/agent-security-architecture|治理与安全]]在主路径上，不是旁路装饰。 ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:62-67]

## 实践启示

1. **先画架构盒子再写代码**：用 OS/控制论/容器三把尺子把图画出来，让团队对「谁依赖谁、谁管什么」达成共识再动手  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

2. **入口只做翻译，业务逻辑全放中间层**：facade 层不写任何业务判断，所有策略、编排、账务逻辑在 core/coordination/governance 层展开  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

3. **治理平面要独立，与推理路径并联**：审批、发布门、内容检查不应是「模型更懂事就做完」的把戏，而是带清晰接口的闭环组件  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

4. **包结构即依赖方向，乱了就说明边界没想清楚**：每次想写 import 前先问「这个依赖是否符合既定层次？」，包依赖混乱是架构腐化的早期信号  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

5. **上线前必补四件事**：治理与安全、异步与后台、控制面、可替身存储——不是每面都要独立部署，但箭头方向和知情边界必须想清楚  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]

6. **装配期完成接线，运行时不写架构级 if-else**：网关、入站会话、账本、审计、预算、插件、沙箱在启动阶段全部接成单例装进运行时  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:33] ，而不是塞满 `api` 层的 if-else  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:24]

7. **前台与后台共享领域语义，但入口与配额分设**：前台聊天与后台定时任务可以共用同一套会话语义，入口和配额却宜分开，否则账算不清  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:23] ；多平面（对话主线/后台/控制面/评测演练）共用领域故事、部署上分开  ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md:34]

## 相关实体
- [[entities/claude-code-search-architecture-tencent-2026]]
- [[entities/openclaw-prompt-context-harness]]
- [[entities/hermes-9-module-architecture-winty]]
- [[entities/hermes-agent-goal-runtime-architecture-state-persistence-judge-closed-loop]]
- [[entities/agent-memory-architecture-ruofei]]
- [[moc/prompt-engineering-guide|MOC]]

→ [[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026|原文存档]] ^[raw/articles/agent-system-zero-to-one-01-architecture-slices-2026.md]
