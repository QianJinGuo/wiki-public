---
title: "蚂蚁阿福医疗 Agent：从 0 到生产的工业级工程化落地"
created: "2026-07-14"
updated: 2026-12-09
type: "entity"
tags: [ant-group, medical-agent, healthcare, agent-engineering, evaluation, agentic-rag, memory, inference]
confidence: 0.9
provenance_state: "extracted"
sources: [raw/articles/ant-group-medical-agent-afu-qcon-2026]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 蚂蚁阿福医疗 Agent：从 0 到生产的工业级工程化落地

> 蚂蚁集团医疗健康资深专家郭春晓在 QCon 2026 北京的分享，全面覆盖医疗 Agent 在评测体系、上下文工程、Agentic RAG、记忆系统和训推优化的工业级实践。^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md]

## 医疗 Agent 独特挑战

> **零容错医疗场景**：一个致命回答可能就是一个家庭的悲剧。医疗 Agent 与其他领域的 Agent 有根本性差异——必须严格遵循循证逻辑（诊断必须依据指南和教科书），追求可解释、可复现、符合指南推理链的确定性输出，同时面对长期记忆缺失和严格的数据合规风险。^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md]

零容错、循证逻辑（诊断必须依据指南）、确定性要求（可解释/可复现/符合指南推理链）、长期记忆缺失、风险合规（数据泄露超 50 条可能触刑）。

## Agent 研发范式

传统 TDD → Benchmark 驱动 → **Badcase 驱动**快速迭代。关键转变：**代码数据化**——把逻辑转化为数据去训练模型。^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md]

### 评测体系（EBPP）
- 评测集起点 = Badcase，不是丢给质量团队
- 自动化评测从 12 天缩短到小时级
- 多 rubric 评估（不是唯一解）
- 样本量 + 区分度 + 人机对齐（1-2 个月/场景）
- Benchmark 会 overfitting，需 Badcase 持续补充

## 上下文工程

结构化 20-30% + 非结构化混合；保留用户 query；**渐进式策略**（先看目录）；主子 Agent 上下文共享（返回 Index 而非原文）。原则：**非必要不搞 multi-agent**。^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md]

## RAG → Agentic RAG

从单次检索演进到多跳 Agentic 检索。合成多跳问题的核心：从知识图谱提取最长子问题。模型选型：强工具调用蒸馏 Claude，写作/分析蒸 Gemini，交互 HTML Gemini 最强。

## 记忆系统

**遗忘比记忆更重要**——感冒过了就得遗忘。^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md]
- 病例级长期记忆（生命周期+病程推理）
- 百分之百确认才结合用户信息
- 替人咨询识别 + 主体识别
- 结构化 + Summary 双路

## 训推优化

- KV cache 管理（改上下文策略不能丢 KV cache）
- Prefill/Decode 分离 + 异构卡搭配
- BF16→FP8/INT8 计算压缩
- Speculative Decoding：蚂蚁开源 SpecFog，50→120 token/s
- >32K 与 <32K 不同部署策略
- Agent RL 训推框架解耦

## 深度分析

### 零容错场景把质量观从"生成"扭转为"验证"

医疗 Agent 面对的是双重硬约束：产品层面，一次致命回答的代价是一个家庭的悲剧；合规层面，医疗数据泄露超过 50 条就可能触犯刑法^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:19-24]。这两条约束决定了阿福的核心工程立场——大模型的概率性生成与医疗所要求的可解释、可复现、符合指南的确定性推理之间存在根本张力，因此系统的工程重心不在让模型"更聪明"，而在给概率性输出套上循证约束：每个诊断结论都必须能回溯到指南与教科书，推理链必须经得起复核。这实际上把传统 AI 系统的"生成质量"问题改写成了"验证质量"问题，与 [[entities/agent-评测方法论与体系设计|Agent 评测方法论与体系设计]] 中评测先行的思路同源，但在医疗场景被推到极端。

### Badcase 驱动迭代与代码数据化：能力获取的两个转变

研发范式的演进（传统 TDD → Benchmark 驱动 → Badcase 驱动）的实质，是把"什么是正确"的定义权从开发者手中移交给业务现实^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:26-30]。评测集以 Badcase 为起点而非把问题丢给质量团队，意味着质量边界由"业务不能接受什么"来划线，而不是由"模型擅长什么"来划线；自动化评测把单轮评估从 12 天压缩到小时级，评测因此从发布前的验收仪式变成了可以嵌进每一次迭代的内环^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:34-38]。但评测集是易腐资产——Benchmark 会随时间被 overfitting，必须靠 Badcase 持续补充；评测集还须同时满足区分度（能评出能力差距）、样本量充足、评判与人对齐三项要求，其中人工校准一个场景约需 1-2 个月，这是医疗评测无法完全外包给自动化流水线的部分^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:38-41]。

与之配套的是"代码数据化"：过去遇到新逻辑的思路是改代码，现在把逻辑转化为数据去训练模型^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:26-30]。这一转变改变了系统的维护单位——从 IF-ELSE 规则变成训练样本与评测用例。它也解释了为什么蚂蚁不自训医疗基座，而是按任务特性选择蒸馏源：强工具调用蒸馏 Claude，写作与分析战略框架蒸馏 Gemini，交互场景写 HTML 亦以 Gemini 最强^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:58-63]。能力获取由此变成"按需蒸馏、按场景选型"的组合决策，而非单一基座模型的大而全。

### 上下文与记忆：在单轮会话与病程两个时间尺度上治理信息

上下文工程处理的是单次会话内的信息选择：约 20-30% 的关键信息做结构化、压缩时保留用户 query（问题远比回答重要）、先看目录再决定是否读全文的渐进式策略^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:47-51]。主子 Agent 协作时，长文档委派给子 Agent、只返回 Index 而非原文——这是把信息的"使用权"与"所有权"分离：主 Agent 保留判断所需的地图，不背负全文的注意力负担。配套的架构纪律是"非必要不搞 multi-agent"：在零容错场景里，每增加一层 Agent 间通信就多一类难以归因的错误来源，架构简洁本身就是安全属性^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:51-52]。

记忆系统则在病程这个更长时间尺度上工作，其最反直觉的取舍是把遗忘放在比记忆更优先的位置——感冒好了相关症状就应当被遗忘，因为过期的临床信息与缺失的信息同样危险^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:65-73]。方案上是病例级长期记忆（生命周期 + 病程推理）、结构化信息与 Summary 双路结合，再叠加遗忘机制，与 [[concepts/memory-consolidation-decay|记忆固化与遗忘]] 的一般框架相通。医疗特有的确认文化则是独有设计：数据冲突要让用户确认、百分之百确认才结合用户信息、"不敢激进"被写成显式原则；替人咨询识别（区分"我自己"和"我家小孩"）更说明医疗记忆的难点从检索正确性转移到了主体识别^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:67-71]。

### 训推协同：把推理效率当作交互体验的底座

SpecFog 把推理速度从 50 提到 120 token/s（约 2 倍），这个数字对医疗对话不是炫技——咨询场景的可用性直接取决于流式输出的速度感^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:75-81]。更值得注意的是系统层与应用层的耦合约束："改上下文策略不能丢 KV cache"意味着上下文工程与推理缓存必须协同设计，应用侧改一个上下文策略可能让推理侧缓存全部失效^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:75-77]。部署层面按负载分型：Prefill 用计算强的卡、Decode 用 HBM 高的卡，配合 BF16→FP8/INT8 计算压缩；超过 32K 与 32K 以内采用不同部署策略，等于承认长文档分析与多轮对话是两类工作负载^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:78-80]。最上层，Agent RL 训练框架与 Agent 代码解耦使训练迭代与推理优化互不阻塞；蚂蚁还系统性开源了包括 SpecFog、Agent RL 框架在内的整套技术栈，为 [[concepts/speculative-decoding|推测解码]] 等公开技术谱系提供了生产级实证^[raw/articles/ant-group-medical-agent-afu-qcon-2026.md:82-86]。

## 实践启示

1. **评测体系是医疗 Agent 的第一道防线**：不要先投模型再补评测，而是让评测驱动研发。EBPP 框架的起点是 Badcase 而非 Benchmark，这确保了评测的真实性和业务对齐度。

2. **遗忘机制比记忆机制更值得投入**：医疗场景中，过期信息的危害不亚于信息缺失。蚂蚁的"病例级长期记忆"配合理想的遗忘策略——感冒好了就忘掉症状——是医疗隐私合规和诊断准确性的关键设计。

3. **蒸馏是比 Fine-tuning 更务实的模型策略**：蚂蚁不是自己训练医疗基座模型，而是针对不同子任务从 Claude、Gemini 等模型蒸馏。强工具调用蒸馏 Claude，写作分析蒸馏 Gemini——按需蒸馏，而非大而全。

4. **结构化设计与渐进式披露是敏感场景的标配**：20-30% 的关键信息结构化+用户 query 保留+先看目录再读全文的渐进式策略，这套组合拳显著降低了长上下文中的信息丢失和注意力偏移。

5. **训推框架解耦是规模化部署的前提**：Agent RL 训练框架与推理框架的解耦，使蚂蚁能够独立优化推理路径（SpecFog、Prefill/Decode 分离）而不影响训练迭代，反之亦然。

## 相关实体

- [[entities/agent-评测方法论与体系设计|Agent 评测方法论与体系设计]] — 更通用的 Agent 评测体系设计
- [[entities/agent-harness-production|Agent 生产化 Harness]] — 与医疗 Agent 的生产化工程模式有交叉
- [[entities/rag-vector-knowledge-graph-ontology|RAG 向量与知识图谱融合]] — Agentic RAG 的技术背景
- **推测解码技术** (Speculative Decoding) — SpecFog 所在的技术谱系
- [[entities/agent-harness-production|Agent 生产化工程范式]] — 与蚂蚁的 Badcase 驱动研发范式相关

→ [[raw/articles/ant-group-medical-agent-afu-qcon-2026|原文存档]]
