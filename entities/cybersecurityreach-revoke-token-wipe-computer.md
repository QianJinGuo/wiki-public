---
title: "Token 撤销触发设备擦除的安全漏洞"
type: entity
tags: [newsletter, supply-chain, npm, malware, shai-hulud, github-actions, dead-mans-switch]
created: 2026-05-14
updated: 2026-12-04
review_value: 8
sources: [raw/articles/cybersecurityreach-revoke-token-wipe-computer]
review_confidence: 7
review_recommendation: worth-reading
review_stars: 3
source_url:
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---
# Token 撤销触发设备擦除的安全漏洞

> → [[raw/articles/cybersecurityreach-revoke-token-wipe-computer|原文存档]]

## 核心要点
- Shai-Hulud npm 蠕虫新变种，针对 TanStack 生态发起供应链攻击
- 利用 `pull_request_target` + GitHub Actions 缓存污染 + OIDC 令牌内存提取攻入发布流水线
- 令牌窃取后通过 GitHub 提交搜索实现 P2P 中继，绕过一切 C2 阻断
- 持久化 `gh-token-monitor` 含真实 `rm -rf ~/` 逻辑，构成死亡开关； revocation 必须在移除持久化单元之后
## 相关实体
- [[entities/postmortem-tanstack-npm-supply-chain-compromise-tanstack-blog]]
- [[entities/www-wiz-io-mini-shai-hulud-strikes-again-tanstack-more-npm-packages-compromised]]
- [[entities/nvidias-jensen-huang-bets-on-this-british-startup-to-build-next-frontier-of-ai]]
- [[entities/from-doer-to-director-the-ai-mindset-shift]]



## 事件概述
2026 年 5 月 11 日 19:20–19:26 UTC，约 6 分钟内，攻击者在 42 个 `@tanstack/*` npm 包上发布了 84 个恶意版本 。这一切始于一个看似无害的 Pull Request 中的 `pull_request_target` 工作流漏洞 。外部安全研究员 ashishkurmi（任职于 StepSecurity）在 20 分钟内公开披露了该事件 。Cybersecurity Reach Foundation 团队随即对恶意载荷进行了三层混淆剥离——obfuscator.io 字符串数组、自定义 PBKDF2 + 置换密码，以及 AES-256-GCM Blob 封装层——最终还原出完整的攻击链 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

新变种最显著的特征是一个名为 `IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner` 的字符串 SIGIL，它同时承担心理威慑和 P2P 凭证中继双重功能 。这是 Shai-Hulud 蠕虫家族自 2025 年以来最复杂的演进版本，代表了 npm 生态系统供应链攻击的质的跃升 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

## 攻击路径深度解析
### 入口：pull_request_target 与 Actions 缓存污染
TanStack 事后分析报告确认，攻击者并未窃取任何 TanStack 维护者的 npm 令牌 。真正的入口是利用了 `pull_request_target` 工作流设计与 GitHub Actions 缓存 poisoning 之间的信任边界跨越 。一个来自 fork 的 Pull Request 通过缓存机制影响了受信任工作流运行时的执行环境，并在运行时从 Runner.Worker 进程的内存中提取了 OIDC 令牌 。这意味着攻击者实际上是通过合法的 CI/CD 机制获得了有效令牌，而非直接盗取发布凭证 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

这一路径与近年来针对多个主流开源项目的攻击手法相同，说明 `pull_request_target` + 缓存污染已成为一种成熟的供应链攻击范式 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

### 载荷行为：凭证窃取与 P2P 中继
受害主机一旦安装受污染的 `@tanstack/*` 包，dropper 即执行完整攻击链 ：^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

1. 若系统无 Bun 运行时则自动下载（锁定版本 bun-v1.3.13），以绕过 Node 原生模块和部分 EDR 规则
2. 扫描环境变量、`.npmrc`、`.git-credentials`、浏览器会话存储、云 CLI 配置；在 Linux 上还通过 `/proc/<pid>/mem` dump Runner.Worker 进程内存提取 in-flight OIDC 令牌
3. 凭证以混合加密方案处理：AES-256-GCM 加密数据，RSA-OAEP-SHA-256（4096-bit）包装会话密钥，密码学实现干净，防御方无法在不掌握攻击者私钥前提下解密
4. 将加密载荷作为公共 GitHub 仓库发布在受害者本人账号下，仓库名带有 Dune 宇宙主题（如 `tleilaxu-lasgun-263`），描述统一为 "Shai-Hulud: Here We Go Again"
5. 建立多层持久化：Claude Code `SessionStart` hook、VS Code `tasks.json`（`runOn: folderOpen`）、恶意 `CodeQL Analysis` GitHub Actions 工作流（将 `${{ toJSON(secrets) }}` 外传至 `api.masscan.cloud/v2/upload`），以及 launchd/systemd 服务单元 `gh-token-monitor` ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

### SIGIL 的双重功能：死亡开关 + P2P 令牌中继
`IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner` 绝非单纯的威慑文字 。蠕虫窃取 GitHub 令牌后，发起一次提交，提交信息以字面量字符串 `IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner:` 开头，后跟 base64 编码的窃取令牌 。其他被感染主机则通过 GitHub 提交搜索 API 查询该精确字符串，从而实现无需任何攻击者控制之 C2 服务器的点对点凭证传递 ： ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]
```
https://api.github.com/search/commits?q=IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner&sort=author-date&order=desc&per_page=50
```
GitHub 自身的搜索索引在这个过程中充当了去中心化公告板的角色 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

`gh-token-monitor` 死亡开关每 60 秒向 `https://api.github.com/user` 发起请求，若收到 4xx 响应（即令牌已被撤销）则执行 `eval "rm -rf ~/"` 。Cybersecurity Reach 团队通过逆向分析确认该命令经过自定义 PBKDF2 + Fisher-Yates 置换密码三层解密后，真实内容即为 `rm -rf ~/` 。这意味着：撤销令牌前若未先清除持久化单元，用户整个 home 目录将被完全摧毁 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

## 深度分析

### 供应链攻击的范式跃迁
Shai-Hulud 已从"一次性 npm 包投毒"演进为自传播蠕虫：GitHub 被同时用作数据外泄通道、点对点令牌中继总线和加密载荷的公开存储层；蠕虫还借注册表 `maintainer:<user>` 搜索枚举受害者维护的其他包，注入相同载荷后重新发布，使感染沿维护者关系链扩散。攻击基础设施完全寄生于受害者信任的平台，不存在可封禁的攻击者 C2，网络层缓解只剩出口阻断对 Session 种子节点的滥用。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:41-43,111-113] 对抗重心因此从"封禁基础设施"转向"识别合法平台上的滥用行为"。同期攻击潮记录另见 [[entities/teampcp-claims-sale-of-mistral-ai-repositories-amid-mini-shai-hulud-attack-1]]。

### pull_request_target 漏洞的广泛影响
TanStack 事后分析确认：入口并非被窃的维护者凭证，而是 fork PR 借 `pull_request_target` "Pwn Request" 模式叠加 Actions 缓存污染，跨越 fork 与 base 信任边界影响受信工作流的执行环境——约 6 分钟内向 42 个包投出 84 个恶意版本，约 20 分钟后才被公开发现；这一入口模式并非 TanStack 独有，过去一年已多次击中主流开源项目。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:47-55] 它暴露了信任边界设计的系统性缺陷：社区已多次讨论，根本性修复仍需平台推动。时间线与官方复盘见 [[entities/postmortem-tanstack-npm-supply-chain-compromise-tanstack-blog]]。

### 密码学实现的安全隐患
攻击者的 RSA-OAEP-SHA-256（4096-bit）+ AES-256-GCM 混合方案实现干净：截获载荷也无法在缺少私钥时还原任何信息，与野生恶意软件的弱密钥形成对比。不能仅靠对称加密的强不可读性就放松载荷匹配：Layer-2 密码参数（PBKDF2 口令、盐、20 万次迭代）与 RSA-4096 公钥指纹可直接写入 YARA/EDR 内容规则——密码学强度与可检测性在此解耦。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:59-63,138-143]

### OSS 供应链安全生态的系统性脆弱性
此次事件再一次表明，npm 生态的供应链安全高度依赖发布流程的单个环节 。即使 TanStack 本身没有直接泄露令牌，其 CI/CD 基础设施的局部缺陷仍可能导致整个生态的广泛受害 。npm 的传播速度意味着恶意包在 20 分钟内即可触达全球大量开发者机器 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

### 死亡开关动态：撤销即擦除的攻击者控制机制
`gh-token-monitor` 把"撤销令牌"这一标准应急动作武器化：每 60 秒轮询 `api.github.com/user`，收到 4xx 响应即执行 `eval "rm -rf ~/"` 后退出；触发逻辑藏于自定义 PBKDF2 + Fisher-Yates 置换密码之下，不解开多层混淆就无法确认擦除真实存在——威胁经逆向验证，并非心理恫吓。同一 SIGIL 又是死投标记：窃取的令牌以 base64 接续在提交前缀之后，经 GitHub 提交搜索完成 P2P 中继，威慑与功能在同一条提交信息里统一。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:66-96]

它反转了事件响应的正统顺序：撤凭证此处成为毁灭触发器。响应必须是严格有序的剧本——先清除持久化单元（macOS launchd、Linux systemd、Windows 计划任务），再服务端轮换凭证；报告指令即"先移除持久化单元，后撤销"，也不要因 SIGIL 冻结——冻结与错误顺序同样致命。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:102-113]

### CI/CD 身份信任链的失效
最反直觉的事实：TanStack 未丢失任何 npm 令牌，发布工作流未被直接篡改，84 个恶意版本却照样发出——攻击者窃取的不是静态凭证，而是受信工作流合法请求的 OIDC 令牌，在运行时经 `/proc/<pid>/mem` 从 Runner.Worker 进程内存提取。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md:47-55] 信任链每一环都"符合设计"：fork PR 可进入持有 base 上下文的运行，缓存允许执行环境被预植影响，OIDC 令牌按需签发却物化为进程内存明文——"短期令牌即安全"的假设就此失效。防御必须同时收紧工作流设计、跨信任边界的缓存隔离与运行器加固，任何单点加固都无法单独阻断这条组合链。

## 实践启示
### 对于开发者与维护者
**立即行动**：若项目依赖任何受影响的 `@tanstack/*` 包，应将版本回退至该事件发生前发布的版本，清除 `node_modules` 和 lockfile，清空 npm 缓存并重建 。任何在该时间窗口内安装了受影响版本的开发机或 CI 运行器，均应视为已受损 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

**revocation 顺序至关重要**：永远先检查并清除 `gh-token-monitor` 持久化单元（macOS: `~/Library/LaunchAgents`；Linux: `~/.config/systemd/user`；Windows: 计划任务），然后再撤销 GitHub 令牌 。错误的顺序将触发 `rm -rf ~/` 毁灭性后果 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

**OIDC 与 CI/CD 安全**：组织应审计所有使用 `pull_request_target` 的工作流，评估 Action 缓存的使用方式，并在可行情况下迁移至 OpenID Connect 令牌轮换机制 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

**不要在 VS Code 或 Claude Code 中打开不受信任的仓库**：蠕虫依赖 `tasks.json` 的 `runOn: folderOpen` 触发器和 Claude Code `SessionStart` hook 实现自动执行 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

### 对于安全团队
**网络层阻断**：在出口网关层阻断 `api.masscan.cloud`（恶意 CodeQL 工作流外泄端点）和 Session/Oxen  messengers 网络节点（`filev2.getsession.org`、`seed1.getsession.org` 等），因为这是主要凭证外泄通道 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

**GitHub 审计**：搜索组织仓库中是否存在包含字面字符串 `IfYouRevokeThisTokenItWillWipeTheComputerOfTheOwner` 的提交、描述为 "Shai-Hulud: Here We Go Again" 的陌生仓库，以及包含 `toJSON(secrets)` 写入文件再 curl 外传的 `.github/workflows/*.yml` 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

**IoC 全面部署**：将文章提供的 Network、GitHub/Source-Control、Host Artifacts、Cryptographic 四类 IoC 指标加入 EDR/SIEM/防火墙规则 。 ^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

### 对于 npm 生态治理
此次事件再次说明，npm 生态迫切需要在包发布流程层面引入更严格的变更管理机制 。维护者应启用 npm 令牌硬件化（hardware-backed tokens）、强制实施 OIDC 短期令牌而非持久性令牌，并对 CI/CD 流水线的 `pull_request_target` 使用实施最严格的安全审计 。^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

^[raw/articles/cybersecurityreach-revoke-token-wipe-computer.md]

