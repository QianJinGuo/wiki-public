---

title: "OpenAI models and Codex on Amazon Bedrock are now generally available"
created: 2026-06-02
updated: 2026-12-06
type: entity
tags: [openai, codex, aws, bedrock, ga]
source: [[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-]]
confidence: 0.75
provenance_state: inferred
review_value: 7
sources: [raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# OpenAI models and Codex on Amazon Bedrock are now generally available

## Key takeaways

  * GPT-5.5, the most advanced frontier model from OpenAI, is generally available on Amazon Bedrock. Pricing matches OpenAI first-party rates.


  * Codex on Amazon Bedrock is generally available with pay-per-token pricing. Inference runs through Bedrock, and usage counts toward your existing AWS commitments.



One month after our [expanded partnership announcement](https://www.aboutamazon.com/news/aws/bedrock-openai-models), GPT-5.5, GPT-5.4, and Codex are now generally available on [Amazon Bedrock](https://aws.amazon.com/bedrock/), giving you access to frontier models and the OpenAI coding agent for software development. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:23-23]

Amazon Bedrock is the platform for building and running AI applications and agents at production scale. [OpenAI models on Bedrock](https://aws.amazon.com/bedrock/openai/) run on Amazon Bedrock's next-generation inference engine, built for high performance, reliability, and security. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:25-25]

**The most capable  OpenAI model on Amazon Bedrock** ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:27-27]

GPT-5.5 grasps your intent faster and handles multi-step tasks autonomously, excelling at writing and debugging code across large code bases, analyzing data, generating documents and spreadsheets, and operating software across multiple tools until a task is complete. The improvements are most significant in agentic coding and knowledge work, where real progress depends on sustaining context and taking action over time. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:29-29]

Both GPT-5.5 and GPT-5.4 are built for complex, multi-step tasks and are available in the Amazon Bedrock model catalog today. You can call them through the Responses API on Amazon Bedrock and pay the same per-token rate as direct from OpenAI with no additional fees. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:31-31]

[Bedrock's inference engine](https://aws.amazon.com/blogs/machine-learning/exploring-the-zero-operator-access-design-of-mantle/) gives you your own isolated queue with automated capacity management, so your performance stays predictable, even under heavy load. As each request runs, its full state is captured durably and continuously, so if hardware fails or a node restarts mid-call, your request picks back up where it left off instead of starting over. Every call inherits the governance controls you already use across AWS: IAM permissions, VPC and PrivateLink isolation, KMS encryption, and AWS CloudTrail audit logging. Your prompts and responses are not used to train models and are not shared with model providers. These protections extend to GPT-5.5 and GPT-5.4 on Amazon Bedrock. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:33-33]

> _"At Amgen,  we're focused on applying advanced AI in ways that may help accelerate the delivery of potential new therapies while equipping our teams with advanced tools. OpenAI's GPT-5.5 and frontier models offer compelling advances in capability, quality, and consistency that matter in a field where the questions are complex and the standards for scientific accuracy and decision quality are exceptionally high. Making these models available on AWS gives us an important new path to explore and scale those capabilities within the responsible AI framework, including, security, governance, and operational frameworks across the enterprise."_
> 
> _–  Sean Bruich, Senior Vice President, Chief Technology Officer at Amgen_

**Accelerate software development with Codex on Amazon Bedrock** ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:39-39]

Codex is the OpenAI coding agent for AI-powered software development. More than 5 million people use Codex every week to write, refactor, debug, test, and validate code across large codebases. Codex holds context across entire repositories, reasons through ambiguous failures, checks assumptions using tools, and carries changes through surrounding code with awareness of how systems connect. With GPT-5.5 powering inference, Codex completes the same work more efficiently and with higher quality compared to prior model versions. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:41-41]

[Codex on Amazon Bedrock](https://developers.openai.com/api/docs/guides/amazon-bedrock) is available through the Codex App, the Codex CLI, and IDE integrations with Visual Studio Code, JetBrains, and Xcode, with all model inference routed through Amazon Bedrock. Inference stays within your selected Region to meet data residency requirements. You pay per token with no seat licenses and no per-developer commitments, so you can get started fast and scale access as you go. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:43-43]

> _"Autodesk is  the technology platform for the people who design and make the world around us. Workflows like building design are highly iterative, requiring precision, coordination, and continuous refinement across teams. With OpenAI models and Codex now generally available on Amazon Bedrock, our teams are evaluating how frontier AI capabilities and AI-powered development tools on scalable, secure AWS infrastructure can help accelerate development workflows and support more informed decision-making for our customers."_
> 
> _– Ritesh Bansal, VP of Analytics Data, Agentic  AI and AI/ML Platform at Autodesk._

## **What's  next**

During our expanded partnership announcement, we introduced Amazon Bedrock Managed Agents, powered by OpenAI. Coming soon, it will let you deploy production-ready agents built on the OpenAI agent harness, delivering faster execution, sharper reasoning, and reliable steering of long-running tasks. Every agent will operate with its own identity, log every action for auditability, and run with all model inference on Amazon Bedrock. To stay up to date, sign up through the [interest form](https://pages.awscloud.com/GLOBAL-ln-GC-openai-bedrock-interest.html). ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:51-51]

We will continue expanding the OpenAI capabilities available on Amazon Bedrock as new advances arrive. That includes Daybreak, the OpenAI vision for changing how software is built and defended. Daybreak, which includes cyber models and Codex Security, is designed to help cyber defenders identify vulnerabilities, review code for risk, and guide remediation across the development lifecycle. When Daybreak becomes available on Bedrock, security teams will be able to adopt it through the governance and operational frameworks they already use on AWS. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:53-53]

## **Get started**

GPT-5.5 and GPT-5.4 are available today in the Amazon Bedrock model catalog. Check the [AWS Regions page](https://docs.aws.amazon.com/bedrock/latest/userguide/models-region-compatibility.html) for availability. For documentation and a step-by-step walkthrough, see the [Amazon Bedrock documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-cards-openai.html) and the [getting started blog](https://aws.amazon.com/blogs/aws/get-started-with-openai-gpt-5-5-gpt-5-4-models-and-codex-on-amazon-bedrock). ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:57-57]

* * *

## About the author

### Bharat Sandhu

Bharat Sandhu leads AI/ML marketing for Amazon Web Services, covering silicon, models, training, inference, and agents. His team's mission is to help customers build, deploy, and scale AI applications and agents faster, more securely, and at lower cost. ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:65-65]

---

## 深度分析

### 1. 合作路径重构：OpenAI 模型经 Bedrock 直达 AWS 的多云意义

此次 GA 是双方扩大合作宣布约一个月后的落地动作，GPT-5.5、GPT-5.4 与 Codex 同时进入 Amazon Bedrock 模型目录 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:23-23]。对企业多云策略而言，关键变化有二：其一，调用通道收敛到统一平台——GPT-5.5 与 GPT-5.4 通过 Bedrock 上的 Responses API 调用，按 token 计费与 OpenAI 直连完全同价、不收附加费用 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:31-31]；其二，定价对齐 OpenAI 第一方费率 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:16-16]，消除了"经云渠道要付溢价"的顾虑。这意味着企业在同一 AWS 账户与治理边界内即可获得 OpenAI 前沿模型，无需为 GPT 系列单独维护跨云集成与第二套计费体系；结合 [[entities/agentcore-harness]] 的编排视角，多模型路由可以从"多供应商集成"收敛为单一平台层决策。

### 2. 推理基础设施：durable state capture 与 isolated queue 的生产级保证

Bedrock 推理引擎为 OpenAI 模型提供了两项与直连 API 有实质差异的机制 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:33-33]。一是 isolated queue 配合自动容量管理：请求拥有独立队列，重负载下性能仍可预测，为生产级 SLA 提供量化基础；二是 durable state capture：请求运行期间全量状态被持续、持久化地捕获，硬件故障或节点中途重启时请求从中断处恢复而非从头开始——这直击长时 agentic 任务的核心痛点：中断意味着上下文丢失、重复 token 消耗和不可预测的用户体验。同时，每次调用继承企业既有 AWS 治理栈（IAM 权限、VPC 与 PrivateLink 隔离、KMS 加密、CloudTrail 审计日志），且提示词与响应不用于模型训练、不与模型供应商共享 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:33-33]：治理与数据边界不是新增配置项，而是继承项，这是企业选择平台化路径而非直连的关键权重。

### 3. Codex 的商业化形态：按 token 计费 + 现有 AWS 承诺抵扣

Codex 作为 OpenAI 编码代理已有每周超过 500 万使用者的规模证据，其能力画像——跨整个仓库保持上下文、对模糊故障做推理、用工具校验假设、带着系统关联意识把改动贯穿到周边代码——全部围绕大型代码库场景构建 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:41-41]。交付形态覆盖 Codex App、CLI 与 VS Code、JetBrains、Xcode 集成，全部推理经 Bedrock 路由且锁定在所选 Region 内以满足数据驻留要求；计费上无座席授权、无按开发者承诺，纯按 token 付费 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:43-43]，且用量计入企业现有 AWS 承诺 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:19-19]。这与传统软件授权模式形成对照：编码代理的采购门槛从"签约"降到"用量"，FinOps 口径可并入 [[entities/aws-budget-bedrock-cost-governance]] 的既有承诺管理。

### 4. 路线图：Managed Agents 与 Daybreak 的平台化安全叙事

下一波是 Bedrock Managed Agents（powered by OpenAI）：基于 OpenAI agent harness 构建生产就绪 agent，强调更快执行、更锋利的推理与长任务的可靠引导，每个 agent 拥有独立身份并为每个动作留下可审计日志，推理全程留在 Bedrock ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:51-51]。更远期是 Daybreak：包含 cyber 模型与 Codex Security，定位是帮助网络防御者识别漏洞、审查代码风险、引导开发生命周期内的补救，其在 Bedrock 可用后安全团队可直接通过既有 AWS 治理与运营框架采纳 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:53-53]。两条路线的共同信号是：安全与代理能力与推理同栈交付，合规路径从"引入新工具链"收敛为"在现有框架内启用"，可结合 [[concepts/agentic-workflow-patterns]] 与 [[concepts/agent-security-architecture]] 提前规划评估。

---

## 实践启示

### 1. 生产级 Agentic 任务优先选 Bedrock 而非直连 OpenAI API

对于需要多步骤推理和跨工具调用的复杂任务（代码生成流水线、自动化数据分析），Bedrock 的 Durable state capture 保证硬件故障不导致请求中断。结合 Isolated Queue 可向业务方提供可量化的性能 SLA。建议将 [[entities/agentcore-harness]] 和 [[concepts/inference-optimization]] 纳入应用层架构设计参考。 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:33-33]

### 2. 利用现有 AWS 合约覆盖 OpenAI 模型费用

Codex on Bedrock 推理费用可计入企业现有 AWS 承诺用量。建议财务和采购团队梳理现有 AWS Spend Contract，将 OpenAI 模型推理纳入已有承诺范围，利用 Bedrock 统一账单简化多供应商管理。具体可参考 [[entities/aws-budget-bedrock-cost-governance]] 的 FinOps 流程扩展方案。 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:19-19]

### 3. 平行评估 Codex 与 Claude Code 在 Bedrock 上的企业适用性

Codex 无座机、无按开发者收费的模式打破了 AI 编程工具的企业采购门槛。建议在 [[entities/claude-code-aws-bedrock-guide]] 之外并行评估 Codex on Bedrock——在企业已有 AWS 治理框架（IAM 权限、VPC 隔离、CloudTrail 审计）内即可启用。Codex 的跨仓库上下文能力特别适合大型 monorepo 开发团队。选型框架参见 [[concepts/ai-coding-agent-from-helloworld-to-production]]。 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:41-43]

### 4. 关注 Bedrock Managed Agents (Powered by OpenAI) 发布节奏

即将推出的 Bedrock Managed Agents 基于 OpenAI agent harness 构建，提供更快执行和长任务可靠引导。建议通过 [interest form](https://pages.awscloud.com/GLOBAL-ln-GC-openai-bedrock-interest.html) 提前登记，结合 [[entities/agentcore-managed-harness]] 和 [[concepts/agentic-workflow-patterns]] 评估与现有 AgentCore 工作流的集成方案。 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:51-51]

### 5. 追踪 Daybreak GA 并评估安全工程扩展路径

Daybreak 和 Codex Security 在 Bedrock GA 后，企业安全团队可通过已有 AWS 治理框架（IAM 角色边界、VPC PrivateLink、KMS 加密、CloudTrail 审计链）满足合规要求，无需额外基础设施投入。建议提前梳理 agent security system 和 [[concepts/agent-security-architecture]] 框架，建立内部预警机制，在 Daybreak GA 后快速完成 POC。 ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:53-53]

---


## 相关实体

- [[entities/试用-amazon-bedrock-中的新控制台体验该体验针对兼容-anthropic-和-openai-的-api-进|试用 amazon bedrock 中的新控制台体验：该体验针对兼容 anthropic 和 openai 的 api ]]
→ [[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-|原文存档]] ^[raw/articles/openai-models-and-codex-on-amazon-bedrock-are-now-generally-.md:10-65]