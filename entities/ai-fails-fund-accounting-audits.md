---
title: "Why Internally-Built AI Fails Fund Accounting Audits"
created: 2026-06-10
updated: 2026-12-05
tags: [agent, architecture, code, llm, observability, tool-use, vision, workflow, audit, compliance, fund-accounting, determinism]
review_value: 7
review_confidence: 7
type: entity
sources: [raw/articles/ai-fails-fund-accounting-audits]
provenance_state: extracted
confidence: 0.85
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Why Internally-Built AI Fails Fund Accounting Audits

→ [[raw/articles/ai-fails-fund-accounting-audits|原文存档]] ^[raw/articles/ai-fails-fund-accounting-audits.md]

## 摘要

COSO 2026 年 2 月发布的《Achieving Effective Internal Control Over Generative AI》与 PCAOB AS 2201 审计标准共同抬高了基金会计领域 AI 系统的审计门槛。自建 AI 方案无法回答审计师必问的两个问题：「能否证明 AI 看到了什么」以及「能否证明它与上季度运行的是同一套系统」。文章提出的核心论点是：审计就绪的 AI 不是一个功能特性，而是一个架构决策——AI 在构建时生成经验证的逻辑，运行时执行确定性代码，配合防篡改审计追踪和平台级 maker/checker 机制。 ^[raw/articles/ai-fails-fund-accounting-audits.md]

## 核心要点

1. **两个审计必问题**：COSO 2026 和 PCAOB AS 2201 要求 AI 系统回答——(1) 能否证明 AI 看到了什么（不可变的输入/逻辑/模型版本/审查者记录）；(2) 能否证明本季度与上季度运行的是同一系统（可复现性和变更治理） ^[raw/articles/ai-fails-fund-accounting-audits.md]

2. **六大失败模式**：自建 AI 在基金会计场景中反复出现的六类问题——无可篡改审计追踪、模型静默漂移、输出非确定性、无变更治理、IT 接手不转移合规责任、每次变更重新引发所有审计质疑 ^[raw/articles/ai-fails-fund-accounting-audits.md]

3. **构建时 vs 运行时分离**：AI 在构建时生成经验证的规则引擎（如瀑布分配逻辑、GP/LP 分成），运行时引擎是确定性代码——相同输入永远产生相同输出，不存在实时 LLM 调用 ^[raw/articles/ai-fails-fund-accounting-audits.md]

4. **确定性架构取代幻觉管理**：基金会计的计算（追补条款、优先回报、管理费瀑布、GP/LP 分配）本质上是规则绑定的确定性计算，不是概率猜测。可审计架构强制执行确定性，而非让团队在每次结账时管理幻觉风险 ^[raw/articles/ai-fails-fund-accounting-audits.md]

5. **平台级 maker/checker**：职责分离在系统层面强制执行，而非通过邮件或 Slack。每个输出在发布前流经结构化审查工作流和角色权限控制——这是审计师测试的 SOX 等效控制 ^[raw/articles/ai-fails-fund-accounting-audits.md]

## 深度分析

### 审计标准的技术影响

COSO 2026 指南和 PCAOB AS 2201 的组合效应是将 AI 纳入与传统系统相同的变更管理和可复现性测试框架。这并非新概念——所有控制宇宙中的系统都必须通过这些测试。新的是，大多数自建 AI 的架构本身无法通过这些测试。 ^[raw/articles/ai-fails-fund-accounting-audits.md:21-26]

COSO 2026 年 2 月的《Achieving Effective Internal Control Over Generative AI》并非另起炉灶，而是把生成式 AI 专属的控制考量叠加到其现有《内部控制整合框架》之上，重点落在可复现性、变更管理以及测试 AI 驱动控制所需的证据上。^[raw/articles/ai-fails-fund-accounting-audits.md:57] PCAOB AS 2201 一侧则要求审计师获取充分证据，证明控制在整个期间内有效运行——这直接依赖 AI 的可复现性与审计追踪的可验证性。^[raw/articles/ai-fails-fund-accounting-audits.md:60] 「同一系统」的具体含义是：产出三月数字的系统必须被证明与产出六月数字的是同一套；若有变更，则变更必须被记录并重新验证。^[raw/articles/ai-fails-fund-accounting-audits.md:25]

会话历史可编辑、模型静默漂移、输出非确定性、无版本控制变更治理——这些问题不是 bug，而是自建方案的结构性特征。^[raw/articles/ai-fails-fund-accounting-audits.md:18]

### 六大失败模式与触发条款

自建 AI（无论是围绕基金结账包裹的通用聊天工具、自研 agent，还是套在电子表格上的 LLM）反复出现六类失败：无可篡改审计追踪、模型静默漂移、输出非确定性、无变更治理、「交给 IT」不转移风险、每次变更重新引发所有审计质疑。^[raw/articles/ai-fails-fund-accounting-audits.md:29-31]

文章强调的关键结构是：每个失败模式都精确映射到一条被触发的审计标准，而架构答案与之逐条对应。^[raw/articles/ai-fails-fund-accounting-audits.md:33] 这意味着自建方案在审计中的失败不是偶发事故，而是构造方式的必然后果——用通用模型包裹结账流程的内部构建，按其现有构造就不满足这些要求。^[raw/articles/ai-fails-fund-accounting-audits.md:63]

### 架构五层控制模型

文章提出的可审计 AI 架构包含五个控制层：^[raw/articles/ai-fails-fund-accounting-audits.md:34-36]

| 控制层 | 功能 | 审计标准映射 |
|--------|------|-------------|
| 防篡改审计追踪 | 每笔交易产生只读记录（输入、逻辑版本、审查者） | PCAOB AS 2201 |
| 确定性执行 | 相同输入→相同输出，无实时 LLM 调用 | COSO 2026 |
| 版本控制与回滚 | 逻辑变更版本化、沙箱测试、回滚能力 | 变更管理 |
| 平台级 maker/checker | 角色权限、结构化审查工作流 | SOX 等效 |
| Agent 治理平台 | Agent 处理交易，平台记录、治理、证明 | Agentic 时代 |

五层之下是构建时/运行时的架构切分：AI 在构建时一次性生成经验证的逻辑（瀑布规则引擎、fund-of-one 分配逻辑、GP 经济分成），运行时引擎是确定性代码——每周期相同输入产生相同输出，没有任何实时 LLM 调用触及基金计算。^[raw/articles/ai-fails-fund-accounting-audits.md:37] 防篡改审计记录在构造上不可编辑，审计师在 AS 2201 标准下测试该记录并结项。^[raw/articles/ai-fails-fund-accounting-audits.md:38] 版本控制要求每次逻辑变更先经沙箱测试再上线、历史版本保持可访问，且再验证内建于工作流，而不是在审计师提出第一项发现后才补救。^[raw/articles/ai-fails-fund-accounting-audits.md:40] 平台级 maker/checker 在系统层面强制职责分离——邮件和 Slack 审批通不过 SOX 等效控制测试。^[raw/articles/ai-fails-fund-accounting-audits.md:41] 进入 agentic 时代后，平台本身即控制：没有治理层，agent 只是「祈祷式提示词」工作流；有了它，agent 才是可审计的系统组件。^[raw/articles/ai-fails-fund-accounting-audits.md:42]

### 确定性执行消解幻觉风险

基金会计计算在本质上是确定性的：追补条款（catch-up provisions）、优先回报（preferred returns）、管理费瀑布、GP/LP 分配都是规则绑定的计算，不是概率猜测。可审计架构强制执行这种确定性，而非要求团队在每次结账时管理幻觉风险。^[raw/articles/ai-fails-fund-accounting-audits.md:39] 文章进一步指出：当运行时引擎是确定性代码而非实时语言模型调用时，幻觉根本不是一个风险面——控制测试退化为可复现性，而架构在构造上提供了这一点。^[raw/articles/ai-fails-fund-accounting-audits.md:69]

### IT 接手 ≠ 合规转移

一个常见误区是「让 IT 来建就行了」。但合规断言（compliance assertion）的所有权在财务团队，不在 IT。IT 维护的是一个它不执行的工作流的 AI 逻辑——这种权责错位在审计中是致命的。 ^[raw/articles/ai-fails-fund-accounting-audits.md:19]

### Build vs Buy 的真正问题

真正值得问的 build vs buy 问题不是「能不能用通用模型包一层」，而是「IT 团队能否在一个季度内构建上述五层控制架构」。文章的答案是：这是多年基金会计工程经验的产物，针对不断演进的审计标准执行。^[raw/articles/ai-fails-fund-accounting-audits.md:48]

文章同时给出对称的边界：自建 agent 并非绝对不可行，但所需工程相当可观——版本化逻辑、确定性执行、防篡改审计追踪、平台级 maker/checker、沙箱测试与回滚能力缺一不可。^[raw/articles/ai-fails-fund-accounting-audits.md:63] 作为对照，文章作者的平台定位是充当瀑布计算、分配、费用运行与报告的可审计中后台，并在工作流转向 agent 执行时充当 agent 运行于其中的受治理平台。^[raw/articles/ai-fails-fund-accounting-audits.md:44,47]

## 实践启示

1. **架构先行**：审计就绪是架构决策，不是功能特性。在 AI 进入基金会计流程之前，必须先确定构建时/运行时分离、确定性执行和审计追踪架构
2. **确定性优先**：对于规则绑定的金融计算（瀑布、分配、费用），应使用 AI 在构建时生成逻辑、运行时执行确定性代码，而非在运行时调用 LLM
3. **治理 ≠ 合规**：自建方案即使功能正确，也可能因缺少防篡改审计追踪、版本控制和 maker/checker 而在审计中失败
4. **Agent 治理平台**：随着 Agent 执行更多基金管理工作流，平台本身就是控制——Agent 处理交易，平台记录、治理并证明
5. **权责对齐**：合规断言的所有权必须明确——IT 可以构建和维护系统，但财务团队拥有合规责任，不能通过「交给 IT」来转移

## 相关实体

- [[entities/anthropic-官方生产级-agent-最佳实践12-个可复用的-mcp-设计模式-v2|MCP 生产级设计模式]]
- [[concepts/harness-engineering-framework|Agent Harness]]
- [[concepts/agentic-engineering-paradigm|Agentic Architecture]]
- [[moc/observability-monitoring|MOC]]
