---
title: "反向审计 Prompt 范式 — 从 VB 50 行 Codex 自我蒸馏到 5 行核心"
created: 2026-06-11
updated: 2026-12-12
type: entity
tags: [prompt-engineering, reverse-audit, codex, vaibhav-srivastav, openai, codex-skills, codex-subagent, codex-chronicle, codex-memories, agents.md, skill-description, trigger-words, producer-receipts, worker-boundary, paradigm-shift, agent-self-evaluation, xiaohei, ai-native-software-engineering]
sources: [raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt]
review_value: 8
review_confidence: 8
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 反向审计 Prompt 范式 — 从 VB 50 行 Codex 自我蒸馏到 5 行核心

## 概述

小黑（AI Native 软件工程，2026-06-11）拆解 OpenAI Codex 团队 Vaibhav Srivastav (VB) 在 X 上挂出的"50 行 Codex 自我蒸馏 prompt"（让 Codex 把过去 30 天工作自动蒸馏成 skill/subagent/automation），通过**亲身实测**发现：在国内开发者复刻这条 prompt 时普遍跑空——Codex 给出的"重复工作流候选"只是把关键词重新分类了一遍，**对已有的 skill 完全失明**。根因是 **3 条前置缺失**（worker 边界 / skill description 触发词 / producer 链路回执），任何一条缺失都会让这条 prompt 退化成"关键词分类器"。文章最终砍出**一条 5 行的"反向审计"骨架版本**——把"agent 应该反过来看自己的历史痕迹"这个核心视角剥到只剩三个问题。这是从"传统 prompt 工程（让 agent 听指令做事）"到"agent 自评（让 agent 审计自己的能力链路）"的**范式转换**。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## VB 50 行 prompt 完整复刻（中文圈疯传版）

VB（OpenAI Codex 团队）原文在 X 公开后，量子位翻译 → 新浪/51CTO/CSDN/各公众号一周内全转。核心叙事："一条 prompt 让 Codex 把你过去 30 天的工作蒸馏成 skill/subagent/automation"。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

prompt 结构（3 部分）： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

1. **证据来源声明**（前 1/3）：让 Codex 按优先级读取—— ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
   - Recent Codex sessions and task summaries
   - Codex Memories and rollout summaries
   - Chronicle（Windows 端屏幕级活动记录）
   - Existing skills, custom agents, automations（**复用优先于重复造**）
2. **判断标准**（中 1/3）：什么样的工作流值得 package——出现过 2+ 次、有稳定输入输出、能改进速度/质量/一致性、不被现有覆盖 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
3. **产出格式**（后 1/3）：先 shortlist（workflow/证据/confidence/推荐形式/理由），再创建高置信项，最后说明跳过项和证据不足项 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**选择形式**：skill（可复用工作流）/ custom subagent（隔离 context 的专家任务）/ automation（定期 check/report/reminder）/ skip（一次性或证据不足）。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## VB prompt 调用的 3 套 Codex 内部机制

理解 VB prompt 的前提是知道它不是普通 prompt 工程——它**调用 Codex 内部 3 套真实存在的官方机制**： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

| 机制 | 来源 | VB prompt 中的对应表述 | 关键设计 |
|------|------|----------------------|---------|
| **Codex Skills** | OpenAI Agent Skills 官方文档 | "skill: a reusable workflow or playbook" / "extend existing instead of duplicating" | 项目级/用户级能力包，靠 `name + description` **隐式匹配** |
| **Custom Subagent** | openai/codex#11701 + reach_vb/status/2052090279344120278 | "custom subagent: a bounded specialist role suitable for delegation" | **不会自动 spawn**，需 prompt 明确要求；隔离 context 干活，只回结论 |
| **Sessions / Memories / Chronicle** | Codex 自身 + Windows 发布说明 reach_vb/status/2029260173823332857 | "Use available evidence in this order" | 灵魂在这里——**让 Codex 看你留下了什么痕迹，而不是问你"在做什么"** |

**VB prompt 的精妙之处**：这 3 套机制是 OpenAI 内部用户的**默认前置**——他们用 Codex 自动加载了 skills，用 Codex 自带 sessions/memories，知道 subagent 可以怎么 spawn。这条 prompt 让 Codex **反过来扫一遍**，看哪些重复工作该沉淀。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

> 与 [[entities/skill-design-patterns|Skill 设计模式]] 在"skill 是知识注入而非工具生成"维度同源，但本文聚焦**触发失败诊断**而非模式选择。

## 跑空根因：3 条前置缺失（缺一不可）

小黑亲身实测：把 VB 50 行 prompt 贴进自己的 Codex → Codex 列了"每周复盘/PR 审查/文档自动化"等候选清单，**置信度评分、证据描述一应俱全**——但这些 skill 他**早就有**，只是 Codex **看不见**（skill description 写得太弱，触发失败）。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**根因**是 3 条前置缺失，**不是装一条就好，缺一不可**——任何一条缺失，prompt 都会退化成"看起来在审计你，其实只是把你的关键词重新分类了一遍"。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

### 缺失 1：AGENTS.md 没有 worker 边界

AGENTS.md 是 agents.md 公开 spec 定义的"agent 看的项目级 README"——Codex 发现会优先读，作为后续所有任务的项目上下文前缀。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**反例**： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
```markdown
# AGENTS.md
This project uses TypeScript and pnpm.
- Run `pnpm install` to set up.
- Run `pnpm test` to run tests.
- Follow the code style in eslint.config.js.
```

这是把 README 改了个名字——告诉 agent"装什么、测什么、风格怎么写"，**没告诉 agent "这个 repo 里有哪些角色、谁负责什么、谁不该碰什么、做完一件事的产物长什么样"**。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**worker 边界的作用**：给 agent 一个**反向审计的坐标系**。VB prompt 里"playbook"的潜台词是"同一个角色反复跑同一个流程"——如果 AGENTS.md 没区分"研究 worker/评分 worker/reviewer"，Codex 做蒸馏时就没有"角色"维度可用。它能看到的只是"过去 30 天发生过 47 次任务"，看不到"这 47 次任务里有 12 次本来应该 reviewer 介入但没介入"。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

没有坐标系，prompt 跑出来的"重复工作流"永远是**任务表面的相似性**（"都是写文档""都是改测试"），而不是**结构性的缺位**。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

### 缺失 2：skill description 没有触发词

OpenAI 官方 Codex Skills 文档有一句话："**Codex 初始只会读 skill 的 name、description 和路径，不会读完整的 SKILL.md**。它要等到运行时基于 description 判定'这个任务该不该用这个 skill'之后，才会去 load 完整内容。而且初始 skills 列表有上下文预算（~8000 字符），skill 多了，description 会被压缩，部分 skill 甚至会被省略"。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**含义**：skill 触发完全押在 description 上。description 写得抽象、宽泛、没把触发词前置——这个 skill 就是"**装了但没用**"。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**反例 vs 正例**： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

```yaml
# 反例：100% 不会被触发
name: investment-research
description: A skill for conducting investment research tasks.
# → 跟用户实际会说的话（"帮我看下机器人产业最近的玩家排名"）
#   一个词都对不上
```

```yaml
# 正例：把触发词前置 + 写清不适用范围
name: investment-research
description: |
  当用户要求生成产业研报、行业网页、公司榜单、证据评分、
  机器人/具身智能/AI 应用方向调研、React 投研驾驶舱、
  SQLite 证据账本、worker 并发研究、强证据厚内容报告时触发。
  不适用于：单个公司的财务三表分析、纯数据爬取任务。
# → 用户真的会说"产业研报"/"公司榜单"/"证据评分" → 触发成功
```

**两个关键动作**： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
1. **把触发词前置**（用户会真的说的话） ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
2. **写清不适用范围**（让 Codex 知道边界，避免误触发） ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**与 VB prompt 的关联**：VB 那条 "extend existing instead of duplicating" 假设你的 skill description 是健康的、Codex 能识别"这个工作流已经有 skill 在做"。**如果你 50% 的 skill 都长成 "A skill for X tasks" 这种废话 description，Codex 根本看不见这些 skill 的存在**——它给你的"重复工作流候选"里，会出现一大堆你已经有 skill 在跑但 Codex 不知道的项目。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

> 与 [[entities/agent-skill-writing-advanced|Agent Skill 进阶模式与治理]] 在"description 是触发信号源"维度同源——但本文给的是**反模式 → 正模式**的具体对照，可作 description 写作 checklist。

### 缺失 3：producer 链路没在写结构化回执

VB prompt 的证据基础是 "Codex sessions、Memories、rollout summaries、Chronicle"——**这些是 Codex 自己写的**。在 VB 的语境里"证据"是默认存在。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

但有自定义 producer 链路的人（worker/reviewer/validator/handoff 文件/可点击回执）——**这些东西 Codex 一概看不见**。它能看见的只有标准 Codex sessions 一层。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

更要命：**很多人手里这套 producer 链路，自己根本没在写回执**。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**回执 ≠ 日志**，是结构化的、可被反向读出的： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

```markdown
# 00_GPT 可点击回执.md

## TASK
机器人产业研报 V1.3 内容厚度修复

## STATUS
PARTIAL_SUCCESS - 5 个公司榜单已加证据，2 个图表未答业务问题

## ARTIFACTS
- ./outputs/robotics_2026_06_10/01_人类总览.html
- ./outputs/robotics_2026_06_10/03_证据索引.md
- ./outputs/robotics_2026_06_10/99_receipts/...

## VALIDATOR_SCORE
内容厚度：73 / 100  (target: ≥ 85)
证据完整度：88 / 100
图表问答率：62 / 100  (target: ≥ 80)  ← 主要缺口

## NEXT
1. 重做 P3 图（机器人 BOM 价格趋势）
2. 给 P5 表加置信度列
3. 跑 V1.4 跑分对比
```

**有 VALIDATOR_SCORE 这种字段 → 反向审计有抓手**——Codex 看到 "图表问答率 = 62" 立刻知道"这个 skill 在『图表是否回答业务问题』这件事上反复掉分，应该回去修 skill 的 validator"。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**没有回执 → 只能看到表面"这件事发生过几次"，看不到"这件事每次都有同样的瑕疵"**。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**最难补的一条**：AGENTS.md 写好、skill description 写好都是一次性投入；**producer 链路写回执是每一次任务都要做的事**。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

> 与 [[entities/agent-reliability-engineering-skillify-continuous-improvement|Agent 可靠性工程与持续改进]] 的"产品级可观测"维度同源——本文聚焦"**可被反向审计的回执结构**"这一具体落地形态。

## 真正值钱的不是 prompt，是"反向审计"这个视角

把 3 条缺失串起来，会浮现一个反共识但很朴素的判断： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**VB 那条 50 行 prompt 的价值不在它的字数多、维度全、考虑细**——这些都只是表面工艺。它真正值钱的是一个**视角**：**让 agent 不去看"我现在该做什么"，而是去看"我过去做的事留下了什么痕迹，这些痕迹能不能反向告诉我我的能力包哪里漏了"**。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

中文叫"**反向审计**"（reverse audit）更贴切——和传统 prompt 工程的方向是**反的**： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

| 范式 | 假设 | 流程 | 适用阶段 |
|------|------|------|---------|
| **传统 prompt 工程** | 我对自己要什么很清楚 | "我给你一段指令，你按指令产出" | 单轮交互 / 短链路 |
| **反向审计 prompt** | agent 链路足够长，我不再清楚自己每一层"应该要什么" | "你看着我过去的产物，告诉我我的指令系统哪里在漏水" | 多 worker / 多 skill / 长链路 |

**为什么是范式变化**：传统 prompt 工程的有效性建立在"我对自己要什么很清楚"这个假设上。当 agent 链路足够长（有 worker/skill/reviewer/validator），你就不再清楚自己每一层"应该要什么"了。这时候你需要的不是更强的 prompt，是一个**能从自己历史里反向发现问题的 agent**。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**VB prompt 在 OpenAI 圈子能打的原因**：他们已经在 Codex 内部把反向链路建好了——skills、sessions、memories、Chronicle、AGENTS.md，五件套齐。中文圈复制 prompt 但没复制这套链路，自然跑空。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**与两年前 CoT 的类比**：CoT 真正起作用的前提是模型已经具备相应的中间推理能力，prompt 只是把那个能力**激活**；模型里没有的东西，prompt 喊破喉咙也喊不出来。**反向审计 prompt 是同一个道理**——它激活的是你 repo 里已经存在的能力链路。链路不在，prompt 只能让 agent 凭空编一份看起来很像审计的清单。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

> 这是与 [[entities/skill-engineering-ai-as-algorithm|Skill 工程化设计：把 Agent 当算法用]] 在"agent 链路是激活对象"维度上的**范式共振**——本文给出的是诊断视角，后者给出的是生产视角。

## 5 行骨架版：把 50 行砍到只剩三个问题

> **扫描我最近 30 次任务的产物、回执、validator 记录、handoff 文件。回答三个问题：**
> 1. 哪几个 skill 本应该被触发但没被触发？证据路径是什么？
> 2. 哪些产物明显"变薄"或"重复出问题"？根因是 skill 没生效、worker 没跑、还是 validator 没拦住？
> 3. 这些证据应该沉淀进 skill description、AGENTS.md、还是新 validator？**给出具体的 patch 文案，不要 generic 建议**。

5 行。三个问题。三件具体动作。 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

**为什么砍得动**（与 VB 50 行逐段对照）： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

| VB 50 行段落 | 5 行版本处理 | 理由 |
|--------------|-------------|------|
| 证据来源声明（前 1/3） | 删 | 你已知道路径（你直接指） |
| 判断标准（中 1/3） | 删 | "要不要建"是 5 行版本读者自己决定的事，不该让 agent 替 |
| 产出格式（后 1/3） | 删 | 5 行版本要的是"哪里漏了"，不是"请你创建这些 skill" |
| 核心视角：让 agent 反向审计能力链路 | **保留** | 整个 5 行版本的灵魂 |

**5 行版本 ≠ VB prompt 的简化版**——它是**另一个 prompt**，专门解决"我手里有一堆 skill 但我不知道哪些在裸跑"。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## 50 行 VB 版 vs 5 行反向审计版能审计什么对比

| 维度 | VB 50 行版 | 5 行反向审计版 |
|------|------------|---------------|
| **主要目的** | 沉淀新 skill / subagent / automation | 诊断已有 skill / worker / validator 是否在跑 |
| **证据基础** | Codex sessions、Memories、Chronicle、已有 skill | 自己的 producer 链路产物 / 回执 / validator 记录 |
| **输出形态** | shortlist + 自动创建高置信项 | 诊断报告 + 具体 patch 文案（**不自动创建**） |
| **需要前置** | Codex 自带历史齐全 | AGENTS.md 有 worker 边界 + 回执在写 |
| **适用对象** | OpenAI 内部用户 / 纯 Codex 用户 | 有自定义 worker / skill / producer 链路的人 |
| **致命缺陷** | 在前置不全的 repo 里会退化成关键词分类器 | 在没有回执链路的 repo 里跑不出任何有效结论 |

**最后一行最关键**——两个 prompt 的失败模式完全不同：VB 是"看起来跑了，其实是凑数"，5 行版本是"直接跑不出来，agent 会明确告诉你没有证据可看"。**后者其实更友好**，因为它主动暴露 producer 链路问题，而不是用一份漂亮的清单帮你盖住。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## 5 行版本的使用时刻（3 种）

| 时刻 | 触发条件 | 期望产出 |
|------|---------|---------|
| **1. 产物质量持续下滑** | 单独看每份还过得去，放一起明显比上个月薄；validator 分数在 70 多分徘徊；reviewer 问题翻来覆去就那几条 | 把"感觉哪里不对但说不清"具象成"这两个 skill 的 description 触发风险评分 80/75，下面是建议的 patch 文案" |
| **2. 刚装了一批新 skill 想验证** | 让 agent 扫最近 30 次任务，看新 skill 实际触发率；装 5 个新 skill 但最近 30 次任务里 4 个一次都没触发 → 不是 skill 不好，是 description 写错了 | 新 skill 触发率清单 + 触发失败的具体 description 字段 |
| **3. 能力交付前自检** | skill 系统要交到别人手里之前，自己跑一遍反向审计，把所有漏的洞补上再交出去 | patch 文案清单（人类筛一道再落到 repo） |

**5 行版本不能解决的事**（诚实摆出）： ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

1. **不能替你写新 skill**——告诉你"这里缺一个评分 worker"，但不会替你写出来。是诊断工具不是生成工具 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
2. **不能在没有回执的 repo 里跑出任何有效结论**——30 天任务里只有 README 和 git log，agent 能看到的最多就是 commit 信息 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
3. **不能替代 reviewer**——reviewer 是单任务实时检查站，5 行版本是跨任务事后诊断。两者解决的根本不是同一个问题 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
4. **跑出来的 patch 文案必须人类筛一道**——作者实测 60% 直接可用 / 30% 改 1-2 词 / 10% 完全 agent 脑补的触发词（"我从来没说过这种话，但它觉得我会说"）^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## 深度分析
### 范式判别：跑空不是 prompt 失效，是"激活对象"缺位

作者实测的跑空里有个细节：Codex 回答并不敷衍——每条候选都配了证据描述和置信度评分，但推荐的全是他已有的 skill，Codex 只字未提它们的存在，只是把 30 天里的高频关键词用 skill / subagent / automation 三种框架重新打包了一遍。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:19-21] 这说明跑空不是模型能力问题——大模型不会拒绝任何看似合理的 prompt，无论前置如何，它总能产出一份"看起来在审计，其实只是关键词重新分类"的清单。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:29-33] 真正缺的是被激活的对象：VB prompt 在 OpenAI 圈能打，是因为 skills、sessions、memories、Chronicle、AGENTS.md 五件套已在 Codex 内部建好；^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:149] 中文圈复制的是字面，没复制"agent 应该会反过来看自己"这个潜在假设。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:224] 这与 CoT 的教训同构：prompt 只是激活器不是能力源，repo 里没有的链路，喊破喉咙也喊不出来。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:151]

### 三条前置的递进结构：坐标系 → 触发信号 → 证据流

三条前置缺失不是并列的 checklist，而是一条证据链的三个层级。第一层是坐标系：AGENTS.md 的 worker 边界给 agent 提供"角色"维度——有它，Codex 才能看出"47 次任务里 12 次本应 reviewer 介入但没介入"这种结构性缺位；没有它，蒸馏结果只剩"都是写文档""都是改测试"这类表面相似性。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:58-60] 第二层是触发信号：Codex 初始只读 skill 的 name、description 和路径，且初始列表有约 8000 字符的上下文预算，skill 一多 description 会被压缩甚至省略——触发完全押在它上面。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:66] 这直接架空了"extend existing instead of duplicating"的假设：一半 skill 长着"A skill for X tasks"式废话 description 时，Codex 根本看不见它们，只能当作不存在地开一份新候选。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:92-94] 第三层是证据流：sessions、Memories、Chronicle 是 Codex 自动写的，"证据默认存在"只在纯 Codex 语境里成立；自定义 worker/reviewer/validator/handoff 链路 Codex 一概看不见，而很多人手里这套链路根本没在写结构化回执。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:100-104] 没有回执，agent 只能看到"这件事发生过几次"，看不到"这件事每次都有同样的瑕疵"。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:135]

修复成本也不对称：AGENTS.md 和 skill description 是一次性投入，producer 链路写回执却要求执行链路每次任务都坚持写，是三条里最难补的——应最早动工。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:137]

### 砍三留一的蒸馏逻辑：5 行版本为什么是"另一个 prompt"

把 50 行砍到 5 行，本质是逐段识别"哪些指令依赖作者语境的默认前置"。前 1/3 证据来源声明在 VB 语境里必要，因为 Codex 不知道你有 Chronicle；在你自己的 repo 里路径是你直接指的，冗余。中 1/3 判断标准的功能是让 Codex 自主决定什么值得 package——而反向审计里"要不要建"是读者看完报告后自己做的决定权，不该外包给 agent。后 1/3 产出格式把创建动作交给 agent 收口，5 行版本则把"创建"交还人类、agent 只负责诊断。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:173-177] 三段全删后留下的是唯一不依赖内部前置的东西：反向扫描产物、回执、validator 记录并回答三个问题。所以 5 行版本不是简化版，是另一个 prompt——专门解决"我手里有一堆 skill 但我不知道哪些在裸跑"。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:179] 蒸馏方法论：压缩 prompt 的单位不是字数而是语境假设——每删一段，先问"这段依赖的默认前置在我 repo 里存在吗"。

### 失败模式的不对称性：响亮失败优于静默失败

两个 prompt 最关键的差异在失败方式。VB 50 行版的失败是静默的："看起来跑了，其实是凑数"——形式完整的清单掩盖了前置缺失。5 行版的失败是响亮的："直接跑不出来，agent 会明确告诉你没有证据可看"——后者更友好，因为它主动暴露 producer 链路有问题，而不是帮你盖住。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:192] 硬约束同源：30 天任务里只有 README 和 git log 时，没有任何 validator 评分、status 字段或失败标记，agent 能看到的最多是 commit 信息。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:208] 跑通后的质量分布：实测 patch 文案约 60% 直接可用、30% 改 1-2 词、10% 是 agent 脑补的触发词——人类筛一道不能省，否则只是把一个不准的 description 换成另一个不准的。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:212] 与 reviewer 的分工：reviewer 是单任务实时检查站，5 行版本是跨任务事后诊断，判断永远晚一拍；但当成"reviewer 规则是否覆盖所有该覆盖失败模式"的体检工具刚好对位。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:210]

### 边界与开放问题：agent 自评还剩什么没解决

作者给范式转换画了界线："prompt 写得越好 agent 越聪明"在单轮交互里非常有效，但 agent 链路长起来后边际收益快速衰减——更精巧的 prompt 补救不了没有 worker 边界的 AGENTS.md、description 稀烂的 skill 库，更不能从不写回执的 producer 链路里凭空读出问题。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:218] 5 行版本的定位因此是过渡工具：等 skill、AGENTS.md、回执链路都齐了，VB 的 50 行才真正发挥威力；在那之前 5 行够用。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:226] agent 自评还有三个未解问题：自评频率多高、自评和 reviewer 怎么切割职责、自评产出的 patch 要不要再过一层人类 review。^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md:228] 结合 60/30/10 的实测比例，本文的立场是"半自动化"——诊断交给 agent，判断和落盘留在人类手里。

---

## 实践启示

1. **不要复制粘贴 VB 50 行 prompt**——前置缺失会让它退化成关键词分类器。先审计自己的 repo 是否满足 3 条前置（worker 边界 / 触发词 description / producer 回执） ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
2. **先修 AGENTS.md**——加 worker 边界（明确角色分工）比写 50 条 skill 更基础 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
3. **description 是触发的全部**——把"装了但没用"的 skill 优先重写（用"用户会真的说的话"作为触发词 + 写清不适用范围） ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
4. **结构化回执是反向审计的基石**——每条任务都应该有 STATUS / VALIDATOR_SCORE / NEXT 三个字段，不只是 git log ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
5. **5 行版本是诊断起点**——不要期望跑完就有 3 个新 skill 装好；它告诉你"哪里漏了"，创建动作交给人类 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
6. **人类筛 patch 文案**——60/30/10% 比例是经验值，agent 生成的触发词 10% 是幻觉 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
7. **范式转换的边界**——传统 prompt 工程在单轮交互中仍有效；只有 agent 链路长起来后，反向审计才显示出边际收益 ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]

## 相关实体

- **同 skill description / 触发信号**：
  - [[entities/agent-skill-writing-advanced|Agent Skill 进阶模式与治理]]（description + name + 触发机制）
  - [[entities/skill-design-patterns|Skill 设计模式]]（5 种核心模式 + 1 特殊模式）
  - [[entities/anthropic-14-skill-patterns-best-practices|Anthropic 官方技能最佳实践 14 模式]]（5 类设计模式）
  - [[entities/ai-skill-evolution-framework|AI Skill Evolution Framework]]（skill 评估与度量）
  - [[entities/anthropic-google-agent-skills-design-patterns|Anthropic+Google Agent Skills 设计模式]]
- **同 Codex / OpenAI**：
  - [[entities/codex-goal-agent-runtime|Codex Goal 代理运行时]]
  - [[entities/codex-goal-six-hour-run|Codex Goal 六小时运行]]
  - [[entities/codex-context-engineering-lastwhisper-thinking-in-context|Codex 上下文工程]]
  - [[entities/openai-codex-jasonliu-maxxing-playbook|OpenAI Codex JasonLiu maxxing 攻略]]
  - [[entities/gpt54-codex-interconnects|GPT-5.4 Codex Interconnects]]
- **同 AGENTS.md / 角色边界**：
  - [[entities/agent-reliability-engineering-skillify-continuous-improvement|Agent 可靠性工程与持续改进]]
  - [[entities/skill-engineering-ai-as-algorithm|Skill 工程化设计：把 Agent 当算法用]]
- **同 prompt 工程 / 范式**：
  - [[entities/claude-managed-agents|Claude Managed Agents]]（prompt 工程的边界探索）
  - [[entities/ai-powered-honeypots-turning-the-tables-on-malicious-ai-agents|AI 蜜罐：对抗 AI 智能体]]
- [[moc/wiki-pending-concepts-roadmap|MOC]]

→ [[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt|原文存档]] ^[raw/articles/ai-native-software-engineering-codex-reverse-audit-5-line-prompt.md]
