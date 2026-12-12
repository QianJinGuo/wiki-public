---

title: "pi-mono — 模块化 AI Agent 构建平台（OpenClaw 执行引擎核心）"
created: 2026-05-01
updated: 2026-12-08
type: entity
tags: [agent-framework, agent-engine, agent-toolkit, openclaw, typescript, monorepo, llm-api, harness]
review_value: 8
review_confidence: 7
sources:
  - raw/articles/pi-mono-github
  - raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08
  - raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11
provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# pi-mono — 模块化 AI Agent 构建平台（OpenClaw 执行引擎核心）

## 项目信息
| 维度 | 数值 |
|------|------|
| 作者 | Mario Zechner（badlogicgames） |
| 仓库 | https://github.com/badlogic/pi-mono |
| Stars | 43.3k |
| Forks | 5.1k |
| Commits | 3,900 |
| Tags | 263 |
| 语言 | TypeScript（npm workspace monorepo） |
| 许可 | MIT |
| 官网 | https://pi.dev |
| 最新提交 | 8 小时前（docs(coding-agent): update subscription provider notes） |
| 活跃度 | 极高，日常更新 |

## 架构概述
### 与 OpenClaw 的分工
- **pi-mono 负责**：Agent 执行引擎（Agent Loop / 会话持久化 / 基础工具 / 模型抽象 / 系统提示构建）
- **OpenClaw 独立实现**：多渠道消息网关（Telegram/Discord/WhatsApp）、认证与安全（API Key 轮换、工具策略过滤）、向量记忆系统、上下文压缩、多 Agent 路由、流式处理

### 核心设计理念
1. **分层重用**：高层包依赖低层包，但低层包可独立使用 ^[raw/articles/pi-mono-github.md]
2. **类型安全**：重度使用 TypeScript，确保包间接口严格约束 ^[raw/articles/pi-mono-github.md]
3. **终端优先**：强调命令行体验和编码工作流的深度集成 ^[raw/articles/pi-mono-github.md]

## 核心包架构
| 包名 | 描述 | 关键能力 |
|------|------|---------|
| **@mariozechner/pi-ai** | 统一多提供商 LLM API | 20+ 提供商抽象、流式响应、工具调用（TypeBox schema 验证）、Thinking/Reasoning、跨提供商会话切换、Context 序列化 |
| **@mariozechner/pi-agent-core** | Agent 运行时 + 工具调用 | 有状态 Agent、事件流（agent_start→turn→message→tool_execution→agent_end）、transformContext/convertToLlm 双阶段转换、beforeToolCall/afterToolCall Hook |
| **@mariozechner/pi-coding-agent** | 交互式编码 Agent CLI | pi 命令行工具，交互式编码环境，终端直接写代码/执行命令 |
| **@mariozechner/pi-tui** | 终端 UI 库 | 差分渲染终端界面 |
| **@mariozechner/pi-web-ui** | Web 聊天界面组件 | AI 聊天界面 Web 组件 |
| **@mariozechner/pi-mom**（已移除） | Slack 机器人 | 原 Slack 渠道（已移入独立项目 earendil-works/pi-chat） |
| **@mariozechner/pi-pods**（已移除） | GPU pod 管理器 | vLLM GPU 管理器（已移除） |

### 依赖关系
```
pi-ai（模型抽象层）
├── pi-agent-core（Agent 运行时）
├── pi-coding-agent（编码 CLI）
├── pi-tui（终端 UI）
├── pi-web-ui（Web UI）
```

## pi-ai 详解（核心模型抽象层）
### 支持的提供商（20+）
OpenAI、Azure OpenAI、OpenAI Codex、DeepSeek、Anthropic、Google、Vertex AI、Mistral、Groq、Cerebras、Cloudflare AI Gateway、Cloudflare Workers AI、xAI、OpenRouter、Vercel AI Gateway、MiniMax、GitHub Copilot、Amazon Bedrock、OpenCode Zen、OpenCode Go、Fireworks、Kimi For Coding，以及任意 OpenAI 兼容 API（Ollama/vLLM/LM Studio 等）。 ^[raw/articles/pi-mono-github.md]
### 事件流架构（注册表 + 事件流）
与 LangChain 的"抽象基类+工厂模式"不同，pi-ai 使用**事件流模式**，通过 `stream()` 函数返回异步迭代器，发出标准化事件类型： ^[raw/articles/pi-mono-github.md]
| 事件类型 | 触发时机 |
|----------|---------|
| `start` | 流开始 |
| `text_start/delta/end` | 文本块生命周期 |
| `thinking_start/delta/end` | Thinking 块生命周期 |
| `toolcall_start/delta/end` | 工具调用生命周期（含流式部分 JSON 解析） |
| `done` | 完成，含 stopReason（stop/length/toolUse/error/aborted） |
| `error` | 错误，含 reason 和 partial content |

### 工具系统
- TypeBox schema 定义工具参数（编译时类型安全 + 运行时验证）
- `validateToolCall()` 在工具执行前验证参数，失败自动返回错误让模型重试
- 流式工具调用支持：`toolcall_delta` 事件中参数部分解析，可用于实时 UI 更新
- 工具结果支持文本和图片两种 content block

### 跨提供商会话切换
支持在同一会话中无缝切换不同 LLM 提供商。来自不同提供商的 assistant message 自动转换：thinking 块转为 `<thinking>` 的文本标签，工具调用和文本保留不变。 ^[raw/articles/pi-mono-github.md]

### 其他关键特性
- **Context 序列化**：`Context` 对象可直接 `JSON.stringify`，支持持久化/传输
- **OAuth 支持**：Anthropic、OpenAI Codex、GitHub Copilot 需要 OAuth 认证，提供 cli login + programmatic OAuth- **浏览器兼容**：支持浏览器环境，API key 需显式传入
- **自定义模型**：支持定义本地推理端点（Ollama/vLLM/LiteLLM）的 Model 对象
- **Faux 测试提供器**：内存中的模拟提供器，用于确定性测试

## pi-agent-core 详解（Agent 运行时）
### Agent 事件循环
`Agent.prompt()` 的完整事件序列： ^[raw/articles/pi-mono-github.md]
```
promt("Hello")
├─ agent_start
├─ turn_start
├─ message_start/end  (userMessage)
├─ message_start      (assistantMessage)
│  ├─ message_update   (流式文本块)
│  └─ message_end      (完整响应)
│
├─ 如果有工具调用:
│  ├─ tool_execution_start (toolCallId, name, args)
│  ├─ tool_execution_update (流式部分结果)
│  ├─ tool_execution_end   (toolCallId, result)
│  ├─ message_start/end  (toolResultMessage)
│  └─ turn_end
│
├─ 下一轮 (LLM 回应工具结果)
├─ turn_end
└─ agent_end
```

### 核心机制
| 机制 | 描述 |
|------|------|
| `transformContext()` | 在消息发送给 LLM 前转换/修剪（用于上下文压缩、注入外部上下文） |
| `convertToLlm()` | 从 AgentMessage 转换为 LLM Message（过滤 UI 消息、转换自定义类型） |
| `beforeToolCall` Hook | 工具执行前权限检查，可 `block` 阻止执行 |
| `afterToolCall` Hook | 工具执行后处理，可 `terminate` 提前结束循环 |
| 工具执行模式 | `parallel`（默认，并发执行）或 `sequential`（逐一执行），per-tool 可覆盖 |
| `steeringMode` | Agent 干预模式：`one-at-a-time` 或 `all` |
| `followUpMode` | 后续轮次模式 |

## 与同类框架的对比
| 维度 | pi-mono | LangChain |
|------|---------|-----------|
| 架构模式 | 注册表 + 事件流 | 抽象基类 + 工厂模式 |
| 类型安全 | 编译时类型检查（TypeScript） | 运行时类型检查（Python/JS 动态） |
| 提供商支持 | 内置 20+，统一接口 | 社区驱动，生态丰富但质量参差 |
| 事件处理 | 标准化事件流（异步迭代器） | 回调机制（较松散） |
| 工具参数验证 | TypeBox schema（编译+运行时） | 一般仅运行时 |
| 流式工具调用 | 支持部分 JSON 实时解析 | 部分支持 |

## 与 Hermes Agent 的关系
pi-mono 提供了 Agent 底层的 LLM 访问抽象、工具执行引擎和 Session 管理。Hermes Agent 的架构思路与 pi-mono 有一定重叠： ^[raw/articles/pi-mono-github.md]

- 都强调模块化、分层设计
- 都有 Session/会话管理
- 但 Hermes 更侧重 Skill 系统和自我进化，pi-mono 更侧重 LLM 层面的抽象和开发者工具链 ^[raw/articles/pi-mono-github.md]

## 深度分析

三个来源放在一起读（9-08/10-11 两次若飞拆解 + Codex 源码对照），pi-mono 的工程立场可以压缩成一句话：Harness 的根本问题是"哪些状态由系统保存，哪些动作由系统决定，哪些留给使用者自己组合"。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:12-12]

### 1. 极简的真正标尺：核心路径替上层做了多少决定

"极简"常被误读为工具少或提示词短。10-11 拆解给出的判据更尖锐：**核心路径替上层做了多少决定**——主循环只守模型-工具-结果循环，仓库长大主循环依然能顺着读下来。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:46-47]

对照 Claude Code 的成品化工作台，Pi 有意把产品工作流与基础运行拆开，只保留模型调用、工具执行、事件与会话，MCP、子 Agent、计划模式不进默认主路径。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:14-24] 默认四个工具是"默认词汇"而非能力上限：Pi 进程拥有的能力 ≠ 模型看到的工具，工具增删经 declareToolChanges 写入会话记录，恢复会话沿记录还原当时状态。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:27-27]

关键推论：功能不进核心，复杂度并未消失，而是落到扩展、CLI、项目文件与外部环境。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:60-60] MCP 的成本账最能说明取舍：Playwright MCP 21 个工具描述约 13.7K token，Pi 宁可让 Agent 需要时读 README 再走 CLI/Bash，也不把这套成本默认摊进每次请求。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:58-58] 而"少做内置工作流"绝不等于少做运行时工程：停止条件逐项枚举、Ctrl+C 时已完成工具结果先写历史再统一中止。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:24-24] ^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:40-40]

### 2. 会话树 + projection：事实与工作集的分离

会话设计的核心命题：模型眼前的上下文可以重建，任务已产生的事实不能只靠模型记住。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:44-48] 落地为一套三层结构：

- **append-only JSONL 树**：Entry（id/seq/parentId/时间戳）回答"发生过什么"，Operation（起止、尝试次数、队列、用量）回答"怎么走到这里"——两类记录合在一起才能支撑审计。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:46-46]
- **按需投影**：buildSessionProjection() 沿当前叶子回溯、识别最近一次 compaction，把摘要+保留消息+压缩后新消息拼成上下文；完整历史留磁盘，工作集按需生成。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:48-48] ^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:35-35]
- **压缩即追加**：新增 compaction Entry 而非删旧记录，摘要保存压缩前后 token、保留尾部与读写过的文件列表；切点保证工具调用与结果不被拆开，落在任务中间时识别本轮起点单独摘要。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:52-54]

两个操作语义直接从这套结构推出：/tree 回旧节点、/fork 不是复制文本而是同一份历史换一条路径。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:35-35] 时序上，steer/followUp/nextRun 三个队列分开"现在改方向""做完再继续""下次启动再处理"，收敛为 prepareRequest()/prepareNextTurn()/finishTurn() 三个位置清楚的接口。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:36-36] ^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:23-23] 对照 Codex：Thread/Turn/Step/Item 四粒度加 Rollout 恢复解决同一问题——两种实现的共同结论都是"会话留下事实，projection 服务当下"。^[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03.md:16-16] ^[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03.md:32-32]

### 3. 并发与残缺参数：极简主循环的确定性来自防御细节

同回复多工具调用默认并行、声明串行则整批按序，写回按原调用顺序排列——并发完成顺序不改变模型意图。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:19-19] 两类防御尤其体现立场：截断导致工具参数只剩一半时，Pi 拒绝拿残缺 JSON 碰文件，标失败交还模型重新处理；流式撞 token 上限时整批拒绝。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:30-30] 这些处理不出现在宣传页上，却划出了"能跑"和"敢让它跑"的差距。

Codex 在同一层面给出更形态化的对照：StepContext 是请求前捕获的不可变设置版本，防止模型按旧工具说明发起调用、执行时配置已刷新的竞态；^[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03.md:25-25] 结束判定不用"收到 assistant 文本"，而由 needs_follow_up 组合工具回解释、用户插话、stop hook、压缩后续跑等信号决定。^[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03.md:27-27]

### 4. 安全边界的克制与"契约先行"的收敛路径

Pi 在安全上刻意不做加法：默认继承启动进程的文件/进程/网络/凭据权限，无内置沙箱；beforeToolCall 只做确认、白名单与审计，不是进程隔离。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:62-62] 10-11 拆解澄清两个易混淆边界：QuickJS Codemode 解决的是脚本编排与上下文污染而非安全沙箱——VM 里看不到 process 不代表它调用的 bash 失去宿主权限；project trust 是加载策略而非安全边界，AGENTS.md/CLAUDE.md 默认不受 trust 控制。需要审批、多租户或统一策略时，隔离交给 Docker/OpenShell/Gondolin。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md:39-43]

架构层面 Pi 选择"契约先行"：AgentHarness 已把模型、思考等级、队列、压缩、会话投影写进契约，但 prompt/compact/navigateTree/resume 及部分 hooks/events 仍返回 HarnessNotImplemented——先定"谁保存、谁执行、谁能中断、失败后从哪恢复"，再逐步填实现。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:66-66]

评价 Harness 是否稳，回到五件事：Provider 差异是否隔离在适配层、上下文/工具/事件是否有清楚记录、完整历史与工作集是否分开、项目规则能否被人读懂并修改、安全策略是否落在真正控制进程与网络的地方。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:68-68]

## 实践启示
### 1. 构建 Agent 系统时优先考虑事件流而非回调
当你需要搭建自定义 Agent 框架时，采用异步迭代器 + 标准事件类型的模式（参考 pi-ai 的 start/done/error 事件系），可以让流式输出、工具调用、错误处理共享同一套订阅机制，代码更简洁也更易于扩展。 ^[raw/articles/pi-mono-github.md]

### 2. 工具参数验证必须双层保险
仅依赖 LLM 的参数校验是不够的。参考 pi-mono 的 TypeBox + `validateToolCall()` 模式，在工具执行前增加运行时 schema 验证，可以有效拦截注入攻击或模型幻觉导致的无效调用，避免生产环境事故。 ^[raw/articles/pi-mono-github.md]

### 3. 优先选择可独立使用的低层包
如果你的项目只需要 LLM 访问能力，不要引入整个 Agent 运行时。先评估 `pi-ai` 这类独立包，只有当确实需要会话管理、工具调用编排时才引入 `pi-agent-core`。这种按需引入的思路可以显著减小依赖体积。 ^[raw/articles/pi-mono-github.md]

### 4. 利用 Hook 机制实现权限和安全控制
pi-agent-core 的 `beforeToolCall` 和 `afterToolCall` Hook 是实现权限控制（如只读模式禁止文件写入）、审计日志、成本拦截的绝佳位置 。在任何多 Agent 协作场景中，这些 Hook 都是插入策略控制的首选注入点。 ^[raw/articles/pi-mono-github.md]

### 5. 考虑基于 stream 的 UI 响应而非轮询
pi-mono 的流式事件架构天然支持实时 UI 更新（如终端差分渲染工具调用进度）。如果你在构建 Agent 前端，应该利用 `toolcall_delta` 事件实现部分 JSON 的实时解析和 UI 更新，而不是等待完整响应后一次性渲染。 ^[raw/articles/pi-mono-github.md]

### 6. 长任务系统把事实与工作集分开存
参考 pi 的做法：会话用 append-only 日志完整记录发生过什么（含压缩/分支摘要与读写过的文件），模型每轮看到的上下文由投影函数按当前分支现拼；压缩追加摘要条目而不删旧记录。任何时刻都能回到原始记录核对，也能在同一份历史上换路径续跑。 ^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md:44-54]

## 运行时拆解：少做功能、更可控的 Harness（若飞源码级拆解，SUPP 2026-09-09）
若飞对 Pi 仓库（最新提交 f4d802c3）的源码级拆解揭示了其"产品工作流与 Agent 基础运行分离"的设计哲学，与 Claude Code 的"成品化工作台"方向几乎相反。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]

- **Monorepo 分层**：pi-ai（模型提供方接口）→ pi-agent-core（消息/工具/事件）→ pi-coding-agent（编码场景）→ pi-tui（终端界面），上层不污染底层契约，各包可独立使用。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]
- **Loop 内外两层**：agent-loop.ts 内层围绕当前 Turn（请求→流式→执行工具→放回），外层处理 followUp 队列；steer（改方向）、followUp（做完继续）、nextRun（下次启动再处理）三个队列分离；停止条件明确（无工具调用自然结束/报错中止/工具或 Hook 请求终止/followUp 为空）；Ctrl+C 时已完成工具结果先写历史再统一中止。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]
- **Session 是"发生过什么"的记录**：JSONL Entry（id/seq/parentId/时间戳 + 模型切换/思考等级/活动工具/压缩摘要/分支摘要/扩展数据）+ Operation（运行过程：起止/尝试次数/工具启动/队列/延迟写入/用量）；buildSessionContext 从当前分支投影工作集——/tree 回旧节点、/fork 不是复制文本，而是同一份历史上换路径。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]
- **压缩切点规则**：预留 16384 token 给摘要，保留最近约 20000 token；toolResult 不能作切点（工具调用/结果会被拆开）；落在任务中间时识别本轮起点对前缀单独摘要；压缩新增 compaction Entry 而非删旧；分支摘要找旧叶与目标最近公共祖先。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]
- **安全边界**：默认使用启动进程权限、无内置沙箱；beforeToolCall 只做确认/白名单/审计，不是进程隔离——不可信环境应交给 Gondolin/Docker/OpenShell。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]
- **契约未全实现**：prompt/compact/navigateTree/resume/队列操作及部分 hooks/events 仍返回 HarnessNotImplemented——先定"谁保存、谁执行、谁能中断、失败后从哪恢复"的架构契约，再逐步填实现。^[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md]

## 相关
- [[entities/openclaw-prompt-context-harness]] — OpenClaw 架构，pi-mono 是它的 Agent 执行引擎
- [[entities/harness-engineering-systematic-framework]] — Harness Engineering 框架



## 相关实体

- [[entities/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y|announcing genkit middleware]]
→ [[raw/articles/pi-mono-github|原文存档]] ^[raw/articles/pi-mono-github.md]

- [[entities/agentcore-harness]] — AWS 托管 Harness 平台
## 若飞第 2 次拆解：主路径与边界（2026-10-11，v=8/c=6/48 SUPP）

若飞重读 Pi 仓库（main 分支 commit 96abe9a，2026-10-11，包版本 1.1.0），从"四个默认工具"转向**主路径最短化 + 边界接口**视角。与第 2 来源（9-08 runtime 拆解）互补，本次增量框架全库零覆盖：^[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03.md]

- **分层与主循环**：pi-ai（抹平模型供应商差异）/ pi-agent-core（Agent 循环，不知 Git/Markdown/MCP/TUI）/ pi-coding-agent（文件工具/会话/压缩/扩展/TUI）；主路径 = 用户消息→模型响应→工具调用→工具结果→再问模型→结束。同回复多工具调用默认并行、声明串行则按序，写回按原调用顺序（并发完成顺序不改变模型意图）；截断回复的残缺 JSON 参数标失败交还模型而非碰文件。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **steering vs follow-up 双插话语义**：任务中途纠偏（steering message，一轮工具执行结束后插入）vs 收尾追加（follow-up message，任务自然停止后开新轮）；核心循环只留 prepareRequest()/prepareNextTurn()/finishTurn() 三个位置清楚的接口，压缩/模型切换/扩展从接口接入。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **工具集合是会话状态**：8 内置工具（read/bash/powershell/edit/write/grep/find/ls），日常默认 4+只读集合；declareToolChanges() 把工具增删作为会话记录写下，恢复会话沿记录还原当时工具状态——"工具不是启动时塞进系统提示词的静态文本，是任务状态的一部分"。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **MCP 四种暴露方式（零覆盖）**：direct（直接声明）/ deferred（搜索后加载）/ **codemode（默认，脚本内调用）** / hidden（接运行时不对模型开放）——"接入 MCP ≠ 把整个工具箱摊在上下文里"；MCP 文本结果 >20KB 截中间留头尾、完整结果另存临时文件，Codemode 拿完整返回值在脚本里筛聚只交回几行。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **会话树 + projection（零覆盖）**：append-only JSONL 树，每条记录 id+parentId，分支=新叶子；**buildSessionProjection()** 沿当前叶子回溯、识别最近一次 compaction、把摘要+保留消息+压缩后新消息拼成模型上下文——"会话负责留下事实，projection 负责服务当下"；纠正不用改原记录而是追加 context edit；压缩摘要保存读过/改过的文件列表（旧工具输出可不带但不失忆）；溢出自动 compact 后重试一次，再失败明确结束。系统提示词分 section 记 patch 从当前状态组装（最终仍发完整上下文，压缩的是模型眼前的接口不是宿主能力）。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **Codemode 边界澄清（零覆盖）**：模型生成 JS 在 QuickJS VM 完成多次工具调用+筛选汇总，嵌套调用只存名称/参数/状态/耗时/错误等有上限元数据；VM 无 Node API/fetch/process/require/WASM，过界走 JSON 序列化，有限时/内存/中断——**但 QuickJS 解决的是编排与上下文污染，不是安全沙箱**：脚本调 bash 时真正执行的是宿主侧工具，权限取决于 Pi 进程；Pi 默认无逐工具确认/无目录级权限系统，project trust 只管"陌生仓库能否加载自己的扩展/Skill/配置"，且 AGENTS.md/CLAUDE.md 默认不受 trust 控制（trust 是加载策略不是安全边界）；隔离交给 Plain Docker/Docker Sandboxes/OpenShell/Gondolin 由使用者选择。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]
- **极简重定义**：极简不是代码少/提示词短/工具少，而是**核心路径替上层做了多少决定**——主循环只守模型/工具/结果循环，durable 运行时放 experimental 不压进主链路；"仓库长大了，主循环依然能顺着读下来"。^[raw/articles/ruofei-pi-minimal-design-main-path-boundary-2026-10-11.md]

→ [[raw/articles/agan-codex-harness-source-deep-dive-2026-09-03|原文存档（若飞第 2 次拆解）]]

→ [[raw/articles/pi-harness-minimal-runtime-ruofei-2026-09-08.md|原文存档]]
