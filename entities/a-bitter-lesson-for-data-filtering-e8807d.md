---

title: A Bitter Lesson for Data Filtering
type: entity
tags: [ai, agent, runtime]
created: 2026-05-21
updated: 2026-12-09
review_value: 7
sources: [raw/articles/a-bitter-lesson-for-data-filtering-e8807d]
review_confidence: 6
review_recommendation: worth-reading
review_stars: 4
score_validated: 2026-09-05
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# A Bitter Lesson for Data Filtering

## 摘要

本文（arXiv:2605.19407，作者 Christopher Mohri、John Duchi 与 Tatsunori Hashimoto）通过面向"高计算、数据稀缺"（high compute, data-scarce）区间的新 scaling studies，考察了大模型预训练中的数据过滤问题。核心发现反直觉且极具冲击力：当算力足够时，最好的数据过滤器就是不过滤数据——充分训练的大参数模型不仅能容忍低质量与干扰（distractor）数据，反而会从中受益。这一结论直接挑战了"预训练必须过滤出高质量数据"的主流信念，并与 Rich Sutton 的 "Bitter Lesson" 形成深刻呼应。^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md]

## 核心要点

- **反直觉的核心结论**：在足够算力支持下，"the best data filter is no data filter"——过滤本身不再是预训练的必要条件。
- **大模型从"差"数据中获益**：sufficiently trained 的大参数模型不仅容忍低质量和干扰数据，反而利用它们获得更好的训练效果。
- **挑战主流信念**：论文针对"只保留高质量信息对预训练至关重要"这一普遍认知提出了实证层面的质疑。
- **与 Bitter Lesson 一脉相承**：与 Rich Sutton 的经典论断一致——不要过度注入人类归纳偏置，让 scale 与学习算法自己发挥作用。
- **数据过滤是一种先验注入**：过滤规则编码了人类对"什么数据值得学"的判断，本质上是另一种形式的人为 inductive bias。
- **明确的适用边界**：结论限于 high compute、data-scarce 场景；数据丰富、算力受限的常规训练中过滤仍有价值。
- **研究定位**：arXiv 预印本（2026-05-19 提交），cs.LG/cs.AI，完整方法学与消融细节有待全文与同行评审确认。

## 深度分析

### 1. What the paper actually claims, and what it cannot claim

The abstract makes a deliberately narrow empirical claim: new scaling studies targeting the high compute, data-scarce regime show that the marginal benefit of filtering disappears, and that sufficiently trained large-parameter models not merely tolerate low-quality and distractor data but convert it into additional learning signal — "nominal 'poor' data" ends up helping the final model. ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:56] Crucially, the mechanism is compute-conditioned, not unconditional: the claim is that *given enough compute*, the best filter is no filter, which is a statement about the compute-to-data ratio, not a blanket endorsement of dirty data. Reading it as a universal rule would be the classic scaling-law misapplication; the finding belongs in the same family as [[concepts/scaling-laws|Scaling Laws]] — regime-dependent curves, not laws of nature — and sits in tension with the [[concepts/data-quality-framework|Data Quality Framework]] assumption that curation is always net-positive. The paper identifies the regime where that assumption inverts. ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:56]

### 2. The "common belief" framing: filtering as injected prior

The authors explicitly set up their result against "an apparently common belief that filtering data to include only high-quality information is essential" — and that word *apparently* is doing work. Any filter is a human prior about what is worth learning, baked in as inductive bias: a quality scorer, a dedup threshold, a perplexity cut all encode one distribution's notion of "good" and discard the rest. When compute is abundant, the cost of that prior surfaces: it caps the data distribution the model can see, and the model's own capacity to separate signal from noise — purchased with scale — renders the human pre-selection redundant or harmful. This is the data-engineering restatement of Sutton's bitter lesson: methods that lean on scale and search beat methods that encode human knowledge, and filtering is exactly such an encoding. ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:56]

### 3. Why "poor" data can be a net positive

The surprising half of the abstract — that large models *benefit* from distractor data — admits a reading that goes beyond mere robustness. Nominally low-quality text widens distributional coverage: rare formats, noisy web text, and off-topic material act as implicit regularization, forcing representations that do not overfit to a curated subset of the web. Under data scarcity this matters doubly, because every discarded document is signal you cannot replace — the one resource the regime lacks is data, and filtering is the one operation whose entire function is to destroy data. In the compute-rich/data-poor corner of the scaling surface, the exchange rate flips: compute is cheap, data is expensive, so buying robustness and coverage with "wasted" tokens is rational, and keeping everything strictly dominates throwing anything away. ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:56]

### 4. Scope, evidence status, and how far to trust it

The evidentiary base behind the claim deserves scrutiny before any pipeline is re-architected around it. The abstract references scaling studies but discloses neither the model-size range, the filtering methods compared, nor the ablations separating "no filter wins" from "this particular filter was miscalibrated" — the cited conclusion stands or falls with full-paper details not present in the source. Provenance supports but does not settle credibility: submission on 19 May 2026 by Mohri, Duchi, and Hashimoto places it in credible hands, the subjects (cs.LG, cs.AI) match the topic, and it carries a v1 stamp of 458 KB, meaning it is a preprint with no peer-review record in the source. ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:47] ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:51] ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:58] ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md:71] The actionable posture is regime-check first (compute-rich + data-scarce?), trial-second: run a filtered-vs-unfiltered ablation at small scale and let the trend, not the headline, decide whether the result transfers to a given training setup.

## 实践启示

1. **按算力与数据比例决策过滤策略**：先判断自己处于"高计算-数据稀缺"还是"数据丰富-计算受限"区间；前者考虑放宽甚至移除过滤，后者保留必要的质量筛选。
2. **保留更多长尾与"低质量"数据**：在大规模预训练中，不再默认低质量数据是负担，可将其视为额外的分布覆盖与正则化来源。
3. **用 scaling studies 代替直觉决策**：在调整过滤 pipeline 前，先做小规模、变算力的对比实验，观察"过滤与否"随规模增长的趋势，用数据而非信念指导决策。
4. **重新审视数据工程中的高成本环节**：去重、质量打分、启发式过滤等环节既消耗算力又可能破坏泛化能力，值得逐项验证其真实收益。
5. **关注全文与后续同行评审**：当前仅有 abstract，完整实验设置、数据规模与消融细节需阅读 PDF 确认；重大 pipeline 变更应等待更充分的证据。

## 相关实体

- [[entities/agent-executor-googles-distributed-agent-runtime-da1bb4]]
- [[entities/architecture-data-foundations-for-ai-powered-search]]
- [[entities/running-an-ai-native-engineering-org]]
- [[entities/minimax-agent-team-mavis-owner-worker-verifier]]
- [[entities/打造可靠的-ai-编程环境claude-code-hooks-完整开发者指南-v2]]

→ [[raw/articles/a-bitter-lesson-for-data-filtering-e8807d|原文存档]] ^[raw/articles/a-bitter-lesson-for-data-filtering-e8807d.md]
