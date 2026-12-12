---

title: "Introducing Scheduled Tasks 2.0"
type: entity
tags: [ai, automation, manus]
created: 2026-05-20
updated: 2026-12-11
review_value: 8
sources: [raw/articles/introducing-scheduled-tasks-2-0]
review_confidence: 8
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Introducing Scheduled Tasks 2.0

## 核心要点

- Scheduled Tasks 2.0 将周期性工作（任务、Project、Web App）的自动化升级为"上下文驱动"模式，而非简单的时钟驱动重复执行。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:12-18]
- 调度工作可以在同一任务内继续，保留指令、文件、对话和历史结果等累积上下文。
- Manus 构建的 Web App 现在可以自带调度行为，数据刷新、报表生成、提醒等成为 App 内置能力。
- 新的侧边栏、日历视图和运行卡片提升了调度任务的可追踪性。
- 用户可选择运行选项（同一任务内继续或创建独立任务）、跳过确认、连接外部数据源等高级设置。

→ [[raw/articles/introducing-scheduled-tasks-2-0|原文存档]] ^[raw/articles/introducing-scheduled-tasks-2-0.md:12-59]

## 从"时间驱动"到"上下文驱动"的范式转变

Scheduled Tasks 2.0 解决的核心问题是上一代调度系统的根本局限：基于时钟的调度（cron-style）假设每一次执行都是独立事件，任务的上下文在每次触发时都需要重建。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:21-22]

传统调度系统的局限在于，它只回答"什么时候运行"，而不回答"在哪里运行"和"保留什么上下文"。当人们听到"调度任务"时，第一反应是"在设定的时间运行一个任务"——这确实是 Scheduled Tasks 1.0 解决的问题：每日摘要、周报、定期扫描和常规总结都可以无需手动启动就能运行。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:14]

但一旦调度工作进入不同的产品上下文，概念就变得更细致。有时候你希望 Manus 每天为 Web App 更新数据，有时候你希望一个固定自动化按日运行，有时候你根本不想创建新任务——你希望 Manus 回到同一个对话、在那里发送下一条消息，并使用已存在的上下文。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:15-16]

在这个层面上，调度工作不再仅仅是"什么时候运行"，而是涉及"在哪里运行"、"携带什么上下文"以及"应该持续更新哪个 artifact"。Scheduled Tasks 2.0 正是为这一现实而生的全面升级。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:17-18]

## 在同一任务内继续执行

许多周期性工作并不是独立事件。每日的 standup、 recurring follow-up、状态检查、研究线程或仪表盘更新，都依赖于任务内已构建的指令、文件、决策和历史结果。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:21]

在旧版本中，每次运行都会成为一个独立的standalone task。这使得工作能够按时运行，但它并不总是能自然地连接回原始工作。用户仍然需要在不同任务中寻找结果、重建上下文，或重新说明他们希望 Manus 维护的 artifact。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:22]

现在，调度工作可以保持在同一任务上下文中。Manus 可以从任务现有的指令、文件、对话和结果继续，而不是每次从零开始。对于在 Project 中组织的工作，调度任务也可以复用已在 Project 中定义的共享设置，包括文件、skills、connectors、指令和输出标准。调度跟随工作所在的地方，而不仅仅是日历上的时间。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:23-24]

**核心价值**：在知识工作场景中，绝大多数重复性工作的价值来自于累积的上下文——昨天的 standup 总结需要参考前几天的讨论，仪表盘更新需要保留同一份 artifact，客户反馈摘要需要持续叠加新的反馈条目。如果每次调度都创建全新的独立任务，历史的上下文就会丢失，AI 助手就变成了每次都需要重新了解背景的新员工。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:21-24]

## 为 Web App 添加调度行为

另一个重要上下文是 Web App 本身。使用 Manus 构建的 Web App 现在可以包含自己的调度操作。当 App 需要刷新数据、运行脚本、更新仪表盘、发送提醒或生成周期性摘要时，这些都变得自然而然。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:26]

重要的变化在于，调度成为了 App 行为的一部分。用户无需仅仅为了保持常规工作运转而打开页面。如果一个 App 需要每天早上更新数据或每周生成报告，Manus 可以将这个调度直接添加到 App 本身。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:27]

这代表了 Manus 从"AI 助手"向"AI 原生应用平台"的战略延伸。传统的 SaaS 应用如果要添加自动化，通常需要 Webhook + 外部调度服务的组合方案；现在，AI 应用自身就能携带行为——数据刷新、报表生成、定时提醒都可以成为 App 自身的内置能力。这降低了非技术用户的使用门槛，让自动化从"配置外部工具"变成"告诉 AI 你想要什么"。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:26-27]

## 增强可追踪性：侧边栏、日历视图和运行卡片

随着调度任务进入更多上下文，可见性变得更加重要。用户不仅需要知道某事是否按时运行，还需要知道接下来会发生什么、已经运行了什么，以及在哪里检查每次运行的结果。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:30]

Scheduled Tasks 2.0 添加了更清晰的方式来审查日程、即将到来的运行和运行历史。侧边栏显示调度工作及其关联的运行。日历视图让时间更容易理解。运行卡片或标签可以引导用户回到相关任务，让他们能够检查特定执行的结果。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:31]

**设计意义**：调度任务的可见性设计是提升用户信任的关键。让用户清楚看到"什么会运行"、"上一次运行了什么"、"结果在哪里"，是 AI 自动化工具从"黑箱"走向"可信助手"的设计基础。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:29-31]

## 灵活的执行选项与高级设置

当调度任务不仅仅是一个时间设置时，编辑界面需要给用户更多控制。Scheduled Tasks 2.0 让用户能够从一个地方调整 prompt、时间和高级设置，使得创建后的周期性任务更容易调优。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:34]

核心控制选项包括：

**运行选项（Run Options）**：让用户选择每次运行是在同一任务内继续，还是作为独立任务运行。当上下文重要时选择同一任务继续，当每次运行需要独立存在时选择独立任务。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:35]

**跳过确认（Skip Confirmations）**：允许可信的工作流在发送、发布或张贴前不需要每次请求批准。这是一个有意义的工程权衡——对于高频、重复、低风险的操作（如每天发送内部摘要、更新数据看板），每次运行时都要求人工确认会扼杀自动化价值。Skip Confirmations 的前提是"可信的 workflow"——这个信任需要通过前期的人工审核和权限设计来建立。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:35]

**连接器（Connectors）**：让调度任务将连接的 App 作为相关数据源使用，使周期性工作能够利用已连接到 Manus 的工具中的相关信息。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:35]

**高级设置**：用户可以为任务选择 agent，将 schedule 附加到 Project 以使用其配置，并在工作流需要时使用云端计算资源。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:36]

---

## 深度分析

### 1. 调度器架构：从"全局时钟表"到"上下文宿主"

把 Scheduled Tasks 2.0 的功能面摊开看，它的架构选择可以概括为一句话：调度不再是挂在全局时钟上的独立作业，而是附着在某个工作空间（task / Project / Web App）上的一种属性。旧模型里，调度器只维护一张"cron 表"——时间表达式加一个待执行的 prompt，每次触发都生成一个 standalone task，执行完即与历史脱钩。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:22] 新模型里，调度器维护的是"调度项与工作空间的绑定关系"：它可以指向同一个任务（从既有指令、文件、对话和结果继续），可以附加到一个 Project（复用其文件、skills、connectors、指令和输出标准），也可以直接内嵌进一个 Web App。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:23-24]

这个架构可以用两条正交的轴来理解：**时间轴**回答"什么时候运行"（这是 1.0 已经解决的问题），**上下文轴**回答"在哪里运行、携带什么、更新哪个 artifact"（这是 2.0 新增的维度）。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:17-18] 执行环境配置（选择 agent、附加 Project、按需使用云端计算资源）则说明调度项已经是一个有完整运行时语义的对象，而不只是一个定时触发的字符串。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:36] 换句话说，2.0 把"调度"从一个提醒服务升级成了一个轻量的持久化工作流引擎——只不过它的状态存储不是数据库表，而是对话上下文本身。

值得注意的是 Web App 内嵌调度这条路径：调度行为成为 App 自身的一部分后，App 从"被动被调用的界面"变成"主动执行的程序"。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:27] 传统 SaaS 要做同样的事，需要 Webhook 加外部调度服务的组合，编排逻辑住在应用之外；而 Manus 的做法让编排逻辑随 App 分发，这本质上是把 cron 的职责从基础设施层挪进了应用层。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:26-27]

### 2. 触发语义：when 之外的三个变量

原文对触发语义的表述非常精确：调度工作"不再仅仅是关于什么时候运行，还包括在哪里运行、向前携带什么上下文、以及应该持续更新哪个 artifact"。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:17] 这实际上把一次触发从单变量事件（时间到了）变成了多变量求值（时间 × 空间 × 上下文 × 目标 artifact）。Run Options 把这个选择权显式交给用户：上下文重要时在同一任务内继续，每次运行需要独立成立时用独立任务。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:35]

最有分析价值的是第三个变量——"持续更新哪个 artifact"。原文的使用指引专门强调：如果工作应该持续更新同一个 artifact，就要把它明确指名出来，比如同一份 dashboard、报告或摘要。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:51] 这相当于给调度任务定义了一个**收敛目标**：每次运行不是产出一份孤立的新文档，而是让同一个具名对象朝最新状态演进。这个细节决定了两种截然不同的使用模式——"每次运行 = 新产物"（独立任务模式）和"每次运行 = 同一产物的第 N 次修订"（同任务模式），而用户的显式命名是调度器区分两者的锚点。这与 [[concepts/agentic-workflow-patterns]] 中"状态外置、可恢复"的思路是同构的，只是这里的外置载体是对话上下文加具名 artifact。

### 3. 可靠性与信任模型：从"执行正确"到"可被检验"

需要诚实地指出：原文并未描述自动重试、失败告警或幂等保障这类传统调度器的可靠性机制。2.0 的可靠性叙事走的是另一条路——**事后可检验**而不是事前保障。它提供的核心机制是可见性基建：side panel 展示调度工作及其关联的运行，schedule 和 calendar 视图让时间安排可读，run card 或标签可以跳回相关任务检查某次具体执行的输出。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:31] 也就是说，"出了问题怎么办"的答案不是系统自动修复，而是用户能快速发现哪次运行不对、回到现场、修正 prompt 或设置后继续。这在 AI 工作流里是合理的取舍——LLM 的失败模式（语义漂移、上下文污染）往往无法靠重试解决，只能靠人工检视和修正。

信任模型的另一半是 Skip Confirmations。原文将其界定为"可信工作流"的特权：允许 Manus 在发送、发布、张贴前不再请求批准。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:35] 这实质上是一条信任边界——确认关卡（human-in-the-loop gate）从"每次运行的固定成本"变成"按风险级别配置的选项"。高频低风险操作关闭确认以保住自动化价值，低频高风险操作（对外发布）保留关卡。风险分级的前提恰恰是前一条的可见性：用户必须先有能力检验运行结果，才谈得上放心地关掉确认。可见性基建因此不只是 UI 功能，而是整个信任模型的地基。

### 4. 用例光谱：上下文依赖度决定配置选择

把原文给出的可能性清单和使用示例放在一起，可以看出一个清晰的决策维度：**上下文依赖度**。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:39-46] 光谱的一端是强上下文依赖型工作——每日 standup 摘要、research thread、需要持续叠加的客户反馈总结——它们的价值来自历史累积，适合"同一任务内继续"加具名 artifact。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:21] 中间是团队规范化型工作——Project 级周报——它依赖的不是对话历史而是共享配置（文件格式、输出标准、connectors），适合把 schedule 附加到 Project。光谱另一端是自包含型工作——Web App 的每日数据刷新和简报生成——它不依赖对话历史，最适合直接内嵌进 App。 ^[raw/articles/introducing-scheduled-tasks-2-0.md:55-57]

这个光谱给实践者的启发是：选错模式的代价是隐蔽的。把强上下文工作配成独立任务，每次运行都会丢失历史，产出质量不升反降；把自包含工作配成同任务继续，上下文会无谓膨胀，成本和噪音随之上升。原文"到周期性工作所属的地方去告诉 Manus"这句设计原则， ^[raw/articles/introducing-scheduled-tasks-2-0.md:48] 实际上是把模式选择内建到了空间语义里——你在哪里提出调度请求，调度器就默认把哪里的上下文当作运行环境。这也是 [[concepts/llm-observability-4-layer-model]] 所讨论的可观测性分层在产品层的体现：把"系统在做什么"暴露出来，用户才能安全地委派更多自主权。

---

## 实践启示

1. **在设计重复性 AI 工作流时，优先选择"在同一任务内继续"而非"创建新任务"**——这保留了历史上下文，使 AI 的每次执行都比上一次更有价值。 

2. **将高频低风险的自动化（日报生成、数据刷新）配置 Skip Confirmations**，同时为低频高风险操作（对外发送、发布内容）保留人工确认关卡。

3. **利用 Project 上下文机制建立团队知识沉淀**：在 Project 中维护标准操作规范（文件格式、输出标准、connector 配置），调度任务会自动复用这些设置，无需在每次触发时重新定义。

4. **Web App 开发者应考虑将 AI 调度能力作为差异化特性**：特别是对于数据看板、监控仪表盘、报告生成类应用，内嵌调度使产品从"用户主动查看"升级为"系统主动推送"。

5. **调度任务的可见性设计（side panel、calendar view）是提升用户信任的关键**：让用户清楚看到"什么会运行"、"上一次运行了什么"、"结果在哪里"，是 AI 自动化工具从"黑箱"走向"可信助手"的设计基础。

---

## 使用示例

使用 Scheduled Tasks 2.0 无需记住复杂的设置流程。只需前往周期性工作所属的位置，然后告诉 Manus 你想要什么调度： ^[raw/articles/introducing-scheduled-tasks-2-0.md:48]

- **任务内摘要**："Every weekday at 9 AM, summarize the open action items in this task and remind me what needs follow-up today."
- **Project 级报告**："Every Monday, update the customer feedback summary in this Project using the files and format already here."
- **Web App 自动刷新**："In this web app, refresh the dashboard data every morning and generate a short daily summary."

## 技术架构要点

| 功能维度 | 描述 |
|---------|------|
| 上下文持久性 | 调度任务保留任务内的指令、文件、对话和历史结果 |
| Project 共享 | 调度任务复用 Project 级别的文件、skills、connectors、指令和输出标准 |
| Web App 嵌入 | 调度成为 App 自身行为，无需外部 Webhook 或调度服务 |
| 执行环境 | 支持选择 agent 类型、云端计算资源 |
| 连接集成 | 通过 connectors 接入外部数据源作为调度任务输入 |

> [!contradiction] 另见：[[entities/karpathy-vibe-coding-agentic-engineering-v2|Karpathy: Vibe Coding]] — 对于 AI 辅助编程中的"上下文保留"问题持不同视角，认为过度依赖上下文累积可能导致"锁定效应"

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
