---
title: "AI Kuikly 7 5小时落地三端 多模态聊天 App 实战 腾讯技术工程"
created: 2026-08-01
updated: 2026-11-30
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# AI Kuikly 7 5小时落地三端 多模态聊天 App 实战 腾讯技术工程

> -> [[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md|原文存档]]

## 摘要

腾讯 Kuikly 团队的实战记录：一位开发者仅凭自然语言，用 28 轮对话、740 字 prompt 生成约 3500 行代码，7.5 小时交付一套覆盖 Android、iOS、鸿蒙三端的多模态 AI 聊天 App，全程零手写代码，而传统三端各写一遍需 30 人天、Kuikly 手写也需 7.5 人天 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md]。交付物具备流式 Markdown、拍照识图、相册选取、SSE 长连接、本地会话管理等完整能力，非截图 Demo 而是三端真机可运行的应用 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md]。文章把提效归因于"AI + Kuikly"组合：Kuikly AI 的 Skills 和 Rules 把框架知识喂给模型，让 AI 像资深 Kuikly 开发者一样工作——知道该用 KuiklyChatUI、AiMessageText 等现成组件而不造轮子，用 kuikly-expand-api 技能补齐 SSEModule 与 ImageModule 两个跨端 Module，遇到相册缩略图加载失败时能自己加日志、用 logcat + adb 把根因定位到 ImageAdapter 缺少 content:// URI 支持 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md]。作者的结论是 Kuikly 消灭跨端重复劳动、AI 消灭框架样板劳动，人只留下产品判断、体验打磨和工程把关 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md]。

## 关键要点

- 一天时间线：09:00-09:10 环境准备（含 npx skills add Tencent-TDS/KuiklyUI-AI/skills）→ 09:10-10:20 用 CodeBuddy brainstorming 技能做需求分析与组件调研 → 10:20-11:10 编码 → 11:10-12:30 真机自测 → 14:00-17:30 迭代优化 → 17:30-18:00 验收
- 组件调研细节：AI 原计划引入 KuiklyMarkdown，发现 KuiklyChatUI 的 AiMessageText 已覆盖 AI 消息 Markdown 渲染后放弃单独引入，最终落地 6 个组件——这是 Skills 和 Rules 带来的"知道什么时候不该写"
- 自动定位的 Bug：相册缩略图空白，根因是 KuiklyAlbum 给出的 content:// 格式地址不被模板工程默认 ImageAdapter 识别（只支持 base64、http、assets、file）
- 迭代中的典型问题：键盘遮挡输入框（AI 自己发明零尺寸代理 Input 承接键盘事件的绕法）、鸿蒙端新建会话不生效（RouterAdapter 未考虑先 openPage 再 closePage 的边界）、宫格快捷面板与键盘抬升互斥导致输入框跳变
- 文中提及的对照案例：搜狗输入法用 Spec Coding 把新页面开发从 3 天压到 1 天，QQ音乐用 AI 智能转码实现 90%+ 代码采用率

## 深度分析

### 双层提效结构：跨端消除与框架知识注入的叠加

文章的提效数字其实是一道两层乘法。第一层来自 Kuikly 本身：同样功能传统三端各写一遍要 30 人天，Kuikly 一码三端压到 7.5 人天，省掉的是"同一件事做三遍"的重复劳动——这个成本既可能是开发者的工时，也可能是 AI 的 token 开销 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:192]。作者进一步指出，更深层省掉的是"重复决策"：像宫格入口改造这种连带解决键盘冲突、配色协调的改动，所有来回轮次只在 shared 层发生一次，否则要在三端各来一遍并额外保证行为对齐 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:194]。第二层才是 AI：从 7.5 人天（一个 Kuikly 熟手的工作量）压到 7.5 小时，靠的不是 AI 一秒生成几千行，而是让它"真的懂 Kuikly" ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:198-200]。作者的最终分工判断是：Kuikly 消灭跨端的重复劳动，AI 消灭框架层面的样板劳动，人只保留产品判断、体验打磨与工程把关 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:214]。这与 [[concepts/ai-coding-paradigm-evolution]] 中"工具层与智能层各自吃掉一类成本"的演化逻辑相互印证。

### Skills 与 Rules：专有 DSL 的知识注入机制

问题的根源被点得很明白：Kuikly DSL 相对专有，通用大模型的训练语料覆盖并不充分 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:42]。解法是通过 npx skills add 安装 Kuikly AI 的 Skills 和 Rules，把框架知识喂给模型，让 AI 像熟悉 Kuikly 的开发者一样工作 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:38-42]。收益体现在三个具体动作上：组件调研时发现 KuiklyChatUI 的 AiMessageText 已覆盖 AI 消息的 Markdown 渲染，便放弃单独引入 KuiklyMarkdown——作者称之为"知道什么时候不该写" ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:60]；补 SSEModule 和 ImageModule 两个跨端 Module 时，按 kuikly-expand-api 技能的明确规范从 commonMain 接口定义做到三端 native 桥接，不凭记忆猜 Kuikly 的 Module 写法 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:96]；作者把 Skills 和 Rules 形容为"AI 的缰绳"——哪些用组件、哪些自研、如何组织代码，都被框得清楚，避免 AI 把一切包装成"没问题，我来实现"然后一路写到编译报错 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:68]。

### AI 自主排障：能力范围与人的介入位置

真机集成阶段暴露的相册缩略图空白问题，是全文最能说明 AI 排障深度的案例。这个 bug 的链路其实很长：从 KuiklyAlbum 取缩略图信息、跨端 UI 组织到原生图片控件上屏，每一步都可能是原因；但 AI 只拿到现象、相关文件和分析要求，就自己加日志、用 logcat 抓取、adb 注入复现，一路把根因定位到 ImageAdapter 不支持 content:// URI，修复后多模态链路也随之跑通 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:114-130]。鸿蒙端"新建会话不生效"的功能性 bug 同样靠知识库托底，仅一轮对话就定位到 RouterAdapter 没考虑"先 openPage 再 closePage"的边界 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:148]。但边界同样清晰：ActionSheet 改宫格入口这类体验级改动，AI 起初没意识到面板与键盘抬升互斥，来回澄清好几轮才收敛到同一套抬升逻辑 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:150-154]。作者的结论是：AI 从 0 到 1 很快，从"能用"到"细腻"仍要人一轮轮盯着调 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:156]。

### 与通用 AI 编程范式的对照

作者刻意把这次实验与"Vibe Coding"的玄学叙事区分开，称之为一次"实弹演习"，作者援引搜狗输入法用 Spec Coding 把新页面开发从 3 天压到 1 天、QQ音乐用 AI 智能转码实现 90%+ 代码采用率，说明效率红利正被多处验证 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:20]。本文的 Spec Coding 属性也体现在 prompt 设计上：第一条指令明确"一码三端"而非单端 Demo，并强调"优先使用已有组件"避免造轮子，随后才进入 brainstorming 拆需求 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:52-54]。这正是 [[concepts/specification-driven-agent-development]] 所描述的"先约束后生成"路径在客户端领域的落地。

## 实践启示

1. Prompt 里显式写出两条约束——目标范围（"一码三端"而非单端 Demo）与复用优先（"优先使用已有组件"）——是防止 AI 造轮子最廉价有效的手段 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:52-54]。
2. 在语料覆盖不足的专有框架上做 AI 编程，第一步永远是安装官方 Skills/Rules 做知识注入，否则模型只能凭记忆猜私有 API，这正是过去 AI 写客户端最容易翻车的地方 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:38-42]。
3. 排障时不要自己翻代码：把现象、相关文件和分析要求甩给 AI，让它自己加日志、抓 logcat、用 adb 复现并逐步缩小范围——前提是框架知识库已经托底 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:118-122]。
4. 框架没覆盖的能力（如 SSE 长连接、图片压缩编码）应引导 AI 用官方扩展技能按规范补 Module，而不是绕道 hack，这样生成物的结构与官方 Module 如出一辙 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:62-66]。
5. UI 收口可以让 AI 先读成熟页面、自己归纳设计规范，再逐项对齐后加页面，比人工逐条描述样式高效得多 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:160-162]。
6. 把"AI 从 0 到 1 快、到细腻靠人"当作排期假设：留出真机逐条验证与多轮澄清的时间窗，体验级改动（键盘/面板互斥一类）不能指望一轮对话收敛 ^[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md:136-156]。

## 来源

- 原文：[[raw/articles/2026-06-30-AI-Kuikly-7-5小时落地三端-多模态聊天-App-实战-腾讯技术工程.md|AI Kuikly 7 5小时落地三端 多模态聊天 App 实战 腾讯技术工程]]
