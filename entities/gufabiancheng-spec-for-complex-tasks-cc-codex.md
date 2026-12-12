---
title: "古法程序员复杂任务 Spec 写作：多 Agent 编排 + Skill 三层架构 + Gate 四态"
created: 2026-06-18
updated: 2026-12-09
description: "古法程序员 Harness 系列中篇：复杂任务 spec 写作方法论——多 Agent 编排者+7 角色矩阵（5 并行）/CLAUDE.md 薄入口+模板投影/rules-docs-skills 三类目录/skill 三层架构（编排-阶段-原子）+gate 四态（pass/blocked/not_required/risk_accepted）+edge 三种（handoff/dynamic_load/semantic）+ 测试三件套（对照/存档/不 AI 评分）"
type: entity
source: "[[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex]]"
tags: [claude-code, cc-codex, multi-agent, orchestrator, spec-writing, skill-architecture, three-layer-skill, gate-state, edge-types, harness-engineering, eval-design, rules-docs-skills, 古法程序员, specification, anti-entropy]
review_value: 8
review_confidence: 8
provenance_state: extracted
confidence: 0.9
series: "古法程序员 Harness Engineering 系列（中篇）"
series_parts:
  prev: "Harness 到底指什么"
  next: "Harness 怎么扩展：skill、配置目录与 hook"
sources:
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 古法程序员复杂任务 Spec 写作：多 Agent 编排 + Skill 三层架构 + Gate 四态

## 核心定位

古法程序员（公众号 cc-codex实践）Harness Engineering **系列中篇**——回答"业务侧的 spec 到底要写些什么"。**核心命题**：当任务复杂到需要多角色协作、跨多阶段、保证每步可追溯，**spec 就不再是"一段提示词"，而是一套有结构的工程资产**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

**三件套**：**工作流编排 + skill 组织 + 知识库建连**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

## 一、多 Agent：一个编排者 + 一队专职执行者

### 分工

- **编排者（入口 Agent）**：只做编排和收口——判断阶段、门禁、派发、是否继续。**不亲自写业务代码**
- **执行者**（7 角色）：需求分析师 / 架构师 / 各端实现者 / 代码评审者 / 测试工程师 / 联调工程师 / 效率工程师

### 派发纪律（血泪教训）

- **角色绑定规则约束**：错派角色 = 绕过该角色该过的关卡（作者亲历：UI 实现错派架构师 → 视觉对齐问题复发）
- **先按阶段选角色**，再用"改动文件路径 → 角色"映射表校验写入范围
- **跨端改动禁止一个 Agent 包办**：必须架构师出统一契约 → 各端实现者隔离写入范围并行

### 并行配额

- 同主线**最多 5 个子 Agent**（常态 4 + 1 备用）
- 派发时声明：交付什么 / 什么格式 / 写到哪 / 验收条件
- 完成后**先核验产物再关闭释放名额**——否则就是失控的并发进程

## 二、入口文件（CLAUDE.md / AGENTS.md）写作

### 第一原则：薄入口

入口只放**启动索引和硬边界**，不放具体步骤。具体步骤 → skill，硬规则 → rules，角色契约 → agents，背景决策 → docs。**入口本身只是一张地图**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### 入口 Agent 契约（写死）

- 编排者和收口者，**不是执行者**
- 只判断阶段/门禁/交接/派发
- 小型机械修订/索引更新/跑校验可自做，**其余默认派子 Agent**
- 不直接改生产代码，**不绕过门禁、评审、校验**
- 非致命问题**先记录 owner/route/证据/下一步继续**，不要停下来问
- 只有**致命错误或门禁明确卡住**才允许停

### 模板投影（反模式提醒）

入口真正的权威源是**模板文件**，CLAUDE.md / AGENTS.md 是从模板**投影**出来的。直接改投影文件 = 下次同步被覆盖。**多 Agent 协作里很容易踩**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

## 三、rules / docs / skills 三类目录

### 职责切分

| 目录 | 答什么 | 内容 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
|---|---|---| ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **skills** | **怎么做** | 具体步骤和流程 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **rules** | **必须遵守什么** | 硬约束、检查清单 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **docs** | **为什么是现在这样** | 架构、背景、长期决策记录 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

**核心好处**：同一条知识**只有一个权威位置**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### 一个 skill 的标准结构

``` ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
某个 skill/ ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
├── SKILL.md        # 薄入口：路由 + 职责 + 边界 + 输出契约 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
├── references/     # 按需加载的长内容 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
└── scripts/        # 确定性脚本（仅 script-backed skill） ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
``` ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

测试样例 → **平行的 evals 目录**（按 skill 名一一对应，不放 skill 内）。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### SKILL.md 固定骨架

frontmatter（name / 用于路由的 description「含适用/不适用/典型触发语」 / 层级 / 风险等级 / 是否人工复核）+ 职责边界 + 适用与不适用 + 工作方式（含"什么时候去读哪个 reference"）+ 按需加载 references 清单 + 输出与验证。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

**核心纪律**：SKILL.md 要薄。**它是路由卡不是知识库**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### skill 怎么引用 rule / docs / 知识库

- **references**（skill 自有长内容）：按需点名加载，**平时不占上下文**
- **rule**（硬约束）：不在 skill 正文抄，**靠路径和角色自动挂**——目录级规则按路径加载，角色绑定规则随角色加载，最硬的几条启动就常驻
- **docs**（长期知识）：**每条 docs 知识都必须有明确消费方**（某 skill/rule/角色引用它）——**没有消费方 = 孤儿知识**

**新 docs 知识入系统时，必须顺手补上谁会用它**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### script 硬要求

- 优先标准库 + POSIX shell，少引外部依赖
- 写状态文件**原子写入**，并发加锁
- 命令包装器**只调配置里声明过的入口**
- 完整日志落盘，主会话只回传摘要
- **新脚本必须配测试**，改流程脚本要跑回归
- 脚本是用来兜住确定性的，**自己不可靠就失去意义**

## 四、Skill 三层架构

### 三层职责（严格不重叠）

- **编排层（orchestrator）**：通常 1 个，维护状态机、派发控制权，**不干具体活**
- **阶段层（phase）**：对应交付链路每段（需求/设计/开发/评审/测试/发布），管输入输出和门禁
- **原子层（atom）**：单一确定能力，**只做一件事，不编排别的 skill，不发明命令**

### 阶段层关键设计：gate 四态

| Gate | 含义 | 处置 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
|---|---|---| ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **pass** | 通过 | 进下一阶段 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **blocked** | 卡住 | 附负责人和回退路径 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **not_required** | 本阶段对该模块不适用 | 放行（例：纯后端模块 UI 还原阶段） | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **risk_accepted** | 有问题但显式接受 | 留痕继续 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

**核心纪律**：**没有证据时，宁可卡住也不要假装完成**。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### 节点清单：单一事实来源

每个节点声明：属于哪一层 / 怎么执行（脚本 vs 模型推进）/ 路由描述（含"适用/不适用/典型触发语"）/ 输入输出 / 可用工具 / 风险等级 / 是否人工复核。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### 节点间三种 edge

| Edge | 含义 | 驱动方 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
|---|---|---| ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **handoff** | 阶段间流转 | 编排者驱动 | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **dynamic_load** | 子 Agent 新上下文动态加载能力 | **用什么加载什么，不全塞进去** | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
| **semantic** | 证据依赖 | 例："发现候选"只产候选地图，定点证据必须下游证据 skill 收敛，**不能看到候选就当结论** | ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

### 为什么要分层

变化频率和失败模式不同： ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
- 编排逻辑**很少变**（一变就全局）
- 阶段契约**中等频率变**（改一段输入输出）
- 原子能力**最常变**（每次只动一个点）

**混在一起没法只改一层而不担心其他层崩**。分层后每个能力**独立路由、独立测、独立改**，不会悄悄拖动其他部分。 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

## 下一篇预告

**测试三件套**： ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
1. **对照**：同题配 skill vs 不配 skill 跑两遍，比差在哪（避免把通用规则的功劳算到 skill 头上） ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
2. **存档**：模型每次真实回答存为文件、提交进代码库，跑完能复查而非跑完就忘 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]
3. **不用大模型打分**：裁判自己也不稳（今天给 8 分明天给 6 分），用写死的、对错一目了然的检查项来判 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

## 一句话总结

> 复杂任务的 spec 核心是**三件资产**：工作流怎么编排、skill 怎么组织、知识库怎么建连。把这三件分别说清楚，比写一段更长的提示词管用得多。

## 与 wiki 既有内容关系

- **[[entities/claude-code-dynamic-workflows-multi-agent-orchestration|Claude Code Dynamic Workflows 多Agent编排]]**（696 行 9 source）：jiagoux/thariq 视角（6 模式/3 失败/10 场景）↔ 古法程序员视角（spec 写作/skill 三层/gate 四态/edge 三种）。**互补不重复**
- **[[entities/spec-as-aios-anti-entropy-architecture-gaode-ai-native-series-2|高德 Spec as AI OS：反熵增架构]]**（274 行）：都强调 spec 结构化；高德更宏观（OS 级反熵增），古法程序员更落地（文件目录/skill 分层/edge 种类）
- **[[entities/harness-engineering|Harness Engineering]]**（290 行 5 source）：理论 + 5 制品 + 3 阵营；古法程序员的"skill 三层 + edge 三种 + gate 四态" = **Harness 概念的工程实现映射**

## 深度分析

### 多 Agent 编排：角色是规则的载体，不是分工标签

古法程序员反对"一个 Agent 从头干到尾"的理由有两层。表层是上下文会爆、职责会糊——一个 Agent 既做需求分析又写代码又做评审，到后面连自己当前是哪个身份、该守哪条规矩都分不清 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:33]；深层则是一个结构性事实：**角色与规则绑定**。各端实现者被派出时会自动加载对应平台的硬约束清单，而架构师不会——所以错派角色不只是"分工不对"，而是**让该过的关卡整体失效**，作者亲历把端上 UI 实现错派给架构师后视觉对齐问题复发 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:48]。这把"选角色"从调度问题升级为安全边界：规则约束跟着角色走，角色派错等于规则被静默卸载。

编排者与执行者的契约同样体现这种边界思维：编排者只判断阶段、门禁、派发与是否继续，不写业务代码 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:35]；契约写死"非致命问题先记录 owner、route、证据、下一步再继续，只有致命错误或门禁明确卡住才允许停" ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:76-79]。这条契约针对的是多 Agent 链路最真实的失败模式——Agent 一遇到小问题就停下来等拍板，跑十分钟问八次。并行侧用资源配额兜底：同主线最多 5 个子 Agent（常态 4 + 1 备用），派发时声明交付物、格式、落点、验收条件，完成后先核验产物再释放名额，否则多 Agent 会退化成"一群失控的并发进程" ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:56-60]。

### Skill 三层架构：按变化频率切分，按引用网连接

三层架构（编排层维护状态机不干具体活、阶段层管各段输入输出与门禁、原子层单一确定能力）背后的判据是**变化频率与失败模式的差异**：编排逻辑很少变但一变就是全局，阶段契约中等频率变、改的是一段的输入输出，原子能力最常变但每次只动一个点——混在一起就"没法只改一层而不担心其他层崩" ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:203-211]。这是经典的关注点分离，但分层轴不是抽象层级而是**变更代价**，因此分层后每个能力可被独立路由、独立测、独立改 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:211]。

分层之外，skills/rules/docs 三类目录构成一张**引用网**：skill 正文保持薄——它是路由卡不是知识库，把平台细节、反模式、长模板堆进去等于每次召唤让它读一篇论文，召唤判断反而被淹没 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:121]；长内容拆进 references 按需点名加载，走到那一步才进上下文、平时不占 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:127]；rule 不在 skill 正文里抄，靠目录级路径和角色绑定自动挂载，最硬的几条启动常驻，权威源只有一份 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:131-137]；docs 强制"每条长期知识有明确消费方"，否则就是孤儿知识——写下来没人读、改了没人知道 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:143-145]。scripts 层兜住确定性：凡有唯一正确做法的事写成脚本钉死，缩小 Agent 自由发挥的空间 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:153]。与 [[entities/claude-code-dynamic-workflows-multi-agent-orchestration|Claude Code Dynamic Workflows 多Agent编排]] 的"模式/失败/场景"视角相比，这里给出的是同一问题的文件级落地。

### Gate 四态机：给不确定性建模，而不是假装成功

gate 四态（pass / blocked / not_required / risk_accepted）本质是对"阶段结论"的状态机建模：not_required 承认阶段 × 模块二维矩阵里存在不适用组合（纯后端模块的 UI 还原阶段），直接放行而不要求伪造证据；risk_accepted 把"有问题但继续"从隐瞒变成显式接受、留痕继续的决策；blocked 强制附负责人和回退路径，把卡住变成可移交状态 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:174-179]。核心纪律"没有证据时，宁可卡住也不要假装完成" ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:181] 是整个编排体系的诚实性底线——它与入口契约的"非致命记录后继续"共同划出一条线：**可以带问题前进，不可以带假结论前进**。

四态机的落点是节点清单作为单一事实来源（每个节点声明层级、执行方式、路由描述、输入输出、可用工具、风险等级、是否人工复核 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:185-193]）与三种 edge（handoff 编排者驱动流转、dynamic_load 用什么加载什么、semantic 证据依赖）^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:197-201]。其中 semantic edge 的纪律最容易被忽视："发现候选"只产候选地图，定点证据必须由下游证据 skill 收敛——**不能看到候选就当结论** ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md:201]。这与 [[entities/spec-as-aios-anti-entropy-architecture-gaode-ai-native-series-2|高德 Spec as AI OS：反熵增架构]] 的反熵增视角互为印证：结构化 spec 之所以能反熵增，正是因为每条状态流转都有唯一权威定义与显式留痕。

## 实践启示

1. **用"三件套"结构组织复杂任务 spec**：不要写一个巨大的 prompt——拆分为 (1) 工作流编排文件（定义 Agent 分工和 gate 条件）、(2) skill 目录（按三层结构组织）、(3) 知识库（规则+文档+示例）。每个文件独立可测试 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]。

2. **为每个关键步骤定义 gate 状态**：不要假设所有步骤都会成功——为每个步骤明确 gate 条件（pass/blocked/risk_accepted），并定义 blocked 态的升级路径（人工介入 or 自动重试） ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]。

3. **投资原子 skill 的复用性**：在三层 skill 架构中，原子 skill 的复用价值最高。优先将通用能力（文件读写、API 调用、格式转换）封装为原子 skill，而不是在每个阶段层 skill 中重复实现 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]。

4. **eval 用确定性检查项替代 LLM 评分**：对于自动化测试，优先使用写死的、对错一目了然的检查项（文件是否存在、格式是否正确、关键字段是否出现），而不是让 LLM 打分。LLM 评分只用于人工 review 环节 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]。

5. **CLAUDE.md 作为薄入口 + 模板投影**：不要把所有规则写进 CLAUDE.md——保持它为"薄入口"（指向 rules/docs/skills 目录），用模板投影机制将详细规则注入到具体任务上下文中。这避免了 context window 浪费 ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]。

## 相关实体

→ [[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex|原文存档]] ^[raw/articles/gufabiancheng-spec-for-complex-tasks-cc-codex.md]

- [[entities/claude-code-multi-agent-collaboration-多智能体协作体系设计|Claude Code 多智能体协作体系设计]]
- [[entities/harness-engineering|Harness Engineering]]
- [[entities/agent-loop-engineering-handbook-8-questions-chen-jin-tencent-self-2026|Agent Loop 工程手册 8 个未解问题]]
- [[entities/claude-code-dynamic-workflows-jiagoux-architect-perspective|jiagoux 架构师视角 Dynamic Workflows]]
- [[entities/agent-harness-architecture-deep-dive-aksahy|Agent Harness 架构深度]]
- [[moc/multi-agent-coordination|MOC]]
