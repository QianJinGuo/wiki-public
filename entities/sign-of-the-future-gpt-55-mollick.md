---
title: "GPT-5.5：Sign of the Future — Mollick 的模型/Apps/Harnesses 三层框架与 4 提示 PhD 论文实验"
description: "Ethan Mollick（One Useful Thing，2026-04-23）早期体验 GPT-5.5 的核心洞察：(1) Models/Apps/Harnesses 三层独立推进但需组合才能产出真实价值；(2) 4 提示从 100+ 份 STATA/CSV 原始数据生成接近 PhD 水平的学术论文（统计真实但假设平庸）；(3) GPT-imagegen-2 让 Otter Test 跨过可用门槛（可渲染文字 + 高细节）；(4) 进步速度仍在加速，jagged frontier 边界外推到一年前不可想象的领域；(5) 长篇虚构仍卡在同样的瓶颈（uncanny、奇喻、对话同质化）。"
created: 2026-06-08
updated: 2026-12-06
type: entity
tags: [gpt-5, gpt-5-5, agentic-ai, model-apps-harnesses, ethan-mollick, one-useful-thing, image-generation, otter-test, openai-codex, jagged-frontier, long-form-fiction]
source: [[raw/articles/sign-of-the-future-gpt-55-mollick]]
review_value: 7
review_confidence: 6
review_recommendation: strong
review_stars: 4
confidence: 0.78
provenance_state: extracted
related:
  - entities/gpt5-just-does-stuff-mollick
  - entities/mollick-ai-32-otters-benchmark
  - entities/oneusefulthing-claude-code-what-comes-next
  - entities/claude-dispatch-interfaces-mollick
  - entities/jagged-ai-frontier-mollick
  - entities/opinionated-guide-ai-right-now-mollick
  - entities/bitter-lesson-garbage-can-mollick
sources:
  - raw/articles/sign-of-the-future-gpt-55-mollick
score_validated: 2026-09-05
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# GPT-5.5：Sign of the Future — Mollick 的模型/Apps/Harnesses 三层框架与 4 提示 PhD 论文实验

> 2026-06-08 引用自 Ethan Mollick《Sign of the future: GPT-5.5》，One Useful Thing，2026-04-23。Mollick 强调：未收 OpenAI 任何费用，OpenAI 也未审稿。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:60-62]

## 核心原语：Models / Apps / Harnesses 三层独立推进

Mollick 提出 AI 思考的新分层模型——不要把"AI"当一个东西看，而是三个相互关联的概念： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:18-20]

- **Models**（模型）：Opus 4.7 / Gemini 3.1 / GPT-5.5 — 推理能力的载体
- **Apps**（应用）：用户实际接触的产品界面 — ChatGPT 网站、Claude.ai、Claude Code、Claude Cowork、OpenAI Codex
- **Harnesses**（工具管线/Agent 框架）：AI 能调用的工具集 — 电脑控制、代码、研究、图像生成

**GPT-5.5 同期在三层都推进了**： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:22-22]
- 模型层：GPT-5.5 Pro（仅网站可访问）是最强子模型
- Apps 层：OpenAI Codex 桌面应用正在追赶 Claude Code 的设计
- Harnesses 层：图像模型 GPT-imagegen-2 是最有趣的突破

**关键洞察**：单层突破意义有限。Mollick 的两个"组合实验"都依赖三层联动——PhD 论文靠 Codex 调度 GPT-5.5 + Pro 反哺 + Codex 整合；D&D 游戏靠 Codex 调 GPT-5.5 + GPT-imagegen-2 + 多步自我修订。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:36-44]

## GPT-imagegen-2 与 Otter Test 跨越门槛

新图像模型能渲染高质量文字 + 几乎任意场景描述——这是 Otter Test（让 AI 画"在飞机上用 wifi 的水獭"）第一次真正跨过实用门槛。Mollick 用三段 prompt 演示： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:22-24]

1. **学术论文首图**："水獭科学家展示 Otter Test 结果，论文完美排版放在桌上"——可放大到看清正文 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:24-28]
2. **艺术画廊**："Klimt + Rothko + Matisse + Monet + Picasso + Titian + Rembrandt + O'Keefe 风格的画廊，墙上每幅画都是水獭在飞机上用笔记本，下面有可读标签" ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:32-32]
3. **可应用工作流**：PowerPoint slides / 产品 mockup / 示例网站 / 任何可描述的视觉 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:36-36]

**实际意义**：能渲染可读文字的图像模型第一次把"AI 图像生成"从"娱乐"推到"可工作流"层——产品 mockup、UI 线框、营销素材都可以 prompt 直接出。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:36-36]

## 4 提示 PhD 论文实验（最关键实证）

Mollick 用 GPT-5.5 测了一个"拖延了十年"的任务——他从 2010 年代初做众筹研究时累积的 100+ 份匿名数据（STATA + CSV + XLS + Word），从未写成论文。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:36-40]

**Prompt 链（仅 4 步）**： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
1. "帮我整理这些数据，生成新假设，用严格统计测试，写成学术论文，加文献综述和排版" ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
2. 论文初稿生成后，让 GPT-5.5 Pro 评论 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
3. 把 Pro 的意见喂回 Codex ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
4. Codex 整合修改 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]

**结果**： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
- 文献综述**全部真实**
- 统计数据**全部真实**（用复杂统计方法解决因果问题）
- Mollick 作为专家判断："**这假设不够 interesting，causation 有些 standard concern**"
- 整体评价："2nd year PhD 项目级别，4 提示就出了，自己没碰过一个字"

**意义**：4 提示 ≠ 4 动作。背后是 Codex 调度 + GPT-5.5 推理 + Pro 评论 + 多轮迭代的 harness 编排。统计真实 + 文献真实 + 排版正确 = 跨过了"博士级产出"的事实门槛。唯一短板是**判断力**（什么假设值得做）——这是 research taste，不是模型能力。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]

## 第二个组合实验：101 页 D&D 桌面 RPG

Mollick 让 Codex 创建一个原创 D&D 风格桌面 RPG： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:44-44]
- 全新奇幻世界设定 + 完整规则书 + 所有需要的表格
- 模拟玩家试玩 → 根据发现修订规则
- 自动用 imagegen-2 配 101 页 PDF
- 结果：**可玩的 101 页 RPG，含配图 + 试玩反馈**

## Jagged Frontier 的延伸边界

**进步领域**： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:50-52]
- 4 提示近 PhD 论文
- 一句话生成 101 页可玩 RPG
- 一年前都不可能的事

**仍然卡壳的领域**： ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:48-50]
- 长篇虚构：所有世代的模型都败在这里
  - 诡异的氛围过度
  - 复杂想法不兑现
  - 怪比喻（"weather and architecture are the same argument at different speeds"）
  - 太多华丽句式（一两次很酷，整本会累死）
  - 所有角色用同一种简短发声
  - 角色都叫 "Mara"
- 研究判断力：统计真实但假设平庸
- 长尾细节：复杂规则书每条规则都自洽很难

**核心结论**：GPT-5.5 证明模型/Apps/Harnesses 三层在同步加速，"jagged frontier"（参差不齐的前沿）仍在，但边界**外推**到一年前不可想象的领域。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:50-52]

## 与现有 Mollick 实体的差异化

| 实体 | 焦点 | 独特价值 |
|------|------|----------|
| `gpt5-just-does-stuff-mollick` | GPT-5 早期体验，"It Just Does Stuff"主动式 AI 原语 | 主动建议、auto-router、vibecoding 不陷入 doom loop |
| `mollick-ai-32-otters-benchmark` | Otter Test 30 模型对比基准 | 第一次系统量化图像模型能力变化 |
| `claude-dispatch-interfaces-mollick` | Claude Code 调度接口哲学 | 反思工具/任务/上下文架构 |
| `jagged-ai-frontier-mollick` | Jagged frontier 概念原始定义 | "AI 在某些事上超级强，其他事上完全不行" |
| **`sign-of-the-future-gpt-55-mollick`** (本文) | **GPT-5.5 三层框架 + 4 提示 PhD 论文实证** | **模型/Apps/Harnesses 分层 + 加速 + 仍未克服的虚构瓶颈** |

**核心轴差异**：本文是 GPT-5.5 升级版的实证（不是 GPT-5 早期体验），且首次提出三层框架作为 AI 思考的**生产分层**（不是观察视角）。 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:18-22]

## 实践启示（4 条）

1. **AI 思考分层**：不要比"Claude vs GPT"，而要思考"哪一层在加速"——模型是底座，App 是界面，Harness 是放大器 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:18-20]
2. **Harness 才是差异化**：同样 GPT-5.5 + 4 提示，Codex 的 multi-turn 调度让"PhD 论文"成为可能 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
3. **数据真实 ≠ 价值真实**：LLM 生成的论文统计全部真实但假设平庸 — research taste 仍是人类独占 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]
4. **Jagged frontier 在外推**：每年 frontier 都推得更远，但 fiction 这类"长期被卡"的领域仍未突破 — 投资/学习要选 frontier 推进速度快的方向 ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:50-52]

## 深度分析

### 1. 三层框架为什么成立：从"选模型"到"读系统"
Mollick 的 Models/Apps/Harnesses 区分表面是分类学，实质是把"AI 能力"拆成三个可独立观察的变量：模型决定推理底座，App 决定谁能在什么场景用到它，Harness 决定模型能触达多少工具与上下文。GPT-5.5 这轮发布同时推进三层（Pro 子模型、Codex 桌面应用追赶 Claude Code、GPT-imagegen-2），这本身就是框架有效性的证据——如果三层真的强耦合，发布就不会以"三层打包"的节奏出现。对选型的推论是：同样的模型接在不同 harness 上，产出上限由 harness 决定。这正是 [[entities/guide-ai-agents-models-apps-harnesses-mollick]] 与 [[entities/claude-dispatch-interfaces-mollick]] 中反复出现的论点，本文给出了它的 GPT-5.5 实证版^[raw/articles/sign-of-the-future-gpt-55-mollick.md:18-22]。

### 2. "4 提示"的真实含义：编排密度而非提示数量
"four prompts, without ever touching the text" 最容易被误读成"4 步操作"。实际链路是：Codex 驱动 GPT-5.5 整理数据、生成假设、跑统计并起草论文 → GPT-5.5 Pro 以更强的推理角色评论初稿 → 评论回喂 Codex 整合修订。这等于把学术生产中"起草—评审—修订"的角色闭环压进一次会话：4 个提示是 4 次高层决策，底下是 harness 编排的多轮工具调用。关键推论：以提示数量度量工作量已经失效，编排密度（多少个模型角色、多少轮反馈回路）才是新变量——这也解释了同一模型在聊天窗口与 Codex 中判若两物的现象^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]。

### 3. 真实性已不是瓶颈，判断力成为新的稀缺品
论文的文献综述与统计全部真实——幻觉这个旧问题在该任务上已退出瓶颈位；剩下的缺陷是"假设不够 interesting"与因果推断的标准顾虑。评价重心因此发生换位：从"产出是否可信"移到"产出是否值得"。方法正确而洞察平庸，意味着人类不可替代的部分收窄到 research taste——判断什么问题、什么假设值得投入的研究品味。对研究流程的预示是：同行评议与导师制的人力将从事实核查转向原创性审查，而"专家一眼看出平庸"的这种能力，恰恰是 4 提示闭环里没有的角色^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]。

### 4. Otter Test 的门槛跨越：验收成本决定落地速度
GPT-imagegen-2 跨过 Otter Test 的意义不在"画得好"，而在文字渲染这一具体能力解锁了工作流。幻灯片、产品 mockup、示例网站这类视觉交付物的验收标准是"文字是否可读、布局是否正确"——可判定、验收成本低；对比之下，文本产出的质量判断依赖逐句细读，专业门槛更高。这解释了为什么 Mollick 把三段演示从学术论文首图排到美术馆再到工作流：可渲染文字让非专业者第一次能把图像生成放进日常交付，而不只是娱乐。[[entities/mollick-ai-32-otters-benchmark]] 的跨模型量化为此提供了基线，imagegen-2 可视为该基准系的最新数据点^[raw/articles/sign-of-the-future-gpt-55-mollick.md:24-36]。

### 5. 外推而非消失：长篇虚构作为结构性瓶颈的信号
RPG 规则书里的失败模式——uncanny 氛围、不兑现的复杂设定、过度华丽的奇喻、全角色同一腔调、"Mara"式命名趋同——在每一代模型上复现。这说明长篇虚构的瓶颈不是规模曲线能顺带解决的，更像长程一致性与风格经济性上的架构级限制。[[entities/jagged-ai-frontier-mollick]] 的原始定义在此获得一个时间维度：参差不仅横截面存在，还随发布周期整体外推——frontier 在移动，但移动是"边界更远"，不是"边界消失"^[raw/articles/sign-of-the-future-gpt-55-mollick.md:48-48]。

### 6. 加速的证据结构：可测量的代际对比
Mollick 判断"capability gains appear to be accelerating"不是靠体感，而是给出两个可复验的证据：跨代同题编码对比（o3 → Kimi K2.6 → GPT-5.5 Pro 用同一句 prompt 生成 3000 BCE–3000 AD 港镇演化的 3D 模拟，只有 GPT-5.5 Pro 真正建模了"城镇随时间演化"而非静态换楼，且耗时从 GPT-5.4 Pro 的 33 分钟降到 20 分钟）；以及三年写作周期的自比较——每几个月一次发布，"不可能变容易"的跳跃幅度逐代增大。单点演示只能证明能力存在，跨代同题对比才能证明速度；这也让本文区别于 [[entities/gpt5-just-does-stuff-mollick]] 那类单代体验报告，成为一份带基线的"信号"记录。

## 实践启示

### 1. AI 研究：4 提示生成论文后必须人工审查核心洞察
AI 可以快速生成方法论正确的论文框架，但假设的原创性和洞察的深度仍需人类判断。将 AI 用于"加速方法论部分"，人类聚焦"核心观点"^[raw/articles/sign-of-the-future-gpt-55-mollick.md:40-40]。

### 2. 选型：三层框架下，优先投资 harness 而非模型
模型能力趋近时，harness 的差异化决定产出质量。投资自定义 harness（工具集成、工作流编排）的 ROI 高于在多个模型间切换^[raw/articles/sign-of-the-future-gpt-55-mollick.md:20-22]。

### 3. 图像生成：GPT-imagegen-2 已达到"可用"标准
如果你的工作流需要 AI 图像（营销素材、教育插图、设计原型），GPT-imagegen-2 的文字渲染和高细节能力使其首次达到"无需大量后处理"的可用标准^[raw/articles/sign-of-the-future-gpt-55-mollick.md:24-36]。

### 4. 长篇创作：不要期待 AI 独立完成
长篇虚构仍是 AI 的弱项。将 AI 定位为"创意催化剂"（生成大纲、角色设定、段落变体）而非"独立作者"，避免产出 uncanny 的内容^[raw/articles/sign-of-the-future-gpt-55-mollick.md:48-48]。

### 5. 用 jagged frontier 框架评估 AI 在你领域的边界
明确哪些子任务 AI 已经超人、哪些仍弱，据此分配人机协作模式——而非一刀切地"用"或"不用"^[raw/articles/sign-of-the-future-gpt-55-mollick.md:50-52]。

## 相关实体
- [[entities/gpt5-just-does-stuff-mollick]]
- [[entities/the-shape-of-the-thing-mollick]]
- [[entities/three-years-gpt3-gemini3-mollick]]
- [[entities/guide-ai-agents-models-apps-harnesses-mollick]]
- [[entities/ai-job-interview-model-evaluation-mollick]]

## 关键引用（保留原文）

- "What AI models are best at is coding, so I gave a coding challenge to AIs ranging from OpenAI's first reasoning model, o3 to GPT-5.5 Pro" — 跨代对比 o3 → Kimi K2.6 → GPT-5.5 Pro
- "GPT-5.4 Pro took 33 minutes to complete the task, GPT-5.5 Pro took 20" — 速度提升 40%
- "I would have been very happy if this paper was the outcome of a 2nd year PhD project. And I just gave it four prompts, without ever touching the text myself" — 4 提示 PhD 论文关键论断
- "GPT-5.5 is clearly not the end of this process, but it is a noteworthy step along the way" — 加速而非收敛

## 上线状态 / 链接

- **原文**：https://www.oneusefulthing.org/p/sign-of-the-future-gpt-55
- **发布**：2026-04-23（One Useful Thing newsletter）
- **数据附件**：[Mollick 的 PhD 论文 PDF](https://drive.google.com/file/d/1ahtmtBYlFkd8QmmyiNVNnq_SoOVb_JxH/view?usp=sharing)
- **D&D 游戏附件**：[101 页 RPG PDF](https://drive.google.com/file/d/10QKnfjJaWHxsTu4fo_dgMU6pAJXxuw3t/view?usp=sharing)
- **对比画廊**：[o3 → GPT-5.5 Pro 编码挑战](https://69e8dfc625a99f19144c86bf--hg-20f7d1a3ce.netlify.app/)

→ [[raw/articles/sign-of-the-future-gpt-55-mollick|原文存档]] ^[raw/articles/sign-of-the-future-gpt-55-mollick.md:10-62]
