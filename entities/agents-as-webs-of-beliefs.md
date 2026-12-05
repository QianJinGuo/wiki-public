---
title: "Agents as Webs of Beliefs"
created: 2026-08-01
updated: 2026-12-05
type: entity
tags: ['raw', 'article']
sources: [raw/articles/agents-as-webs-of-beliefs]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

> -> [[raw/articles/agents-as-webs-of-beliefs.md|原文存档]]

## 摘要

这是一篇 2026-06-27 发布于 LessWrong 的智能体理论基础文章，提出"信念网（belief webs）"的非形式化框架，综合 active inference、agent foundations 与机器学习三方面思想，试图把信念、目标与行动统一为同一现象的三个侧面。核心前提是：智能体的信念只在局部与邻近信念一致，不必然全局一致——这挑战了用单一概率分布描述智能体的框架（因果图、Solomonoff 归纳、active inference），因此作者借用能处理全局不一致的 Probabilistic Dependency Graphs 与 Garrabrant 归纳（超边/traders 被视为"概念"形式化的雏形），并主张需要支持层级概念形成的扩展。文章进一步提出行动的自预测模型：行动是"因外部执行器介入而自我实现的信念"的子集，由此解释自我/身份作为承诺机制、拖延与自我破坏等内部冲突；目标方面，作者批评 active inference"把目标固定为高置信度信念"的做法会在信念网中传播虚假，转而提出驱力（drives，向上拉目标的力）与锚（anchors，经验证据的固定力）平衡的均衡模型，并引用 Davidad 的"幂零偏好"（任意小幅度驱力的极限情形）。文末列出四个开放问题（最优均衡可达性、EDT/FDT 涌现性质、自引用的精细化、高层概念命题的真值定义）。^[raw/articles/agents-as-webs-of-beliefs.md]

## 关键要点

- 信念网核心前提：信念局部一致而非全局一致，单一概率分布框架（因果图、Solomonoff 归纳、active inference）无法处理这种全局不一致
- 两个可处理不一致的框架：Richardson 的 Probabilistic Dependency Graphs（经验不一致）与 Garrabrant 归纳（逻辑不一致）；超边/traders 对应"概念"的形式化雏形，但两层结构过于人工——深度学习的成功暗示需要层级概念形成
- 行动的自预测模型：行动是（预期）因外部执行器而自我实现的信念子集，与 active inference"行动即预测"相关，但 Garrabrant 归纳能处理自引用悖论，可稳定相信"如果我相信 X 则 X 会成真"
- 自预测模型解释心理现象： believing an action is good 与 actually taking it 之间的鸿沟需要"我是行动者"的身份信念；身份是承诺机制（如戒酒者身份），身份形成不能用贝叶斯更新描述，因为它是在多个自我实现信念间做选择
- 目标即驱力而非固定信念：目标不应固定为人工高置信度，而是被驱力向上拉、被经验证据锚定的信念；完全理性智能体定义为驱力幅度趋于零的极限（Davidad 的 nilpotent preferences）
- 长期愿景：智能体作为涌现现象——所有智能体同属一个巨大未均衡信念网，"agent"是内部更新信任度远高于外部的稠密连通区域

## 深度分析

### 信念网的根基：局部一致对全局一致

文章最根本的举动是把理性模型的默认假设翻转过来：智能体的信念只与邻近信念局部一致，而不必然全局一致，这使得用单一概率分布描述智能体的经典框架——因果图、Solomonoff 归纳、active inference——在原理层面失效^[raw/articles/agents-as-webs-of-beliefs.md:30-32]。作者给出的替代是两个能容纳全局不一致的框架：Richardson 的 Probabilistic Dependency Graphs 处理经验不一致，Garrabrant 归纳处理逻辑不一致，并把 PDG 的超边与 Garrabrant 的 traders 视为"概念"形式化的雏形——例如"猫"超边会在你看到猫的前半身时对接下来出现的感知做预测^[raw/articles/agents-as-webs-of-beliefs.md:32-34]。但两层结构过于人工：超边不能连接超边、traders 不能交易 traders，而 deep learning 的成功暗示层级概念形成才是关键，因此"信念网"目前只是指向"能同时处理内部不一致与层级概念形成"的框架的模糊指针，而真正的硬问题是：当高层概念本身没有二值真值时，用高层概念表述的命题何谓为真^[raw/articles/agents-as-webs-of-beliefs.md:36-38]。

### 自预测行动模型：把行动还原为信念

第二部分借 Abram Demski 的 FixDT 思路完成信念与行动的统一：智能体的某些信念会直接改变世界（决策论思想实验中的 predictor 靠模拟对方信念做决策），于是行动可定义为"（预期）因外部执行器介入而自我实现的信念"的子集——神经系统看到"我要移动手臂"这个信念后真的移动手臂^[raw/articles/agents-as-webs-of-beliefs.md:40-44]。与 active inference"行动即预测"的关键差别在于：只有 Garrabrant 归纳能处理自引用悖论，因此可以稳定相信"如果我相信 X 则 X 会成真"而不崩溃——这为哪些预测算行动给出了认识论判据，甚至把"设定意图"与"真正行动"连成连续谱^[raw/articles/agents-as-webs-of-beliefs.md:46]。这个模型顺带解释了 argmax 模型解释不了的心理学现象：believing an action is good 与 actually taking it 之间的鸿沟需要"我是行动者"的身份信念来弥合，身份因此是承诺机制（戒酒者以 sobriety 身份对抗复饮是作者的标准例子），而身份形成不能被贝叶斯更新描述——它是在多个自我实现信念之间做选择^[raw/articles/agents-as-webs-of-beliefs.md:48-50,121]。脚注还给出对称判据：合作性执行器让自我实现信念稳定，非合作性执行器让它在反思下不稳定，"公平决策问题"或许可以由此重建^[raw/articles/agents-as-webs-of-beliefs.md:118]。

### 驱力-锚均衡：目标作为被拉动的信念

第三部分批评两条既有路线：FixDT 把效用函数与信念分开、搜索全部不动点后取最高效用者，这重新引入了 argmax（5-and-10 问题随之回来），且任何行动都要求识别全局均衡^[raw/articles/agents-as-webs-of-beliefs.md:54]；active inference 把目标固定为人为高置信度的信念，作者的赛跑 toy model 显示这样得到的行动概率只是先验的任意产物（0.75 而非 1），而把目标信念顶得过高时没有任何行动能维持一致性，虚假会向整个信念网传播^[raw/articles/agents-as-webs-of-beliefs.md:60-74]。替代方案是完全不固定目标：驱力（drives）向上拉动目标信念，锚（anchors）用经验证据固定经验信念，信念网在两种力的平衡处均衡——P(train) 不被证据锚定（任何值都自我实现），所以拉高 P(win) 会顺势把它拉向 1^[raw/articles/agents-as-webs-of-beliefs.md:76-78]。完全理性智能体被定义为驱力幅度趋于零的极限（Davidad 的 nilpotent preferences：偏好分布与信念分布的距离收敛到 0，甚至可以把偏好看作向量场）^[raw/articles/agents-as-webs-of-beliefs.md:80-82]。驱力对应进化硬编码的欲望，只通过信念网传播影响高层目标，"目标"与"纯信念"的区别因此是程度问题而非范畴问题^[raw/articles/agents-as-webs-of-beliefs.md:84]。

### 开放问题与涌现愿景：智能体作为信念网的稠密区域

文末承认这幅图景优雅但远不严格，并列出四个概念性开放问题：信念网能否到达最优均衡（默认可能困在局部均衡，作者的初步猜想是让网在不受既有信念干扰的情况下探索假设的意涵）；信念网隐式实现的是 EDT，能否涌现 FDT/UDT 式性质取两者之长；自引用是否需要更高阶信念——作者感觉这相当 Lobian，可能需要 Lobian cooperation 兜底；以及高层概念命题的真值定义^[raw/articles/agents-as-webs-of-beliefs.md:92-95]。长期愿景是把智能体变成涌现现象：所有智能体同属一个巨大的、高度未均衡的信念网，"agent"只是其中内部更新信任度远高于外部更新的稠密连通区域——这为单智能体与多智能体智能的 scale-free 统一留出可能^[raw/articles/agents-as-webs-of-beliefs.md:97]。

## 实践启示

1. 设计 agent 的目标机制时不要把目标硬编码为高置信度信念——toy model 显示这只是先验的任意产物，顶得过高压还会把虚假传播进整个信念网；更稳的形状是驱力（向上拉的力）+ 锚（经验证据）的均衡，目标作为可被拉动的信念存在^[raw/articles/agents-as-webs-of-beliefs.md:74-76]。
2. 评估 agent 的"一致性"时用局部一致性而非全局一致性标准：信念局部一致、全局矛盾在这套框架下是常态而非 bug，用单一概率分布要求 agent 会把框架的原理性局限误判为系统故障^[raw/articles/agents-as-webs-of-beliefs.md:30-32]。
3. 系统提示词里的稳定角色/身份是承诺机制：自预测模型下行为由"我是谁"的信念驱动，给 agent 一个连贯身份能降低行为漂移，其作用方式不是贝叶斯更新而是在多个自我实现信念间做选择^[raw/articles/agents-as-webs-of-beliefs.md:48-50]。
4. 把 agent 的自我预测与实际执行分开测：行动被定义为自我实现的信念子集，"agent 声称会做 X"本身就在改变对话状态，混淆两者会让评估读数失真^[raw/articles/agents-as-webs-of-beliefs.md:44-46]。
5. agent foundations 的空白点很明确：能同时容纳全局不一致与层级概念形成的框架尚不存在，超边/traders 只是概念的雏形——基础研究应优先攻"高层概念命题的真值"这个卡住整个框架的定义问题^[raw/articles/agents-as-webs-of-beliefs.md:36-38,92-95]。
6. 本文对 active inference 固定目标式目标的批判，值得用来重审具身智能里 active inference 控制器的应用（如 [[entities/embodied-intelligence-sim-to-real-active-inference-behavior-tree-intrinsic-motivation-chenzhiyan-2026-06-17]]）：目标信念顶得过高压会把虚假传进整个网，预测式行动控制则需区分能否处理自引用^[raw/articles/agents-as-webs-of-beliefs.md:56-58,74]。

## 来源

- 原文: [[raw/articles/agents-as-webs-of-beliefs.md|Agents as Webs of Beliefs]]
