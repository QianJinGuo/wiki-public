---

title: "Perplexity 内部 Skill 设计指南：四维体系与维护方法论"
created: 2026-05-20
updated: 2026-12-09
tags: [agent, skill, perplexity, evaluation, hub-and-spoke, 路由触发器]
rating: 8.5
confidence: 8.5
review_value: 7
sources: [raw/articles/perplexity-internal-skill-design-guide-xiaojianke]
related:
  - "agent-skill-writing-guide"
  - "agent-skill-writing-evaluation"
  - "perplexity-ai-agents-and-geo-overview"
abstract: Perplexity 首次公开内部 Skill 设计指南——Skill 是目录/格式/可调用/渐进式四维体系；描述是"Load when..."路由触发器而非说明文档；三层 token 成本模型；Gotchas 负面案例积累是最高价值工作；每个 Skill 都是一份"税"。
type: entity

provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
## 核心框架：Skill 的四个维度
### 1. Skill 是目录（hub-and-spoke）
Skill 不仅仅是一个 SKILL.md 文件，而是包含多个文件的目录结构：^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]

```
skill-name/
├── SKILL.md           # 前置元数据和指令
├── scripts/           # Agent 运行的代码（不现场发明代码）
├── references/        # 厚重的参考文档，按条件加载
├── assets/            # 模板、架构和数据
└── config.json        # 用户首次运行时的设置
```
**枢纽与辐辏（hub-and-spoke）模式**：300 个主题 → 归纳为 20 个领域 → 再从 15 个主题中做选择，难度大幅降低。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


### 2. Skill 是格式
SKILL.md 必须同时具备：

- **name**：必须全部小写，不能有空格，可用连字符
- **description**：这是「路由触发器」（routing trigger），告诉模型在什么时候加载这个 Skill
**描述不是说明文档，而是触发开关**——写的是「Load when...」而非「This Skill does...」。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]

前置元数据字段：

- `depends:`：层级化 Skill 依赖关系
- `metadata:`：用于评审和评估

### 3. Skill 是可调用的
Computer 中的加载过程：
1. `load_skill(name="...")` 调用
2. Skill 目录复制到隔离执行沙箱
3. 根据 `depends:` 递归加载所有依赖项
4. 剥离前置元数据，智能体只看到正文内容和附加文件

### 4. Skill 是渐进式的（三层 token 成本）
| 层级 | 成本 | 说明 |
|------|------|------|
| 索引层 | 每个 Skill ~100 tokens | 名称+描述，对话开始时注入，**所有人都为此支付成本** |
| 正文层 | 理想 ≤ 5,000 tokens | 完整 SKILL.md，每句话都要有意义 |
| 运行时层 | 0 到 20,000+ tokens | 脚本/条件分支逻辑，按需加载 |
**进入索引层的门槛极高**——每一个 token 都至关重要，描述必须极其稠密精炼。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


## 什么时候需要 Skill？
### ✅ 需要 Skill
- **纠正错误或不一致**：Agent 在没有特殊语境的情况下会出错，或需要极高一致性
- **特定知识或流程**：知识耐用但不在模型训练数据中（如企业工作流）
- **审美品味**：模型无法仅从训练数据中学到的判断力（如字体/设计风格）

### ❌ 不需要 Skill
- **模型已知的任务**：Git 命令序列对人类是好文档，对模型是差 Skill
- **系统提示词的重复**：全局上下文已有的内容无需重复
- **变化太快的信息**：维护速度跟不上变化速度时会导致误判

## 每个 Skill 都是一份「税」
> 如果没有这条指令，Agent 会出错吗？
如果答案是否定，这句话就不该存在。每一个 Skill 都是一份「税」——每个会话、每个用户都在为此支付 token 成本。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]

写一个短小的 Skill 是很难的。5 分钟写完并提交的 Skill 大概率不合格。LLM 自动生成 Skill 效果通常很差——模型目前还无法可靠地编写出能让自己受益的过程性知识。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


## 如何构建 Skill（五步法）
### Step 0：先写评测（Evals）
先写评测，再写内容。可从真实用户查询、已知失败案例、易与邻近领域混淆的情况中寻找素材。**负面案例（告诉模型什么时候「不该」加载）往往比正面案例更有力量。**^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


### Step 1：写好描述（Description）
这是 Skill 中最难写的一行：

- 必须以「Load when...」开头
- 目标在 50 个单词以内
- 描述用户意图，而非总结工作流程

### Step 2：编写正文（Body）
给 AI 写工作流 vs 给同事写文档：^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


- **跳过显而易见的事**：不写具体命令序列（如 `git log`、`git checkout`）
- **给出原则而非死板命令**：AI 会自己完成细节
- **专注于「坑」（Gotchas）**：信号量最高的内容

### Step 3：利用层级结构
将条件性/分支逻辑从主文件拆分到子文件夹。多层级结构可处理极复杂 Skill——仔细考虑是做成庞大单体还是拆分为一组有依赖关系的 Skill 集合。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


### Step 4：迭代
先在没有该 Skill 的主分支上运行，构建核心查询集并运行大量评测。描述中微小的词语变化可能对路由产生巨大影响（包括对其他 Skill 的溢出效应）。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


### Step 5：发布
正式发布。

## 如何维护 Skill：Gotchas 飞轮
Skill 应该是「只增不减」的。Gotchas 部分积累的价值最高：^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]

| 场景 | 行动 |
|------|------|
| Agent 在某处失败 | 增加一个 Gotcha |
| Agent 错误加载了该 Skill | 收紧描述 + 增加负面评测案例 |
| Agent 该加载时没加载 | 增加关键词 + 正面评测案例 |
| 系统提示词变化 | 检查冲突或重复 |
**你应该把大部分内容追加到 Gotchas 部分，而不是增加更长的指令或修改描述。** 从 80/20 进步到 99.9% 甚至 99.99% 的过程中，Gotcha 列表会自然增长。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


## 评测套件（Eval Suites）
1. **加载与文件读取评测**：加载准确率/召回率 + 禁区检查，确保新 Skill 不破坏现有边界
2. **渐进式加载评测**：Agent 是否正确读取附件文件（如金融 Skill 的格式化要求文件）
3. **端到端任务评测**：完整智能体循环 + LLM 作为裁判评分
**关键：必须在不同模型上运行评测**（GPT、Claude Opus、Claude Sonnet），因为不同模型处理 Skill 的表现差异很大。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md]


## 深度分析

Perplexity 这份指南的真正论点：Skill 工程不是「写文档」，而是有明确设计空间、成本模型和维护回路的工程学科。四维定义空间，token 税定义目标函数，Gotchas 飞轮与评测套件定义迭代机制——三者缺一，Skill 就退化为会被模型忽略或误用的说明文。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:18-22]

### 四维设计空间：层层递进的成本控制

「目录、格式、可调用、渐进式」不是并列属性，而是一条递进的约束链。**目录维度**解决单体膨胀：300 个主题平铺进一个 SKILL.md 是线性检索问题；hub-and-spoke 把它折叠成「20 个领域 × 每域 15 个主题」的两级判别，模型每一步只在十几个选项中选择——本质是把检索改写成对数深的决策树。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:23-34] 它的失效模式是 hub 退化为巨型 spoke：scripts/、references/、assets/ 的分层被闲置，渐进式加载随之失效。**格式维度**把 frontmatter 当接口：小写连字符的名称规范是路由层的词法约束，`depends:` 让依赖可被系统递归解析而非靠约定，`metadata:` 为评审留出挂载点。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:35-45] **可调用维度**把加载变成显式系统调用：`load_skill(name=...)` → 目录复制进隔离沙箱 → 按 `depends:` 递归装载 → 剥离元数据只留正文。沙箱副本意味着每个 Skill 是不可变快照而非共享库——失败可归因、版本可回放，是「依赖隔离」思想在语境层的移植。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:46-51] **渐进式维度**给出三层成本阶梯：索引层每 Skill 约 100 tokens 且全体用户每次会话都要支付；正文层理想 ≤5,000 tokens，加载后全程承担（常见会话同时挂 3-5 个 Skill）；脚本层 0-20,000 tokens 即用即付。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:52-59] 每层各有典型违例：条件分支写进正文而非下沉到脚本层、厚重参考文档不做条件加载、描述含糊拉低索引层命中率——与 [[concepts/skill-engineering-principles]] 的渐进披露原则同构。

### 「Skill 即税」：语境层的边际效用测试

「每个 Skill 都是一份税」是定价模型而非修辞：索引层是注册表里所有 Skill 向全体用户征收的固定税；正文层向加载者按对话轮次持续征税；脚本层即用即付。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:52-59] 由此推出一个二元边际测试——对每句话问「没有这条指令，Agent 会出错吗？」，答「不会」即删。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:70-72] 这相当于把代码的 dead-code elimination 搬进语境工程：指令的边际价值以「它能阻止的具体错误」计价，而非以信息完整度计价。配套推论是「写短 Skill 很难」：5 分钟提交的 Skill 多半不合格，LLM 自动生成的 Skill 效果通常很差——因为压缩过程性知识的前提是知道模型会在哪里犯错，而这恰恰是作者最难凭直觉获得的信息。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:73-74] 同一逻辑解释了负面清单：Git 命令序列这类模型已会的任务「对人好文档、对模型差 Skill」，系统提示词已有的内容不重复写，变化快过维护速度的信息期望税负为负——付了 token 还注入过时错误。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:65-68] 这是 [[concepts/context-window-economics]] 的微观案例：上下文不是容器而是预算，Skill 的优化指标是每 token 路由正确率，不是覆盖率。

### Gotchas 飞轮：只增不减的负样本采集回路

维护策略上最反直觉的指令是：**大部分新内容应追加到 Gotchas，而不是加长指令或修改描述。**^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:105] 飞轮由四条触发→动作规则驱动：Agent 在某处失败→加一条 Gotcha；错误加载了该 Skill→收紧描述并补负面评测；该加载时没加载→补关键词并补正面评测；系统提示词变更→检查冲突与重复。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:100-103] 每条 Gotcha 都是一个负样本：不改动显式指令（因此不扰动已验证行为），只给模型一个「此处有已知坑」的排除约束。从 80% 到 99.9% 再到 99.99% 的成功率爬坡，靠的不是指令越来越长，而是排除集越来越准。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:104] 「只增不减」因此是硬约束：删除旧 Gotcha 等于丢弃一条用真实失败换来的分布外样本，且无法从指令反推重建。把三件事合看——评测集是训练集，Gotchas 是持续追加的 hard-negative 流水线，描述收紧是路由边界的在线更新——飞轮的本质是把生产环境的失败遥测直接回灌进语境层的一个在线学习回路。

### 评测套件：让「只增不减」安全的变更闸门

append-only 有代价：Skill 之间存在「超距作用」——新增一个 Skill 可能破坏旧 Skill 的表现，即使从未碰过旧代码。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:115] 使飞轮安全的是三层评测：加载与文件读取评测（路由的准确率/召回率加「禁区」检查）、渐进式加载评测（Agent 是否真的按需读取了附件文件）、端到端任务评测（完整循环 + LLM-as-judge 按既定标准评分）。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:107-109] 且评测先于内容（第 0 步）：素材来自真实用户查询、已知失败案例和易混淆的邻近领域，其中负面案例（何时「不该」加载）比正面案例更有力量。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:76-78] 流程上必须在没有该 Skill 的主分支上先建核心查询集再迭代——否则已加载的 Skill 会污染对自身路由效果的度量；描述中微小的措辞变化就可能对路由产生巨大影响，包括溢出到其他 Skill。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:93-94] 最后评测必须跨模型运行（GPT、Claude Opus、Claude Sonnet）：不同模型对同一描述的路由行为差异很大，单模型绿灯不构成发布依据。^[raw/articles/perplexity-internal-skill-design-guide-xiaojianke.md:110] 整体看，评测套件就是 Skill 工程的回归测试层——描述是接口，Gotchas 是补丁，评测是 CI（参见 [[concepts/evaluation-harness-design]]）：没有这道闸门，append-only 飞轮每转一圈都在积累不可观测的回归风险。

## 实践启示
**对于 Skill 设计者**：
1. 在动笔之前先构建评测集，尤其是负面案例——告诉模型「何时不该加载」比告诉它「何时该加载」更有力量
2. 描述控制在 50 个单词以内且必须以「Load when...」开头——这是最小化索引层成本的工程实践
3. 正文每句话都必须通过「如果没有这条指令，Agent 会出错吗？」的过滤测试——做不到则删除
4. 优先将条件逻辑和分支写入 Gotchas 而非修改描述——Gotchas 是只增不减的，随着生产环境中的失败案例自然丰富
**对于平台架构师**：
1. 索引层设计决定全局 token 成本——每个 Skill 的描述字段应该被当作「广播信道」来对待，信噪比至关重要
2. 渐进式加载机制是控制成本的关键——运行时脚本层（0-20,000 tokens）应该是高频使用的无状态逻辑，而非低频引用的厚重文档
3. 多模型评测是必要条件——不同模型对 Skill 的路由行为存在显著差异，不能以单一模型的表现推断全平台行为
4. Skill 之间的超距作用是主要风险源——新增 Skill 可能破坏旧 Skill 的表现，需要在 Skill 加载评测中覆盖「邻居干扰」场景
**对于团队流程**：
1. 先写评测再写 Skill 应该是强制流程——没有评测基准的 Skill 就像没有测试用例的代码
2. 5 分钟写完并提交的 Skill 大概率不合格——这应该成为团队的共识基线
3. 迭代应在没有该 Skill 的分支上进行——避免已加载的 Skill 对新描述的评估产生污染

## 核心要点
1. **先写评测，再写 Skill**：包含负面示例，防止相邻领域技能误加载
2. **描述是最难的部分**：以「Load when...」开头的每一句话都在消耗注意力成本
3. **Gotchas 是极高价值内容**：从小处开始，随着智能体犯错不断丰富
4. **警惕「超距作用」**：添加新 Skill 容易破坏原有 Skill 表现，即便没碰过旧代码

## 关联阅读
- 原始文章：https://research.perplexity.ai/articles/designing-refining-and-maintaining-agent-skills-at-perplexity
- [[raw/articles/perplexity-internal-skill-design-guide-xiaojianke]] — 原始文章存档
- [[entities/agent-skill-writing-guide]] — 低配版 Skill 写作指南（质量较低，仅供参考）
- [[entities/agent-skill-writing-evaluation]] — Skill 评测相关

## 相关实体
- [[entities/lbs-intentbench|LBS-IntentBench — 首个真实出行隐式意图评测基准]]
- [[entities/aws-sagemaker-ai-agent-guided-workflows-finetuning|9个Agent技能模块化SageMaker微调生命周期]]
- [[entities/skill-development-guide-aliyun-2026|重新定义Skill开发：保姆级教程&一站式开发助手发布]]
- [[entities/skillx-hierarchical-skill-library|SkillX — 层次化技能知识库]]
- [[entities/anthropic-agent-skills-design-patterns-14|Anthropic 14 个 Agent Skills 设计模式]]
- [[entities/ai-skill-metrics-system|AI Skill 测评指标体系]]
- [[entities/skillclaw|SkillClaw]]
- [[entities/hermes-skill-system-winty|Skill 系统：Agent 如何把经验沉淀成可复用能力]]
- [[entities/skills-refiner-design-quality-evaluation-framework|Skills赏析：使用skills-refiner提升skill质量]]
- [[entities/trace2skill-trajectory-distillation-agent-skills|Trace2Skill: 轨迹经验蒸馏为可迁移 Agent Skills]]

- [[entities/hermes-agent|Hermes Agent]]
- [[entities/qoder-skills-complete-guide|Qoder Skills 完全指南]]
- [[entities/agent-eval-wallezhang-yaml-driven-agent-evaluation-framework|AgentEval：YAML驱动的Agent评测框架]]
- [[entities/ni-xie-de-skill-ji-ge-liao-ma|你写的 Skill，及格了吗？]]
- [[concepts/hermes-agent-skill|Hermes Agent Skill]]


→ [[raw/articles/perplexity-internal-skill-design-guide-xiaojianke|原文存档]]

- [[entities/agent-engineering-principles-architecture-practice|Agent 原理、架构与工程实践]]