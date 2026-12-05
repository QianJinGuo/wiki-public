---

title: "AWS 软件供应链安全 Well-Architected 最佳实践"
created: 2026-06-03
updated: 2026-12-05
type: entity
tags: [aws, security]
source: "[[raw/articles/aws-software-supply-chain-security-well-architected]]"
sources: [raw/articles/aws-software-supply-chain-security-well-architected]
confidence: 0.85
review_value: 7
review_confidence: 8
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# AWS 软件供应链安全 Well-Architected 最佳实践

## 概述

针对 2024-2025 年爆发的 **Shai-Hulud** (npm 供应链蠕虫)、**Chalk/Debug** (TJ Actions 恶意更新)、**axios** (钓鱼维护者接管) 等真实攻击事件，AWS 发布 Well-Architected Framework 下的软件供应链安全最佳实践。^[raw/articles/aws-software-supply-chain-security-well-architected.md]

## 核心防御维度

### 1. 凭证卫生 (Credential Hygiene)

- **零信任原则**：CI/CD 系统使用短期凭证 (STS、OIDC federation)
- **凭据隔离**：构建机器身份 vs 部署机器身份分离
- **轮转策略**：自动轮转 + 监控异常使用
- **审计**：所有 secret access 写入 CloudTrail

### 2. 最小权限 (Least Privilege)

- IAM 角色按任务拆分 (build vs deploy vs runtime)
- **Permissions boundaries** 防止越权
- **Service Control Policies (SCPs)** 防止账户级越权
- 临时提权机制 (just-in-time access)

### 3. SBOM (Software Bill of Materials)

- 自动生成 SBOM (CycloneDX / SPDX 格式)
- 持续监控依赖图变化
- VEX (Vulnerability Exploitability eXchange) 集成
- 关键依赖清单 (critical dependency inventory)

### 4. 纵深防御 (Layered Defense)

- **多阶段签名验证**：包签名 + 容器签名 + artifact 签名 (SLSA L3+)
- **Reproducible builds**：可复现构建验证供应链完整性
- **隔离构建环境**：ephemeral build runners
- **运行时检测**：异常行为监控 (Falco、Tetragon)

## 与 Well-Architected 五大支柱映射

| 支柱 | 供应链安全实践 |
|------|----------------|
| **Security** | IAM 最小权限、加密、审计 |
| **Reliability** | 多区域 artifact 镜像、签名验证 |
| **Operational Excellence** | 自动化 SBOM 生成、CI/CD 模板化 |
| **Performance Efficiency** | 缓存层安全策略 |
| **Cost Optimization** | 依赖清理、未使用许可证回收 |

## 关键攻击向量总结

| 攻击事件 | 攻击手法 | 防御失效点 |
|----------|----------|------------|
| **Shai-Hulud** | npm 包自动传播恶意代码 | 缺乏发布权限分离、CI 凭证可写包 |
| **Chalk/Debug** | GitHub Action 恶意更新 | 第三方 action 固定 commit 不严 |
| **axios 钓鱼** | 接管维护者 npm 账户 | 缺乏 2FA / hardware key 强制 |

## 落地建议

1. **立即可做**：强制 2FA、轮转所有 CI 凭证、启用 npm/GitHub 2FA + hardware key ^[raw/articles/aws-software-supply-chain-security-well-architected.md]
2. **短期 (1-3 月)**：实施 SBOM 自动生成 + 关键依赖监控 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]
3. **中期 (3-6 月)**：迁移到 SLSA L3、签名验证 pipeline ^[raw/articles/aws-software-supply-chain-security-well-architected.md]
4. **长期**：构建可复现构建基础设施、零信任 CI/CD 体系 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

## 相关实体
- [[entities/based-on-prowler-genai-build-fintech-intelligent-compliance-2]]
- [[entities/restrict-access-to-sensitive-documents-in-your-amazon-q-s3-knowledge-bases]]
- [[entities/aws-cognito-multi-region-replication]]
- [[entities/aws-transform-ezconvertbi-bi-migration]]
- [[entities/amazon-bedrock-agentic-payments-guardrails]]
- [[entities/基于-amazon-ecs-fargate-自建-keycloak-作为-aws-iam-identity-center]]

→ [[raw/articles/aws-software-supply-chain-security-well-architected|原文存档]] ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

- [[moc/security-privacy-landscape|MOC]]
## 深度分析

### 临时凭证与最小权限：把泄漏窗口从「永久」压缩到「单次构建」

1. **Shai-Hulud 的第一跳是凭证窃取**：蠕虫在开发者环境与 CI/CD 中扫描 npm token、GitHub token 与 IAM access key，长期凭证泄漏后即可继续横向传播。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:31]
2. **OIDC federation 让凭证生命周期与 job 对齐**：每个 CI/CD job 动态获取短期凭证，无需存储长期 token；本地开发以 `aws login` 与 IAM Identity Center 取代配置文件长期密钥。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:33]
3. **无法临时化的凭证要收敛而非消灭**：确需长期凭证的第三方集成集中存入 Secrets Manager 并自动轮转、审计；事件发生时立即轮转全部长期凭证，用 GuardDuty + CloudTrail 定位被滥用凭证。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:35,43]

### artifact 签名：独立于 CI 凭证之外的第二信任根

1. **签名授权模型的职责分离是信任根成立的前提**：开发者凭证不应持有签名权限，只有 pipeline 角色能调用 `signer:StartSigningJob`，密钥存于 FIPS 140-3 Level 3 HSM——签名因此独立于构建凭证。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:59]
2. **ECR managed signing 把签名嵌入推送动作本身**：镜像 push 自动触发 Signer 签名，签名以 OCI artifact 与镜像同存，EKS 的 Kyverno 与 ECS lifecycle hook 在部署前验证。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:63-68]
3. **托管签名相对自建的增量价值在治理面**：无需管理证书生命周期、单一 signing profile 跨账户复用、Notation/Kyverno 原生集成且满足合规。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:74-80]
4. **签名行为本身也要进监控视野**：签名审计日志可发现新 IP、异常时段、短时高频等模式；配合 MFA 与 pipeline 内多党审批，对被盗凭证形成第二道人工闸门。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:49-53,82]

### 集中依赖管理与 npm provenance：在注册表层强制边界

1. **CodeArtifact package group 是对 typo-squatting 的工程级强制**：approved upstream 白名单在仓库层屏蔽其余 npm 来源，把防线从「开发者的警惕」移到「仓库的边界」。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:88]
2. **同一集中点同时承担 pinning 与应急拆除**：锁定版本阻止自动更新拉入恶意代码，事件时可跨软件组合快速移除受影响依赖，响应从逐应用排查压缩为一次仓库级操作。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:88]
3. **消费侧的低摩擦信号是 provenance**：npm 9.5+ 的 provenance attestation 以 Sigstore 为底座，把发布包绑定到具体源码仓库与 CI workflow，npm CLI 可在安装时验证；引入新依赖前先检查 provenance。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:96]

### 全生命周期扫描与行为分析：捕获 CVE 编号之前的零日恶意包

1. **扫描要覆盖全链路而非只扫镜像**：开发期软件组成分析（Kiro）、仓库与 pipeline 中的 Inspector 依赖/IaC 扫描、ECR 镜像持续扫描并前置到 push 之前。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:104-106]
2. **CVE 库驱动的扫描存在结构性盲区**：Shai-Hulud 类恶意包是有意制造的零日，CVE 分配前已被大规模利用，静态特征匹配从编目到生效需数天到数周。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:108]
3. **破局靠跨账户行为分析与社区情报闭环**：跨环境行为信号能在数小时内识别新包的凭证窃取行为，汇入 OpenSSF malicious-packages 获得 MAL-ID；tea.xyz 从提交到正式识别平均约 30 分钟。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:110]
4. **sleeper package 是静态分析的天然盲区**：发布时行为良性、延迟激活的载荷在安装时不可见，须由运行时行为分析兜底。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:112]
5. **SBOM 是事件响应时确定 blast radius 的唯一可信数据源**：Shai-Hulud 的 MAL-2025-46974 / CVE-2025-59144 能被快速定位受影响应用即依赖于此；「告警疲劳错过关键告警」是同等重要的运营教训。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:114]
6. **CloudTrail 取证要变成规则化清单**：异常 IP 的 `sts:AssumeRole`、陌生来源的 `secretsmanager:GetSecretValue`、绕过 CI 的 `ecr:PutImage`、非常规窗口的 `lambda:UpdateFunctionCode`、`iam:CreateAccessKey` 后紧跟 API 调用——接入 EventBridge 规则即可自动响应。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md:131]

## 实践启示

1. **OIDC Federation 立即落地**：所有 GitHub Actions / GitLab CI pipeline 应切换到 OIDC 方式获取 AWS 凭证，完全移除 long-lived access key。AWS CLI `aws login` 替代本地长期凭证，解决本地开发环境的 token 泄漏问题。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

2. **CodeArtifact upstream 控制优先于通知优先**：在 CodeArtifact 中配置 approved upstream list，屏蔽所有未审批的 npm 源。这是工程层面的强制控制，比依赖开发者警惕性更可靠，对 typo-squatting 攻击尤其有效。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

3. **ECR 托管签名作为 container image 的默认签名方案**：Amazon ECR managed signing 在镜像推送时自动触发签名，调用 AWS Signer 使用 FIPS 140-3 HSM 密钥，无需手工管理证书生命周期，Kyverno 在 EKS 部署时自动验证签名。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

4. **SBOM 生成进入 CI/CD gate**：每个 build 必须输出 SPDX/CycloneDX SBOM 并存入版本控制对应的 artifact 存储。当供应链事件发生时，SBOM 是快速定位受影响应用、控制 blast radius 的唯一可信数据源。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

5. **CloudTrail 告警规则覆盖 credential 异常模式**：在 EventBridge 中配置针对 `sts:AssumeRole` 异常 IP、`secretsmanager:GetSecretValue` 陌生来源、`ecr:PushImage` 绕过 CI 等场景的自动响应，在 incident 发生时将 forensic 分析时间从小时级压缩到分钟级。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

## 关联阅读

当前 wiki 中暂无与 AWS 软件供应链安全直接关联的实体或概念页面。相关概念如 Sigstore、SLSA、SBOM 的独立页面尚未建立，建议后续按需创建。 ^[raw/articles/aws-software-supply-chain-security-well-architected.md]

→ [[raw/articles/aws-software-supply-chain-security-well-architected|原文存档]] ^[raw/articles/aws-software-supply-chain-security-well-architected.md]