---

title: Securing AI Agents and Machine Identities
type: entity
tags: [1password, ai-security, iam, authentication, non-human-identity, credential-management, visualization]
created: 2026-05-20
updated: 2026-12-05
review_value: 7
review_confidence: 8
review_recommendation: worth-reading
review_stars: 4
sources: [raw/articles/1password-securing-ai-agents-machine-identities]
related_entities: [entities/ai-tool-poisoning-exposes-a-major-flaw-in-enterprise-agent-security, entities/securing-ai-agents-how-aws-and-cisco-ai-defense-scale-mcp-and-a2a, entities/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know, entities/aws-bedrock-agentcore-identity-security]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Securing AI Agents and Machine Identities


## 可视化

### 架构图（Excalidraw / 推荐使用 ✨）

Shareable link: https://excalidraw.com/#json=OUQMTvqOC0O-tqvY2kjvR,0k90NsmJUHkicR8wSny03A ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

文件位置：`assets/entities/1password-securing-ai-agents-machine-identities.excalidraw`

> Flow moves from AI agents and developer endpoints through 1Password's three core capabilities to risks and best practices, with traditional IAM shown as a limitation requiring replacement.

### 架构图（Mermaid / 知识源 / 可嵌入）

```mermaid
flowchart TB
    subgraph Inputs[Input / Source]
        A["AI Agent\nNon-Human Identity"]
        B["Developer Endpoints\nIDE, Tools"]
        C["CI/CD Pipelines\nAutomation"]
    end

    D["Traditional IAM\n(Limitations)"]

    subgraph Solution[1Password Solution]
        E["Endpoint Discovery\n端点发现"]
        F["Usage Protection\n使用时保护"]
        G["Unified Audit\n统一审计"]
    end

    H["Core Risks\n治理盲区 | 凭证蔓延 | 审计薄弱"]
    I["Best Practices\n动态保护 | 零信任 | 最小权限"]

    A --> D
    B --> Solution
    C --> Solution
    D -.-> Solution
    Solution --> H
    Solution --> I

    classDef input fill:#a5d8ff,stroke:#1e1e1e,stroke-width:2px
    classDef processing fill:#d0bfff,stroke:#1e1e1e,stroke-width:3px
    classDef storage fill:#c3fae8,stroke:#1e1e1e
    classDef output fill:#b2f2bb,stroke:#1e1e1e
    classDef warning fill:#ffd8a8,stroke:#1e1e1e
    classDef critical fill:#ffc9c9,stroke:#1e1e1e

    class A,H critical
    class B,C input
    class D warning
    class E,F,G processing
    class I output
```

### 封面图（AI 生成 / 装饰参考，仅供参考）

![Securing AI Agents and Machine Identities](../assets/entities/1password-securing-ai-agents-machine-identities.png) ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

> Agnes image-2.0-flash 生成的 1536×1024 封面。文字可能有拼写错误（典型 AI 图像模型问题），**仅作视觉参考，请以上方 Excalidraw / Mermaid 图为准**。

### 三种可视化对比

| 格式 | 文字准确性 | 可编辑 | 风格 | 推荐场景 |
|------|----------|--------|------|----------|
| **Excalidraw** | ✓ 完美 | ✓ 浏览器/插件可改 | 手绘 (Virgil) | ✨ 首选：演示、分享、嵌入 |
| **Mermaid** | ✓ 完美 | ✓ 修改 .md 即可 | 干净矢量 | 代码嵌入、文本搜索、版本控制 |
| **AI 图像** | ✗ 常拼错 | ✗ 像素锁定 | 手绘 (AI 模拟) | 装饰、封面、社交分享卡 |

### 如何读架构图

1. **三个输入源**（蓝色）：AI Agent、Developer Endpoints、CI/CD Pipelines — 任何需要凭证的身份类型 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
2. **传统 IAM**（橙色）：左侧 limitation box — 无法覆盖机器工作流 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
3. **1Password 解决方案**（紫色）：三件套 — 端点发现 / 使用时保护 / 统一审计 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
4. **核心风险**（红色）：治理盲区 / 凭证蔓延 / 审计薄弱 — 不解决的代价 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
5. **最佳实践**（绿色）：动态保护 / 零信任 / 最小权限 — 实施方向 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

## 核心要点
- AI 代理和非人类身份正在扩展访问风险边界，传统 IAM 无法覆盖机器工作流凭证 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
- 开发者端点、IDE 内、CI/CD 管道中的凭证处于可见性盲区
- 应在凭证使用时动态保护，而非硬编码存储
- 需要建立覆盖人类和机器的统一审计追踪体系

## 背景与问题

随着 AI 代理和自动化工具的普及，访问控制模式正在发生根本性转变。传统的 IAM（身份和访问管理）系统主要针对人类身份设计，但如今凭证越来越多地由机器工作流在开发者端点、IDE 内部以及 CI/CD 管道中创建和使用。 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

这一转变带来三大核心挑战： ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

1. **治理盲区**：安全团队无法有效监控非人类身份的访问行为 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
2. **凭证蔓延**：机器身份产生的凭证分散在多个系统，难以集中管理 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
3. **审计薄弱**：传统审计日志难以追踪 AI 代理的操作轨迹 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

## 深度分析

### 非人类身份的风险特征

AI 代理具有自主决策和行动能力，其身份验证凭证（如 API 密钥、服务账户令牌）一旦泄露或被滥用，攻击者可以： ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

- 在无需二次验证的情况下横向移动
- 以机器身份执行敏感操作
- 绕过基于人类行为的异常检测机制

这类风险的独特之处在于：凭证的创建者和使用者都不是人——由机器工作流在开发者端点、IDE 内部和 CI/CD 管道中生成并消费，发生在传统 IAM 的可见性与控制范围之外 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:13-14]。换句话说，人类身份治理再严密，攻击面仍在「看不见的另一半」——非人类身份一侧；凭证蔓延不是流程失误，而是这种工作方式的必然副产品 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:14-15]。

这与 [[entities/ai-tool-poisoning-exposes-a-major-flaw-in-enterprise-agent-security-v2|Tool Poisoning 攻击]] 形成互补威胁——后者针对工具供应链，前者针对身份认证层。 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

### 传统 IAM 的局限性

传统 IAM 系统设计时假设： ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

- 身份数量有限且相对稳定
- 身份与特定人员强绑定
- 访问行为具有可预测的人类模式

这些假设在 AI 代理场景下均不成立。AI 代理可能同时以多种机器身份运行，且行为模式与人类显著不同。 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

1Password 将这一格局概括为「访问信任鸿沟」（access trust gap）：非人类身份成倍增长时，治理盲区、凭证蔓延、审计薄弱同步放大；同时它判断：无法叫停 AI 代理，唯一出路是让访问控制适应新现实，且是紧迫优先事项 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:15-16]。这把问题从「要不要引入 AI 代理」转换为「如何在既有架构内消化机器身份」。

### 1Password 的解法：三件套能力

根据 1Password 的 webinar 分享，其企业方案聚焦于三个核心能力： ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

1. **端点级发现**：从开发者端点开始识别非人类凭证 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
2. **使用时保护**：在凭证被调用的瞬间进行安全处理，而非静态存储 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
3. **统一审计**：生成跨越人类和机器身份的完整审计轨迹 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

### 「使用时保护」：从静态存储到动态分发

最具架构含义的一条：在凭证被使用的时刻保护，而非硬编码进代码或配置 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:17-21]。

硬编码的问题在于把三个本应独立的属性焊死在一起：

1. **持久暴露**：凭证长期静置磁盘和仓库，泄露窗口等于整个生命周期
2. **广泛复制**：每个仓库、每台开发机、每条流水线各持一份完整副本，一处失守即全部失守
3. **脱离管控**：副本不在密钥系统视野内，吊销与轮换触达不了

「使用时保护」把三者拆开：凭证在使用瞬间由安全设施注入或代理取用，不留静态副本。对 AI 代理尤其关键：代理调用服务多、令牌多，逐一落盘会让蔓延随代理数线性增长；使用时分发把「多份长期凭证」变成「按需短时凭证」。

### 端点作为机器身份治理的第一现场

另一个容易被低估的要点是治理起点：要发现、保护和审计非人类访问，应从端点（endpoint）开始 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:16-17]。

凭证的「栖息地」是开发者端点、IDE 插件、本地环境文件和 CI/CD runner，而非密钥管理服务的目录；清单覆盖不到栖息地就只是空账。端点发现补上「先有清单、再谈治理」的前提——知道有哪些非人类凭证、在哪里、被谁使用，最小权限与轮换才有作用对象。端点也因此位列三件套之首

### 统一审计：把人和机器记进同一本账

第四个要点是生成贯通人类与机器的清晰审计轨迹 ^[raw/articles/1password-securing-ai-agents-machine-identities.md:20-21]。分开记账的审计在实践中失效：一次敏感操作往往是「人类审批 → 代理执行 → 机器凭证调用下游 API」的链条，单看一环还原不了全貌。统一审计把责任链拼回来——出事时能回答「哪个代理、持谁的授权、动了哪个系统」。这也是凭证管理工具与治理体系的分水岭：前者管存放，后者回答谁在何时用凭证做了什么。

### 与网关类方案的分层互补

网关与端点凭证保护并非竞争，而是不同层次的互补。MCP 网关的核心价值恰在身份与访问控制层：集中管理令牌、对接企业 IdP、控制哪个代理能触达哪些工具；它解决的痛点之一正是凭证散落在几十台开发机、缺乏集中管理 ^[raw/articles/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know.md:45-48]，并为每次工具调用留下集中审计日志（用户、代理、服务器、工具、参数、时间） ^[raw/articles/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know.md:53-54]。

但网关只治理「流经自己」的流量，SaaS 预置代理与直连模型提供方的流量不经过网关 ^[raw/articles/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know.md:38-41]。端点侧的发现与使用时保护恰好补上盲区——流量走不走网关，凭证总要在某台机器上被使用。两者叠加成纵深：网关管协议与工具层准入，端点管凭证生命周期。这一分层视角与 [[entities/securing-ai-agents-how-aws-and-cisco-ai-defense-scale-mcp-and-a2a|AWS 和 Cisco 的 AI Defense 方案]] 呼应：1Password 从端点凭证侧切入，AWS/Cisco 从 MCP/A2A 协议侧切入，共同指向同一结论——机器身份需要独立于人类 IAM 的治理框架。 ^[raw/articles/1password-securing-ai-agents-machine-identities.md]

### 落地优先级

综合 webinar 要点，落地可排成序列：

1. **盘点**：从端点发现非人类凭证，建立真实清单
2. **收口**：消除硬编码，改为使用时注入或代理取用
3. **观测**：建立覆盖人类与机器的统一审计轨迹
4. **收敛**：清单与审计就位后，逐步收紧令牌范围与代理权限，向最小权限演进

顺序即方法论：先可见、再可控、后可证。跳过盘点直接上策略，是对看不见的身份做治理；跳过审计直接收紧权限，则分不清正常工作与凭证滥用。

## 与其他安全方案的关联

| 维度 | 1Password 方案 | AWS/Cisco AI Defense | Tool Poisoning 防御 |
|------|---------------|---------------------|-------------------|
| **核心焦点** | 端点凭证发现与保护 | MCP/A2A 协议级安全 | 工具供应链验证 |
| **覆盖范围** | 开发者端点、IDE、CI/CD | AI Agent 通信协议 | 工具注册表元数据 |
| **防护阶段** | 凭证使用时的动态保护 | 协议层的注册与扫描 | 工具加载前的验证 |

详见 [[entities/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know|MCP Gateway 与 AI Gateway 的安全对比]]。^[raw/articles/ai-gateways-vs-mcp-gateways-what-security-teams-need-to-know.md]

## 实践启示

### 对于安全团队

- 立即盘点现有 AI 代理和自动化工具使用的凭证资产
- 评估现有 IAM 是否能覆盖非人类身份场景
- 建立专门的机器身份治理策略

### 对于开发团队

- 避免在代码中硬编码凭证，使用专门的密钥管理服务
- 在 CI/CD 流程中实施最小权限原则
- 为 AI 代理操作启用详细审计日志

### 对于组织

- 将非人类身份纳入整体零信任架构
- 定期审计 AI 代理的权限范围和实际使用情况
- 准备应对 AI 代理被攻击后的应急响应流程

## 相关实体

- [[entities/aws-bedrock-agentcore-identity-security|AgentCore Identity]] — AWS Bedrock Agent 身份与访问管理

→ [[raw/articles/1password-securing-ai-agents-machine-identities|原文存档]] ^[raw/articles/1password-securing-ai-agents-machine-identities.md]
