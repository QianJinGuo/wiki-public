---
title: "Real-Time Personalisation at Scale: How Zepto Understands What You Want, Right Now"
created: 2026-06-25
updated: 2026-12-09
type: entity
tags: ["recommendation-system", "real-time", "personalization", "engineering", "ranking"]
provenance_state: inferred
source: "[[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker]]"
confidence: 0.8
review_value: 8
review_confidence: 8
review_recommendation: strong
review_stars: 4
sources:
  - raw/articles/zepto-real-time-personalisation-dual-sequence-ranker
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Real-Time Personalisation at Scale: How Zepto Understands What You Want, Right Now

Zepto 的实时个性化系统：双序列排序器（Dual Sequence Ranker）在高并发场景下的工程实践，涵盖特征工程、模型服务和实时推理链路。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


## 核心内容

[![Image 1: Zepto Tech](https://miro.medium.com/v2/da:true/resize:fill:64:64/0*Zdo4al9KE5LuqNxm)](https://medium.com/@tech.culture?source=post_page---byline--d743b13367c8---------------------------------------)^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


9 min read

2 days ago

Press enter or click to view image in full size^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


![Image 2](https://miro.medium.com/v2/resize:fit:700/1*qxtdmR1I8cptGyc-nkzm9Q.jpeg)^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


Zepto started as a quick-commerce platform for groceries. Today it’s where people shop for electronics, home essentials, gifts and festive needs. The catalogue has grown dramatically, but the app is still the same screen. That same real estate now needs to serve a far wider range of intents, in real-time, to millions of users a day.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


This is what makes in-session personalisation critical. A user browsing at 8 AM on a Tuesday (rushing to add staples before leaving for work) is operating very differently from the same user at 11:30 PM on a Friday, exploring snacks and beverages after a long week. While the historical user profile is identical, the immediate intent has completely shifted. To keep the shopping experience seamless, our ranking systems must instantly adapt to these context switches.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


In this post, we describe the system we built to do exactly that: a real-time dual sequence ranker that combines what a user is doing right now with what they have done before and serves scores within strict milliseconds latency budgets.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


## The Problem: One Screen, Many Intents

Personalisation at Zepto is never a one-size-fits-all _“Recommended for You”_ widget. Our app must seamlessly adapt to a wide spectrum of user intents in real-time from habit driven repurchases to deeply contextual cross sells.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


Press enter or click to view image in full size^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


![Image 3](https://miro.medium.com/v2/resize:fit:700/0*-mfaXffJbzpLGxWB.png)^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


> **_The core issue:_**_User behaviour varies significantly across assets. A model that treats every surface the same, or compresses all interactions into a single static user vector, will overlook these differences — and those mistakes directly translate into lost conversions._

## What Came Before: And Why It Was Not Enough

Before this system, recommendation surfaces at Zepto relied on a combination of Collaborative Filtering (CF), popularity weighted ranking and cohort level models. These approaches had real strengths: they were fast to train, highly interpretable and worked well for head items and well understood user segments.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


But as our catalogue expanded and user journeys became increasingly complex, three structural limitations became glaringly visible:^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


*   **No session awareness:** Prior systems had no visibility into what a user was doing _in the current visit_. A user who opened the app specifically to restock party supplies got the exact same ranking as a user doing a routine weekly shop.
*   **Time blindness:** CF treats interactions from three months ago the same as interactions from three days ago. For fast moving categories such as snacks, beverages and seasonal items, recency matters.
*   **Static user representation:** Compressing a user’s entire history into a single vector is a heavily lossy operation. It works for stable preferences, but completely misses the contextual signals that drive in-session decisions.

> **_The Goal:_**_Build a model that understands both who you are (long term habits) and what you are doing right now (short term session intent) — producing a deeply personalised score for every candidate Stock Keeping Unit (SKU) at inference time._

## System Overview: Architecting the Dual Sequence ReRanker

To address these historical gaps, we built a custom **Dual Sequence ReRanker** — inspired by Alibaba’s [_Deep Interest Network (DIN)_](https://arxiv.org/abs/1706.06978) and [_Behaviour Sequence Transformer (BST)_](https://arxiv.org/abs/1905.12249). Instead of relying on a static snapshot, the new architecture dynamically balances what a user _usually_ does with what they are doing _right now_.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


Press enter or click to view image in full size^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


![Image 4](https://miro.medium.com/v2/resize:fit:700/0*vGgi1GzZnGjweRnY.png)^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


> **_The Architectural Edge_**_Separate encoders ensure neither time horizon drowns the other out. The model leans on history for new sessions, but instantly adapts when in-session intent is strong. Coupled with_**_target aware pooling_**_— which rebuilds the user profile per candidate item — and a_**_hybrid loss function_**_, the model captures a highly precise, context aware signal._

In production, this architecture delivered measurable bottom line improvements across our recommendation surfaces: **Conversion Lift, Tail Item Discovery and Lightning Fast Serving (P99 in low single digit ms).**^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


## Building Intuition: The Full Architecture

Press enter or click to view image in full size^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


![Image 5](https://miro.medium.com/v2/resize:fit:700/0*0htSkTuAbbgUJl25.png)^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


Ranker end-to-end architecture: Token enrichment (item + action + temporal), dual encoders, target aware pooling, fusion gate and ranking head.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


Ranker end-to-end architecture: Token enrichment (item + action + temporal), dual encoders, target aware pooling, fusion gate and ranking head.^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


> **_End-to-End Execution_**_At inference, the model ingests a user’s history alongside their live in-session interactions to score a set of candidate SKUs. It encodes both timelines through separate transformer stacks, computes a candidate specific user representation via target aware pooling, dynamically blends these signals through a learned gate and outputs a final conversion probability — enriched by real-time popularity trends and calendar context._

## 1. Token Enrichment: Richer Than a Product ID

A sequence item isn’t just an ID; it’s a structured token combining three core signals:^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]


*   **Item Embedding (128 d):** A dense SKU vector, initialised from pre-trained embeddings and fine tuned during training.
*   **Action Embedding:** Differentiates interaction types. An _Add-to-Cart (ATC)_ carries heavier 

## 深度分析

### 双序列架构解决"静态用户画像"的根本性缺陷

Zepto 的双序列排序器（Dual Sequence Ranker）直接回应了推荐系统中的一个结构性问题：将用户历史压缩为单一静态向量是极度有损的操作。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md] 双序列设计（长期历史 + 实时会话）通过独立编码器保持两个时间维度的信号完整性，避免短期意图被长期偏好淹没。这一架构灵感来自阿里巴巴的 DIN 和 BST，但 Zepto 将其应用于快商务场景（10 分钟配送），其中会话意图的时效性远比传统电商更强。

### Target-Aware Pooling 的候选级个性化

传统推荐模型计算一次用户表示后对所有候选商品使用同一向量打分。Zepto 的 target-aware pooling 机制为每个候选 SKU 重新构建用户表示——这意味着用户对不同商品的偏好被动态计算，而非用一个通用向量近似。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md] 这种"候选级个性化"显著提升了转化率，尤其是在长尾商品发现场景中。

### Token Enrichment 超越商品 ID

Zepto 的序列 token 不仅是商品 ID，而是融合了商品嵌入（128 维）、动作类型嵌入（加入购物车 vs 浏览 vs 搜索）和时间信号的结构化 token。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md] 这种丰富的 token 表示使得模型能够区分"浏览了某商品"和"将某商品加入购物车"——两者对购买意图的预测力完全不同。

### 从协作过滤到深度排序的演化路径

Zepto 的推荐系统演化路径（CF → 人口加权排序 → 队列级模型 → 双序列排序器）反映了推荐系统的经典演化模式。每个阶段解决了前一阶段的结构性限制：CF 无会话感知，队列级模型无实时性，双序列排序器同时解决了两者。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md]

### 混合损失函数的训练策略

双序列排序器使用混合损失函数同时优化多个目标（转化率、长尾发现、多样性），这比单一损失函数更能平衡推荐系统的多个商业指标。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md] 这种多目标优化在快商务场景中尤为重要——不仅要推荐用户可能购买的商品，还要引导用户发现新品类和长尾商品。

### 神经融合门：逐请求动态决定信谁

两个时间 horizon 的价值随请求变化：空会话只能依赖长期历史，而连续浏览零食五分钟的会话携带强实时意图。Zepto 用可学习的融合门处理这一权衡——门以池化后的双序列表示及元数据（序列长度、重复交互计数、相似度）为输入，输出标量权重 g，按 g×session + (1−g)×history 的凸组合混合两路表示。与固定权重拼接不同，g 逐请求计算；且保留了硬编码回退：某一路序列完全被遮蔽时，门塌缩到活动侧，保证新用户与新会话场景不产生垃圾分数。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md:99-111]

### 排序头的实时信号注入：特征工程胜过模型深度

最终打分是轻量 MLP 而非更深的网络：融合向量与候选 SKU 之外注入四类密集实时信号——用户×SKU 历史交互计数、平台级 28 天全局热度、2 小时滑动窗口趋势（捕捉日内爆发）、日历上下文嵌入（小时/星期/月内周次，对应用餐高峰与周末模式）。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md:113-120] 作者在复盘中明确：2 小时趋势计数器带来的 A/B 提升超过继续堆叠 transformer 层——在毫秒级延迟预算下，特征工程的边际收益大于模型深度。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md:153-153]

### 毫秒级服务与冷启动：架构之外的工程决定项

对 60 个候选逐一跑 transformer 推理需数百毫秒，Zepto 将编码与打分解耦：用户双序列只编码一次，用 torch.expand() 的零拷贝视图把编码结果共享给全部候选，P99 延迟降到个位数毫秒。数据侧，PySpark 的 explode/collect_list 在大规模历史序列上造成集群内存压力与 OOM，改为 range-based window join 避免大数组物化。冷启动用 SKU→子类→大类→全局均值的四级嵌入回退链保证新商品可排；监督信号以 ATC 为主要正样本、从邻近窗口浏览采样硬负样本，滤除位置诱发的标签噪声。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md:141-147]

### 已知局限：资产盲区、新鲜度与演化路线

同一套参数同时服务首页 feed 与购物车 surface，全局热度会压过深度上下文相关性——这是架构当前承认的资产盲区；每日批量重训加序列截断，则意味着对超快趋势滞后、对最活跃用户丢失较老信号。路线图本身构成一份演化地图：把显式搜索查询并入行为序列、流式权重更新与 surface 专属适配层、图表示（LightGCN）与逆倾向得分（IPS）做位置去偏。对想复用该架构的团队，这些局限划出了必须按自身场景重新权衡的三个自由度：surface 参数共享策略、特征新鲜度预算、序列异构性。^[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker.md:167-171]

## 实践启示

1. **推荐系统应分离长期和短期信号**：使用独立编码器处理用户历史和实时会话，避免短期意图被长期偏好淹没，尤其是在会话时效性强的场景（快商务、内容消费）。
2. **Target-aware pooling 是转化率提升的关键**：为每个候选商品重新计算用户表示，而非使用通用用户向量——这在商品品类丰富、用户意图多样的场景中效果尤为显著。
3. **动作类型是被低估的信号源**：将用户行为（浏览、加入购物车、搜索、购买）编码为独立嵌入，使模型能区分不同行为的预测力差异。
4. **推荐系统演化应遵循渐进式路径**：从简单模型（CF）开始，逐步引入更复杂的架构，每个阶段解决前一阶段的结构性限制，而非直接跳到最复杂的方案。
5. **多目标损失函数平衡商业指标**：单一损失函数（如仅优化 CTR）会导致推荐同质化，混合损失函数可以同时优化转化率、多样性和长尾发现。

→ [[raw/articles/zepto-real-time-personalisation-dual-sequence-ranker|原文存档]]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

