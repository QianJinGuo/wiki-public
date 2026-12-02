---
title: "Qwen 3.8-Max：首个开源权重的 Qwen-Max 级模型"
created: 2026-08-04
updated: 2026-12-03
type: entity
tags: [qwen, alibaba, model, open-weights, moe, agent, autonomous-coding, harness, self-evolution, long-horizon, rl]
sources: [raw/articles/qwen38-max-open-weights-release]
confidence: 0.7
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Qwen 3.8-Max：首个开源权重的 Qwen-Max 级模型

## 摘要

Qwen 3.8-Max 是通义千问家族迄今最强的模型，也是**首次开源权重（open weights）的 Qwen-Max 级模型**——权重将于发布后一周放出。模型基于 Qwen 3.5 架构基础扩展至 **2.4 万亿参数（MoE，95B 激活）**，在编码、工作、研究、长程任务上全面提升。官方博客用三个「无人干预长程自主实验」证明其能力：10+ 天自主构建自进化 Harness、约 5 天复现并超越一篇 LLM 论文、24 小时在线竞赛击败 87% 的人类队伍。^[raw/articles/qwen38-max-open-weights-release.md]

## 核心要点

- **2.4T 总参数 / 95B 激活**：MoE 架构，激活参数约 95B，是 Qwen 家族规模最大模型，也是首个开源权重的 Max 级模型（对标闭源旗舰）。
- **自主编码实验（oh-my-cli）**：10+ 天长程自主运行，构建自进化 Harness，累计 265 commits / 127 PRs / 151 issues。
- **科研复现实验**：从零复现《Unified Data Selection for LLM Reasoning》论文（约 7,600 行代码、1,100+ actions、33 轮 GPU 训练），复现 6 大结论（AIME24 随机基线 +7.7%），随后自我进化出超越论文的新方法（再 +2.7 点）。
- **竞赛实验**：WWW2025 多模态对话意图识别挑战赛（526 个人类队伍），自主微调 BERT/MacBERT/RoBERTa + Qwen2.5-VL-7B + Chinese-CLIP 加权投票系统，最终准确率 0.60 → 0.853，击败 458/526（87%）队伍。
- **共同主线**：模型不遵循固定计划，而是通过**反馈环路自进化**（self-evolves through feedback loops）——无论是升级自身的 Harness、逐轮改进科研方法、还是逐次提交爬升竞赛榜单。

## 深度分析

### 开源权重战略：旗舰级模型首次开放意味着什么

这次发布的关键不是「又多了一个开源模型」，而是开放对象第一次落到 Max 级旗舰本身：家族迄今最强的 2.4 万亿参数模型，权重在发布约一周后放出^[raw/articles/qwen38-max-open-weights-release.md:12-15]。「API 先行、权重延后」的排期本身就是策略——先给 QwenCloud 留出独占的商业化窗口，再把权重交给开源生态，让同一代模型同时收割云收入与社区采用。放在 Kimi K3 已开放 2.8T 级权重的背景下（见实践启示第 1 条），旗舰级开源正在从个案变成前沿竞争的默认动作：被开放的不再是落后一代的型号，而是刚刚刷新家族纪录的那一个，闭源旗舰的能力溢价被压缩到「权重尚未放出」的时间差上。值得注意的边界是：本条原始来源只宣布开放这一事实，未给出许可证条款——旗舰开源的战略价值最终取决于许可是否允许商用与自部署，这是评估时必须补上的信息缺口。反过来，对 Qwen 自己而言，把最强模型开放出去还有生态层的意义：社区在其权重上做的微调、蒸馏与评测，都可能沉淀为下一代训练的数据与认知来源——开放从「分享」变成了竞争手段本身。

### MoE 稀疏激活经济学：2.4T 总参为何只激活 95B

95B 激活约为 2.4T 总参的 4%，这组数字是「开源旗舰」在经济上能够成立的先决条件：推理成本跟随激活参数走，自部署者得到的是旗舰级容量，而不是 2.4T 级的推理账单——接近百 B 级稠密模型的推理成本，换取旗舰级的参数容量。但总参规模同时划定了门槛下限：完整权重需要能容纳 2.4T 参数的存储与显存，真正的自部署仍限于资源充足的机构，大众市场继续以 QwenCloud API 为主通道^[raw/articles/qwen38-max-open-weights-release.md:13-15]。稀疏架构也解释了能力面的宽度：编码、工作、研究、长程任务被官方描述为同一个模型内的并行提升^[raw/articles/qwen38-max-open-weights-release.md:15]，意味着不同域的专家参数可以共存而互不挤占。还值得注意的是，官方把「总参 / 激活」两个数字并列写进旗舰发布口径——激活比已经从工程细节升格为定位叙事的组成部分。在开放权重可自部署的前提下，这种「广而不乱」的能力结构，正是企业把旗舰模型接进自有 harness 时最需要的形态。激活率也是这类发布最易被误读的数字：总参决定能力上限与训练资本开支，激活参数决定单位 token 推理成本，两个数字必须放在一起读，引用任何一个都会得出错误的部署结论。

### 长程自主 + 规模化 RL：对闭源前沿的正面定位

与闭源实验室的口径相比，Qwen 把证据标准从单轮 benchmark 分数换成了「多天自主运行 + 公开可查的产物」：oh-my-cli 的完整过程痕迹公开在 GitHub 仓库，截至 7 月 30 日约 16 天累计 265 commits / 127 PRs / 151 issues^[raw/articles/qwen38-max-open-weights-release.md:23]。官方对三个实验的归因是同一条主线——模型不是固定计划的执行者，而是在无人帮助的条件下通过反馈环路持续自我进化^[raw/articles/qwen38-max-open-weights-release.md:16]，与核心要点归纳的「共同主线」互相印证。这种「结果必须由真实运行产出」的评测口径比榜单分数更难刷：仓库、复现结论、榜单名次都是可独立核查的产物。路线图上，官方把「真实工作」——多步骤、重工具、填充日常职业的任务——定义为前沿模型创造经济价值的另一条主赛道，并预告通过联合扩展 RL 环境与算力，在 QwenWork / Claude Code / Codex 等多个主流 harness 上统一抬升通用工作能力^[raw/articles/qwen38-max-open-weights-release.md:35-37]（原始存档在此处截断）。对闭源前沿的定位由此清晰：竞争焦点不在单轮问答的智力展示，而在「谁能让模型可靠地完成几天无人监督的长程工作」——开放权重加公开过程痕迹，是 Qwen 在这个维度上能给出、而闭源对手在结构上难以给出的可信度论据。整体看，三个实验与 RL 路线图构成两层论证：实验层证明「多天自主 + 自进化」当下已经可行，产品层承诺把这种能力沿 harness 生态铺成通用工作能力——前者是证据，后者是扩张路径。
## 实践启示

1. **开源权重是新的竞争维度**：首个开源 Max 级权重意味着开源模型首次与闭源旗舰同规格（2.4T 规模）正面竞争，延续 Kimi K3（2.8T 开源）开启的「开源权重升级竞赛」。
2. **长程自主是评测前沿**：官方评测不再以单轮 benchmark 为主，而是以「多天长程任务 + 自主迭代 + 真实产物」衡量模型，与 [[concepts/agent-harness-engineering-paradigm|Harness Engineering]] 视角一致。
3. **自我进化循环是模型能力放大器**：oh-my-cli 的 issue 状态机 + 自测试 + 多源演化模式，与 [[entities/agentscope-builder-enterprise-self-evolving-agent-harness|AgentScope Builder 自进化 Agent Harness]] 属于同一设计空间。
4. **科研复现实验价值高**：复现论文（+7.7% 复现基线）到超越论文（+2.7 点）的完整轨迹，是评测模型科研自主性的可复现范例。

## 相关实体

- [[entities/qwen3.7-max-opus-level-experience-code-secret-garden|Qwen3.7-Max Opus 级体验]] — 上一代旗舰实测
- [[entities/kimi-k3-the-open-weights-escalation|Kimi K3: The Open-Weights Escalation]] — 开源权重升级竞赛背景
- [[entities/open-models-recap-more-on-kimi-k3-qwen-38-xis-waic-speech|Open models recap]] — 社区对 Qwen 3.8 的早期观察
- [[entities/agentscope-builder-enterprise-self-evolving-agent-harness|AgentScope Builder 自进化 Harness]] — 同类自主演化系统
- [[entities/agent-self-evolution-evaluator-bottleneck|Agent 自进化评测瓶颈]] — 自主进化的评测约束
- Agent Loop 设计 — 反馈环路设计
- [[concepts/moe-mixture-of-experts-2025|MoE 架构]] — 2.4T 稀疏激活架构基础

→ [[raw/articles/qwen38-max-open-weights-release|原文存档]]
