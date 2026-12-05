---
title: "Latest open artifacts (#21): Open model bonanza! Gemma 4, DeepSeek V4, Kimi K2.6, MiMo 2.5, GLM-5.1 & others. On CAISI's V4 assessment."
description: "CAISI V4 IRT基准评估方法论批判：harness选择如何扭曲能力对比，开放模型与闭源模型差距的真实面貌。"
created: 2026-06-07
updated: 2026-12-04
type: entity
tags: [open-model, benchmarking, ai-research, caisi, irt]
source: [[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek]]
sources: [raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek]
confidence: 0.85
review_value: 8
review_confidence: 9
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Latest open artifacts (#21): Open model bonanza! Gemma 4, DeepSeek V4, Kimi K2.6, MiMo 2.5, GLM-5.1 & others. On CAISI's V4 assessment.

> 原文存档：[[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek|原文存档]]

> **Core insight**: CAISI V4 评估使用 IRT（Item Response Theory）方法论对开放模型进行 Elo 评分，但其结果受限于三个 benchmark 的异常值（CTF-Archive-Diamond、PortBench、ARC-AGI-2），且评估 harness（bash+for-loop）与模型实际训练环境（Claude Code/OpenCode）严重不匹配，导致能力对比系统性失真。Interconnects 两位作者对此持不同观点——Florian 认为开放前沿模型与闭源替代品的真实性能差距更小，Nathan 认为差距更大但基准测试同样不完美。

## CAISI V4 IRT 评估的方法论缺陷

CAISI（Center for AI Standards and Innovation）使用 Item Response Theory 在 9 个不同 benchmark 上计算 Elo 分数，以评估 DeepSeek V4 等开放模型与美国前沿模型的差距。表面上这种 IRT 方法允许跨不同 benchmark 集进行比较，但实际结果显示 DeepSeek V4 在 CTF-Archive-Diamond、PortBench（CAISI 私有 benchmark）和 ARC-AGI-2 上得分异常低——其中 CTF-Archive-Diamond 仅运行了部分 benchmark 并通过 IRT 外推，PortBench 是闭源评估，ARC-AGI-2 的评分方法与公开 leaderboard 不同。这些 benchmark 特定的异常值对总体 Elo 产生了巨大影响，放大了能力差距的感知幅度。^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

当使用 Epoch AI 的 ECI（Epoch Capability Index）时——同样基于 IRT 和多 benchmark 集合——开放模型与闭源模型的差距缩小至 R1 以来的 3-7 个月，而非 CAISI 报告所显示的更大幅度。两种指标体系给出不同结论的事实本身，就揭示了单一基准数字掩盖了开放-闭源动态中的关键细微差别。^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

## Harness 选择扭曲能力评估

真正的问题在于标准化评估 setup 与模型实际训练/使用环境之间的系统性错配。编码任务使用 bash 和固定 token 预算的 for-loop 进行评估，而非使用 Claude Code 或 OpenCode 这类模型实际训练时使用的 harness。CAISI 和 ECI 都使用标准化（且过于简单）的 setup 来比较模型能力——ProgBench 基于此方法论声称将应用移植到另一种语言"目前不可能"，而实际上 Bun 已从 Zig 移植到 Rust，涉及 100 万行代码修改。^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

这意味着前沿模型对比需要使用偏好的 harness 以及模型特定的 prompting，而不仅仅是标准化测试环境。评估框架的选择本身就是一种选择偏见，会系统性地低估在真实使用环境中训练的模型的真实能力。^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

## 开放模型生态的关键进展

本月 DeepSeek、 Xiaomi、Moonshot、Poolside 等所有开放前沿实验室均发布了新模型。Gemma 4 系列（包括 4B、9B、31B dense 模型和 26B-A4B MoE）最重要的是转向 Apache 2.0 许可证，消除了自定义许可证的法律不确定性。MiMo-2.5-Pro（Apache 2.0）在基准测试和真实使用中都与其他旗舰模型并驾齐驱。Kimi K2.6 专注于长时程任务性能，展现了开放模型能够在数小时内完成复杂任务的能力。DeepSeek-V4-Flash（284B-13B）实际表现优于 Pro（1.6T-A49B MoE），Flash 才是真正值得关注的模型。^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

## 关键数据/实践启示

- **IRT 方法论局限**：CAISI V4 的 Elo 差异主要由三个 benchmark 异常值驱动，跨 benchmark IRT 外推的有效性存疑^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]
- **Harness 失配**：bash+for-loop 评估 ≠ Claude Code/OpenCode 训练环境，能力评估存在系统性低估^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]
- **ECI vs CAISI**：Epoch AI 的 ECI 显示开放-闭源差距为 3-7 个月，显著小于 CAISI 报告^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]
- **Apache 2.0 转向**：Gemma 4 放弃自定义许可证是开放模型生态的重要里程碑^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]
- **DeepSeek-V4-Flash 优于 Pro**：1.6T MoE 模型反而不如 284B Flash，反映出规模与能力的非线性关系^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]

## 深度分析

### 1. 三个 benchmark 异常值如何主导 CAISI 的 Elo 差距
CAISI 的 V4 评估在 9 个 benchmark 上以 IRT 计算 Elo，而 DeepSeek V4 的总分实际被三个异常项拉低：CTF-Archive-Diamond 仅以子集运行、再用 IRT 外推；PortBench 是 CAISI 私有评测；ARC-AGI-2 的评分方法与公开 leaderboard 不同。原文明确指出，这些 benchmark 层面的差异对总体 Elo 影响巨大，会放大能力差距的感知幅度^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:16-20]。最有力的对照是 Epoch AI 的 ECI：同样基于 IRT 与多 benchmark 集合，开放-闭源差距自 R1 以来大致稳定在 3-7 个月^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:22-24]。同一批模型、同一类方法论，两个体系的读数相差悬殊，说明"差距多大"在很大程度上是 benchmark 选择与外推方式的函数，而非稳定的物理量。

### 2. Harness 失配：bash+for-loop 与训练环境的系统性错配
CAISI 与 ECI 共享一个更深的缺陷：用过度标准化的 setup 比较能力。编码任务只提供 bash 加固定 token 预算的 for-loop，而模型实际是在 Claude Code、OpenCode 这类 harness 中训练的^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:26-28]。失配的证据是评测结论与工程现实的对撞：ProgBench 据此断言"把应用移植到另一种语言目前不可能"，而 Bun 已完成 Zig→Rust 移植，涉及约 100 万行代码修改。原文据此主张，开放与闭源模型的前沿对比必须使用各模型偏好的 harness 与 model-specific prompting——评估框架的选择本身就是选择偏见，会系统性低估在真实使用环境中训练的模型。这与 [[concepts/evaluation-harness-design]] 的立场一致：harness 不是中立的测量仪器，而是能力引出的组成部分。

### 3. 发布密度与 Apache 2.0 拐点：开放生态的结构变化
本期所有开放前沿实验室（DeepSeek、Xiaomi、Moonshot、Poolside 等）同期发布新模型，密度本身就是生态成熟的信号。其中结构意义最大的是许可证拐点：MiMo-V2.5-Pro 以 Apache 2.0 发布，在基准与真实使用中与 Kimi K2.6、GLM-5.1 并驾齐驱；Gemma 4 同样转向 Apache 2.0，一次性移除了自定义许可证的解释不确定性与法律挑战，并给出 4B/9B/31B dense 与 26B-A4B MoE 的完整尺寸谱系^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:36-40]。当头部实验室不再以自定义条款设防，开放模型的采纳摩擦显著下降——这与 [[entities/gemma-4-open-model-adoption-framework-interconnects]] 的采纳框架分析互为印证。

### 4. Flash 与 Pro 的分化：规模不是能力的代理指标
DeepSeek V4 系列内部出现罕见的分化：Pro 是 1.6T-A49B MoE，Flash 仅 284B-13B，但按多方使用经验，Flash 才是真正的主角——性能相对更强，Pro 则相对自身规模明显欠交付；技术报告将长上下文"更好且更便宜"归因于架构调整而非参数堆叠^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:48-48]。对选型的直接含义是：参数规模不能当作能力的代理指标，命名（Pro/Flash）与实际定位可能倒置；[[entities/deepseek-v4]] 与 [[entities/wetesteddeepseekv4proandflashagainstclau]] 的实测对照比规格表更有信息量。

### 5. 长时程战场与仍未裁决的差距读数
Kimi K2.6 与 GLM-5.1 把更新重点同时押在长时程（long-horizon）任务上：前者展示开放模型能连续运行数小时完成任务或优化性能，后者明确以长时程为迭代焦点；在各方竞相构建 autoresearch 类系统的背景下，这正是最贴近真实生产形态的维度^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md:42-63]。与此同时，原文两位作者对同一份 CAISI 数据仍持相反读解——Florian 认为开放前沿模型在真实性能上更接近闭源，Nathan 认为 benchmark 虽不完美但闭源领先更多。专业读者面对同一证据方向相左，说明任何单一读数都不足以裁决开放-闭源差距；结论应表述为区间与条件，而非点估计。这一不确定性正是 [[entities/reading-todays-open-closed-performance-gap]] 与 [[entities/how-open-model-ecosystems-compound]] 持续追踪的主题。

## 实践启示

### 1. 模型选型：关注 IRT 校准后的得分而非原始准确率
IRT 校准后的得分更能反映模型的真实能力，减少了"简单题目答对=能力强"的偏差^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]。

### 2. 追踪 Interconnects Latest Open Artifacts 系列
这是跟踪开源模型前沿的最佳信源之一，每期包含新模型发布、RAM 追踪和评估方法论更新^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]。

### 3. Gemma 4 适合"易部署"场景
如果部署环境受限（边缘设备、成本敏感），Gemma 4 的尺寸/质量比可能是最佳选择^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]。

### 4. 评估框架：引入 IRT 或类似校准方法
如果你的团队在比较多个模型，使用 IRT 校准可以减少题目难度偏差，得到更公平的比较^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]。

### 5. 关注"不可刷"评测的发展
主流 benchmark 的区分度在下降，关注 LiveCodeBench、SWE-bench 等动态更新的评测，它们更能反映模型的真实能力^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]。

## 相关实体
- [[entities/latest-open-artifacts-19-qwen-glm-minimax-interconnects]]
- [[entities/interconnects-latest-open-artifacts-20-new-orgs-new-types-of-models-with-nemotron-super-sarvam]]
- [[entities/reading-todays-open-closed-performance-gap]]
- [[entities/how-open-model-ecosystems-compound]]
- [[entities/wetesteddeepseekv4proandflashagainstclau.md]]

## 相关引用
^[raw/articles/latest-open-artifacts-21-open-model-bonanza-gemma-4-deepseek.md]