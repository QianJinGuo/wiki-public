---

title: "AutoClaw 使用体验：自带 66 个 Skill、可接入聊天工具、安全性高"
created: 2026-05-11
updated: 2026-12-12
type: entity
tags: [wechat, agent, openclaw, zhipuai]
review_value: 7
review_confidence: 7
sources: [raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# AutoClaw 使用体验：自带 66 个 Skill、可接入聊天工具、安全性高

## 摘要
AutoClaw 是智谱推出的 OpenClaw 本地客户端，旨在降低 AI Agent 的使用门槛。用户只需 1 分钟即可在本地电脑安装完整的 OpenClaw 环境，自带 66 个内置 Skill，支持接入飞书等办公协作工具，数据全程留在本地，安全性高。相比云端方案，AutoClaw 在启动成本、响应速度、数据安全和模型自由度方面具有明显优势。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

## 核心要点
- **零门槛安装**：下载客户端 → 注册登录 → 选择模型，1 分钟完成安装^
- **66 个内置 Skill**：覆盖大多数日常办公和创作需求^
- **多模型支持**：智谱 GLM/ Pony2、DeepSeek、Kimi、MiniMax、Google Banana2 等^
- **飞书接入**：支持一键自动配置（Mac）或手动配置（Windows），可将 Agent 拉入群聊协作^
- **本地优先**：数据不出本机，能力不降级，成本可控^

## 安装与配置
AutoClaw 提供极简安装流程： ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
1. 下载客户端并注册登录 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
2. 点击快速配置，选择内置模型直接使用 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
3. 如有自有 API，可在偏好设置中填入（支持 GLM、DeepSeek、Kimi、MiniMax） ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
对于已安装过 OpenClaw 的用户，AutoClaw 提供配置迁移功能，自动完成环境迁移。登录后会显示风险警示，建议认真阅读——OpenClaw 本身存在一定安全风险，但只要管控到位影响可控。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

## 内置 Skill 与扩展机制
AutoClaw 内置 **66 个 Skill**，基本覆盖普通用户的日常需求。用户还可以安装外部 Skill（如 baoyu-skills 用于生成文章配图），安装过程极为简单——直接告诉 AutoClaw 帮忙安装即可。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
支持的 Skill 安装来源包括 GitHub 上的社区 Skill 仓库，安装后在 `/.agent/skills` 目录中可见。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

## 飞书接入
AutoClaw 支持接入飞书（Feishu/Lark），提供两种配置方式： ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
**一键配置（仅 Mac）**：点击开启自动配置后，AutoClaw 会自动打开浏览器并操控完成自动化安装，用户只需扫码登录。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
**手动配置（Windows/Mac）**：需在飞书开放平台创建应用，获取机器人 ID 和 Secret，按步骤配置权限、事件回调，并等待管理员审批。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
接入完成后，用户可在飞书群聊中与 AutoClaw 对话，支持查询新闻、创建 PPT、设置定时提醒等功能。 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

## 深度分析

### 1. 门槛消除：高曝光与低使用率之间的落差
OpenClaw 的 GitHub Star 数一度接近 30 万，被称为软件类开源项目中的"星标第一"，各大平台都在反复刷到这支"龙虾"，但高曝光并不等于高使用率。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:21-23] 想跑一个 OpenClaw 当时只有三条路：花钱租云服务器按月付费、自己折腾环境配置、去鹅厂门口排大队，对绝大多数人来说走到这一步基本就放弃了。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:28-32] 即便愿意折腾，配置错了跑不起来、官网地址找不对、看不懂的报错和依赖冲突仍会把小白挡在门外，很多人最后要么放弃，要么花几百块买"代安装服务"。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:33-37] 文章由此给出判断：真正有价值的不是"再出一个更强的 Agent"，而是先把安装和使用门槛彻底打下来；AutoClaw 的定位正是后者。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:38-40]

### 2. 本地与云端：两种 Agent 托管模式的结构性差异
文章把主流云端方案（腾讯云、KimiClaw 等）比作"共享工位"：小龙虾养在别人家，得排队、交租、隔着网线喊话；AutoClaw 则把小龙虾直接养在用户自己的电脑里。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:190-192] 按文中的对比维度，云端方案需按月付费租用云机器，能力受限于云端配置和平台封装、可能打折扣，响应速度取决于服务器负载、高峰期卡顿，数据经过云端存在隐私风险，模型通常绑定平台指定。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:194-198] 本地方案则是免费一键安装、完整 OpenClaw 原生能力、本地秒级响应、数据全部留在本机，软件免费加可选任意模型套餐，长期成本丰俭由人；为 Agent 任务打造的 Pony2 模型内置其中，GLM-5 也能用。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:198-199] 需要注意，这组对比出自推广性文章，属于厂商视角的卖点清单而非中立评测。

### 3. Skill 双层生态：内置打底，对话式扩展
AutoClaw 内置 66 个 Skill，可直接在对话中询问龙虾内置了哪些，官方口径是基本覆盖大多数人的需求。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:63-64] 在内置能力之外还支持安装外部 Skill：作者日常以内容创作为主，直接在对话里让龙虾安装生成文章配图的 baoyu-skills，装完后在 /.agent/skills 目录中可见。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:66-68] 测试中作者用 GLM-5 生成了适合小红书发布的星座运势图片，并指出想要更好的中文图片效果可换用谷歌的 nano banana2——把 apikey 填进配置，或直接在对话框把 key 丢给 AutoClaw 让它自己配置。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:70-73] 这种"内置打底 + 对话式扩展"的双层结构，意味着 Agent 的能力边界随用户工作流持续生长，而不是出厂固化的。

### 4. 飞书接入：把 Agent 从单机搬进协作流
对接飞书有两种方式。一键配置仅限 Mac：点击开启后 AutoClaw 自动打开浏览器，扫码登录后由它自己操控浏览器完成自动化安装，体验是"点一下就自动完成"；Windows 用户需走手动配置。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:75-80] 手动配置是一条完整的开放平台工作流：创建应用、获取机器人 ID 和 Secret、添加机器人、用"批量导入权限"粘贴 JSON 开通消息读写权限、事件回调选长连接模式并添加 im.message.receive_v1，最后创建版本提交发布等待管理员审批。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:131-179] 过程中的权限问题解法统一：AutoClaw 发送授权链接，去飞书后台点击授权即可。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:180-183] 群聊实测包括总结群聊情况、查询最近新闻、用新闻创建 PPT（界面比较美观）；生成内容有时间差，在对话框描述即可修正；定时提醒也用自然语言创建。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:184-187]

### 5. 安全叙事与剩余摩擦
登录第一屏就是风险警示，作者的平衡判断是：OpenClaw 有安全风险，但管控到位则影响不大。^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:48-49] AutoClaw 的安全叙事有三层：数据本地化，所有数据留在本机、不经过第三方^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:197-198]；最小授权，飞书接入用按 tenant/user 分组的显式权限清单并需管理员审批^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:141-179]；过程透明，装了什么 Skill 在 /.agent/skills 目录可见^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:66-68]。同时文章也暴露了两处摩擦：一键配置仅限 Mac^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:77-78]，生成内容存在时间差、需人工在对话框纠正^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md:185-187]。这说明它的"低门槛"目前主要覆盖 Mac 用户与常见任务，跨平台一致性与事实准确性仍待补齐。

## 实践启示
### 1. 选型建议
- **优先选择 AutoClaw 的场景**：个人用户、小团队、对数据隐私有顾虑的组织
- **仍选云端方案的场景**：缺乏本地算力、需要 7×24 小时后台运行、技术运维能力不足的企业 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

### 2. 快速上手路径
1. 从 [autoglm.zhipuai.cn/autoclaw](https://autoglm.zhipuai.cn/autoclaw) 下载安装 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
2. 使用智谱内置模型（Pony2 或 GLM-5）快速体验 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
3. 根据需要接入飞书，测试群聊协作场景 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]
4. 探索内置 Skill 清单，找到适合自己工作流的组合 ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

### 3. 安全使用建议
- 首次使用前认真阅读风险警示
- 对敏感数据操作时，确认 Agent 无权限访问无关内容
- 定期检查 `/.agent/skills` 目录，确保无未知 Skill 被安装

### 4. 效率提升技巧
- 图片生成任务：切换 Google Banana2 模型效果更佳（直接告诉 AutoClaw 配置即可）
- 定时提醒：使用自然语言直接创建，如"下午三点提醒我开会"
- PPT 创建：结合最新新闻，让 AutoClaw 自动生成内容后自行校对时间准确性

### 5. 关注演进方向
AutoClaw 目前仍处于早期阶段，建议持续关注： ^[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高.md]

- Skill 生态的丰富度（社区 Skill 数量和质量）
- Windows 版一键配置功能的完善
- 更多办公工具（钉钉、企业微信）的接入支持

## 相关实体
- [[concepts/coding-harness-engineering|Coding Harness 工程本质]]
- [[entities/hermes-agent-memory-system-vs-openclaw|Hermes Agent 记忆系统深度拆解]]

- [[entities/语音输入喊了这么多年千问电脑版一出手就把键盘卷没了|语音输入喊了这么多年，千问电脑版一出手就把键盘卷没了？]]
- [[entities/特斯拉百万年薪招数据标注员朝九晚五无需ai经验|特斯拉百万年薪招数据标注员，朝九晚五，无需AI经验]]
- [[entities/我给hermes配了4个agent真正有用的是这些事|我给Hermes配了4个Agent，真正有用的是这些事]]
- [[entities/aiaigc-summit-guest-lineup|AIAIGC峰会嘉宾阵容]]
- [[entities/hermes-agent-vs-openclaw-comparison|Hermes Agent vs OpenClaw 对比分析]]
- [[entities/openclaw-comprehensive-guide-32k-chars|OpenClaw 完全指南：这可能是全网最新最全的系统化教程了！（3.2W字，建议收藏）]]
- [[entities/openclaw-comprehensive-guide|OpenCLAW 完全指南]]
- [[entities/openclaw-agent-observability-session-logs-otel-sls|OpenClaw Agent 可观测性体系 — Session 审计日志 + OTEL + SLS]]
- [[entities/imclaw通过微信飞书操控claude-code-coodex-gemini-clipi-agent蜂群|IMClaw：通过微信/飞书操控ClaudeCode/Codex/GeminiCLI/Pi Agent蜂群]]
- [[entities/context-window-management|Agent 上下文窗口管理对比]]
- [[entities/agent-reliability-engineering-skillify-continuous-improvement|Agent 可靠性的工程解法：从 Skillify 看持续改进机制]]
- [[moc/ai-skill-design|MOC]]
→ [[raw/articles/autoclaw-使用体验自带-66-个-skill可接入聊天工具安全性高|原文存档]]
