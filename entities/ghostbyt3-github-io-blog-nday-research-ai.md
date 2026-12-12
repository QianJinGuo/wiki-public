---
title: "N-Day Research with AI: Using Ollama and n8n | Nikhil&#x27;s Cybersec Blog"
created: 2026-05-16
updated: 2026-12-11
source: "[[raw/articles/ghostbyt3-github-io-blog-nday-research-ai|原文存档]]"
type: entity
value: 7
tags: [ai]
review_value: 7
sources: [raw/articles/ghostbyt3-github-io-blog-nday-research-ai]
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# "N-Day Research with AI: Using Ollama and n8n | Nikhil&#x27;s Cybersec Blog"
## N-Day Research with AI: Using Ollama and n8n | Nikhil&#x27;s Cybersec Blog
|N-Day Research with AI: Using Ollama and n8n | Nikhil&#x27;s Cybersec Blog Gh0stByt3 Blog Tags About Home Blog Tags About Published on March 21, 2026 N-Day Research with AI: Using Ollama and n8n Research Background I have been working on N-day research for the past year, focusing specifically on Microsoft components. During this time, I developed several tools to support and streamline my research. Some of these tools include: Diffrays - https://github.com/pwnfuzz/diffrays It leverages IDA Pro and the IDA Domain API to extract pseudocode of functions and perform structured diffing between patched and unpatched binaries. WinDriver-EXP - https://github.com/ghostbyt3/WinDriver-EXP This repository includes PoC exploits for vulnerabilities in Windows drivers, showcasing flaws that can result in privilege escalation, arbitrary code execution, or other security risks. Ghidra-Headless-VT - https://github.com/ghostbyt3/ghidra-headless-vt Simple Python scripts to automate Ghidra&#x27;s version tracking from the command line. Nday-Automation - Private This utilizes the MSRC API to find specific components, runs Ghidra Headless VT, generates a report, and sends it to Notion for further manual analysis. Since there is a growing trend toward AI-driven analysis, I wanted to evaluate whether an AI model could analyze patched and vulnerable functions and independently identify the underlying vulnerability. This approach could be especially useful for initial triage and enabling faster analysis. So, I decided to experiment with the tools I already have and extend my workflow further. I started by deploying a local LLM and building from there. Local LLM Setup It is pretty easy to deploy a local LLM with Docker and Ollama, this is not a guide but it might help to get start with it. Also, choosing a proper model is based on your machine. Having a powerful GPU gives you better LLM to be run locally. Let’s start with installing Ollama in docker. docker run -d -v ollama:/root/.ollama -p 11... [truncated]^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

## 深度分析
### 1. 技术架构分层
该方案并非单点工具，而是形成了**三层架构**：^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

| 层级 | 组件 | 职责 |
|------|------|------|
| 提取层 | Ghidra Headless VT / Diffrays | 从补丁/漏洞二进制中提取函数级差异 |
| 分析层 | Ollama (qwen3-coder:30b) + n8n AI Agent | 基于 RAG context 进行漏洞推理 |
| 知识层 | Qdrant 向量数据库 | 存储历史 CVE 笔记、博客文章，形成知识检索增强 |
这是一个**自动化漏洞初筛系统**的典型设计思路——不追求 AI 直接输出精确 CVE 编号，而是通过结构化 diff + LLM 推理生成候选报告，供人工复核。 ^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

### 2. RAG 集成的实际价值
作者在 n8n 中引入了三个 RAG 输入源：^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]


- RSS Feed 订阅安全博客
- 手动 URL 提交
- 文档直接上传
这些数据经 embedding model (qwen3:embedding) 转为向量后存入 Qdrant。AI Agent 在分析目标函数时，会先检索向量库中的相关上下文，再生成报告。这一步至关重要——直接让 LLM 从零分析陌生的二进制 diff 效果很差，但有历史漏洞模式作为参考，检索增强能显著提升推理准确性。 ^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

### 3. Token 瓶颈与工程妥协
模型上下文窗口是核心限制。作者使用 tiktoken 计算 token 长度，将 prompt 压缩到约 20k tokens 以确保模型有足够 reasoning space。这直接导致： ^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

- 无法一次性发送所有补丁函数 diff
- 可能漏掉实际漏洞所在的 patched function
- 依赖人工经验选择优先分析的函数
这是当前架构的**最大工程取舍**——以 token 换推理质量。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]


### 4. 与传统 N-day 研究流程的对比
| 维度 | 传统方式 | 本方案 |
|------|----------|--------|
| 人工介入点 | 全程需要 | 仅初筛 + 报告复核 |
| 速度 | 慢，单个 CVE 可能需数天 | 快，自动化流水线 |
| 准确性 | 高（专家判断） | 中等（LLM 幻觉限制） |
| 成本 | IDA Pro 授权 + 人力 | 消费级 GPU + 开源模型 |
本质上这是一个**人机协同**的定位，而非全自动漏洞发现。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]


### 5. n8n 集成的隐性成本：补丁式工程
作者并非开箱即用：官方 n8n Docker 镜像自带的 @langchain/ollama 包存在缺陷，他在自定义 Dockerfile 中手动安装 @langchain/ollama@1.0.3，并把修补过的 utils.* 文件复制进容器内 ollama 包的目录，再切换到 node 用户运行。这说明低代码平台与本地 LLM 生态对接时仍会踩到依赖层面的坑——"低代码"降低的是编排门槛，而非长期维护成本；任何把 n8n + 本地 Ollama 视为零摩擦方案的预期都需要修正。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

### 6. 端到端数据流与反馈回路
完整链路是：私有工具 nday-automation.py 通过 MSRC API 锁定补丁组件 → Ghidra Headless VT 做版本跟踪并提取 patched/vulnerable 函数 → 经 webhook 推给 n8n → AI Agent 检索 Qdrant 知识库生成报告 → 报告头部拼接 Preface（二进制基本信息、patched 函数、新增函数元数据）→ 推送到公开仓库 nday-automation-ai，并计划对每个 Patch Tuesday 持续运行。值得特别注意其中的**反馈回路**：新生成的报告会回写进 Qdrant 知识库以"进一步改进"。这形成自我增长的语料，但也埋下污染风险——若某份报告含幻觉结论，它会在后续分析中被当作"历史经验"检索回来，错误可能自我强化。作者没有提及对回写内容做质量门禁，这是复刻该方案时最值得补上的一环。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

### 7. 数据清洗本身也由 LLM 承担
RSS 与手动 URL 两条入库路径抓到的是原始 HTML。作者没有用正则或 HTML 解析库做清洗，而是交给一个独立的 "Document Processor" AI Agent，通过精心设计的 prompt 完成去噪、结构化抽取并转为干净文档，再经 qwen3:embedding 向量化写入 Qdrant。也就是说，这套系统里 LLM 同时扮演 **ETL** 与**分析**两种角色：清洗质量直接决定知识库质量，而知识库质量又决定分析层 RAG 检索的上限——这是一条容易被低估的隐性依赖链，清洗环节的失败是静默的、且会向下游累积。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]

### 8. AI 层的真实定位：叠加在成熟静态分析管线之上
作者已有一年聚焦 Microsoft 组件的 N-day 研究积累和一整套自研工具链：Diffrays 基于 IDA Domain API 做补丁前后伪码的结构化 diff，Ghidra-Headless-VT 提供命令行版本跟踪，WinDriver-EXP 沉淀了 Windows 驱动漏洞 PoC。AI 并未替代这些工具，而是在"提取差异"之后插入一个初筛层——这决定了它的天花板：diff 提取质量（选错函数、漏函数）是 LLM 无法自救的上游问题。模型侧同样分层：2.6GB 的 qwen3:4b-q4_K_M 用于轻量验证与 CLI 交互，qwen3-coder:30b 承担真正的分析（作者估计 7B 级上下文约 2k tokens，30B 级约 8k–16k tokens）。另外整个方案并非预先设计：RAG 是实验中途意识到价值后追加的。这种"先跑通、再增强"的渐进演化路线，比一次性架构设计更贴近个人研究者的现实约束。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]


## 实践启示
1. **小模型足够做初筛**：4B 参数的 qwen3:4b-q4_K_M 可本地运行，30B 的 qwen3-coder:30b 用于分析阶段——分层使用模型能兼顾速度与推理能力。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
2. **n8n 作为工作流编排层**：低代码可视化 workflow 降低了自动化流水线的搭建门槛，特别适合串联 webhooks、数据处理节点和 AI Agent。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
3. **RAG 是必要投资**：没有历史上下文库，纯 LLM 分析二进制 diff 的效果会大打折扣。对于专注特定厂商（本文是 Microsoft）的安全研究员，建议持续积累该厂商的 CVE 分析笔记并向量化。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
4. **自动化报告不等于最终结论**：生成的报告应作为人工审查的起点，而非直接提交。LLM 可能在相似代码模式上产生合理但错误的推断。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
5. **上下文窗口管理是工程难点**：实际部署时需要像作者一样，用 token 计算工具动态裁剪输入，而非简单截断。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
6. **开源工具链可行性**：整个链路（Docker + Ollama + n8n + Qdrant + Ghidra）均可免费搭建，对于资源有限的独立安全研究员具有较高的参考价值。^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]
## 相关实体
- [[entities/affirmmapsroadto100bgmvwithcardaicommerc]]
- [[entities/amazon-quick-research-agentic-multi-source-citation]]
- [[entities/building-web-search-enabled-agents-with-strands-and-exa]]
- [[entities/build-real-time-voice-streaming-with-amazon-nova-sonic-and-webrtc]]
- [[entities/fine-tune-llm-with-databricks-unity-catalog-and-amazon-sagemaker]]

→ [[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md|原文存档]]^[raw/articles/ghostbyt3-github-io-blog-nday-research-ai.md]