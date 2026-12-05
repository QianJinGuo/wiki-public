---

title: "4 ways we’re using our MCP server at Figma"
created: 2026-06-19
updated: 2026-12-03
type: entity
tags: [agent, ai, mcp, figma]
source: "[[raw/articles/4-ways-were-using-our-mcp-server-at-figma]]"
review_value: 8
review_confidence: 8
review_stars: 6
sources:
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 4 ways we’re using our MCP server at Figma

## Overview



Two months after [opening the canvas to agents ![Image 1: Dark terminal window labeled “earthling—zsh” overlays a green-toned UI design canvas, showing a command to generate a button component set and status messages confirming files read and 72 variants created.](https://cdn.sanity.io/images/599r6htc/regionalized/e0ba3dc919974436fcf5a83c920ebccbf45ca743-1920x1080.png?w=1920&h=1080&q=75&fit=crop&crop=focalpoint&auto=format) ### Agents, meet the Figma canvas Starting today, you can use AI agents to design directly on the Figma canvas. And with skills, you can guide agents with context about your team’s decisions and intent.](https://www.figma.com/blog/the-figma-canvas-is-now-open-to-agents/), the [Figma MCP server ![Image 2: Abstract illustration of interlocking organic shapes in purple and orange on a dark green background.](https://cdn.sanity.io/images/599r6htc/regionalized/35f6fde4ce9f85257cecfcb6af666932842ab4af-3264x1836.png?w=3264&h=1836&q=75&fit=crop&crop=focalpoint&auto=format) ### The TL;DR on MCP: Why context matters and how to put it to work Figma’s MCP server brings your design decisions into the tools where code gets written—so what gets built actually matches what was designed. Here’s what that unlocks for everyone who builds products.](https://www.figma.com/blog/the-tldr-on-mcp/) now works across Figma Slides, [FigJam ![Image 3: Abstract layered graphic with orange, blue, and green blocks. Magenta squares labeled “1,” “2,” and “3” in bright green appear in different corners. Dark red bars cross the center. A large black curved brushstroke forms an upward-pointing arrow, partially covering the numbers.](https://cdn.sanity.io/images/599r6htc/regionalized/8a3ce8f118e4296961e3d68a5bbb771912f5e1db-6400x3600.png?w=6400&h=3600&q=75&fit=crop&crop=focalpoint&auto=format) ### FigJam is now your coding agent’s whiteboard too Agents are changing your code faster than your team can follow. Now you can close that gap with new MCP skills, architecture layouts, and more in FigJam.](https://www.figma.com/blog/figjam-your-coding-agents-whiteboard/), [Figma Make ### Figma Make, now on your local code From visual editing to contextual prompting and collaboration, Figma Make is expanding how teams can design with code.](https://www.figma.com/blog/figma-make-now-on-your-local-code/), and the new [Figma agent ### The Figma design agent is here Starting today, work with an agent that is built for Figma—directly on the canvas.](https://www.figma.com/blog/the-figma-agent-is-here/). That means presentation decks, FigJam boards, and Make prototypes can all be created or updated from a prompt. The MCP server also supports [custom fonts](https://help.figma.com/hc/en-us/articles/360039956894-Add-a-font-to-Figma#h_01KRYE1RA8K6RRADCBAS6FJATS) and lets you download images and icons—as SVG, PDF, JPG, or PNG—from design files through the new [download_assets](https://developers.figma.com/docs/figma-mcp-server/tools-and-prompts/#download_assets) tool. ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

Here are four workflows Figmates are running right now using these new capabilities. ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

Mallory Dean, a designer advocate at Figma, maintains an evergreen deck covering Figma’s AI product launches. It's a living deck that she refreshes every few weeks so that what she's presenting at design talks and customer meetings stays current as we ship. ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

The [Figma MCP server](https://www.figma.com/blog/the-tldr-on-mcp/) now supports uploaded custom fonts, so any typeface saved on your machine can be prompted to render correctly in designs or slides. ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

After we launched the [Figma agent ### The Figma design agent is here Starting today, work with an agent that is built for Figma—directly on the canvas.](https://www.figma.com/blog/the-figma-agent-is-here/), she prompted in her code editor: `"Up ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

## 深度分析

**MCP 从"数据通道"到"创作引擎"的跃迁**：Figma MCP server 的核心突破不在于技术架构本身，而在于它将 MCP 协议从被动的上下文提供者（读取设计 token、样式变量）转变为 agent 的主动创作工具。Slides 自动生成、FigJam 数据聚合、Make 双向代码-设计循环——这三个场景共同指向一个趋势：MCP 工具链正在重新定义"设计系统"的边界，从静态组件库扩展到 agent 可执行的动态工作流 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

### Slides automation: agents as maintainers of living documents

Mallory Dean's evergreen AI-launches deck fits agents unusually well: the job is keeping a document permanently current. Her refresh prompt names its grounding sources — Slack, Google Drive, the Shortcut blog, release notes — and asks for refreshes plus new-slide proposals ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:26]. Execution runs through two layers: the `use_figma` MCP tool for canvas operations and the `/figma-use-slides` skill for Slides workflow, updating against her template rather than an invented structure ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:26].

Custom font support matters: the agent renders her uploaded typefaces, not web-safe approximations — the difference between a customer-presentable deck and a merely draftable one ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:24]. The setup also generalizes across PM kickoffs, design explorations, GTM plans, and customer-facing sales decks — all template-plus-refresh work ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:30]. Maintenance against a fixed template is a better agent fit than greenfield creation: the template constrains the output, so errors stay localized and review is cheap.

**"最后 20% 仍需人类判断"的工程现实**：Mallory 的 deck 更新案例揭示了当前 agent 辅助设计的真实形态——agent 完成了 80% 的内容填充和布局工作，但图片替换、文案微调、品牌一致性检查仍需设计师介入。这不是技术缺陷，而是设计工作的本质属性：审美判断和上下文理解是 LLM 最后才能攻克的堡垒 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

### Design-data grounding: starting from the company's current state

Prasant Lokinendi's `/figjam-builder` skill attacks the cold start: prepping a kickoff FigJam used to mean manually importing company context and formatting it to fit; the skill encodes those instructions once ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:34]. For the Make voice-to-text launch, a single prompt assembled the board from four systems — Slack, Asana, and Notion for project structure, Hex for analytics — so the workshop opened on current product vision, customer insights, and decisions already made, not an empty canvas ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:36].

The value here is data grounding, not drawing: a FigJam built from live sources is an organizational snapshot, one built from imagination is a mockup of one. The cost is real too — each source adds its own connector configuration, permission scoping, and failure handling, so a four-source prompt sits near the practical ceiling for a hand-wired workflow.

**跨工具编排的隐性成本**：Prasant 的 FigJam builder 案例展示了 agent 从 Slack + Asana + Notion + Hex 聚合数据的能力 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:36]，但也暴露了隐性工程成本——每个数据源需要独立的 MCP connector 配置、权限管理和错误处理。当 connector 数量超过 3-4 个时，编排复杂度呈指数增长，因此把"去哪里取数、如何排版"固化成可复用的 skill（如 `/figjam-builder` ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:34]）成为控制复杂度的关键手段。

### Internal workflow integration: one component, two representations

The third workflow moves the MCP server into the actual product-development path. The server now works inside Figma Make, closing the loop from design edits to a production pull request without leaving Figma ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:40]. Iris Lin's audio-editor demo shows why: drag-to-reorder clips, a level popover, and a scrubbing playhead are hard to judge in a static file, so she branched the code and built them as real software first ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:42].

The round trip is the notable part: she brought the Make preview back onto the canvas as design layers, rebuilt from her library's components; restyled the audio-clip component with default, hover, and drag states; then had the agent pull those states back into the code ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:44]. Canvas and codebase become two representations of one component instead of two artifacts kept in sync by hand — retiring the design-handoff ceremony rather than accelerating it.

**设计-代码双向循环的架构意义**：Iris 的 Make 案例（设计→代码→设计的完整闭环）代表了 MCP 工具链的最高价值形态——不是单向的"从设计生成代码"，而是双向的"设计变更自动同步到代码，代码实现反馈到设计"。这对传统的 design handoff 流程构成了结构性替代 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

### Lessons for MCP adoption

Together the three workflows read as an adoption checklist for teams bringing MCP in-house:

1. **Tools plus skills beats context alone.** Read-only design data was MCP's first generation of value; every workflow above executes through `use_figma`, while domain knowledge lives in skills like `/figma-use-slides` and `/figjam-builder`, not in prompts ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:34].
2. **Name the grounding sources in the prompt.** Each workflow names concrete systems (Slack, Google Drive, Shortcut, Asana, Notion, Hex); connector breadth and permission hygiene, not model quality, set the ceiling ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:36].
3. **Budget for the human last mile.** All three stories end in a planned review pass — image swaps, copy edits, design judgment — not treated as agent failure ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:28].
4. **Start with recurring maintenance, not greenfield creation.** Evergreen decks and workshop templates have stable structure and cheap review; that is where agent leverage compounds first.
5. **Aim at bidirectional loops.** The highest-leverage pattern is the Make-style round trip: a change in one representation propagates to the other ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md:44].

This trajectory — context provider → tool executor → workflow encoder — mirrors [[concepts/model-context-protocol-mcp]], and freezing team workflow into reusable skills aligns with [[concepts/skill-engineering-principles]].

## 实践启示

1. **MCP 工具选型应以"编排能力"为首要标准**：评估 MCP server 时，不要只看单点功能（能否读取 Figma token），更要看它能否与 3+ 个外部数据源联动。Figma MCP 的真正价值在于 Slides + FigJam + Make 的三合一编排能力 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

2. **为 agent 工作流设计"人工检查点"**：80/20 法则适用于所有 agent 辅助设计场景。在工作流中明确规划人工介入节点（图片替换、品牌检查、文案微调），而不是期望 agent 端到端完成 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

3. **Custom Skills 是 MCP 生态的差异化壁垒**：Prasant 的 `/figjam-builder` 和 Mallory 的 deck 更新 skill 都是团队特有的工作流封装。投资 custom skill 开发比依赖通用 MCP 工具更能产生持久竞争优势 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

4. **设计系统的边界需要重新定义**：当 agent 可以直接操作设计 canvas 时，设计系统不再只是组件库和 token——它需要扩展到 agent 可理解的规则集（布局约束、品牌指南、交互模式）。Figma Skills 是这一方向的早期探索 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

5. **优先投资双向工作流**：设计→代码的单向生成已经成熟，但设计↔代码的双向同步才是真正的生产力倍增器。评估工具链时，优先选择支持 Make/Preview → Canvas → Code 完整循环的方案 ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]。

→ [[raw/articles/4-ways-were-using-our-mcp-server-at-figma|原文存档]] ^[raw/articles/4-ways-were-using-our-mcp-server-at-figma.md]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
- 相关: Agent 架构

