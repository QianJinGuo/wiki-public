---
title: "EC2 NAT 实例选型与部署实践（AWS 中国宁夏区域）"
description: "AWS 中国宁夏区域（cn-northwest-1）所有当前代 EC2 实例类型的 NAT 可用带宽与成本对比，基于 ASG + CloudFormation 的高可用一键部署方案"
created: 2026-06-15
updated: 2026-12-11
type: entity
tags: [aws, aws-china, networking, ec2, nat, infrastructure, cost-optimization]
sources: [raw/articles/ec2-nat-instance-deploy-practice-aws-china]
review_value: 7
review_confidence: 7
review_recommendation: worth-reading
review_stars: 4
confidence: 0.85
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# EC2 NAT 实例选型与部署实践（AWS 中国宁夏区域）

> 原文存档：[[raw/articles/ec2-nat-instance-deploy-practice-aws-china|原文存档]] ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

## 摘要

本文档系统对比了 AWS 中国宁夏区域（cn-northwest-1）所有当前代 EC2 实例类型作为 NAT 实例时的**可用带宽与成本**，并给出基于 **Auto Scaling Group + CloudFormation** 的高可用部署方案。^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

**核心问题**：私有子网通过 NAT 访问互联网时，NAT 网关按双向数据处理费 + 出站流量费计费，成本对开发测试/大流量场景偏高；NAT 实例仅出站流量费，更适合成本敏感场景，但需自行管理高可用与带宽选型。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

## NAT 网关 vs NAT 实例 决策矩阵

| 属性 | NAT 网关 | NAT 实例 |
|------|----------|----------|
| 可用性 | 高度可用，单 AZ 内冗余 | 需自行实现故障转移 |
| 带宽 | 自动扩展到 100 Gbps | 取决于实例类型，受多流流量规则限制 |
| 维护 | AWS 托管，无需维护 | 自行管理 OS 更新、补丁、NAT 配置 |
| 性能 | 软件 NAT 优化 | 通用 AMI，需自行调优 |
| 费用 | **小时费 + 双向数据处理费 + 出站流量费** | 实例费 + 出站流量费 |
| 安全组 | 不支持 | 支持 |
| 端口转发 | 不支持 | 支持 |
| 堡垒机 | 不支持 | 可兼做 |

**选择建议**：^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- **NAT 网关**：生产关键业务，无法接受中断
- **NAT 实例**：开发测试环境、非关键生产、对成本敏感、需安全组/端口转发/堡垒机功能

## 关键概念：NAT 可用带宽 多流流量规则

NAT 实例流量经过互联网网关（IGW）时，受**多流流量规则**限制： ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

- **vCPUs ≥ 32**：带宽限制为通过 IGW 流量的 **50%**，或 **5 Gbps**，取较大者 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- **vCPUs < 32**：受实例基准带宽与峰值带宽（I/O 积分机制）双重限制

**关键参数**： ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- **基准带宽（BaselineBandwidthInGbps）**：可持续稳定使用
- **峰值带宽（PeakBandwidthInGbps）**：通过 I/O 积分机制短暂突增（5-60 分钟）

## 实例类型建议（按流量档位）

文章按出站流量从大到小排序，筛选了 AWS 中国宁夏区域适合作为 NAT 实例的实例类型，覆盖： ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- 大流量档（≥10 Gbps）
- 中流量档（1-10 Gbps）
- 小流量档（<1 Gbps）

具体每个实例类型的 NAT 可用带宽、每小时成本、推荐流量档位见原文。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

## 高可用方案：ASG + CloudFormation

由于 NAT 实例本身无内置高可用，文章提出基于 **Auto Scaling Group** 的故障转移方案： ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

**核心组件**： ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- **Launch Template**：配置 NAT AMI、用户数据脚本（启用 IP 转发、配置 iptables NAT 规则）
- **Auto Scaling Group**：最小 1 / 最大 1 / 期望 1 实例，单 AZ 部署
- **Route Table**：私有子网路由指向 NAT 实例 ENI
- **Health Check**：基于 ENI 状态或自定义检查

**故障恢复**：^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
- 实例健康检查失败 → ASG 终止旧实例 → 启动新实例 → 流量自动切换
- 恢复时间：分钟级（相比 NAT 网关的秒级切换）

**CloudFormation 一键部署**：文章提供完整 CFN 模板，参数化输入（VPC ID、私有子网列表、AMI ID、实例类型）即可创建整个 NAT 部署栈。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

## 深度分析

### 1. 中国区定价下的 NAT 网关 vs NAT 实例：费用结构决定成本曲线形状

NAT 网关与 NAT 实例的分野不是"谁更便宜"，而是两种费用结构。NAT 网关按小时费（¥0.325/小时）+ 双向数据处理费（¥0.325/GB）+ 出站流量费（¥0.933/GB）三段计收；NAT 实例只付实例小时费 + 出站流量费，入站免费。对文章案例这类负载——开发测试环境以入站为主（拉软件包、容器镜像、调外部 API），月流量约 10 TB 且持续增长——NAT 网关的数据处理费随流量线性放大，NAT 实例的成本却近似"固定月租"，与入站流量完全解耦。这意味着前者是变动成本模型，后者是准固定成本模型，流量越涨、差距越大。

更关键的是，这笔账必须用中国区（宁夏）自己的定价数据算：文中所有实例价格为基于 Pricing API 查询的 cn-northwest-1 Linux 按需价（另有 Savings Plans / RI 可再降 30-60%），且明确提示价格随时可能变动。带宽规格与价格数据在区域之间不可直接迁移——北京区域需独立重算，全球文档数值不可照搬。所以正确的决策动作不是记住一张静态对比表，而是固化一套"以本区域 Pricing API 实时数据 + 本业务流量画像"代入两个计费公式算月总成本的流程。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md:24]

### 2. 带宽规划的多流经济学：从标称规格到真实可用流量

NAT 转发的核心操作是改写 IP 报文头，消耗的是 CPU 而非内存或存储，这直接决定了选型逻辑：同带宽下挑最便宜的 CPU。文中的数据把这一点钉得很死——c8g.medium、m8g.medium、r8g.medium 基准带宽同为 0.52 Gbps，月价却分别是 ¥142.9、¥196.4、¥255.9，计算优化型（c 系列）在 NAT 场景天然占优。

在此之上叠加两层规则约束。其一是多流流量规则：vCPUs ≥ 32 的实例，NAT 可用带宽按 max(基准带宽 × 50%, 5 Gbps) 计算——一旦需求超过 5 Gbps 就被 IGW 规则钉住天花板，继续加钱买更大实例只抬高公式里的基准带宽项，边际收益骤降。其二是 I/O 积分机制：≤ 16 vCPU 的小规格实例峰值带宽不可持续，持续高流量会回落到基准带宽；理论月流量（带宽 × 730 × 3600 / 8 / 1000 TB）只是满载上界，规划必须以基准带宽为底座、峰值带宽仅作突发余量。文章的筛选方法本身也是可复用资产：先用"从大流量档向小流量档扫描、只保留已见最低价"的规则筛一遍，再手动裁决价格接近但流量悬殊的组合（如 c7g.16xlarge 比 c8gn.8xlarge 便宜 ¥1,682 却少 233% 流量，被淘汰）。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md:24]

### 3. ASG 高可用 NAT 实例：一条顺序敏感的自愈链及其失效面

min=max=1 的 ASG 并不提供冗余，它提供的是"可重复执行的恢复剧本"。实例故障时新实例的 UserData 按严格顺序自愈：先配置 iptables 与 IP 转发（NAT 核心功能必须最先就绪），经 IMDSv2 取实例 ID，用 --allow-reassociation 接管 EIP，再通过 API 禁用源/目标检查（Launch Template 不支持该属性，只能事后调用），最后才更新私有子网路由表——顺序放到最后是为了避免 NAT 尚未就绪就切流量形成路由黑洞。端到端中断约 2-3 分钟，这个 RTO 直接划定了方案的适用边界：开发测试可接受，生产关键路径不行。

理解这套方案的失效面比记住流程更重要：自愈链的每一环都依赖前提——IAM Role 必须持有接管 EIP、修改实例属性、替换/创建路由的 EC2 API 权限，权限回收即静默失效；EIP 关联异常会让接管步骤卡住；路由表逻辑还需处理"子网未显式关联路由表则回退主路由表"的分支。文章把部署期的人为检查也代码化了：两个 Lambda Custom Resource 在建栈时自动从公有子网推导 VPC ID、为每个私有子网 CIDR 注入 80/443 入站规则。作者也点出了 ASG 之外的路线——Lambda 监听 CloudWatch 告警触发恢复、多 AZ 主备切换——但后者会引入跨 AZ 数据传输费与架构复杂度。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md:24]

### 4. 减法架构的胜负手：省下托管费，押上运维承诺

把 NAT 网关换成 NAT 实例是一次典型的"减法架构"：减掉托管层的小时费与双向数据处理费，同时减掉免运维、秒级切换和自动冗余，换回安全组控制、端口转发、堡垒机复用等托管方案不支持的能力。它赢的情形很清晰：入站主导的流量画像、成本敏感、业务关键路径不依赖出站互联网访问、团队能接受分钟级 RTO。

它什么时候变成运维债？当业务对出站可用性的要求超过 2-3 分钟 RTO；当团队没有 AMI 轮换与 OS 补丁机制（原文明确 NAT 实例需自行管理 OS 更新、补丁、NAT 配置，与托管方案的维护差异）；当流量涨到数据处理费相对人力成本不再显著时还在硬扛自建方案；或当跨 AZ 高可用需求出现而 ASG 多 AZ 部署的成本与复杂度尚未被评估。判据可以压缩成一句话：减法架构省的是显性的钱，押上的是"自愈链路持续有效"这一隐含运维承诺——ASG + CloudFormation 把承诺自动化了大半，但 IAM 权限漂移、AMI 过期、API 配额变化仍在自动化覆盖之外，需要有人持续盯着。相关托管侧的选型可参考 [[entities/amazon-vpc-regional-nat-gateway-与-az-nat-gateway-全面对比|Regional NAT 网关与 AZ NAT 网关对比]]。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md:24]

## 实践启示

1. **AWS 中国区实例选型必须以本区域 Pricing API 数据为准**：AWS 全球文档列出的网络带宽数据可能与中国区存在差异，**必须以中国区（宁夏/北京）实测或 API 查询为准**，避免选型偏差导致带宽不足或成本浪费。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

2. **多流流量规则是 NAT 带宽选型的决定因素**：即使实例类型标称 25 Gbps，vCPUs < 32 时实际 NAT 可用带宽受 IGW 多流规则限制（50% 流量或 5 Gbps 取较大值），选型时须将规则计算结果与业务需求逐一比对。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

3. **成本对比应以"月总成本"为基准而非"实例小时费"**：NAT 网关的双向数据处理费在中大流量场景下是成本主力，NAT 实例仅出站流量费——两者结构不同，必须拉通到月总成本维度对比才有意义。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

4. **小规格实例的峰值带宽不可持续**：≤ 16 vCPUs 实例的峰值带宽依赖 I/O 积分，长时间高流量会回落到基准带宽，业务流量规划应基于基准带宽而非峰值带宽。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

5. **CloudFormation 参数化设计是 IaC 复用的关键**：将 VPC ID、子网、AMI、实例类型抽象为参数，模板即可跨环境、跨账号复用——这是规模化运维的基础实践。 ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]

## 适用场景

- AWS 中国区开发测试环境，需私有子网访问公网（拉包、镜像、API）
- 中大规模业务（10 TB+/月出站），成本敏感
- 已有 CloudFormation 标准化部署流程的团队
- 需要 NAT 实例兼做堡垒机/端口转发的场景

## 局限性

- 仅覆盖 AWS 中国宁夏区域，**北京区域（cn-north-1）实例类型可能不同**，需独立验证
- 单 AZ 部署模式，**未覆盖跨 AZ 高可用**（ASG 多 AZ 部署可解决但成本上升）
- 数据基于 2026-06-15 文章发表时，**AWS 后续可能调整实例类型定价或新增类型**

## 原始引用


## 相关实体
- [[entities/aws-一周综述amazon-bedrock-agentcore-付款适用于-aws-的-agent-工具套件等2026-年-5-月-11-日|aws 一周综述：amazon bedrock agentcore 付款、适用于 aws 的 agent 工具套件等（2]]
- [[entities/strands-agents-cloud-cost-optimizer|基于 strands agents 构建亚马逊云科技云成本分析与优化 ai 助手]]
- [[entities/building-blocks-for-foundation-model-training-and-inference-on-aws|building blocks for foundation model training and inference ]]

→ [[raw/articles/ec2-nat-instance-deploy-practice-aws-china|原文存档]] ^[raw/articles/ec2-nat-instance-deploy-practice-aws-china.md]
