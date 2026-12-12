---
title: Announcing Claude Managed Agents on Cloudflare
type: entity
tags: [article,newsletter]
created: 2026-05-20
updated: 2026-12-11
review_value: 8
sources: [raw/articles/announcing-claude-managed-agents-on-cloudflare]
review_confidence: 8
review_recommendation: strong
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Announcing Claude Managed Agents on Cloudflare

## 核心要点
- Cloudflare 与 Anthropic 合作，将 Claude Managed Agents 集成到 Cloudflare Sandboxes 环境 
- Claude Agent 的核心推理循环运行在 Anthropic 平台（"大脑"），代码执行等基础设施运行在 Cloudflare（"手"），实现"脑手分离"架构 
- 提供轻量级 V8 isolate 沙箱，毫秒级启动，支持大规模并发，显著降低成本 
- 通过出站代理实现零信任安全模型，防止数据外泄，支持私有服务安全连接 
- 开箱即用内置 Browser Run、Email、自定义工具扩展等能力 

## 深度分析

### 一、"脑手分离"：推理与执行的职责切分

Claude Managed Agents 的 harness 允许开发者在 Anthropic 平台上定义和运行 agent：Claude 在托管环境中可以读文件、执行命令、浏览网页、运行代码，harness 内置 prompt caching、compaction 等 agent-first 性能优化 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:36]。此前使用 Managed Agents 意味着整栈跑在 Anthropic 基础设施上；不少开发者出于安全、合规或性能考虑需要对基础设施有更多掌控——self-managed 环境正为此而生 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:37]。Anthropic 将其概括为 "decoupling the brain from the hands"：核心 agent loop（"大脑"）留在 Anthropic，执行代码的基础设施（"手"）可以放在任何地方，Cloudflare 是其中一个实现 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:38]。

落到控制面上：agent session 启动时向基于 Workers 的 Cloudflare 控制平面发消息，由它为每个 session 分配沙箱环境，用于执行代码、开发应用、运行 CLI 工具，状态在 sleep 之间自动持久化 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:42]。每个沙箱可在 dashboard 中观测，日志可投递到 Datadog、Splunk，并支持 SSH 进入具体机器 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:45]。

这一架构的行业含义在于：模型层与运行时层开始专业化分工——模型层专注推理质量与 [[concepts/agent-harness-engineering-paradigm|harness 工程]]，运行时层专注隔离密度、启动速度与合规控制——执行环境本身正在成为云厂商竞争的新战场。

### 二、部署模型：isolate 与 microVM 的双轨沙箱

文章对规模化成本算了笔账：每个客户要同时跑很多 agent、每个员工要跑数十个 agent，若每个都独占一个 microVM，就是在无谓烧钱 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:51]。为此 Cloudflare 提供基于 V8 isolate 的轻量沙箱：依托 Agents SDK，通过 Codemode 在 Dynamic Workers 里执行任意代码，同时保留文件系统（workspace persistence），只是这一切发生在 isolate 而非 microVM 中 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:52]。

取舍边界清晰：agent 要扮演开发者角色、构建完整应用、运行 Linux 工具时，用基于 Cloudflare Containers 的 microVM 沙箱；追求更快、更便宜、更高并发时，把 backend type 选为 "isolate" 即可切换 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:53-54]。量化预期是毫秒级启动，并能承载上万级并发 agent 的突发规模——这是 VM 路线结构上达不到的形态 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:57]。

值得注意的是这是双轨并存而非替代：轻交互、成本敏感的任务走 isolate，长周期、需要完整开发环境的 agent 走 microVM；两种后端共享同一套控制平面与工具体系，切换只是配置项。这与 [[concepts/agent-sandbox|agent 沙箱]] 领域"按工作负载分层选型"的趋势一致——沙箱原语正从"一种产品"演化为"一组可组合的档位"。

### 三、安全与隔离：零信任出站代理是关键钩子

文章把 Agent 安全问题的起点定义为"连接组织上下文"：agent 要访问私有服务和数据才真正强大，而这恰是风险最高的路径 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:59]。核心机制是可定制的出站代理（outbound proxy）：在沙箱之外向请求动态注入 secrets，agent 本体永远接触不到凭证，从机制上阻断 exfiltration 攻击 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:61]。

私有接入层由 Cloudflare Mesh 与 Workers VPC 承担：内部服务无论在 AWS 还是本地机房，都可通过 post-quantum 加密网络连接，无需 VPN 或堡垒机 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:62]。Claude Managed Agents 经 header injection 或 Mesh/VPC 隧道连接私有服务；egress policy 可以做到"只把选定的服务暴露给选定的沙箱"——allowlist 端点、零信任注入加密凭证、编写自定义 proxy middleware ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:63]。策略粒度可按 tenant、agent 或任意 metadata 施加 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:66]。

这套设计的本质是把"agent 能访问什么"从代码问题变成策略问题：凭证不进 agent 运行时、出口收敛到单一代理层、策略按租户与元数据切分——这是 [[concepts/agent-security-architecture|Agent 安全架构]] 把零信任栈迁移到 agent 执行层的完整落地。

### 四、集成点：开发者平台被编排为 Agent 工具矩阵

浏览器是最普遍的工具需求：curl 走不远的地方，agent 要像人一样渲染 JS 重的应用、截图做 QA、填表单。集成内置 `browser_search`、`browser_execute`、`screenshot`、`browse`、`fetch_to_markdown` 及 Cloudflare 特化的 `web_fetch`，让 agent 操控跑在 Cloudflare 上的浏览器；同时每个动作可审计、可施加 allowlist/denylist、可保存会话录像用于事后调试 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:75]。

Email 侧内置 `send_email`、`email_read`、`email_list`，还可通过邮件启动新 session；agent 可用配置在 Cloudflare Email Service 上的域名发信，代表用户行动、回复转发邮件中的上下文、自主与他人交互 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:77-78]。其他内置工具包括 `call_service`（经 Mesh 或 Workers VPC 连接私有服务）和 `image_generate`（Workers AI 生成图像，与 Claude 的文本推理互补） ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:80]。

扩展路径是 fork 仓库后写自定义工具：在 wrangler config 加 binding、用 Zod 定义输入 schema、在 `custom-tools.js` 实现 run 函数——文中 `r2_host_file` 示例只用十几行代码就把 R2 对象存储包装成"上传文件并返回公开 URL"的工具 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:81-97]。平台层面还有更多拼图：给 session 配 git-backed repo（Artifacts）、Workers AI 边缘推理、Dynamic Workers 托管现场写出的应用 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:99-100]。

这组集成点的共同特征是：Cloudflare 把原本独立的服务（浏览器、邮件、存储、推理、私有网络）编排进 agent 的工具矩阵，agent 开发从"自建基础设施"变成"在现成生态上做胶水层"——既降低了门槛，也把运行路径锁定在 Cloudflare 平台边界内，选型时需权衡这一面。
## 实践启示
1. **快速启动生产级 Agent 部署** — 利用 GitHub 上的默认部署模板（cloudflare/claude-managed-agents），在几分钟内完成从零到生产环境的搭建，无需手动配置复杂的云基础设施。 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:25-33]
2. **根据工作负载类型选择沙箱策略** — 需要快速、便宜、大规模扩展时选择 V8 isolate（毫秒级启动、低成本）；需要完整 Linux 环境、运行 Docker/系统级工具时选择 microVM（Cloudflare Containers）。两者可通过配置无缝切换。 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:52-57]
3. **优先配置出站代理安全策略** — 在 Agent 投入生产前，务必通过可定制代理配置凭证注入规则和服务暴露策略，防止敏感数据外泄。这是将 Agent 连接到内部系统时的首要安全步骤。 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:61-66]
4. **充分利用内置工具减少自研成本** — Browser Run（浏览器控制）、Email（收件箱）、`call_service`（私有服务连接）、`image_generate`（Workers AI 图像生成）等内置工具均已与 Claude Agent 深度集成，启用即可使用，大幅降低自建工具链的工程投入。 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:75-80]
5. **通过自定义工具扩展构建差异化能力** — fork 仓库后，仅需在 `custom-tools.js` 中用 Zod 定义输入 schema 并实现 `run` 函数，即可将 R2 存储、Cloudflare Workers、第三方 API 等任何服务包装为 Agent 工具。这种低代码扩展方式适合在通用能力之上构建垂直场景的竞争壁垒。 ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:81-99]
## 相关实体
- [[entities/anthropic-puts-claude-agents-on-a-meter-across-its]]
- [[entities/claude-managed-agents-self-hosted-sandbox-mcp-tunnels-enterprise]]
- [[entities/claude-managed-agents]]
- [[entities/anthropic-claude-managed-agents-platform-launch]]
- [[entities/anthropic-claude-managed-agents-platform-2026]]

→ [[raw/articles/announcing-claude-managed-agents-on-cloudflare|原文存档]] ^[raw/articles/announcing-claude-managed-agents-on-cloudflare.md:10-104]
