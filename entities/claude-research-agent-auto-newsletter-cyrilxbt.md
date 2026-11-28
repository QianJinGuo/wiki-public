---

title: "我用Claude搭了个自动新闻简报，30天后比我刷了一年的信息还有用"
updated: 2026-11-29
description: "Claude研究Agent自动新闻简报：MCP工具链+N8N工作流+CLAUDE.md上下文+反馈循环，45分钟→5分钟复利效应"
source: "[[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt]]"
tags: [claude-agent, research-agent, mcp, n8n, obsidian, automation, workflow, information-management]
type: entity
created: 2026-05-26
review_value: 6
confidence: 0.6
sources:
  - raw/articles/claude-research-agent-auto-newsletter-cyrilxbt
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 我用Claude搭了个自动新闻简报，30天后比我刷了一年的信息还有用

## 核心结论

- 四任务：信息源监控→信号过滤→综合→交付（45分钟→5分钟）
- 五组件：Claude + Filesystem MCP + Brave Search MCP + N8N + CLAUDE.md
- 复利：30天校准→60天模式揭示→90天专职分析师级输出

## 四任务

1. **信息源监控**：行业新闻/竞品/学术/newsletter/YouTube/播客文字稿/GitHub/Reddit
2. **信号过滤**：基于标准识别重要内容，竞品发产品重要，重复包装不重要
3. **综合**：结构化叙事（发生什么/为什么重要/关联/行动）
4. **交付**：Obsidian vault指定位置，自动送达

## 技术架构

| 组件 | 职责 |
|------|------|
| Claude | 智能层 |
| Filesystem MCP | Obsidian vault读写 |
| Brave Search MCP | 实时搜索（免费2000次/月） |
| N8N | 工作流调度（$5/月DigitalOcean） |
| CLAUDE.md | 个性化上下文 |

## N8N五节点工作流

Schedule Trigger → Read CLAUDE.md → Prepare API Request → Claude API Call → Save to Vault ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

可选：Telegram通知推送到手机

## CLAUDE.md关键字段

- What I Specifically Do NOT Want（最重要，过滤噪音）
- What I Already Know Well（只过滤重大进展）
- Competitive Landscape（具体监控对象）

## 反馈循环

每份简报底部My Notes区域 → 每周日Claude根据标注优化 → 复利效应

## 深度分析

### 信息过载的结构性解法

传统信息获取模式存在根本性缺陷：人主动去抓信息，容易被算法牵着走，且无法系统性积累。CyrilXBT的方案本质上是把「消费信息」变成了「定制研究」——让Claude扮演一个了解你背景的分析师，每天给你整理值得看的。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### CLAUDE.md为什么是核心杠杆

大多数AI使用场景里，上下文全靠对话时临时补充。但CLAUDE.md构建了一个持久的研究环境：它存储的是你已知什么、你关心什么、你明确不要什么。关键是`What I Specifically Do NOT Want`这一字段——它本质上是一个主动过滤规则，比「多读」更有效的是「少看但看准」。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### MCP工具链的连接价值

Filesystem MCP + Brave Search MCP构建了一个完整的读写-搜索闭环。Claude能读你的vault（理解上下文），能搜网络（获取最新信息），能写简报（交付成品）。这比单纯调用API要强大得多，因为工具调用本身就是上下文的一部分。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### 复利模型的关键洞察

30→60→90天的时间线揭示了一个重要规律：研究系统不是静态稳定的，而是随反馈持续优化的。第一份简报可能是粗筛，90天后是精准情报。差距来自每一份简报末尾的My Notes反馈——人告诉AI什么有用、什么无用，AI据此调整下一轮的过滤逻辑。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### 无状态调度：编排层与智能层的解耦

这套系统的一个关键运行特征：agent并不是一个常驻进程。N8N按cron时间冷启动一次运行——从vault读入CLAUDE.md，与研究prompt模板拼接成一个API请求，调完Claude、把简报写回指定路径后随即结束。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md:42-48] 编排层只决定「什么时候做、结果放哪」，不携带任何智能；智能按需调用、一次性消费；研究边界、过滤规则、历史简报等全部持久状态都外置在文件系统而非运行时内存里。把调度交给确定性工具、把判断交给模型，这种状态外置、无状态编排的结构在[[concepts/agentic-workflow-patterns]]中是反复出现的稳定模式——重启零成本，也规避了长驻进程的稳定性负担。

### 个人研究基础设施的经济学

成本结构被刻意压到个人可长期承受的量级：搜索走Brave Search免费层每月两千次查询，调度用DigitalOcean上5美元/月自托管的N8N，剩余开销基本只有Claude API调用。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md:36-37] 这不只是省钱：简报的价值要到数月复利后才充分显现，若月度固定成本高到每次续费都需要论证ROI，系统多半熬不过校准期就被砍掉。选择自托管而非SaaS还意味着简报、笔记与上下文文件始终留在自己的vault里，研究资产的连续性不绑定任何单一服务商——低成本与数据主权共同构成这套系统能跑满90天校准周期的前提。

### 简报之后的第二跳：从信息消费到研究行动

扩展方向暴露了系统的真实定位：简报不是终点，而是研究漏斗的第一级。简报里重要但来不及展开的进展进Deep-DIVE队列，由后续深入研究会话消化；想临时研究一个主题，写一个RESEARCH-[topic].md文件丢进队列即可触发；竞品监控可加密到4小时一轮，重要动态直接推Telegram。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md:83-89] 「想到要查什么」被降格为「写一个文件」——研究动作本身成了可排队、可调度的工作流输入，信息消费由此接上研究行动，闭环从「读」延伸到「做」。

### 输出作为输入：周度综合的自我读取结构

反馈循环里还藏着一个更深的结构：每周日Claude读取当周全部七份每日简报，在这份自产语料上做周度综合，揭示单份简报看不出的模式；标注与模式再回流到下一轮过滤校准。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md:77-81,92-93] 系统的输出由此成为系统下一层的输入：日简报是原料，周综合是对原料的再加工，My Notes则是对再加工的质量标注。这是[[concepts/agent-self-improvement-loops]]所述自我改进回路的朴素实现——不添加任何新基础设施，仅靠「定期把自己的产出当语料重读」一步，就在日粒度之上叠出了一个学习层级。

## 实践启示

### 起步最小化配置

不需要一开始就搞完整架构。从核心开始：Claude + 2个MCP（Filesystem + Brave Search）+ 一个固定的信息源（RSS或 newsletter）。先验证「AI整理的信息确实比我自己刷有用」，再逐步扩展信息源和调度自动化。^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### CLAUDE.md的写作优先级

写CLAUDE.md时，`What I Do NOT Want`应该占最大篇幅——它直接决定噪音过滤效率。相比之下，`Who I Am`反而不那么重要，AI更多靠具体规则而非身份描述来执行任务。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### 反馈循环的实操节奏

每日简报 → 底部My Notes（2分钟标注） → 周日统一处理。这是个低频高价值的闭环：不需要每天优化，每周一次足够产生复利效应。关键是坚持记录，哪怕只是「今天有几条其实我知道」。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

### 冷启动期的预期管理

第一个30天不应期待精准输出。系统需要校准：哪些信息源持续产生信号、哪些主题其实不需要深入。把这30天看作「系统磨合期」，目标是让AI熟悉你的研究边界，而不是立刻获得专职分析师级产出。 ^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

## 时间线

- 30天：简报校准，噪音主题移除，信号源优先
- 60天：周度综合揭示模式
- 90天：专职分析师级理解

^[raw/articles/claude-research-agent-auto-newsletter-cyrilxbt.md]

## 相关实体
- [[entities/harness-engineering-jk-launcher-baijiajie]]
- [[entities/new-ai-lock-in]]
- [[entities/loop-engineering-addy-osmani-challengehub]]
- [[entities/kiro-mcp-rds-mysql-upgrade]]
- [[entities/yumanju-ai-full-flow-efficiency]]
- [[moc/workflow-orchestration|MOC]]
