---
title: "New legal questions: agentic pen testing"
created: 2026-06-19
updated: 2026-12-03
type: entity
tags: [security, ai-agents, pen-testing, legal, cybersecurity, agent-identity, liability]
source: [[raw/articles/agentic-penetration-testing-legal-questions]]
review_value: 8
review_confidence: 8
review_stars: 4
review_recommendation: strong
confidence: 0.8
provenance_state: extracted
sources:
  - raw/articles/agentic-penetration-testing-legal-questions
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# New legal questions: agentic pen testing

> **来源**: bcs.org (British Computer Society)
> **作者**: Richard Hanstock FBCS (Barrister, Deeptech Legal 创始人)
> **发布日期**: 2026-06-02

## 摘要

BCS 发表深度分析文章，探讨 AI Agent 自动化渗透测试带来的四个全新法律问题：prompt injection through target、authorisation delegation、cross-engagement contamination 和 non-determinism。文章指出当前法律框架（如英国 Computer Misuse Act 1990）是为人类决策者设计的，无法直接适用于自主 Agent 的实时决策场景。行业正在通过合同条款"papering over"这些法律空白，但尚未经过司法检验。^[raw/articles/agentic-penetration-testing-legal-questions.md]

## 核心要点

### 1. 传统渗透测试风险的 Agent 化转型

大多数 agentic pen-test 的风险与传统 pen-test 相同，但**交付方式根本不同**：^[raw/articles/agentic-penetration-testing-legal-questions.md]


| 传统方式 | Agent 化方式 |
|----------|-------------|
| 人类测试者凭训练判断停止深入 | Agent 需要 coded rule 在漏洞验证后停止 |
| 人类感知目标负载过高时本能减速 | Agent 需要 contractual rate limits 和 automated stop conditions |
| 人类完成工作后知道自己创建了什么 | Agent 完成后需要他人从 agent 本身产生的日志重建工作 |

### 2. 四个全新法律问题

#### (1) Prompt Injection Through Target

Agent 通过摄取内容来推理，其中部分来自被测应用。如果该内容携带 adversarial instructions，Agent 的行为可被它被雇来检查的系统操纵。**人类测试者不会被阅读网页重新编程，但语言模型 Agent 可以。**^[raw/articles/agentic-penetration-testing-legal-questions.md]


案例：CVE-2025-12420（ServiceNow，CVSS 9.3）——利用硬编码平台密钥和自动 inter-agent trust，允许未认证攻击者冒充任何用户并驱动特权 agentic workflows。Aaron Costello (AppOmni) 称之为"迄今发现的最严重 AI 驱动安全漏洞"。^[raw/articles/agentic-penetration-testing-legal-questions.md]

#### (2) Authorisation 的法律空白

英国 Computer Misuse Act 1990 Section 1 的核心是"person causing a computer to perform a function"是否被授权——该架构为人类决策者设计。当自主 Agent 实时决定探测哪些系统、尝试哪些技术、追踪哪些 findings chain 时：^[raw/articles/agentic-penetration-testing-legal-questions.md]

- 客户对公司的授权**是否延伸到 Agent 自主选择的行为**？
- 公司**能否将其授权委托**给其首选的 agentic testing platform？
- **无判例法**支持任何立场。商业合同开始用 express warranties 填补空白，但未经法院检验。

#### (3) Cross-Engagement Contamination

Agentic 产品通过从工作中学习来改进。针对某一客户的 findings 包含该客户特定安全态势的信息，**使用这些 findings 训练随后测试竞争对手的 Agent** 引发了 pen-test 合同从未需要回答的问题。漏洞数据能否被有意义地 anonymised 是一个技术问题，合同必须建立在诚实回答之上。^[raw/articles/agentic-penetration-testing-legal-questions.md]


#### (4) Non-Determinism

人类测试者编写可重现的步骤，其他测试者可以跟随。语言模型 Agent 可能对同一目标产生不同推理路径。这不是严格的 liability 问题，而是 **deliverable 问题**——无法可靠重现的报告在 remediation、保险索赔或监管报告中是更弱的证据。^[raw/articles/agentic-penetration-testing-legal-questions.md]


### 3. Agent 身份与归属问题

当客户授权一家公司，公司同时 spawn 20 个 sub-agents：**谁做了什么、代表谁、拥有什么权限？事后能否证明？**^[raw/articles/agentic-penetration-testing-legal-questions.md]


两个维度：
- **内部归属**: 审计追踪必须事后重建哪个 agent 采取了哪个行动
- **外部冒充**: 如果 agent 认证薄弱（one-way tokens、shared secrets、static credentials），hostile actor 可冒充合法 agent 在客户认为已授权的测试掩护下进行侦察或利用

Palo Alto Unit 42 (2025-11) 披露的 **agent session smuggling** 攻击利用两个合法 agent 之间的 established cross-agent trust 作为恶意指令的隐蔽通道。OWASP Top 10 for Agentic Applications (2025-12) 将 identity 和 delegation 置于核心——前四大风险中有三个涉及 tool misuse、privilege abuse 和 supply-chain integrity。^[raw/articles/agentic-penetration-testing-legal-questions.md]


### 4. 法律改革动向

- **Automated Vehicles Act 2024** Sections 47-49: 当自动驾驶功能启用时，人类 user-in-charge 免于 driving offences，liability 转向 authorized entity——可类比用于 autonomous security services
- **2025-12 英国政府**: 承诺在 Computer Misuse Act 中为 cybersecurity research 建立 statutory defence
- 行业正在 engagement letters 和 terms of service 中书写自己的"第一版判例法"

## 深度分析

### 1990 年法律框架 vs 2026 年技术现实

Computer Misuse Act 1990 的 "authorised person" 概念预设了一个**人类决策者**在**事先确定的授权范围**内行动。Agentic pen testing 打破了这两个假设：^[raw/articles/agentic-penetration-testing-legal-questions.md:25]

- Agent 在运行时自主决定行动范围
- 授权的边界是模糊的——客户授权"测试我们的系统"，但 Agent 决定具体探测什么

CMA Section 1 的犯罪构成围绕"causing a computer to perform a function"是否被授权展开，Section 17(5) 提供授权辩护理由——架构以人为决定主体。^[raw/articles/agentic-penetration-testing-legal-questions.md:25] 当授权主体变成实时决策的 Agent，三个问题同时悬空：客户授权是否延伸到 Agent 自选的行为、能否委托给 agentic testing platform、链条断裂时责任归谁。英国没有判例处理过这些问题；商业合同用 express warranties 声称授权覆盖 Agent 的自主行动，但未经法院检验。^[raw/articles/agentic-penetration-testing-legal-questions.md:25]

合同的能力边界同样清晰：它能点名 prompt injection 风险、在 firm 与 customer 间重新分配民事责任，但不能消除底层可靠性问题，也不能约束 Agent 触及的第三方系统。^[raw/articles/agentic-penetration-testing-legal-questions.md:23] 这种 "authorisation gap" 是所有 agentic AI 部署面临的根本性法律挑战，[[concepts/agent-security-threat-models|Agent 安全威胁模型]] 与 [[concepts/agent-memory-architecture|Agent 内存架构]] 领域必须正视。^[raw/articles/agentic-penetration-testing-legal-questions.md]

### Agent 身份的"非人类身份爆炸"

文章指出"non-human identities now vastly outnumber human ones"——这在企业环境中已经是现实。每个 agent instance 有 ephemeral identity，measured in seconds。LDAP、Active Directory 式的传统 identity management 完全不适用这种规模和粒度。^[raw/articles/agentic-penetration-testing-legal-questions.md:33]

具体场景：客户授权一家公司，公司并发 spawn 二十个 sub-agents，谁做了什么、代表谁、有什么权限，事后能否证明？^[raw/articles/agentic-penetration-testing-legal-questions.md:33] 答案分两侧：内部归属要求 audit trail 事后重建哪个 agent 采取了哪个行动；外部冒充更棘手——认证停留在 one-way tokens、shared secrets 或 static credentials 时，敌对行为者可冒充合法 agent，在客户以为已授权的掩护下侦察甚至利用。^[raw/articles/agentic-penetration-testing-legal-questions.md:35]

冒充向量被放大是因为社会层被剥离：人类冒充者会被 voice、invoicing、LinkedIn 等社会语境拦下，agent 只通过 dashboards 和 API calls 被交互——informal verification 本可生效的地方，验证手段消失了。^[raw/articles/agentic-penetration-testing-legal-questions.md:42] 攻击面已在真实研究中显形：Palo Alto Unit 42（2025-11）披露的 agent session smuggling 把两个合法 agent 间的 cross-agent trust 当作恶意指令的隐蔽通道——协议本身无缺陷，暴露来自"合法 agent 默认互信"。^[raw/articles/agentic-penetration-testing-legal-questions.md:44] OWASP Top 10 for Agentic Applications（2025-12）把 identity 和 delegation 放在中心，前四大风险中三个涉及 tool misuse、privilege abuse 和 supply-chain integrity；它提出的问题——agent 采取有害行动时，能否证明它代表谁、基于什么授权——值得 [[entities/deepmind-securing-future-ai-agents|DeepMind AI Agent 安全]] 实践者当作审计清单。^[raw/articles/agentic-penetration-testing-legal-questions.md:46]

### 渗透测试作为 Agent 法律问题的"试验场"

渗透测试是探索 agentic AI 法律边界的理想领域，因为：^[raw/articles/agentic-penetration-testing-legal-questions.md]

1. 涉及明确的授权边界
2. 行为具有潜在破坏性
3. 需要可审计性和可重现性
4. 已有成熟的合同和监管框架

"旧风险、新交付"强化了试验场定位：大多数风险是 pen-testing 合同处理三十年的旧风险，变的是缓解措施的交付方式——人类凭训练判断停止深挖，Agent 需要 coded rule 在漏洞验证后停止；人类会在目标负载不稳时本能减速，Agent 需要合同化 rate limits 与 automated stop conditions；人类完工时知道自己创建了什么，Agent 完工后要靠别人从 agent 自己的日志重建工作。^[raw/articles/agentic-penetration-testing-legal-questions.md:15]

四个新问题中两个直接落在可审计性轴上。Non-determinism 不是严格 liability 问题——它本身不造成损失——而是 deliverable 问题：复现步骤无法被可靠跟随的报告，在 remediation、保险索赔与监管报告中都是更弱的证据。^[raw/articles/agentic-penetration-testing-legal-questions.md:29] Cross-engagement contamination 则测试合同的诚实度：针对某一客户的 findings 含有该客户特定安全态势的信息，用它们训练随后去测试竞争对手的 agent，是 pen-test 合同从未需要回答的问题；漏洞数据能否被有意义地 anonymised 是技术问题，合同必须建立在诚实回答之上。^[raw/articles/agentic-penetration-testing-legal-questions.md:27]

### 从合同起草到立法模板：改革路径与时间窗

现在起草的合同要么在法院站得住，要么站不住，市场与监管者大约只有一两年宽限期，第一起严重纠纷就会把条文摆上法官面前。^[raw/articles/agentic-penetration-testing-legal-questions.md:50] 行业同时在 engagement letters 与 terms of service 里书写"第一版判例法"；先做对架构的 firms 与 jurisdictions 将获得最持久的优势。^[raw/articles/agentic-penetration-testing-legal-questions.md:52]

立法侧已有相邻领域的可工作模板：Automated Vehicles Act 2024 Sections 47-49 规定，自动驾驶功能启用时人类 user-in-charge 免于 manner-of-driving 类犯罪，liability 转向把车辆放上路的 authorised entity——为 autonomous security services 想象可比架构并不困难。^[raw/articles/agentic-penetration-testing-legal-questions.md:50] 2025-12 英国政府进一步承诺在 CMA 中为 cybersecurity research 建立 statutory defence。^[raw/articles/agentic-penetration-testing-legal-questions.md:50] 最可能的检验场所不是政策而是诉讼：不确定性正被"烤进"工具本身，答案将在判例中浮现——这正是把四个新问题在合同与控制层面提前固化的理由。^[raw/articles/agentic-penetration-testing-legal-questions.md:52]


## 实践启示

1. **合同设计**: Agentic pen-test 合同必须明确覆盖 agent autonomous decision-making、prompt injection 风险、cross-engagement data 使用限制
2. **Agent 身份基础设施**: 部署具有审计追踪能力的 agent identity 系统，确保每个 action 可归属
3. **Rate Limiting 与 Stop Conditions**: 将人类测试者的隐性判断转化为 agent 的显式 coded rules
4. **Non-Determinism 管理**: 在报告中记录 agent reasoning path，增强可重现性
5. **关注法律发展**: 英国 CMA statutory defence 和 Automated Vehicles Act 的类比适用可能成为先例

## 相关实体

- [[entities/deepmind-securing-future-ai-agents|DeepMind AI Agent 安全]] — Agent 安全的技术框架
- [[entities/getting-cve-without-shipping-slop|CVE 实践]] — 安全研究的实操视角
- [[concepts/agent-security-threat-models|Agent 安全威胁模型]] — Agent 安全概念框架
- [[concepts/agent-memory-architecture|Agent 内存架构]] — Agent 身份管理与归属

→ [[raw/articles/agentic-penetration-testing-legal-questions|原文存档]] ^[raw/articles/agentic-penetration-testing-legal-questions.md]
