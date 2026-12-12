---
title: "Introducing Claude Tag"
type: entity
tags: [anthropic, claude, agent, multi-agent, tagging, context-management, slack, enterprise]
created: 2026-06-24
updated: 2026-12-07
review_value: 7
review_confidence: 8
review_recommendation: worth-reading
review_stars: 4
sources: [raw/articles/introducing-claude-tag, raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026, raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026]
confidence: 0.9
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Introducing Claude Tag

> **Background**：Anthropic 官方 2026-06-24 发布的产品公告，介绍 Claude Tag——一种在 Slack 中以团队成员身份工作的 Agent 协作机制。Anthropic 内部 65% 的产品代码由 Claude Tag 创建，展示了 Agent 在企业协作场景中的实际采用程度。

## 摘要

Claude Tag 是 Anthropic 推出的 Agent 协作框架，允许 Claude 以团队成员身份加入 Slack 频道。用户通过 @Claude 标签来委派任务，Claude 在后台异步工作并返回结果。关键特性包括多人协作、上下文学习、主动行为和异步工作。Anthropic 内部 65% 的产品代码由 Claude Tag 创建，证明了 Agent 在企业环境中的高采用率。^[raw/articles/introducing-claude-tag.md]

## 核心要点

### 1. 多人协作的 Agent 模式

Claude Tag 的核心创新在于**多人协作**：^[raw/articles/introducing-claude-tag.md]


- 在给定的 Slack 频道中，只有一个 Claude 与所有人互动
- 任何人都可以看到它正在做什么，并从上一个人离开的地方继续对话
- 这与单一聊天或单一任务的工作方式完全不同——更像是与团队成员协作

这种模式解决了传统 Agent 交互的一个关键问题：**上下文孤岛**。在传统模式中，每个用户与 Agent 的交互是独立的，Agent 无法从团队的集体知识中受益。^[raw/articles/introducing-claude-tag.md]

### 2. 上下文学习与积累

Claude Tag 的另一个关键特性是**持续学习**：^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]


- Claude 跟随频道的对话，逐步构建对工作的理解
- 用户不需要每次都从头解释事情
- 如果获得权限，Claude 可以从其他 Slack 频道和数据源自动学习
- 这为它提供了提供最佳工作所需的**隐性知识**

这种上下文积累机制使得 Claude Tag 能够随时间变得更有效，而不是每次交互都从零开始。^[raw/articles/introducing-claude-tag.md]

### 3. 主动行为与异步工作

Claude Tag 支持**主动行为**（如果启用了"ambient"模式）：^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]


- 主动更新用户可能需要知道的信息
- 标记来自频道和工具的相关信息
- 跟进已安静但未解决的线程或任务

同时，Claude Tag 支持**异步工作**：^[raw/articles/introducing-claude-tag.md]

- 设置任务后，用户可以专注于其他优先事项
- Claude 可以为自己安排任务，自主执行项目数小时或数天
- Anthropic 内部现在花更多时间将任务并行委派给多个 Claude

### 4. 权限与安全模型

Claude Tag 的权限设计针对企业环境：^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]


- 管理员指定模型可以访问哪些工具和信息，在哪些频道中
- 为不同用途创建独立的 Claude 身份
- 销售工作的 Claude 不会将记忆传递给工程工作的 Claude
- 也不会给工程师访问销售数据或工具的权限
- 管理员可以设置 token 支出限制（组织和频道级别）
- 可以查看 @Claude 所做的一切的日志

### 5. 技术实现

Claude Tag 使用 **Opus 4.8** 模型，替代了现有的 Claude in Slack 应用。迁移期为 30 天，Anthropic 为符合条件的 Enterprise 和 Team 组织提供启动积分。^[raw/articles/introducing-claude-tag.md]

## 深度分析

### 从 Claude Code 到 Claude Tag：产品谱系上的演化分支

Anthropic 官方将 Claude Tag 明确定位为 Claude Code 演化的起点（the beginning of an evolution of Claude Code），并说明它让模型更加主动、且能与完整团队协作^[raw/articles/introducing-claude-tag.md:15-15]。这个定位值得细读：Claude Tag 并不是 Slack 机器人的一次换皮，而是把 Claude Code 与 Cowork 已经验证的「任务拆解为若干阶段、逐阶段用工具执行、完成后在会话中回报」的 agentic 工作流^[raw/articles/introducing-claude-tag.md:21-21]搬进了团队协作空间。它继承的是 Claude Code 的 harness 能力（工具调用、多阶段规划、自主推进），替换掉的是交互界面与协作半径——从一对一的私人会话扩展为频道内人人可见的共享会话^[raw/articles/introducing-claude-tag.md:25-25]。

### 多人共享 Agent 会话：一个新的交互原语

公告中关于 multiplayer 的表述有一个容易被忽略的结构性含义：在给定 Slack 频道里「只有一个 Claude 与所有人互动」，任何人都能看到它正在做什么，并从上一个人中断的地方接续对话；官方直接点明这与单一聊天或单一任务的工作方式完全不同，更像是与一个队友协作^[raw/articles/introducing-claude-tag.md:25-25]。这实际上引入了一个新的交互原语：Agent 的会话状态不再是用户私有的，而是频道级的公共资源。直接后果是协作摩擦下降——同事不必向 Agent 重复交代背景，也不必靠人肉转发来同步 Agent 的产出；间接后果是 Agent 的行为对整个团队可见、可纠正，形成一种天然的对齐与监督机制。基础能力上，这依赖 Claude 以团队成员身份加入被授权的频道、连接组织选择的工具、数据乃至代码库^[raw/articles/introducing-claude-tag.md:13-13]。

### 上下文积累：组织隐性知识的操作化

Claude Tag 的第二个支柱是随时间学习：Claude 跟随频道对话逐步构建对工作的理解，用户无需每次从头解释^[raw/articles/introducing-claude-tag.md:27-27]。更进一步，若获得授权，它可以自动从其他 Slack 频道和数据源学习——但官方明确排除了私有频道（It doesn't report from private channels）^[raw/articles/introducing-claude-tag.md:27-27]。官方对这一机制的目标用了 tacit knowledge（隐性知识）一词^[raw/articles/introducing-claude-tag.md:27-27]，这是全文最有分量的概念选择：Claude Tag 的价值积累不在模型权重，而在频道上下文——它把散落在对话流中的组织隐性知识转化为 Agent 可直接调用的操作上下文。结合它「记住相关频道信息、规划未来任务」的基础能力^[raw/articles/introducing-claude-tag.md:13-13]，可以判断上下文积累机制而非模型本身，才是这套产品的核心资产。

### Ambient 主动性与异步自治：Agent 获得自己的时间线

主动性分为两个层次。其一是 ambient 行为：主动推送用户可能需要知道的信息、标记来自所在频道与已连接工具的相关信息、跟进那些「已安静但未解决」的线程或任务^[raw/articles/introducing-claude-tag.md:29-29]——最后一点尤其关键，它意味着 Agent 不只响应新事件，还维护一条未解决问题的工作队列。其二是异步自治：用户布置任务后可专注于其他优先事项，Claude 甚至能为自己安排任务，在数小时或数天的时间尺度上自主推进项目^[raw/articles/introducing-claude-tag.md:31-31]。官方披露的内部使用形态是「把任务并行委派给多个 Claude」^[raw/articles/introducing-claude-tag.md:31-31]——工作组织方式由此从一个人顺序驱动一个 Agent，变成一个人调度一支 Agent 编队，管理对象从单个任务变为任务组合。

### 65% 代码创建率：生产级 Agent 的实证锚点

公告中最常被引用的数字是：今天 Anthropic 产品团队 65% 的代码由内部版本的 Claude Tag 创建，且 @Claude 已成为 Anthropic 完成工作的主要方式之一^[raw/articles/introducing-claude-tag.md:15-15]。这个数字应结合三点解读。第一，它出自 Anthropic 自己的生产环境而非演示场景，意味着 Agent 产出已通过生产代码的质量门槛。第二，官方紧接着说明同样的模式正扩散到工程之外——用 @Claude 追查产品指标与数据、处理支持工单、甚至定位疑难 bug 的根因^[raw/articles/introducing-claude-tag.md:15-15]，说明该机制的价值不绑定代码场景，而是通用的任务委派模式。第三，「65%」是比例而非总量，它度量的是 AI 在创建侧的渗透率，隐含人机分工已从「人写代码、AI 辅助」翻转为「AI 创建、人审查与定方向」。

### 身份—权限架构：为「非人类成员」设计的组织边界

公告用「为不同用途创建独立的 Claude 身份」描述其权限模型^[raw/articles/introducing-claude-tag.md:39-39]：管理员在工作区级别指定模型可访问哪些工具与信息、在哪些频道，一切（包括记忆）都被限定在管理员定义的频道范围内；为销售设置的 Claude 不会把记忆传给工程 Claude，也不会给工程师接触销售数据或工具的权限^[raw/articles/introducing-claude-tag.md:39-39]。配套治理手段包括组织与频道两级的 token 支出限额，以及记录 @Claude 所做的一切及每项任务发起人的完整日志^[raw/articles/introducing-claude-tag.md:41-41]。权限设置完成后，频道内的所有人可以立即开始 @Claude，无需任何用户侧配置^[raw/articles/introducing-claude-tag.md:41-41]——治理成本集中在管理员一侧，普通成员的使用摩擦被压到接近于零。这套设计的隐含判断是：当 Agent 成为常驻团队成员，必须把它当作一种新的「非人类身份」纳入组织的访问控制与审计体系，而不是借用任何人类用户的权限。

### 落地路径：四步接入、30 天迁移与 Opus 4.8

产品节奏上，Claude Tag 以 beta 形式面向 Claude Enterprise 与 Team 客户发布，目标是扩展到团队工作的更多场所；选择 Slack 首发的理由是它是团队与 AI 协作的自然家园，也是 Anthropic 日常工作的主要发生地^[raw/articles/introducing-claude-tag.md:17-17]。接入路径被压缩为四步：配对 Slack 工作区、给 Claude 接入工具、设定组织月度支出限额、先在私有频道中测试确认可用^[raw/articles/introducing-claude-tag.md:43-48]。对存量用户，Claude Tag 直接替代现有的 Claude in Slack 应用，管理员可在 30 天内选择迁移，Anthropic 向符合条件的组织发放启动积分供全公司试用^[raw/articles/introducing-claude-tag.md:50-50]。模型底座为 Opus 4.8^[raw/articles/introducing-claude-tag.md:52-52]。值得注意的是「先在私有频道测试」这一官方推荐步骤与权限模型中的记忆隔离共同表明：Anthropic 对 Agent 失控风险的谨慎程度与其能力宣传是对等的。这背后还有一个贯穿全文的设计前提：@Claude 对敏感数据与任务专用工具的访问可以被非常紧密地管控^[raw/articles/introducing-claude-tag.md:37-37]——信任模型先于功能列表，是整个产品叙事的底层顺序。

### 私信通道：公共身份下的私有交互面

除了频道内的共享会话，公告还保留了 DM 通道：用户可以给 Claude 发送私信，它会使用用户个人设置的工具与连接器私下回复^[raw/articles/introducing-claude-tag.md:33-33]。这个细节常被忽视，但它在架构上很微妙：同一个 Agent 身份同时服务两个上下文层级——频道级（共享、多人可见）与个人级（私有、使用个人连接器）。这意味着「上下文私有」并非被 multiplayer 模式完全取代，而是分层共存：团队知识沉淀在频道上下文中，个人偏好与私有工具留在私信侧。对产品设计者而言，这是一个可复用的模式——共享上下文负责组织级智能，私有通道负责个体适配，两者不互相污染。

### 基础设施需求与产品边界

综合全文，Claude Tag 对企业 Agent 基础设施提出四个可观察的要求：频道级的共享上下文存储；跨频道但可授权管控的学习通道（私有频道被硬性排除^[raw/articles/introducing-claude-tag.md:27-27]）；细粒度的身份与权限隔离，含记忆隔离与按用途拆分的多个身份^[raw/articles/introducing-claude-tag.md:39-39]；以及面向 Agent 行为的全量审计与两级成本控制^[raw/articles/introducing-claude-tag.md:41-41]。同时它划出了清晰的产品边界：Slack 首发、记忆限定在授权频道内、异步任务依赖被授予的工具集合与连接器^[raw/articles/introducing-claude-tag.md:13-13]。这与 [[entities/anthropic-claude-cowork-task-boundary-5-signals-6-stages|Claude Cowork Task Boundary]] 所刻画的协作边界演进相互印证：Agent 正沿着「单人会话 → 多人共享会话 → 组织级非人类身份」的路径逐级上升，而 Claude Tag 是这条路径上第一个以组织身份运营的生产级实现。

## 实践启示

### 对企业 Agent 采用的建议

1. **从 Slack 开始**：Slack 是团队协作的自然起点，降低了采用门槛
2. **定义清晰的权限边界**：不同团队的 Agent 应该有独立的上下文和权限
3. **从小范围试点开始**：先在一个频道或团队中测试，再逐步扩展
4. **投资上下文工程**：Agent 的效果很大程度上取决于它能访问多少上下文

### 对 Agent 产品设计的启示

1. **多人协作是关键差异化**：单用户 Agent 的价值有限
2. **上下文积累是核心竞争力**：Agent 应该随时间变得更聪明
3. **主动行为增加粘性**：被动响应的 Agent 容易被遗忘
4. **异步工作扩展使用场景**：同步交互限制了 Agent 的应用范围

### 对 Agent 安全的考量

1. **权限隔离至关重要**：不同业务线的 Agent 必须有独立的上下文
2. **审计日志是必需品**：企业需要追踪 Agent 的所有行为
3. **Token 支出控制**：防止 Agent 产生意外的高额费用

## 相关实体

- Claude Cowork Task Boundary — Claude 协作边界分析
- [[entities/claude-code-agent-view|Claude Code Agent View]] — Claude Code 的 Agent 架构
- [[concepts/context-engineering|Context Engineering]] — 上下文工程的理论与实践
- [[entities/agent-harness-context-management-working-set|Agent Harness Context Management]] — Agent 上下文管理

## 第 2 来源 — 新智元报道：Claude Tag 的独立身份与频道权限架构

2026 年 6 月 23 日发布的 Claude Tag 本质上是一个常驻 Slack 频道的 AI 团队成员——有自己的身份、自己的账号、自己的审计轨迹。Anthropic 称之为「智能体身份（agent identity）」。^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]

Claude Tag 最核心的设计不是产品功能，而是**权限架构**。传统 AI 助手用人类账号的权限，但 Claude Tag 是多人的——一个频道里三五个人轮流 @它，用谁的权限都不对。Anthropic 的解法是「谁的权限都不借，直接给 AI 发自己的工牌」。^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]

权限不跟人走，而是跟着频道走。管理员在工作区级别定义基线身份，频道级别做覆盖——工程频道给 GitHub 和数据仓库权限，CRM 锁死在该频道，法务频道有独立的工具箱。Claude 在法务频道中学到的东西永远不会出现在工程频道。撤权更简单：撤销一个身份，Claude 在所有接入点同时断开。^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]

Ramp 2026 年 5 月数据显示，34.4% 的美国企业已在用 Claude 付费订阅，超过 OpenAI 的 32.3%。大型企业中非人类身份数量是员工数的 50 到 80 倍。^[raw/articles/claude-tag-agent-identity-slack-xinzhiyuan-2026.md]

---

## 第 3 来源 — 架构师 JiaGouX 报道：Karpathy 三段式 LLM UI/UX 范式 + Boris Cherny 原话（2026-06-30）

> Source: [[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026|原文存档]]^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]
> Author: 架构师（JiaGouX） ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]
> Date: 2026-06-30 ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

本来源为 Claude Tag 发布新闻的跟进报道，核心增量是 **Andrej Karpathy 的 LLM UI/UX 三阶段演化框架**，为 Claude Tag 提供了宏观历史定位。 ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

### 核心增量

1. **Karpathy 三段式 LLM UI/UX 范式**（本来源独家）： ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]
   - **第一范式**：LLM 是一个你需要专门访问的网站（ChatGPT 等 chat 界面）
   - **第二范式**：LLM 是一个你下载到电脑上的应用程序（Claude Desktop、Copilot 等本地 App）
   - **第三范式**：LLM 是一个具备组织级工具和上下文的、自包含的、持久化的异步实体，与人类团队并肩工作（Claude Tag）
   - 这是 Claude Tag 首次被纳入 LLM 交互模式的宏观演化框架，前 2 来源均未涉及

2. **Boris Cherny 原话**（本来源独家引用）："在 Slack 中 @Claude，它就能像同事一样在频道里与你协同工作。它具备主动性、支持多用户协作，并且拥有独立的身份和记忆。这不仅仅是一个 Slack 机器人。在过去几个月里，它彻底改变了我们使用 Claude 的方式。"

3. **Ambient behavior 细化描述**（比前 2 来源更具体）："标记来自所处频道和已连接工具的相关信息，跟进那些已搁置但尚未解决的线程或任务"——不仅是"主动更新"，还包括**未解决问题追踪** ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

### 与已有来源的衔接

- **Karpathy 三范式框架**（本来源独家）与 [[concepts/context-engineering|Context Engineering]] 的"人机交互演化"叙事一致——从"访问网站"到"本地应用"到"内嵌团队成员"，每一步都对应交互模式的抽象层级提升
- **Ambient behavior 的未解决问题追踪**（本来源独家补充）补全了第 1 来源"主动行为"定义的**遗漏方向**——不仅"提醒新信息"，还"追踪已发现的未解决问题"
- **Boris Cherny 原话**提供了第 1 来源（Anthropic 官方公告）所缺少的**个人视角**——官方公告偏技术规格，Boris 原话偏使用体验

### 关键独到判断

> "Karpathy 看来，这是 LLM UI/UX 的第三次重大重构。第一种范式：LLM 是一个你需要专门访问的网站。第二种范式：LLM 是一个你下载到电脑上的应用程序。第三种范式：LLM 是一个具备组织级工具和上下文的、自包含的、持久化的异步实体，与人类团队并肩工作。" ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

> "如果你曾使用过 Claude Code 或 Cowork，就会对 Claude Tag 感到熟悉。只需用简单的语言 @Claude 并提出需求，它就会将任务拆解为若干阶段，然后利用其拥有的工具逐一执行。" ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

> "它还可以为自己安排任务，在数小时或数天内自主推进项目。" ^[raw/articles/claude-tag-karpathy-three-paradigms-jiagoux-2026.md]

→ [[raw/articles/introducing-claude-tag|原文存档]]
