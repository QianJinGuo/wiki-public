---
title: "Mass Intelligence: AI 普及的拐点"
description: "Ethan Mollick 分析 AI 进入「Mass Intelligence」时代：强大模型成本从 $50/M tokens 降至 $0.14/GPT-5 nano，GPQA 非专家 34% → PhD 74-81%，免费用户也能用顶级模型。"
created: 2026-06-07
updated: 2026-11-28
type: entity
tags: [ai-adoption, llm-economics, oneusefulthing, ethan-mollick, ai-efficiency, mass-intelligence]
source: [[raw/articles/mass-intelligence]]
sources: [raw/articles/mass-intelligence]
confidence: 0.85
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Mass Intelligence: AI 普及的拐点

> **Core insight**: AI 正在经历从"稀缺智能"到"Mass Intelligence"的拐点——顶级模型成本两年内下降 350 倍（$50→$0.14/百万 tokens），GPT-5 的 Auto 路由使免费用户也能访问最强大模型，AI 普及的核心障碍从"获取成本"转向"如何使用"。

## 强大的 AI 正在变得更便宜

直到最近，免费用户只能使用较旧、较小的 AI 模型，最好的模型（如 Reasoners）需要每月 $20-200 的付费订阅。即使付了钱，用户也需要知道选择哪个模型以及如何正确 prompt。据 OpenAI 数据，付费客户中只有不到 7% 定期选择 o3——甚至 power users 都错过了 Reasoners 能做什么 ^[raw/articles/mass-intelligence.md]。

GPT-5 的发布试图同时解决这两个问题。GPT-5 实际上是一个模型路由器（router），自动决定问题应该由较小较快的模型还是更强大的 Reasoner 来解决。发布后几天内，付费客户中使用 Reasoner 的比例从 7% 上升到 24%，免费客户中使用最强大模型的比例从几乎为零上升到 7% ^[raw/articles/mass-intelligence.md]。

成本下降的速度令人震惊：GPT-4 时代处理百万 tokens 成本约 $50，现在使用 GPT-5 nano（比原版 GPT-4 能力更强得多）的成本约 $0.14/百万 tokens。在 GPQA（Graduate-Level Google-Proof Q&A test）上，非专家+互联网 access 正确率 34%，PhD 在自己专业内正确率 74-81%——而成本下降使免费用户也能接触这些能力 ^[raw/articles/mass-intelligence.md]。

这种效率提升不仅是金融的，也是环境的。Google 报告仅过去一年 AI prompt 能效就提升了 33 倍。一个标准 LLM prompt 的边际能耗约 0.0003 kWh，与 Netflix streaming 8-10 秒或 2008 年 Google 搜索相当 ^[raw/articles/mass-intelligence.md]。

## 强大的 AI 正在变得更易用

以前用好 AI 需要掌握 chain-of-thought 等技术来制作 prompt。但 Mollick 最近的系列实验发现，**这些技术现在不再真正有帮助**——强大的 AI 模型在理解你要求什么或甚至弄清楚你想要什么方面越来越擅长 ^[raw/articles/mass-intelligence.md]。

不只是文本模型在变得更容易使用。Google 发布的 Gemini 2.5 Flash Image Generator（代号"nano banana"）不仅表现出色（编辑图像优于创建新图像），而且足够便宜免费用户也能访问，而且与之前的 AI 图像生成器不同，它能很好地遵循 plain language 指令 ^[raw/articles/mass-intelligence.md]。

Mollick 演示了用简单 prompt "dress Neil Armstrong on the left in this tuxedo" 就能在几秒内生成高质量结果——tuxedo 褶皱自然、场景融合逼真，甚至保留了 NASA  lapel pin。这个例子说明 AI 图像编辑的能力和易用性都有了巨大飞跃 ^[raw/articles/mass-intelligence.md]。

## Mass Intelligence 的诡异

当强大的 AI 掌握在十亿人手中时，很多事情会同时发生。AI 被用来写 obituary、创造 scripture、作弊作业、启动新企业，以及成千上万其他意想不到的用途。这种使用以及好处和问题都可能随着 AI 系统变得更强大而倍增 ^[raw/articles/mass-intelligence.md]。

AI 公司似乎"无法吸收这一切"，就像其余我们一样。当十亿人获得先进 AI 的访问权时，我们进入了所谓 Mass Intelligence 时代——每个机构（学校、医院、法院、公司、政府）都是为智能稀缺且昂贵的世界而建的，现在每个行业、每个机构、每个社区都必须弄清楚如何与 Mass Intelligence 共存 ^[raw/articles/mass-intelligence.md]。

核心问题包括：如何在给十亿人使用 AI 的同时管理随之而来的混乱？如何在我们都可以伪造任何东西的时候重建信任？如何在民主化知识获取的同时保留人类专业知识的价值？^[raw/articles/mass-intelligence.md]

## 关键数据/实践启示

- **AI 成本两年下降 350 倍**：从 GPT-4 时代的 $50/M tokens 到 GPT-5 nano 的 $0.14/M tokens，而后者能力更强 ^[raw/articles/mass-intelligence.md]
- **GPT-5 Auto 路由使免费用户也能用顶级模型**：发布后几天内免费用户使用最强模型的比例从 ~0% 升至 7% ^[raw/articles/mass-intelligence.md]
- **GPQA benchmark 显示 AI 已有接近 PhD 水平的专业推理能力**：非专家 34% vs PhD 74-81% ^[raw/articles/mass-intelligence.md]
- **prompt engineering 技术价值大幅下降**：强大模型已能自主理解意图，无需 chain-of-thought 引导 ^[raw/articles/mass-intelligence.md]
- **AI 单次 prompt 能耗仅 0.0003 kWh**：与 8-10 秒 Netflix streaming 或 2008 年 Google 搜索相当 ^[raw/articles/mass-intelligence.md]
- **Google 报告 AI 能效年提升 33 倍**：为免费大规模普及提供了环境可行性 ^[raw/articles/mass-intelligence.md]

## 深度分析

### 1. "大众智能"作为 AI 时代的组织形态
mass-intelligence 概念指向一个新现象：当 AI 能力被大规模分布后，"智能"不再是稀缺资源，组织形态需要从"集中智能决策"转向"分布智能执行"^[raw/articles/mass-intelligence.md]。这与 [[co-existence-paradigm-shift-agentic-ai-mollick-2026]] 中"AI 是自主执行者"的范式呼应。

### 2. 从专家系统到大众系统的转变
传统知识管理依赖专家（人），AI 使知识工作民主化——任何人配备 AI 都可以完成过去需要专家的任务^[raw/articles/mass-intelligence.md]。这不是消除专家，而是重新定义专家价值：从"做"转向"管"和"判"。

### 3. 质量控制的根本挑战
大众智能的核心挑战不是"能否做"而是"做得对不对"——当大量 AI 辅助的生产者同时工作时，质量保证需要新的机制（同行评审 + AI 审核 + 人类抽查）^[raw/articles/mass-intelligence.md]。

### 4. 对教育的影响
如果智能不再稀缺，教育的价值从"传授知识/技能"转向"培养判断力和创造力"^[raw/articles/mass-intelligence.md]。这与 Mollick 关于"管理 AI 是超级能力"的论点一致。

### 5. 大众智能的负面外部性
当所有人都能用 AI 生产"看起来专业"的内容时，信息噪音和信任成本急剧上升。验证比生产更重要的新均衡正在形成^[raw/articles/mass-intelligence.md]。

### 6. 成本坍缩的经济学：普及由算术而非愿景驱动
Mass Intelligence 的到来常被叙述为"民主化"的胜利，但原文给出的机制更冷峻：是单位成本的坍缩使普及成为商业上的必然。GPT-4 时代百万 tokens 约 $50，两年后能力更强的 GPT-5 nano 只需约 $0.14，降幅约 350 倍^[raw/articles/mass-intelligence.md:28-30]。关键变量是边际成本：服务每个新增用户的成本坍缩之后，广告支持等新商业模式才变得可行，免费用户得以运行两年前要花数美元的 prompt——十亿人获得强大 AI，并非出自某种宏大的民主化倡议，而是因为经济学终于允许^[raw/articles/mass-intelligence.md:34-34]。能效曲线同步佐证这一趋势：Google 报告单 prompt 能效一年提升 33 倍，标准 prompt 的边际能耗约 0.0003 kWh^[raw/articles/mass-intelligence.md:32-32]。这意味着"谁用得起 AI"的问题已被成本曲线关闭，剩余问题全部集中到使用质量与制度适应上——[[concepts/ai-cost-optimization-framework]] 所关注的推理成本工程，正是同一趋势在工程侧的投影。

### 7. 验证成为瓶颈：生产成本趋零后的价值链倒挂
当生产端成本坍缩，价值链的瓶颈就从"制造"移到"鉴定"。原文的对照数据最能说明问题：GPQA 上非专家加互联网得 34%，领域内 PhD 得 74-81%^[raw/articles/mass-intelligence.md:30-32]——两者之间约 40 个百分点的差距，恰恰是"验证与判断"的价值区间。当所有人都能生成看起来专业的内容——图像模型几秒产出逼真编辑，即便专家之眼仍能挑出瑕疵，普通用户已经无法区分^[raw/articles/mass-intelligence.md:50-52]——稀缺资源就从生产能力转移到识别能力。这与第 5 节的信任问题互为表里：负面外部性是验证瓶颈的社会表现，验证瓶颈是其经济结构。机构层面的应对不是试图恢复稀缺，而是建立分层的验证基础设施——AI 预筛、同行评审、人类抽查的混合机制，其成本结构必须匹配 AI 生产近乎为零的现实，否则验证环节本身会变成新的成本中心^[raw/articles/mass-intelligence.md:66-68]。

### 8. 分发与生产的倒置：路由器成为新的守门人
原文最容易被忽视的结构性变化是：GPT-5 实际上是一个路由器（router），自动决定问题由较小较快的模型处理，还是交给更强大的 Reasoner^[raw/articles/mass-intelligence.md:22-26]。此前用户需要自己知道从菜单里选 o3 才能得到 Reasoner，结果是付费客户中定期选择 o3 的不足 7%——连 power users 都在错过^[raw/articles/mass-intelligence.md:18-20]。路由器把"选哪个模型"的认知负担从用户转移到系统，几天内付费用户使用 Reasoner 的比例从 7% 升至 24%，免费用户使用最强模型的比例从近零升至 7%^[raw/articles/mass-intelligence.md:26-26]。这在产业组织上含义深远：当分发层（哪个用户、哪个问题、分配多少算力）成为能力抵达用户的必经之路，分发层的设计者就继承了过去模型选择者的守门人角色。路由质量直接决定用户实际获得的能力上限——发布初期路由不稳时，同一个 GPT-5 一人得到聪明答案、另一人得到糟糕答案。评价一个 AI 产品，从此不只是评价其模型，而是评价其分配策略。

### 9. 制度滞后：为稀缺智能设计的机构遭遇已到来的富余
原文最尖锐的判断是一个时间差：学校、医院、法院、公司、政府——每个机构都是为"智能稀缺且昂贵"的世界而建的，而富余已经到来^[raw/articles/mass-intelligence.md:66-66]。制度适应以年计，成本坍缩以月计，这个速度差本身就是 Mass Intelligence 时代的主要风险源。更值得注意的是，接口的同步简化在放大这一落差：chain-of-thought 等 prompt 技巧经实验证实不再真正有帮助，威胁或讨好模型平均上也无济于事，模型已能自行弄清你想要什么^[raw/articles/mass-intelligence.md:38-38]；图像模型则能可靠遵循 plain language 指令^[raw/articles/mass-intelligence.md:40-40]。使用门槛的消失使冲击同时抵达所有机构——课堂、法庭、董事会里大量机会与问题即将同时出现^[raw/articles/mass-intelligence.md:68-68]，没有任何行业能靠"等待技术成熟"获得缓冲期。这与 [[entities/co-existence-paradigm-shift-agentic-ai-mollick-2026]] 的共存范式一致，也与 [[entities/management-as-ai-superpower-mollick]] 互补：当使用不再需要专业训练，管理 AI 的能力就成为个体与机构共同面对的稀缺能力。

## 实践启示

### 1. 组织：投资验证能力而非生产能力
当 AI 使生产成本趋近于零时，验证（质量评估、事实核查、原创性检测）成为瓶颈。将资源从"生产更多"转向"验证更好"^[raw/articles/mass-intelligence.md]。

### 2. 个人：培养判断力而非技能量
在大众智能时代，"什么是对的"比"怎么做"更有价值。投资批判性思维、领域判断力和审美能力^[raw/articles/mass-intelligence.md]。

### 3. 平台：构建 AI 辅助的质量守门机制
内容平台需要 AI 辅助的质量过滤（不是 AI 生成 vs 人类写，而是高质量 vs 低质量），但保留人类对边界情况的最终判断^[raw/articles/mass-intelligence.md]。

### 4. 研究者：量化"大众智能"的生产力和质量影响
追踪 AI 辅助生产者的产出量和质量变化，建立基线数据以评估大众智能的净效应^[raw/articles/mass-intelligence.md]。

### 5. 教育者：重新设计课程聚焦判断力
将课程从"如何做 X"转向"如何判断 X 做得好不好"，培养学生在大众智能环境下的核心竞争力^[raw/articles/mass-intelligence.md]。

## 相关实体
- [[entities/bitter-lesson-garbage-can-mollick]]
- [[entities/oneusefulthing-claude-code-what-comes-next]]
- [[entities/openai-gdpval-real-ai-agents-threshold]]
- [[entities/on-working-with-wizards]]
- [[entities/sign-of-the-future-gpt-55-mollick]]

## 相关引用

→ [[raw/articles/mass-intelligence|原文存档]]
