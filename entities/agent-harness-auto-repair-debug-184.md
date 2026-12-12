---
title: "Agent Harness 开始自动修复：系统级 Debug 最高提升 18.4 点"
created: 2026-08-15
updated: 2026-12-11
type: entity
tags: [ai, agent, harness, debug, self-repair, 可观测性, 论文解读]
sources: [raw/articles/agent-harness开始自动修复系统级debug最高提升184点]
confidence: 0.7
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Agent Harness 开始自动修复：系统级 Debug 最高提升 18.4 点

很多 LLM agent 的失败看起来像是模型没想明白：工具调错了、上下文漏了、答案提前交了。但在复杂任务里，问题往往不在模型本身，而在模型外部的 agent harness——执行环境、工具接口、上下文与记忆、生命周期编排、可观测性、验证与治理策略共同决定了模型每一步能看到什么、能做什么、何时停止。论文 *From Failed Trajectories to Reliable LLM Agents* 提出的 HarnessFix，核心判断是失败轨迹不应只被当作打分反馈，而应被当作结构化证据，用来定位哪一步失败、哪段 harness 机制造成了失败、应该用多大范围的修改去修复它。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

作者在 GAIA、SWE-Bench Verified、AppWorld 和 Terminal-Bench 2.0 Verified 四个 benchmark 上评估 HarnessFix，报告相对初始 harness 的提升为 6.3 到 18.4 个百分点，平均比 human-designed harness 高 6.3 个百分点，也比自动 self-evolution/repair baseline 高 6.9 个百分点。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

## 为什么只改 prompt 不够：harness 的 7 层职责

agent 系统的行为在运行时由 prompt、工具描述、检索上下文、控制器、验证器和环境反馈共同塑造，一次失败轨迹里模型消息、工具调用、环境观察和中间状态交织，很难直接对应到某个 prompt 模板或编排代码。动机研究分析了 30 个流行开源 LLM agent 仓库和约 57,780 条开发记录，其中 26,174 条（45.3%）被归为 harness 相关，覆盖 Execution、Tool Interface、Context/Memory、Lifecycle、Observability、Verification 和 Governance 共 7 层职责，其中 Lifecycle、Tool Interface 和 Observability 几乎出现在全部 30 个仓库中。这解释了为什么 outcome-driven 的自进化方法容易改得过宽——只看最终成功率，未必知道失败证据在哪里，更未必知道该改工具接口、上下文构造、完成条件还是验证脚本。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

## HTIR：把轨迹变成可归因证据

HarnessFix 的第一步是构造 Harness-aware Trace Intermediate Representation（HTIR）：把轨迹拆成 TraceStep（保存请求/响应消息、角色、执行状态及对外部 artifact 的影响），重建 TraceLink（数据流链接和控制流链接），并建立 implementation anchor——把可疑 runtime step 锚定到可编辑的 harness artifact（prompt 模板、工具规范、适配器、控制器、日志钩子或验证脚本），让失败归因从「这次执行错了」推进到「应该修哪类机制」。以 AppWorld 为例，工具文档要求 user_email 但请求省略该字段、API 返回 success 却无预期状态变化、completion guard 仍允许 finalization——HTIR 把数据流、控制流和缺失的副作用串起来，诊断指向具体的 harness 缺陷。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

## 从 flaw record 到有边界的修复

修复阶段并不让 agent 自由编辑整个仓库，而是把多条失败轨迹中反复出现的诊断合并成 flaw record，再映射到 scoped repair operators：Tool Interface 层对应 tool-schema narrowing、argument validation、error-message repair；Lifecycle 层对应 loop guarding、verification-gated finalization；Verification 层对应 expected/actual state comparison、effect-evidence completion guarding 等。修复 specification 明确目标、可编辑 artifact、禁止触碰的范围和必须满足的行为，validation agent 检查补丁是否在范围内、是否降低目标 flaw 出现频率、是否引入不可接受回归。对跨 prompt、工具、状态和验证逻辑的系统，「先诊断、再限域修复」的顺序比盲目搜索更稳。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

## 实验结果与边界

诊断质量支持上述解释：Full HTIR 在人工标注诊断集上达到 85.0% step accuracy、83.8% cause accuracy、81.3% implementation anchor accuracy 和 86.2% harness-layer macro-F1，raw trace 对应指标只有 55.0%、53.8%、50.0%、58.4%。消融实验显示 prompt-only repair、去掉 trace-grounded diagnosis、去掉 scoped repair operators 都会降低表现；跨模型迁移实验中，用 GPT-5 mini 修好的 GAIA harness 在 Claude Sonnet 4.5、DeepSeek V3.2、Qwen3.5 Plus 和 Gemini 3 Pro 上仍带来 5.5 到 9.5 个百分点提升，说明部分修复针对的是模型共享的 harness 机制。边界在于：它依赖可获得的轨迹、可定位的 harness artifact 和可执行的验证集——缺乏可观测性或没有可靠回归检查时，修复质量会受限。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md]

## 深度分析

### prompt-only 修复为何停滞：七层职责栈才是真正的修复面

动机研究的层分布为整套方法定了坐标：30 个流行开源仓库、约 57,780 条开发记录中 45.3% 属 harness 相关，问题散布在 Execution 到 Governance 共七层，其中 Lifecycle、Tool Interface、Observability 几乎覆盖全部仓库。换句话说，失败质量的主体并不集中在 prompt 一处；只调提示词相当于在七层栈里只够到一层，其余六层的缺陷原样保留，改进很快触顶。outcome-driven 自进化停滞得更早，原因不在搜索不努力而在信号缺失：它只看最终成功率，拿不到「失败证据落在哪一层」的信息，于是把本该查表定位的工程缺陷当成调参问题盲搜，容易改出过宽甚至无关的变更。七层分布由此把「改 prompt 收效有限」从经验观察升级为结构性解释——系统性分散的缺陷必须逐层定位，而这是 prompt 视角天然看不到的（参见 [[concepts/harness-engineering-framework|Harness 工程框架]]）。后文的 HTIR 归因与限域修复，都建立在这个坐标之上。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:42-48]

### 轨迹如何变成证据：trace → flaw record → 限域修复的管线

HTIR 回答的是证据的可归因性：TraceStep 保留请求/响应、角色、执行状态与对外部 artifact 的影响，TraceLink 重建数据流与控制流，implementation anchor 再把可疑 runtime step 钉到 prompt 模板、工具规范、验证脚本这类可编辑物上。AppWorld 例子展示了串联的力量——文档要求 user_email 而请求省略、API 报 success 而状态不变、completion guard 仍放行提交，三个孤立异常被链起来后，结论落在「错误暴露不足、完成条件不验证副作用」这类机制层面，而非「模型漏填一个字段」。归因指标证明表示层的投入确实兑换成了精度：Full HTIR 各项 accuracy 全面领先 raw trace 约 30 个百分点。在此之上，跨轨迹复现的诊断合并为 flaw record（共同根因、所属层、证据），修复才有稳定输入，整条管线才真正闭环。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:50-66,96]

### 有边界的修复纪律：为什么不让 agent 自由改仓库

flaw record 到补丁之间的一段是方法论的纪律核心：每条记录映射到与其 harness 层绑定的有限算子（tool-schema narrowing、verification-gated finalization、effect-evidence completion guarding 等），修复 specification 明确目标、可编辑范围、禁区与必须满足的行为，validation agent 逐项审查补丁是否越界、是否真的降低目标 flaw 频率、是否引入回归。对比 [[concepts/agent-self-improvement-loops|Agent 自改进闭环]] 式的开放式自我修改，这是对动作空间的主动收缩：harness 同时横跨 prompt、工具、状态、验证多个子系统，无约束搜索既慢又极易改出新缺陷；预定义算子把每次修复约束为一次可审查的机制替换。消融实验为这份纪律定了价——去掉 scoped repair operators 或 regression-aware acceptance 都会掉分。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:44-48,74-80,98]

### +18.4 分证明了什么、没证明什么

证明的部分：四个 benchmark 上相对初始 harness 提升 6.3 到 18.4 个百分点，端到端平均高于 human-designed harness 6.3 分、高于 self-evolution/repair baseline 6.9 分；^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:88-92] 面对最强的 Meta-Harness 仍保有 2.6 到 5.0 分优势，对方 token 消耗还多出 63.5% 到 100.5%；跨模型迁移中 GPT-5 mini 修好的 harness 在四个异构模型上仍带来 5.5 到 9.5 分提升——说明相当一部分修复命中了模型共享的机制性错误，而非对某个模型行为的过拟合，「先诊断再限域修」比「多搜几轮」既便宜又稳。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:94-100] 没证明的部分：它没有训练更强的模型，也不主张所有 agent 失败都能靠 harness 修掉；方法踩在三个前置条件上——轨迹可获得、artifact 可定位、存在可执行验证集，缺了可观测性或回归检查，修复质量随之下滑。因此 +18.4 分应读作「修复面对准了」的回报，而非「harness 能兜底一切失败」的许诺。^[raw/articles/agent-harness开始自动修复系统级debug最高提升184点.md:104-108]

## 实践启示

1. **为 agent 系统建立结构化轨迹层**：不要只存日志文本，按 TraceStep + TraceLink（数据流/控制流）记录，失败时才能做归因而非凭感觉调 prompt。
2. **把每条 harness 缺陷锚定到可编辑 artifact**：prompt 模板、工具 schema、适配器、验证脚本都应显式归位，让「修哪一层」有落点。
3. **用 scoped repair operators 约束修复范围**：按 harness 层预定义有限修复算子，配合修复 specification（目标、可编辑范围、禁止项），而不是让 agent 自由改仓库。
4. **验收以 flaw 频率下降加回归检查为准**：补丁必须在验证集上证明降低了目标 flaw 出现频率且不引入回归，不接受「成功率看起来变高」。
5. **优先补齐 Lifecycle / Tool Interface / Observability 三层**：动机研究显示这三层缺陷几乎遍布全部 30 个开源仓库，是最高频的可靠性杠杆。
6. **先诊断后修复，警惕 outcome-driven 自进化改过宽**：只看最终成功率的方法可能调出更好的工作流，却不知道失败证据在哪；trace-grounded diagnosis 应先于任何自动修复。

## 相关实体

- [[concepts/agent-self-improvement-loops|Agent 自改进闭环]]
- Agent 可观测性
- [[entities/agent-harness-observability-production|Agent Harness 生产可观测性]]
- [[concepts/harness-engineering-framework|Harness 工程框架]]
- [[concepts/evaluation-harness-design|评测 Harness 设计]]

→ [[raw/articles/agent-harness开始自动修复系统级debug最高提升184点|原文存档]]
