---
title: "Open Notebook"
created: 2026-06-26
updated: 2026-12-08
type: entity
tags: [ai, rag, notebook, knowledge-management, open-source, mcp, podcast, self-hosted]
sources: [raw/articles/open-notebook-open-source-notebook-lm-alternative]
confidence: 0.85
provenance_state: extracted
review_value: 7
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Open Notebook

Open Notebook 是一个开源的 AI 知识管理工具，定位为 Google [[entities/notebook-lm|NotebookLM]] 的自托管替代品。由 lfnovo 在 GitHub 上开源，MIT 协议，2025 年 10 月发布首个正式版。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


## 核心差异

与 NotebookLM 相比，Open Notebook 解决了三个关键限制：^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


1. **数据主权**：完全自托管，数据不离开用户硬盘
2. **模型自由**：支持 18+ AI 提供商（OpenAI、DeepSeek、Claude、Ollama 本地），不绑定单一供应商
3. **API 可编程**：暴露 REST API + MCP Server，可嵌入自动化工作流

## 技术架构

| 层 | 技术 |
|---|---|
| 后端 | Python + FastAPI |
| 前端 | Next.js + React |
| 数据库 | SurrealDB |
| AI 接入层 | Esperanto（统一 18 家提供商接口） |
| 部署 | docker-compose.yml，端口 8502 |

Esperanto 是关键抽象层——在 UI 里切换模型即可，无需手写适配代码。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


## 功能矩阵

### 多模型支持

Chat Model、Transformation Model、Embedding Model 三个槽位独立配置。支持推理模型（DeepSeek-R1、Qwen3 带思考链）。Ollama 本地跑可零成本使用。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


### 播客生成

比 NotebookLM 更强：支持 1-4 个 AI 说话人，每个可独立配置音色、角色、语言。Episode Profile 可定义主题、风格、时长。TTS 后端支持 ElevenLabs、OpenAI TTS、Google TTS、Edge-TTS。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


### RAG 聊天

基于 [[concepts/retrieval-augmented-generation-rag|RAG]] 的对话系统：向量检索 → 上下文注入 → LLM 生成。支持全文/摘要切换（小灯泡功能），回答标注引用来源可溯源。支持多会话（NotebookLM 尚无此功能）。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


### 双层搜索

- 全文搜索：精确关键词匹配
- 向量语义搜索：跨概念匹配（如"用户登录"匹配"鉴权模块"）

搜索范围跨所有笔记本。

### 内容转换

自动 Dense Summary + 自定义 Content Transformations 规则（如提取 PDF 中的竞品价格信息成表格）。AI 笔记与来源资料有关联标记。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


### MCP 集成

作为 [[concepts/model-context-protocol-mcp|MCP Server]] 接入 Claude Desktop 和 VS Code，实现：^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]

- VS Code 中 AI 插件实时引用知识库技术文档
- Claude Desktop 搜私有知识库回答问题

REST API（端口 5055）支持全功能编程调用：上传资料、建笔记本、聊天、生成播客。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


## 已知局限

- **单用户**：不支持多人协作
- **引用功能基础**：无 NotebookLM 的原文高亮定位
- **大文件性能**：纯 CPU 跑 Embedding 时大 PDF 处理慢
- **成熟度**：2025 年 10 月才发正式版，仍在快速迭代

## 与 NotebookLM 对比

| 维度 | Open Notebook | NotebookLM |
|------|--------------|------------|
| 部署 | 自托管（Docker） | 云端（Google） |
| 数据 | 本地 | Google 服务器 |
| 模型 | 18+ 供应商 | 仅 Gemini |
| 播客 | 1-4 说话人 | 2 人固定 |
| API | REST + MCP | 无 |
| 协作 | 单用户 | 多用户 |
| 定价 | 免费（自付模型费） | 免费 |
| 引用 | 基础 | 原文高亮 |

→ [[comparisons/ai-knowledge-tools-comparison|AI 知识工具全景对比]]

## 深度分析

### 自托管知识工具的数据主权价值

Open Notebook 的核心定位不是"更好的 NotebookLM"，而是"数据主权优先的 NotebookLM"。在企业场景中，将内部文档上传到 Google 服务器是不可接受的；在个人场景中，敏感笔记（医疗、财务、法律）也不应离开本地。Open Notebook 通过 Docker 自托管解决了这个根本性问题，代价是需要用户自己管理部署和维护^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:11-13]。

### Esperanto 抽象层的工程价值

18+ AI 提供商的统一接入层（Esperanto）是 Open Notebook 的关键工程决策。这不仅解决了"供应商锁定"问题，更实现了"按场景选模型"的灵活性：Chat 用 Claude、Embedding 用 OpenAI、Transformation 用 DeepSeek，三个槽位独立配置。这种设计让知识工具从"绑定单一模型"升级为"模型编排平台"^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:21-22]。

### 播客生成的差异化竞争

Open Notebook 支持 1-4 个 AI 说话人（NotebookLM 固定 2 人），每个可独立配置音色、角色、语言。这不是功能堆砌，而是瞄准了内容创作者的需求：技术文档可以生成"专家访谈"风格，商业报告可以生成"分析师讨论"风格。TTS 后端支持 ElevenLabs、OpenAI TTS、Google TTS、Edge-TTS，进一步降低了语音生成的成本和门槛^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:49-50]。

### MCP 集成打开了自动化工作流

作为 MCP Server 接入 Claude Desktop 和 VS Code，意味着知识库不再是孤立的应用，而是 Agent 生态的一部分。VS Code 中 AI 插件可以实时引用知识库技术文档，Claude Desktop 可以搜私有知识库回答问题。REST API（端口 5055）进一步支持全功能编程调用，让知识管理嵌入自动化管线^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:65-69]。

### 单用户限制是当前最大瓶颈

不支持多人协作是 Open Notebook 与 NotebookLM 的最大差距。在团队场景中，知识管理天然是协作活动——多人共同编辑、评论、引用同一份知识库。这个限制决定了 Open Notebook 目前更适合个人或小团队使用，而非企业级部署。^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md]


### 多模型槽位与双层搜索：检索质量的三重设计

从检索质量的角度看，Open Notebook 把 RAG 链路里最影响结果质量的几个环节都做成了可替换部件：Chat、Transformation、Embedding 三个模型槽位各自独立选型，DeepSeek-R1、Qwen3 这类带思考链的推理模型可以只在深度分析场景启用^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:33-37]。检索侧则是全文精确匹配与向量语义搜索并行的双层结构——用"用户登录"能命中写成"鉴权模块"的资料，说明语义层理解的是意图而非字面^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:65-69]。这种拆分让用户可以拼出"本地 Embedding 保数据不出门 + 云端强模型管生成"的分层方案：隐私敏感的环节留在本地，性能要求高的环节交给云端。相比之下，NotebookLM 的检索与生成绑定在同一套云端模型栈里，用户对任何环节都没有替换权^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:29-29]。多会话聊天把不同话题隔开^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:65-65]，则是知识库长期使用中防止上下文互相污染的必要设计。

### 引用溯源与来源关联：可信知识库的底线工程

回答标注引用来源、能定位到"哪份资料的哪一段"，这个能力决定了一个知识工具是被信任还是被逐句人工验证^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:59-63]。小灯泡开关让每份资料在全文与摘要两种注入粒度间切换，本质是把上下文窗口的分配权交还用户：粗读用摘要省预算，精读用全文保细节。AI 笔记的约束同样值得注意——笔记被明确设计为从上传资料中提炼，每条笔记与来源资料之间都有关联标记^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:75-79]。这让笔记成为进入原始来源的入口而不是替代品，与 [[concepts/retrieval-augmented-generation-rag|RAG]] 检索的可溯源回答构成同一哲学：生成内容必须能回指证据。知识工具一旦丢掉这条底线，用户对每条回答都要复核，使用成本反而高于不用工具。

### 自托管的成本结构：两分钟启动与真实运维门槛

"两分钟拉起来"是真实体验，但它度量的是安装而非拥有。前提是常驻 Docker Desktop^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:91-93]；首次配置要求把默认的 OPEN_NOTEBOOK_ENCRYPTION_KEY 改成自己的密钥^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:99-103]——这类安全步骤在云端产品里由厂商代劳，自托管后变成用户必须理解并执行的义务，跳过它就意味着带着文档化的默认密钥运行。资料入库后由后台自动完成向量化和索引^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:45-45]，大文件处理速度则取决于本机配置^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:125-125]。自托管并没有消灭成本，而是把订阅费换成了维护时间与硬件投入——这是"数据主权优先"工具的共同定价方式，选型时应计入总拥有成本而不是只看免费标签。

### 对比视角：差距清单反衬的云产品护城河

把两边能力清单摆在一起看，NotebookLM 仍然守住的几样东西恰好是云 SaaS 的典型护城河：多人协作（明确单用户，团队场景被排除）与原文高亮定位的引用体验^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:125-125]，外加云产品固有的零运维。Open Notebook 换来的是另一侧的筹码：模型自由（任何提供商，包括本地 Ollama）^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:17-19]、1-4 说话人加 Episode Profile 的播客控制力^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:53-55]、以及 REST API 加 MCP 带来的可编程性——它被评价为不是又一个聊天套壳，而是能嵌进日常开发工具链的东西^[raw/articles/open-notebook-open-source-notebook-lm-alternative.md:117-123]。这场交换的赌注是：对个人与知识工作者，数据主权与可编程性的价值高于协作与打磨。自托管开源项目的常见路径是先补齐功能平价、再攻生态特性，协作能力因此成为判断它能否从个人工具走向团队平台的关键观察点。

## 实践启示

1. **数据主权是知识工具选型的首要考量**：敏感文档（内部代码、商业计划、个人笔记）应优先选择自托管方案，而非上传到云端
2. **模型灵活性比单模型性能更重要**：选择支持多提供商的知识工具，避免被单一供应商锁定。Esperanto 式的抽象层是值得投入的工程设计
3. **MCP 集成让知识库从"应用"升级为"基础设施"**：知识库应暴露 API 和 MCP 接口，让 Agent 和开发工具能直接引用
4. **播客生成是知识工具的差异化功能**：对于内容创作者，AI 播客生成比传统的"总结+问答"更有吸引力
5. **关注 Open Notebook 的协作功能演进**：单用户限制是当前最大瓶颈，团队协作能力的加入将决定其能否从"个人工具"升级为"团队平台"

## 相关链接

- GitHub: https://github.com/lfnovo/open-notebook
- → [[entities/notebook-lm|NotebookLM]] — Google 的对标产品
- → MCP 协议生态 — MCP 集成的技术背景
- → [[raw/articles/open-notebook-open-source-notebook-lm-alternative|原文存档]]
