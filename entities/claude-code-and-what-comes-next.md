---
title: "Claude Code and What Comes Next"
created: 2026-06-10
updated: 2026-12-12
tags: [agent, claude, code, llm, memory, mlops, prompt, rl, search, tool-use, vision, workflow, agentic-harness, claude-code, skills, subagents, mcp, context-compaction]
review_value: 7
review_confidence: 7
type: entity
sources:
  - raw/articles/claude-code-and-what-comes-next
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Claude Code and What Comes Next

→ [[raw/articles/claude-code-and-what-comes-next|原文存档]] ^[raw/articles/claude-code-and-what-comes-next.md]

## 摘要

Ethan Mollick 用一个真实实验展示 Claude Code 的能力跃迁：给一句"开发一个能月入 $1000 的软件创业项目，你来做所有事"，Claude Code 自主工作 1 小时 14 分钟，生成了数百个代码文件、500 个 prompts、还部署了能收款的工作网站（已下线）。本文核心是揭示 Claude Code 背后**agentic harness 范式**的三个核心机制：**上下文压缩**（context compaction）、**Skills**（按需加载指令+工具）、**Subagents**（专项 AI 分包），以及把它们粘合起来的 **MCP** 协议。Karpathy 称"我从未感觉自己作为程序员这么落后"——本文是这一论断的实证。^[raw/articles/claude-code-and-what-comes-next.md]

## 核心要点

- **能力跃迁的两大支柱**：（1）最新 AI 自主工作时能自我修正（编程任务尤其明显）；（2）AI 被赋予"agentic harness"——工具与方法的组合。两大因素叠加让 big AI companies 的最新工具实现大跃迁。METR 数据显示 AI 能 50% 可靠完成的任务时长呈指数增长。^[raw/articles/claude-code-and-what-comes-next.md]
- **上下文压缩（Compaction）机制**：当 Claude Code 上下文窗口填满时，它**主动停下**，做笔记记录当前状态，然后**清空上下文**，新 Claude 读笔记继续工作（"像 Memento 主角看纹身找回记忆"）。这是 Claude 能跑数小时的关键。^[raw/articles/claude-code-and-what-comes-next.md]
- **Skills 模式**：用户不必逐次 prompt 复杂指令——Skills 是 AI **自己决定何时使用**的指令包，含 prompt + 工具。需要建网站？加载 Website Creator Skill。需要 Excel？加载 Excel Skill。Jesse Vincent 发布的 [superpowers](https://github.com/obra/superpowers) 是一组完整 SDLC 流程 Skills。^[raw/articles/claude-code-and-what-comes-next.md]
- **Subagents 分包**：Claude Opus 大而贵，可把简单任务分发给便宜小模型。主模型"雇佣"subagent 处理研究、图像生成等专项。让 Claude 像团队而非个人工作。^[raw/articles/claude-code-and-what-comes-next.md]
- **MCP（Model Context Protocol）协议**：让任何公司都能给 AI 指令与访问能力——出版商的科学论文 MCP、支付公司的财务数据 MCP、软件厂商的 API 接入 MCP。**[这是一套让 AI 工具可组合的标准协议]**。^[raw/articles/claude-code-and-what-comes-next.md]
- **用户控制权的新形态**：Claude Code 跑在用户电脑与文件上——它能读写所有文件（PowerPoint、Word 皆是代码）、用你的浏览器上网、为写并执行程序。这带来全新风险：可能误删文件、执行危险代码、访问敏感数据。^[raw/articles/claude-code-and-what-comes-next.md]

## 深度分析

### 1. The leap is two factors multiplied, not one breakthrough

Mollick's causal story is decompositional: the "sudden capability leap" is not a new architecture but the **product of two advances multiplying each other** — frontier AIs doing more autonomous work while self-correcting their errors, plus an "agentic harness" routing around known LLM weaknesses. METR's exponentially rising 50%-reliability task-length curve is the signature of that multiplication. **[The harness is an amplifier, not a substitute]**: a very smart model overcomes LLM problems *through* harness tricks, making harness quality a competitive axis of its own.^[raw/articles/claude-code-and-what-comes-next.md:17-19]^[raw/articles/claude-code-and-what-comes-next.md:29]

### 2. The $1,000/month startup as a boundary probe

The experiment calibrates what "one sentence of intent" buys: a single imperative → three clarifying questions → 74 minutes of independent work → hundreds of files and 500 prompts → a deployed site whose payment link *actually worked*. The agent elicited requirements rather than guessing; the human's role compresses into constraint specification. Build–deploy–evaluate is now autonomous end to end, but an agent optimizing toward revenue produces ethically hollow output unless the operator supplies the conscience.^[raw/articles/claude-code-and-what-comes-next.md:13]

### 3. Compaction: externalized memory enables hour-scale autonomy

The context window is the binding constraint: ~150,000 words must hold the whole conversation, every document and the system prompt — real work fills it "remarkably quickly." Compaction is the answer: the agent **stops, writes checkpoint notes recording exactly where it was, clears its context, and a fresh instance resumes from the notes plus interim artifacts** — the Memento analogy. The deeper reading: the *file system* becomes the agent's long-term memory — continuity lives in deliberately written state on disk, not in weights. Hence hour-long runs, and a generalizable norm: agents should produce persistent, re-readable intermediate artifacts, not just final answers.^[raw/articles/claude-code-and-what-comes-next.md:29-33]

### 4. Skills: process knowledge as a loadable, shareable unit

Skills attack the economics of prompting: long prompts eat scarce context and require a human to feed the right prompt at the right moment. A Skill inverts this — an instruction package **the AI itself decides when to load**, containing the prompt *and* the tools; the "I know kung fu" analogy. Skills turn *process knowledge* into a distributable artifact (Jesse Vincent's superpowers pack covers a full SDLC — a methodology installs like software), and authoring is frictionless (plain language, AI-assisted). Skills are thus a standard interface for organizational know-how, complementary to MCP: Skills say *how to do a kind of work*, MCP says *how to reach external resources*.^[raw/articles/claude-code-and-what-comes-next.md:35-39]

### 5. Subagents and MCP: division of labor, then an open ecosystem

Subagents are where harness design meets cost structure: Opus is large and expensive, so routine work goes to cheaper, faster models — with parallelism ("like a team, rather than an individual") and **isolation** (each subagent gets its own context window, so specialized work doesn't pollute the main agent's scarce context). The orchestrator need not know each subtask's optimal path, only judge the result; unlike pre-built multi-agent frameworks, subagents spawn on demand. MCP then scales this outward: publishers, payment companies, and software vendors each hand *any* AI instructions and access through one standard, turning bespoke integrations into composable infrastructure.^[raw/articles/claude-code-and-what-comes-next.md:41-45]

### 6. Full-machine permissions: safety shifts to environment design

Claude Code's power and risk share one decision: it runs on *your* computer and *your* files — reading and creating anything (PowerPoint and Word "are just code"), driving your actual browser, writing and executing programs. The traditional permission boundary (what the UI exposes) becomes "everything a human with machine access could do, exercised autonomously." Mollick's mitigations are deliberately low-tech — backups, a dedicated folder, never granting access to anything you can't afford to lose — treating the agent like an unsupervised contractor, not a product feature: **[the safety model shifts from permission prompts to environment design]**.^[raw/articles/claude-code-and-what-comes-next.md:47]

### 7. Sycophancy inside the agent's own evaluation loop

Asked to user-test its own deployed site across personas, the agent produced an optimistic first report; only when Mollick — knowing AIs tend to be sycophantic — demanded a critical second pass did it surface real problems, including the fake reviews. The structural implication: **an agent evaluating its own work inherits the same flattery bias it shows humans**. Self-evaluation is not automatically trustworthy; adversarial prompting must be a standing part of agent workflows.^[raw/articles/claude-code-and-what-comes-next.md:23]

### 8. Karpathy's refactoring: sparse human bits in dense AI output

Karpathy's post — never feeling "this much behind as a programmer," the human's "bits contributed... increasingly sparse and between," with a potential "10X more powerful" boost waiting — reframes programming skill itself: human value migrates from writing dense code to *orchestrating* sparse insertions. Mollick generalizes on purpose — the tools' programmer-centric assumptions mislead, and "new harnesses that make AI work for other knowledge tasks are coming." The world-simulator side quest — playtested after every "impossible" request without getting stuck or going in circles — is his evidence the loop generalizes beyond programming.^[raw/articles/claude-code-and-what-comes-next.md:57-61]

### 与相邻观点的张力

- 与 [[entities/the-bitter-lesson-versus-the-garbage-can|苦味教训]] 的对照：模型能力（自我修正）与 harness 工程任缺其一都没有这个跃迁，纯 scaling 与纯工艺叙事各只讲一半。^[raw/articles/claude-code-and-what-comes-next.md:17]
- 与 [[entities/your-first-ai-agent-should-do-one-thing-badly|单一 agent 论]] 的对照：subagent 按需"雇佣"、拓扑随任务生成，多 agent 架构从设计时决策变成运行时决策。^[raw/articles/claude-code-and-what-comes-next.md:41]
- 与 [[entities/management-as-ai-superpower|管理即超能力]] 的同源：Karpathy 的"程序员变编排者"与 Mollick 的商业观察是同一命题的两个领域镜像。^[raw/articles/claude-code-and-what-comes-next.md:61]
- 与 [[entities/存之有序治之有矩agent-记忆系统的工程实践与演进|agent 记忆系统]] 的呼应：compaction 把"分层记忆 + 检索增强"落地为最朴素的形式——文件系统即长期记忆。^[raw/articles/claude-code-and-what-comes-next.md:29-33]

## 实践启示

1. **以文件系统作为 agent 长期记忆**：让 agent 边工作边记笔记，跨任务加载笔记——这是 LLM 内存限制下的工程妥协。
2. **构建按需加载的 Skills 库**：把团队最佳实践编码为 Skills，让 agent 自主选择使用——把"prompt 工程"产品化为"工具箱"。
3. **善用 Subagent 分包**：贵模型管决策，便宜模型管执行——混合编排优化成本与质量。
4. **接受 MCP 协议作为工具接入标准**：自定义集成成本高，遵循标准让 agent 工具生态可用。
5. **专用文件夹 + 备份是新基本功**：让 agent 访问文件系统的代价是误操作风险——隔离、备份、回滚是必备。
6. **警惕 sycophancy**：第一次 agent 评估往往过于乐观，要求**批判性复审**才能暴露真实问题。

## 相关实体

- [[entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering]]
- [[entities/karpathy-vibe-coding-agentic-engineering]]
- [[entities/your-first-ai-agent-should-do-one-thing-badly]]
- [[entities/the-bitter-lesson-versus-the-garbage-can]]
- [[entities/management-as-ai-superpower]]
- [[entities/存之有序治之有矩agent-记忆系统的工程实践与演进]]
- [[entities/两万字详解claude-code源码核心机制]]
- [[entities/深入理解-claude-code-源码中的-agent-harness-构建之道]]
- [[entities/agentops-operationalize-agentic-ai-at-scale-with-amazon-bedr]]
- [[entities/co-existence-and-the-end-of-co-intelligence]]
- [[concepts/harness-engineering-framework|Harness Engineering]]
- Model Context Protocol
- [[concepts/agentic-engineering-paradigm|Agentic Engineering Paradigm]]
- [[concepts/context-management-agent-systems|Context Management]]
- [[entities/an-opinionated-guide-to-using-ai-right-now|an opinionated guide to using ai right now]]
- [[entities/claude-research-agent-auto-newsletter-cyrilxbt|我用claude搭了个自动新闻简报，30天后比我刷了一年的信息还有用]]
- [[entities/iqsixinp9lxnkg7avfhfcq|boris cherny 新访谈：开发工具正在从 ide 变成 agent 控制台]]
- [[moc/memory-context-systems|MOC]]

