---


title: "Pathfinding Labs: Deploy, test, and learn from 100+ intentional security bad code"
type: entity
tags: [datadog, security-labs, aws, iam, privilege-escalation, terraform, cloud-security, red-team, blue-team, cspm, devsecops]
created: 2026-05-20
updated: 2026-12-11
review_value: 7
review_confidence: 8
review_recommendation: worth-reading
review_stars: 4
sources: [raw/articles/datadog-pathfinding-labs-security]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Pathfinding Labs

[[raw/articles/datadog-pathfinding-labs-security|Pathfinding Labs]] 是 DataDog Security Labs 于 2026 年 5 月发布的云安全实训平台，核心功能是允许用户在自有 AWS Sandbox 账户中一键部署**故意存在漏洞的 AWS 环境**，随后对其进行利用（red team）或检测验证（blue team）。项目包含超过 100 个 Terraform 编写的实验环境，通过一个 Go 语言编写的 CLI 工具 `plabs` 封装所有 Terraform 细节，用户无需直接接触 Terraform 即可完成完整的攻击链演练。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 核心组成

Pathfinding Labs 由三个部分构成，形成从学习到实战的完整闭环：

**1. Web Catalog（[pathfinding.cloud/labs](https://pathfinding.cloud/labs)）** ^[raw/articles/datadog-pathfinding-labs-security.md]
文档化每个实验，提供 CTF 风格的提示（hints），以及完整 exploit 所需的所有命令与步骤说明。用户无需部署即可浏览学习。 ^[raw/articles/datadog-pathfinding-labs-security.md]

**2. Terraform Labs（[github.com/DataDog/pathfinding-labs](https://github.com/DataDog/pathfinding-labs)）** ^[raw/articles/datadog-pathfinding-labs-security.md]
超过 100 个可部署实验，大部分覆盖 AWS IAM 权限提升场景，其余覆盖云安全态势管理（CSPM）错误配置和有毒组合（toxic combinations）。所有实验以 Terraform 模块编写。 ^[raw/articles/datadog-pathfinding-labs-security.md]

**3. plabs 二进制工具**
Go 语言编写的 CLI，内置交互式 TUI（Terminal User Interface），负责下载 Terraform（如未安装）、克隆仓库到 `~/.plabs/`、执行 `plabs apply` 部署、`plabs demo [id]` 自动运行攻击脚本、`plabs disable && plabs apply` 销毁环境。全程无需手动操作 Terraform。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 实验类型

Pathfinding Labs 的实验覆盖多种攻击路径形态，对应不同的云安全攻防场景：

- **Self-escalation**：同一 principal 内的权限提升（如普通 IAM User → Admin User）
- **One-hop**：单跳权限提升（如 IAM User → 另一个 IAM Role）
- **Multi-hop**：多跳权限链（如 User → Initial Role → Intermediate Role → S3 Access Role → Target Bucket）
- **Cross-account**：跨账户攻击路径（从开发 AWS 账户横向移动到生产账户）
- **Misconfig Labs**：CSPM 相关错误配置（如公开 S3 Bucket、过度宽松的 S3 策略）
- **Toxic Combination Labs**：多个无害配置组合后形成的安全风险

## 与 Stratus Red Team 的关系

Datadog 官方明确将 Pathfinding Labs 定位于 CSPM 检测验证场景，与同属 Datadog 社区项目的 **Stratus Red Team**（[github.com/DataDog/stratus-red-team](https://github.com/DataDog/stratus-red-team)）形成互补： ^[raw/articles/datadog-pathfinding-labs-security.md]

- **Stratus Red Team**：面向 Cloud SIEM，帮助安全团队在受控环境中引爆原子化的云攻击 TTP（Tactics, Techniques, and Procedures），验证 SIEM 规则是否触发
- **Pathfinding Labs**：面向 CSPM，部署易受攻击的云资源，验证 CSPM 工具能否在攻击者利用前识别各类错误配置

两者共同构成了 Datadog 云安全检测验证的工具矩阵，覆盖 SIEM 和 CSPM 两条不同路线。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 图思维与攻击链

项目名称直接引用了 John Lambert 的经典安全格言：_"Defenders think in lists. Attackers think in graphs. As long as this is true, attackers win."_ ^[raw/articles/datadog-pathfinding-labs-security.md]

Pathfinding Labs 的设计哲学正是基于这一观察。真实的云入侵往往是多步骤序列：攻击者先落地在某 workload，获取凭证，assume 某个 role，invoke 一个 Lambda 函数，最终到达目标数据。大多数实验模拟这种图结构的攻击路径，而非孤立的单点错误配置。 ^[raw/articles/datadog-pathfinding-labs-security.md]

这种设计同时也使 Pathfinding Labs 能够用于评估**图结构云安全态势工具**：通过已知、定义的攻击路径，测量工具是否能够完整重建 Pathfinding Labs 所部署的整条攻击图。 ^[raw/articles/datadog-pathfinding-labs-security.md]

以一个三跳角色链实验为例：起始用户 → Initial Role → Intermediate Role → S3 Access Role → 目标 S3 Bucket。实际上，`Initial Role` 和 `Intermediate Role` 也对目标 Bucket 有直接访问权限，攻击者只需执行少量额外操作即可到达终点。这正是"图思维"的典型体现——真实攻击路径比 defenders 预期的列表式视图复杂得多。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 快速上手

```bash

# 安装 plabs（macOS/Linux）
curl -fsSL https://pathfinding.cloud/install.sh | sh

# 启用实验
plabs enable [lab-id]

# 部署到 AWS 账户
plabs apply

# 自动运行攻击脚本
plabs demo [lab-id]

# 销毁实验环境
plabs disable [lab-id] && plabs apply
```

建议使用**独立 Sandbox 账户**部署实验（理想情况下放在单独的 AWS Organization 中），并配置账单警报作为安全网。**绝对不要在生产账户中部署**，因为所有实验都会创建存在漏洞的资源（如管理型用户、过度宽松的角色、公开 S3 Bucket 等）。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 路线图

Pathfinding Labs 正在开发**托管版本**，目标是让用户直接在 pathfinding.cloud 上完成大部分实验，无需自行部署 AWS 资源。托管版本将降低使用门槛，适用于培训、CTF 和快速演示场景。 ^[raw/articles/datadog-pathfinding-labs-security.md]

## 深度分析

### 目录—模块—攻击脚本：把安全知识变成可执行证明的验证闭环

Pathfinding Labs 的出身决定了它的底色：它最初不是教学平台，而是 pathfinding.cloud 目录的质检工序——团队不愿发布任何未经证实的提权路径，于是给每条文档化路径配上 Terraform 模块与从头跑到尾的攻击脚本，模块真实部署出漏洞配置，脚本证明路径走得通，两者构成对目录条目的可执行证明。 ^[raw/articles/datadog-pathfinding-labs-security.md:29-32] 这层闭环同时消灭了云安全知识的两大失效模式：从未在真实账户跑通的"假阳性路径"，与缺乏工件、无法被第三方复核的口头经验。约 65 个模块建成后出现的关键转折更值得玩味：两跳管理权限、跨账户提权、附带管理角色的函数 URL 等高价值场景根本不符合目录"principal A → principal B"的单跳格式，团队选择扩展 Labs 而非裁剪场景，说明闭环里真正的资产不是目录形态，而是"每个场景都经过部署验证"这条纪律——纪律一旦确立，就能承载任何形态的攻击场景。 ^[raw/articles/datadog-pathfinding-labs-security.md:32-33]

### 图与列表：一个检测架构问题，而非思维方式口号

"防御者想列表，攻击者想图"常被当作思维方式箴言引用，但 Pathfinding Labs 的工程价值在于把它转译成可测量的架构题：真实入侵是权限图上的一次行走（落地、取凭证、assume 角色、抵达数据），而多数 CSPM 工具的评估模型是逐资源对照规则清单，只能产出"资源→发现项"的列表——两种数据结构的差异直接决定检测能力的上限。 ^[raw/articles/datadog-pathfinding-labs-security.md:44-47] 三跳角色链实验把这个抽象差异变成可观测的失败模式：问"谁能访问目标 Bucket"，列表式工具通常只答出 S3 Access Role，而真实拓扑中起始用户、Initial Role、Intermediate Role 也能到达，只是各自多走几步——同一个问题在两种架构下得到不同的答案集，一个回答可达性集合，一个回答直接授权集合。每条攻击路径都是已知的 ground truth，意味着"工具能重建路径的多大比例"可以成为回归测试里的量化指标；防御者的出路因此不是"学会像攻击者思考"，而是更换检测系统的底层数据结构，把可达性图建进产品，Labs 扮演的正是这套数据结构的单元测试。 ^[raw/articles/datadog-pathfinding-labs-security.md:48-50]

### 同一靶场两种消费：红蓝共用的经济学与检测验证的正交轴

Labs 的可持续性来自双重消费的成本摊薄：同一套经过验证的实验，红队当标准化训练靶场，蓝队当检测验证的 ground truth，原文开篇即点明其"红蓝皆宜"。 ^[raw/articles/datadog-pathfinding-labs-security.md:14-15] 更深一层的机制是：同一个实验既教攻击者怎么走通路径、也测试防御者的工具能否看见这条路径，红蓝两侧的认知因此天然同步，避免了训练环境与生产检测能力长期脱节的常见漂移。与 Stratus Red Team 的分工则构成两个正交轴：Stratus 引爆原子化 TTP，验证 Cloud SIEM 的行为信号（攻击进行中的遥测是否触发规则）；Pathfinding Labs 部署易受攻击的资源本身，验证 CSPM 的配置信号（攻击发生之前错误配置是否已被识别）——一个事中、一个事前，一个看行为、一个看配置，完整的云检测体系必须两条轴都覆盖，因为攻击者在产生任何行为遥测之前，先要踩上配置层的立足点。 ^[raw/articles/datadog-pathfinding-labs-security.md:40-43] 公开共享这套基准还有公共品效应：任何企业自建 100 个验证场景的成本都高得不现实，开放基准让 CSPM 工具对比从供应商营销话术转向可复现的量化测试，也把"哪个引擎能重建攻击路径"变成编排型平台（如 [[entities/versa-takes-aim-at-fragmented-enterprise-security-with-cspm-orchestration-updat|Versa 的 CSPM 编排]]）采购时的实际问题。

### 托管版本：受众扩张与场景真实性之间的战略交换

路线图上的托管版本是一次典型的价值取舍：把实验搬进浏览器，用户不再需要自己的 AWS 账户，适用面从有 sandbox 账户的从业者扩展到任何想学云攻防的开发者，培训、CTF 与快速演示的门槛趋近于零；plabs 把 Terraform 藏在 TUI 之后的分层抽象已经预演了这个方向——先隐藏基础设施细节，再把整个执行环境一并隐藏。 ^[raw/articles/datadog-pathfinding-labs-security.md:22-25] ^[raw/articles/datadog-pathfinding-labs-security.md:57-59] 但托管形态替代不了自托管的核心价值：检测验证的前提是漏洞资源真实落在你自己的账户里、被你自己的 CSPM 看到，浏览器实验再方便也回答不了"我账户里的工具能否发现这些问题"。更可能的结构因此是双轨分工——托管轨承接教育与 CTF 的获客流量，自托管轨保留给红队实操与蓝队验证这类需要真实 AWS 环境的场景。对 Datadog 而言，这套免费开放的基础设施同时是教科书式的市场教育：先教市场认识错误配置长什么样，市场自然会追问"我的工具看得见吗"——它生产的不只是靶场，还有对自身产品品类的需求认知。

## 实践启示

- **CSPM 检测规则开发**：在编写 CSPM 检测逻辑之前，先在 Pathfinding Labs 中部署对应类型的实验，验证检测规则能否在攻击者完成利用之前准确触发，实现检测驱动的安全基础设施建设。
- **红队演练环境标准化**：将 Pathfinding Labs 作为红队训练的标准化靶场，所有成员在同一组实验环境上操作，消除个人搭建实验环境导致的路径覆盖不一致问题，提升团队整体攻击能力评估的可比性。
- **多跳路径的图结构验证**：定期使用 Pathfinding Labs 的 multi-hop 和 cross-account 实验测试现有 CSPM 工具，验证其是否能够完整重建攻击路径而非仅识别单点配置，这直接关系到真实攻击场景中的检测覆盖率。
- **安全工具对比测试**：在采购新的 CSPM 工具时，以 Pathfinding Labs 的已知攻击路径作为基准测试集，测量不同工具的检测完整性和路径重建能力，用量化指标替代供应商提供的营销数据。
- **隔离训练环境搭建**：为安全新人创建 Pathfinding Labs 学习路径，从 self-escalation 单跳实验开始，逐步过渡到 multi-hop 和 cross-account 场景，以游戏化-CTF 方式建立云安全攻击思维，弥补传统课程"只讲理论不动手"的短板。

## 相关项目

- **Stratus Red Team**（[github.com/DataDog/stratus-red-team](https://github.com/DataDog/stratus-red-team)）— 同属 Datadog 社区的 Cloud SIEM 检测验证工具
- **pathfinding.cloud**（[pathfinding.cloud](https://pathfinding.cloud/)）— IAM 权限提升技术目录（Pathfinding Labs 的起源项目）
- **AWS IAM 权限提升** — 云环境权限提升攻击的通用概念，可参见 [pathfinding.cloud](https://pathfinding.cloud/) 了解更多技术细节

---

> 来源：[[raw/articles/datadog-pathfinding-labs-security|原文存档]]

## 相关实体
- [[entities/www-networkworld-com-versa-takes-aim-at-fragmented-enterprise-security]]
- [[entities/based-on-prowler-genai-build-fintech-intelligent-compliance-2]]
- [[entities/aws-bedrock-agentcore-identity-security]]
- [[entities/aws-cognito-multi-region-replication]]
- [[entities/restrict-access-to-sensitive-documents-in-your-amazon-q-s3-knowledge-bases]]
