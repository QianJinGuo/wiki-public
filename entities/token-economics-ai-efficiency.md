---

title: "Token 经济学与 AI 效率"
created: 2026-04-30
updated: 2026-12-06
type: entity
tags: [token-economics, ai-productivity, model-routing, enterprise-ai, ai-pricing, harness, inference-optimization]
sources:
  - raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24
review_value: 8
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Token 经济学与 AI 效率

## 核心命题
AI 上半场卷"能不能用"，下半场卷"用得值不值"。当模型可用性不再稀缺，焦点从智力上限转向 Token 效率（Token Efficiency = AI 时代的投入产出比）。Token 经济学的核心问题：每消耗一个 Token 能创造多大的价值？ ^[raw/articles/token-economics-ai-efficiency.md:48-53]
## Token 形式主义的陷阱
| 现象 | 本质 |
|------|------|
| 烧 Token 越多越受尊敬 | 衡量产出而非消耗 |
| 所有任务默认最强模型 | 杀鸡用牛刀 |
| Token 成本公司享、产出个人享 | 免费食堂效应 → 浪费 |
| Token 数十倍增长无核算 | 缺乏投入产出评估 |
**根源**：指标被当作目标本身 → 工具变成表演（与代码行数比、KPI 挟持无异）。^[raw/articles/tencent-token-economics-ai-productivity.md]


## Token 效率三种工程方案
### 1. 任务分级
不同任务天然适合不同规格的模型。一句翻译和一次医疗诊断不应使用同一档模型。做好任务分级，即可带来投入产出效率提升。 ^[raw/articles/token-economics-ai-efficiency.md:56-57]

### 2. 积分价格信号
**痛点**：模型输入/输出价格不同、缓存命中/未命中价格不同，多币种复杂性高。^[raw/articles/tencent-token-economics-ai-productivity.md]

**解决**：积分制（Credits/Points）作为内部结算货币——用户购买的不是 Token 量，而是一套标准化积分。不同模型对应不同积分；复杂任务消耗更多，简单任务消耗更少。 ^[raw/articles/token-economics-ai-efficiency.md:58-61]
**类产品**：CodeBuddy、WorkBuddy、Cursor、Manus、Lovart^[raw/articles/tencent-token-economics-ai-productivity.md]

**价值**：

- 屏蔽多币种复杂性，用户感知成本简化
- 让用户认识到"智能是有层次的"——省钱只是附带结果
- 差异化的分层定价变成用户可感知的产品机制

### 3. 模型自动路由
**理念**：用户不该在每次提问前判断"这值不值得用前沿模型"——AI 应用应自动完成这件事。^[raw/articles/tencent-token-economics-ai-productivity.md]

**实践**：腾讯 CodeBuddy auto 模式^[raw/articles/tencent-token-economics-ai-productivity.md]


- 代码补全 → 小模型
- 解释和生成 → 中等模型
- 复杂规划、疑难问题 → 前沿模型
**经济基础**：不同模型定价分化明显（前沿模型贵 vs 擅长执行的模型价格低至接近免费），路由节约空间大。 ^[raw/articles/token-economics-ai-efficiency.md:65-65]

## 前置条件：使用者 AI 素养
| 机制 | 依赖方 |
|------|--------|
| 模型路由（Harness Engineering） | 产品侧工程 |
| 任务分级 | 用户自己的判断力——需要理解模型能力边界 |
| 上下文质量 | 用户提供的上下文是否与任务相关，影响产出质量 + 积分消耗 |
AI 产品和用户能力必须共同成长，才能让 Token 效率真正落地。^[raw/articles/tencent-token-economics-ai-productivity.md]


## AI 普惠三层路径
### 个人层
十亿用户级产品不可能用最贵 AI。国民级产品接入 AI 自然走向小尺寸模型——这是普惠和智能的最优解。 ^[raw/articles/token-economics-ai-efficiency.md:76-77]

### 组织层（中小企业）
中小企业是 Token 经济学最值得关注的主体：^[raw/articles/tencent-token-economics-ai-productivity.md]


- 没有海量 Token 预算，试错空间有限
- 需要"月月算得过账、事事能办到位"的可靠助手
- 需要可承担 + 可预期 + 可控制的 AI 投入

### 社会层
Token 成为新的社会资源（类似电力、带宽、公路），需要：^[raw/articles/tencent-token-economics-ai-productivity.md]


- 分层调度体系
- 合理分配的计价评估基础设施
- 从个人咨询 → 组织业务闭环 → 社会算力资源调配的完整链条

## 深度分析

### Token：AI 经济价值的基本计量单位
Token 经济学的第一块基石，是把 Token 确立为衡量 AI 投入与产出的基本计量单位。黄仁勋在 GTC 上的说法——年薪 50 万美元的工程师若用不掉 25 万美元的 Token 会深感不安——第一次把 Token 消耗与人力成本放进同一张账单，暗示 AI 投入应像人力成本一样被严肃核算。Meta 则把这种逻辑推到极端：内部 Token 消耗排行榜让"烧得多"变成荣誉，Token Maxing 一度成为员工竞逐的非官方头衔。消耗崇拜有其阶段合理性——企业早期需要员工尽快建立与 AI 的协作习惯、找到真正产生价值的场景——但当激进转型的大企业从"放开用"退回成本核算桌前，真正的问题随之暴露：这么多 Token 烧下去，到底有多少转化成了真实的生产力？Token 经济学要补上的正是这张账单的右栏：一个 Token 值多少钱、该怎么花、由谁付、付了值不值。它同时把评判尺度从消耗量扭回产出侧——工作真正辅助人办成了多少事，才是衡量 Token 效率的尺度，而不是 Token 的消耗量。 ^[raw/articles/token-economics-ai-efficiency.md:18-25] ^[raw/articles/token-economics-ai-efficiency.md:39-40]

### 效率门槛：AI 普惠的临界条件
AI 能否从少数人的高端工具扩散为人人可用的生产力，不取决于最强模型的智力上限，而取决于单位智能成本能否降到具体场景的可承受线以下。个人层的门槛最直观：十亿用户量级的产品每天承接数以百亿计的简单请求，若交给最贵的前沿模型，账面成本会膨胀到任何一家公司都承担不起的量级；因此国民级产品接入 AI 时自然走向小尺寸模型构成的完整谱系——这不是能力上的妥协，而是普惠与智能的最优解。组织层的门槛是账单可预期：中小企业没有海量 Token 预算，每一次账单跳涨都直接侵蚀经营利润，它们需要的是"月月算得过账、事事能办到位"的可靠助手，而非一夜写完五千行代码的英雄主义工具。社会层的门槛则是计量基础设施：当 Token 像电力、带宽、公路一样成为被分层调度的社会资源，必须先建立投入产出的计价评估体系，AI 才可能从前沿技术变成真正的社会生产力。 ^[raw/articles/token-economics-ai-efficiency.md:76-82]

### 三种工程方案：认知、评估与执行的一体化
工程圈提升 Token 效率的实践可以归纳为认知、评估、执行三个互补环节。任务分级是认知层：一句翻译和一次医疗诊断不应使用同一档模型，承认"不同任务天然适合不同规格的模型"本身就是效率的起点。积分制是评估层：模型输入/输出价格不同、缓存命中与否价格不同，让普通用户逐一理解多币种成本的心智负担过高；积分作为标准化内部结算货币，像欧元区统一货币免去逐次比较汇率那样屏蔽复杂性，把差异化的分层定价变成用户可感知的产品机制——其更大的意义在于让用户感受到智能是有层次的，省钱只是附带结果。模型路由是执行层：用户不该被逼着在每次提问前判断这题值不值得动用前沿模型，AI 应用应按任务特征自动分发——代码补全交给小模型，解释和生成用中等模型，复杂规划和疑难问题才动用前沿模型。路由之所以有巨大节约空间，是因为模型定价分化明显：前沿模型贵，而擅长执行的模型价格低到接近免费。三者构成闭环，缺一环 Token 效率都难以落地。 ^[raw/articles/token-economics-ai-efficiency.md:55-66]

### AI 素养：效率体系的人类前提
三种方案解决的是供给侧的工程问题，而这套体系真正的瓶颈在需求侧的人。任务分级无法完全由产品代劳——哪些任务该交给哪一档模型，依赖用户自己对模型能力边界的理解；上下文质量同样取决于使用者：只提供与当前任务相关的信息，还是让模型在系统里自行搜索拼凑，不仅影响产出质量，还直接放大积分消耗。更深一层，当下市场仍存在巨大认知鸿沟：前沿用户已经在指挥多个智能体协同干活，多数人还停留在和 AI 聊天的阶段，此时一刀切压缩消耗反而有害——市场教育阶段各方都要承担烧 Token 的学习成本，关键是烧完之后能否沉淀出一套可复用的效率方案。因此 AI 产品和用户能力必须共同成长：路由工程降低执行门槛，素养积累补齐判断门槛，两者同步推进，Token 效率才能从账面优化变成真实的生产力跃迁。 ^[raw/articles/token-economics-ai-efficiency.md:54-67]

## 实践启示
### 对企业的建议
1. **建立 Token 投入产出核算机制**：区分哪些 Token 消耗带来真实生产力提升，哪些是默认最强模型造成的浪费。企业需要回答"这么多 Token 烧下去，有多少转化成了真实生产力"。
2. **采用积分制或内部结算货币**：让使用者感知智能是有层次的，简单任务用便宜模型，把预算留给真正需要前沿模型的复杂场景。价格信号比强制限制更有效。
3. **配置模型自动路由能力**：让 AI 应用根据任务特征自动选择合适档位模型，降低用户的认知负担和使用门槛。

### 对 AI 产品设计者的建议
1. **积分制作为核心产品机制**：积分制不只是计费方式，更是教育用户理解"智能有层次"的工具。产品设计应让用户无感地完成正确的资源分配决策。
2. **任务分级能力的显性化**：帮助用户理解不同任务应该用不同规格的模型，这本身是 AI 素养教育的一部分。
3. **Auto 模式作为默认选项**：模型自动路由应该成为默认行为而非需要用户手动配置的高级功能。

### 对个人使用者的建议
1. **培养任务分级意识**：理解哪些任务适合用简单模型（代码补全、注释生成），哪些需要前沿模型（复杂规划、疑难问题），避免杀鸡用牛刀。
2. **优化上下文质量**：只提供与当前任务相关的上下文信息，减少模型在无关信息中搜索的 Token 消耗。
3. **从追求 Token 消耗转向追求产出**：衡量自己的标准是"用 AI 办成了什么事"，而不是"烧了多少 Token"。

### 对 Harness Engineering 实践者的建议
1. **Token 效率是确定性产出的核心维度**：让 AI 产出可预期、可衡量、可持续，Token 效率是其中重要指标。
2. **模型路由是工程落地的关键**：认知层面建立任务分级评估体系后，需要通过路由工程在执行层落地。
3. **关注使用者 AI 素养的同步提升**：再好的路由机制也需要用户具备基本的模型能力认知作为前提。

## 新增维度（2026-08-24 SUPP：Token 市场黑箱 / 缓存锁定 / 订阅经济学）
> 来源：InfoQ 编译 Pi 核心贡献者 Armin Ronacher 与 Ben Vinegar 播客对谈（v=6 c=7 v×c=42）。补充 token 经济学中「效率/定价」之外的「市场结构与锁定」维度。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]

### Token 市场透明度黑箱
购买 token 时模型的量化程度（可能是 1.5 bit 的 DeepSeek 冒充 Flash）、实际版本、是否掺了别的模型用于训练、计费方式全都不透明——「买 token 像买毒品，不知道拿到的是什么」。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]
类比：在亚马逊花 50 美元买 10TB SSD，拆开发现是改过的 USB 控制器，报告自己有 10TB 实际只有几个 GB 在互相覆盖。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]

### 缓存锁定：不透明、不可迁移的基础设施勒索
切换模型时需从头重建缓存、重新消耗大量 token 恢复会话；缓存如何匹配、保留多久、命中和未命中如何计费全由提供商决定，依赖对方模型版本与推理系统，既不透明也无法随会话迁移。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]
Anthropic 是唯一让用户真正为缓存付费的公司；非 OpenAI 的转售方（如 OpenRouter 卖 token 的公司）可能故意破坏缓存命中率，因为非缓存计费对其更有利。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]

### 提供商基础设施级锁定
OpenAI 的多 agent 提示词直接加密，主 Agent 发给子 Agent 的 prompt 只能在 OpenAI 平台内部解密，无法跨平台编排——这是整个基础设施层面的锁定（不只是工作流）。新版本模型正快速抛弃「会话可移植性」，生态割据逼近当年 Apple/Google/Microsoft 的局面。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]

### 订阅经济掩盖真实成本 + token 转售黑市
Steve Yegge 为游戏项目开 12 个订阅，按真实 token 价格折算每月约 9 万美元、一年近 100 万美元，但项目年收入覆盖不了——低价订阅掩盖了 AI 真实成本，放大对 AI 生产力与商业价值的误判。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]
只要存在补贴订阅，就有人套利：token 转售黑市（约 1 万个 OpenCode 账号被打包转售）；洋葱式商业关系（产品公司→路由器→推理服务商三层嵌套，各层分利润），类似 Spotify 与音乐厂牌——「你得学会卖爆米花」。^[raw/articles/armin-ronacher-ben-vinegar-token-blackbox-harness-lockin-infoq-2026-08-24.md]

## 相关主题
- [[concepts/inference-optimization]] — 推理优化是 Token 效率的工程基础
- [[entities/harness-engineering-long-term-agent-tasks]] — Harness Engineering 让 AI 产出可预期、可衡量、可持续
- [[entities/context-window-management]] — 上下文管理影响 Token 消耗质量
- [[raw/articles/tencent-token-economics-ai-productivity.md|原文存档]]

## 相关实体
- [[entities/github-token-efficiency-agentic-workflows|Improving token efficiency in GitHub Agentic Workflows]]
- [[entities/github-agentic-token-efficiency|Token Efficiency]]
- [[entities/yumanju-ai-full-flow-efficiency|柚漫剧 AI 全流程提效拆解]]

→ [[raw/articles/token-economics-ai-efficiency.md|原文存档]]