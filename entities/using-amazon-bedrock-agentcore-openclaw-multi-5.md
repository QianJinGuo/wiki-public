---


title: "基于 AWS 示例项目，展示如何将 OpenClaw 迁移为基于 Amazon Bedrock AgentCore 的多租户 Serverless 架构"
created: 2026-05-16
updated: 2026-12-03
type: entity
tags: [agent, openclaw, aws, architecture, ai]
sources:
  - raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5
review_value: 7
review_confidence: 7
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# "基于 AWS 示例项目，展示如何将 OpenClaw 迁移为基于 Amazon Bedrock AgentCore 的多租户 Serverless 架构"
---   ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
title: "AI Agent 的迁移与现代化 — 使用 Amazon Bedrock AgentCore 将 OpenClaw 从单机改造为多租户 Serverless 架构 第五篇 | Amazon Web Services" ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
url: https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-5/ ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
摘要：基于 AWS 示例项目，展示如何将 OpenClaw 迁移为基于 Amazon Bedrock AgentCore 的多租户 Serverless 架构。全系列 6 篇，涵盖 Replatform 与 Refactor 两种策略。本篇为第五篇：配置消息渠道与端到端验证，配置 Telegram / 飞书 Bot、发送第一条消息、查看监控大盘和日志。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
**目录** ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
01[七、配置消息渠道](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-5/#section1) ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
02[八、发送消息验证](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-5/#section2) ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
03[九、查看监控和日志](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-5/#section3) ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
04[相关链接](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-5/#section4) ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

* * *

## 七、配置消息渠道
基础设施和运行时都部署完了，现在需要把 IM 渠道的消息推送接到我们的 [Amazon API Gateway](https://aws.amazon.com/cn/api-gateway/) 上。这一步对应的是 Refactor 中"消息接入"维度的改造 — 传统 OpenClaw 的 Gateway 直接监听端口，现在改为通过 webhook 回调的方式接入。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
本步骤至少选一个渠道配置。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
选哪个渠道？Telegram 配置步骤最少；飞书适合国内企业环境但步骤多。本节先讲 Telegram，飞书见后半部分。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

### 选项 A：配置 Telegram
A1：用 BotFather 创建 Telegram Bot ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   在 Telegram 中搜索 `@BotFather`（官方账号，带蓝色对勾）并开启对话
*   发送 `/newbot`
*   BotFather 提示：请起个显示名字（Name），例如 `OpenClaw Demo`
*   BotFather 提示：请起个 username，必须以 `bot` 结尾，全局唯一，例如 `my_openclaw_demo_bot`
*   成功后 BotFather 会回复一段包含 Token 的消息，格式类似：
`123456789:***` ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   把这个 Token 复制保存（后面要用）
为什么做这一步：BotFather 是 Telegram 官方的 Bot 管理入口。Token 相当于 Bot 的身份凭证，请像密码一样妥善保管，不要提交到公开代码仓库。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
A2：把 Token 存入 AWS Secrets Manager^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
```
aws secretsmanager update-secret \
  --secret-id openclaw/channels/telegram \
  --secret-string 'YOUR_BOT_TOKEN' \
  --region $TARGET_REGION
```
PowerShell^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
把上面的 `YOUR_BOT_TOKEN` 替换成 BotFather 给你的真实 Token。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：在 Phase 1 部署时，`openclaw/channels/telegram` 这个 Secret 就已经创建了但里面是空占位值，现在把真实 Token 填进去。容器和 Router Lambda 会从 Secrets Manager 读取这个 Token 与 Telegram 通信。这也是迁移中安全维度的改进 — 传统 OpenClaw 把 API 密钥存在本地的 `auth-profiles.json` 文件里，现在统一由 AWS Secrets Manager 加密管理。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
这一步必须在运行 setup-telegram.sh 之前完成，因为脚本会从 Secrets Manager 读取 Token 来注册 webhook。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
A3：运行 Telegram 配置脚本^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
```
./scripts/setup-telegram.sh
```
PowerShell ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
脚本会自动： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
1.   从 Secrets Manager 读取你刚存的 Token ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
2.   从 [AWS CloudFormation](https://aws.amazon.com/cn/cloudformation/) 读取 API Gateway URL ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
3.   调用 Telegram `setWebhook` API，把 webhook 指向 `{ApiUrl}/webhook/telegram`，同时传入 secret_token 用于后续的签名验证 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
4.   提示你输入 Telegram user ID（纯数字，不是 username），自动写入 DynamoDB 白名单 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：如何找到自己的 Telegram user ID？有两种方法： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
① 在 Telegram 里搜索 `@userinfobot`，给它发任意消息，它会回复你的数字 user ID ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
② 或者先给你的新 Bot 发一条消息（会被系统拒绝，但拒绝消息里会显示你的 user ID） ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么需要白名单？默认 `registration_open=false`，只有 DynamoDB 里有 `ALLOW#telegram:xxx` 记录的用户才能用 Bot。这样你的 Bot 不会被陌生人滥用。后续想加更多用户，用 `./scripts/manage-allowlist.sh add telegram:user_id`。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

### 选项 B：配置飞书
B1：创建飞书自建应用 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
1.   打开飞书开放平台 [https://open.feishu.cn/app](https://open.feishu.cn/app)（需要企业飞书账号） ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
2.   点击"创建企业自建应用"，填写应用名称、描述、图标 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
3.   创建后进入应用详情页，在左侧菜单找到"添加应用能力"，添加机器人能力 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：飞书的 Bot 能力挂在"自建应用"下，一个应用可以开启多种能力（机器人、网页应用、小程序等），这里我们只需要机器人。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
B2：配置权限 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
在应用详情页 → 权限管理，添加以下 5 个权限： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   `im:message` — 接收用户消息
*   `im:message:send_as_bot` — 以机器人身份发消息
*   `im:message.content:readonly` — 读取消息内容
*   `im:chat:readonly` — 读取群组信息
*   `im:resource` — 下载图片/文件
为什么做这一步：这些权限是 Bot 能收发消息和处理图片的基础。飞书的权限比较细粒度，需要逐个开启。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
B3：配置事件订阅 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
在应用详情页 → 事件订阅： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
1.   先开启加密策略：生成 `Encrypt Key` 和 `Verification Token`，保存备用（后面要填入 Secrets Manager） ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
2.   请求地址填入：`{API_URL}webhook/feishu`（API_URL 从 CloudFormation `OpenClawRouter` stack 的 `ApiUrl` 输出获取） ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
3.   订阅模式选择"将事件发送至开发者服务器" ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
4.   添加事件： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

    *   `im.message.receive_v1`（必须）— 接收用户消息
    *   `im.chat.member.bot.added_v1`（推荐）— 机器人被加入群
    *   `im.chat.member.bot.deleted_v1`（推荐）— 机器人被移出群
为什么做这一步：飞书的 webhook 事件是 AES-256-CBC 加密的（需要 Encrypt Key 解密），Verification Token 用来验证请求确实来自飞书。Router Lambda 已经内置了解密和验证逻辑。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
B4：发布应用^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
在应用详情页 → 版本管理与发布，提交发布申请并等待企业管理员审批通过。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
重要：没发布的应用只有开发者自己能看到，其他用户在飞书里搜不到你的 Bot。必须发布后才能实际使用。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
B5：运行飞书配置脚本^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
```
./scripts/setup-feishu.sh
```
PowerShell ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
脚本会交互式提示你输入 4 个凭证（都能在飞书开发者后台找到）： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   App ID：凭证与基础信息 → App ID
*   App Secret：凭证与基础信息 → App Secret
*   Verification Token：事件订阅 → 加密策略
*   Encrypt Key：事件订阅 → 加密策略
然后脚本会： ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   把 4 个凭证以 JSON 格式存入 Secrets Manager（`openclaw/channels/feishu`）
*   提示你输入自己的飞书 open_id（格式 `ou_xxxxxxxx`），加入白名单
为什么做这一步：如何找到自己的 open_id？先给 Bot 发一条消息，因为你还没在白名单里，系统会拒绝并在日志里记录你的 open_id，可以去 CloudWatch `/openclaw/lambda/router` Log Group 查看。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

## 八、发送消息验证
到这一步，整个迁移改造已经完成。现在来验证端到端的消息链路是否打通。下面的时序图展示了一条消息从用户发出到 AI 回复的完整旅程 — 这也是迁移后架构的实际运行路径：^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
**容器内部：microVM 里的三个进程**^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| 进程 | 角色 | 职责 |^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| --- | --- | --- |^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| Contract Server | 管家 | microVM 的入口进程。负责健康检查（`/ping`）、请求路由（`/invocations`）、工作区同步（S3 ↔ 本地）、STS 限制版凭证管理（每 45 分钟刷新）。OpenClaw 启动前，由内置的 Lightweight Agent 临时应答 |^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| OpenClaw | 主力 | 真正的 AI Agent 进程。启动后接管所有用户请求，执行 17 个内置工具和 5 个预装社区技能 |^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| Bedrock Proxy | 翻译官 | OpenClaw 原生使用 OpenAI 格式的 API 调用，Proxy 将其转换为 Amazon Bedrock ConverseStream API 格式，同时注入 Guardrails 配置 |^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第一步：给 Bot 发送第一条消息^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
在 Telegram 中找到你的 Bot，发送：^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
```
你好，介绍一下你自己
```
PowerShell ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：第一条消息会触发冷启动：AgentCore Runtime 为你的会话创建一个新的 microVM，大约 10-15 秒后由 Lightweight Agent 先响应。后续消息不需要重新创建 microVM，响应速度取决于 AI 回复的复杂度（简单问题几秒，复杂问题可能十几秒）。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第二步：测试常用功能 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
| 发送什么 | 测试什么能力 | 涉及的迁移改造点 |
| --- | --- | --- |
| "帮我搜一下今天北京天气" | web_search 工具（NAT Gateway 出网） | 网络架构（VPC + NAT） |
| 发一张图片并问"这是什么" | 图片上传 + Bedrock 多模态 | S3 存储 + 模型调用 Replatform |
| "帮我把这段文字存到 notes.md" | write_user_file 工具（S3 用户文件） | 数据持久化 Refactor |
| "列出我的文件" | list_user_files 工具 | Per-User S3 前缀隔离 |
| "每天早上 8 点提醒我喝水" | create_schedule 工具（EventBridge 定时任务） | 定时任务 Refactor |
为什么做这一步：每种测试对应架构中的一个组件，验证整个迁移链路是否打通。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

## 九、查看监控和日志
监控是 Replatform 带来的直观运维体验提升。迁移后，所有组件的日志、指标、告警都集中在 Amazon CloudWatch 里，通过统一的 Dashboard 即可掌握系统运行状态。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第一步：查看 Router Lambda 日志 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
去 CloudWatch → Log groups → `/openclaw/lambda/router` ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：这里能看到每条消息的完整处理过程：webhook 验证、用户查询、调用 AgentCore、响应返回。排错时第一站。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第二步：查看 AgentCore 容器日志 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
去 CloudWatch → Log groups → 搜 `bedrock-agentcore/runtimes/openclaw_agent` ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：容器内部的运行日志：Contract Server 启动过程、Proxy 调用 Bedrock、OpenClaw 工具执行等。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第三步：查看用量大盘 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
去 CloudWatch → Dashboards → `OpenClaw-Token-Analytics-` ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：看到你刚才对话消耗了多少 Token、估算成本。用量大盘的数据来自 Bedrock 调用日志 → Token Metrics Lambda → DynamoDB + CloudWatch 指标。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
第四步：查看 [Amazon DynamoDB](https://aws.amazon.com/cn/dynamodb/) 数据 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
去 DynamoDB 控制台 → `openclaw-identity` 表 → Explore items ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
为什么做这一步：能看到几种记录：`CHANNEL#telegram:xxx`（渠道映射）、`USER#xxx`（用户信息）、`SESSION`（当前会话）、`ALLOW#`（白名单）、`CRON#`（定时任务）。 ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

## 相关链接
**➡️ 下一步行动：** ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
**相关产品：** ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   [Amazon Bedrock](https://aws.amazon.com/cn/bedrock/?p=bl_pr_bedrock_l=1) — 用于构建生成式人工智能应用程序和代理的端到端平台
*   [Amazon S3](https://aws.amazon.com/cn/s3/?p=bl_pr_s3_l=2) — 适用于 AI、分析和存档的几乎无限的安全对象存储
*   [Amazon CloudWatch](https://aws.amazon.com/cn/cloudwatch/?p=bl_pr_cloudwatch_l=3) — 可观测性工具
*   [Amazon Secrets Manager](https://aws.amazon.com/cn/secrets-manager/?p=bl_pr_secrets-manager_l=4) — 密钥管理
*   [Amazon DynamoDB](https://aws.amazon.com/cn/dynamodb/?p=bl_pr_dynamodb_l=5) — 无服务器分布式 NoSQL 数据库
**系列文章：** ^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]

*   [第一篇：为什么要把 OpenClaw 从单机搬到 AWS](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-1/?p=bl_ar_l=1)
*   [第二篇：环境准备与代码获取](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-2/?p=bl_ar_l=2)
*   [第三篇：Phase 1 — 部署基础设施](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-3/?p=bl_ar_l=3)
*   [第四篇：Phase 2 & 3 — 部署 AgentCore Runtime 与业务层](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-4/?p=bl_ar_l=4)
*   [第六篇：清理资源与总结展望](https://aws.amazon.com/cn/blogs/china/using-amazon-bedrock-agentcore-openclaw-multi-6/?p=bl_ar_l=5)

## 深度分析

本篇是 OpenClaw → Bedrock AgentCore 迁移系列的第五篇，处理迁移的"最后一公里"：基础设施与运行时已就绪，剩下的问题是——IM 消息如何流进来、AI 回复如何流出去、运维如何确认整条链路真的在工作。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:20-23]

### 一、渠道接入：同一个 webhook 模式下的两种信任模型

Telegram 与飞书表面上都是"平台把事件推到 API Gateway 的 webhook 端点"，配置流程却暴露了两种截然不同的信任模型。Telegram 极简：BotFather 拿 Token、存入 Secrets Manager、脚本调 setWebhook 注册回调并传 secret_token 做签名验证，三步完成。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:24-58] 飞书则把企业级约束全部显性化：5 个细粒度权限逐个开启、事件以 AES-256-CBC 加密、Verification Token 验证来源、应用发布还要企业管理员审批。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:65-85] 这说明 webhook 接入从来不是统一模式——每个 IM 平台都在回调之上叠加自己的认证/加密/审批层。示例项目的对策是把异构性全部吸收进 Router Lambda（其已内置飞书解密与验证逻辑），核心 Agent 进程完全不感知平台差异：异构性收敛在边界层，内核保持纯粹。

另一条主线是身份门控：默认 `registration_open=false`，只有 DynamoDB 白名单里有 `ALLOW#telegram:xxx` 的用户能用 Bot，Telegram 用纯数字 user ID、飞书用 `ou_` 前缀 open_id 各自入册。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:53-58] 有趣的是飞书 open_id 的获取路径本身就依赖可观测性——被拒消息会在 Router 日志里留下 open_id，从日志反查身份。这套"白名单 + 凭证托管"组合是传统 `auth-profiles.json` 本地文件模式的安全升级，与 [[concepts/agent-security-architecture]] 的集中托管思路及 [[entities/enterprise-openclaw-security-deploy-architecture-guide]] 的生产安全面相呼应。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:43]

### 二、microVM 三进程协作：协议垫片是迁移的省力杠杆

八节开头的进程表是全系列信息量最大的片段之一，三个进程的分工暗含迁移的核心策略。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:104-112] **Contract Server（管家）**负责健康检查、请求路由、S3 工作区同步，以及 STS 限制版凭证的每 45 分钟轮换；OpenClaw 启动完成前，还由内置 Lightweight Agent 临时应答，把冷启动窗口变成"等待但有响应"。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:110] **OpenClaw（主力）**启动后接管请求，17 个内置工具与 5 个社区技能原样运行。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:111] **Bedrock Proxy（翻译官）**把 OpenClaw 原生的 OpenAI 格式调用翻译为 Bedrock ConverseStream，并顺路注入 Guardrails。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:112]

三进程模型真正揭示的是这次迁移的省力杠杆：OpenClaw 二进制几乎未被改动，云化代价由两个外围进程承担——Contract Server 管生命周期与凭证，Proxy 管协议与策略。这正是 Replatform（而非重写）的实现方式：协议垫片让"换模型后端"成为独立可替换的组件问题；Guardrails 在 Proxy 层注入而非改 Agent 代码，安全策略便可独立于 Agent 版本演进。microVM 的隔离语义与 [[concepts/agent-sandbox]] 的"每会话独立执行环境"同构，而 45 分钟一轮的限时 STS 凭证则结构性消除了长驻服务器上"凭证长期有效"的隐忧。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:110]

### 三、验证即文档：测试矩阵绑定架构改造点

八节的"测试常用功能"表容易被当作操作手册略读，实际是一份架构映射文档：每行用户动作同时标注"测试什么能力"与"涉及的迁移改造点"——web_search 对应 VPC+NAT、图片问答对应 S3+多模态、write_user_file 对应持久化 Refactor、list_user_files 对应 Per-User 前缀隔离、create_schedule 对应 EventBridge 定时任务。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:120-128] 五条消息覆盖网络、存储、持久化、隔离、调度五个维度，任何一条失败都能直接定位到具体组件。可复用的方法论是：迁移验收用例不应只测"功能可用"，而应逐条绑定架构改造点，让测试矩阵成为迁移范围的活文档。冷启动的处理同属此列——首条消息触发 microVM 创建，约 10-15 秒后 Lightweight Agent 先响应，后续消息不再重建。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:113-119] 用临时应答把不可控的平台延迟转化为可预期体验，而不是让用户面对静默，这类平台级延迟应作为 Serverless Agent 产品 UX 的一等公民来设计。

### 四、可观测性三视角：排错、运行时与成本各归其位

九节把监控拆成三个视角，恰好对应三个故障域。Router Lambda 日志覆盖消息完整旅程（webhook 验证→调用 AgentCore→响应返回），是路由排错第一站；AgentCore 容器日志暴露 microVM 内部行为，是运行时排错入口；Token Analytics 大盘把 Bedrock 调用日志经 Token Metrics Lambda 汇入 DynamoDB 与 CloudWatch，回答"这次对话花了多少钱"。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:129-139] 分层暗示的运维原则是：先定位故障域（路由/运行时/成本），再进对应视角，而非在单一日志流里大海捞针。这与 [[concepts/llm-observability-4-layer-model]] 的多视角框架相合。

DynamoDB `openclaw-identity` 表的五种记录同样值得注意：`CHANNEL#`（渠道映射）、`USER#`（用户信息）、`SESSION`（会话）、`ALLOW#`（白名单）、`CRON#`（定时任务）。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md:140-142] 一张表同时承担身份、授权、会话与调度四类状态，是 Serverless 下"用受管存储替代进程内存"的必然结果——传统 OpenClaw 的状态散落在单机文件里，如今状态从进程私有变成控制台可见，整机状态模型一次浏览即可审计。成本侧同理：没有 per-message 的 Token 归集，Serverless Agent 的成本只是月末账单上的黑盒数字，这与 [[concepts/ai-cost-optimization-framework]] 的度量先行原则一致。
## 实践启示
1. **优先配置 Telegram 再飞书**：如果时间有限，优先验证 Telegram 渠道（步骤最少），确认端到端链路畅通后再投入飞书配置。飞书的加密策略（Encrypt Key + Verification Token）和发布审批流程会使调试周期显著拉长。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
2. **凭证写入先于脚本运行**：Telegram 的 `setup-telegram.sh` 和飞书的 `setup-feishu.sh` 依赖 Secrets Manager 中已就绪的凭证。错误顺序（先跑脚本再填凭证）会导致脚本执行失败，需要重新运行。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
3. **白名单是生产安全的基础**：`registration_open=false` + DynamoDB 白名单是防止 Bot 被陌生人滥用的第一道防线。初始配置完成后，建议立即通过 `./scripts/manage-allowlist.sh` 添加所有受信任用户，再开放渠道。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
4. **冷启动延迟需要纳入 UX 设计**：首次消息触发 microVM 创建约需 10-15 秒，用户体验上这是"等待但有响应"。建议在 Bot 欢迎消息或文档中告知用户首次交互会有稍长延迟，避免用户误以为 Bot 无响应而重复发送消息。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
5. **监控大盘是运维的主入口**：CloudWatch 的 Router Lambda 日志是排查消息路由失败的第一站；AgentCore 容器日志用于排查 OpenClaw 本身的问题；Token Analytics 大盘用于实时评估 AI 成本。三个视角缺一不可，建议运维团队为每个视角准备标准化的查询过滤条件。^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]
## 相关实体
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-2]]
- [[entities/ai-agent-的迁移与现代化-使用-amazon-bedrock-agentcore-将-openclaw-从单机改造为多租户-serverless-架构-]]
- [[entities/openclaw-multi-2]]
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-3]]
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-6]]

→ [[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md|原文存档]]^[raw/articles/using-amazon-bedrock-agentcore-openclaw-multi-5.md]