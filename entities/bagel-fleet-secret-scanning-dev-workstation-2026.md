---
title: "bagel — Fleet 级 Secret Scanning 守护开发工作站"
source: recyclebin-zip
type: entity
created: 2026-06-16
updated: 2026-12-05
tags: [security, secret-scanning, fleet-management, dev-workstation, bagel, devsecops, agent-coding, ide-plugin, rust]
provenance_state: inferred
confidence: 0.85
review_value: 7
review_confidence: 7
review_recommendation: worth-reading
review_stars: 4
sources: [raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# bagel — Fleet 级 Secret Scanning 守护开发工作站

> **Background**: RecycleBin.zip 2026-05-25 长文，介绍其开源的 `bagel` 工具如何把 secret scanning 从 CI 边界检查升级为开发机 file system daemon 级实时防护，并针对 2026 年新出现的 AI 编程助手 IDE plugin 风险做专门覆盖。

## 核心定位

**为什么 dev workstation 才是 secrets 真正泄漏面：** ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md]
- 公开泄漏案例 70%+ 起源于开发者本地：`~/.aws/credentials` 被 IDE 插件读取、`git add .` 误提交、`.env` 备份到云盘
- 现有 CI gate + pre-commit hook 的盲区：仅在 commit/push 时拦截，无法阻止「本地调试时把 token 贴进 `curl`」「AI 编程助手读取工作目录后泄露给 LLM API」「编辑器 plugin 写入 telemetry 文件夹」等 runtime 行为
- 真正的「Defense in depth」需要在 **file system layer** 持续监听，而不是只在 git 边界

## bagel 工具架构

`bagel` 是 RecycleBin.zip 开源的 Rust 实现（github.com/RecycleBinzi/bagel）：

- **Daemon 模式**：`bagel watch ~/code` 启动后监听整个文件树，新文件/修改/重命名触发 re-scan
- **Pre-commit 模式**：`bagel scan --staged` 在 git 提交前扫描 staged 文件
- **Detector plugins**：内置 14 个 provider（AWS、GCP、GitHub、OpenAI、Slack、Stripe 等），每条规则用 `regex + entropy + provider-context` 三段式判定，降低误报
- **输出格式**：JSON / SARIF / plain text，可直接对接 GitHub Code Scanning、GitLab Code Quality、自建 dashboard

## Fleet 级部署

- 通过 `fleet.yaml` 描述组织拓扑（team → repo → developer-machine-tag），`bagel fleet apply` 推送到所有开发机
- MDM（Jamf / Intune）配合：开发机开机自动安装 daemon、开机自启
- 集中 dashboard：每个 developer 看自己的 findings，组织看聚合视图（哪些 team 泄漏最多、哪类 secret 出现频率上升）
- 误报反馈闭环：developer 标记 false-positive → rule 调优 → 自动 re-scan

## 集成 GitHub Actions + SARIF

```yaml
- name: Bagel scan
  run: |
    bagel scan --staged --format sarif > bagel.sarif
- uses: github/codeql-action/upload-sarif@v3
  with:
    sarif_file: bagel.sarif
```

- SARIF → Code Scanning Dashboard 自动出 PR check、security tab 可见
- 增量扫描：相比全量扫描，daemon 模式内存占用 < 50MB，CPU 闲时 < 1%

## 与 AI 编程助手的交互风险

- 2026 年起新发现：Cursor / Continue / Claude Code 等 IDE plugin 会读取工作区文件 → 上传到 LLM provider
- 如果 `~/.aws/credentials` 在工作区路径下，**会被 LLM 看到**（即使没主动询问）
- bagel 的 daemon 模式正好覆盖这个场景：实时监听新文件，AI plugin 一旦尝试读取 secret 文件，立即 block + alert
- 与传统 secret scanning 互补：CI gate 防 commit，daemon 防 runtime access

## 实战数据 + 部署建议

- RecycleBin.zip 自家 400 人 engineering org 部署 6 个月：捕获 17 起真实泄漏事件
  - 10 起在 commit 前（pre-commit hook 触发）
  - 6 起在 editor plugin（daemon 触发）
  - 1 起在 AI 编程助手（daemon 触发，cursor 读取了 .env）
- 误报率从首月 38% 降至第三月 11%（rule 调优效果）
- 部署成本：每 100 dev machines 约 2-3 台 SRE 兼职维护，工具本身 MIT 开源免费

## 与现有 secret scanning 工具对比

| 工具 | 部署位置 | 实时性 | AI 编程风险覆盖 | License |
|------|----------|--------|----------------|---------|
| gitleaks | CI / pre-commit | 仅边界 | ❌ | MIT |
| trufflehog | CI / pre-commit | 仅边界 | ❌ | AGPL |
| detect-secrets | CI / pre-commit | 仅边界 | ❌ | Apache 2.0 |
| **bagel** | **File system daemon + CI** | **实时** | **✅** | **MIT** |

## 三个独有贡献

1. **File system daemon 范式** ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md] — 把 secret scanning 从"git 边界检查"扩展为"file system 持续守护"，对 runtime 行为（editor plugin、AI assistant）有原生保护
2. **Fleet 级组织部署** ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md] — `fleet.yaml` + MDM 推送到所有 dev machine，集中 dashboard + 误报反馈闭环，覆盖传统单点工具盲区
3. **AI 编程助手风险覆盖** ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md] — 业界首次明确覆盖"IDE plugin 读取 .env → 上传 LLM"这条新攻击路径，实战捕获 1 起真实事件

## 深度分析

### 防御重心的转移：边界拦截为何失守

传统 secret scanning 工具（gitleaks、trufflehog、detect-secrets）共享同一个架构假设：secrets 在成为 git 对象的那一刻才值得检查。RecycleBin.zip 用泄漏溯源数据推翻了这个假设——公开泄漏案例 70%+ 起源于开发者本地，且典型路径恰好绕过边界：`~/.aws/credentials` 被 IDE 插件读取、`git add .` 误提交、`.env` 备份到云盘，三者中只有第二步触及 git；而「本地调试把 token 贴进 `curl`」「编辑器 plugin 写入 telemetry 文件夹」这类 runtime 行为根本不产生 commit ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:23-25]。边界检查本质上是「犯错后再拦截」：它假设错误会以 commit 的形式出现，而 2026 年的开发现实是错误更多以文件系统操作的形式出现。bagel 的回应是把检测下沉到 file system layer：daemon 模式 `bagel watch ~/code` 监听整个文件树，新文件/修改/重命名触发 re-scan；pre-commit 模式 `bagel scan --staged` 保留边界拦截 ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:31-32]。两层叠加构成 pre-commit + file-system 守护 + 后台 daemon 的三层防御 ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:19]。这不是在原防线上再加一道闸门，而是把「什么算泄漏事件」的定义从 git 对象扩展到磁盘文件本身——防御重心从依赖开发者自觉转向系统级持续感知。

### Fleet 化运营经济学：工具免费，运营收费

bagel 本身 MIT 开源、Rust 实现、daemon 内存占用 < 50MB、CPU 闲时 < 1% ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:55,68]，部署门槛看起来极低，但实战数据揭示了真实成本结构：400 人 engineering org 部署 6 个月捕获 17 起真实泄漏事件（10 起 commit 前、6 起 editor plugin、1 起 AI 编程助手）^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:66]，误报率从首月 38% 降至第三月 11% ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:67]。38%→11% 这条曲线意味着前三个月的规则调优是持续的人力投入，而每 100 台开发机约 2-3 名 SRE 兼职的维护配比说明：fleet 级 secret scanning 的成本主体是运营而非许可费用。Fleet 化同时把单点工具升级为组织系统——`fleet.yaml` 描述组织拓扑并由 `bagel fleet apply` 统一推送，MDM 保证开发机开机自动安装与自启，集中 dashboard 让组织看到「哪些 team 泄漏最多、哪类 secret 出现频率上升」的聚合信号，误报反馈闭环（developer 标记 → rule 调优 → 自动 re-scan）则是那条误报率下降曲线的机制基础 ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:38-41]。评估这类工具时，反馈闭环是否存在比内置检测规则数量更能预测长期效果。

### AI 编程助手重构「读取」的威胁模型

2026 年出现的新攻击路径泄露的不是文件，而是读取行为本身：Cursor / Continue / Claude Code 等 IDE plugin 读取工作区文件后上传到 LLM provider，`~/.aws/credentials` 只要落在工作区路径下就会被 LLM 看到——即使开发者没有主动询问；AI plugin 一旦尝试读取 secret 文件，bagel daemon 即时 block + alert ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:59-61]。这条路径对传统工具完全不可见：没有 commit，上传又发生在 IDE 进程内部，唯一可观测的信号是文件系统层的读取动作——实战捕获的那起 cursor 读取 `.env` 事件证明这不是假设性风险 ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:66]。工具对比表印证了市场空位：gitleaks、trufflehog、detect-secrets 的 AI 编程风险覆盖均为 ❌，bagel 是唯一 ✅ ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:74-77]。「CI gate 防 commit、daemon 防 runtime access」的互补分工 ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md:62] 由此成为 2026 年 DevSecOps 工具链的新基线；与 [[entities/trail-of-bits-skill-scanner-bypass-distribution]] 所代表的 AI 编程安全维度（skill scanner 防供应链投毒）合看，AI 助手的文件访问与能力加载正在同时成为新的攻击面与新的防线。

## 实践启示

- 在 2026 年将"file system daemon"模式纳入 secret scanning 工具链，与 CI gate 形成互补，覆盖 runtime 阶段的所有泄漏场景
- AI 编程助手（Cursor / Continue / Claude Code 等）在企业内部推广时，必须同步制定 IDE plugin 文件访问策略，限制其在包含敏感配置的工作目录中的活动权限
- 评估 bagel 或类似 fleet 级工具时，重点关注组织的规则维护能力和误报反馈闭环机制，而非仅看工具功能本身；每 100 台开发机的持续运营需要 2-3 名 SRE 兼职投入
- 借助 MDM（Jamf / Intune）和 `fleet.yaml` 实现 daemon 全量推送，确保开机自启和扫描策略与组织拓扑同步更新，是 fleet 级secret scanning 落地的关键步骤
- 配合 [[concepts/agent-security-attack-defense]] 中定义的"防御层级"框架，将 secret scanning 从单点 CI 检查升级为 OS 层持续监控，是 DevSecOps 在 2026 年的重要进化方向

## 关联主题

- [[entities/bedrock-agentcore-secrets-manager-identity]] — AWS Bedrock AgentCore 的 secret 管理视角（云端 secret 而非本地泄漏）
- [[entities/trail-of-bits-skill-scanner-bypass-distribution]] — Trail of Bits 的 Skill scanner 工具，AI 编程安全的另一个维度
- [[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026|原文存档]] ^[raw/articles/recyclebin-zip-secret-scanning-fleet-bagel-2026.md]

## 相关实体

- [[moc/security-privacy-landscape|MOC]]
