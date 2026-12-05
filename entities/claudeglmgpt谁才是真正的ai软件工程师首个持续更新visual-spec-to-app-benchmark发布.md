---
title: "Claude、GLM、GPT谁才是真正的AI软件工程师？首个持续更新Visual Spec-to-App Benchmark发布"
type: entity
created: 2026-07-06
updated: 2026-12-03
tags: [wechat, ai, coding-agent, benchmark, software-engineering, web-development, llm-evaluation]
rating: v6c4
sources:
  - raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布
confidence: 0.7
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Claude、GLM、GPT谁才是真正的AI软件工程师？首个持续更新Visual Spec-to-App Benchmark发布

> VISTA（VIsual Spec-To-App Benchmark）是由 University of Arizona、Zoom 与 Stony Brook University 联合推出的首个面向 Visual Spec-to-Web-App 的端到端 Benchmark。它不再要求 Agent 修复已有代码，而是要求 Agent 根据产品需求、网页设计稿和 Figma 信息，从零构建完整、可运行的多页面 Web 应用，标志着 Coding Agent 评估从"代码评测"到"产品评测"的范式转变。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

## 摘要

Coding Agent 已经从"修复代码"进化到"开发产品"，但现有 Benchmark（如 SWE-bench）仍专注于 GitHub Issue 修复。VISTA 填补了这一空白：它要求 Agent 根据产品需求（PRD）、Figma 设计稿和网页截图，从零构建可运行的多页面 Web 应用。Benchmark 覆盖 10 类真实 Web 应用、128 个页面、3253 个可交互组件和 458 个视觉锚点。通过 DOM-Grounded Evaluation 同时衡量定位和交互行为，VISTA 从质量（Quality）、速度（Speed）、成本（Cost）三个维度全面评估 Coding Agent 的真实软件工程能力。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

## 核心要点

- **端到端产品开发评测**：从 PRD + Figma 设计稿到完整 Web 应用，模拟真实软件开发流程
- **覆盖 10 类应用**：新闻、房产、招聘、论坛、旅行预订、聊天、云存储、电商、项目管理、音乐流媒体
- **DOM-Grounded Evaluation**：定位分 × 行为分 = 最终得分，交互必须"位置对且行为对"
- **三种维度考量**：质量（Quality）、速度（Speed）、成本（Cost）
- **持续更新（Living Benchmark）**：随模型和 Harness 更新实时刷新排行榜
- "模型 + Harness"系统竞争**：同一模型在不同 Harness 下表现可能不同

## 研究背景：从"写代码"到"开发产品"

### 现有 Benchmark 的局限

过去几年，SWE-bench、OpenHands 等 Benchmark 极大推动了 Coding Agent 的发展，但它们主要关注代码仓库维护和 GitHub Issue 修复。真实的软件开发通常始于一份产品需求和一张 Figma 设计稿，需要开发者从零构建完整的 Web 应用。Coding Agent 面临的挑战已经从 **Code Generation** 演变为 **Product Generation**。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

### VISTA 的定位

VISTA 不再将任务定义为代码补全或仓库修复，而是直接从产品设计开始。每个任务要求 Agent：理解需求 → 分析页面布局 → 选择开发框架 → 实现交互逻辑 → 启动应用 → 调试修复。这更贴近现实中的软件开发流程，而非理想化的网页生成任务。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]


## Benchmark 设计

### 数据构建

如图 3 所示，VISTA 覆盖 10 类典型 Web 应用，共 128 个页面、3253 个交互组件、458 个视觉锚点。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

Benchmark 从 Figma 设计稿出发（而非互联网网页），以 Figma 渲染截图和结构化 JSON 共同作为 Ground Truth。这意味着：^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]


- 避免直接使用 HTML/CSS/JavaScript 带来的数据污染风险
- 确保每个任务有精确的视觉和结构参考
- 支持细粒度的组件级评测

### 五种输入条件

VISTA 设计了五种 Prompt Conditions，从纯文本需求逐步增加页面截图和 Figma 结构信息，同时评测固定技术栈与自由技术栈两种开发模式：^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

这种方式不仅比较整体能力，还能回答更细粒度的问题：截图能带来多少帮助？Figma 结构信息是否真正有价值？技术栈约束是否影响开发能力？^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]


### DOM-Grounded Evaluation

VISTA 的评测流程分四步：^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

1. **坐标对齐**：用语义锚点估计仿射变换，将参考稿坐标映射到渲染页面坐标系
2. **DOM 元素匹配**：在真实浏览器中渲染，将标注目标匹配到可见的可交互 DOM 元素
3. **行为专项检查**：覆盖导航、文本输入、开关、外链、弹窗等交互类型
4. **聚合评分**：定位分 × 行为分，逐项相乘后取平均

相乘的设计意味着**交互必须"位置对并且行为对"才能得分**——画出来的按钮、缺失的控件、错位的组件都无法通过评测。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]


## 核心发现

### 发现一："模型 + Harness"系统竞争

Coding Agent 的竞争已经从模型竞争演变为"模型 + Harness"的系统竞争。排行榜上的评测对象不再是 GPT、Claude 或 GLM 单独，而是模型与开发 Harness 共同组成的完整 Agent。工作流设计、工具调用和执行策略已成为影响软件开发能力的重要因素。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

### 发现二：领先模型差距缩小但远未满分

当前排名前列的 fable-5、Claude Opus 4.8、GPT-5.5 和 GLM-5.2 已能根据产品需求和 Figma 设计完成完整 Web 应用开发，但最高综合得分仍不足 0.3。说明 Coding Agent 虽具备一定开发能力，但距离稳定完成真实产品开发仍有巨大提升空间。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

### 发现三：模型形成不同的工程风格

不同 Coding Agent 展现了截然不同的开发策略：^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

- **fable-5**：最高质量，但平均约 75 万 Tokens/任务
- **GLM-5.2**：约 30 万 Tokens，约为 fable-5 的一半
- **GPT-5.5**：约 28 万 Tokens，开发效率更高

### 发现四：开发流程行为差异显著

研究团队将开发过程拆解为上下文检查（Inspect）、代码编写（Write）、结果验证（Verify）、错误恢复（Failure Recovery）等阶段。Claude 系列更倾向于反复检查上下文并重新诊断，GPT 系列则采用更多样化的修复路径。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md]

## 深度分析

### 从"谁更会写代码"到"谁更会开发产品"：评测前提的更换

VISTA 最深层的变化不在题库规模，而在前提本身：它把"评测什么"整个换掉了。SWE-bench 一类评测回答的是"给定一个带缺陷的仓库，Agent 能否修好"；而真实软件开发的起点是一份 PRD 和一张设计稿，开发者面对的是空白项目而非待修复代码。VISTA 顺势把任务重构为一条完整开发链路——理解需求、分析布局与组件层次、选择开发框架、实现页面与交互、启动应用、失败时调试修复——并刻意与传统 Design-to-Code 拉开距离：目标不是一张静态页面，而是一个可运行、可交互的多页面应用。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:103-118]

评测机制上，DOM-Grounded Evaluation 的"定位分 × 行为分"相乘结构本质是一个反作弊设计：视觉上合理却不可交互的"画出来的按钮"、缺失的控件、错位的组件、塌陷的页面结构，在这一步都会被扣分——而这些恰是纯图像相似度指标系统性漏掉的失败模式。它把"长得像"与"真正能用"拆成两个独立计分的维度，最终回答的问题从"生成质量高不高"变成"这个应用能不能真正交付给用户使用"。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:204-242]

### "模型 + Harness"系统竞争的深层含义

VISTA 排行榜上的评测对象不是孤立的模型，而是"模型 + 开发 Harness"组成的完整系统：同一模型在不同 Harness 下表现不同，意味着工作流设计、工具调用与执行策略已升级为与模型能力同阶的变量，竞争单位从"模型能力"迁移到"工程能力"。这对实践者是双向信号：选型时不应问"哪家的旗舰模型最强"，而应问"哪个模型 + Harness 组合在我的任务形态上最优"；自建 Agent 时，Harness 层的工程优化（上下文管理、验证回路、重试与恢复策略）往往是比更换模型性价比更高的提升路径。参见 [[entities/harness-engineering-2026-why-it-matters|Harness Engineering 的核心地位]] 与 [[entities/agent-harness-综述同一个模型为什么做出来的-agent-差这么远|Agent Harness 综述]]。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:54-69]

### 工程"风格"的分化：质量、速度、成本与流程行为

成本维度揭示了单一排行榜掩盖不了的事实：最好的不是最快的，也不是最省的。fable-5 以约 75 万 Tokens/任务换取最高综合得分，GLM-5.2 约 30 万，GPT-5.5 以约 28 万 Tokens 拿到接近领先的质量——三者构成的不是名次序列，而是一条清晰的质量-成本前沿。对应到真实工程决策：质量关键场景选"贵而准"，大批量、成本敏感的任务选"省而稳"，不存在普适冠军。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:64]

更有信息量的是流程级行为分析。VISTA 把每次开发拆解为上下文检查（Inspect）、代码编写（Write）、结果验证（Verify）、错误恢复（Failure Recovery）四类阶段，观察到稳定的行为差异：Claude 系列倾向反复检查上下文、失败后重新诊断再继续开发；GPT 系列修复路径更多样，在验证与错误恢复之间切换更频繁。这把"模型工作风格"从轶事变成可测量的行为分布，也为 Harness 调优给出直接抓手——对反复检查型组合减少冗余的上下文回读，对跳变型组合加强验证闸门。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:297-312]

### 评估方法论的双重贡献：反污染设计与 Living Benchmark

VISTA 对评测方法论的两个贡献超出了"又一张排行榜"的范畴。其一是反污染的数据构造：不从互联网网页出发（HTML/CSS/JS 早已大量进入训练数据，直接抓取真实网页会系统性高估模型表现），而以 Figma 设计稿为起点，用渲染截图加裁剪后的结构化 JSON 作为 Ground Truth；五种 Prompt Conditions（从纯文本逐步叠加截图与 Figma 结构信息，再交叉固定/自由技术栈两种模式）进一步构成一组系统消融，可定量回答"截图带来多少增益、Figma 结构信息是否真有价值、技术栈约束伤害多大"。其二是 Living Benchmark 形态：承认 Coding Agent 的迭代速度远快于论文周期，用持续刷新的在线排行榜记录能力演进，替代一次性静态实验。前者保证数据侧的严谨性，后者保证结论侧的时效性。^[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布.md:143-189,322-332] 在评估版图上，SWE-bench 覆盖仓库修复（参见 [[entities/swe-bench-agent-evaluation|SWE-bench Agent 评估]]），RoadmapBench 覆盖长周期开发（参见 [[entities/roadmapbench-long-horizon-agentic-software-development-benchmark|RoadmapBench 长周期开发评估]]），VISTA 补上"视觉驱动的从零构建"一格，三者共同构成多维度覆盖。

## 实践启示

1. **评估 Coding Agent 需要多维度指标**：质量、速度、成本三者缺一不可——仅看质量排行榜会忽略不同模型在工程效率上的显著差异

2. **Harness 设计比模型选择可能更重要**：VISTA 显示同一模型在不同 Harness 下表现不同，应将工作流设计、工具调用和执行策略的优化放在与模型选择同等重要的位置

3. **视觉驱动的软件开发是下一波浪潮**：从 Figma 设计到 Web 应用的端到端自动生成正在成为现实，Agent 的视觉理解和组件分解能力将成为核心竞争力

4. **持续更新的 Living Benchmark 是评估体系的必要形态**：Coding Agent 迭代速度极快，静态 Benchmark 很快过时——VISTA 的持续更新模式值得其他评估体系借鉴

5. **关注开发流程分析的价值**：VISTA 对开发过程阶段的拆解分析揭示了不同模型的工作风格差异，这些见解可以指导 Harness 设计（如对某些模型减少上下文检查频率）

## 相关实体

- [[entities/roadmapbench-long-horizon-agentic-software-development-benchmark|RoadmapBench — 长周期 Agentic 软件开发评估]] — 从版本升级角度看长周期编码能力
- [[entities/harness-engineering-2026-why-it-matters|Harness Engineering 的核心地位]] — 工作流设计与模型能力的系统整合
- [[entities/agent-harness-综述同一个模型为什么做出来的-agent-差这么远|Agent Harness 综述]] — 同一模型在不同架构下的表现差异分析
- [[entities/swe-bench-agent-evaluation|SWE-bench Agent 评估]] — 传统代码修复 Benchmark 的方法论
- [[entities/design-to-code|Design-to-Code]] — 从设计稿到代码的自动化转换技术
- [[entities/agent-evaluation-systematic-guide-metrics-to-closed-loop|Agent 评估系统指南]] — 系统性 Agent 评估方法论

→ [[raw/articles/claudeglmgpt谁才是真正的ai软件工程师首个持续更新visual-spec-to-app-benchmark发布|原文存档]]
