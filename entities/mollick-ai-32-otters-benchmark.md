---
title: "Mollick AI 进展的 32 只水獭基准"
description: "Ethan Mollick 用「水獭坐飞机用 WiFi」这一 viral prompt 作为意外基准，4 年视觉对比跟踪 AI 在图像生成、视频生成、LLM、本地/开源模型上的整体跃迁。"
created: 2026-06-07
updated: 2026-11-30
type: entity
tags: [ai, mollick, one-useful-thing, diffusion-models, multimodal, llm, open-models, benchmark, video-generation]
source: "[[raw/articles/the-recent-history-of-ai-in-32-otters|原文存档]]"
confidence: 0.85
review_value: 7
review_confidence: 7
review_recommendation: worth-reading
review_stars: 4
provenance_state: extracted
related:
  - entities/oneusefulthing-claude-code-what-comes-next
  - entities/gpt5-just-does-stuff-mollick
  - entities/jagged-ai-frontier-mollick
  - entities/mass-intelligence
sources: [raw/articles/the-recent-history-of-ai-in-32-otters]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Mollick AI 进展的 32 只水獭基准

> **Background**：本文基于 Ethan Mollick 在 One Useful Thing 发表的「The recent history of AI in 32 otters」一文，整理其「水獭坐飞机用 WiFi」4 年视觉对比方法论以及对 AI 进展的三条总体观察。

## 三个核心观察

### 1. 多模态工具类型爆发

AI 不再是单一「聊天机器人」概念，而是分化为四类：图像生成、视频生成、LLM 文本/代码、本地/开源模型。这四类各有不同的能力曲线和局限。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 2. 改进速度惊人

2021 年的 VQGAN+CLIP 产出「融化毛皮」，2022 年底出现可识别水獭（手指畸变 + 键盘错位），2023 年光影真实化，2024 年镜头/光线更自然，2025 年达到优秀写实主义。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 3. 本地与开源模型已具备实用能力

2025 年开源/本地模型（如 Llama、SDXL、Flux 衍生）已能在多数任务上与闭源顶级模型竞争，标志本地化 AI 实用化。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

## 水獭基准（Otter Benchmark）方法论

- 简单性：「otter on a plane using wifi」一句话即覆盖：物体识别 + 场景组合 + 物理合理 + 文本渲染能力。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]
- 可重复：Midjourney 公开 top of week，任何人都能验证历史快照。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]
- 跨模态：同一 prompt 可在图像、视频、LLM 文本上重复使用。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]
- 长期跟踪：从 2021 到 2025 共 4 年数据点，可视化 AI 整体跃迁。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

## 与其他 Mollick 作品的关系

> [!note]
> 以下关联实体（`oneusefulthing-claude-code-what-comes-next`、`gpt5-just-does-stuff-mollick`、`jagged-ai-frontier-mollick`、`mass-intelligence`）经验证尚不存在于本 wiki 中，链接为占位符，待后续创建。

- `[[entities/oneusefulthing-claude-code-what-comes-next]]` — Mollick 早期对 Claude Code 实战评估（实体待建）
- `[[entities/gpt5-just-does-stuff-mollick]]` — Mollick 对 GPT-5 自主性的判断（实体待建）
- `[[entities/jagged-ai-frontier-mollick]]` — Mollick 锯齿前沿理论（实体待建）
- `[[entities/mass-intelligence]]` — 群体智能边界（实体待建）


## 相关实体

- [[entities/fusedash-generative-analytics-platform|fusedash -  generative analytics platform | ai dashboard sof]]
→ [[raw/articles/the-recent-history-of-ai-in-32-otters|原文存档]] ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

## 深度分析

### 1. 两种图像生成范式：雕刻式扩散与自回归多模态

Mollick 把图像生成切成两代技术。以 Midjourney 为代表的扩散模型与 ChatGPT 这类 LLM「从根本上不同」：LLM 一次向前生成一个词，扩散模型则从随机噪声出发，经过数十个步骤同时精炼整张图像——他的比喻是从大理石块逐步雕刻成雕像，而非逐句写故事；它回答的不是「接下来是什么」，而是「这块噪声应该变成什么」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:28]。

第二代是 OpenAI 与 Google 近期推出的多模态图像生成：LLM 不再把扩散模型当外部黑盒调用，而是像逐词写文本那样逐块添加颜色，直接端到端地生成图像，从而获得对画面的「深层控制」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:50-52]。范式差异落到实用层面有一个具体注脚：扩散模型输出随机性强，出一张合格图往往需要多轮尝试，即便是更新的 Imagen 4 也仍靠运气与反复试错 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:46]；多模态生成则能在首次尝试中执行「改成海獭、加莫西干发型、换雷蛇游戏本」这类精确修改 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:56]。Mollick 的用法也随之分化：追求视觉冲击、愿意花时间筛选随机结果时用 Midjourney，要一张确定的图时必选多模态生成器；他同时指出彼时还没有开源权重的多模态图像生成器，但预计很快会出现 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:60]。这与「锯齿前沿」的判断互为印证：各模态在不同时点各自跳跃，工具选择必须按任务而非按「最强模型」来做（参见 [[entities/jagged-ai-frontier-mollick]]）。

### 2. 开源权重的「数月之差」：追赶速度才是最大变量

Mollick 强调的第二个事实常被忽略：开源不是「永远落后一个身位」，而是以月为单位贴着前沿走。他用自己 PC 的显卡跑 Flux 生成了一张高质量水獭图，质量「与最好的闭源模型相当接近」——这不是数据中心的服务，而是一台家用电脑的产出 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:42]。视频侧同样如此：腾讯 HunyuanVideo 用同一水獭 prompt 生成的结果「丑得吓人」，但它是在家用电脑而非大型数据中心上跑出来的 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:90]。连最依赖从头推理的 TikZ 盲画测试里，开源侧最强的 DeepSeek r1 也只是「比 Gemini 等闭源模型差一点」，Mollick 预期它会继续改进，并总结开源权重模型整体「通常只落后前沿几个月」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:78]。

把这条线与能力曲线叠在一起看，问题就不是「开源什么时候赶上」，而是「赶上之后意味着什么」：高质量生成能力会以极低的边际成本扩散到任何有显卡的人手里。Mollick 在结尾把两个趋势并置——从图像、视频到 LLM 代码生成仍在快速进步；开源权重模型虽非普遍达到闭源水准，但往往只落后最先进水平数月 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:94]。对企业侧的含义与 [[concepts/local-vs-cloud-agent-deployment-strategy]] 一致：隐私敏感、成本可控的工作流已可把开源本地模型当作正式选项（另见 [[concepts/open-source-ai-ecosystem]]）。

### 3. 盲画测试：TikZ 水獭作为「真理解」的探针

水獭基准最锋利的变体是「用代码画图」。Mollick 的设计意图很明确：切断视觉反馈、切断预训练图像模式，逼 AI 仅凭代码指令作画——「像让人蒙着眼、只靠数学指令作画」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:64]。TikZ 之所以是理想探针，是因为这个语言本身极不适合绘图（名字的递归展开就是「TikZ ist kein Zeichenprogramm」——「TikZ 不是绘图程序」），训练数据极少，模型无法靠「记住」训练语料来作弊，只能自己造。正因如此，当年那篇影响巨大的论文才会把 GPT-4 用 TikZ 画出的独角兽视为 LLM 可能拥有 AGI「火花」的证据 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:66]。

对照实验给出了纵向刻度：旧版 GPT-4 画「水獭上飞机用 WiFi」时「运气差了些」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:70]；到了 Gemini 2.5 Pro，画出的水獭已经成形——尽管模型把「on a plane」理解成字面义，让水獭坐在了机翼上，但若独角兽已算「火花」，这无疑是更大的跃进 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:74]。Mollick 的关键论断在图像之外：这些图本身并不重要，重要的是「模型在从头推理空间关系」——这正是「火花」论文作者认为系统不只是模式匹配、而是在发展出接近真实理解的东西的理由 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:82]。这个方法论对评测设计的启发与 [[concepts/agent-evaluation-benchmark-frameworks]] 中「用低覆盖任务区分记忆与推理」的思路相通：要测真实能力，就设计训练数据覆盖不到的任务。

### 4. 三年之内：能力跃迁 × 普及速度 = 治理难题

水獭序列最直观的部分是时间压缩。2024 年 7 月最好的视频生成器 Runway Gen-3 alpha 生成的同题画面尚且粗糙 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:86]；不到一年，Google Veo 3 用同一句 prompt 产出了写实视频，连音效都是 100% AI 生成 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:88]。Mollick 请读者回看 2022 年 Midjourney 那张首图：从文本 prompt 生成抽象的毛团，到生成带音效的写实视频，间隔不到三年 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:98]。

真正的治理难题来自两个趋势的乘积而非单项能力：生成质量好到足以骗过大多数人，同时这些能力经由开源模型广泛可得、「极难监管或控制」 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:96]。Mollick 由此给出判断：必须为一个「无法分辨真实与 AI 生成图像、视频」的世界做准备，影响从娱乐内容一直延伸到对在线信息的信任 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md:96]。这也解释了他为何在方法论上坚持「简单、可重复、跨模态」——水獭基准的价值不在测得多深，而在让任何人在四年尺度上亲眼验证跃迁速度，把「AI 进展快」从抽象判断变成可复核的经验事实。这条长周期纵向对比路线，与 [[entities/three-years-gpt3-gemini3-mollick]] 的三年跨代对比构成互补证据（内容生成的整体脉络另见 [[concepts/media-generation]]）。

## 实践启示

### 1. 建立简单、可重复的基准来持续跟踪 AI 能力

「水獭坐飞机用 WiFi」这个看似随意的 prompt，验证了简单性是长期跟踪 AI 进展的关键。一个好基准应该满足：简单描述、可跨模态重复、有历史数据点可对比。建议个人或团队建立类似的生活化基准，定期重新测试以直观感受 AI 能力的跃迁。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 2. 关注开源模型进展，考虑本地部署的可行性

Flux 在家用 PC 上生成接近顶级闭源模型质量的图像，标志本地 AI 实用化已成熟。对于有数据隐私要求或需要控制成本的使用场景，开源模型的本地部署是可行选择。建议评估工作流中哪些环节可切换到开源本地模型。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 3. 为「AI 生成内容无法辨识」做好准备

Mollick 预测我们正走向「无法辨认真实与 AI 生成图像和视频」的世界，这对社会信任、媒体、娱乐产业有深远影响。建议现在开始：建立组织内的内容真实性协议、关注图像/视频鉴定技术、重新评估依赖视觉内容的相关业务流程。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 4. 根据任务目标选择正确的多模态工具

Mollick 明确区分了两类工具的使用场景：Midjourney 等扩散模型适合追求视觉冲击、愿意多轮随机尝试的场景；多模态生成器（如 Gemini、OpenAI 的新模型）适合需要精确控制、确定性输出的场景。理解工具特性才能用对场景。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]

### 5. 用「无先验知识的任务」测试 AI 真实理解能力

TikZ 绘图测试之所以有意义，是因为该领域训练数据极少，AI 无法依赖记忆必须真正推理。对于需要评估 AI 是否具有真实理解的场景，可以设计类似「低训练数据覆盖」的任务——让 AI 在没有模式可匹配的情况下解决问题，以区分真实推理与训练数据重组。 ^[raw/articles/the-recent-history-of-ai-in-32-otters.md]
