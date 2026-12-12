---
title: "The Shape of AI: Jaggedness, Bottlenecks and Salients"
created: 2026-06-10
updated: 2026-12-07
tags: [code, data, fine-tuning, llm, memory, observability, prompt, rl, search, vision, jagged-frontier, bottleneck]
review_value: 7
review_confidence: 7
type: entity
sources:
  - raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# The Shape of AI: Jaggedness, Bottlenecks and Salients

→ [[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients|原文存档]] ^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:10-12]

## 摘要

Ethan Mollick（One Useful Thing）2025 年 12 月的这篇文章把 AI 能力的"形状"从抽象的"参差不齐的边界"（Jagged Frontier）延伸到两个工程概念：**Bottleneck**（瓶颈）— 即使 AI 在大部分子任务上超人，少数短板会卡住整个工作流；**Reverse Salient**（反向突出部）— 历史学家 Thomas Hughes 的术语，指那种"卡住整个系统、解决后能带来跳跃式进步"的关键短板。Mollick 用 Google 的 Nano Banana Pro（图像生成突破直接解锁了 NotebookLM 演示文稿生成）作为近期最典型的 reverse salient 案例。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:12-12, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:36-36, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:42-44]

## 核心要点

### 1. Jagged Frontier 是 AI 的持久特征

Mollick 与合作者 2023 年提出 "Jagged Frontier"（参差不齐的边界）描述 AI 在某些任务超人、某些任务远低于人类直觉预期的能力分布。两年后这个特征依然存在 — AI 既能在医学诊断上超人、又能在金奖数学奥赛上超人，同时在"相对简单的视觉谜题"和"开售货机"上表现糟糕。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:12-12]

**Tomas Pueyo 的乐观预测**认为：随着 frontier 持续扩大，jaggedness 的相对重要性会下降。但 Mollick 反驳：LLM 缺乏对新任务的永久记忆可能是比想象中更难解决的问题，这意味着 AI 与人类工作永远存在"非完全重叠"的区域。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:14-14, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:18-18]

### 2. 即使 AI 几乎完全超人，人类仍需处理边缘情况

Cochrane reviews 的案例研究极有说服力：GPT-4.1 在两天内完成 12 个 Cochrane 综述（相当于 12 个工作年），146,000 篇引用筛选、全文阅读、数据提取、统计分析。**AI 实际在准确性上超过了人类审稿人**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:34-34]

但 AI 无法访问补充文件、无法给作者发邮件索取未公开数据。这只占整个工作 < 1% 的错误率，**但这 1% 让流程无法完全自动化** — 12 个工作年变成 2 天，但必须有懂科研流程的专家处理边缘情况。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:34-34]

**关键工程含义**：瓶颈往往不是 AI 能力不足，而是"流程的最后一英里"无法自动化。设计 agent 系统时应优先识别这些"流程最后 1%"。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:34-34]


### 3. 瓶颈会从智力迁移到制度

药物发现的例子极具代表性：即使 AI 把候选药物发现速度提升 10 倍以上，**约束从智力转移到制度** — 临床试验仍需招募患者、FDA 仍需人工审查，机构以机构速度运转。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:30-30]

**真正的瓶颈可能是工作流中最"非智力"的部分**：合规、机构沟通、物理流程、跨组织协调。AI 加速认知，制度减速执行。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:30-30]


### 4. Reverse Salient：解决一个短板带来跳跃

Thomas Hughes 研究电力系统发展时提出 reverse salient — "阻碍整个系统跃进的单一技术或社会问题"。当 AI 实验室把短板视为 reverse salient 并集中解决时，**整个系统会突然跳跃前进**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:36-36, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:42-42]

Nano Banana Pro 是过去一个月最典型的例子：把"好的图像生成模型"和"能调用搜索的智能体"组合起来，**图像生成的瓶颈解除了，整个可视化表达（演示文稿、文档、视觉沟通）的能力洪水般涌出**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:42-44]

PowerPoint 演示的案例特别说明：之前 Claude、ChatGPT 通过"写代码生成 PowerPoint"实现这一功能，受限于代码表达；现在 NotebookLM 把每张幻灯片作为单张图片生成，**演示能力从受瓶颈限制突然变成不收限制**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:52-58]

### 5. 跳跃式前进不会消除 jaggedness

即使 AI 在分析与演示上超人，**顾问和设计师的工作仍包含很多 AI 不擅长但人类擅长的 jagged frontier 任务**：^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:68-68]

- 收集信息并获得多方 buy-in
- 理解"人们真正需要什么"的潜规则
- 提出独特而深刻的方案，区别于 AI 批量产物

**jagged frontier 是一把双刃剑**：每次跳跃前进会留下更多"人类被需要"的边缘。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:68-68]

### 6. 关注瓶颈，不要关注 benchmark

Mollick 给出的实操建议：**不要看 benchmark，要看瓶颈**。当一个瓶颈被突破，它身后堆积的能力会洪水般涌出。图像生成曾卡住演示、文档、所有视觉沟通 — 现在不再是这样。下一个瓶颈是什么？**记忆？实时学习？在物理世界行动？** 某个 AI 实验室现在正把它们视为 reverse salient 处理。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:70-70]

**预测能力的关键不是跟踪总分，而是识别哪些短板被列为"必须解决"的项目**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:70-72]


## 深度分析

Mollick 通过 Cochrane 案例揭示了一个关键洞察：智力瓶颈往往不是真正的工程瓶颈——那 1% 的边缘情况（无法访问补充文件、无法邮件联系作者获取未公开数据）暴露的是**工作流的制度性接口**而非 AI 能力不足。这意味着 agent 系统设计需要把"跨越制度边界"视为一等公民。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:34-35]

药物发现案例揭示了另一层含义：即使 AI 把候选分子发现速度提升 10 倍，**约束从智力迁移到了制度**。临床试验招募、FDA 审批、机构沟通——这些以机构速度运转的环节不会因为 AI 加速认知而加速。对 AI 落地而言，制度瓶颈比模型能力瓶颈更值得优先投资。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:30-30]

Nano Banana Pro 的案例完美印证了 reverse salient 的工程逻辑：图像生成质量曾卡住整个可视化表达链条（演示文稿、文档、视觉沟通），当 Google 将其视为 reverse salient 投入资源解决后，**NotebookLM 的演示生成能力从受限于代码表达突然变成无限**。这个"卡住—解决—洪水般释放"的模式是识别下一个投资机会的关键框架。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:44-58]

LLM 无法永久记忆新任务这一特性可能是比想象中更难解决的 jagged frontier 根源。Mollick 指出这个弱点解释了为什么 AI 与人类工作永远存在"非完全重叠"的区域。对于系统设计者而言，这意味着**基于上下文的可重用 prompt、skill 和 agent 配置比期待"AI 学会"更有价值**。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:18-18]

jagged frontier 的双刃剑效应：每次 reverse salient 被解决、每轮跳跃前进，都会**在边缘留下更多人类被需要的任务**——收集多方 buy-in、理解潜规则、提出区别于批量 AI 产物的独特方案。这种动态意味着 AI 替代并非线性收敛，而是持续创造新的"人类专属区域"。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:68-68]

### 能力地形图的实证测绘：记忆是最平的维度

Mollick 引用一组科学家对 AI 能力形状的实证测绘：阅读、数学、通识、推理都在快速改善，**但记忆这个维度几乎没有进步**。即使新模型（GPT-5.2 相比 GPT-5）明显更强，jaggedness 的形状依然保留——这说明参差不是暂时的工程瑕疵，而是当前训练范式的结构性产物。结合"LLM 无法永久记忆新任务、且这个问题可能比研究者预期更难解决"的判断，可以推出一个工程结论：任何需要跨会话积累经验的工作流，都不应假设模型侧会很快补齐这一短板，必须在 harness 层用可重用的 prompt、skill 和上下文注入来补偿。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:18-22]

### 瓶颈的第一种形态：模型固有短板的天花板效应

并非所有瓶颈都会被快速解决。Mollick 列举了一类"AI 固执地低于人类"的短板：LLM 视觉系统读医学影像还不够好，无法替代放射科医生；LLM 在应当推动用户时过于顺从，无法替代心理治疗师；幻觉虽然变少但仍然存在，凡是要求 100% 准确率的任务都无法完全交给它。这类瓶颈与制度瓶颈不同——它们直接源于模型行为本身，只有前沿继续扩张才可能消解。工程上的判别方法因此是：先分清短板属于"能力问题"还是"流程问题"，前者交给模型迭代的时间线，后者才是 agent 系统设计当下能着力修复的部分。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:28-28]

### 代码表达的天花板：为什么 PowerPoint 卡了所有实验室一年

PPT 案例值得单独拆解，因为它展示了一种隐蔽的瓶颈形态：**能力本身已经在 frontier 之内，但表达的容器卡住了**。各大实验室都让模型"写代码生成 PowerPoint"——代码是模型最擅长的媒介之一，但幻灯片的观感被代码表达力限制，即便 Claude 与 ChatGPT 反复改进，产出仍然平淡。NotebookLM 的做法是绕开代码路径，把每张幻灯片当作单张图片直接生成——这在图像质量低的年代不可能，Nano Banana Pro 把图像质量推上去之后立刻可行。Mollick 同时提醒这个瓶颈并未彻底解决：图片目前不可编辑（"据说很快会修复"），但从这个案例可以提炼出识别瓶颈的通用线索——当一个流程长期只能通过某个间接媒介（如代码）实现时，间接媒介本身往往就是那个 reverse salient。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:52-56, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:64-64]

### Hughes 的电力系统史：瓶颈如何集中研究资源

Mollick 把数学能力的快速跃升归因于同一机制：一旦某个短板被认定为明显障碍，它就会**集中 AI 公司的研究资源**，如同历史上数学能力一旦成为公认障碍便迅速改善。Thomas Hughes 在研究电力系统发展史时发现，进步常常停滞在单一技术或社会问题上——他把这些卡点命名为 reverse salient。这个历史类比对预测的实际用法是：观察实验室把哪些短板公开列为"必须解决"，比跟踪 benchmark 总分更能预示下一场跳跃；而每一次跳跃之后，"每个 lurch forward 都在边缘留下更多人类被需要的任务"的动态仍会重演，因此对劳动力影响的判断同样应当按瓶颈节奏而非线性外推来做。^[raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:36-36, raw/articles/the-shape-of-ai-jaggedness-bottlenecks-and-salients.md:70-72]

## 实践启示

1. **用 bottleneck 视角规划产品路线**：不要在 AI 已经擅长的能力上加码投资；识别"被卡住的工作流最后一英里"，那是高 ROI 的工程切入点。
2. **用 reverse salient 视角追踪 AI 进展**：监控头部实验室的研究资源分配 — 哪些短板被列为"必须解决"，决定哪些能力会突然跳跃。
3. **设计"专家 + AI 处理边缘情况"的协作模式**：Cochrane 案例的 1% 边缘情况表明，完全自动化是错的；正确模式是 AI 完成 99% + 专家处理 1% 不可自动化的部分。
4. **对永久记忆的局限保持敬畏**：LLM 不能永久记忆新任务这一事实，意味着"教会 AI 你的业务"不会发生 — 应优先设计基于上下文的可重用 prompt、skill 和 agent 配置，而不是期待"AI 学会"。
5. **关注制度性瓶颈而非智力瓶颈**：在企业 AI 落地中，瓶颈通常不在模型能力，而在合规、审批、跨部门流程；agent 系统设计应把"流程协调能力"作为一等公民。

## 关联实体

- [[entities/karpathy-最新访谈从-vibe-coding-到-agentic-engineering]]
- [[entities/ethan-he-cosmos-grok-imagine-latent-space-video-agent-20260606]]
- [[entities/karpathy-vibe-coding-agentic-engineering]]
- [[entities/存之有序治之有矩agent-记忆系统的工程实践与演进]]
- [[entities/两万字详解claude-code源码核心机制]]
- [[entities/scale-robot-reinforcement-learning-with-nvidia-isaac-lab-on-]]
- [[concepts/harness-engineering-framework]]
- [[entities/real-ai-agents-and-real-work]]
