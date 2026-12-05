---

title: "Stripe Agent 经济基础设施 5 套图谱：MPP + Link + Projects + Metronome/Tempo + Radar"
created: 2026-06-05
updated: 2026-12-03
type: entity
tags: [stripe, agent-economy, machine-payment-protocol, agent-wallet, vibe-deploying, token-billing, usage-based-billing, streaming-payments, token-theft, stablecoin, tempo, metronome, radar, fintech, emily-sands, shensiq, foundation-infrastructure]
sources: [raw/articles/stripe-agent-economic-infrastructure-emily-sands]
review_value: 9
review_confidence: 8
summary: Emily Sands（Stripe 高管）2026-06-04 提出 agent 是新经济主体框架：5 套基础设施全面上线（MPP 机器支付协议 + Link Agent 钱包 2.5 亿用户 + Stripe Projects vibe-deploying + Metronome+Tempo 流式支付 + Radar 防 token 盗窃）。战略目标：把 agent 经济基础设施层锁定
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Stripe Agent 经济基础设施 5 套图谱

> 原文存档：[[raw/articles/stripe-agent-economic-infrastructure-emily-sands|原文存档]]

Emily Sands（Stripe 高管）2026-06-04 发表于 X（45.8K 次浏览，整理：深思圈 2026-06-05）——提出 **"agent 是互联网的新经济主体"** 框架。Stripe 5 套基础设施全面上线：**MPP（机器支付协议）+ Link Agent 钱包（2.5 亿用户）+ Stripe Projects（vibe-deploying）+ Metronome + Tempo（流式支付）+ Radar（防 token 盗窃）**。战略目标：把整个 agent 经济的基础设施层**锁定**，如同当年锁定互联网支付。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 核心框架：Agent 是新经济主体

> "**互联网上出现了新的经济主体。它叫 Agent**。"

**与"AI 基础设施"叙事的差异**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **大多数叙事**：聚焦"AI 帮你做事"——你付钱，AI 处理任务
- **Emily 的角度**：**agent 本身正在成为买家和建造者**——在互联网上独立行动

**核心场景**：你的 AI agent 收到你的指令，**自己去订阅一个数据服务，用自己的钱包付钱，调用 API，完成任务**。整个过程你不用点任何按钮。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**关键含义**：要给一个新的经济主体建配套基础设施，**支付、钱包、部署、计费、防欺诈，全套都得重来一遍**。现有的这些基础设施都是假设人类是终端用户建的。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 5 套基础设施图谱

| # | 产品 | 解决的问题 | 类别 | 关键特性 |
|---|------|------------|------|----------|
| 1 | **MPP**（机器支付协议） | agent 自主买东西 | 协议（开放标准） | 无账号/无结账/机器可读 |
| 2 | **Link Agent 钱包** | 人授权 agent 花钱 | 产品 | 2.5 亿用户，凭证不暴露 |
| 3 | **Stripe Projects** | agent 一键部署服务 | 产品 | vibe-deploying，CLI 一条命令 |
| 4 | **Metronome + Tempo** | token 流式收费 | 产品 + 收购 | 稳定币即时清算 |
| 5 | **Radar** | 防 token 盗窃 | 产品 | 实时评估新账号 + 动态检测 |



## 1. 机器支付协议（MPP）

**Stripe + Tempo 合作**。让商家直接接受来自 agent 的支付，不需要人类在循环里。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**核心特性**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- 没有账号创建
- 没有结账页面
- 没有人工确认
- 只有一个**机器可读的协议**

**战略亮点**：**MPP 是开放标准**，不是 Stripe 独家锁定。**开放标准比封闭协议更容易成为行业默认**，一旦成为默认，Stripe 作为协议的主要参与方自然获益。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**对开发者的影响**：设计 AI 产品时想支持 agent 自动付款，只需接入 MPP，不用自建机器支付流程。**大幅降低集成成本**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 2. Link Agent 钱包

**Link** 已有 **2.5 亿人**在用，现在增加 agent 支持： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- 授权 agent 在 Link 账户里花钱
- 支付凭证**不暴露**给 agent
- 每笔购买收到**确认**
- **人保持控制权，agent 获得消费能力**

**解决的信任问题**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **完全无人工的 agent 支付**（MPP）适合**企业对企业**场景
- **对普通消费者**，让 AI 直接访问信用卡太吓人
- **Link 模式**：显式授权 + 通知 + 账单清晰可查

> "**这是一个在便利性和安全感之间取得的合理平衡**。" 

## 3. Stripe Projects（Vibe-deploying）

> "**Vibe-coding 已经很容易了，Vibe-deploying 还不行**。"

**Stripe Projects** 让开发者和他们的 agent **从命令行注册、管理、集成部署应用所需的全部服务**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**痛点**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- 生成代码 AI 越来越顺
- 但每次"把这个东西跑在真实环境里"要手动：创建数据库 + 拿 API key + 配置 DNS
- 每个步骤要进不同后台界面

**目标**：让 vibe-deploying 和 vibe-coding 一样简单（**一条 CLI 命令**）。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**对 agent 的价值**：把"自主部署"变成可能——**理论上 agent 可以从需求到上线全程自己搞定**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**限制**：当前 agent 在账号安全、权限配置等敏感操作仍需人工审核。Stripe Projects 能**减少人工介入的频率，而非完全消除**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 4. Metronome + Tempo（流式支付）

**技术难题**：你怎么在用量发生的同时收钱？ ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**传统选择都有缺陷**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **预付费 + 上限**：保护商家但体验差
- **先用后收 + 月底账单**：对用户好但账单可能收不回来

**Stripe 的答案**："**流式支付**"（Streaming Payments）： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **Metronome** 实时追踪 token 消耗
- **Tempo 稳定币支付**实现即时清算
- **两者结合**，token 消耗的同时完成收费

**核心创新**：**真正 AI 原生的商业模式**——为机器速度的软件消耗**重新设计**的收款系统。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

### 稳定币的技术合理性

- 传统银行转账有**清算延迟**（T+1 甚至更长）
- agent 烧 token 是**实时的**
- 用稳定币可以做到**真正的即时清算**

> "**这是稳定币找到的一个真实的金融基础设施用例，跟投机炒作是两回事**。"

## 5. Radar（防 Token 盗窃）

> "**坏人不只是在偷钱和凭证了，现在也在偷 token**。"

**问题机制**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- AI 产品每个 prompt / API 调用都有成本
- 注册账号 + 烧完 token + 账单来前消失
- **AI 产品经济模型直接崩**

**行业现状**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **几乎没有公开讨论**（但在做 AI API 产品的人里是高频痛点）
- 免费试用期滥用
- 大量虚假账号批量注册烧额度
- 某些促销活动上线后**几小时被自动化脚本薅空**

**Stripe Radar 防御**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **实时评估新账号**
- 预测哪些免费试用有滥用风险
- **用量累积时动态检测不付款风险**
- 把传统支付欺诈逻辑迁移到 AI token 消耗场景

**局限**：传统信用卡欺诈有大量行为特征训练，**token 盗窃训练数据可能不够充分**。但**支付层面解**的方向是对的，不能只靠应用层限速。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## Token 计费革命：SaaS 经济学失效

**SaaS 假设**（已失效）：多一个用户边际成本几乎为零 → 按座位计费。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**AI 现实**：每次 prompt / API 调用 / agentic 任务都有**真实边际成本**。**成本和用量直接绑定**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**问题**：按座位收费 → 重度用户让你亏钱 / 轻度用户让你白赚——但你不知道谁是谁。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**答案**：**usage-based billing** 成为 AI 变现核心模式。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

### 5.1 两个转型案例

| 公司 | 订阅起步 | 演进到按量 |
|------|----------|------------|
| **Lovable** | 简单订阅（快速变现） | 订阅含固定用量 + 超量按 token 计费 |
| **ElevenLabs** | 订阅起步 | 引入按量付费 |

**模式总结**："**先订阅，快速收钱；再按量，精准计费**。订阅和用量计费不是对立的，是分阶段用的。" ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**深层挑战**：用量计费要求公司对**成本结构有精确理解**——每个 token 的成本、每种操作的边际成本。这对从传统 SaaS 转过来的团队来说**挑战不小**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 战略意义：3 条线锁定 agent 经济基础设施层

**Stripe 三条线并行**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **协议**（MPP，开放标准）
- **产品**（Link, Projects, Radar）
- **收购**（Metronome, Tempo）

**战略目标**：把整个 agent 经济的基础设施层**锁定**——如同当年锁定互联网支付。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

**未来挑战**： ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]
- **agent 能不能有信用记录**？人类可以积累信用历史，agent 每次可能是全新实例，没有历史
- **信用评估、账期付款、风险定价**——全新挑战
- 当 agent 购买规模大到一定程度，这些问题**必然被提上日程**

**护城河判断**：能不能做到不确定。**agent 经济比 web 支付更复杂，参与方更多**。但过去十五年证明，**如果有人能在这里建起护城河，Stripe 是最有能力的选手之一**。 ^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md]

## 核心金句

> "**互联网上出现了新的经济主体。它叫 Agent**。"

> "**Vibe-coding 已经很容易了，Vibe-deploying 还不行**。"

> "**订阅和用量计费不是对立的，是分阶段用的。先订阅，快速收钱；再按量，精准计费**。"

> "**坏人不只是在偷钱和凭证了，现在也在偷 token**。"

> "**这是稳定币找到的一个真实的金融基础设施用例，跟投机炒作是两回事**。"

> "**agent 是独立经济主体，它会买东西、做事情，整个商业体系需要为这个新主体重建**。"



## 深度分析

- **开放标准路线：先例逻辑成立，但双刃性被低估**：Emily Sands 将 MPP 定位为"开放标准"而非 Stripe 专有协议，论证依赖历史先例——HTTP、SMTP、TLS 证明标准一旦确立，主要受益者是标准的主要推动者而非标准本身，Stripe 由此获得"不垄断协议的类垄断地位"。但开放标准的双刃性在于：Visa、Mastercard 或其他支付巨头同样可以接入，协议层护城河最终取决于 Stripe 能否握住标准演进的控制权（规范修订、合规认证、参考实现），而不只是发起标准。MPP 的三个否定式特性——没有账号创建、没有结账页面、没有人工确认——本质是把电商 checkout 流程压缩成一次机器可读的协议调用，这既是 agent 支付的效率来源，也意味着传统风控的每个检查点都被绕开：风险从"结账时拦截"前移到"授权时界定"。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:36-51]

- **Link 双层信任模型是消费级市场的入场券**：Link 已有超过 2.5 亿用户在用，Stripe 没有让 agent 直接接触信用卡，而是构建"人授权、agent 执行、每笔确认"的中间层：支付凭证不暴露给 agent、每笔购买收到确认、账单清晰可查。Emily 明确区分了两个场景——完全无人工的 MPP 适合 B2B（预先设好规则，agent 在规则内行动），而消费级用户"让一个 AI 直接访问你的信用卡太吓人了"，Link 模式是"便利性和安全感之间取得的合理平衡"。战略含义在于：2.5 亿存量用户让 Stripe 在 agent 钱包赛道不需要冷启动，信任迁移成本远低于新建 agent 钱包的获客成本——这是其余四套基础设施都不具备的存量优势。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:52-67]

- **Vibe-deploying 补上 agent 自主性闭环的最后缺口**："Vibe-coding 已经很容易了，Vibe-deploying 还不行"——生成代码 AI 越来越顺，但部署仍要手动创建数据库、拿 API key、配置 DNS，每步进不同的后台界面。Stripe Projects 把流程压缩成一条命令，理论上 agent 可以从需求到上线全程自己搞定。但"理论上"三个字很重要：账号安全、服务配置权限这类敏感操作仍需人工审核，Projects 能做的是"减少人工介入的频率，而不是完全消除它"。这与 [[concepts/agentic-workflow-patterns]] 中"授权范围内自主"的边界一致——2026 年的 agent 自主性仍以人工审核点为兜底，而非无监督自主。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:69-87]

- **Token 计费革命是经济学问题，不只是产品问题**：SaaS 时代假设多一个用户边际成本为零，所以按座位计费；AI 时代每次 prompt、每次 API 调用都有真实边际成本，成本与用量直接绑定——按座位收费意味着重度用户可能让你亏钱、轻度用户让你白赚，而你不知道谁是谁。Lovable 从订阅起步，再改为"套餐包含固定用量、超出部分按 token 计费"；ElevenLabs 同样从订阅走向按量付费。模式总结是"先订阅，快速收钱；再按量，精准计费"——订阅和用量计费不是对立的，是分阶段用的。更深的挑战在成本侧：用量计费要求公司精确掌握每个 token、每种操作的边际成本结构，这是从传统 SaaS 转型团队的真实门槛，也正是 Metronome 作为外包用量计费层存在的理由。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:88-114]

- **Token 盗窃是被低估的结构性风险**："坏人不只是在偷钱和凭证了，现在也在偷 token"——机制是注册账号、烧完 token、在账单来之前消失，AI 产品的经济模型直接崩掉。这个问题在 AI 行业几乎没有公开讨论，但从业者高频痛点密集：免费试用期滥用、虚假账号批量注册烧额度、billing 系统反应慢来不及拦截、促销上线几小时被自动化脚本薅空。Radar 的新战场是实时评估新账号、预测免费试用滥用风险、用量累积时动态检测不付款风险——把传统支付欺诈逻辑迁移到 token 消耗场景。Emily 也承认局限：token 盗窃是新模式、训练数据可能不足；但方向确定——"这个问题需要在支付层面解，不能只靠应用层的限速"，值得每个 AI API 团队写进架构评审清单，实证侧可对照 [[entities/vscode-github-token-stealing-1-click-pwn-ammaraskar-2026]] 的凭证窃取链。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:116-137]

- **流式支付让稳定币第一次有了非投机的基础设施用例**：怎么在用量发生的同时收钱？传统两个选项都失败——预付费+设上限+用完停止保护商家但体验差，先用后收+月底账单对用户好但可能收不回。Stripe 的答案是 Metronome 实时追踪 token 消耗、Tempo 稳定币实现即时清算，两者结合让 token 被消耗的同时完成收费。技术合理性在于速度错配：银行转账有 T+1 甚至更长的清算延迟，而 agent 烧 token 是实时的，只有即时清算才能撑起"消耗同时收钱"的承诺。Emily 的判断是"这是稳定币找到的一个真实的金融基础设施用例，跟投机炒作是两回事"——若成立，这是 crypto 十余年来第一个由真实商业流（而非交易投机）驱动的清算层叙事。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:139-160]

- **三线并行战略与 Emily 自己承认的未解难题**：协议层（MPP 开放标准）、产品层（Link、Projects、Radar）、收购层（Metronome、Tempo）构成完整组合，战略目标是"把整个 agent 经济的基础设施层锁定——就像当年把互联网支付的基础设施层锁定一样"。但她同时列出了自己无法回答的问题：agent 能不能有信用记录？人类可以积累信用历史，agent 每次可能是全新实例；信用评估、账期付款、风险定价都是待解挑战，且当 agent 购买规模大到一定程度"必然会被提上日程"。护城河判断她同样留了余地："agent 经济比 web 支付更复杂，参与方更多"——但过去十五年证明，若有人能在这里建成护城河，Stripe 是最有能力的选手之一。这种"目标激进、判断克制"的组合，比单纯的乐观叙事更值得采信。^[raw/articles/stripe-agent-economic-infrastructure-emily-sands.md:162-192]

## 实践启示

- **AI产品的计费架构需要重新设计**：不能简单套用传统SaaS的月账单模式。应该采用"预授权+实时监控"的混合方案，用Metronome追踪真实token消耗，通过Tempo稳定币实现即时清算——既能防止账期风险，又能让计费系统与token消耗速度匹配。 

- **MPP是必争的协议层入口**：MPP作为开放标准意味着早期接入能获得先发优势——标准一旦成为行业默认，后来者的接入成本会显著增加。应该立即评估MPP的集成路径，即使现在还不是刚需，也要为未来的agent经济主体做好准备。 

- **消费级AI产品必须内置Radar防护**：免费试用滥用和批量账号注册是每个AI API产品都会遇到的攻击模式。应该在产品设计阶段就与支付风控团队合作，将Radar的防护逻辑内嵌入产品架构，而不是等欺诈发生后再补救。 

- **Vibe-deploying是AI Agent完整价值链的最后缺失环节**：Stripe Projects将"从需求到上线"的流程压缩成一条CLI命令，大幅提升了AI Agent的端到端自主性。构建AI应用产品的团队应评估这一工作流，将其作为AI Agent自主完成任务能力的关键基础设施。 

- **稳定币在AI原生支付场景中找到真实用例**：Tempo支持的即时清算能力解决了实时token消耗的收款问题，这是稳定币从投机工具向金融基础设施转变的关键应用场景。支付架构规划应将稳定币纳入长期路线图，而不只是短期过渡方案。 

## 相关主题

- AI 变现 / 定价 — [[entities/aws-generative-ai-model-agility-framework]] / [[entities/agent-skills-comprehensive-survey]]
- Agent 平台化 — [[entities/baixing-ontoz-enterprise-ontology-multi-agent]] / [[entities/kimi-work-codex-vibe-working-paradigm-shift]]
- Claude Code / Vibe Coding — [[entities/claude-code-architecture]]
- Token 盗窃防护 — [[entities/vscode-github-token-stealing-1-click-pwn-ammaraskar-2026]] / Vercel Token Theft 防护
- A2A 智能体经济 — [[entities/baixing-ontoz-enterprise-ontology-multi-agent]]（长期布局）
- 企业 AI 原生团队 — [[entities/agent-evolution-four-stages-six-dimensions-aliyun]]
- 稳定币 / 加密 — [[entities/inngest-ai-and-backend-workflows-orchestrated-at-any-scale]]
