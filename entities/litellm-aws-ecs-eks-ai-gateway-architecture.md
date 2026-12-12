---
title: "LiteLLM 生产级部署：AWS ECS/EKS 双方案 + Control Plane / Data Plane 分离多区域"
type: entity
tags: [litellm, aws, ecs, eks, kubernetes, ai-gateway, production-deployment, multi-region, high-availability, control-plane, data-plane]
created: 2026-06-15
updated: 2026-12-11
review_value: 8
review_confidence: 8
review_recommendation: strong
review_stars: 4
sources: [raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# LiteLLM 生产级部署：AWS ECS/EKS 双方案 + Control Plane / Data Plane 分离多区域

> [!abstract] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
> AWS China Blog 2026-06-12 架构指南：在 AWS 上以生产级标准部署 LiteLLM AI Gateway。两条路径：ECS Fargate（零运维、Serverless）与 EKS（K8s 原生、灵活），并结合 Control Plane / Data Plane 分离实现多区域高可用。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
> 来源：[[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构|原文存档]] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

## 选型决策矩阵

| 维度 | ECS Fargate | EKS | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
|------|-------------|-----| ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 运维负担 | 零（AWS 托管 K8s 兼容层） | 中（需懂 K8s 概念） | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 启动速度 | 1-2 min | 5-10 min（节点组/HPA） | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 成本 | 按任务计费，闲时 0 | 节点常驻，最低 1 节点 | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 灵活度 | 中（Task Definition） | 高（Helm/Operator/Custom Resource） | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 多区域 | Fargate 多 Region 一致体验 | EKS Anywhere / ROSA 复杂 | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
| 适用规模 | 中小（<100 RPS） | 中大（>100 RPS，需 K8s 生态） | ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

## 方案一：ECS Fargate 部署 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

```yaml
# Task Definition 核心
- image: ghcr.io/berriai/litellm:main-latest
- portMappings: 4000
- environment:
  - DATABASE_URL: postgresql://...  # 共享状态
  - REDIS_URL: redis://...  # 速率限制
- cpu: 1024
- memory: 2048
- desiredCount: 3  # 多副本 + ALB
```

**关键点**： ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
- ALB 前置 → 多 Fargate Task → Aurora 后端
- Auto Scaling：CPU > 70% 持续 5min → +1 Task
- Secrets Manager 注入 DATABASE_URL/REDIS_URL

## 方案二：EKS 部署 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

```yaml
# Helm values.yaml 核心
deployment:
  replicas: 3
  resources:
    requests: { cpu: "1", memory: "2Gi" }
service:
  type: ClusterIP  # 配合 ALB Ingress
ingress:
  enabled: true
  className: alb
  hosts: [{ host: litellg.[example.com](), paths: [/] }]
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70
```

**关键点**： ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
- IRSA（IAM Roles for Service Accounts）注入 S3/Secrets Manager 权限
- ExternalDNS 自动管理 Route53
- HPA + Cluster Autoscaler 联动

## Control Plane / Data Plane 分离（多区域高可用）^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

```
                  ┌─────────── Control Plane (主区域) ───────────┐
                  │  LiteLLM Admin UI + Config DB (RDS Multi-AZ)  │
                  └─────────────┬───────────────────────────────┘
                                │ (Config Sync)
        ┌───────────────────────┼───────────────────────┐
        │                       │                       │
   ┌────▼─────┐            ┌────▼─────┐            ┌────▼─────┐
   │ Data Plane│            │ Data Plane│            │ Data Plane│
   │ US-EAST-1 │            │ EU-WEST-1 │            │ AP-NE-1  │
   │ LiteLLM   │            │ LiteLLM   │            │ LiteLLM   │
   │ Proxy     │            │ Proxy     │            │ Proxy     │
   └──────────┘            └──────────┘            └──────────┘
        │                       │                       │
   ┌────▼─────┐            ┌────▼─────┐            ┌────▼─────┐
   │ Bedrock  │            │ Bedrock  │            │ Bedrock  │
   │ (区域)   │            │ (区域)   │            │ (区域)   │
   └──────────┘            └──────────┘            └──────────┘
```

**关键架构原则**： ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
- **Control Plane 集中**：配置 / 路由规则 / 用户 RBAC 集中管理
- **Data Plane 区域化**：每个区域独立 LiteLLM Proxy，调用本区域 Bedrock（低延迟）
- **Config 同步**：通过 RDS Multi-AZ 跨区域只读副本实现
- **故障隔离**：任一区域 Data Plane 崩溃不影响其他区域

## 安全最佳实践 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

- **WAF + Shield Advanced** — ALB 前置，挡 DDoS
- **VPC Endpoint** — Bedrock/Polly 等用 PrivateLink，不走公网
- **Secrets Manager 轮换** — 90 天自动轮换 API Key
- **CloudTrail Lake** — 所有 API 调用入审计仓
- **IAM SCP** — 限制 Bedrock 模型白名单

## 深度分析

### ECS 与 EKS 的分野：运维模式与 IaC 工具的二维选择，而非能力差异

把原文第 7 节的三方案对照表拆开看，ECS Fargate（CloudFormation / CDK）与 EKS 的差异可以压缩成两条正交的轴：**计算平台**（Fargate Serverless 按运行时间计费 vs EC2 节点由 Karpenter 管理、可叠加 Spot + Graviton）与 **IaC 工具链**（YAML 模板 vs TypeScript 编程式基础设施 vs eksctl + Helm）。而高可用、弹性扩缩、安全合规、可观测性这四项核心能力在方案间"完全一致"——原文自己下了结论：三种方案本质上是 IaC 工具 + 容器编排平台的选择差异。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:350-365]

选型因此可降维成两步：先选运维模式，再在模式内部选 IaC。Fargate 内部的 CloudFormation 与 CDK 变体架构完全一致，区别只在交付形态——运维团队拿 YAML 模板一键部署，开发团队拿带类型安全与单元测试（CDK Assertions）的编程式 IaC。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:90-101] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:174-197] 因此"选 EKS 的理由永远是团队已有 K8s 技术栈"在原文的证据结构里成立：EKS 的适用场景以"有 K8s 经验、需精细化调度与网络策略、多 Provider 混合、SSO、极致成本优化"为前提，ECS 则以"无 K8s 经验、最小化运维、单区域、快速上线"为前提。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:158-163] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:283-287]

还有一个实为信任模型分化的细节：入口层。Fargate 方案走 CloudFront + Internal ALB（内网回源、零公网暴露），EKS 方案走 Internet-facing ALB + WAFv2，网络隔离分别依赖 Security Group 与 Security Group + NetworkPolicy（零信任）——前者把"不可达"交给边缘架构，后者把"不可信"交给网格策略。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:293-301] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:136-145]

### Control Plane / Data Plane 分离：同一二进制的两种人格，以共享数据库为一致性骨干

多区域架构（需 LiteLLM Enterprise License）最容易被误读成"部署两套系统"，但配置方式揭示了真实结构：Admin 实例与 Worker 实例是**同一个 LiteLLM 镜像靠环境变量开关切换人格**——Admin 设 `DISABLE_LLM_API_ENDPOINTS=true` 只保留管理端点；Worker 设 `DISABLE_ADMIN_UI=true` 与 `DISABLE_ADMIN_ENDPOINTS=true`，仅保留 `/chat/completions`、`/v1/*`、`/health` 等数据面 API。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:413-437] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:467-469]

真正的架构决策藏在中间一层：**所有实例共享同一个 Aurora Global Database**，Admin 创建的 Key/用户/配置自动对所有 Worker 生效。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:399-418] 这是用数据库一致性换掉了配置分发系统的复杂度——无配置推送管道，写入即生效。代价是管理面与所有数据面被这张共享数据库耦合：它是 CAP 权衡里"选一致性"的具体实现，其跨区域复制能力直接决定全局配置的故障半径。工程对冲在 Worker 侧：任一区域崩溃不影响其他区域，且五项架构优势中的"安全隔离"（禁用管理端点减攻击面）与"灵活混合"（各区域自选 ECS 或 EKS）都建立在解耦之上。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:439-445]

### 多区域高可用的真实触发条件：区域绑定的模型与数据，而非用户分布

支撑多区域架构的两个动机藏在原文的架构图与整体架构原则里：其一，每个 Worker 绑定调用本区域的 Bedrock 端点（us-east/eu-west/ap-north），这是低延迟的直接来源；其二，全球基础设施层用 CloudFront 承担就近访问与**数据驻留**要求。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:404-409] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:61-62]

两点合读可得判断标准：多区域 Data Plane 的必要性由"模型或数据是否被区域锁定"决定，而不是由用户的地理分布决定。调用全球统一的模型时，单区域 + CloudFront 全球加速已经覆盖"就近访问"的主要诉求；只有当目标区域存在专有模型端点、或合规要求数据不跨区时，为本区域独立部署 Worker 才产生不可替代的价值——原文的 Worker 路由设计（每区域独立域名、独立 Bedrock 端点）正是为后一种场景准备的。过早引入这套拓扑，等于为尚未出现的合规约束预付 License 与数倍运维面。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:382-386]

### 成本模型：Serverless 线性计费是 Fargate 的底色，Spot + Graviton 是 EKS 的杠杆

原文第 8 节完整列出了计费模式：Aurora Serverless v2 空闲时自动缩至 0.5 ACU、ElastiCache Serverless 零流量时接近零成本、Fargate 按容器运行时间计费、DynamoDB On-Demand 按请求计费、CloudFront 无最低消费，设计原则被概括为"弹性伸缩、零浪费、成本与 LLM 调用量线性相关、无阶梯式跳变"。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:367-380] 这对 LLM 网关尤其关键：流量天然突发，若计算层常驻，低谷期就是在为闲置容量付费；Fargate 的计费粒度让成本曲线贴合业务曲线。

EKS 路线则不同：对照表中它的成本模式是"Serverless + Spot 按需"，杠杆来自 Karpenter 智能选型、Spot 实例节省 60%+ 计算成本、Graviton（ARM）性价比更高。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:354-363] ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:283-287] 两条曲线形状因此不同：Fargate 是"低成本起步、线性增长、无浪费也无折扣"，EKS 是"节点底座有常驻成本，但规模上去后能用 Spot 把单位算力价格压到四折以下"。规模因此构成第三条选型轴——副本少时 Fargate 零节点管理占优，副本多到值得跨节点 bin-packing 时 EKS 的单位成本优势才开始兑现。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md:350-365] 叠加 [[entities/litellm-amazon-bedrock-cost-control-four-layer|成本治理]] 的预算/限额体系后，经济模型收敛为"单位成本 × 调用量 × 单价治理"的乘积。

## 实践启示

1. **ECS Fargate 是 LiteLLM 起步的最优路径** — 零运维、AWS 托管、5 分钟可上线，足够支撑 0-100 RPS 中小规模。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
2. **EKS 适合"已有 K8s 技术栈"团队** — 不要为 LiteLLM 单点引入 K8s 复杂度。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
3. **Control/Data Plane 分离是"100+ RPS 跨区域"才需要的架构** — 单区域部署不必过早设计。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
4. **多区域调用的关键不是"调用哪个 region 的 Bedrock"而是"模型在哪"** — 全球统一调用 Claude Opus 4.5 不需要多区域，调用区域专有模型（如日本 Sovereign）才需要多区域。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]
5. **生产级 ≠ 高可用 ≠ 多区域** — 三者常被混为一谈。生产级 = 可观测 + 可回滚 + 限额兜底；高可用 = 多 AZ + 自动恢复；多区域 = 异地容灾 + 延迟优化。 ^[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构.md]

## 关键引用清单

- [[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构|原文存档]]
- [[entities/litellm-amazon-bedrock-cost-control-four-layer|LiteLLM Bedrock 成本治理]] — 姐妹篇（运行时限额 + 审计）
- [[entities/litellm-amazon-quicksight-visualization-configuration|LiteLLM + QuickSight 可视化]] — 姐妹篇（运维监控）
- [[entities/aws-network-firewall-ai-conflict-detection-bedrock|AWS NFW AI 冲突检测]] — NFW 与 ECS/EKS 部署组合使用

## 架构图
→ [C4 架构图](assets/c4/litellm-aws-ecs-eks-ai-gateway-architecture-c4.html)
→ [[raw/articles/litellm-生产级部署基于-aws-ecseks-的-ai-gateway-架构|原文存档]]
