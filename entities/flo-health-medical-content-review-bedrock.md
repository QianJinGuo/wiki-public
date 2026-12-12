---
title: Scaling medical content review at Flo Health with Amazon Bedrock
created: 2026-07-24
updated: 2026-12-10
type: entity
tags: [ai, llm, aws, bedrock, health, content-review]
sources: [raw/articles/flo-health-medical-content-review-bedrock]
confidence: 0.65
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Scaling medical content review at Flo Health with Amazon Bedrock – Part 2

## 摘要

Flo Health 工程团队基于 AWS Generative AI Innovation Center 的 PoC，构建了一套基于 Amazon Bedrock 的 AI 驱动的医疗内容审核与生成系统。该系统通过引入专门的 AI Judge（分别负责医疗准确性、法律合规、品牌风格等维度），结合 MACROS 架构和 Retrieval Augmented Generation (RAG)，将每篇内容的审核时间缩短了 60%，内容吞吐量翻了三倍，且无需扩大医疗团队。^[raw/articles/flo-health-medical-content-review-bedrock.md]

## 核心要点

- **AI Judge 分工架构**：为不同审核维度（医疗准确性、法律合规、品牌风格）分别配置独立的 AI Judge，每个 Judge 拥有独立的 prompt 和测试集，可独立迭代优化而不产生回归问题^[raw/articles/flo-health-medical-content-review-bedrock.md]
- **分层模型选择策略**：针对不同任务选用不同层级的 Claude 模型——Haiku 用于轻量分类和例行分析，Sonnet 用于高保真内容生成和复杂推理，在成本和质量之间取得平衡^[raw/articles/flo-health-medical-content-review-bedrock.md]
- **YAML 替代 JSON**：作为输出格式，YAML 的缩进式结构比 JSON 更加鲁棒，解析错误显著减少；Amazon Bedrock 后推出结构化输出功能可进一步解决格式一致性问题^[raw/articles/flo-health-medical-content-review-bedrock.md]
- **结构化反馈循环**：将每次专家修正转化为可复用的规则和示例，重复错误减少 70% 以上，例行合规修正减少 80%^[raw/articles/flo-health-medical-content-review-bedrock.md]
- **三层验证体系**：内部医疗指南检查 → 外部可信医学来源验证 → 人类专家终审，确保 AI 始终作为智能助手而非替代品^[raw/articles/flo-health-medical-content-review-bedrock.md]

## 关键技术架构

### MACROS 架构适配

Flo Health 的内容管道采用 MACROS 模式——将长文本拆分为可管理的片段（content chunks），这与 Flo 的 Contentful CMS 中内容存储为预分块格式（graph steps）天然契合。每个 step 再细分为 button text、title、description 等更小的片段，逐一提交给 AI Judge 评估^[raw/articles/flo-health-medical-content-review-bedrock.md]

### AI 内容生成管道

生成管道采用多阶段 Chain-of-Thought 提示策略：^[raw/articles/flo-health-medical-content-review-bedrock.md]


1. **知识检索**：从 Amazon S3 知识库中通过语义搜索检索相关医学指南、规则和上下文信息^[raw/articles/flo-health-medical-content-review-bedrock.md]
2. **内容结构化**：使用 Claude 模型从模板库中生成 step-by-step 内容流，保持格式化一致性^[raw/articles/flo-health-medical-content-review-bedrock.md]
3. **验证反馈**：对生成内容进行医学准确性和品牌合规校验，如果发现问题则触发自动重处理^[raw/articles/flo-health-medical-content-review-bedrock.md]

### 渐进式内容呈现

系统采用渐进式加载策略——每阶段的中间结果就绪后立即展示，用户无需等待整个管道完成即可开始审核输出，显著提升了使用体验。架构包含 Amazon API Gateway 维护实时通信、AWS Step Functions 编排端到端工作流、DynamoDB 管理状态和元数据^[raw/articles/flo-health-medical-content-review-bedrock.md]

### 具体案例优于抽象规则

项目过程中团队发现，随着规则集不断膨胀，规则之间会出现冲突，使模型难以正确排序。向规则中注入具体示例（few-shot examples）比单纯说明"要做什么、避免什么"效果更好，显著提升了输出遵从度^[raw/articles/flo-health-medical-content-review-bedrock.md]

## 深度分析

### 三层验证的机制拆解：AI 负责预标注，人类握有终审权

生产实现的三层验证不是三个并列的检查器，而是一条逐层降低人力成本的流水线：第一层用内部医疗指南的既定规则扫描内容、标记潜在问题并给出修正建议；第二层与可信外部医学来源交叉验证——循证临床决策工具、同行评审期刊、监管机构出版物；第三层医疗专家在流线化界面中终审，界面高亮每处内容应用了哪些规则、并直接链接相关来源。两个容易被忽略的机制细节：其一，AI 预筛查把专家的起点从"空白页"变成"预标注文档"，需要专家注意的段落已被圈出、初步合规检查已经跑完；其二，系统把每次生成实际引用的来源清单持久化在内容旁边，专家可以直接验证引用而无需手动检索。审核时间缩短 60% 的真正来源，是"找证据"这个最耗时环节被前置自动化，而不是 AI 替专家做了判断。^[raw/articles/flo-health-medical-content-review-bedrock.md:29-33] 沿工作流拆开看，这套设计覆盖三个阶段：起草前的智能预筛（标记待验证的医疗声明）、写作中的实时反馈（医疗准确性、风格合规、引用要求在送达专家前就被发现）、以及增强版专家评审——专家聚焦于验证 AI 洞察和需要人类判断的复杂医学细节。^[raw/articles/flo-health-medical-content-review-bedrock.md:115-121]

### 失败模式与工程对策：幻觉、规则冲突、格式漂移

医疗内容场景对通用 LLM 暴露三类典型失败模式，Flo 对每一类都给出了工程化对策。幻觉——模型生成没有任何事实依据的医疗信息——用 RAG 加来源强制来防御：推理时只从 S3 知识库语义检索相关指南、规则和医学知识注入上下文，叠加第三方可信医学来源，使每个论断都可回溯（参见 [[concepts/rag-retrieval-augmented-generation|RAG]]）。^[raw/articles/flo-health-medical-content-review-bedrock.md:25-25] ^[raw/articles/flo-health-medical-content-review-bedrock.md:77-79] 规则冲突随项目规模出现：规则集膨胀后规则之间互相矛盾，模型难以正确排序优先级；团队实测结论是用具体示例（few-shot）展示"我们实际的意思"，比陈述"要做什么、避免什么"更能显著减少错误——这是 [[concepts/prompt-engineering-fundamentals|prompt 工程]] 中"示例优于规则"的一次生产级验证。^[raw/articles/flo-health-medical-content-review-bedrock.md:109-111] 格式漂移表现为 JSON 括号结构容易产生无效输出，YAML 的缩进式结构容错性更好、调试更容易；Bedrock 后来推出的结构化输出把格式约束从 prompt 层上移到 API 层，成为第三种选择。^[raw/articles/flo-health-medical-content-review-bedrock.md:105-107] 三类对策共同指向一个原则：不指望模型"更聪明"，而是用检索、示例和结构约束系统性收窄出错空间；生成管道末端的验证步骤还构成闭环——医学准确性与品牌合规校验发现问题时自动触发重处理，创作者只会拿到通过校验的输出。^[raw/articles/flo-health-medical-content-review-bedrock.md:97-97]

### 评测方法：每个 Judge 一套测试集，首遍准确率是核心指标

系统的可信度不是靠人工抽查维持的，而是靠可测量的评测体系（与通用 [[concepts/evaluation-harness-design|评测 harness 设计]] 同构）。每个 AI Judge 拥有独立的 prompt 和独立的训练/测试示例集，用合成数据与真实匿名案例混合构建；每个 Judge 用不同模型实测后，按质量阈值、风险等级、延迟、运营成本四要素选型。^[raw/articles/flo-health-medical-content-review-bedrock.md:43-45] ^[raw/articles/flo-health-medical-content-review-bedrock.md:127-129] 这个设计的关键推论是：衡量单位是每个 Judge 的首遍准确率（first-pass accuracy），而非整条管道的笼统准确率——首遍准确率持续提升直接转化为"对 AI 输出做全面复核"的需求下降，这正是人力节省的可计量来源。风险分级嵌入选型逻辑：医疗安全等高风险检查优先保证准确性与可靠性，简单低风险检查用更轻的模型达标即可。^[raw/articles/flo-health-medical-content-review-bedrock.md:45-45] 规划中的置信度评分将把评测从事后度量推进为路由依据：与医疗专家共同定义，基于合规历史、指南优先级和内容复杂度打分，让低风险内容走快速审核通道、高风险内容接受额外审查。^[raw/articles/flo-health-medical-content-review-bedrock.md:131-133]

### 成本/延迟权衡与人类终审的经济学

分层模型策略支撑整个系统的经济性：轻量分类与例行分析（如判断用户想生成几步内容）用更快、更便宜的 Haiku；高保真生成与复杂推理（起草细微的医学解释、以特定共情语气改写段落）才调用 Sonnet。^[raw/articles/flo-health-medical-content-review-bedrock.md:69-73] MACROS 的预分块策略与 Contentful 中按 graph steps 预分块存储的内容模型天然契合，审核粒度进一步下探到 button text、title、description 级片段，每段运行一列专项 Judge 而非单个大 prompt；Judge 回复直接作为生成修订的输入，修改建议以高亮形式呈现在编辑熟悉的 Contentful 界面中，人类评审逐行决策。^[raw/articles/flo-health-medical-content-review-bedrock.md:47-55] 这个粒度选择同时改善两端：AI 判断更聚焦，人类终审从通读全文变成逐行确认。底层经济学是硬约束——医疗专家平均每篇内容花 7 个工作日，合格人才稀缺、招聘困难、扩编成本高昂，"招更多审核者"在医疗场景不可持续，因此系统目标是放大（amplify）既有专家的时间而非替代他们。^[raw/articles/flo-health-medical-content-review-bedrock.md:21-23] 最终结果——审核时间 -60%、例行合规修正 -80%、重复错误 -70%、吞吐量 ×3 而医疗团队不扩编——验证了"AI 提供覆盖面与效率、人类保留最终决策权"这一分工；成功关键不是全自动，而是专项 Judge、结构化反馈循环与分层模型选型的组合。^[raw/articles/flo-health-medical-content-review-bedrock.md:123-125] ^[raw/articles/flo-health-medical-content-review-bedrock.md:151-151]

## 实践启示

1. **从 PoC 到生产的渐进式迁移策略**：Flo Health 选择逐步扩大 AI 能力边界，通过持续验证建立信任。这比一次性全量替换更可控，也更容易获得团队认同。

2. **为每个 AI Judge 建立专属测试集**：结合合成数据和真实匿名案例，持续衡量每个 Judge 的首遍准确率，减少对 AI 输出的全面复核需求。

3. **模型分层选择是 ROI 最大化的关键**：不应对所有任务使用最强模型。为简单分类任务使用 Haiku、为复杂生成任务使用 Sonnet 的分层策略，在保持质量的同时控制了推理成本。

4. **具体示例比抽象规则更有效**：当 prompt 规则集膨胀到相互冲突时，注入具体示例（few-shot examples）是更可靠的改进方式。建议团队在积累了一定规则后，主动转向"规则 + 示例"的混合模式。

5. **用户信任通过透明度建立**：向用户展示 AI 的每一步判断依据和引用来源，比隐藏"黑箱"更能建立长期信任。Flo Health 在 UI 中高亮 AI 建议的变更、提供来源链接的设计值得借鉴。

## 相关实体

- [[entities/ai-native-company-transformation|企业 AI Native 转型]]
- [[entities/backend-ai-friendly-standards-path-alitech|后端 AI 友好架构]]
- [[concepts/rag-retrieval-augmented-generation|RAG]]
- [[entities/enterprise-agent-orchestration|企业 Agent 编排]]
- [[entities/ai-native-development-workflow|AI Native 开发工作流]]

→ [[raw/articles/flo-health-medical-content-review-bedrock|原文存档]]
