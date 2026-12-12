---

title: "Matt Pocock Skills — AI编程技能集合"
type: entity
tags: [ai-programming, skills, mattpocock, grill-me, grill-with-docs, caveman, prompting]
created: 2026-05-19
updated: 2026-12-09
review_value: 7
sources: [raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman, raw/articles/mattpocock-skills-complete-workflow, raw/articles/guoxudong-skills-for-real-engineers-analysis]
review_confidence: 7
review_recommendation: strong
review_stars: 4
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

## 概述
Matt Pocock（TypeScript 类型系统专家，Total TypeScript 作者）整理的 AI 编程 Skill 集合。14 个 Skill 全部为纯 Markdown 文件，零依赖，零安装。   ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
安装：`npx skills@latest add mattpocock/skills`^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]


## Skill 分类
**工程类（10个）**：grill-with-docs、diagnose、tdd、improve-codebase-architecture、triage、to-prd、to-issues、zoom-out、prototype、setup ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
**效率类（4个）**：grill-me、caveman、handoff、write-a-skill^[raw/articles/mattpocock-skills-complete-workflow.md]


## 核心 Skill 详解
### grill-me — 需求追问
**问题**：大多数人在看到错误答案之前不知道自己真正想要什么。^[raw/articles/guoxudong-skills-for-real-engineers-analysis.md]

**核心理念**：AI 不停追问用户，直到双方理解完全一致。每次只问一个问题，并给出 AI 的推荐答案供用户确认。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
**与 Claude Code 内置 plan mode 的本质区别**：^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

| | Claude Code plan mode | grill-me |
|---|---|---|
| 交互方式 | 选择题 | 问答题 + AI 推荐 |
| 适用人群 | 有经验的程序员 | 所有用户（包括非技术背景） |
| 输出 | 粗粒度选项 | 完整 PRD |
**安装**：`npx skills@latest add mattpocock/skills/grill-me` ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

### grill-with-docs — 术语对齐
解决"鸡同鸭讲"问题——你和 AI 对同一概念用不同叫法，导致代码指代混乱。^[raw/articles/mattpocock-skills-complete-workflow.md]

**三板斧**：
1. **统一语言**：每确定一个概念自动写入 `CONTEXT.md`，后续所有命名统一用术语
2. **交叉验证**：AI 主动对比用户描述和代码实现，指出不一致（"你说支持部分退款，代码只能整单退款——哪个对？"）
3. **ADR 记录**：满足"难撤销 + 不看上下文会困惑 + 有方案取舍"三个条件时建议创建 Architecture Decision Record

### caveman — 极简回复模式
砍掉寒暄、解释性文字和模糊措辞，只保留技术要点。安全/破坏性操作时自动退出该模式。^[raw/articles/guoxudong-skills-for-real-engineers-analysis.md]


## 核心理念
这些 Skill 的价值在于：将《程序员修炼之道》《领域驱动设计》《极限编程》等几十年经典工程实践，浓缩成 AI 可执行的格式。^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
> "AI 编程的速度在加快，但软件工程的根基没变。越快的工具，越需要好的工程实践来兜底。"

## 深度分析
### 对抗式追问为什么能提升规格质量

"大多数人根本不知道自己需要什么，直到看到错误答案才知道"^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:53]——grill-me 的全部设计建立在这个判断上。它的干活提示词只有 10 行 Markdown，却精确编码了三个提问工程机制^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:26-27]：

- **一次只问一个问题**：把十个问题打包抛出，用户只会给十个浅答案；串行追问迫使每个决策点被真正裁决，且后续问题可基于已确认的答案收敛^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:27]
- **每个问题附推荐答案**：把开放式设计题降维成"行/不行"的确认题，用户认知负担从"生成方案"降到"验证方案"。实测同一个待办清单需求，grill-me 看到空目录后直接推荐 React + Vite + TypeScript 并解释理由（生态成熟、开发体验快、减少运行时错误），不懂技术的用户也能拍板^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:34]
- **沿设计树逐支解决依赖**：设计决策有拓扑顺序——先定技术栈才谈得了数据存储。按依赖顺序逐支下行，避免前面悬而未决的选择让后面的问题失去意义^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:27]

与 Claude Code 内置 plan mode 的对比揭示了本质：plan mode 给选择题（技术栈/数据存储/功能范围三选一），默认用户懂每个选项的含义；grill-me 给问答题+推荐，AI 承担分析职责，用户保留否决权^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:29-33]。前者适合懂行的程序员，后者把非技术用户纳入规格制定。终态差异更实质：选择题产出粗粒度偏好，追问产出完整 PRD——把"看到产品才想起遗漏需求"的返工点从开发后期挪到开发前期。

### docs-grounded 追问与普通追问的本质区别

grill-me 问"你想要什么"（前瞻式，系统尚不存在）；grill-with-docs 问"你说的和你代码里已有的东西是否一致"（回溯式，grounded 在真实代码上）。这带来两个普通追问不具备的能力：

**交叉验证**：用户说"支持部分退款"，AI 翻代码发现只能整单退款，直接指出矛盾——不是你说啥它就信啥^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:39]。这把 AI 从执行者变成一致性检查器，捕捉需求描述与实现之间的漂移，而漂移正是长期维护项目中最危险的信息腐化。

**结论沉淀进仓库**：普通追问的结论留在对话里，会话结束即蒸发；grill-with-docs 每确定一个概念就自动写入 CONTEXT.md，后续变量名、函数名、文件名全部对齐该术语^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:38]。这实质是把 DDD 的 Ubiquitous Language 从"团队口头约定"升级为"机器可读的共享上下文"——一种最小化的 context engineering：不需要向量库，一个根目录 Markdown 就是人与 Agent 的共享内存。ADR 的三条件门槛（难撤销+不看上下文会困惑+有真实方案取舍）^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:40] 则是记录成本的过滤器——不是每个决定都值得写，避免决策日志通胀。

### caveman 的 token 与注意力经济学

caveman 砍掉寒暄、解释性文字和模糊措辞，只留技术要点^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:42]。经济学依据有两层：

1. **输出 token 是最贵的**：每轮回复都消耗上下文窗口和用户注意力。实测"为什么 React 组件一直重新渲染"，正常模式给出原因分析+方案+示例代码一大段，核心信息被"当然""首先""另外"淹没；caveman 直接输出要点，同样信息、更少字节^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:43-45]
2. **省的不只是 token，是提炼工作**：正常模式的冗长把"找重点"的负担转嫁给用户；caveman 把提炼从用户侧移回 AI 侧，信噪比的提升比字数缩减更有价值

真正的设计精髓在安全阀：安全相关和破坏性操作时自动退出 caveman^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:42]。极简输出在危险场景下是负资产——被省略的警告可能正是用户需要的上下文。这个自动退出把"平时极简"与"危险时完整"解耦，成本模型按风险切换。局限同样明确：教学/学习场景不适用（新手需要解释建立心智模型），根因分析也要慎用（推理过程本身有信息量）。

### 失败模式与共同边界

三个 Skill 的失效条件各不相同：

| Skill | 失败场景 | 机理 |
|---|---|---|
| grill-me | 用户无法判断"行/不行" | 推荐式问答把验证责任交给不具备验证能力的用户，推荐错误时识别不出 |
| grill-me | 探索型项目 | 需求本身待发现，relentless 追问变成阻尼，应先 prototype |
| grill-with-docs | 空仓库 | 没有代码可交叉验证，退化为普通 grill |
| grill-with-docs | CONTEXT.md 长期不清理 | 术语表膨胀到失去快速查阅价值，共享内存变噪音 |
| caveman | 教学、非技术干系人阅读 | 解释被砍掉，受众拿不到建立理解所需的信息 |

共同边界：全部是纯 Markdown 提示词，"不是装上就自动生效的魔法"，效果取决于用户与 AI 的配合质量^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:53]。三个 Skill 分别对应《程序员修炼之道》（先清晰需求再动手）、《领域驱动设计》（统一语言）、《极限编程》（反馈环）^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md:47-51]——经典工程实践浓缩为 AI 可执行格式，与 [[entities/andrej-karpathy-claude-md-134k-stars-2026|Karpathy CLAUDE.md]] 的"治理AI"路线互为镜像：一个约束 AI 行为，一个约束人的输入质量，合起来才是完整闭环。规格侧延伸见 [[concepts/sdd-specification-driven-development-harness]]，上下文沉淀手法同 [[concepts/context-engineering]]。

## 实践启示
### 立即可用的组合
**新项目启动**：grill-me（需求澄清）→ grill-with-docs（术语对齐）→ caveman（开发执行） ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
这套组合是最高频的使用路径。grill-me 在空目录下运行效果最佳，因为 AI 可以从零开始构建完整的上下文。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]
**调试场景**：diagnose + caveman 组合。先用 diagnose 系统化定位问题根因，再用 caveman 获取极简解决方案。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

### caveman 的安全边界
caveman 模式在安全/破坏性操作时会自动退出，这是关键的设计细节。不要试图绕过这个限制——当 AI 拒绝在 caveman 模式下执行删除操作时，说明该操作需要更审慎的上下文。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

### CONTEXT.md 的维护策略
grill-with-docs 会自动积累 CONTEXT.md，但需要定期清理：^[raw/articles/mattpocock-skills-complete-workflow.md]


- 每完成一个大功能后，合并相关的上下文条目
- 避免 CONTEXT.md 膨胀到失去快速查阅价值
- 术语定义尽量简短：用一句话说明，不要用段落

### ADR 的触发条件
grill-with-docs 建议创建 ADR 时满足三个条件：难撤销、不看上下文会困惑、有方案取舍。实操中这个阈值略高，建议：当团队对某个技术选型出现2次以上分歧时，就创建 ADR 记录决策过程。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

### write-a-skill 的正确用法
Matt Pocock 的 Skill 本质上都是 Markdown——这意味着你可以在他的 Skill 基础上定制。可以先安装 `grill-me`，在日常使用中记录它漏掉的问题场景，然后用自己的经验扩展它，最终通过 `write-a-skill` 输出为独立 Skill。 ^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]

## 完整工作流（6 步）

Matt Pocock Skills 不只是零散命令，它们串成一条完整开发流： ^[raw/articles/mattpocock-skills-complete-workflow.md]

1. **/grill-with-docs** — 需求澄清 + 领域语言沉淀到 CONTEXT.md
2. **/to-prd** — 对话整理成 PRD 文档
3. **/to-issues** — 按用户可感知行为拆垂直切片（不是按文件拆）
4. **/tdd** — red-green-refactor，每次只推进一个可观察行为
5. **/diagnose** — 先复现 → 缩小范围 → 假设 → 验证 → 修复 → 补回归
6. **/improve-codebase-architecture** — 周期性修剪（重复收一收、职责理一理、ADR 补一补）

陌生模块先跑 /zoom-out，从系统层面理解再动手。 ^[raw/articles/mattpocock-skills-complete-workflow.md]

## 与其他工作流对比

| 工作流 | 关注重点 | 适合场景 | 取舍 |
|--------|----------|----------|------|
| Matt Pocock Skills | 需求澄清 + 测试 + 诊断 + 架构整理 | 日常开发、长期维护、小团队 | 灵活但需主动决策 |
| GSD | 长周期任务管理 + 上下文延续 | 跨天任务、多文件改动 | 流程完整，小任务略重 |
| BMAD | 角色分工 + 规范化研发 | 从 0 到 1 产品、多人协作 | 体系完整，学习成本高 |
| Superpowers | TDD + 评审纪律 | 重视测试质量 | 对测试纪律要求高 |
| Spec-Kit | 规格驱动开发 | 企业项目、需求评审先行 | 前期投入大，过程可控 |

→ [[entities/superpowers-6-sdd-review-redesign-file-handoff|Superpowers 6.0 SDD 评审重写]]
→ [[entities/three-tools-in-one-gstack-superpowers-openspec-engineering-ai-coding|三器合一工程化实战]] ^[raw/articles/mattpocock-skills-complete-workflow.md]

## 相关概念
- SDD（Spec-Driven Development） — 规格驱动开发，与 grill-me/grill-with-docs 理念相通
- TDT（Task-Driven Development） — 任务驱动开发，grill-me 追问后最终产出的即为 TDT
## 相关实体
- [[entities/andrej-karpathy-claude-md-134k-stars-2026]]
- [[entities/openai-codex-521-update-appshots-goal-computer-use]]
- [[entities/graphify-software-engineering-knowledge-graph]]
- [[entities/anthropic-claude-code-large-codebase-best-practices-50002a089323]]
- [[entities/stepan-gershuni-ai-native-startup-guide]]
- [[entities/matt-pocock-skills-vs-superpowers-comparison|Matt Pocock Skills vs Superpowers]]

## 顾旭东解读：Agent 开发的四类失控模型 ^[raw/articles/guoxudong-skills-for-real-engineers-analysis.md]

顾旭东在深度分析中提出 Agent 开发的四类失控框架：^[raw/articles/guoxudong-skills-for-real-engineers-analysis.md]


### 1. 对齐失败
Agent 理解的需求≠你真正的需求。grill-me 和 grill-with-docs 在开工前追问细节。^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]


### 2. 语言失配
人与系统概念不统一，Agent 用泛泛描述绕圈子。grill-with-docs 把领域语言沉淀到 CONTEXT.md 和 ADR。^[raw/articles/mattpocock-skills-complete-workflow.md]


### 3. 反馈不足
Agent 写代码但缺乏验证。tdd（红绿重构循环）和 diagnose（诊断循环）提供工程反馈。^[raw/articles/guoxudong-skills-for-real-engineers-analysis.md]


### 4. 架构失控
Agent 加速编码也加速软件熵。zoom-out（理解系统位置）和 improve-codebase-architecture（加深模块）防范架构劣化。^[raw/articles/mattpocock-skills-grill-me-grill-with-docs-caveman.md]


**工程主线**：先做判断，尽快得到反馈，把经验写进仓库。^[raw/articles/mattpocock-skills-complete-workflow.md]


### 其他关键洞察
- **小而可组合 vs. 全流程接管**：Skills For Real Engineers 选择小 skill 组合（vs. GSD/BMAD/Spec-Kit 的全流程框架），避免流程自身成为 bug
- **setup = 项目配置**：setup-matt-pocock-skills 不是安装向导，而是建立 Agent 可读的项目配置（issue tracker/标签/文档位置），让其他 skill 消费这些约束
- **Ubiquitous Language for Agent**：CONTEXT.md 定义了统一术语（Issue/Issue tracker/Triage role），既是人类协作语言也是 Agent 协作语言
- **Codex 启发**：AGENTS.md 当路标而非百科；高频工程动作做成 skill；skill 消费项目事实而非泛泛提示；保留人的控制权

## 关联

- 同题异语种孪生页：[[entities/2026-06-20-打造真实项目的-AI-编程环境-Matt-Pocock-的-Skill-工作流完-技术极简主义]]（归并候选，提案卡 #11 批1）
