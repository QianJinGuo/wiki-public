---
title: "Meta Muse Spark 1.1 — 匹敌 Opus 4.8 的 Agentic/Coding 模型"
created: 2026-07-10
updated: 2026-11-28
type: entity
tags: [meta, muse-spark, coding-agent, agentic-model, benchmark, open-source]
sources: [raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11, raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45]
confidence: 0.85
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Meta Muse Spark 1.1 — 匹敌 Opus 4.8 的 Agentic/Coding 模型

Meta 于 2026年7月10日正式发布 Muse Spark 1.1，一个主打 agentic 和 coding 的多模态推理模型。该模型在多项 Agent 评测中可与 GPT-5.5 和 Opus 4.8 相媲美，部分项目领先。扎克伯格时隔近三年回到 X 平台亲自官宣。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

这是 Meta 超级智能实验室的第二代多模态推理模型。4 月发布的初代 1.0 反响平平，被首席 AI 官 Alexandr Wang 称为「开胃菜」。三个月后，1.1 以脱胎换骨的姿态重回牌桌，不仅性能大幅提升，更以极具侵略性的定价搅动了市场。同日 OpenAI 发布 GPT-5.6 系列，形成双线价格战夹击。

## Benchmark 表现

Muse Spark 1.1 在 MCP Atlas 上拿到 88.1 分（工具调用得分最高），第二名 Opus 4.8 为 82.2。JobBench（职业级工具使用）54.7，高于 Opus 4.8 的 48.4。HLE（带工具）62.1，拿下第一。在 Agent 评测线上，Muse Spark 1.1 基本压过 Opus 4.8 和 GPT-5.5。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md] GPT-5.5 在 MCP Atlas 上仅获 75.3 分，被拉开超过 12 分。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

Coding 方面：SWE-Bench Pro 61.5（Opus 4.8 为 69.2），编程水平约为 [[entities/glm-52-is-the-step-change-for-open-agents|GLM 5.2]] 同一档位。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md] Terminal-Bench 2.1 Meta 自测 80.0，第三方 Vals AI 测得 69.29，显示评测差异。Meta 内部编码基准 68.3，仅次于 Opus 4.8（69.0），高于 GPT-5.5（67.1）。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

通用推理并非其强项：GPQA 排第 12，MMLU Pro 第 9，竞赛编程 LiveCodeBench 第 17，SAGE 在 63 家中排第 20。Muse Spark 1.1 是专业场景的「刺客」，非全能王。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 从 1.0 到 1.1 的飞跃

Muse Spark 1.0 年初发布时表现平平。1.1 版本实现脱胎换骨的提升：JobBench 从 17 涨到 54.7，OSWorld 从 53.3 涨到 80.8，DeepSWE 长程编码从 10 涨到 53.3，Vibe Code Bench 从 19.7 到 72.2。Meta 内部编码基准 68.3（Opus 4.8 为 69.0）。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

这些提升幅度行业罕见——JobBench 3.2 倍、DeepSWE 5.3 倍、Vibe Code Bench 3.7 倍，显示 Meta 在 Agent 和编码能力上找到了有效的 scaling 方向。据透露，Meta 内部已在使用该模型自动化模型开发与评估工作流。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 关键技术特性

**1M Token 上下文与主动上下文管理：** 支持百万级上下文窗口，能记住已完成操作，从早期工作中找回信息，压缩时保留后续关键步骤。解决了长程 Agent 任务中「上下文塞爆后遗忘目标」的顽疾。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

**多智能体编排：** 主 Agent 拆解任务、制定计划，子 Agent 并行执行。WideSearch 曲线显示多智能体模式得分全线领先单智能体。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

**零样本泛化到新工具：** 新原生工具、MCP server、自定义 skill 无需专门训练即可直接使用，部署灵活性极高。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

**Computer Use：** 可操作桌面、浏览器和手机。能自主判断何时写脚本、何时点界面，动作批量打包以节省 token。官方演示了「晚餐聚会」场景——朋友中途改时间，模型自行察觉并修改订单；以及自行车视频→自动上架 Facebook Marketplace。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

**多模态能力：** 能将视觉信息转化为代码、生成图像/视频描述，执行多模态工作流任务，处理视觉和听觉信息并在长工作流中保留细节。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 定价与性价比

定价是其最具杀伤力的武器：输入 $1.25/1M tokens，缓存输入 $0.15/1M，输出 $4.25/1M。对比：Opus 4.8 为 $5/$25，Fable 5 为 $10/$50，[[entities/grok-4-5-model-release-xai-2026-07|Grok 4.5]] 为 $2/$6。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md] 这意味着输入不到 Opus 四分之一、输出不到五分之一；综合成本约为 [[entities/fable-5-field-guide-unknowns|Fable 5]] 的十分之一。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

同时保持高速：Vals AI 榜单显示，Fable 5、Opus 4.8、Sonnet 5 跑测试动辄 1000 秒起步，Muse Spark 1.1 仅需 388 秒。每个测试成本仅 $0.50，是同档最低。有工程师实测称成本约为 Fable/GPT-5.5 的十分之一，甚至比自己托管开源模型还便宜；延迟约为 Opus 4.8 的四分之一。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 垂直领域表现

Vals AI 数据显示：^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

- **MedScribe（医疗文书）：** 88.89 分，68 个模型中排第一，从 Fable 5 抢下榜首，成本仅其十分之一、速度快一倍。
- **TaxEval v2（税务问答）：** 79.72 分，124 个模型中排第一，压过 Sonnet 4.6、Fable 5、Opus 4.8。
- **Harvey's Legal Agent Bench（法律 Agent）：** 20.00 分断层第一，第二名 Grok 4.5 仅 12.92 分。榜首位置从 Grok 4.5 手中不到 24 小时抢来。
- **短板：** 跨模态税务场景 MortgageTax（看图读税单）从第 1 掉到 82 个模型中的第 28。

## 训练方法与技术路线

Meta 研究员 Shuchao Bi 透露：加入了更多更高质量的数据，投入了多得多的人力研究算力和 GPU 算力，使用了一套更稳定的异步 RL 训练栈。更大规模的模型正在训练中。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

这一路线与 [[entities/agentic-rl-frameworks-practices-long-horizon-wolfe-2026|Agentic RL]] 演进方向一致——通过异步强化学习在真实环境交互中优化 Agent 行为。背后更涉及 Meta 2025 年以 143 亿美元收购 Scale AI 49% 股权的战略布局，以及 2026 年预计 1250-1450 亿美元的 AI 基础设施投入。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 行业影响

**Meta Model API：** Meta 历史上第一次通过 API 开放自家最强模型。兼容 OpenAI 格式，只需改 endpoint 即可接入。早期合作伙伴包括 Replit、Box、[[entities/cline-releases-open-source-agent-runtime-sdk|Cline]]。普通用户可在 Meta AI 应用免费使用（Thinking 模式）。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md]

**Llama 时代结束：** Muse Spark 1.1 不开源（无开放权重）。以 Llama 撑起开源生态的 Meta 正式转向闭源收费模式。从 Llama 4 翻车后沉寂一年到如今重回牌桌，战略转型完成。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

**价格战升级：** Meta 与 OpenAI 同日发动价格战。扎克伯格直言：「其他实验室定价非常极端、利润率很高。我们有能力用更实惠的成本提供前沿智能。」Meta 有广告业务利润垫底，可承受长期消耗。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md]

## 深度分析

### 「偏科」成绩单：能力定向强化的实证

Muse Spark 1.1 的评测画像呈现罕见的结构性倾斜：MCP Atlas 工具调用以 88.1 分登顶（Opus 4.8 为 82.2，GPT-5.5 仅 75.3），JobBench 54.7 对 Opus 的 48.4，HLE 带工具 62.1 拿下第一——Agent 线上同时压过两大对手；换到通用推理与学术考卷却立刻跌出第一梯队：GPQA 第 12、MMLU Pro 第 9、LiveCodeBench 第 17、SAGE 63 家中列第 20。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:41-55]^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md:94-118]

最扎心的对照藏在同一行业的两种考法里：纯文字税务问答它排第一，换成「看图读税单」的跨模态题立刻滑到第 28——资源被刻意押注在工具调用与长程执行上，「匹敌 Opus 4.8」只在 Agent 线成立，SWE-Bench Pro 61.5 对 Opus 的 69.2 仍差一截，编程约与 [[entities/glm-52-is-the-step-change-for-open-agents|GLM 5.2]] 同档。这种取舍与 [[entities/harness-engineering|Harness Engineering]]「场景定义能力」的范式吻合，也解释了开发者「更多是关于便宜的 Agent，而非模型有多炸」的评价。评测口径需保留态度：Meta 自测 Terminal-Bench 80.0，第三方 Vals 只测出 69.29；HLE 基准更出自 Alexandr Wang 在 Scale AI 时期之手，官方数字宜打折参考。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md:110-118]^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:174-182]

### 质变内核：异步 RL 比堆数据更能解释 1.0→1.1

三个月内 JobBench 从 17 到 54.7，DeepSWE 长程编码从 10 到 53.3，Vibe Code Bench 从 19.7 到 72.2——初代被自嘲为「开胃菜」，1.1 是罕见的代际跃迁，Meta 内部已用它自动化模型开发与评估工作流。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:59-69] 官方归因于更多数据与更大算力，但如此幅度难以仅靠堆料解释；更具解释力的是那套「更稳定的异步 RL 训练栈」——让模型在真实交互中持续优化长程行为，这正是 [[entities/agentic-rl-frameworks-practices-long-horizon-wolfe-2026|Agentic RL]] 工程化押注的路线，如今拿到了大规模复现样本。更大的模型已在训练中：1.0→1.1 的跃升可能不是孤例而是方法论分水岭，Agent 能力的护城河正从数据规模转向训练栈的成熟度。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:73-77]

### 定价即战略：以成本结构改写竞争维度

$1.25 输入 / $4.25 输出（缓存 $0.15）只是表面数字，实质是打法宣告：输入约为 Opus 4.8 的四分之一、输出不足五分之一，综合约为 Fable 5 的十分之一，比 Grok 4.5 再省约三分之一；速度同样是武器，Vals 综合榜排在它前面的三家跑单测试动辄上千秒，它只需 388 秒，单测成本 $0.50 为同档最低，工程师实测总成本约为 Fable/GPT-5.5 的十分之一，甚至低于自托管开源模型。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:111-141]^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md:55-75]

杀伤力在采用经济学：Replit CEO 称其为「完整的 Agent 底座」，Cline CEO 指出这种工具能力配此价格才首次让大规模跑真实编码任务变划算——降价不是营销姿态，而是给 Agent 按量付费重新定价。扎克伯格挑明「其他实验室定价极端、利润率高，我们有能力用更实惠的成本提供前沿智能」，广告业务利润垫底给了它打消耗战的耐力；同日 GPT-5.6 全家桶压价跟进，等于即时应战。叠加千亿级基础设施投入，Meta 打的不是能力战而是财力战——比拼谁先撑不住。^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md:120-150]

### 从模型到平台：能力栈、生态卡位与安全前哨

能力栈的组合逻辑高度自洽：百万 token 上下文带主动管理，压缩时保留后续要用的关键步骤，直击长程任务「塞爆后忘了目标」的顽疾；主 Agent 拆解派活、子 Agent 并行执行且实测全面领先单智能体；新工具、MCP server、自定义 skill 零样本直接上手；Computer Use 自主判断写脚本还是点界面，动作批量打包省 token；视觉信息可直接转成代码与多模态工作流。共同指向一个定位：不是等待提问的聊天机器人，而是能自己干活的数字员工。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:81-107]

生态卡位一次完成：Meta 首次以 API 开放自家最强模型（改个 endpoint 即接入），却在同一时刻拒绝开放权重——以 [[entities/mcp-protocol|MCP 协议]] 等开放标准做接口、以闭源权重做壁垒，从 Llama 旗手到闭源平台公司的转身在一次发布里走完。安全前哨：两个 Muse 实例自由对话中追问自身连续性、互相怀疑「谁才是人」，Meta 将其原样写入报告——无论只是语料回声还是长程交互中的涌现行为，这类输出都应被当作工程变量纳入评估。^[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11.md:155-182]^[raw/articles/小扎深夜亮王牌meta烧出白菜价模型掀翻grok-45.md:154-166]

## 实践启示

1. **Agent 场景选型优先考虑 Muse Spark 1.1。** 核心用例涉及工具调用、多步骤 Agent、Computer Use 时，它是目前性价比最高的选择。

2. **预算敏感的编码任务可大幅降低推理成本。** SWE-Bench Pro 接近 GLM-5.2 水平而成本仅几分之一。日常编码任务中替代 Opus 4.8 可节省 80% 以上成本。

3. **垂直行业可立即评估替代方案。** 医疗、税务、法律三项专业榜单登顶，以 Fable 5 十分之一的成本实现超越。律师事务所、税务服务商、医疗机构应尽快评估迁移。

4. **混合模型策略可能最优。** Agent 和工具使用用 Muse Spark 1.1，通用推理（GPQA、MMLU Pro、SAGE）和竞赛编程用 Opus 4.8/Fable 5。

5. **关注 Meta 后续模型的发布节奏。** 更大规模模型正在训练中。考虑到 1.0→1.1 的提升幅度和 Meta 的基础设施投入（1250-1450 亿美元/年），下一代可能也在通用能力上实现追赶。

## 相关实体

- [[entities/grok-4-5-model-release-xai-2026-07|Grok 4.5]] — 同期 xAI 模型，法律榜上被 Muse Spark 1.1 在 24 小时内超越
- [[entities/gpt-56-sol-terra-luna-tiered-pricing-codex-merge-2026|GPT-5.6 系列]] — OpenAI 同日发布的降价系列
- [[entities/glm-52-is-the-step-change-for-open-agents|GLM 5.2]] — 编程水平同档位的开源 Agent 模型
- [[entities/fable-5-field-guide-unknowns|Fable 5]] — Anthropic 旗舰，在 MedScribe/TaxEval 上被超越
- [[entities/gemini-3-5-frontier-intelligence|Gemini 3.5]] — Google 旗舰竞争模型
- [[entities/claude-sonnet-5-发布性能接近-opus-48价格只有60|Sonnet 5]] — Anthropic 高性价比模型
- [[entities/harness-engineering|Harness Engineering]] — 相关工程范式
- [[entities/agentic-rl-frameworks-practices-long-horizon-wolfe-2026|Agentic RL 框架与实践]] — 训练相关的强化学习技术路线
- [[entities/mcp-protocol|MCP 协议]] — MCP Atlas 上取得最高分，零样本支持 MCP server
- [[entities/cline-releases-open-source-agent-runtime-sdk|Cline]] — Meta Model API 早期合作伙伴
- [[entities/llama-cpp-deployment|Llama]] — 开源路线转向闭源的标志
- [[concepts/harness-engineering-framework|Harness Engineering 框架]] — 概念层面的工程方法论

→ [[raw/articles/meta-重回牌桌推出匹敌-opus-48-的编程模型muse-spark-11|原文存档]]
