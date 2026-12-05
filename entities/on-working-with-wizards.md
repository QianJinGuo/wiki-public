---
title: "On Working with Wizards: AI 从协作到召唤的范式转变"
description: "Ethan Mollick 提出 AI 使用范式从「co-intelligence」向「wizard」转变：AI 输出惊艳但过程不透明，人类角色从共同塑造者变为接收者，需要新的「巫师素养」。"
created: 2026-06-07
updated: 2026-12-04
type: entity
tags: [ai-literacy, oneusefulthing, ethan-mollick, human-ai-collaboration, agentic-ai, wizard-model]
source: [[raw/articles/on-working-with-wizards]]
sources: [raw/articles/on-working-with-wizards]
confidence: 0.85
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# On Working with Wizards: AI 从协作到召唤的范式转变

> 原文存档：[[raw/articles/on-working-with-wizards|原文存档]]

> **Core insight**: Mollick 观察到 AI 使用范式的根本转变——从"co-intelligence"（与 AI 作为共同工作者，引导、纠正、合作）到"wizard"（召唤 AI 执行任务，输出惊艳但过程不透明）。这不仅是工具能力提升，而是人类与 AI 关系性质的改变。

## 从共同工作者到巫师

在 Mollick 的书《Co-Intelligence》中，他描述了一种人与 AI 合作的方式——把 AI 当作 intern 或 co-worker，纠正其错误、检查其工作、共同开发想法并引导其方向。过去几周他开始相信 co-intelligence 仍然重要，但 AI 的本质开始指向不同方向：从 partners 到 audience，从 collaboration 到 conjuring ^[raw/articles/on-working-with-wizards.md]。

说明这种转变的好例子：Mollick 将自己的书和约 140 篇 One Useful Thing posts 输入 NotebookLM，选择新的 video overview 选项，简单的 prompt 制作关于"AI 世界发生了什么"的视频。几分钟后，他得到了一个相当不错的结果——所有数字都正确，包括 MMLU scores 数据和 AI 在神经外科考试数据上的结果。但 AI 是如何选择这些要点的？他不知道。这个过程典型地展示了新一波 AI 的特点：**对复杂任务的惊人且精密的输出，只需模糊请求，但过程中没有任何人的参与** ^[raw/articles/on-working-with-wizards.md]。

我们正在从塑造过程的共同工作者变为接收输出的 supplicants——从"与 co-intelligence 共同工作"转变为"与 wizard 共同工作"。魔法发生了，但我们并不总是知道如何处理结果。这种模式——令人印象深刻的输出、不透明的过程——在研究任务中变得更加明显 ^[raw/articles/on-working-with-wizards.md]。

## Wizard 的力量：GPT-5 Pro 和 Claude 4.1 Opus

最能体现 wizard 感觉的 AI 模型是 GPT-5 Pro（仅对付费用户开放）。Mollick 给它一个学术 paper，指示"批评这篇论文的方法，找出更好的方法并应用它们"。这不是随便的论文——这是他的 job market paper，花了一年多写成，被领域内最聪明的人仔细阅读后才在 major journal 发表。九分四十秒后，他收到了非常详细的 critique，包括 GPT-5 Pro 似乎运行了自己的实验（用代码验证结果，包括 Monte Carlo 分析和重新解释固定效应）^[raw/articles/on-working-with-wizards.md]。

GPT-5 Pro 发现了以前从未有人注意到的微小错误——涉及两个不同表格中以他未在论文中明确说明的方式关联的两组数字。魔法发生了，但他无法干预，也无法完全确定 AI 系统实际做了什么 ^[raw/articles/on-working-with-wizards.md]。

另一个例子：Claude 4.1 Opus 获得了处理文件的能力（特别擅长 Excel）。Mollick 给了它一个他非常熟悉的 Excel 文件——一个用于分析小型 desk manufacturing 业务财务模型的练习，作为关于如何在不确定性下规划的课程。他给 Claude 的指令是"更新它以适应新业务——一个 cheese shop"，同时保持整体练习的目标。几分钟后，只有一个 prompt，他就得到了一个新的转换后的电子表格，数据完全更新同时传达了关键课程 ^[raw/articles/on-working-with-wizards.md]。

## Wizard 的问题

这些新 AI 系统本质上是 agent——能计划并朝着给定目标自主行动的 AI。当 Mollick 要求 Claude 更改电子表格时，它计划步骤并执行，从读取原始电子表格到编码新电子表格。但它也调整了意外错误（两次在没有要求的情况下修复了电子表格）并多次验证答案。他没有机会选择这些步骤——在新一波由 reinforcement learning 驱动的 agent 中，没人选择步骤，模型学习自己的解决问题的方法 ^[raw/articles/on-working-with-wizards.md]。

不仅无法干预，也无法完全确定 AI 系统实际做了什么。Claude 报告的步骤只是其工作的摘要，GPT-5 Pro 提供的信息更少，NotebookLM 在创建视频时几乎不提供对其过程的任何洞察。即使能看到步骤，也需要是多个领域的专家才能真正理解 AI 在做什么。当然，还有关于准确性的问题：如何在不检查每个事实的情况下判断 AI 是否准确？ ^[raw/articles/on-working-with-wizards.md]。

更棘手的是：每次把工作交给 wizard，我们就失去了发展自己专业知识的机会，失去了建立评估 wizard 工作所需的判断力的机会。这是与 wizard 工作的核心问题：我们正在获得魔法般的东西，但我们也从 magician 变成了 audience，甚至不是 magician 的助手。在 co-intelligence 模型中，我们引导、纠正和合作。越来越多地，我们 prompt、等待和验证……如果我们能的话 ^[raw/articles/on-working-with-wizards.md]。

## 我们如何与巫师相处

Mollick 提出了三个应对策略。首先，发展新的 literacy：学习何时召唤 wizard，何时与 AI 作为 co-intelligence 共同工作，何时根本不使用 AI。AI 远非完美，在它仍然不足的领域，人类往往成功。但对于 AI 有用的越来越多的任务，co-intelligence 通常优于单独使用机器。然而，越来越多次，召唤 wizard 是最好的，只是相信它召唤的东西 ^[raw/articles/on-working-with-wizards.md]。

其次，我们需要成为输出的鉴赏家而不是过程的鉴赏家。我们需要从 AI 提供的输出中进行筛选和选择，但更重要的是，我们需要足够的 AI 使用经验来培养对 AI 成功和失败的直觉。我们必须学会判断什么是对的，什么是错的，什么是值得冒不知道的风险。这对教育提出了难题：当你无法在 AI 不帮助你发展的领域培养 mastery 时，你如何训练某人在自己没有掌握的领域验证工作？ ^[raw/articles/on-working-with-wizards.md]。

最后，拥抱 provisional trust。Wizard 模型意味着更经常地使用"足够好"，不是因为我们降低标准，而是因为完美的验证变得越来越不可能。问题不是"这完全正确吗？"而是"这对這個目的足够有用吗？" ^[raw/articles/on-working-with-wizards.md]。

## 深度分析

### 验证不对称：巫师模式的核心经济学

三个演示共享同一个经济结构：生产成本崩塌，验证成本没有。GPT-5 Pro 用九分四十秒对 Mollick 写了一年多的 job market paper 给出详细批判，自行运行 Monte Carlo 验证结果，还发现了此前从未被人注意的表格数字关联错误 ^[raw/articles/on-working-with-wizards.md:26-28]。但生产端的提速没有传导到验证端，这正是「能力与不透明同步上升」的真实含义：巫师越是能干，越难知道它何时出错，而我们恰恰在最无法验证的任务上最需要这些工具。GPS 与 Netflix 的对比揭示了这种不对称的深层结构：旧的技术魔法失效是可见的（走进死路、看到烂片），巫师的失效是隐形的。当完美验证不可行，唯一理性的落点是 provisional trust——把「这完全正确吗」改写为「这对这个目的足够有用吗」，不是降低标准，而是把验证从全称判断降级为用途判断。 ^[raw/articles/on-working-with-wizards.md:68-70]

### 召唤与协作：两种交互契约

co-intelligence 与 wizard 的分野不在界面层，而在契约结构。协作契约是回合制的：人把 AI 当 intern 或 co-worker，纠正其错误、检查其工作、共同开发想法并引导方向，判断力在每一轮纠错中被持续训练；召唤契约是一次性的：模糊请求进入，精密输出出来，人从塑造过程的共同工作者变为接收输出的 supplicant——从 partners 到 audience、从 collaboration 到 conjuring ^[raw/articles/on-working-with-wizards.md:12-22]。改变的表面是工具强度，实质是判断力介入的时点：协作模式下判断内嵌于过程，巫师模式下判断只能事后作用于结果。因此两种契约培养出不同的能力——前者训练过程直觉，后者只剩输出品味；而品味替代不了过程判断，因为验证的具体依据（公式的口径、引用的取舍）恰恰藏在过程里。把需要迭代引导的任务留给协作、把一次性综合任务交给召唤，「巫师素养」的本质就是为每个任务选对契约。这一主题在其后续写作中继续演化，见 [[entities/co-existence-and-the-end-of-co-intelligence]]。

### RL 原生方法论与专长养成管道的断裂

新一代 agent 由强化学习驱动：「没人选择步骤，模型学习自己解决问题的方法」。过程不透明因此不是缺失的功能，而是结构性不存在之物——Claude 报告的步骤只是对其工作的摘要，巫师以连自己也解释不了的秘密方式工作 ^[raw/articles/on-working-with-wizards.md:52-66]。这动摇了传统专长的学徒制根基：专长靠动手做、被纠错来积累，而每次把工作交给巫师，就失去一次发展专长的机会——失去的恰恰是评估巫师工作所需的那种判断力。由此形成双重锁死：验证能力依附于旧管道养成的手感，下一代却没有管道可用；AI 阻止人发展精通、却要求人验证精通领域的工作，这一教育难题正是管道断裂在制度层面的显影。

### 锯齿边界下的现实校准

同一批实验里也藏着对巫师叙事的克制：cheese shop 电子表格改造出来「看起来非常好」，紧随其后的 pitch deck 却「还不是能直接用的东西」——能力沿锯齿状前沿分布，没有经验就难以预测哪里好哪里差 ^[raw/articles/on-working-with-wizards.md:42-48]。因此「何时召唤」不是查表可得的决定，而是一种需要实践经验的元专长。Mollick 最终回到无法回避的事实：结果确实好——相当于研究生数小时的工作量，几分钟内到手 ^[raw/articles/on-working-with-wizards.md:58-62]。在这样的交换面前，收益的即时性会系统性地压倒风险的远期性，这解释了专长流失风险为何被普遍低估。锯齿前沿的展开分析见 [[entities/jagged-ai-frontier-mollick]]；人机分工的后续讨论见 [[entities/mass-intelligence]]。

## 实践启示

- **发展情境判断力**：学会判断何时召唤 wizard（复杂一次性任务）、何时与 AI 作为 co-intelligence 共同工作（需要迭代引导的任务）、何时根本不使用 AI（AI 仍然不足的领域） 
- **成为输出鉴赏家**：从验证过程转向筛选结果——培养对 AI 成功与失败的直觉，能够判断什么是对的、什么是错的、什么是值得冒不知道的风险 
- **拥抱暂时性信任**：接受"足够好"而非追求完美验证，因为完美的验证变得越来越不可能 
- **建立验证素养**：在无法成为专家的领域学会检查 AI 工作——这要求发展一种新的元技能：知道自己不知道什么，并知道如何验证 
- **设计后精通时代的教育**：解决 AI 阻止人们发展精通技能的问题，同时这些技能对于验证 AI 工作必不可少——如何在不掌握领域的情况下训练验证能力 

## 关键数据/实践启示

- **Wizard 模型的核心特征**：令人印象深刻的输出 + 不透明的过程 + 人类从共同工作者变为 supplicant ^[raw/articles/on-working-with-wizards.md]
- **AI agent 自主规划执行**：Claude 报告的步骤只是摘要，强化学习训练的模型学习自己的解决问题的方法，而非按预设步骤执行 ^[raw/articles/on-working-with-wizards.md]
- **能力与不透明度同步上升**：越强大的 AI 越难验证，这构成了 AI wizard 工作的根本悖论 ^[raw/articles/on-working-with-wizards.md]
- **「巫师素养」三要素**：判断何时召唤（vs co-intelligence vs 不用）、成为输出鉴赏家、拥抱 provisional trust ^[raw/articles/on-working-with-wizards.md]
- **失去 expertise 的风险**：每次把工作交给 wizard，就失去了发展自己判断力和专业知识的机会——这对教育影响深远 ^[raw/articles/on-working-with-wizards.md]

## 相关实体
- [[entities/oneusefulthing-claude-code-what-comes-next]]
- [[entities/openai-gdpval-real-ai-agents-threshold]]
- [[entities/mass-intelligence]]
- [[entities/sign-of-the-future-gpt-55-mollick]]
- [[entities/three-years-gpt3-gemini3-mollick]]

## 相关引用

^[raw/articles/on-working-with-wizards.md]