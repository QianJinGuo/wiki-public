---
title: "循环工程 (Loop Engineering) — 清华 2026 框架"
type: entity
tags: [loop-engineering, agent-harness, tsinghua, governance, observability, subagents, worktree]
created: 2026-06-12
updated: 2026-12-12
review_value: 9
review_confidence: 8
sources: [raw/articles/tsinghua-loop-engineering-report]
provenance_state: extracted
related_reports: [entities/tsinghua-harness-engineering-report]
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 循环工程 (Loop Engineering) — 清华 2026 框架

> **核心立论**：让 Agent 持续工作六小时，瓶颈不是它"会不会写"，而是它的**循环设计**是否合理。提示词本身没消失，只是被吸收进了六件套：技能 (Skill)、规格 (Spec)、工具 (Tool)、执行 (Act)、评估 (Eval)、停止 (Stop)。

清华大学清新研究团队 2026 年 6 月发布的 89 页研究报告，提出**循环工程 (Loop Engineering)** 作为 Agent 工程的下一阶段框架。报告把 Agent 工程的关注点从"单次生成"转到"持续运行"，用 Claude Code /goal、Claude Code Routines、Codex Agent Loop 与 Sub-agents 等产品案例，构造了一套完整的循环治理框架。^[raw/articles/tsinghua-loop-engineering-report.md:p1-p15] ^[raw/articles/tsinghua-loop-engineering-report.md]

## 1. 为什么需要循环工程

Agent 时代研究焦点从单次生成转向持续运行，三个关键事实：^[raw/articles/tsinghua-loop-engineering-report.md:p1-p8] ^[raw/articles/tsinghua-loop-engineering-report.md]

1. **生成能力已经不是瓶颈** —— 当模型能写出"看起来对"的代码，瓶颈上移到循环设计 ^[raw/articles/tsinghua-loop-engineering-report.md]
2. **提示词工程 (Prompt Engineering) 不会消失，而是被结构化吸收** —— 进 Skill / Spec / Tool / Eval / Stop ^[raw/articles/tsinghua-loop-engineering-report.md]
3. **循环决定质量** —— 同样模型 + 不同循环，输出质量天差地别 ^[raw/articles/tsinghua-loop-engineering-report.md]

报告的核心反命题："不是模型不够强，而是循环不够好。" ^[raw/articles/tsinghua-loop-engineering-report.md:p88] ^[raw/articles/tsinghua-loop-engineering-report.md]

## 2. Loop Stack：循环的六件套

清华团队提出 Agent 循环的最小完备集合 —— 六件套结构：^[raw/articles/tsinghua-loop-engineering-report.md:p9-p15] ^[raw/articles/tsinghua-loop-engineering-report.md]

| 件 | 作用 | 设计要点 |
|---|---|---|
| **Skill (技能)** | 可重用的能力封装 | 不只是提示词，是带版本、可验证的能力单元 |
| **Spec (规格)** | 任务的形式化描述 | 把"完成"翻译成可检验条件，避免"写的人给自己打分" |
| **Tool (工具)** | 与外部世界的接口 | 工具是循环的"手脚"，决定可达空间 |
| **Act (执行)** | 把规格翻译为动作 | 动作要可观测、可回滚 |
| **Eval (评估)** | 独立判定"是否完成" | 由独立小模型而非主模型自评 |
| **Stop (停止)** | 显式定义循环何时停止 | 没有 Stop 条件 = 循环永远跑不完 |

> 六件套缺一件循环就会"漏"。这是 Loop Engineering 的最小完备集合。^[raw/articles/tsinghua-loop-engineering-report.md:p10]

### 2.1 关键反模式：主模型自评

报告反复强调——**"写的人不该给自己打分"**：主模型既是参赛者又是裁判，会导致自我合理化。^[raw/articles/tsinghua-loop-engineering-report.md:p12] ^[raw/articles/tsinghua-loop-engineering-report.md]

正确做法是用**独立小模型**做 Eval 判定。Claude Code /goal 显式分离这两个角色。 ^[raw/articles/tsinghua-loop-engineering-report.md]

## 3. 产品能力底座：Claude Code 两个核心能力

报告用 Claude Code 的两个具体能力作为"产品能力底座"案例：^[raw/articles/tsinghua-loop-engineering-report.md:p12-p13] ^[raw/articles/tsinghua-loop-engineering-report.md]

### 3.1 /goal：完成条件驱动而非时间周期

- 用**可验证条件**定义目标（不是 turn 数、不是时间）
- 每个 turn 后由**独立小模型**判断条件是否满足
- 红色 "NO" 门 / 绿色 "✓" 门 —— 通行判断二值化
- 体现"写的人不该给自己打分"
- **完成条件驱动，而非时间周期**

### 3.2 Routines：云端例行任务

- 在 **Anthropic 管理的云端基础设施**上运行（不是用户本地会话）
- 三种触发方式：**计划 (Schedule)、API、GitHub 事件**
- 任务看板：运行中 / 已完成 / 错误 / 待处理
- **运营化后台任务** = 把个人会话循环推进到可运营的后台
- 关键洞见：循环需要"长在家"才能持续 → 必须脱离本地会话

> Routines 与 Codex Automations 同构：云端常驻循环是 Agent 持续运行的工程前提。^[raw/articles/tsinghua-loop-engineering-report.md:p13]

## 4. Codex Agent Loop 与 Sub-agents 职责分离

报告把 Codex 的 agent loop 拆为三段，每段由不同 sub-agent 负责：^[raw/articles/tsinghua-loop-engineering-report.md:p15-p20] ^[raw/articles/tsinghua-loop-engineering-report.md]

| Sub-agent | 职责 | 输入 | 输出 |
|---|---|---|---|
| **Explorer (探索者)** | 调研代码、收集信息、建索引 | 任务规格 | 代码地图 |
| **Implementer (实现者)** | 写代码、跑测试 | Explorer 索引 + 规格 | 变更 diff |
| **Evaluator (评估者)** | 独立审查变更 | Implementer diff | 审查意见 |

子代理之间靠**契约 (Contract)** 而非共享上下文通信 —— 这是 Loop 内部的关键解耦设计。 ^[raw/articles/tsinghua-loop-engineering-report.md]

> **Loop-Agent-Engineer 三角关系**：Loop 是骨架，Agent 是执行者，Engineer 是 Loop 的设计者。三者职责不同，不可混为一谈。^[raw/articles/tsinghua-loop-engineering-report.md:p20]

## 5. Loop Ledger（循环账本）

清华团队的可观测性创新：^[raw/articles/tsinghua-loop-engineering-report.md:p41] ^[raw/articles/tsinghua-loop-engineering-report.md]

- 把每次循环的关键决策、输入、输出、时长、token 消耗记成**可审计账本**
- 账本**只追加 (append-only)**，事后可回放任意一次循环的完整轨迹
- 类比传统财务 Ledger：循环也需"做账"
- **审计 = 循环可信的前提**

## 6. Worktree Fleet（工作树舰队）

处理并行循环的"合并地狱"问题：^[raw/articles/tsinghua-loop-engineering-report.md:p42] ^[raw/articles/tsinghua-loop-engineering-report.md]

- 每个子代理跑在**独立 worktree** 上
- 关键控制点 = **合并前统一审查 / 测试 / 清理**
- 避免多个 worktree 互相覆盖、污染主分支
- 解决并行 Agent 同时改同一文件的冲突

> Worktree Fleet 的设计核心：**隔离 + 合并前审查**。^[raw/articles/tsinghua-loop-engineering-report.md:p42]

## 7. Entropy Janitor（熵清扫夫）

清华团队最具创新性的概念 —— **降熵 Loop**：^[raw/articles/tsinghua-loop-engineering-report.md:p43-p44] ^[raw/articles/tsinghua-loop-engineering-report.md]

- Agent 写完代码后，代码库"熵"（无序度）持续上升
- Janitor Loop 的职责：把代码从"垃圾堆"扫回"简洁模块"
- **清理三类垃圾**：
  1. **重复 (Duplication)**：同一逻辑多处实现 ^[raw/articles/tsinghua-loop-engineering-report.md]
  2. **过度抽象 (Over-abstraction)**：为单点用法建整套接口 ^[raw/articles/tsinghua-loop-engineering-report.md]
  3. **无效依赖 (Dead dependencies)**：调用方已不存在的 import / API ^[raw/articles/tsinghua-loop-engineering-report.md]
- 价值：让"持续运行的 Agent"不留下"持续腐烂的代码库"

> Entropy Janitor 是 Loop Engineering 与传统 DevOps 的最大差异点：传统 CI 只验证"新代码对不对"，Janitor 还要**主动清理历史遗留**。^[raw/articles/tsinghua-loop-engineering-report.md:p43]

## 8. Triage 的三种输出

输入信号 (Triage) 经分类后流向三种输出：^[raw/articles/tsinghua-loop-engineering-report.md:p14] ^[raw/articles/tsinghua-loop-engineering-report.md]

| 输出 | 适用场景 | 后续动作 |
|---|---|---|
| **Archive (归档)** | 无价值发现 | 自动归档，不进入主分支 |
| **PR (修复)** | 低风险修复 | 开 PR 等待 review |
| **Human (交接)** | 高风险问题 | 交给责任人处理 |

> Triage 是 Loop 的"路由器"：决定每条信号去往哪。三种输出对应三种风险等级。^[raw/articles/tsinghua-loop-engineering-report.md:p14]

## 9. 启动 Loop 前的 10 个问题

报告末尾的"启动前检查清单"：^[raw/articles/tsinghua-loop-engineering-report.md:p85] ^[raw/articles/tsinghua-loop-engineering-report.md]

1. 这次循环的"完成"长什么样？可被独立验证吗？ ^[raw/articles/tsinghua-loop-engineering-report.md]
2. 谁是循环的"裁判"？会不会"写的人给自己打分"？ ^[raw/articles/tsinghua-loop-engineering-report.md]
3. 循环的 Stop 条件是什么？没有 Stop 等于死循环 ^[raw/articles/tsinghua-loop-engineering-report.md]
4. 循环需要哪些 Skill / Tool / Spec？ ^[raw/articles/tsinghua-loop-engineering-report.md]
5. 错误如何被发现？Eval 的反馈链路多长？ ^[raw/articles/tsinghua-loop-engineering-report.md]
6. 循环跑在本地还是云端？(影响是否能在用户离开后继续) ^[raw/articles/tsinghua-loop-engineering-report.md]
7. 多 Loop 并行时如何避免合并冲突？(Worktree Fleet) ^[raw/articles/tsinghua-loop-engineering-report.md]
8. 循环的账本 (Ledger) 如何可审计？ ^[raw/articles/tsinghua-loop-engineering-report.md]
9. 熵清扫夫 (Janitor) 什么时候触发？谁触发？ ^[raw/articles/tsinghua-loop-engineering-report.md]
10. 循环失稳时的降级路径是什么？ ^[raw/articles/tsinghua-loop-engineering-report.md]

## 10. 核心结论与本 wiki 视角

> **不是模型不够强，而是循环不够好。** ^[raw/articles/tsinghua-loop-engineering-report.md:p88]

报告把 Agent 工程化的核心矛盾概括为： ^[raw/articles/tsinghua-loop-engineering-report.md]

- 能力 (Capability) 已经够强
- 治理 (Governance) 是真正的瓶颈
- Loop 是治理的载体：把不可信的"单次生成"转化为可信的"持续运行"

### 与本 wiki 已有实体的关系

| 本报告概念 | 本 wiki 已有实体 | 视角关系 |
|---|---|---|
| Loop Engineering | [[entities/tsinghua-harness-engineering-report]] (清华前一份) | **演进**：Harness → Loop，前者讲"系统层"，后者讲"循环层" |
| Loop Stack 六件套 | [[entities/agent-harness-12-components-7-decisions]] | **视角互补**：六件套偏"循环骨架"，12 件套偏"工程组件" |
| Loop Ledger | [[entities/agent-harness-observability-production]] | **深化**：从可观测性到可审计账本 |
| Worktree Fleet | [[entities/agent-engineering-principles-architecture-practice]] | **深化**：从"隔离原则"到"舰队编排" |
| Entropy Janitor | [[entities/hermes-agent-closed-learning-loop]] | **扩展**：闭环学习的"清理步骤"形式化 |
| Triage 三种输出 | [[entities/agent-harness-context-management-working-set]] | **深化**：从"上下文管理"到"信号路由" |
| Claude Code /goal | (官方文档：code.claude.com/docs/en/goal) | **产品映射** |
| Claude Code Routines | (官方文档：code.claude.com/docs/en/routines) | **产品映射** |

### 本 wiki 之前没覆盖的独特概念

1. **Entropy Janitor (降熵循环)** —— 本 wiki 之前没有"主动清理历史代码"循环的专门概念 ^[raw/articles/tsinghua-loop-engineering-report.md]
2. **Triage 三种输出 (Archive / PR / Human)** —— 本 wiki 之前没有"信号按风险分级路由"的框架 ^[raw/articles/tsinghua-loop-engineering-report.md]
3. **启动 Loop 前的 10 问** —— 完整的循环启动检查清单 ^[raw/articles/tsinghua-loop-engineering-report.md]
4. **Loop Ledger (append-only 审计账本)** —— 比通用可观测性更强的审计原语 ^[raw/articles/tsinghua-loop-engineering-report.md]

## 深度分析

**一、提示词工程的"消失"实为一次编译：六件套是 prompt 知识的结构化落点**。报告的立论是提示词本身没有消失，只是被吸收进了六件套^[raw/articles/tsinghua-loop-engineering-report.md:22]——prompt 里的手艺知识被逐项拆解、各归其位：能力封装进带版本、可验证的 Skill，完成标准形式化进 Spec，可达空间交给 Tool，"可观测、可回滚"约束 Act，判定权移交 Eval，退出语义显式化为 Stop^[raw/articles/tsinghua-loop-engineering-report.md:40-45]。六件套因此可读作"提示词的编译目标"，报告强调它是最小完备集合、缺一件循环就会"漏"^[raw/articles/tsinghua-loop-engineering-report.md:47]——编译不完整，意图就以隐性形式残留，退化为不可审计的手艺。与 [[entities/agent-harness-12-components-7-decisions]] 的 12 件套对照：六件套是循环骨架，12 件套是工程组件，同一趋势的两种粒度。

**二、"不是模型不够强，而是循环不够好"把治理确立为新的第一性瓶颈**。报告的论证链是：循环决定质量——同样模型 + 不同循环，输出质量天差地别^[raw/articles/tsinghua-loop-engineering-report.md:32]；能力已经够强，治理 (Governance) 才是真正瓶颈，Loop 是治理的载体——把不可信的"单次生成"转化为可信的"持续运行"^[raw/articles/tsinghua-loop-engineering-report.md:142-146]。工程投入的最优位置随之从 prompt 调优与微调转向循环的显式设计。这也把 [[entities/tsinghua-harness-engineering-report]] 接续上：前者管"系统层"，本报告管"循环层"。

**三、Eval 独立性是最反直觉也最难落地的原则，因为它对抗模型与人类的共同天性：自我合理化**。"写的人不该给自己打分"——主模型既是参赛者又是裁判时，判定会被悄然拉向对自己有利的方向^[raw/articles/tsinghua-loop-engineering-report.md:57]。/goal 的产品化把这条原则写进门控：用可验证条件（而非 turn 数或时间）定义目标，每个 turn 后由独立小模型判定，红色 "NO" 门继续、绿色 "✓" 门通行^[raw/articles/tsinghua-loop-engineering-report.md:55-59]——判定被压缩成"过/不过"，不给主模型留解释空间。这与 [[entities/hermes-agent-goal-runtime-architecture-state-persistence-judge-closed-loop]] 的 Goal 运行时同构——"独立裁判"已是可复用模式。

**四、Codex 三段式 sub-agent 拆分说明职责分离同样是循环内部的组织原则**。Explorer 调研建索引，Implementer 写码跑测试，Evaluator 独立审查^[raw/articles/tsinghua-loop-engineering-report.md:71-75]；关键在于子代理之间靠契约 (Contract) 而非共享上下文通信^[raw/articles/tsinghua-loop-engineering-report.md:77]——共享上下文把三段耦合成隐式状态机，契约把接口变成可检验、可替换的显式协议。

**五、Loop Ledger 把可观测性从调试工具升格为信任基础设施**。账本记录每次循环的决策、输入、输出、时长与 token 消耗，append-only、可回放完整轨迹；报告借财务 Ledger 类比"循环也要做账"，并把审计定义为循环可信的前提^[raw/articles/tsinghua-loop-engineering-report.md:81-86]。与 [[entities/agent-harness-observability-production]] 相比，增量在"不可篡改 + 可回放"：可观测性回答"刚才发生了什么"，可审计性回答"凭什么相信它会一直这样发生"——后者才是合规与信任的门槛。

**六、Entropy Janitor 把代码熵增从人的责任变成系统的责任**。Agent 持续写码，代码库熵持续上升，Janitor Loop 负责把代码从"垃圾堆"扫回"简洁模块"^[raw/articles/tsinghua-loop-engineering-report.md:101-103]，清理三类垃圾：重复（同一逻辑多处实现）、过度抽象（为单点用法建整套接口）、无效依赖（调用方已不存在的 import / API）^[raw/articles/tsinghua-loop-engineering-report.md:104-106]。传统 CI 只验证"新代码对不对"，Janitor 补上"历史遗留是否还在腐烂"这半边^[raw/articles/tsinghua-loop-engineering-report.md:107]。三类垃圾全是结构问题而非行为问题，恰落在自动化最成熟、human review 最不愿做的区间。与 [[entities/hermes-agent-closed-learning-loop]] 对照，Janitor 相当于闭环里显式化的"清理步骤"。

**七、Worktree Fleet 与 Triage 共同回答"循环规模化之后"的两个问题：并行怎么隔离，信号往哪路由**。并行侧：每个子代理跑独立 worktree，关键控制点是合并前统一审查 / 测试 / 清理，避免互相覆盖、污染主分支^[raw/articles/tsinghua-loop-engineering-report.md:92-95]——隔离不是目的，"合并前有人守门"才是。路由侧：Triage 按风险分流——Archive 收无价值发现，PR 走低风险修复，Human 交接高风险问题^[raw/articles/tsinghua-loop-engineering-report.md:115-117]，本质是用风险等级决定自动化深度。与 [[entities/agent-harness-context-management-working-set]] 对照，Triage 是"筛选"思想从 token 层上升到决策层。

**八、云端常驻是"持续运行"的物理前提，本地会话在结构上就做不到**。Routines 跑在 Anthropic 管理的云端基础设施上，以计划 / API / GitHub 事件触发，配四态任务看板，与 Codex Automations 同构——循环需要云端"长在家"才能持续^[raw/articles/tsinghua-loop-engineering-report.md:63-67]。不能在用户离开后继续运行的循环只是"会话"而非"循环"，部署位置由此成为架构约束。

**九、"启动前 10 问"是六件套的操作化：把循环设计从品味问题变成可逐项打勾的门禁**。逐项对位：完成可独立验证吗（Spec）、谁是裁判（Eval）、Stop 条件（Stop）、所需 Skill / Tool（Skill / Tool）、反馈链路（Eval 链路）、本地或云端（部署）、并行合并冲突（Worktree Fleet）、账本可审计（Ledger）、Janitor 触发时机（熵治理）、失稳降级路径^[raw/articles/tsinghua-loop-engineering-report.md:125-134]。价值不在内容而在形式：它把"循环设计是否合理"变成启动前逐项回答的静态检查，正是"工程"区别于"手艺"的形式标志。

**十、合起来看，报告的隐含命题是：Agent 工程的成熟路径与软件工程史同构**。先有组件（六件套），再有架构（三段式 sub-agent、契约通信），再有质量与合规设施（Eval 独立、Ledger、Janitor、Triage），最后才谈规模化（云端、worktree 舰队）。缺任何一层，"让 Agent 持续工作六小时"都会在对应层面失稳^[raw/articles/tsinghua-loop-engineering-report.md:24]。循环工程不是 prompt engineering 的替代品，而是它被编译吸收后的下一个阶段：工程重心从"写好一次生成的指令"移到"设计好生成得以发生的循环"。

## 实践启示

1. **用 Loop Stack 六件套（Skill-Spec-Tool-Act-Eval-Stop）审视每一个 Agent 循环**：先问六个问题——Skill 够吗？Spec 清楚吗？Tool 全吗？Act 可观测吗？Eval 独立吗？Stop 条件明确吗？六件套不完整，循环就会"漏"。 ^[raw/articles/tsinghua-loop-engineering-report.md]

2. **永远不要让主模型自评输出**：无论多小的任务，只要涉及"判定是否完成"，都要引入独立小模型或独立 Agent 做 Eval。主模型自评是 Agent 系统里最常见的可靠性陷阱。 ^[raw/articles/tsinghua-loop-engineering-report.md]

3. **每个循环必须有显式、可验证的 Stop 条件**：没有 Stop 条件 = 循环永远跑不完。在设计 Loop 的第一天就要定义 Stop，而不是等到系统上线后再加。 ^[raw/articles/tsinghua-loop-engineering-report.md]

4. **把 Loop Ledger 作为 Agent 系统的必备组件**：每一次循环的决策、输入、输出、时长、token 消耗都要记成 append-only 审计日志。这不仅是事后调试的基础，也是 Agent 系统通过合规审查的前提条件。 ^[raw/articles/tsinghua-loop-engineering-report.md]

5. **为长期运行的 Agent 配套 Entropy Janitor 机制**：代码腐化是长期 Agent 运行的必然结果，不能靠 human review 解决。需要在系统设计时就把 Janitor Loop（清理重复/过度抽象/无效依赖）作为标准件纳入循环体系。 ^[raw/articles/tsinghua-loop-engineering-report.md]

6. **Loop 部署选云端不选本地**：如果 Loop 需要在用户离开后继续运行，就必须部署在云端（参考 Claude Code Routines / Codex Automations）。本地会话的循环无法"长在家"，这是 Agent 从个人工具走向 production 系统的工程前提。 ^[raw/articles/tsinghua-loop-engineering-report.md]

## 11. 待补充与限制

- **PDF 限制**：原报告 89 页扫描版，仅 14 页可读。Loop Stack 详细设计参数、具体 Codex sub-agent 的 prompt 模板、Worktree Fleet 的合并算法细节、Entropy Janitor 的触发频率策略等章节未深入到具体工程实现级
- **可执行性**：六件套是**概念框架**，未给出可下载的模板或代码库
- **度量**：报告未提供"Loop 好 vs 坏"的量化指标 —— 是体验式而非实证式


## 相关实体
- [[entities/tsinghua-ai-self-evolving-organization-corp-paradigm|清华 ai 自进化组织研究报告：ai 业务资产化与公司形态重构]]
→ [[raw/articles/tsinghua-loop-engineering-report|原文存档]] ^[raw/articles/tsinghua-loop-engineering-report.md]
