---

title: "OpenClaw + Amazon Bedrock + Amazon EKS 联动实践：打印机包装质检助手实战"
created: 2026-06-01
updated: 2026-12-09
type: entity
tags: ['aws', 'bedrock', 'openclaw', 'eks', 'quality-control', 'manufacturing']
source: [[raw/articles/openclaw-amazon-bedrock-eks-printer-qc]]
confidence: 0.7
review_value: 7
sources:
  - raw/articles/openclaw-amazon-bedrock-eks-printer-qc
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# OpenClaw + Amazon Bedrock + Amazon EKS 联动实践：打印机包装质检助手实战

> 使用 OpenClaw + Amazon Bedrock + Amazon EKS 构建打印机包装质检 AI Agent 的实战教程，包含完整的代码示例和架构设计。

## 核心内容

## OpenClaw + Amazon Bedrock + Amazon EKS联动实践：打印机包装质检助手实战

摘要：随着打印机出厂包装质检工作量的增长，产线质检员每天需要目视比对大量包装图片，判断泡沫托盘中每个槽位的配件是否齐全。传统方式准确率和效率难以保障。希望借助 AI Agent 将领域专家的判断规则固化下来，同时保持快速迭代能力。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

**目录**

01 [前言](#section1)

02 [业务背景与客户痛点](#section2)^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


03 [系统架构详细设计](#section3)^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


04 [经验总结](#section4)^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


05 [成本分析](#section5)^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


06 [结论](#section6)

07 [参考文档](#section7)^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


* * *

## **1、前言**

OpenClaw是一款面向个体开发者与企业的开源 Agentic IDE/CLI，支持 TUI、飞书/Lark、Slack 等多种 Channel 接入，可以将用户意图转化为自动化工作流，配合 Skill 机制把领域知识直接注入 Agent。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

[Amazon Bedrock](https://aws.amazon.com/cn/bedrock/)是亚马逊云科技提供的企业级托管大模型服务，通过统一 API 即可调用 Anthropic Claude、Meta Llama、[Amazon Nova](https://aws.amazon.com/cn/ai/generative-ai/nova/)等主流基础模型，无需管理模型基础设施，天然支持私有网络、IAM 细粒度授权和审计合规。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

[Amazon EKS](https://aws.amazon.com/cn/eks/) Auto Mode是 Amazon Elastic Kubernetes Service 的托管模式，节点、存储、网络、自动扩缩容均由 AWS 全权管理，用户只需关注应用本身，大幅降低Kubernetes运维复杂度。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

随着打印机出厂包装质检工作量的增长，产线质检员每天需要目视比对大量包装图片，判断泡沫托盘中每个槽位的配件是否齐全。传统方式准确率和效率难以保障。希望借助 AI Agent 将领域专家的判断规则固化下来，同时保持快速迭代能力。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

## **2、业务背景与客户痛点**

### 2.1 客户场景介绍

客户是国内领先的打印机制造商，其国际事业部负责打印机的出厂质量管理。随着海外订单量快速增长，出厂前的包装质检成为瓶颈环节。目前客户采用人工目视的方式对照《出厂配件清单》，逐一核对每台机器包装盒中的配件：一台打印机的包装箱内配件包括：通讯线袋、测试耗材、料架支撑、显示器、缓冲器、工具包、电源线等7类；每个配件固定放入黑色泡沫托盘的专属凹槽内。质检员需要比对"正常样例图"和"异常样例图"（如缺缓冲器时的包装图），判断待检件是否齐全。判断规则相对复杂： ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

1.  槽位识别：泡沫托盘分左右两块，每个凹槽有特定形状（矩形、圆形、L 形、条形）；
2.  异色判断：有配件时槽内应能看到异于黑色泡沫的物体（银白、透明、金属光泽等）；
3.  遮挡处理：工具包可能遮挡缓冲器槽，需要人工复核；
4.  空槽识别：空槽的泡沫形状轮廓容易被误判为"有配件"；

### 2.2 核心痛点分析

通过和客户相关人员的深度访谈和场景调研，我们识别出以下核心痛点：^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


1、人工目检效率低下

*   每台机器包装入库需要拍照 + 人工比对，单次平均 30 秒
*   每天上百台机器的峰值产能下，质检员累计工时按小时计
*   临近下班疲劳度高，漏检率明显上升

2、判断标准依赖个人经验

*   新员工需要数周跟老师傅学习才能独立判断
*   不同质检员对"拿不准"的模糊案例判断不一致
*   缺少标准化的输出报告用于追溯

3、企业内部沟通基础设施已有

*   产线 QA 工作全部通过飞书群沟通
*   希望 AI 助手直接接入现有飞书工作流，不再增加额外的操作工具

4、私有化/合规要求

*   包装图可能涉及产品外观设计，不希望上传到公网 SaaS
*   要求模型推理在 AWS 账户内闭环，走 VPC Endpoint 访问 Bedrock5、迭代频率高
*   配件清单会随产品迭代变化（比如下个月新增一款配件盒）
*   要求业务侧可以在不发版的情况下自行更新判断规则

### 2.3 技术方案选型

基于客户的实际情况和业务诉求，我们选择了Amazon EKS Auto Mode + Amazon Bedrock + OpenClaw的组合方案。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

**2.3.1 AI 能力以 Skill 形式交付，而非微调**^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


打印机包装判断属于典型的\*\*规则化视觉判断\*\*任务：判据（哪个槽有什么、如何辨认有无）可以用自然语言清晰描述，但配件清单会随产品迭代。Fine-tune 成本高、迭代慢、绑死模型；RAG 不擅长结构化判断步骤；而 \*\*OpenClaw 的 Skill 机制\*\* 把 SKILL.md + 参考样例图打包成一个资源包，Agent 在识别到触发条件时自动加载并按步骤执行，迭代规则只需改一个 markdown 文件，几秒内生效。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

**2.3.2 Bedrock 支持私有化多模态调用**^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


Claude Sonnet 4.6 原生支持图片输入 + 文本输出，通过 Bedrock 调用可以：- 在客户 AWS 账户 VPC 内部，走 VPC Endpoint，数据不出账户- 使用 IAM 或 Long-term API Key 做细粒度授权- CloudTrail 全量审计，满足合规要求- 成本按 Token 实际用量计费，无最低消费 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

**2.3.3 Amazon EKS Auto Mode 降低运维负担**^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


OpenClaw 需要长驻 gateway 进程（Channel 接入、TUI、Session 管理），天然适合容器化部署。Amazon EKS Auto Mode 自动管理节点、存储卷、扩缩容、安全补丁，运维团队不需要关心 Node 层的维护。Pod 使用 EFS 做持久化存储，自定义 Skill 和 Agent 记忆跨 Pod 重启不丢失。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

**2.3.4 飞书 Channel 作为用户入口**^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]


客户已经全员使用飞书进行内部沟通。OpenClaw 提供开箱即用的飞书 Channel，通过 WebSocket 与飞书开放平台连接，质检员在飞书中 @机器人并上传包装图片即可触发质检，结果以标准化报告形式在飞书消息中返回。无需额外部署 Web UI、移动端或小程序。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

## **3、系统架构详细设计**

系统整体架构如下图所示：

[![](https://d2908q01vomqb2.cloudfront.net/472b07b9fcf2c2451e8781e944bf5f77cd8457c8/2026/05/26/amazon-eks-practice-assistant-1.jpg)](https://d2908q01vomqb2.cloudfront.net/472b07b9fcf2c2451e8781e944bf5f77cd8457c8/2026/05/26/amazon-eks-practice-assistant-1.jpg) ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

## 深度分析

### Agent-on-EKS 部署架构：Auto Mode 的托管边界与三条排障主线

OpenClaw 需要长驻 gateway 进程承接飞书 Channel 接入、TUI 与 Session 管理，天然适合容器化部署；选择 EKS Auto Mode 后，节点、存储卷、扩缩容与安全补丁全部由 AWS 托管，运维面收敛到 Pod 层 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:330-336]。落地过程暴露出 Auto Mode 区别于传统 EKS 的三个摩擦点：其一，Cluster IAM Role 的 Trust Policy 必须显式包含 `sts:TagSession`，缺失即节点创建失败、Pod 长 Pending ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:150-168]；其二，Auto Mode 为 Pod 自动创建的 Security Group 没有固定 ID，VPC Endpoint 的 SG 无法精确放行，只能放行整个 VPC CIDR 段，否则 Pod 访问 Bedrock/EFS/STS 全部超时 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:170-185]；其三，`kubectl port-forward` 频繁 broken pipe，改用 `kubectl exec` 进 Pod 直接跑 TUI，稳定且免公网暴露 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:187-196]。存储侧 Skill 资源落在 EFS（月成本 $0.01 量级），配合闲时 `--replicas=0` 可把常驻成本压到只剩 EFS ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:310-327]。

### Bedrock 集成：模型接入、配置原子性与私有推理闭环

模型接入走 `openclaw models set amazon-bedrock/us.anthropic.claude-sonnet-4-6`，且必须 `plugins enable amazon-bedrock`——缺这行 TUI 拿不到 model 元数据 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:218-230]。根因是 initContainer 里每条 `openclaw config set` 都是独立进程重写 config 文件，Gateway 主进程启动时可能读到中间态，因此所有配置（gateway.mode/bind/port/auth token 等）必须一次性完整写齐 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:214-218]。合规与成本两侧：推理数据全程走 VPC Endpoint 在客户 AWS 账户内闭环、不出公网 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:404-411]；计费按 token 实际用量——POC 场景 200 次/天 × 7004 tokens，月度 Bedrock 费用 $180（input $3/M + output $15/M），是全栈 $438.56 中最大单项 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:274-282]，量产后可用 Haiku 做图片初筛、Sonnet 4.6 处理复杂判断的分层推理 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:322-327]。

### QC 流水线机制：SKILL.md 固化 SOP 与上下文召回

流水线的核心是把质检 SOP 翻译成 SKILL.md：7 类配件各自的标识特征被结构化列出（电源线=黑色 AC 线缆 Schuko→C13、缓冲器=黑色矩形透明盒、通讯线袋含 45cm+100cm 两条 485 线）^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:12-20]；泡沫格布局基准图锚定每个槽位的期望内容，右中槽的缓冲器被标为关键检测点 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:22-35]；执行流程固定为四步——定位槽位布局、逐项对照清单、重点检查右中凹槽、输出标准化报告 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:45-49]。四个设计亮点决定成败：description 写足触发词（Agent 匹配 Skill 的唯一依据）、强制先读基准图防上来就猜、CRITICAL JUDGMENT RULE 明示不要猜测为有、相对路径+base_dir 保证跨环境部署不改文件 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:80-86]。但 Skill 装好（`✓ ready`）后 Agent 仍回复没有这个技能——Skill 不会自动加载进 Agent Context，LLM 只基于当前上下文决策，本质是 RAG 式召回问题；解法是把 Skill 描述块显式追加到 AGENTS.md 末尾 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:87-118]。两端验证都通过：空托盘被识别为已确认 0 / 漏放 7，并逐槽给出带优先级的漏放项 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:122-131]；配件齐全仅缺显示器的真实缺件场景约 5 秒判出右中槽空、标高优先级，与资深质检员目检一致 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:132-143]。方法论层面的结论：相比 Fine-tune（千至万条标注、重训数天、绑死版本）与 RAG（不擅长结构化判断步骤），Skill 在规则化视觉判断上具备改 Markdown 立即生效、人可读、无状态跨模型迁移的优势 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:338-397]；其适用前提是任务有步骤化判断规则、可用参考样本锚定特征、用户场景可按业务分群 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:398-403]。

### 失败与边缘处理：保守判定与版本纪律

质检判断的模糊地带被写成显式处置规则而非交给模型自由发挥：缓冲器被工具包遮挡时标需复核而不直接判漏放；拍摄角度看不清右中槽时要求补拍特写；工具包透明袋内容不清时只确认袋子存在、不清点袋内工具 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:72-77]。这套拿不准就停的策略与 CRITICAL JUDGMENT RULE 一起构成幻觉抑制层 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:80-86]。工程侧的失败模式集中在容器化 Agent 的版本纪律：OpenClaw 2026.5.x 存在飞书插件 ESM `__dirname` 未定义的打包 bug 导致死循环重启，而容器内 /app/dist/ 是 overlay 层，任何 in-place patch 重启即被还原，唯一出路是回滚到社区验证过的 2026.4.15 并锁定镜像 tag（生产严禁 `:latest`）^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:198-212]；Pod 重启后 TUI 显示 `model: unknown` 则归因于 initContainer 分条写 config 的中间态问题，与 Bedrock 集成一节同源 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:214-230]。整体上，这套架构的可靠性来自三层兜底：判定层保守降级到人工复核、部署层版本锁定与配置原子写入、成本层闲时缩零仅保留 EFS ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md:322-327]。
## 实践启示

### 4.1 VPC Endpoint SG 必须覆盖整个 VPC CIDR

EKS Auto Mode Pod SG 动态分配，无法预先固定 ^。为 Bedrock Runtime、S3、STS、EFS 创建的 VPC Endpoint 入站规则必须放行整个 VPC CIDR，而非精确绑定 Pod SG。配置错误会导致所有 AWS 托管服务超时，但服务本身正常，排查难度高。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

### 4.2 生产环境必须用 IRSA 而非 Long-term API Key

POC 可用 Long-term API Key 快速验证，但生产环境必须切换到 IRSA 通过 STS 换发短期 Token，满足最小权限原则 ^。关键：IRSA Trust Policy 必须包含 `sts:TagSession`（EKS Auto Mode 特殊要求） ^，IAM Policy 应仅授予 `bedrock:InvokeModel` 针对特定 Model ARN，而非 `bedrock:*`。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

### 4.3 Skill 安装后必须同步到 AGENTS.md 以激活上下文可见性

安装 Skill 后需在 `AGENTS.md` 末尾显式追加描述块（触发词、路径、条件） ^。Agent 依赖 SKILL.md `description` 做语义检索，但 Skill 不会自动出现在上下文中 ^。不主动管理上下文可见性将导致 Agent 始终回复"没有这个技能"。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

### 4.4 生产部署必须固定 OpenClaw 版本，禁止 `:latest` tag

2026.5.x 系列 ESM bug 导致飞书插件死循环重启，overlay 层使 in-place patch 无效 ^。CI/CD 中维护版本锁定列表便于回滚。`initContainer` 所有 `openclaw config set` 命令必须在同一 shell 进程完整执行，避免 Gateway 读到中间态配置 ^。

### 4.5 质检场景 Skill 应遵循"保守优先"原则抑制幻觉

`CRITICAL JUDGMENT RULE: 不要猜测为"有"` 是减少幻觉最有效的手段 ^。制造业质检场景 **误报（无报为有）比漏报危害更大**，会导致合格品被误判触发返工 ^。Skill 报告应区分"已确认"、"疑似"、"需人工复核"三类状态 ^，高风险决策转人类复核。 ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]

## 参考来源

## 相关实体
- [[entities/bedrock-agentcore-payment-x402-agent]]
- [[entities/ci-t-based-on-amazon-bedrock-agentcore-openclaw-enterprise-intelligent-operations-best-practices]]
- [[entities/ai-agent-的迁移与现代化-使用-amazon-bedrock-agentcore-将-openclaw-从单机改造为多租户-serverless-架构-]]
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-4]]
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-5]]

→ [[raw/articles/openclaw-amazon-bedrock-eks-printer-qc|原文存档]] ^[raw/articles/openclaw-amazon-bedrock-eks-printer-qc.md]
