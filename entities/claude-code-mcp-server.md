---

title: "Claude Code MCP Server"
created: 2026-05-19
updated: 2026-12-08
type: entity
tags: [claude-code, mcp, model-context-protocol, agent, tool-integration]
sources: [raw/articles/claude-code-skills-mcp-rules-source-analysis]
review_value: 8
review_confidence: 8
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Claude Code MCP Server

## 核心洞察
**MCP（Model Context Protocol）是 Anthropic 提出的开放协议，让 Claude Code 能调用外部服务提供的工具。它是 `tool_use` 最直接的应用——模型触发后，客户端向外部 MCP Server 进程发起 RPC 调用，拿到真实结果。**   ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
MCP 在 Claude Code 中占据两个 API 位置：`tools[]` 注册工具 + `system` 动态区域注入 Server 级 instructions。这是 Claude Code 四个被分析框架（Codex、OpenCode、Gemini-CLI）中**唯一对 MCP 有完整原生实现**的。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

## MCP 实现机制
### 配置与连接
MCP 服务器定义在 `~/.claude.json`（user scope）或项目根目录的 `.mcp.json`（project scope）中。连接建立后，Claude Code 通过 MCP SDK 与 Server 完成 `initialize` 握手，获取工具列表和 Server 返回的 **instructions 字段**。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

### API 两个位置
**位置一：`tools[]` — 工具定义** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
每个 MCP 工具通过 `toolToAPISchema()` 转换为 `tools[]` 格式，命名遵循 `mcp__<serverName>__<toolName>` 模式： ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
```javascript
async function toolToAPISchema(tool, options) {
    return {
        name: tool.name,        // 如 "mcp__github__create_issue"
        description: await tool.prompt(),  // 工具描述 → tools[].description
        input_schema: tool.inputJSONSchema
    };
}
```
**位置二：`system` — Server 级 instructions** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
在系统提示词构建过程中，`getMcpInstructions()` 将所有已连接 Server 的 instructions 拼接进 system 的**动态区域**： ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
```javascript
function getMcpInstructions(mcpClients) {
    const clientsWithInstructions = mcpClients
        .filter(c => c.type === "connected")
        .filter(c => c.instructions);
    if (clientsWithInstructions.length === 0) return null;
    return `# MCP Server Instructions\n\n${clientsWithInstructions.map(c => `## ${c.name}\n${c.instructions}`).join("\n\n")}`;
}
```
`tools[].description` 描述单工具行为，system 中的 instructions 描述整个 Server 的使用指南。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

### 执行流程：真正的 RPC 调用
```
模型输出 tool_use: { name: "mcp__github__create_issue", input: {...} }
↓ Claude Code 识别 mcp__ 前缀，路由到对应 MCP Client
↓ MCP Client 发送 JSON-RPC 请求到 MCP Server 进程
↓ MCP Server 执行实际操作（如调用 GitHub API）
↓ 返回真实结果
↓ tool_result.content = MCP Server 的真实输出
↓ 模型读取结果，继续推理
```
**MCP 是名副其实的"远程过程调用"**。`tool_result` 里装的是**外部世界的真实数据**。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

## 深度分析
### 客户端生命周期：从配置发现到 JSON-RPC 调用
Claude Code 对 MCP 的接线是一条完整的客户端生命周期。Server 定义来自两个作用域：用户级的 `~/.claude.json` 与项目级的 `.mcp.json`；连接建立时通过 MCP SDK 完成 `initialize` 握手，这一步同时拿回两样东西——工具列表和可选的 Server 级 `instructions` 字段。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:108]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:109]
握手之后 MCP Client 作为常驻进程存在，这正是它区别于一次性 Bash 调用的结构基础：模型输出 `tool_use` 后，客户端按 `mcp__` 前缀路由到对应 Client，再经 JSON-RPC 转发到 Server 进程执行，`tool_result` 里装的是外部系统的真实返回数据。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:124]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:125] 换句话说，MCP 不是"给模型多几个工具"，而是在 Agent 侧多维护了一组有状态的长连接进程。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:130]

### 信任模型：tools[] 一视同仁，权限门建在路由层
对模型而言，MCP 工具与内置工具在 `tools[]` 中格式完全一致、无法区分，`mcp__<serverName>__<toolName>` 的命名约定是唯一的命名空间标记，也是执行路由的分界线。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:113]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:181] 这种"一视同仁"有一个常被忽略的安全推论：MCP 工具的 `description` 与 Server 的 `instructions` 都是 Server 作者撰写的自然语言，会分别进入 `tools[]` 与 system 动态区，直接参与模型决策。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:117]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:121] 接入一个 Server，本质上等于把外部第三方的提示词文本引入上下文——这正是权限隔离成为 MCP 核心价值的原因：Bash "什么都能干"，而 MCP Server 可以把模型约束在预定义操作集合内。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:132] 信任边界因此不在模型侧（模型分不出内外），而在客户端路由层与 Server 进程侧——参见 [[entities/anthropic-12-mcp-production-patterns|MCP 设计模式]]。

### Skills / MCP / Rules：同一 tool_use 地基上的三种分工
三者底层都构建在同一套 `tool_use` 协议上（详见 [[entities/claude-code-skills-mcp-rules-source-analysis|源码解析原文]]），差别在信息进入 API 请求的位置与触发方式。Rules 是被动注入：格式化后的内容经 `prependUserContext()` 进入 messages 前部、包裹在 `<system-reminder>` 中，不走 `tool_use`，模型每次调用都会"看到"；`.claude/rules/*.md` 还支持 `paths` frontmatter 条件匹配与子目录 `nested_memory` 按需加载。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:94]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:97]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:101]
Skills 则是"提示词注入"而非函数调用：`tool_use` 只是触发器，执行时读取本地 SKILL.md，把 Markdown 指令包装为 `isMeta: true` 的 user 消息注入对话，Inline 模式下 `tool_result` 只返回一个启动标签。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:148]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:152] 配置 `context: 'fork'` 后 Skill 在独立上下文运行，工具调用不写回主对话，拥有独立的权限跟踪与 abort 控制——这是 Rules 与 MCP 都没有的执行隔离。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:163]
MCP 独占的是"真实 RPC"这一层：只有它把执行委托给外部进程并取回外部世界的数据。三者各自胜出的场景由此清晰——短小、需要始终生效的规范用 Rules；长指令、有明确触发时机的流程用 Skills；需要持久化状态、原子封装或权限隔离的外部系统集成用 MCP；其余简单 CLI 操作一条 Bash 就够。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:130]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:192]

### 配置优先级与失败模式
Rules 的发现机制按"项目根到 CWD 逐层"处理，每层内部按 CLAUDE.md → .claude/CLAUDE.md → .claude/rules/*.md → CLAUDE.local.md 的顺序收集，后加载的覆盖先加载的——同名规范的最终生效版本取决于目录层级。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:85] 文件处理管道（frontmatter 解析、注释移除、@include 递归上限 5 层、paths 匹配）任何一环出错都会静默改变注入内容而非报错。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:89]
MCP 与 Skills 各有一个现实中的高频失败模式。MCP 侧：Server 级 `instructions` 是可选字段，大多数 Server 作者根本没写，导致"整体使用手册"缺位，模型只能靠单工具 description 猜测用法。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:182] Skills 侧：自动触发依赖 `skill_listing` 中不超过 250 字符的描述加 `whenToUse`，这点信息经常不足以让模型做出正确判断，大量 Skill 因此退化为手动 `/skill-name` 调用——触发质量的上限是描述质量，而不是 Skill 数量。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:164]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:175]

### Prompt 缓存经济学：注入位置即成本
源码把注入位置问题变成了成本问题。system 分为静态部分（可跨用户共享 org 级 Prompt Cache，后续调用仅 0.1x 费用）与动态部分，MCP instructions 属于动态区；CLAUDE.md 等因项目而异的内容被刻意放进 messages 而非 system，就是为了不破坏这份共享缓存。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:60]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:61]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:72]
MCP instructions 的默认注入位置（system 动态区）还有一个缓存陷阱：Server 连接/断开会改变这段文本，破坏前缀缓存；因此当 feature gate `isMcpInstructionsDeltaEnabled()` 开启时改走 attachment 注入。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:117]^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:119] Skills 同样受预算约束（参见 [[concepts/context-window-economics]]）：`skill_listing` 仅占上下文窗口的 1%（默认 8000 字符），超出后描述被截断甚至移除——扩大 MCP/Skill 规模时，真正的约束不是功能而是注入预算。^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md:142]

## 实践启示
1. **先问：Bash 能不能搞定？** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
   如果只是简单的 CLI 操作（`gh`、`curl`、`psql`），直接让模型用 Bash，别折腾 MCP。MCP 引入的是额外的维护负担。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
2. **持久化状态场景优先考虑 MCP** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
   需要数据库连接池、认证 session 复用、WebSocket 长连接时，MCP Server 作为常驻进程的优势就显现了。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
3. **用 instructions 字段提供 Server 级使用指南** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
   大多数 MCP Server 作者没写这个可选字段。作为 Server 开发者，写好 instructions 能让模型更准确地使用你的工具集。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
4. **权限隔离是企业级 MCP 的核心价值** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
   在团队场景中，MCP Server 可以限制模型只执行预定义操作，比给模型一个万能 Bash 安全得多。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
5. **MCP 工具和内置工具对模型没有区别** ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
   `tools[]` 里格式完全一致，模型无法区分。区别只在 Agent 侧的执行路由：内置工具本地执行，MCP 工具转发到外部 Server。 ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]
> 参考源码：claude-code-source-code v2.1.88（泄漏源码） https://github.com/anthropics/claude-code
→ [[raw/articles/claude-code-skills-mcp-rules-source-analysis.md|原文存档]] ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

## 相关实体
- [[entities/claude-code-skills-mcp-rules-source-analysis|Claude Code 源码解析：Skills/MCP/Rules 底层机制对比]]
- [[entities/claude-code-20000-char-source-analysis|两万字详解Claude Code源码核心机制]]
- [[entities/claude-code-source-deep-dive-warrior|Claude Code 源码深度解析（13 核心机制）]]
- [[entities/anthropic-12-mcp-production-patterns|Anthropic 官方生产级 Agent 最佳实践：12 个可复用的 MCP 设计模式]]
- [[entities/runtime-deploy-apache-doris-mcp-server-quick-suite-ai-analytics|AgentCore Runtime 部署 Apache Doris MCP Server]]
- [[entities/tencent-vibe-coding-to-agentic-engineering-backend|从Vibe Coding到Agentic Engineering：重构后台开发全流程 — 腾讯技术工程]]
- [[entities/boris-cherny-ide-to-agent-console|Boris Cherny — 从 IDE 到 Agent 控制台]]
- [[entities/claude-code-skills-mcp-rules-source-analysis.md|读完 Claude Code 源码才发现 Skills/MCP/Rules 的区别远没有你想的那么大]]
- [[concepts/ai-agent-exploration-path|AI Agent 探索之路：从 Task-Driven 到 Goal-Driven]]
- [[entities/claude-code-harness-deep-understanding|深入理解 Claude Code 源码中的 Agent Harness 构建之道]]
- [[entities/anthropic-官方生产级-agent-最佳实践12-个可复用的-mcp-设计模式-v2|Anthropic 官方生产级 Agent 最佳实践：12 个可复用的 MCP 设计模式]]
- [[entities/imclaw通过微信飞书操控claude-code-coodex-gemini-clipi-agent蜂群|IMClaw：通过微信/飞书操控ClaudeCode/Codex/GeminiCLI/Pi Agent蜂群]]
- [[entities/anthropic-官方技能最佳实践14-个可复用的-agent-skills-设计模式|Anthropic 官方技能最佳实践：14 个可复用的 Agent Skills 设计模式]]
- [[entities/claude-code-core-internals|Claude Code 源码核心机制详解]]
- [[entities/claude-code-source-architecture|Claude Code 源码拆解：从启动到多 Agent 扩展层]]
- [[entities/context-window-management|Agent 上下文窗口管理对比]]
- [[entities/boris-cherny-新访谈开发工具正在从-ide-变成-agent-控制台|Boris Cherny 新访谈：开发工具正在从 IDE 变成 Agent 控制台]]
- [[entities/boris-cherny-新访谈开发工具正在从-ide-变成-agent-控制台-v2|Boris Cherny 新访谈：开发工具正在从 IDE 变成 Agent 控制台]]
- [[entities/claude-发布官方报告承认存在-3-处质量退化问题|Claude 发布官方报告，承认存在 3 处质量退化问题]]

- [[entities/claude-code开发负责人-为何放弃rag而选择agentic-search|Claude Code 开发负责人：为何放弃 RAG 而选择 Agentic Search]]
- [[entities/harness-production-agent-engineering-deficit|Harness如何支撑Agent在生产环境稳定运行？]] ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

→ [[raw/articles/xero-announces-integration-with-anthropics-claude.md|原文存档]] ^[raw/articles/claude-code-skills-mcp-rules-source-analysis.md]

- [[entities/ai-agent-engineer-capability-map|AI Agent 工程师能力地图]]
- [[moc/claude-code-complete-guide|MOC]]