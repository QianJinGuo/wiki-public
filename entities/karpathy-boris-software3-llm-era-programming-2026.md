---

title: "Karpathy × Boris 访谈：Software 3.0 时代编程完整地图"
type: entity
tags: [claude, llm]
created: 2026-05-21
updated: 2026-11-30
review_value: 7
review_confidence: 7
sources: [raw/articles/karpathy-boris-software3-llm-era-programming-2026]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Karpathy × Boris 访谈：Software 3.0 时代编程完整地图

- URL: https://mp.weixin.qq.com/s/e1vrUYcGE6RToVkl_HcXZQ
- Author: 微信编译版，原型为 Boris (Claude Code创始人) + Karpathy (前Tesla AI) YouTube访谈
- Length: 3674 chars (微信版)
- SHA256: b7f08a9221689ae53f18651567d97f1e5110931bc8978d41d50159b7513e3810

## 相关实体
- [[entities/claude-code-harness-deep-understanding]]
- [[entities/claude-code-search-architecture-tencent-2026]]
- [[entities/ralph-loop-不够用长时间-agent-还缺这-3-件事]]
- [[entities/claude-code-harness-deep-dive-founder-park]]
- wetesteddeepseekv4proandflashagainstclau.md-against-claude

→ [[raw/articles/karpathy-boris-software3-llm-era-programming-2026|原文存档]]^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]

## 深度分析

### 一、范式跃迁：LLM 是新计算机，编程从"写代码"变为"决定往上下文里放什么"

Karpathy 的三层坐标：传统代码是 Software 1.0，神经网络权重是 Software 2.0，Prompting 是 Software 3.0——"你往上下文窗口里塞什么，就等于你在编程"。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:22-26] [[concepts/context-engineering]] 因此升格为一等学科：上下文的内容与结构就是这个时代的源代码。

最有说服力的注脚是 Menu Gen：Karpathy 用 vibe coding 搭出 OCR、图像生成、Vercel 部署的完整应用，随即被人用 Gemini + Nanobanana 在像素层面一步渲染超越——输入一张图、输出一张图，不需要任何传统应用逻辑，这个 App"理论上不该存在"。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:23-25] 范式切换不是让旧应用变慢，而是让几层抽象整体蒸发。对照 Boris 的证词——Claude Code 是"违背 PMF 的赌注"，为还不存在的模型提前建 harness，模型每次更新都在增长上兑现^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:19-20]——两条建设主线由此清晰：以 agent 为基座的运行时（[[concepts/agent-as-software-3-0-substrate]]）与为未来模型预建容器的前瞻工程（[[entities/claude-code-harness-deep-understanding]]）。

更深一层常被"编程更快了"掩盖：广义信息处理正在可自动化——把一批文档丢进模型，就能重新编译出全新的知识结构。OpenClaw 的安装即为例证：载体从 shell 脚本变成一段文字，Agent 自己读环境、循环里 debug 自装完成，核心问题变成"该给 agent 哪一段文字"。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:27-29]

### 二、Agent 时代的工作流：人退到调度与 spec，执行整体下沉

Boris 的证词很直接：他只关心循环怎么跑、agent 间依赖怎么自动解决、CI 怎么自维护，"执行全部交出去了"。Karpathy 补上另一半职责——specification 与 plan：关键不是现成的 plan mode，而是和 agent 共同设计极细的 spec——人定大框架和约束，agent 填空。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:37-38] 这与 [[concepts/specification-driven-agent-development]] 同构：spec 精度取代代码技巧，成为质量的第一变量。

分工的边界由"能否验证"划定，而非"难不难"。"邮箱不是用户 ID"（Stripe 邮箱匹配登录邮箱分 credits）这类业务约束 agent 做不了；PyTorch 是 keepdims 还是 keepdim 这类 API 细节则彻底不需要人记。但底层原理的理解不能丢：tensor 的 storage/view、何时在无意义拷贝内存，得自己知道。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:39-41] 可执行、可自查的部分下沉给 agent，不可验证、涉业务语义的上浮给人——[[concepts/agentic-engineering-paradigm]] 所谓"约束上移"。

### 三、锯齿状智能与可验证性：能力边界的经济学解释

模型能力不均匀是结构而非缺陷：代码、数学等高度可验证领域几乎胜过所有人类，脱离则显得很蠢。两层成因：最先进的模型靠 RL 调出来，答案对就加分，而代码恰好最容易验证；实验室又按经济价值往训练分布里塞数据——GPT-3.5 到 GPT-4 棋力突增，更可能是预训练数据里加了大量棋谱。"模型不是动物，是幽灵"：没有内在动机，发火不会更努力、鼓励不会更有斗志，只是数据和奖励函数塑形的统计电路——理解这点，用起来才会准。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:31-34] 这与 [[concepts/verifier-paradox]] 印证：可验证性决定 RL 能攻到哪里，也就决定锯齿长成什么形状。

创业建议随之而来：写代码成本降 100 倍后，网络效应、规模经济、垄断资源依然有效；方向是别追大模型的逃逸速度，去造自己的 RL 环境——可验证性决定哪些领域先被攻破，垂直 RL 环境和数据集是尚未开发的杠杆。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:48-49] 构造出可验证闭环（[[concepts/rlvr-reinforcement-learning-verified-reasoning]]）的人，就把锯齿的刃口引向自己的领域。

### 四、教育与抽象层级：什么可以外包，什么不能

"人还剩什么"的答案汇聚为一句话——"你可以外包思考，但你不能外包理解"。组织层面已显形：Claude Code 团队里工程经理、产品经理、设计师、财务都在写代码——写代码不再需要专业程序员。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:45-47] 执行成本降一个量级后，稀缺资源从实现能力位移到判断能力。

教育端要重设筛选：算法题筛的是上一代能力；替代方案是让候选人做完整系统，再用十个 Codex/Claude 实例攻击，谁撑住谁是这个时代的工程师。印刷机类比：书成本降 100 倍后识字率从 10% 升到 70%，但作家仍存在——未来人人都会编程，工程师的核心能力从"写代码"变成"知道该让 AI 写什么、什么条件绝对不能省"。抽象层每上移一层都淘汰一类记忆型技能（keepdims），也放大定义问题、划定约束的判断力（邮箱≠用户 ID）——这正是"执行交给模型，方向留给人"的完整含义。^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md:52-57]

## 实践启示

**在产品开发流程中引入 AI 时，优先建立"AI 自主执行区"和"人类决策检查点"的分级授权机制。** Karpathy 的例子（邮箱≠用户ID的判断agent做不了） 表明：具体执行细节（PyTorch参数、Stripe代码）可以交出，但约束条件和业务规则必须由人定义。将这个原则系统化，形成可操作的 AI 权限矩阵。 ^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]

**重新设计技术面试，用"红队攻击"代替算法题。** Karpathy 提出的新面试范式——让候选人构建完整系统，然后用10个AI实例攻击它  ——直接测试候选人在 AI 时代的工程能力：不仅能构建系统，还能理解系统弱点并防御 AI 攻击。对于招聘团队，这是一个从现在就可以开始实践的方向。 ^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]

**对于 AI 产品团队：将 spec 设计能力作为核心竞争力来培养，而非写代码能力。** Boris 的角色变成调度，Karpathy 强调人负责 spec 和 plan 。未来的工程牛人不只是能写代码，而是能把模糊问题分解为精确的 AI 可执行规范。在团队中明确这个分工，并投资于 spec 能力的训练。 ^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]

**关注 AI 编程工具链中的"RL 环境"创业机会。** Karpathy 明确建议"别追大模型的逃逸速度，去造你自己的RL环境" 。可验证性是决定哪些领域被 AI 率先攻破的关键变量，而垂直领域的 RL 环境 + 数据集构建是尚未被充分开发的杠杆点。 ^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]

**对于软件架构决策：拥抱 vibe coding 进行原型探索，但对生产系统坚持人类所有权的原则。** Menu Gen 案例说明：AI 可以快速将创意转化为可运行原型 ，但生产系统的长期可维护性、错误恢复和业务逻辑清晰度仍需人类工程师负责。建立原型→生产的审查机制，明确哪些系统可以"裸奔"哪些必须有人类深度参与。 ^[raw/articles/karpathy-boris-software3-llm-era-programming-2026.md]
