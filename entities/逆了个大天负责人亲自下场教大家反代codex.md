---
title: "逆了个大天！负责人亲自下场，教大家反代Codex"
created: 2026-07-24
updated: 2026-11-28
type: entity
tags: [entity, codex, openai, claude-code, reverse-proxy, gpt-5-6, tibo, cli-proxy-api, ai-competition]
source_url:
sources: [raw/articles/逆了个大天负责人亲自下场教大家反代codex]
vxc: 72
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 逆了个大天！负责人亲自下场，教大家反代Codex

> 来源：夕小瑶科技说 (WeChat) | 2026-07-13 | v×c=72
> 核心观点：Codex 负责人 Tibo 公开教用户通过 CLIProxyAPI 将 GPT-5.6 Sol 接到 Claude Code 使用，反映了 AI 产品竞争进入「评论区即更新日志、社区即控制台」的新阶段。

## 摘要

Codex 团队负责人 Tibo 在 2026 年 7 月公开转发教程，教用户使用 CLIProxyAPI 工具将 Codex 订阅中的 GPT-5.6 Sol 模型接入竞争对手 Claude Code 使用。教程仅需三步：安装 CLIProxyAPI、连接 Codex 账号、配置别名。Tibo 甚至承诺「如果这条路被封，欠大家一次额度重置」。事件随后发酵为 OpenAI 与 Anthropic 之间的额度战——Claude 延长促销、增加周用量，Codex 随即取消 5 小时限时并重置额度。文章揭示了 AI 编程产品的新竞争形态：产品版本日志藏进评论区，社区成为产品的野生控制台。^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md]


## 核心要点

- **CLIProxyAPI 反代**：开源代理工具（GitHub 41K+ Star）可将 Codex 订阅包装成标准 API 接口，接入其他 Harness Agent 使用
- **Tibo 的态度**：Codex 团队负责人亲自转发教程、承诺翻车赔额度，表态「我们对框架没有限制」
- **竞争逻辑**：与其逼用户换壳，不如让 GPT 坐进竞争对手的外壳——用户每跑一次 GPT-5.6 Sol 就是一次真实任务数据
- **账号风险**：有用户反映类似操作后 K12 账号被停用，但无官方证据证明由 CLIProxyAPI 直接造成
- **中文社区事件**：开发者 lifcc 分享降低 token 消耗的「偏方」（设 272K 上下文/240K 压缩阈值），Tibo 跨语言、跨时区亲自纠偏
- **上下文撤回**：Tibo 团队曾把 GPT-5.6 Sol 上下文从 272K 提高到 372K，后发现用户用量超预期，临时回滚到 272K
- **额度战全过程**：Claude 宣布延长 Fable 5 促销 + 增加周用量 50% → 57 分钟后 Codex 取消 5 小时限制 + 重置额度
- **Codex 数据**：Tibo 透露 Codex 已达 600 万活跃用户
- **产品运营新范式**：更新日志藏进评论区、团队负责人活跃于社区、竞品在小时内隔空出牌

## 深度分析

### 反代的战略意义：打不过壳，就让模型住进去

事件的起点是开发者 Theo 的不满：Codex 的 Sub Agents 多代理编排不如 Claude Code 顺手，于是他保留 CC 的壳、把干活的模型换成 GPT-5.6 Sol^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:53-55]。面对「用户爱壳不爱模型」的局面，OpenAI 的选择不是封堵而是递梯子——Tibo 先到评论区催更，再表态「我们对框架没有限制」^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:63-66]。逻辑在于：与其逼用户连壳一起换，不如先让 GPT 坐进对手的壳里，用户每多跑一次 GPT-5.6 Sol，模型就多拿到一次真实任务^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:69-71]。这暗示 AI 编程产品正走向「模型即服务、客户端即层」的分拆架构，模型层与交互层可以分开竞争。代价则是风险外溢：有用户反映类似操作后 K12 账号被停用，虽无官方证据指向反代本身，但官方背书不等于零风险^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:75-83]。

### 反代在技术上到底改了什么

CLIProxyAPI 做的事其实很薄：把用户的 Codex 登录态包装成标准 API 接口，供其他 Harness agent 调用^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:57-59]。三步配置（装工具、连账号、建别名 claudex）之后，Claude Code 的编排与工具链原样保留，只有模型调用被指向 GPT-5.6 Sol，且调用仍走用户自己的账号与 OpenAI 服务端^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:19-29]。换言之，反代没有绕开任何计费与鉴权，它只是把「订阅」与「官方客户端」这对原本绑死的组合解耦——这正是 [[concepts/harness-as-product-surface|Harness 即产品面]] 所述「壳与模型可分开选」的技术前提^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:61-63]。41K Star 说明这种解耦需求早已是大规模真实痛点，官方此次等于承认了这条民间管线。

### 社区分发的经济学

传播链条本身值得拆解：教程在 X 上出现后，Linux.do 用户立刻搬运回中文社区并配上「CPA 被 OAI 官方推荐了」的标题，Tibo 的转发又反过来为这个 41K Star 的开源工具二次背书^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:33-39]。对 OpenAI 而言，这是近乎零成本的分发：工程实现由开源项目承担，教程撰写与翻译由社区承担，负责人只需回帖就能把官方意图注入每一个语言社区^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:163-167]。社区由此成为「野生控制台」——有人试边界、有人传偏方、有人报告翻车；但分布式分发也意味着官方无法为每条偏方兜底，账号风险始终由用户自担^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:75-83]。

### 产品运营的「评论区化」

24 小时内的行为序列勾勒出新模式：转教程、约 8 小时后空降中文帖子纠正 lifcc 的省 token 配方、19 小时 29 分钟后承认 372K 上下文导致扣量超预期并回滚、凌晨与 Claude 隔空对线、顺手取消限时^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:87-107]。以前的路径是官方博客 + Release Notes + 工单系统，用户安静等版本；现在版本决策直接在评论区发生——一个中文博主的 config.toml 小技巧，能让 OpenAI 负责人跨语言、跨时区当场批作业^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:93-99]。产品负责人的个人账号由此变成半官方渠道，响应速度本身成了产品竞争力的一部分，[[entities/赛博义父tibo最新访谈专门实体按钮搞重置我想重置就重置|Tibo 式社区运营]]也正从个人风格被推向行业范式。

### 额度战与容量规划的信号

57 分钟的额度对攻（Claude 延长 Fable 5 促销 + 周用量提 50% → Codex 取消 5 小时限制 + 全员重置）说明额度已是 AI 编程产品的核心竞争杠杆^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:121-139]。更深一层，372K→272K 的回滚暴露了供给侧的紧张：上限提到 372K 后用户扣量高于预期，只能临时撤回^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:103-109]；同步撤回的推理强度实验则承认 high/xhigh 档位调用多代理的次数偏多，而新的推理优化预计只能找回约 10% 的可用量^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:117]。在 600 万活跃用户的规模上^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:133-135]，每一次「大方」的额度赠送都是一次精细的容量测算（参见 [[entities/codex额度黑洞终于查清真凶竟是这个小功能|Codex 额度黑洞调查]]）；在 [[concepts/context-window-economics|上下文窗口经济学]]的视角下，窗口大小、推理档位与配额已是同一张资产负债表上的三个联动变量，「I smell fear」式的垃圾话只是这张表的公关包装^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md:143-149]。

## 时间线

| 时间 | 事件 |
|------|------|
| 7月11日 | Tibo 在 Theo 评论区催更，表示「我们对框架没有限制」 |
| 7月12日 | Tibo 转发 CLIProxyAPI 反代教程，亲自下场教用户 |
| ~8小时后 | Tibo 回复中文用户 lifcc 的「省 token 配方」，指正做法不正确 |
| 19小时29分后 | Tibo 承认 372K 上下文导致用户用量超预期，回滚至 272K |
| 7月13日 01:02 | Claude 宣布延长 Fable 5 促销 + 增加周用量 50% |
| 7月13日 01:52 | Tibo 引用 Claude 动态，评论「I think GPT 5.6 is pretty good」 |
| 7月13日 01:59 | Codex 取消 5 小时限制 + 重置额度，Tibo 公布 600 万活跃用户 |

^[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md]

---
## 关联
→ [[raw/articles/逆了个大天负责人亲自下场教大家反代codex.md|原文存档]]
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]
