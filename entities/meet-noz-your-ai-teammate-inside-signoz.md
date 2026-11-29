---
title: "Meet Noz, your AI teammate inside SigNoz"
created: 2026-08-01
updated: 2026-11-30
type: entity
tags: ['raw', 'article']
sources: [raw/articles/meet-noz-your-ai-teammate-inside-signoz]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Meet Noz, your AI teammate inside SigNoz

> -> [[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md|原文存档]]

## 摘要

SigNoz 发布了内置于产品的 AI 队友 Noz（beta 阶段免费），它以侧边栏（sidepane）形式存在、自动感知当前页面上下文，可以基于用户自己的遥测数据和文档回答问题，也能根据自然语言描述直接生成告警规则和仪表盘，例如"当 checkout p99 延迟超过 2 秒时告警"即可自动构建对应告警规则。这个产品的出发点并非"加一个 AI 聊天机器人"，而是观察到用户长期把产品内置的人工客服聊天当成 AI 使用——期望即时回答 dashboard 构建和数据查询问题——说明产品内助手的需求早已存在。^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md]

文章还区分了 Noz 与上月发布的托管 MCP 服务器的定位：在 SigNoz 界面内工作、追求零配置时用 Noz（已随会话认证、可深链回 explorer）；当调查需要超出 SigNoz 范围（如关联最近 commit、GitHub issue、Slack 讨论）时，则通过 MCP 服务器让 Claude Code、Cursor、Codex 等外部 Agent 拉取 SigNoz 数据。后续路线图包括接入团队已有工具以引入更多调查上下文、承担更多重复性事故响应工作以降低 MTTR，以及构建告警触发式调查（告警触发时 Noz 自动开始收集上下文）。^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md]

## 关键要点

- Noz 目前处于 beta 阶段、免费使用，内置于 SigNoz Cloud 的侧边栏和独立全屏页面，无需安装。
- 用户过去一年已把产品内人工客服聊天当 AI 用，甚至发现对面是真人后道歉，这证明产品内即时问答需求真实存在。
- Noz 与 MCP 服务器共用同一开源基础：Noz 服务于 SigNoz 界面内的零配置场景，MCP 服务器服务于跨工具的外部 Agent 调查场景。
- 下一步方向：引入更多调查上下文、处理更多事故响应任务以降低 MTTR、支持告警触发后自动开始收集上下文。

## 深度分析

### The demand signal came from user behavior, not product strategy

SigNoz shipped human chat support inside the product long before Noz, and over the past year users gradually treated that chat as if it were an AI — asking how to build dashboards, why ingestion looked off, and how to write queries for specific services, then expecting instant answers and even apologizing once they realized a person had been replying all along.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:40] The team reads this as the decisive evidence that demand for an in-product assistant already existed before anyone shipped one: Noz answers a measured behavior, not a "add a chatbot because everyone else has one" mandate.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:38-40] Just as telling, the questions users asked reduced to the same mechanical steps every time — finding the right data, remembering attribute names, and converting a rough intent into an alert or dashboard — which is precisely the surface an agent can automate.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:42]

### Context-awareness is the product shape, not a feature

Noz is not a floating chat widget: it lives in a sidepane next to whatever the user is viewing, so it inherits the page context automatically.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:48] The canonical demonstration is natural-language alert construction — "alert me when checkout p99 latency goes above 2 seconds" produces a built alert rule rather than instructions for building one.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:48] The same describe-and-assemble pattern extends across the product: dashboard panels get assembled from a description, and questions about error rates, slow traces, and log volume for a service hand off into the explorer when manual digging is needed.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:50-52] The framing is deliberate: Noz is positioned as a teammate that does the grunt work — finding data, writing queries, building artifacts — while engineers stay in control of the decisions.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:44]

### Two surfaces, one foundation: Noz versus the MCP server

The hosted MCP server shipped a month earlier, and the two entry points connect AI to the same SigNoz data but are designed for different moments rather than competing.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:56] Noz is the zero-setup path: already present in the sidepane, authenticated with the user's session, aware of the current page, and able to deep-link results back into the explorer — which makes it the right fit for anything that runs through the SigNoz UI and cannot be driven by a terminal-based agent.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:58] The MCP server serves the opposite moment, when an investigation reaches past SigNoz: external agents such as Claude Code, Cursor, or Codex can pull SigNoz data alongside other tools to correlate a latency spike with a recent commit, a GitHub issue, or a Slack thread in one place.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:60] Both rest on the same open foundation, so the choice reduces to where the work starts: inside the product (Noz is faster) or across external tools (MCP connects the data outward).^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:62] This pairing maps cleanly onto the broader [[concepts/model-context-protocol-mcp]] pattern of giving external agents governed read access to product data, and onto [[concepts/agentic-workflow-patterns]] where context gathering precedes diagnosis.

### The roadmap bets on context ingestion and proactive incident work

Two directions are named for what comes next. First, bringing more investigation context into SigNoz: important investigations usually involve more than telemetry, so connecting the tools a team already uses lets Noz pull that context into the investigation instead of leaving the user to stitch it together by hand.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:66-68] Second, handling more incident-response work: Noz already helps investigate by correlating signals and narrowing likely causes, and the roadmap extends that flow toward repetitive incident tasks, MTTR reduction, and alert-triggered investigations in which Noz starts gathering context the moment an alert fires instead of waiting to be asked.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:70] Throughout, the division of labor stays fixed — the agent absorbs repetitive work while engineers make the calls — which the team presents as what agent-native observability looks like in practice for an [[entities/observability-platform]].^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:72]

## 实践启示

1. Mine support transcripts before designing an in-product AI assistant: SigNoz derived its requirements from a year of users treating human support chat like an AI, not from a strategy document — real questions are a better spec than imagined ones.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:38-42]
2. Give in-product assistants page context by construction: a sidepane that senses the current view removes the re-explaining step external chatbots force, making natural-language artifact creation (alerts, dashboards) practical.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:48]
3. When your product's data is useful to agents, ship both surfaces: an embedded zero-setup assistant for work inside the UI, plus an MCP server so external agents like Claude Code, Cursor, or Codex can correlate your data with commits, issues, and chat threads.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:56-62]
4. Frame the AI as a teammate with an explicit division of labor — it handles mechanical steps and repetitive incident tasks, humans retain decisions — which is also how the roadmap pursues MTTR gains without displacing engineers.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:70-72]
5. Evaluating Noz in a SigNoz workspace is cheap: it is free while in beta, requires no installation, and the designed first workflow is simply asking it to build an alert for a service you care about.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:76-80]
6. Plan for alert-triggered investigation: once the assistant starts gathering context at alert time instead of waiting for a question, incident response shifts from human-initiated to event-initiated — worth aligning your alert taxonomy and escalation runbooks now.^[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md:70]

## 来源

- 原文: [[raw/articles/meet-noz-your-ai-teammate-inside-signoz.md|Meet Noz, your AI teammate inside SigNoz]]
