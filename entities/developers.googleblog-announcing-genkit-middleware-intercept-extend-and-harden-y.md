---

description: Genkit middleware 是 Google Genkit 框架的可组合拦截层，在 Generate/Model/Tool 三层注入自定义行为，实现重试、审批、内容过滤等横切关注点
title: "Announcing Genkit Middleware"
type: entity
tags: [genkit, middleware, agent-framework, reliability, go, typescript, dart, python]
created: 2026-05-16
updated: 2026-12-11
review_value: 9
review_confidence: 8
review_recommendation: worth-reading
sources: [raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# Announcing Genkit Middleware
## 核心架构：三层拦截体系
Genkit 的 tool loop 每次迭代经历：模型生成输出 → 工具执行 → 结果反馈新模型调用 → 循环直到模型结束。Middleware 在此循环的三层注入钩子： ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
| 层级 | 触发频率 | 设计意图 |
|------|----------|---------|
| **Generate Hook** | 每轮 tool-loop 迭代执行一次 | 上下文注入、消息改写、会话级逻辑 |
| **Model Hook** | 每次模型 API 调用执行一次 | 重试、fallback、缓存、延迟日志 |
| **Tool Hook** | 每次工具执行时执行一次 | 人工审批、沙箱隔离、按工具日志 |
这个三层设计的精妙之处在于：**Generate 层处理对话级横切关注点，Model 层处理模型提供商级可靠性，Tool 层处理工具执行级安全和审计**。三层职责清晰分离，避免了单一职责膨胀。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

## 预置中间件分析
### Retry — 瞬态故障弹性
使用指数退避 + jitter 自动重试 `RESOURCE_EXHAUSTED`、`UNAVAILABLE` 等瞬态错误。仅重试模型 API 调用，不重放整个 tool loop——这是一个关键的设计选择，避免了工具副作用被重复执行的风险。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
**典型场景**：LLM API 提供商的速率限制（rate limit）恢复、区域级临时不可用。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

### Fallback — 多模型韧性
在指定错误码触发时切换到备用模型，支持跨提供商（例如 Gemini → Claude）。这对生产级应用至关重要——单一模型依赖是可靠性单点故障。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
**典型场景**：主模型配额超限、服务降级时的优雅切换。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

### Tool Approval — 人工在环（Human-in-the-Loop）
通过 allow-list 限制工具执行，任何未授权工具触发中断（interrupt），等待人工确认后恢复。这为 Agentic 应用的破坏性操作提供了安全阀。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
**典型场景**：删除文件、发送邮件、支付操作等高风险工具调用前的确认。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

### Skills — 动态技能注入
扫描目录中的 `SKILL.md` 文件并注入系统 prompt，同时暴露 `use_skill` 工具供模型按需加载。这实现了**技能的热插拔**，无需重启应用即可更新模型行为。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
**典型场景**：RAG 知识库补充、角色扮演（persona）切换、领域专业知识注入。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

### Filesystem — 沙箱化文件系统访问
通过注入工具（`list_files`、`read_file`、`write_file`、`edit_file`）给予模型受限的文件系统访问，路径安全强制执行防止目录遍历（directory traversal）攻击。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
**典型场景**：代码生成 Agent 的工作区隔离、文档处理应用。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

## 深度分析
### 1. Middleware 组合顺序语义：显式化的洋葱模型
Genkit 明确采用**从左到右的包装顺序**：第一个列出的 Middleware 是最外层包装，依次向内。官方示例中 `Retry{MaxRetries: 3}` 包裹 `ContentFilter`，意味着重试逻辑会包含内容过滤的结果——如果内容过滤失败（forbidden term 被检测到而返回错误），重试会再次执行整个 `ContentFilter` 逻辑——原文一句 "Order matters, and Genkit makes it explicit" 表明顺序语义是 `WithUse(...)` API 的显式部分，而非隐式约定。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
这种洋葱模型顺序在组合时需要仔细考虑：

- **幂等性**：如果中间件的操作是幂等的，顺序通常不重要
- **副作用**：如果中间件有非幂等副作用（如日志、审批），顺序会改变可观测行为
- **错误传播**：内层中间件的错误向外传播，外层可决定是否重试。推论：上例中 ContentFilter 的策略性拒绝会**消耗一次 Retry 配额**——"违规内容"与"瞬时故障"在错误通道上不可区分，重试一个必然失败的过滤纯属浪费；严肃实现应区分错误类型，让 Retry 只对可重试错误生效

另一个契约细节：**工厂函数在每次 `generate()` 调用时都会执行一次**，且只需实现自己需要的 hooks（原文："you implement only the hooks you need"）。两个推论：中间件实例不跨调用共享，天然规避状态泄露；但工厂内的昂贵初始化（加载词表、建立连接）会在每次调用中重复付出，热路径上需另做缓存。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

### 2. 从 prompt 软约束到 middleware 硬约束
原文的 customer-support 场景点明了动机：要确保模型"永不提及竞品或内部定价"，与其在 prompt 中反复编码规则，不如用 middleware **确定性地强制执行**——约 20 行的 ContentFilter 通过 `WrapModel` 拦截模型响应，对小写化文本做 forbidden term 匹配，命中即返回错误。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
这体现了一个架构分野：**prompt 是概率性软约束，middleware 是确定性硬约束**。内容安全、合规红线这类"绝对不可违反"的规则，写进系统 prompt 只能降低违规概率，放进 middleware 则成为系统不变量——把策略执行从模型侧移到应用侧，行为不再依赖模型的"自觉"。

### 3. 与传统 Web Middleware 的范式对比
传统 Web 中间件（如 Express middleware）处理线性请求-响应周期，每个请求穿过链一次。Genkit middleware 运行在**迭代式的工具循环**中，复杂性来源不同：

- 同一 hook 可能在单个 `generate()` 调用中执行多次（tool loop 每轮迭代都触发 Generate hook）
- Generate hook 在每次迭代都执行，累积效果需要考虑状态管理
- Tool hook 的副作用会改变状态，影响后续迭代的模型输入
- 迭代结构使"部分重放"成为可能且必要：Retry 只重放模型 API 调用而不重放整个 tool loop——线性 Web 请求模型中没有这个维度的决策

### 4. Tool Approval 的中断-恢复状态机
原文 ToolApproval 示例揭示了一个完整的中断-恢复协议，比 allow-list 本身更值得研究：

1. 空 `AllowedTools` 列表意味着**每个工具调用都产生 interrupt**——适用于审计级严格场景
2. `generate()` 返回后应用检查 `resp.Interrupts()`，tool loop 在此处**暂停而非失败**
3. 应用把 interrupt 呈现给用户，批准后用 `RestartWith()` 附加审批 metadata（如 `toolApproved: true`）恢复该工具
4. 用 `resp.History()` 的完整对话历史加上 `WithToolRestarts(approved)` 重新发起 `generate()`——tool loop 从断点续跑，而非从头重放 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

这是一个**可持久化的暂停点**设计：暂停状态完全由 History 与 Interrupts 表示，恢复逻辑完全在应用侧。人工审批因此可跨越任意长的时间窗口（小时甚至天级），也天然适配审批人与发起人分离的多租户流程——同步回调式 human-in-the-loop 做不到这一点。

### 5. 跨语言一致性与生态位
Middleware 在 TypeScript、Go、Dart 三种语言中可用（Python 支持即将到来），核心契约极简且跨语言同构：提供一个 `name()` 和一个工厂函数（Go 中即返回 `*ai.Hooks` 的 `New(ctx)`），返回需要实现的 hooks。 ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
"最小接口 + 选择性实现"使同一中间件概念能低成本移植到多语言栈，降低多语言项目的维护复杂度。原文还鼓励把通用中间件**发布为独立包**共享——预置的 Retry/Fallback/ToolApproval/Skills/Filesystem 五件套正是这个生态位的第一批填充者，第三方中间件与它们的组合方式没有任何特殊通道，全靠同一套顺序堆栈语义。

### 6. 与主流 Agent 框架的对比
| 特性 | Genkit Middleware | LangChain Agents | OpenAI Agent SDK |
|------|-------------------|------------------|------------------|
| 拦截层级 | Generate/Model/Tool 三层 | 主要是 Tool 层 | 类似 LangChain |
| 组合方式 | 显式顺序堆栈 | 链式调用 | 链式调用 |
| 预置中间件 | Retry/Fallback/Approval/Skills/Filesystem | 有限 | 极少 |
| 多语言支持 | TS/Go/Dart/Python | JS/Python | JS |
表格之外的深层差异：LangChain/OpenAI SDK 的扩展点多为回调或继承式定制，而 Genkit 用**统一的中间件抽象**覆盖可靠性（Retry/Fallback）、安全（ToolApproval/Filesystem）与上下文（Skills）三类性质不同的关注点——任何新关注点都能以同一种方式插入现有堆栈、被同一套 Dev UI 追踪，框架无需为每类关注点各开扩展通道。
## 实践启示
### 1. 生产级应用的 Middleware 堆栈建议
典型的生产 Agentic 应用应考虑以下堆栈顺序（从外到内）：^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]
```
[Retry (外层)] → [ToolApproval (人工审批)] → [ContentFilter (内容安全)] → [Model (核心逻辑)]
```

- **Retry 最外层**：最大化重试成功率，因为重试会包含所有内层逻辑
- **ToolApproval 次外层**：高风险操作前强制人工介入
- **ContentFilter 中间层**：在模型输出后、工具执行前拦截不合规内容
- **Model 最内层**：直接与模型提供商交互

### 2. 自定义 Middleware 设计原则
编写自定义中间件时应遵循： ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

- **单一职责**：每个中间件只解决一个横切关注点
- **幂等性优先**：尽量设计幂等的 hook，便于重试
- **错误明确化**：使用结构化错误信息，便于调试
- **状态隔离**：避免在 hook 中存储跨调用状态，使用外部存储

### 3. 调试与可观测性
Genkit Developer UI 提供了中间件执行的可视化追踪，这是开发和调试时的利器。在生产环境中，应考虑： ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

- 在 Model hook 中记录每次 API 调用的延迟和 token 消耗
- 在 Tool hook 中记录工具执行的输入输出（脱敏后）
- 使用分布式追踪（OpenTelemetry）聚合跨服务调用

### 4. 安全考量
ToolApproval 中间件是安全关键路径： ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

- **空 `AllowedTools` 列表** 意味着每个工具调用都会中断——适用于高安全场景
- `RestartWith()` 的 approval metadata 应加密存储，防止注入
- 考虑审批流程的审计日志保留策略

### 5. 性能影响
Middleware 链会增加每次调用的延迟： ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

- **零开销设计**：Genkit 的 hook 机制只在需要时调用对应接口
- **Lazy 初始化**：工厂函数在每次 `generate()` 调用时创建新实例，避免状态泄露
- 监控建议：在 Model hook 层面监控端到端延迟，区分模型 API 延迟和中间件开销

## 相关资源
## 相关实体
- [[entities/announcing-genkit-middleware-intercept-extend-and-harden-your-agentic-apps]]
- [[entities/pi-mono]]
- [[entities/microsoft-agent-framework-structured-output]]
- [[entities/agentscope-java-harness-framework-enterprise-distributed]]
- [[entities/skillsui]]

→ [[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y|原文存档]] ^[raw/articles/developers.googleblog-announcing-genkit-middleware-intercept-extend-and-harden-y.md]

## 标签
#genkit #middleware #agent-framework #reliability #go #typescript #dart #python