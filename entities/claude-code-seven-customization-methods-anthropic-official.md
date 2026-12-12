---

title: "Claude Code 七种自定义方法：官方全景指南"
created: 2026-06-26
updated: 2026-12-11
type: entity
tags: [claude-code, customization, claude-md, rules, skills, subagents, hooks, output-styles, system-prompt, anthropic, harness]
sources: [raw/articles/claude-code-seven-customization-methods-anthropic-official]
confidence: 0.9
provenance_state: extracted
review_value: 7
review_confidence: 8
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Claude Code 七种自定义方法：官方全景指南

Anthropic 官方博客，系统阐述 Claude Code 的七种自定义方法及其对比。每种方法影响三件事：指令何时加载进上下文、压缩后是否持续生效、指令权重有多高。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

与 [[entities/claude-code-skills-mcp-rules-source-analysis|Claude Code 源码解析：Skills/MCP/Rules 底层机制对比]] 互补——源码分析侧重底层 API 注入位置，本文侧重官方使用指南和决策框架。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

→ [[raw/articles/claude-code-seven-customization-methods-anthropic-official|原文存档]] ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

## 七种方法对比

| 方法 | 何时加载 | 压缩行为 | 上下文成本 | 适用场景 |
|------|----------|----------|------------|----------|
| CLAUDE.md（根目录） | 会话开始时，整个会话保留 | 记忆化；压缩后重新读取 | 高（每行都消耗 token） | 构建命令、目录布局、编码约定 |
| CLAUDE.md（子目录） | 按需加载（读取该子目录文件时） | 丢失，直到再次触碰 | 低 | 子目录专属约定 |
| 规则 | 用户级：会话开始时；路径作用域：匹配文件被触碰时 | 压缩后重新注入 | 中（除非限定路径） | 具体约束（如 API handler 用 Zod 校验） |
| 技能 | 会话开始时加载名称/描述；调用时加载全文 | 共享预算内重新注入；最早调用的先丢弃 | 低（调用时才加载） | 流程型工作（部署、发布检查清单） |
| 子智能体 | 名称/描述/工具列表加载；正文 Agent 调用时才加载 | 只有最终摘要返回主会话 | 低（隔离上下文窗口） | 并行工作、侧任务（深度搜索、日志分析） |
| 钩子 | 生命周期事件触发 | 完全绕过压缩 | 低（配置在主上下文外） | 确定性自动化（linter、Slack、阻止命令） |
| 输出风格 | 会话开始时注入系统提示词 | 永不压缩 | 高（覆盖默认系统提示词） | 显著改变角色 |
| 追加系统提示词 | 会话开始时，CLI flag 传入 | 永不压缩；只作用于本次调用 | 中（首次请求后缓存） | 语气、回复长度、格式偏好 |

## CLAUDE.md：控制在 200 行以内

- **根目录 CLAUDE.md**：始终加载，压缩后重新读取。适合构建命令、monorepo 结构、团队规范
- **子目录 CLAUDE.md**：按需加载（读取该子目录文件时）。适合子目录专属约定
- monorepo 中给每个团队目录放自己的子目录 CLAUDE.md，用 `claudeMdExcludes` 跳过不相关团队文件
- 组织级标准（安全策略、合规）通过 MDM 部署，不允许个人排除

→ [[entities/claude-code-12-rules-karpathy-extension|CLAUDE.md 12 条规则：Karpathy 扩展模板]] ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

## 规则：路径作用域是关键

```yaml
---
paths:
  - "src/api/**"
  - "**/*.handler.ts"
---
All API handlers must validate input with Zod before processing.
```

未限定作用域的规则 = CLAUDE.md（始终加载，始终消耗 token）。^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]


## 技能：流程型指令的归宿

会话开始时只加载名称和描述；完整正文调用时才加载。压缩时在已调用技能的共享预算内重新注入，最早调用的先丢弃。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

部署流程、发布检查清单、审查流程 → 技能，不是 CLAUDE.md。^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]


→ [[entities/claude-code-skills-mcp-rules-source-analysis|Claude Code 源码解析]] ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

## 子智能体：隔离是核心价值

在自己的全新上下文窗口里运行，返回主会话的只有最终摘要。最多嵌套五层，动态工作流可编排数十到数百个后台 agent。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

深度搜索、日志分析、依赖审计 → 子智能体。流程在主线程展开方便调整 → 技能。^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]


→ [[entities/claude-code-subagents-context-hygiene|Claude Code 子智能体上下文卫生]] ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

## 钩子：确定性执行

类型：command、HTTP、mcp_tool、prompt、agent。所有 hook 确定性触发；前三类确定性执行，后两类用 Claude 判断。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

上下文成本低——配置位于主上下文之外。PreToolUse hook 可以用退出码 2 拒绝工具调用。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

→ [[entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2|Claude Code Hooks 完整指南]] ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

## 输出风格：权重最高，谨慎使用

位于系统提示词中，指令遵循权重最高。自定义输出风格会替换默认输出风格，丢弃所有默认指令（变更范围界定、代码注释规范、安全问题处理、验证习惯等）。 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]

内置风格 Proactive、Explanatory、Learning 覆盖了最常见的需求。^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]


## 快速建议

| 你在做的事 | 应该换成 |
|-----------|----------|
| CLAUDE.md 写"每次 X，都要 Y" | hook（确定性执行） |
| CLAUDE.md 写"绝不要做这件事" | hooks + 权限（护栏） |
| CLAUDE.md 写 30 行流程 | 技能（按需加载） |
| API 规则没有路径限定 | paths 作用域规则 |
| 个人偏好写进项目级 CLAUDE.md | 用户级本地文件 |

核心原则：**CLAUDE.md 保存事实（构建命令、布局、约定），不保存流程和护栏。**^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md]


## 深度分析

### 自定义强度是一道逐级升迁的阶梯，而非并列的选项单

七种方法表面上平铺罗列，实际构成一条按介入深度逐级上升的阶梯：CLAUDE.md 是零门槛的默认层，一行静态文本就常驻生效；当纯文本不够用时，规则引入了触发条件和匹配机制；当指令膨胀成多步流程时，技能提供按需加载的封装单元；当中间过程本身会污染主对话时，子智能体提供整个上下文窗口的隔离；当需要不依赖模型自觉的硬保证时，钩子在生命周期事件上强制执行。官方"快速建议"一节其实就是这张阶梯的使用说明——每条建议的句式都是"你在低层做了高层该做的事，请上移一级" ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:65-69]。

升迁时机的判据也藏在同一节里：CLAUDE.md 中出现"每次 X 都要 Y"，说明需要的是自动化而不是记忆；出现几十行流程，说明需要的是封装而不是常驻；出现"绝不要做 X"，说明需要的是护栏而不是提示。阶梯每上一级都多付一种代价——配置复杂度、维护成本、调试难度——也都多换回一种保证。停在低层不是省事，而是用最贵的载体承载最不适合它的内容。

### 作用域是贯穿七种方法的语义与安全轴线

对比表里最容易被当作细节忽略的列是作用域，但它同时决定语义与权限两个正交问题。规则的价值几乎完全由 paths 决定：未限定作用域的规则在机制上等同 CLAUDE.md，始终加载、始终计费；限定到路径后，规则变成"相关文件被触碰时才注入"的语义化约束，精确性和上下文效率同时达标。文件级约束（"migrations 只能追加"这类）天然适合带 paths 的规则形式 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:13-14]。

另一条轴线是项目级与用户级的分野：所有基于文件的方法都有用户级对应物。项目级文件只应保存团队共识和特定代码库的偏好，个人口味必须下沉到用户级本地文件，否则一个成员的格式习惯会通过仓库强加给所有人 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:71-73]。这已经进入安全语义：护栏类配置由管理员通过托管设置部署、不能被用户本地配置覆盖，作用域因此不只是"指令何时生效"的问题，更是"谁有权决定指令"的问题。这与 [[entities/claude-code-governance-soft-rules|软规则与硬约束的治理框架]] 形成直接呼应。

### 确定性是一个梯度，硬保证与软权重各有其位

"钩子=确定性"并不精确。钩子确实都被确定性触发，但五类之中只有 command、HTTP、mcp_tool 三类确定性执行，prompt 和 agent 两类仍借助 Claude 的判断 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:37-43]。真正不可协商的是执行端的硬约束：PreToolUse 钩子能用退出码 2 直接拒绝工具调用，这是全系统唯一不依赖模型同意的否决机制。

与硬端相对，输出风格占据软端的最大权重：它注入系统提示词、指令遵循度最高，却仍是概率性影响，且自定义会整体替换默认风格、静默丢弃变更范围界定与安全问题处理等默认行为——杠杆越长，误用的爆炸半径越大 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:45-53]。追加系统提示词则是最温和的旋钮，即便如此，指令越多、相互冲突越多，遵循度越低 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:55-61]。由此得出一条分配原则：要求"必须发生"的规则应尽量放到梯度硬端，允许"大体如此"的偏好放在软端；把护栏写成软指令，等于把确定性外包给概率。

### 200 行预算是上下文经济学的边际约束

七种方法各自持有不同的成本模型：根目录 CLAUDE.md 每一轮都付租金；子目录文件按触碰计费；规则按匹配计费；技能按调用计费，压缩时在共享预算内重注入、最早调用的先被逐出 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:17-23]；子智能体在独立窗口里花钱，主会话只接收最终摘要 ^[raw/articles/claude-code-seven-customization-methods-anthropic-official.md:24-33]；钩子的配置位于主上下文之外，几乎是零租客。200 行预算因此不是经验主义的迷信，而是边际成本纪律——根目录文件是系统里最昂贵的地段，它的每一行都全程常驻；升迁阶梯的存在意义，正是把内容从这块 premium 地段搬到按需付费的低层。底层注入机制的差异在 [[entities/claude-code-skills-mcp-rules-source-analysis|源码级对比]] 中有更细的刻画。

## 实践启示

1. **CLAUDE.md 控制在 200 行以内**：每行都消耗 token，过长会挤占编码上下文。monorepo 中用子目录 CLAUDE.md 分散负载
2. **用"事实-流程-护栏"三分法选择自定义方法**：事实放 CLAUDE.md，流程放技能，护栏放钩子。避免把所有东西堆进 CLAUDE.md
3. **路径作用域规则是中等规模项目的最优解**：未限定作用域的规则 = CLAUDE.md（始终加载），路径限定后按需加载，兼顾精确性和上下文效率
4. **安全护栏必须用钩子而非 CLAUDE.md**：阻止危险命令、强制 lint 检查等场景，钩子的确定性执行远比 LLM 指令遵循可靠
5. **谨慎自定义输出风格**：除非明确需要改变 Claude 的角色定位，否则使用内置风格（Proactive、Explanatory、Learning）更安全

## 相关链接

- 原文：https://claude.com/blog/steering-claude-code-skills-hooks-rules-subagents-and-more
- → [[entities/claude-code-skills-mcp-rules-source-analysis|Claude Code 源码解析：Skills/MCP/Rules 底层机制对比]]
- → [[entities/claude-code-governance-soft-rules|Claude Code 治理：软规则与硬约束]]
- → [[entities/claude-code-subagents-context-hygiene|Claude Code 子智能体上下文卫生]]
- → [[entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2|Claude Code Hooks 完整指南]]
- → [[raw/articles/claude-code-seven-customization-methods-anthropic-official|原文存档]]
