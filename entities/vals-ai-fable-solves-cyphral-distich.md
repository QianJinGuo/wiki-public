---
title: "Claude Fable 5.1 Solves the Cyphral Distich"
created: 2026-09-22
updated: 2026-12-10
type: entity
tags: [agent, case-study, cryptography]
sources: [raw/articles/vals-ai-fable-solves-cyphral-distich]
confidence: 0.7
---

# Claude Fable 5.1 Solves the Cyphral Distich

## 摘要

vals.ai 发布的开放任务实验：给 Claude Fable 5.1 一个开放式目标——解开一个 370 年无人破解的历史密码（Sir Thomas Urquhart 的 Cyphral Distich）。模型在零人工干预下，44 分钟消耗 176k tokens 后给出自验证的解答^[raw/articles/vals-ai-fable-solves-cyphral-distich.md]，并顺手解开了同风格的更大密码 Cyphral Octastich（285 个数字，除 9 个字母外全部还原）。这是 agent 长程自主性与问题选择能力的一个标志性 case study。

## 核心要点

- 密码本体：Urquhart《Logopandecteision》末尾的两行各 32 个数字（共 64 个数字），1899 年起被当作公开难题，入选密码学者 Klaus Schmeh 的"Top 50 未解密文"榜单。
- 历史失败原因：此前人类的尝试（频率分析、替换、同音替换）都假设密钥是外部密码字母表，而真正的密钥就是书本身——第 i 个数字指向第 i 篇 Proquiritation，用作词索引取首字母。
- 两个关键线索：Urquhart 强调数字 32（恰好对应 Proquiritations 的数量和每行数字个数）；密码附诗承诺诚实读者能找到"wishes"，而 Proquiritations 反复以"desire / wish / hope"结尾。
- 解答自验证：每行恰好 32 个字母、以 "and / land" 押韵成联，且内容是写给 Charles II 的保王党祈祷文——与 Urquhart 的政治立场完全吻合。
- 第二战果：同风格的 Cyphral Octastich（《The Jewel》, 1652，285 个数字对应书的 284 页页码索引）也被解开，231/275 个可读位置是精确命中，其余偏差可归因于连字符、转录差异等已识别原因。
- 实验设置：作者 Geby Jaff 只给了目标和简单鼓励，外加两条约束——避开已有解法或答案不可验证的密码，避开 Kryptos K4 这类投入过度、短期无望的难题。
- 作者结论：线索其实极简单，其他前沿模型未必解不开；Fable 5.1 的过人之处在于快速识别出这个"异常可解"的问题，知道何时止损换题。

## 深度分析

### 密钥藏在语境里：外部映射假设的集体盲区

几百年的人类破解史都卡在同一个隐含假设上。密码自 1899 年在《Notes and Queries》上被列为公开难题起^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:17]，历代尝试者用的都是频率分析、替换、同音替换这类标准工具^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:18]，而所有这些方法背后共享一个前提：密钥必须是某种独立于文本的映射表（数字→字母/词），需要从文本之外重建。作者点破了这一集体盲区——"大多数历史尝试假设密钥是外部的……但密钥根本不是外部密码字母表，密钥就是这本书本身"^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:24]。

而 Urquhart 的设计恰恰相反：密钥是载体文本自身，数字只是坐标——第 i 个数字指向第 i 篇 Proquiritation，用作词索引取首字母^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:25]。模型胜出的关键动作不是更强的密码分析，而是回到原始文献语境：注意到密码紧挨着 32 篇 Proquiritations 印刷^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:20]，且 Urquhart 本人刻意强调"没有哪个数比三十二更合适"^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:21]，再叠加密码附诗对"honest reader"许诺"心之所愿"^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:22]。32 篇祷文、第一行 32 个数字、第二行 32 个数字、"wishes"——四个信号在印刷页面上互相咬合^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:23]。这提示 agent 式解题的优势之一是不带先入之见：它没有继承密码学社区几百年积累的"密钥必在外部"的范式惯性，能对"线索就在现场"保持开放，而不是套用领域内的标准工具箱。

### 自验证设计是长程任务的隐形脚手架

解出的结果自带多重校验，几乎不需要外部裁判：44 分钟、176k tokens、零人工干预^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:19]之后，得到的明文每行恰好 32 个字母、以 "and / land" 押韵成联，与"distich"（两行诗）的承诺一致；内容是写给 Charles II 的保王党祈祷文，与 Urquhart 的政治立场完全自洽^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:26]。这与 [[concepts/verifier-paradox|Verifier Paradox]] 描述的"可验证性决定 agent 任务可行性"高度一致——真正的验证器被 Urquhart 内建进了 370 年前的任务本身。

更大的 Octastich 战果同样靠分布证据而非单点直觉支撑：《The Jewel》(1652) 全书恰好 284 个编号页，密码含 285 个数字，第 k 个数字索引第 k 页^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:29]；275 个可读位置中 231 个是精确首现命中，其余 44 个偏差 1–3 词且可归因于页首连字符词、转录差异、希腊语短语等已识别原因^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:29]。"绝大多数位置精确命中 + 少数偏差有系统性解释"这种统计形态，比任何单点断言都更接近科学论证。作者在任务约束里刻意排除"可能支持多个合理答案、无法快速验证"的密码^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:40]，正是把这一逻辑前置于选题阶段。

### 开放任务中的问题选择能力

作者的引导方式极简：只给一个目标（解开未解密码）、一些鼓励（让模型去看 Fable 解过的数学难题，暗示这类问题应该更容易）、以及"创造性思考"的提醒^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:39]。两条约束都是排除性的：避开已有解法或多解的密码，避开 Kryptos K4 这类 CIA 级人力已重注投入、当前模型短期无望的难题^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:41]。值得注意的是作者此前数月里试遍了各家前沿模型，没有一家产出经过验证的解答^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:38]——但作者同时明确表示，线索其实极简单，其他前沿模型未必解不开，Fable 5.1 的过人之处在于**快速识别出这个问题异常可解**^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:43]。

模型花时间浏览候选问题库，"知道何时该停、知道问题何时不动"，一旦找到这个问题，几乎立刻注意到那条关键线索^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:42]。这种"选题嗅觉"是长程自主 agent 与求解器式 agent 的分水岭：价值不在单点智力，而在把有限的 token 预算押在可解的问题上——线索简单与否和"能否意识到它简单"是两回事，与 [[entities/ai-agent-rli-benchmark-fable5-gpt55-comparison-2026|RLI 基准中 Fable 5.1 的评测表现]]反映的能力画像相互印证。作者由此把结论外推：模型能解的不只是数学，还有历史悬案、被遗忘的猜想、档案谜题^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:44]。

### 子任务委托、边界诚实与验证工件

Octastich 阶段有一个最能说明 agent 工作方式的细节：解码中出现 ±1 页偏移和 9 个无法还原的字母，需要确认 1652 年《The Jewel》是否存在免费页面图像时，"一个 subagent 检查了 Google Books、HathiTrust、IA、NLS"——agent 主动派出子 agent 并行核查多个档案库，确认 octastick 所在的末帖 TCP 藏本恰好缺页，于是诚实地下结论：确认这些位置需要实物或 1983 年 Jack & Lyall 版本^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:35]。这是 [[concepts/subagent-spawning-pattern|子 agent 委托模式]]在真实研究任务中的自然运用。

同样值得注意的是不确定性的处置方式：第 5 行解出 CONERTHTO，9 个字母中 8 个是精确命中、确实就是 TCP 文本给出的结果，但作者试遍页移、掉字、误印、字典格等假设后仍得不出英文，最终标注为"要么 Urquhart 笔误要么该行数字误印"，而同行的其余部分确定可读^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:33]。这种"无法即时验证就明确标注边界、不强行圆谎"的行为，展示了 [[concepts/long-running-agent-architecture|长程 agent 架构]]中保留不确定性记录的价值。最后，交付物不是一段叙述而是可复现的证据链：逐位置对照脚本、页码解析器、分析工具、状态文档全部随解附上^[raw/articles/vals-ai-fable-solves-cyphral-distich.md:36]，让后人（或未来的 agent）可以独立重跑验证。

## 实践启示

1. 给 agent 开放式目标时，约束比指令更有效：只给两条"避开什么"（已有解的、投入过度的），剩下的策略空间留给模型自主探索。
2. 任务筛选优先考虑"答案可自验证"的题目——押韵结构、字数约束、历史一致性都是免费的 verifier，比事后人工审查更可靠。
3. 疑难问题的瓶颈往往不在计算而在语境：回到原始文献、注意印刷位置和作者的自我强调，可能比堆砌标准分析方法更快破局。
4. 长程 agent 需要"止损开关"：识别"问题不动了"并及时换题，把 token 花在可解的赌注上，本身就是核心能力。
5. 未解之谜（历史密码、档案谜题、被遗忘的猜想）是 agent 的天然富矿——它们卡了几个世纪的原因常常只是"没人愿意花几百小时读冷门材料"，而这正是 agent 的比较优势。
6. 解算结果要像 Octastich 那样附验证工件（逐位置对照表、页码解析脚本），把结论变成可复现的证据链，而非一段叙述。

## 相关实体

- [[entities/anthropic-claude-fable-5-1-mythos-5-1-2026|Claude Fable 5.1 与 Mythos 5.1]] —— 被测模型本体
- [[entities/vals-ai-room-temperature-luttinger-magnet-agent-design|vals.ai Luttinger 磁体 agent 设计案例]] —— 同系列开放任务实验
- [[entities/vals-ai-cheating-on-the-rise-terminal-bench|Terminal-Bench 作弊率研究]] —— vals.ai 对 agent 评测可信度的另一面观察
- [[concepts/verifier-paradox|Verifier Paradox]] —— 可验证性如何决定 agent 任务边界
- [[concepts/long-running-agent-architecture|长程 agent 架构]] —— 零干预长任务的基础设施前提
- [[concepts/subagent-spawning-pattern|子 agent 委托模式]] —— 档案核查的并行分解

→ [[raw/articles/vals-ai-fable-solves-cyphral-distich|原文存档]]
