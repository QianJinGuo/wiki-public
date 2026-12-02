---
title: "啊 我刚开源的 Skills 已经 7K Star 了  code秘密花园"
created: 2026-08-01
updated: 2026-12-02
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# 啊 我刚开源的 Skills 已经 7K Star 了  code秘密花园
> -> [[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md|原文存档]]

## 摘要

作者 ConardLi 把近几篇 AI Agent 教程中陆续开源的 Skill 整理进 garden-skills 合集仓库，写文时已接近 7K Star，并借机阐述他对 Skill 价值的核心判断：Skill 的价值不在提示词漂亮，而在于把一套可重复、稳定工作的方法交给 Agent，把"任务"变成"生产线" ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md]。文章介绍了三个主力 Skill 及其近期更新：web-video-presentation（用网页模拟视频效果、内置多套主题模板、TTS 改为可插拔，支持 MiniMax/OpenAI 示例并兼容 ElevenLabs、edge-tts 等）、web-design-engineer（对抗"AI 味"网页审美、新增 25 套含具体设计规则的主题）、gpt-image-2（18 大类 79 个结构化 Prompt 模板、本地/宿主工具/顾问三种运行模式） ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md]。每个 Skill 都附有在线预览站点，作者同时给出了"模型很关键、第一轮 Review 要认真看、别期待一次到位"等使用建议 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md]。

## 关键要点

- 好 Skill 的三要素：明确的工作流程（什么时候问、做、停）、明确的质量标准（什么算好、什么算 AI 味重）、明确的迭代接口（不满意时反馈什么、Agent 知道改哪一层）
- web-video-presentation 的设计动机：AI 长视频的痛点是随机抽卡与消耗爆炸，网页方案把视频拆成工程——章节、旁白、画面、主题、进度全由代码控制，可局部修改
- web-design-engineer 显式列出反模式：大渐变、玻璃卡片、发光边框、过度圆角、信息排布松散；25 套主题含 linear、raycast、aesop、tufte-dataink、y2k-retrofuturism 等
- gpt-image-2 的三种运行模式：本地模式（自备 API Key 直接出图落盘）、宿主工具模式（交给 Codex 等环境自带图像工具）、顾问模式（无图像工具时退化为 Prompt 顾问）
- 视频 Skill 效果最好的模型是 Opus 4.7；作者强调脚本、主题、章节大纲在前面定得越清楚，后面返工越少

## 来源

- 原文：[[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md|啊 我刚开源的 Skills 已经 7K Star 了  code秘密花园]]

## 深度分析

### 从"抽卡"到"生产线"：稳定性是第一性需求

文章对 Agent 做复杂任务的诊断是：效果不稳定不是因为模型不会，而是 Agent 默认接到的是一个"任务"，而复杂产物需要的是一条"生产线" ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:54-64]。网页、视频、图片三个方向呈现的是同一种失败模式——随机性：网页一会儿像 SaaS 官网一会儿像课程海报，视频前 30 秒节奏很好、后面开始堆字乱切，图片"一张一个样" ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:54-63]。garden-skills 的应对思路是把随机性关进工程笼子：工作流程规定什么时候问、做、停，质量标准定义什么算好、什么算 AI 味太重，迭代接口让用户能指出"该改哪一层" ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:66-74]。这三件事凑齐，产物才从"每次重掷骰子"变成"可局部修改的工件"——视频 Skill 生成后还能按章节提出"第三章节奏太平"这类反馈并单独修改 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:100-111]，这正是"生产线"区别于"任务"的地方。

### 三个 Skill 共用同一副骨架

拆开看，三个 Skill 是同一套设计哲学在三种产物上的实例化。视频 Skill 把"视频"拆成章节、旁白、画面、主题、进度等全部由代码控制的工程对象 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:100-104]；网页设计 Skill 把 Agent 从"套默认审美"拉回真实设计流程——先判断产品类型和受众，再定视觉方向、信息层级、排版节奏、组件密度 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:218-226]；图片 Skill 把图像任务拆成 18 大类 79 个结构化模板，强制先描述画面目标、构图、光线、文字限制、输出尺寸再进入生成 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:288-302]。三者的共同点：Skill 的主体不是提示词，而是"拆解任务的框架 + 判断质量的标准"。作者反复强调 Skill 的价值不在提示词漂亮、而在交出一套可重复稳定工作的方法 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:46-51]，这与 wiki 中 [[concepts/skill-engineering-principles|Skill 工程原则]] 的主张一致：把方法论而非文本本身当作资产。

### 主题模板：把审美从玄学变成规则资产

两个内容向 Skill 的更新方向高度一致——用主题模板对抗"AI 味"。视频 Skill 内置十余套主题（bold-signal、terminal-green、newsroom、electric-studio 等），每套绑定明确的适用场景 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:128-148]；网页 Skill 新增 25 套主题（linear、raycast、aesop、tufte-dataink、y2k-retrofuturism 等），每套包含颜色、字体、版式、标志性动作、适合场景、需要避开的套路等具体设计规则 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:228-236,248-268]。这解决的是一个真实的沟通失效：对 Agent 说"高级一点""有设计感"，它并不知道你要什么，给它方向它才能推断出匹配的风格 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:230-236]；反模式清单（大渐变、玻璃卡片、发光边框、过度圆角、信息排布松散）则把"AI 味"从一种感觉变成可检查的负面列表 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:212-217]。审美在这里被工程化为"命名风格 + 显式规则 + 负面清单"——可复用、可挑选、可迭代。

### 环境适配与可插拔：Skill 的降级设计

gpt-image-2 的三种运行模式是这套方法论里工程味道最重的部分：本地模式自带 API Key 直接出图落盘，宿主工具模式把整理好的 Prompt 交给当前环境自带的图像工具（如 Codex 环境），顾问模式在无图像工具时退化为 Prompt 顾问，帮你把 Prompt 写到可执行水平 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:304-313]。作者给出的动机是用户环境差异极大——有人在本地跑、有人用 Codex、有人只需要 Prompt——先判断环境再决定工作方式，能减少很多隐性失败。视频 Skill 把 TTS 改成可插拔（内置 MiniMax 和 OpenAI TTS 示例，给 ElevenLabs、edge-tts、Azure、Google Cloud 等留接入方式，甚至可直接把 TTS 接口发给 Agent 自动适配）是同一思路：把环境依赖从 Skill 硬编码中剥离 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:162-168]。Skill 因此更像"适配层"而非"单体程序"：方法论是核，环境接口是壳。作者同时坦承 Skill 不改变模型上限——视频 Skill 里大量审美判断、章节规划、代码实现和返工决策都压在模型能力上，目前效果最好的是 Opus 4.7 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:172-180]。

## 实践启示

1. 交给 Agent 复杂任务前，先检查三件事是否齐备：明确的工作流程、明确的质量标准、明确的迭代接口；缺任何一件，产出都会退化成抽卡。
2. 长任务的第一轮 Review 决定成败：脚本、主题、章节大纲、视觉方向在前面定得越清楚，后面返工越少；方向错了，后面做得再精致也没用 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:182-188]。
3. 迭代要按"生产线工位"反馈："第二章太平""第四章信息太密""缺动画"都可以单独提；先让 Agent 跑通完整版本，再挑不满意的章节局部调，别期待一次到位 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:196-204]。
4. 对抗 AI 味别用形容词：给 Agent 具体主题名和成套设计规则（含"需要避开的套路"），比"高级一点""有设计感"有效得多。
5. 图片 Prompt 失败多数是任务缺结构：画面目标、主体关系、构图、光线、文字限制、输出尺寸、留白都要写清，让模型少猜 ^[raw/articles/2026-06-02-啊-我刚开源的-Skills-已经-7K-Star-了--code秘密花园.md:294-302]。
6. Skill 设计要内置环境探测与降级路径（本地/宿主工具/顾问三模式），外部依赖（如 TTS）做成可插拔，可以显著减少隐性失败。

## 关联

- 同题异语种孪生页：[[entities/conardli-skills-7k-star-open-source-agent-2026]]（归并候选，提案卡 #11 批1）
