---
title: "刚刚Opus 4.7发布，相比4.6核心变化，与Claude Code搭配最佳实践"
created: 2026-05-16
updated: 2026-12-07
source: "[[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践|原文存档]]"
type: entity
value: 7
tags: [claude-code, anthropic, aws, engineering, ai]
review_value: 9
sources: [raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践]
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

[[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践]] ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

###  Claude Opus 4.7 正式发布：
Anthropic 今天发布了 Opus 4.7。定价与 4.6 持平（每百万 Token 为  $5 / $  25），现已在 API、Amazon Bedrock、Google Vertex AI 和 Microsoft Foundry 同步上线。   ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

###  相比 Opus 4.6 的核心变化：
* ** 编程能力（显而易见的提升）：  ** 在最复杂、长周期的软件工程任务中进步最大。早期测试者反馈，现在可以将以前需要人工监督的工作直接交给它。Opus 4.7 现在会在提交结果前  ** 自行验证  ** 输出。
* ** 视觉能力：  ** 支持长边最高 2,576px（约 375 万像素）的图像，比以往任何版本的 Claude 提升了 3 倍以上。这对于需要读取密集截图和提取图表的"电脑操作智能体（Computer-use agents）"来说是真正的杀手锏。
* ** 指令遵循：  ** 现在会非常"字面化"地解读指令。Anthropic 明确警告：针对 4.6 优化的提示词（Prompts）可能会失效或产生非预期输出。现有的测试框架需要重新调优。
* ** 记忆力：  ** 在跨多会话的长程工作中，基于文件系统的记忆处理能力更强。
* ** 现实世界知识工作：  ** 在 Finance Agent（金融智能体）评测和 GDPval-AA（针对金融、法律等高经济价值知识工作的第三方评测）中达到了行业领先水平（SOTA）。

###  今日上线的新功能：
* ** 新增  ` xhigh  ` 努力等级：  ** 介于 high 和 max 之间。允许用户在"推理深度"与"响应延迟"之间进行更精细的控制。Claude Code 现已将所有方案的默认值设为  ` xhigh  ` 。
* ** 任务预算（Task budgets）：  ** API 端开启公开测试。
* ** Claude Code 中的  ` /ultrareview  ` ：  ** 专属的审查模式，用于标记 Bug 和设计缺陷。Pro 和 Max 用户拥有 3 次免费额度。
* ** 自动模式（Auto mode）扩展：  ** 现已面向 Claude Code Max 用户开放。Claude 可以代表你做出决策，减少干扰，且风险低于"完全跳过权限确认"。
* * *

###  坦诚的注意事项（Caveats）：
1. ** 新分词器（Tokenizer）：  ** 同样的输入内容，Token 消耗会增加 1.0 到 1.35 倍，具体取决于内容类型。
2. ** 思考成本：  ** 在高努力等级下，Opus 4.7 会思考得更久，尤其是在智能体多轮对话的后期，输出的 Token 数量会更多。
3. ** 安全概况：  ** 与 4.6 大致持平。提升了诚实度和抗提示词注入（Prompt Injection）的能力，但在受控物质的伤害减少建议方面，规避机制略微变弱。
4. ** 定位：  ** 能力依然弱于  ** Claude Mythos Preview  ** （符合预期），后者仍处于 Anthropic 的限量发布阶段。Opus 4.7 是网络安全保护措施的"试验场"，这些技术最终将支持 Mythos 的大规模推广。

* * *
** 总结：  ** 相对于 4.6，这是一次极具意义的升级，精准击中了 Anthropic 核心客户群最在意的三个痛点：  ** Agent 编程的可靠性  ** 、  ** 电脑操作 Agent 的视觉能力  ** ，以及  ** GDPval-AA 等知识工作基准表现  ** 。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
虽然明显逊色于 Mythos，但依然是一个非常扎实的迭代更新！^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

Opus 4.7
Claude Code 负责人 Boris Cherny 也总结了关于  ** Opus 4.7  ** 的重磅更新！这次更新的核心在于增强了模型的  ** Agent（代理）能力  ** ，让它能更自主地处理长期任务。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

###  1/ 自动模式 = 告别权限弹窗
** Opus 4.7 非常擅长处理复杂且耗时长的任务  ** ，例如深度调研、代码重构、构建复杂功能，以及持续迭代直到达到性能基准。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
在过去，当模型执行此类长任务时，你只有两种选择：要么像"当保姆"一样守在旁边盯着它运行，要么就得冒风险使用  ` --dangerously-skip-permissions  ` （危险：跳过权限确认）参数。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
** 我们最近推出了"自动模式"（Auto mode）作为一种更安全的替代方案。  ** 在这种模式下，所有的权限请求都会被路由到一个基于模型的分类器，由它来判定该命令是否可以安全运行。如果判定安全，系统就会自动批准执行。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
** 这意味着当模型运行时，你再也不需要守在旁边。  ** 不仅如此，这还意味着你可以  ** 并行运行多个 Claude 实例  ** 。一旦其中一个 Claude 开始进入状态（cooking），你就可以把注意力转向下一个。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
** 自动模式现已面向 Max、Teams 和 Enterprise 用户开放，支持 Opus 4.7。  ** ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

* ** CLI：  ** 按  ` Shift-tab  ` 即可进入自动模式。
* ** 桌面版或 VSCode：  ** 在下拉菜单中选择即可。

###  2/ 新技能：  ` /fewer-permission-prompts `
** 我们还发布了一项名为  ` /fewer-permission-prompts  ` 的新技能。  ** 它会扫描你的会话历史，识别出那些本质安全、但在执行时会反复触发权限弹窗的常用 bash 和 MCP 命令。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
随后，它会为你推荐一个清单，建议你将这些命令添加到权限的  ** 白名单 (allowlist)  ** 中。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
你可以利用这个功能来精细化调整权限设置，避免不必要的干扰——特别是如果你不打算开启"自动模式 (auto mode)"的话，这个功能尤为实用。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

###  3/ 内容回顾（Recaps）
** 为了给 Opus 4.7 的发布铺路，我们本周早些时候上线了 Recaps（回顾）功能。  ** Recaps 是对 Agent 已完成工作和后续计划的简短总结。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
当你离开一个长时间运行的会话，几分钟或几小时后再回来查看进度时，这个功能极其好用。^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


###  4/ 专注模式（Focus mode）
** 我最近非常喜欢 CLI（命令行界面）中新增的"专注模式"。  ** 它会隐藏所有的中间执行过程，让你完全专注于最终结果。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
目前的模型已经进化到了这样一个阶段：我基本上可以放心地信任它能运行正确的命令并进行准确的修改。我只需要关注最终的产出。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
使用  **` /focus  ` ** 命令即可切换开启或关闭。^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


###  5/ 配置你的"努力程度"（Effort level）
** Opus 4.7 采

## 深度分析
### 核心能力跃升的本质
Opus 4.7 相比 4.6 的核心变化，本质上是 Anthropic 在 **Agent 自主性** 方向上的重大推进。编程能力的提升不只体现在代码生成质量上，更体现在"自行验证输出"这一关键能力上——这意味着模型从单纯生成结果的工具，演进为能够主动闭环验证的自主 Agent。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### Token 消耗增加的深层含义
新分词器导致 Token 消耗增加 1.0–1.35 倍，这是一个需要认真对待的成本变化。但结合"自适应思考"机制来看，这一成本增加并非纯负面影响：模型现在能够更智能地判断何时需要深度思考、何时快速响应，在复杂任务上投入更多思考 token，同时在简单任务上节省开支。对于企业级部署而言，这意味着需要重新评估每个场景的 ROI 模型的智能提升与成本增加的平衡点，需要根据具体任务类型重新校准。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### 视觉能力对 Agent 架构的影响
长边 2,576px（约 375 万像素）的图像支持，使得 Computer-use Agent 能够处理更复杂的视觉信息。这意味着 Agent 的感知边界显著扩展——不仅能读取密集截图，还能提取图表、识别 UI 状态、进行复杂的多图对比分析。这对于需要操作 GUI 的自动化场景是重大利好。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### 指令遵循的"字面化"陷阱
Anthropic 明确警告 4.6 优化的 Prompts 可能失效，这一点至关重要。"字面化"解读意味着模型会更严格地按指令执行，而非根据隐含意图做推断。这对 Prompt 工程提出了更高要求：需要更精确地表达意图，避免歧义。这既是挑战也是机会——更可预测的行为有助于构建更稳定的 Agent 工作流。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### Auto mode 的权限委托机制与信任分级
Auto mode 的机制本质是把权限决策从"人审每条命令"改为"模型分类器自动判定"：所有权限请求被路由到一个基于模型的分类器，由它判断命令是否可安全运行并自动批准。这填补了长期存在的两难——要么全程盯守，要么冒险使用 `--dangerously-skip-permissions`。从治理视角看，这构成四级信任阶梯：人工逐条审批 → `/fewer-permission-prompts` 扫描会话历史、将高频安全命令列入白名单 → 分类器自动判定 → 跳过权限。配套的 Recaps 与 Focus mode 解决另一半问题：当人不盯过程时，靠回顾摘要与只看最终产出维持对长任务的可观测性。信任分级的价值在于把人机协作的重心从审批每个操作上移到审批整体策略。

### 交互组织范式：从结对程序员到可委派的工程师
官方最佳实践明确提出应把 Opus 4.7 当作"可委派任务的能干工程师"，而非逐行带着走的结对程序员。依据是 token 用量与行为随部署形态显著变化：交互式场景中模型在用户轮次后做更多推理，提升长会话连贯性与编码质量，但推高成本；每多一轮用户输入都是一次推理开销。因此核心策略是把意图、约束、验收标准与相关文件位置在第一轮一次性给足，减少交互轮次——把模糊需求分摊到多轮逐步补充的旧习惯既费 token 也拉低质量。这与人类协作相反：人类工程师靠追问澄清需求，委派范式则要求需求方预先完成需求工程。任务完成通知（提示音、基于 hook 的通知）是异步委派闭环的最后一环。

### 自适应思考与 Effort 阶梯的精细语义
Opus 4.7 不再支持固定 thinking budget，改为 adaptive thinking：每一步是否思考成为可选项，模型按上下文自主分配 thinking tokens——简单查询快速直答，把预算集中在真正困难的步骤上。控制面有两层：其一，Effort 阶梯——`xhigh` 成为默认，兼具强自主性，且不像 `max` 那样在长 agent 运行中 token 用量失控；`max` 收益递减、易过度思考，且仅对当前会话生效，其余等级具有粘性（跨会话延续）。其二，prompt 级微调——可用明确语句要求模型"分步仔细推理"或"优先快速直答"来调节思考频率。迁移建议是重新实验而非照搬 4.6 的旧设置，且可在同一任务中途切换 effort，动态控制 token 与推理强度。

### 默认行为漂移与 Harness 迁移成本
除"字面化"指令遵循外，还有三项默认行为变化对已调优的 harness 构成隐性迁移成本：响应长度按任务复杂度自动校准，依赖固定长度/文风的场景需显式声明，且正向示例比否定式"不要这样写"更有效；工具调用频率降低而推理增加，需要积极搜索/读文件的 agent 必须显式写明调用时机与理由；subagent 生成更保守，跨文件并行或独立多任务需明确要求。这些变化单独看都是改进，但对生产系统意味着静默回归——未针对 4.7 重新调优的团队会在不自知的情况下损失性能。更长远看，Anthropic 将 4.7 定位为安全措施的"试验场"，其验证与自主能力直接服务于 Mythos 的推广，说明"自行验证 → 自动批准 → 长任务无人值守"正是官方预期的 agent 自主性演进路线。

## 实践启示
### 1. 重新审视现有 Prompts 和 Harness
对于已在生产环境中使用 Opus 4.6 的团队，**首要任务是审查和调优 Prompts**。建议优先检查以下类型：依赖模型隐式推断的 Prompts、包含模糊指令的 Prompts、基于 4.6 行为做过精细调校的测试框架。任何依赖"言外之意"的表达方式都需要重新评估，必要时改写为更明确的指令。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### 2. Effort 等级的选择策略
Claude Code 默认已将 Effort 设为 `xhigh`，这反映了 Anthropic 的推荐策略。根据实际场景的建议： ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

- **复杂软件工程任务**：`xhigh` 或 `max`（需验证工作成果）
- **大规模代码审查**：`xhigh`（平衡质量与成本）
- **简单快速的查询**：`medium` 或 `low`（节省成本）
- **长时间运行的 Agent 任务**：避免使用 `max`，以防 token 用量失控
切换 Effort 时机的技巧：在第一轮输入时使用 `xhigh` 评估任务复杂度，再根据需要调整。^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


### 3. 充分利用 Auto mode 提升并行效率
Auto mode 是 Opus 4.7 赋能 Agent 工作流的核心功能。建议的使用模式：^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


- **长周期任务**（深度调研、代码重构）：优先启用 Auto mode
- **并行多 Agent 场景**：Auto mode 使多实例并行成为可能，显著提升吞吐量
- **权限白名单配置**：结合 `/fewer-permission-prompts` 技能，识别并白名单化高频安全命令，减少不必要的交互
**注意**：Auto mode 目前面向 Max、Teams 和 Enterprise 用户开放。^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


### 4. 建立验证闭环是提升效率的关键
Boris Cherny 强调的"验证工作成果"是 Opus 4.7 时代产出效率提升 2-3 倍的秘诀。不同场景的验证方式： ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
| 场景 | 验证方式 |
|------|----------|
| 后端开发 | 确保 Claude 知道如何启动服务器，进行 E2E 测试 |
| 前端开发 | 使用 Claude Chromium 浏览器扩展，直接控制浏览器验证 |
| 桌面应用 | 使用 Computer Use 功能进行 GUI 自动化验证 |
| 长时间任务 | 使用 Recaps 功能回顾进度，确保代码真正跑通 |
建议的标准化工作流：`Claude，做某某任务 /go` 组合技能会自动执行：端到端自测 → 代码简化/重构 → PR 提交。 ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

### 5. 调整 Agent 架构以适应新行为模式
Opus 4.7 的默认行为变化需要相应的架构调整：^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]


- **工具调用频率降低，推理增加**：在需要积极使用工具的 Agent 场景中，需要在 Prompt 中明确指定工具使用策略
- **Subagent 生成更保守**：并行多文件处理或多任务场景需要明确声明需求
- **响应长度校准**：如果依赖特定长度的输出，需要在 Prompt 中明确风格和语气要求，提供正向示例而非否定式指令
这些调整的目标是让 Agent 架构与 Opus 4.7 的新行为模式对齐，从而获得最佳性能。^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]

## 相关实体
- [[entities/opus-4-7-launch-claude-code-best-practices-wechat]]
- [[entities/anthropic-prompt-caching-claude-code-agihunt]]
- [[entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2]]
- [[entities/claude-code-founder-harness-100-lines]]
- [[entities/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践-v2]]

→ [[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md|原文存档]] ^[raw/articles/刚刚opus-47发布相比46核心变化与claude-code搭配最佳实践.md]
