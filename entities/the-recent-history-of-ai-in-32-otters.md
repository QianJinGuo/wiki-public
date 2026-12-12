---
title: "The recent history of AI in 32 otters"
created: 2026-06-10
updated: 2026-12-12
tags: [ai, diffusion-models, multimodal, llm, open-models, benchmark, image-generation, video-generation]
review_value: 7
review_confidence: 7
type: entity
source: "[[raw/articles/the-recent-history-of-ai-in-32-otters]]"
confidence: 0.9
provenance_state: extracted
author: Ethan Mollick
sources:
  - raw/articles/the-recent-history-of-ai-in-32-otters
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# The Recent History of AI in 32 Otters

## 摘要

Ethan Mollick（沃顿商学院教授）用一个简单而巧妙的基准测试——"otter on a plane using wifi"——追踪了 AI 图像生成从 2021 年到 2025 年的演进历程。这个偶然的测试揭示了 AI 发展的三个关键趋势：多种类型 AI 工具的涌现、能力的快速提升、以及开源/本地模型的追赶速度。从 VQGAN+CLIP 的抽象色块到 Midjourney 的照片级写实，从扩散模型到多模态直接生成，从闭源垄断到本地 GPU 可运行的开源模型，三年间的变化堪称翻天覆地。^[raw/articles/the-recent-history-of-ai-in-32-otters.md:18-98]

## 核心要点

### 三种图像生成技术路线

| 技术路线 | 代表产品 | 工作原理 | 优势 | 局限 |
|----------|----------|----------|------|------|
| **扩散模型** | Midjourney, Flux, Imagen | 从随机噪声逐步去噪，同时变换整张图像 | 风格多样，照片级写实 | 结果随机，需多次尝试 |
| **多模态直接生成** | GPT-4o 图像生成, Gemini | LLM 逐像素/逐 patch 生成，如同逐词生成文本 | 精确控制，可迭代修改 | 目前无开源版本 |
| **代码生成图像** | LLM + TikZ | AI 用数学代码描述图像，无视觉反馈 | 测试空间推理能力 | 生成质量较低 |

### 扩散模型的演进时间线（Midjourney "otter on a plane using wifi"）

- **2022 年初**：融化般的色块，无法辨认
- **2022 年末**：可辨认的水獭，但手指过多、键盘怪异
- **2023 年**：照片级写实的水獭，但键盘和机窗仍有问题
- **2024 年**：光照和构图显著改善
- **2025 年**：优秀的照片级写实效果

### 多模态生成的范式转变

2025 年 OpenAI 和 Google 推出的多模态图像生成是根本性的技术转变：LLM 不再调用外部扩散模型，而是直接以「逐 patch 添加颜色」的方式生成图像——就像逐词生成文本一样。这给了 AI 对图像的深度控制能力。^[raw/articles/the-recent-history-of-ai-in-32-otters.md:50-52]

关键能力差异：
- 扩散模型：「otter on a plane」→ 随机生成，可能是河獭或海獭
- 多模态生成：「make it a sea otter, give it a mohawk, use a Razer gaming laptop」→ 精确执行修改

### TikZ 代码绘图：测试空间推理

TikZ 是学术论文中用于绘制科学图表的数学语言（德语缩写，意为「TikZ 不是绘图程序」）。用 TikZ 画图几乎没有训练数据可供参考，AI 必须从零推理空间关系。^[raw/articles/the-recent-history-of-ai-in-32-otters.md:64-66]


- **GPT-4（2023）**：画出了一只粉色独角兽，被「Sparks of AGI」论文视为 AGI 萌芽的证据
- **Gemini 2.5 Pro（2025）**：画出了相当不错的水獭（虽然把「on a plane」理解成了坐在机翼上）
- **DeepSeek r1（2025）**：开源模型，质量接近但略逊于闭源模型

这些绘图本身不重要，重要的是模型在没有视觉反馈的情况下推理空间关系——这是从「模式匹配」走向「真正理解」的证据。^[raw/articles/the-recent-history-of-ai-in-32-otters.md:74-82]

### 视频生成的加速

- **2024 年 7 月**（Runway Gen-3 alpha）：粗糙、不连贯
- **2025 年**（Google Veo 3）：逼真视频 + AI 生成音效，不到一年的飞跃
- **本地开源**（腾讯 HunyuanVideo）：质量落后但可在家庭 GPU 上运行

## 深度分析

### The otter benchmark: what a fixed prompt measures better than a leaderboard

The methodological core of Mollick's exercise is longitudinal: the identical prompt "otter on a plane using wifi" is re-run against successive generations of models, so every difference in the comparison comes from the models rather than from prompt engineering. Quantitative image benchmarks cannot offer this: FID or CLIPScore score output distributions against a reference set, while a reader of Mollick's timeline scores what a user actually experiences — does the picture look right?^[raw/articles/the-recent-history-of-ai-in-32-otters.md:24-30] The prompt is also quietly difficult: it demands animal anatomy (the classic early-diffusion failure), a legible interior scene, an electronic device, and coherent lighting and perspective in one frame.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:30-32]

Two disclosure choices make the comparison trustworthy rather than anecdotal. Mollick states a fixed selection rule — the best of the first four images — instead of cherry-picking from an unbounded retry pool, and he lets failures stand in the record (the melted fur of early 2022, the wrong keyboards of 2023) instead of quietly replacing them.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:30-46] The lesson generalizes: a team tracking model progress is better served by a small private test set of fixed prompts with human-judgeable pass criteria than by public leaderboards, which can be gamed once known.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:20-24]

### Three paradigms of generation: sculpting noise, writing pixels, drawing blindfolded

The article's real technical contribution is a clean separation of three generative paradigms usually conflated as "AI images." Diffusion starts from random noise and refines the entire image simultaneously; Mollick's sculpture-from-marble metaphor captures the inversion — the model answers "what should this noise become?" rather than the autoregressive "what comes next?"^[raw/articles/the-recent-history-of-ai-in-32-otters.md:28-30] Its strength is stylistic breadth: art-historical styles, pastiche of living artists (the copyright controversy the article explicitly flags), and shareable creator-trained style codes.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:34-38] Its weakness is variance: even with Imagen 4-class models, a good output still involves luck and trial-and-error.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:46-46]

Multimodal generation collapses the paradigm boundary. Instead of an LLM delegating to a diffusion backend, the LLM emits image patches the way it emits words, which converts image-making from a stochastic lottery into an instruction-following task: the nested "otter generating an otter" composition succeeds on the very first attempt, and follow-up edits ("make it a sea otter, give it a mohawk, use a Razer gaming laptop") execute precisely.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:50-56] The pragmatic split Mollick lands on — diffusion for visual impact when retries are affordable, multimodal when a specific picture is required — works as a decision rule, and the absence of open-weights multimodal generators (which he expects to change soon) marks the one paradigm not yet commoditized.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:60-60]

The third paradigm, code-drawn images, is the deepest probe because it removes every shortcut. TikZ gives the model no visual feedback and almost no training data — the name is a recursive German disclaimer meaning "TikZ is not a drawing program" — so the drawing must be reasoned out rather than retrieved, hence Mollick's use of it as the test of whether AI understands what it creates.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:64-66]

### The open-weights catch-up curve and what it does to control

Across all three paradigms the article measures one pattern from different angles: open-weights systems trail the frontier by months, not years. Flux running on Mollick's home GPU produces an image "remarkably close" to closed models; DeepSeek r1's TikZ otter is slightly weaker than Gemini's but visibly in the same class; Tencent's HunyuanVideo is "hideous" next to Veo 3, yet it runs on consumer hardware rather than in a data center.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:42-90] The remaining gap — open multimodal generation — is the one Mollick predicts will close soonest; the gap table above is a snapshot of a curve whose slope, not position, is the real finding.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:60-78]

Mollick's conclusion follows from pairing the two closing trends: if capability keeps improving rapidly while diffusing into models anyone can download, then image and video generation will become simultaneously good enough to fool most people and very hard to regulate or control.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:94-96] The policy implication is uncomfortable: controls aimed at the model layer — API gating, access restrictions, compute thresholds — decay on the timescale of the catch-up curve itself, so mitigation has to migrate to the artifact layer: provenance standards, content credentials, and verification tooling for an authenticity-hostile world.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:96-96]

### From "spark" to routine: recalibrating the evidence bar for understanding

The TikZ section doubles as a dialogue with the 2023 "Sparks of AGI" paper, which treated GPT-4's pink unicorn as evidence of a creative spark. Mollick re-runs the same class of test with 2025 models: Gemini 2.5 Pro draws a competent otter (taking "on a plane" literally, perched on the wing), and open-weights DeepSeek r1 produces a recognizable one a few months behind.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:66-78] The implicit method matters more than any single image: take a feat that once certified frontier understanding and check whether it has decayed into an ordinary capability. If a wobbly unicorn was a spark, a competent otter is evidence that the bar — not the models — has moved.

Mollick is careful about what the test shows: the drawings are not the point; what matters is that models reason about spatial relationships from scratch, which is why the "Sparks" authors read such outputs as something closer to understanding than to pattern-matching.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:74-82] The tempo claim frames the rest: abstract masses of fur (early 2022 Midjourney) to photorealistic video with synthetic sound (Veo 3, 2025) took under three years — a compression rate that makes both the authenticity-threshold and open-weights diffusion arguments credible predictions rather than speculation.^[raw/articles/the-recent-history-of-ai-in-32-otters.md:96-98]

## 实践启示

1. **不要押注单一技术路线**：扩散模型、多模态生成、代码绘图各有优势。在实际应用中应根据需求选择——需要风格多样性用扩散模型，需要精确控制用多模态生成，需要可复现的结构化输出用代码生成。
2. **开源模型是真实的替代选项**：对于图像生成等任务，本地运行的 Flux 已接近 Midjourney 水平。在成本敏感或隐私要求高的场景，开源模型值得认真评估。
3. **「水獭基准」思维**：在评估 AI 工具时，建立自己的固定测试集比依赖排行榜更有价值。选择 3-5 个有代表性的任务，定期用同一提示测试，追踪真实进步。
4. **为「无法分辨真假」的世界做准备**：内容认证（C2PA 等）、来源验证、媒体素养教育将成为基础设施级需求。
5. **视频生成是下一个爆发点**：从 2024 到 2025 的进步幅度远超预期。如果这一速度持续，2026 年的 AI 视频可能达到电影级质量。

## 相关实体

- [[entities/karpathy-vibe-coding-agentic-engineering|Karpathy: Vibe Coding to Agentic Engineering]]
- [[entities/ethan-he-cosmos-grok-imagine-latent-space-video-agent-20260606]]
- [[entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering]]
- [[entities/olmo-hybrid-and-future-llm-architectures|OLMo Hybrid LLM Architectures]]
- [[concepts/harness-engineering-framework|Harness Engineering Framework]]

→ [[raw/articles/the-recent-history-of-ai-in-32-otters|原文存档]]
