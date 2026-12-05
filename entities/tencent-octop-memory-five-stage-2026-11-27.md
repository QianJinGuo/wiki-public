---
title: "Octop Memory：五环节可配置记忆库与'库提供原子能力、宿主决定产品策略'边界"
created: 2026-12-02
updated: 2026-12-03
type: entity
tags: [tencent, octop-memory, agent-memory, rawevent, candidate, atomcard, memory-tree, promotion-governance, write-path, recall-strategy]
sources: [raw/articles/tencent-octop-memory-five-stage-2026-11-27]
review_value: 8
review_confidence: 9
review_recommendation: strong
---

# Octop Memory：五环节可配置 Agent 记忆库

## 一句话结论

腾讯 Octop 多智能体框架的记忆子系统，把"记得住、查得准、改得对"拆成**五环节可配置流水线**（写入→提炼→晋升→召回→存储维护），元边界一句话：**"库提供原子能力，宿主决定产品策略"**——何时传入对话、何时提炼、选哪种召回，全部由宿主按生命周期编排。核心设计：证据（RawEvent）与结论（AtomCard）分层留存，候选（Candidate）经治理门禁才晋升正式记忆，冲突不静默抹除而是有序替代+完整审计（Journal）。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md]

## 一、写入：被动留存 × 主动保存双路

**被动留存**（capture_turn→RawEvent）：零打扰全自动沉淀，入口内置清洗（过滤过短噪音/剥离召回回显/剔除运行时报错/掩码密钥），把干净现场证据留给提炼与溯源。**主动保存**（memory_save 工具）：按事实/偏好/决策/任务类型直写正式记忆、跳过后台提炼——适合不想全量记录闲聊、只锁定关键结论。**双路协同**：Agent 调 memory_save 即时锁定"v2 新接口用 JSON，旧接口保持原样"立即生效；宿主后台 capture_turn 静默留存整段讨论——日后追问"当时为什么这么定"有据可查。用户手动维护的 USER.md/MEMORY.md 是始终生效的最高优先级基准。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md]

## 二、提炼：RawEvent→Candidate 可控节奏

从原始事件整理候选并记录引用关系（可溯源），并行提取 Episode（经历与情绪）。触发四档：回合后（最快入候选）/空闲（可配等待时长）/周期（按间隔集中）/按需（平时只留存，会话结束或手动时提炼）。深度可控：增量游标跳过已处理、max_candidates、max_tokens、是否刷新实体页 EntityPage、抽候选与刷页面分别用 light/heavy 模型（密集讨论先用轻量提候选，空闲再集中整理实体页）。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md]

## 三、晋升：治理门禁与冲突审计

Candidate 须过晋升流水线才成为原子记忆 AtomCard、挂载记忆树（root→branch→leaf）：**自动晋升**=价值评估→证据核验→实体归属消歧→重复合并→新旧冲突检查→采纳/合并/拒绝/挂起；**冲突不静默抹除**——旧记忆有序标记"已替代"并保留完整审计轨迹 Journal。**人工审批**：关闭自动晋升或证据冲突挂起时候选停在待审区——典型 catch：模型把"仅限 v2 新接口"简化成"所有接口统一 JSON"，人审时点开关联原始事件原话核对适用范围。reconcile_manual_documents 以手动文档为最高优先级，冲突普通记忆自动停用转待审。Agent 主动保存默认直写正式记忆，高风控业务可统一接入候选审核流。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md]

## 四、召回与 RAG 三问

召回按主被动双策略：宿主被动预取（提前补入关键记忆）vs Agent 主动查证（按需查阅留存证据）。把"光有 RAG 不够"归为三问：①找到的是用户明确要求/助手临时建议/工具当时返回结果（来源分级）；②结论能否回到留存对话或结果核对（可溯源性），只适用部分的条件有没有在整理时被丢掉（边界保留）；③新旧决定冲突时下一次协作沿用哪条（冲突治理）。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md]

## 深度分析

### 为什么五环节必须是"可配置"而非固定策略

固定记忆策略有天然两难：有时漏掉重要约定，有时检索过多无关背景；不同模型在"何时调用工具、能否继续查证"上的判断也不一致，宿主必须能按实际任务调整写入方式、提炼节奏、审核规则和召回时机。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:25] Octop 的解法是把最核心的边界画死——库提供原子能力，宿主决定产品策略：何时传入回合对话、何时安排后台提炼、选被动预取还是主动查证，全部由宿主按自身生命周期编排。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:37-38] 落到接口上是两层分工：底层配置控制提炼预算、晋升规则和召回策略，上层宿主选择写入路径、触发时机和执行顺序——可配置性不是参数堆砌，而是职责边界的架构表达。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:42]

可配置的自由度最终落在参数面上。以召回为例：搜索范围可配置主动搜索是否纳入宿主文件、原始对话是禁用、仅作兜底还是允许参与，以及不同来源的返回优先级；内容预算控制返回条数与注入文本长度，底层接口还可设 token 软预算与最大耗时上限；筛选策略可调排序权重、同一实体的结果上限和重复抑制阈值。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:82-86] 提炼侧同样有四档触发与深度旋钮（增量游标、max_candidates、max_tokens、轻重型模型分工）——旋钮存在的意义是让同一记忆内核适配不同的模型能力与业务风险，而不是让所有宿主迁就同一套默认值。

### 三层对象各司其职：RawEvent、Candidate、AtomCard

证据与结论分层是整条流水线的骨架。RawEvent 在入口即完成内置清洗（过滤过短噪音、剥离召回回显、剔除运行时报错、掩码密钥），只把干净的现场证据留给提炼与溯源；Candidate 在提炼时必须保留"仅限 v2 新接口、旧接口不变"这类限定条件并记录所引用的原始事件，方便后续对照来源；^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:52] 通过晋升的 AtomCard 才是可正式召回的原子记忆，挂载到 root→branch→leaf 记忆树上。召回端同样尊重分层：被动预取严格限定为已生效的 AtomCard，绝不把未治理的原始聊天兜底塞入 Prompt；^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:75] 主动检索则允许 Agent 向下穿透回看 RawEvent 与工具结果证据，核对当时的上下文依据。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:77]

分层背后是成本结构的分层：RawEvent 最便宜，留存不可再生的原始现场，查询命中率低但一旦丢失无从补救；Candidate 居中，模型提炼开销集中于此并随触发档位与预算参数弹性伸缩；AtomCard 最贵也最值得，只有通过治理的记忆才占用召回预算；并行的 Episode 轨道单独承载经历与情绪，不与事实性记忆争抢同一棵记忆树。理解这套成本结构，才明白"被动预取只注入 AtomCard"是性能与质量的联合边界而非保守设计。

### 冲突治理：有序替代 + 完整审计，而非静默抹除

新旧决定冲突时，旧记忆被有序标记"已替代"并保留完整审计轨迹（Journal）；自动检查发现证据冲突则挂起转人工。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:67] 人工审核的价值在案例里看得最清楚：模型曾把结论简化成"所有接口统一返回 JSON"，审核者点开候选关联的原始事件原话，核对出"仅限 v2 新接口"的真实适用范围——被丢掉的边界条件在晋升前被拦截。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:69] 手动档案（USER.md/MEMORY.md）经 reconcile_manual_documents 以最高优先级对齐，冲突的普通记忆自动停用转待审，人机两层记忆源由此不打架。第五环节的 GC 保留期设定还决定"多久以内的现场证据仍可回查"——审计与溯源能力最终由存储策略兜底。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:92]

审计轨迹的价值超出单次冲突裁决。Journal 让"这条记忆为什么被替代"成为可回查的问题，纠错因此能沉淀为流程改进的依据，而不是随着旧记忆的删除一同蒸发；手动档案最高优先级的设定则把最终解释权交还用户——当系统整理结果与人手写的基准冲突时，被停用的是机器版本，这为记忆系统划出"人不被自己的工具覆盖"的底线。

### 记忆编排与多 Agent 场景的耦合

配置自由度最终落在多智能体场景：不同职责的 Agent 匹配不同记忆形态——日常个人助理靠被动预取偏好、严谨研发助手的候选先过人审再成正式约定、强推理模型则关闭冗余预取、把记忆读写主动权交还模型。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:103-109] 同框架团队模式一侧的对照印证（协作形态细节来自同团队 Team Mode 对比 SuperAgent 的独立来源）：主持人只配置检索长期记忆的轻量工具，各专家保持独立隔离的记忆沉淀，互不混淆；协作链路上的上下文克制与记忆分层同构——专家答卷只给节选、历史讨论压缩为标注"仅供背景参考"的概要、原始全文归档到专属空间。2.0 规划进一步把单一 Agent 的"私有笔记本"演进为支持细粒度权限隔离与安全共享的多 Agent"团队知识中枢"。^[raw/articles/tencent-octop-memory-five-stage-2026-11-27.md:128]

这种耦合在产品侧收敛为"默认即最佳实践，高阶可按需精调"：普通用户零配置开箱即用，高阶开发者可随时调整提炼节奏、辅助模型与预算，或下探底层接口深度编排。三层对象是面向机器的分层，默认值是面向人的分层——复杂度被挡在默认配置之后，而不是摊在每个用户面前。默认值本身也是一次产品判断：把最常见的组合沉淀为开箱形态，把长尾组合留给控制台与底层接口，记忆系统因此同时服务新手与深度玩家，而不要求任何一方先理解全部参数。

## 实践启示

1. 记忆系统先画元边界再谈实现：库只提供原子能力，写入时机、提炼节奏、召回策略是产品策略，留给宿主按生命周期编排——可配置性本身就是架构，不是参数堆砌。
2. 重要结论主动锁定（memory_save 直写即时生效）与全量被动留存（capture_turn 静默留证）双路协同，日后才能回答"当时为什么这么定"。
3. 提炼候选时保留引用关系与适用范围等限定条件，晋升前人工才能对照原始事件核对——丢失边界的结论比没有结论更危险。
4. 冲突处理选"有序替代 + Journal 审计"，永不静默抹除；把证据冲突挂起转人审作为默认安全网。
5. 召回用主被动混合：核心约定由宿主被动预取兜底，细节追问由 Agent 主动穿透原始证据；召回接口设 token 软预算与最大耗时上限，避免拖慢响应。
6. 存储维护不是附件：GC 分级保留期、跨库迁移（JSONL / .hmpkg + 导入健康检查）与命名空间隔离，是长期运行记忆系统的前提而非可选项。

## 与相关实体的关系

- [[raw/articles/octop-team-mode-superagent-contrast-tencent-2026-11-16|Octop Team Mode 对比 SuperAgent]]：同框架前篇讲多智能体协作形态，本篇讲记忆子系统——互补。
- [[entities/anthropic-claude-managed-agents-platform-2026]] 与 mozhi always-on 版：Anthropic 五模块的 Memory 模块讲"存什么"（4 类文件），本篇讲"怎么治理"（写入/提炼/晋升/召回流水线+审计）——存取治理层互补。
- [[entities/claude-code-7-layer-memory-architecture]]：Claude Code 七层记忆是单 Agent 上下文内分层；Octop 是多宿主共享记忆库的治理架构。
- [[entities/harness-engineering]]："库提供原子能力、宿主决定产品策略"是 harness 边界原则在记忆域的实例化。

→ [[raw/articles/tencent-octop-memory-five-stage-2026-11-27|原文存档]]
