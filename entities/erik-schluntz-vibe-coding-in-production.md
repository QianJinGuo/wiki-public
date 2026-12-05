---

title: "Vibe Coding in Production — Erik Schluntz / Anthropic"
type: entity
tags: [anthropic, coding, production]
created: 2026-05-21
updated: 2026-12-04
review_value: 7
review_confidence: 7
sources: [raw/articles/erik-schluntz-vibe-coding-in-production]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Vibe Coding in Production — Erik Schluntz / Anthropic
> 作者：整理自 Anthropic 研究员 Erik Schluntz 演讲《Vibe Coding in Production》
> 原文：https://mp.weixin.qq.com/s/uajs9vOpVPqBzGFBw7zxtQ

- **Karpathy 定义**：完全沉浸在 vibe 中，彻底忘记代码的存在。不是"AI 帮你写代码"，是"忘记代码的存在"。
- **Schluntz 补充**：只要你还在逐行审查 AI 写的代码，你就没有在 vibe coding，你只是换了个更贵的 IDE。真正的 vibe coding 是：你跟 AI 说清楚要什么，它出结果，你只看结果对不对。代码长什么样你不关心。就像打车，你关心的是到没到目的地，不是司机怎么握方向盘。

## 深度分析

### 生产级 Vibe Coding 的成立条件：验证层，而不是模型能力

Vibe Coding 本质上是一种**工程师主体性迁移**：从"代码执行者"转变为"结果验证者"。Karpathy 的定义揭示了一个深刻的隐喻——当 AI 的代码质量超越人类审读者时，坚持逐行审查反而成为系统瓶颈，如同坚持手写汇编的程序员被时代淘汰。Schluntz 的补充把这个立场的代价说得更直白：只要你还在逐行审查 AI 写的代码，你就没有在 vibe coding，只是换了个更贵的 IDE。^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

Schluntz 给出的增长曲线是这条迁移路径的时间表：AI 独立完成编程任务的时长每 7 个月翻一倍，意味着当前能稳定执行 1 小时任务，14 个月后将能执行一整天。这个指数增长的含义不是"AI 越来越强"，而是"人类成为整个链条里最慢环节"的速度正在加快——当 AI 一次性交付一周工作量的代码时，逐行审查在数学上已不可行。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md] 他把这条曲线落到具体刻度：现在 1 小时，7 个月后半天，再 7 个月一整天，再往后一周。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md:17-24] 他援引编译器史作为先例：早年程序员写完 C 还要核对生成的汇编，编译器可靠之后，坚持读汇编的那批人被淘汰了——AI 写代码就是今天的编译器。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md:23-24]

不过编译器类比有一条关键边界：编译器是确定性的，可靠性一旦建立就复利积累；LLM 是概率性的，同一 prompt 可以产出不同实现，错误率随任务复杂度波动。因此"放心交付"不能靠积累信任实现，只能靠**每次都跑得动的验证层**兜底——这也解释了为什么 Schluntz 把自动化测试排在代码审查之上：测试是唯一能以常数成本应对概率性输出的验证手段。这条边界决定了 vibe coding 的适用域会随模型可靠性提升而扩大，但"验证层先行"的原则本身不会过时。

这条曲线把工程管理的约束条件从"模型能力"改写为"人类验证回路的成本"。**"找到你能验证的抽象层"** 因此成为全文最核心的方法论：验证层次从高到低依次是用户数据 > 产品体验 > 自动化测试 > 代码审查，越高层验证越接近最终价值，越能抵御实现细节的技术债务。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md] Schluntz 用公司管理层级做类比——CEO 看财务指标、CTO 看验收测试、产品经理直接体验产品，没有一个人在看代码；能用高层验证就不往下钻，不是放弃责任，是重新定义责任边界。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md:25-36] 这个类比的深层含义是：验证层的选择是一个**架构问题而非勤奋问题**。验证抽象层就是人与 agent 之间的接口契约——接口定义得越高、越可自动化，单次验证成本越低，可放心外包给 AI 的工作量半径就越大。这与 [[concepts/agent-harness-engineering-paradigm]] 的核心命题一致：生产力上限由 harness 与反馈回路决定，而不是由模型的原始能力决定；逐行审查作为最底层验证，恰恰是回路里最贵、最不可并行的一环。

打车比喻同样值得拆解：乘客放弃的是对驾驶过程的监督权，保留的是对路线与目的地的最终裁决权。映射到工程，被让渡的是实现过程的透明度，被保留的是需求定义权与验收权。这个交换之所以划算，前提是"到达目的地"这一结果可以被无歧义地观察——一旦结果本身难以观测（性能退化、隐性 bug、安全性回归），乘客式验证就会失效，人被迫重新下钻到代码层。这解释了为什么同一套打法在不同任务上收益差异巨大：验证层清晰的任务（带验收测试的功能）适合放手，验证层模糊的任务（性能调优、安全加固）仍然需要人深入实现细节。

### 干部分离：把代码库当作风险组合来治理

干部分离（Trunk-and-Branch）策略将代码库按风险分为"主干架构"和"叶子节点"——主干（核心逻辑、底层接口、被大量模块依赖）必须人工守住，叶子（末端功能、附加组件、不被任何模块依赖）可以全力交给 AI，有点技术债无所谓。^[raw/articles/erik-schluntz-vibe-coding-in-production.md] 这个分层模型解决了 Vibe Coding 的最大恐惧：不是全放（找死），也不是全收（浪费），而是按风险预算做组合配置。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md:37-43] 叶子节点在这里承担双重角色：既是 AI 的试验田，也是组织校准"AI 实际出错率"的测量仪器——放手的边界应随验证数据的积累动态外推，而非一次性划定。叶子节点"不被任何模块依赖"的约束保证了爆炸半径有界，这是放手策略在工程上成立的前提。

干部分离还隐含一套**技术债定价观**：债的真实成本不由代码行数决定，而由被依赖的广度决定。叶子节点的债是局部的、可重写的——当重写一个孤立模块的成本低于逐行审查它的成本时，"先放行再重写"是理性选择；主干架构的债则会顺着依赖关系向全库传播，一笔小债可能放大成系统性风险。这反过来解释了为什么主干必须有严格测试覆盖：测试是主干层的验证抽象层，是主干也能逐步放手的前提。Anthropic 的 22,000 行代码合并案例验证了这个策略的可行性：两周逐行审查压缩到一天，代价是坚守"开工前需求规划 + 叶子节点限定 + 核心逻辑人工审 + 可验证检查点"四条铁律。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md] 值得注意的是，这四条没有一条是"vibe"的：它们恰好构成一个完整的**审查回路协议**——事前对齐压缩返工率，范围围栏限制爆炸半径，核心人工审兜住不可逆风险，可验证检查点把信任载体从"读代码"转移到"跑测试"。这正是 [[concepts/harness-loop-architecture]] 描述的回路结构在代码评审场景的落地：审查从逐行阅读变成协议执行，审查成本从线性于代码量变成常数于协议步骤。

### 责任模型转变：规格质量取代代码质量成为杠杆点

责任模型从"工程师对代码质量负责"转变为"工程师对产品结果负责，AI 对代码实现负责"，这重新定义了工程师的核心能力：以前是写代码，现在是**说清楚要什么**。^[raw/articles/erik-schluntz-vibe-coding-in-production.md] 新模式隐含一个分工公理：实现的正确性由 AI 与测试保障，人的独特价值收敛到两件事——定义"对"的标准，以及给足达成"对"所需的上下文。

开工前 15-20 分钟的对齐动作（AI 探索项目结构→说出任务理解→共同定计划→整合成完整 prompt）本质上是将产品经理的需求澄清环节前置到工程执行之前，成功率"指数级提升"。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md] 从成本结构看，这是把错误纠正从最贵的回路（上线后返工）前移到最便宜的回路（开工前的对话）：一次需求理解的偏差，在旧模式里表现为数小时的调试与代码审查，在新模式里表现为多一轮对齐。对齐的产出——计划与上下文——本身可以沉淀复用，成为团队级的工程资产。第二步"让 AI 把它对任务的理解说出来"尤其精妙：这是把隐含假设显式化为可检查的陈述，相当于对规格本身做测试——规格错了在对话里改，代码错了在审查里改，前者的成本比后者低一个数量级。

Schluntz 特意强调"好 prompt 不是写得长，是上下文给得足"——这把"说清楚要什么"从修辞能力重新定义为 [[concepts/context-engineering]] 意义上的工程能力：让 AI 先探索项目结构、复述任务理解、共同定计划，本质是用对话换取对齐，再以完整上下文换取代价最高的返工。规格（spec）由此取代代码成为杠杆点，投入产出比最高的环节从实现移到了对齐。

### 组织级含义与技能迁移路径

文末"三件事"是一个可立即执行的采纳阶梯：先在低风险叶子模块上放手并验收结果、任务开始前先对齐、想清楚自己的验证层在哪里。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md:63-66] 这个排序暗含组织迁移的次序假设：**验证基础设施先于放手规模**——一个团队若没有快速判断"这事做对没做对"的机制，扩大 AI 委托只会放大未知错误；文章甚至断言，这件事比学 AI 工具本身更紧迫。

把 CEO/CTO/PM 的类比推到组织层面，能得到一个更强的推论：当验证上移到产品与测试层，工程管理就从"管理实现"收敛为"管理验证"——工程师的职业姿态趋近管理者，审阅指标与验收结果而非审阅实现。22,000 行案例里"一天审完"的真相是审查形态的改变：人工审查退居抽样与关键路径复核，主要工作量转移到检查点基础设施的搭建与维护上——可验证检查点因此应当被当作一等工程产物来投入，而非审查的附属品。技能迁移有三条具体路径：需求澄清与规格写作（原产品经理技能）、验收测试设计（原 CTO/QA 技能）、以及指标解读（原管理层技能），三者共同构成新工程师的能力组合。对招聘与绩效评估的连带影响是：代码产出量不再是可靠信号——当 AI 让代码产量膨胀，逐行产出指标会系统性失真，取而代之的应是规格质量、验收通过率与返工率。

同时需要保留一个边界条件：整套模型成立的前提是**验证回路本身保持廉价**。叶子节点优先、逐步外推的干部分离，正是防止验证回路失效的保险丝——当并行 agent 数量上升，协作界面本身会成为新瓶颈：更多对齐会议、更多结果验收、更多跨模块冲突仲裁。Schluntz 模型对此的隐含回答是：验证层的自动化程度决定并行度上限——用户数据与自动化测试可以随规模并行扩展，人工验收不能。当协作成本把瓶颈从"审代码"转移到"审协作"时，随时可以收紧边界回到已验证的抽象层。参见相关实体 [[entities/agent-时代的生产力悖论当协作本身成为最大的瓶颈]] 与 [[entities/engineering-roles-shift-managing-ai]] 持相反观点的讨论。

## 实践启示

1. **从一个叶子节点开始练习 Vibe Coding**：不要试图将整个项目交给 AI，先找一个不被其他模块依赖的末端功能模块，让 AI 实现，你只验证结果。关键是克服"必须审每一行"的心理惯性。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

2. **在每个任务开始前强制执行需求对齐**：让 AI 先探索项目背景、表达对任务的理解、共同制定计划，再给出完整上下文。这个 15-20 分钟的前置动作能指数级提升 AI 执行成功率。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

3. **明确你的验证层并建立快速反馈机制**：在动手之前，先问自己"我怎么快速判断这事做对没做对"——如果答案不清晰，这件事比学 AI 工具更紧迫。验证层决定了你能放手多少代码给 AI。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

4. **建立代码库的风险分层地图**：将现有代码库分为"主干架构"（核心逻辑、底层接口）和"叶子节点"（末端功能），对叶子节点全力拥抱 AI，对主干架构保持人工守护和严格测试覆盖。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

5. **接受责任模型转变，重新定义职业核心能力**：工程师的价值不再体现在"代码写得漂亮"，而体现在"能否说清楚要什么、能否在高层验证结果"。这是职业身份的重新定位，需要刻意练习新的能力组合。 ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

## 相关实体
- [[entities/anthropic-coding-agents-social-science-survey-2026]]
- [[entities/vibe-coding-agentic-engineering-convergence-simon-willison]]
- [[entities/从vibe-coding到agentic-engineering重构后台开发全流程]]
- [[entities/tencent-vibe-coding-to-agentic-engineering-backend]]
- [[entities/anthropic-官方生产级-agent-最佳实践12-个可复用的-mcp-设计模式-v2]]

→ [[raw/articles/erik-schluntz-vibe-coding-in-production|原文存档]] ^[raw/articles/erik-schluntz-vibe-coding-in-production.md]

> [!contradiction] 参见 [[entities/agent-时代的生产力悖论当协作本身成为最大的瓶颈|Agent 时代的生产力悖论]] 与 [[entities/engineering-roles-shift-managing-ai|工程角色转向管理 AI]] 持相反观点：本文主张 vibe coding 已可进入生产环境，而两文分别强调协作瓶颈与审查成本不可忽视。
