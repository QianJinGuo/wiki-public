---

title: "Codex 三件套：6 职位插件 + Sites + Annotations"
created: 2026-06-04
updated: 2026-12-12
type: entity
tags: [codex, openai, role-plugin, sites, annotations, sales, analyst, design, investment-banking, equity-research, chatgpt, workbench, role-specific, cloudflare-worker, d1, r2, three-layer-rbac, codex-500w-wau]
sources:
  - raw/articles/codex-role-plugins-sites-annotations
  - raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome
confidence: high
provenance_state: merged
review_value: 8
review_confidence: 8
review_recommendation: strong
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Codex 三件套：6 职位插件 + Sites + Annotations
> Codex 正在从"软件开发工具"演变为**覆盖所有职位的工作台**，且 Codex 团队已官宣**未来几周并入 ChatGPT**。

**Codex 三件套 = (1) 6 个职位插件（62 应用 + 110 技能） + (2) Sites 网站生成 + 托管 + (3) Annotations 精准批注**。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

→ [[raw/articles/codex-role-plugins-sites-annotations|原文存档]] ^[raw/articles/codex-role-plugins-sites-annotations.md]

## 关键数据
- **每周 500 万+ 人在用 Codex**
- **非开发者用户已占 20%**，增速超开发者 **3 倍**
- **未来几周 Codex 合并进 ChatGPT**
- OpenAI 内部：切换到 Codex 后 Claude Code 使用大幅下降

## 6 个职位插件（62 应用 + 110 技能）

| # | 插件 | 面向 | 接入应用 |
|---|---|---|---|
| 1 | **数据分析** | 分析师 / 业务团队 | Snowflake / Databricks Genie / Hex / Tableau |
| 2 | **创意生产** | 市场 / 创意团队 | Figma / Canva / Shutterstock / Picsart / Fal |
| 3 | **销售** | 销售团队 | Salesforce / HubSpot / Slack / Outreach / Clay / Rox / Actively |
| 4 | **产品设计** | 产品设计师 | Figma / Canva（含真实 URL 生成原型、截图→交互） |
| 5 | **公开股权投资** | 投资人 | Moody's / Daloopa / Datasite / FactSet / LSEG / S&P / PitchBook / Hebbia |
| 6 | **投资银行** | 投行从业者 | 路演材料 + 可比公司分析 + 尽调结论 → 建议报告 |

### 后续将推出
企业财务 / 私募股权投资 / 市场策略 / 战略咨询 / 法律 —— **长期目标：开放生态让合作方在 Codex/ChatGPT 内创建和部署自己的插件**。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

## Sites：Codex 生成可交互网站 + 直接托管
- **状态**：Business / Enterprise 预览
- **核心能力**：Codex 生成交互式网站 + 应用 + **直接托管**（带 URL 可分享）
- **典型场景**：
  - 客户评审交互网页（产品更新 + 待解决问题 + 使用趋势 + 下一步）
  - 财务模型 → **情景规划器**
  - 产品发布 → **活跃信息中心**（Codex 同步更新）
- **应用类别**：营收预测 / 活动运营 / 产品发布
- **不是静态页面**：可追踪项目进展 / 客服操作引导 / 团队创意简报
- **合作伙伴生态**：Wix / Base44 / Replit / Lovable / Figma / Webflow / Emergent

## Annotations：精准批注，不动其余
- **核心能力**：精准指向内容某一部分，告诉 Codex 需要改什么
- **覆盖范围**：代码/Markdown/Codex 生成的网站 → 扩展到 **文档/表格/PPT**
- **示例**：
  - 选中网站**导航栏** → 修改字体
  - 高亮**投资论断** → 说明来源
  - 标记 **PPT 图表** → 更清晰标注
- **关键设计**：**只更新被选中部分，已满意内容不动** —— Codex 在**初稿之后依然有价值**

## 范式判断

### 1. Codex 从开发工具 → 工作台
- 起家：软件开发
- 现在：覆盖 6 大职位（分析师/创意/销售/产品/投资/投行）
- 后续：企业财务/PE/市场策略/战略咨询/法律

### 2. 职位插件 = Skill 2.0 具象化
- 不是 1 个 Skill 干 1 件事
- 是 1 插件 = N 原子 Skill × M 应用集成
- 符合 [[entities/meta-skill|Meta Skill]] 抽象层

### 3. "会写代码" → "会组织工具"
> "这类 Agent 会成为每个打工人的必备工具，就像旧时代的 office 一样，**简历上要写熟练使用 Codex, CC 等**。"

### 4. Sites 挑战独立建站工具
- 不是替代，而是**生态合作**：与 Wix/Base44/Replit/Lovable/Figma/Webflow/Emergent 共建

### 5. Annotations = "局部编辑"范式
- 与 [[entities/embabel|Embabel]] 的"完全可解释可审计"思路呼应
- 局部修改 vs 全局重生成 = 节省用户心智 + 减少幻觉累积

## 启示
1. **职位插件是 Agent 商业化最佳路径** —— 6 个职位 = 6 个 GTM ^[raw/articles/codex-role-plugins-sites-annotations.md]
2. **集成应用数量是护城河** —— 62 款应用是 OpenAI 商务 BD 成果 ^[raw/articles/codex-role-plugins-sites-annotations.md]
3. **Sites 把"输出物"标准化** —— 仪表盘/规划器/信息中心 = 通用结构 ^[raw/articles/codex-role-plugins-sites-annotations.md]
4. **Annotations 解决"反复调整"痛点** —— AI 在草稿阶段最有用 ^[raw/articles/codex-role-plugins-sites-annotations.md]
5. **Codex 并入 ChatGPT = 边界模糊** —— Agent 能力 + Chat 界面 = 一体化产品 ^[raw/articles/codex-role-plugins-sites-annotations.md]

## 相关对照
- [[entities/codex-goal-agent-runtime|Codex Goal Agent Runtime]]
- [[entities/codex-goal-implementation-breakdown|Codex Goal 实现拆解]]
- [[entities/codex-can-now-control-other-desktop-devices-via-computer-use|Codex Computer Use]]
- [[entities/codex-autonomous-earning-money|Codex 自主赚钱]]
- [[entities/claude-code-vs-codex-context-architecture-02|Claude Code vs Codex 上下文架构]]
- [[entities/meta-skill|Meta Skill]]（Skill 2.0 抽象）
- [[entities/coze-3-0-collaboration-system|扣子 3.0 协作系统]]（同类协作产品）
- [[entities/embabel|Embabel]]（可解释+类型系统集成）

## 深度分析

### 1. 职位插件是 Skill 2.0 的产品化收敛：编排层才是新护城河

6 个职位插件（数据分析、创意生产、销售、产品设计、公开股权投资、投资银行）每一个都不是单一功能，而是「N 个原子 Skill × M 个应用集成」的编排包 ^[raw/articles/codex-role-plugins-sites-annotations.md:26-35]。以销售插件为例，它同时接入 Salesforce、HubSpot、Slack、Outreach 等 7 款应用，覆盖商机信号识别、客户会议材料、跟进、客户记录更新、风险交易审查等一条完整工作流 ^[raw/articles/codex-role-plugins-sites-annotations.md:32]；公开股权投资插件则接通 Moody's、FactSet、S&P、PitchBook 等 8 个金融数据源 ^[raw/articles/codex-role-plugins-sites-annotations.md:34]。这正是 [[entities/meta-skill|Meta Skill]] 抽象层描述的演进方向——价值从单个 Skill 上移到「Skill 的编排 + 应用的接入」这一层 ^[raw/articles/codex-role-plugins-sites-annotations.md:67-70]。

两层含义值得展开：

- **竞争壁垒在 BD 而不在模型**：62 款应用、110 项技能的接入是 OpenAI 商务拓展的直接成果 ^[raw/articles/codex-role-plugins-sites-annotations.md:83-84]。竞品即使模型能力相当，也难以在短期内复制这套集成网络——护城河从技术参数迁移到了生态位。
- **开放生态是终局设计**：官方明确后续将推出企业财务 / PE / 市场策略 / 战略咨询 / 法律插件，长期目标是让合作方在 Codex/ChatGPT 内创建和部署自己的插件 ^[raw/articles/codex-role-plugins-sites-annotations.md:37-38]。插件体系未来会从「OpenAI 亲手做」转向「平台方制定接口、第三方供给」，与应用商店的演化路径同构。[[concepts/agent-role-specialization|Agent 角色专业化]]因此不是产品噱头，而是 Agent 商业化从「卖工具」到「卖职位解决方案」的 GTM 结构变化。

### 2. 非开发者占 20%、增速 3 倍：用户结构迁移证明范式已换轨

Codex 周活 500 万+，其中非开发者用户已占 20%，且增速是开发者群体的 3 倍 ^[raw/articles/codex-role-plugins-sites-annotations.md:21-24]。这不是普通的增长数据，而是范式切换的证据：当使用者的主流不再是工具的原始目标人群，说明产品价值已经外溢到新层级。原始报道称这一层级就是「会组织工具」而非「会写代码」——Agent 会像旧时代的 Office 一样成为每个打工人的必备工具，简历上要写熟练使用 Codex ^[raw/articles/codex-role-plugins-sites-annotations.md:72-73]。

用户结构迁移还解释了三件套的产品逻辑为何是现在这个形态：

- 职位插件按「职位」而非「任务」切分，正因为非开发者不认识「Skill」「Agent」这些抽象概念，他们只认识自己的职位和工作流 ^[raw/articles/codex-role-plugins-sites-annotations.md:62-65]；
- Annotations 强调「只改被选中的部分」，因为非开发者无法 review 一次全局重生成的 diff，局部编辑是他们唯一能建立掌控感的交互方式（见第 4 节）；
- 并入 ChatGPT 之所以成立，因为分发对象已经是 ChatGPT 的存量用户而非开发者社区（见第 4 节）。

### 3. Sites 把 AI 输出物从「文件」升级为「活的服务」

传统 AI 生成的终点是一个文件：报告、代码、文档，交付即终止。Sites 改变了这个终点——Codex 生成交互式网站和应用后直接托管，带 URL 可分享 ^[raw/articles/codex-role-plugins-sites-annotations.md:40-42]。官方给出的三个典型场景全部是「持续更新的活物」而非一次性产物：客户评审交互网页（产品更新 + 待解决问题 + 使用趋势）、财务模型变成管理层可直接比较假设的情景规划器、产品发布材料变成由 Codex 同步更新的活跃信息中心 ^[raw/articles/codex-role-plugins-sites-annotations.md:43-47]。原文特别强调「不是静态页面」——可追踪重大项目进展、可做客服操作引导、可当团队创意简报存放库 ^[raw/articles/codex-role-plugins-sites-annotations.md:48]。

这一步的战略意义在于 OpenAI 占住了「输出物的宿主和分发渠道」位置：

- **托管即分发**：生成→托管→分享一体化后，AI 输出不再需要经过 Git 仓库、构建配置、域名解析这套工程管道，非开发者的交付成本被压到接近零 ^[raw/articles/codex-role-plugins-sites-annotations.md:40-42]。
- **输出物结构标准化**：仪表盘 / 规划器 / 信息中心构成可复用的通用结构 ^[raw/articles/codex-role-plugins-sites-annotations.md:85]，AI 输出从「每次都不一样的文档」变成「同一套可预期的产品形态」。
- **对独立建站工具是生态收编而非替代**：Wix、Base44、Replit、Lovable、Figma、Webflow、Emergent 均在合作方名单中——OpenAI 没有正面进攻建站市场，而是把建站工具变成 Sites 生态的供给侧 ^[raw/articles/codex-role-plugins-sites-annotations.md:75-76]。

### 4. Annotations 建立信任边界，并入 ChatGPT 接管分发——一内一外完成闭环

Annotations 的关键设计是「只更新被选中部分，已满意内容不动」 ^[raw/articles/codex-role-plugins-sites-annotations.md:51-58]：选中网站导航栏改字体、高亮投资论断要求说明来源、标记 PPT 图表要求更清晰的标注。它的深层价值在于解决 AI 协作的核心矛盾：全局重生成每次迭代都引入新的不确定性，用户在获得更优版本的同时承担「改坏已有内容」的风险。局部编辑把修改范围显式地交给用户划定，既节省心智负担，也阻断幻觉在多轮迭代中的累积 ^[raw/articles/codex-role-plugins-sites-annotations.md:78-80]。原文点题「让 Codex 在初稿之后依然有价值」 ^[raw/articles/codex-role-plugins-sites-annotations.md:58]——AI 工具普遍草稿阶段有用、定稿后即弃，Annotations 是对这一困境的直接回应。这与 [[entities/embabel|Embabel]] 的「完全可解释可审计」思路同源：**信任已满意的部分，只动被指出的部分**。

而「未来几周并入 ChatGPT」则是外圈的动作 ^[raw/articles/codex-role-plugins-sites-annotations.md:21-24]。Agent 能力（Codex）+ 消费级界面（ChatGPT）合并为同一产品后，非开发者无需触达新的独立工具即可用上三件套，上一节的用户结构迁移由此获得分发引擎。内部效应是边界模糊——coding agent 与 chat 产品不再是两个品类；竞争效应是竞品必须同时在「Agent 能力」和「消费级分发」两个维度作战才有入场资格 ^[raw/articles/codex-role-plugins-sites-annotations.md:87]。Annotations 在产品内部守住信任，ChatGPT 整合在外部守住入口，两者合成三件套真正的完整闭环。

## 实践启示

1. **选插件时优先看集成了哪些应用** —— 插件的价值不在于技能数量，而在于与你日常工作流程中已使用的 62 款应用是否对齐。选择与你工具链重合度最高的插件，实际采用成本最低。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

2. **用 Sites 作为 AI 协作的"交付物标准"** —— 当你需要与团队或客户共享 AI 生成的分析/规划/报告时，优先考虑用 Sites 生成可交互页面，而非传统的文档或邮件。交互式输出的信息密度和操作效率远高于静态文档。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

3. **Annotations 的正确用法是"渐进式修正"** —— 不要等 AI 输出完全成型后再反馈，而是在初稿阶段就用 Annotations 精准指出需要调整的部分。这样可以最大化利用 Codex 在草稿阶段的高价值窗口，同时避免全局重生成带来的不确定性。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

4. **关注企业财务/PE/法律等即将上线的职位插件** —— 如果你处于这些领域，现在是提前准备工作流和数据集的最佳时机。早期接入意味着可以在插件能力扩展时优先获得定制化优势。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

5. **技能组织方式从"学工具"转向"编排工作流"** —— 未来的核心竞争力不是"会不会用 Codex"，而是"能否高效地将 Codex 与现有工具链（62 款应用）编排成自动化工作流"。这要求思维模式从技能学习转向工作流设计。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

## 关联阅读

- [[entities/meta-skill|Meta Skill]] —— Skill 2.0 抽象层理论，解释为何"1 插件 = N 原子 Skill × M 应用集成"是技能演进的必然方向。

- [[entities/embabel|Embabel]] —— 与 Annotations 的"局部编辑"范式在可解释性设计上形成跨产品呼应，两者共同指向"信任用户满意部分，只改被选中部分"的协作哲学。

## 2nd Source：极客之家译介（2026-06-05）——Sites 落地细节与三层权限

> 来源：[[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome|极客之家译介 OpenAI 官方]]（2026-06-05）
> **关系**：与 1st source 同源不同公众号的报道，OpenAI 官方同一天发布 + 极客之家译介（公众号 极客之家 / 2026-06-05 / 字数 1774）。**保留独家数据**——极客之家版本补充了大量 1st source 未覆盖的工程落地细节。

### Sites 工程架构细节（极客之家独家）
**底层基础设施** ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]：

- **Cloudflare Worker** —— Sites 跑在 Cloudflare Worker 上（不是 Vercel、Netlify 那种 Git 部署模式）
- **D1 关系型数据库** —— 存储用户结构化数据（用户记录、游戏分数等）
- **R2 对象存储** —— 存储非结构化数据（图片、视频）
- **配置文件** `.openai/hosting.json` —— 放在项目根目录，指定项目 ID 和存储绑定

**这与 Vercel/Netlify 的关键区别**：^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]
- Vercel/Netlify：先 push 代码到 GitHub → 配置构建命令 → 绑定域名
- **Sites：没有 Git 仓库、没有构建配置、没有域名解析**——Codex 自己在 OpenAI 基础设施上搞定一切

### 三层权限控制（极客之家独家）

| 权限级别 | 范围 | 适用 |
|---------|------|------|
| `admins_only` | 只有你自己和工作区管理员能看 | 高敏感内容 |
| `workspace_all` | 整个工作区的人都能访问 | 团队协作 |
| `custom` | 手动指定谁能看 | 临时项目 |
**账号体系差异** ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]：

- **Enterprise 账号**：需要管理员先通过 RBAC 开启 Sites 插件
- **Business 账号**：默认就是开着的
- **Plus / Pro 账号**：Preview 阶段，**都还得排队**（Plus/Pro 不在白名单内）

### Save + Deploy 两步发布流程（极客之家独家）
**关键设计** ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]：

- **Save**（保存版本）→ 检查版本对不对
- **Deploy**（部署上线）→ URL 是**生产环境**，不是临时预览链接
- **没有"预览模式有效期 7 天"这种破事**——一旦部署就是长期可用

### 限制与争议（极客之家独家）

| 限制 | 详情 |
|------|------|
| **Plus/Pro 排队** | 预览阶段不开放 Plus/Pro 用户 ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md] |
| **URL 锁工作区** | 不支持分享给工作区以外的人 ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md] |
| **数据合规** | 数据存在 OpenAI 服务器上，PIPL 合规得自己掂量 ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md] |
| **外部分享未放开** | OpenAI 说"后面可能会放开"，但目前未放开 ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md] |

### 核心金句（极客之家独家）

> "**会写代码的人永远理解不了'部署'对普通人的杀伤力。** 买域名、配 DNS、搞 SSL、选服务器、配环境变量——没碰过终端的人看到这串字已经关了网页。"

> "**它替掉的不只是'打字'，是整个'把东西递给下一个人'的环节。**" ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]

> "**OpenAI 有张底牌：ChatGPT。近 10 亿周活**，接下来 Codex 直接整合进去。不用装新 App，不用注册新账号，打开 ChatGPT 就能用 Sites。" ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]

### 与 Anthropic 的竞争判断（极客之家独家）

> "**OpenAI 和 Anthropic 的竞争已经到了白热化阶段，三天一小更，五天一大更，这波把程序员的能力普惠更多普通人，人人可建站。**" ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]

**Anthropic 同步追赶** ^[raw/articles/codex-sites-cloudflare-worker-one-click-deploy-geekhome.md]：Claude Code + Cowork 在追相同方向，Codex 这波更新几乎是一对一回应。

### 极客之家独家数据点

| 数据点 | 数值 |
|-------|------|
| 6 角色插件接入企业应用 | 62 个 |
| 6 角色插件内置技能 | 110 个 |
| Codex 周活 | 500 万+ |
| 非开发者用户占比 | 20% |
| 非开发者增速 | 开发者 3 倍 |
| ChatGPT 周活 | 近 10 亿 |
| Sites Preview 账号 | Business + Enterprise |

### Sources 对照

| Source | 公众号 | 字数 | 主要贡献 |
|--------|--------|------|---------|
| 1st（已存在） | OpenAI 官方 + 早期译介 | 较多 | 6 职位插件 + Sites + Annotations + ChatGPT 整合 + 范式判断 |
| 2nd（本节） | 极客之家（2026-06-05） | 1774 字 | Cloudflare Worker + D1 + R2 架构 / 三层权限 / Save+Deploy 流程 / Plus/Pro 排队 / PIPL 合规 / ChatGPT 10 亿 WAU / 与 Anthropic 竞争 |

**两源关系**：**同源不同公众号**（同一 OpenAI 官方发布 + 不同公众号译介）。按"同源不同公众号 = merge"规则，本节作为 2nd source 章节保留极客之家独家数据，与 1st source 互补形成完整产品画像。 ^[raw/articles/codex-role-plugins-sites-annotations.md]

## 相关实体

- [[moc/openai-developer-ecosystem|MOC]]
