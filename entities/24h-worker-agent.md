---
title: "24h打工人"
created: 2026-05-09
updated: 2026-12-04
type: entity
tags: [agent, tool, scheduler, sdd, autonomous]
summary: 24 小时无人值守的 AI Agent 代码开发系统，基于文件队列调度、CLI 工具集成、SDD 流程和失败自动切换实现。
review_value: 7
sources: [raw/articles/ai-agent-exploration-path-legacy-tech]
review_confidence: 8
provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---
# 24h Worker Agent：24 小时自主打工的 AI 编码系统
## 核心架构
**文件 + 轮询调度**：
```python
class AgentScheduler:
    def __init__(self):
        self.queue = FileQueue("storage/feedbacks/")
        self.tools = ToolProber(["codex", "gemini-cli", "claude"])
        self.state = JsonStateManager("storage/state/")
    def run(self):
        while True:
            task = self.queue.poll()
            if not task:
                time.sleep(10)
                continue
            tool = self.tools.get_available()
            try:
                result = tool.execute(task.prompt, task.workspace)
                self.state.update(task.id, status="done", output=result)
            except QuotaExhausted:
                self.tools.cooldown(tool, duration=300)
                self.queue.requeue(task)
            except Exception as e:
                self.state.update(task.id, status="failed", error=str(e))
```

## SDD 目录结构
每个需求处理完会留下一组文档：
```
storage/feedbacks/2026-01-15/20260115-143021-a1b2c3/
├── sdd/
│   ├── spec.md      # 规格说明：目标、验收标准
│   ├── plan.md      # 技术方案：涉及文件、实现步骤
│   └── tasks.md     # 任务清单：每个任务的描述和状态
├── tasks.json       # 任务执行状态（供程序读取）
└── debug/
    ├── prompts/     # 每一步的 prompt
    └── agent.log    # 执行日志
```

## 调度层职责
1. **接收任务**：用户反馈进来，写入文件队列
2. **分发执行**：轮询队列，调用 CLI 执行
3. **状态管理**：记录每一步的输入输出，持久化到文件
4. **失败切换**：某个 CLI 配额用完，自动换下一个

## 并发策略
| 策略 | 具体做法 | 理由 |
|------|----------|------|
| 组间并发 | 前端任务和后端任务同时跑 | 代码在不同目录，不会冲突 |
| 组内串行 | 同一个前端项目的任务排队执行 | 可能修改同一文件，避免冲突 |
| 失败隔离 | 单个任务失败不影响其他组 | 故障不扩散 |

## 工具失败自动切换
```
正常流程：task → codex（可用）→ 执行成功 → 完成
失败切换：task → codex（配额耗尽）→ gemini-cli → 执行成功 → 完成
全部不可用：task → 等待 → 5 分钟后自动探活 → 恢复后继续
```

## 自举能力
系统曾自己修复了自己的 bug：发现需求澄清页面无法选择选项，直接通过反馈系统提交 bug，SDD 流程自动触发，最终自动修复完成。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]

自举前提：
1. **清晰的设计文档**——AI 知道每个模块该做什么、不该做什么
2. **SDD 流程**——spec → plan → tasks 的标准路径
3. **constitution.md**——架构约束文件，定义代码组织规范、命名规则、模块边界
→ [[raw/articles/ai-agent-exploration-path-legacy-tech.md|原文存档]]

## 相关实体
- [[entities/kuaishou-worker-agent-desktop-software|快手首个打工人Agent]]
- [[entities/agent-browser|AgentBrowser]]
- [[entities/autocli|AutoCLI]]
- [[entities/alibaba-aone-agentic-rd-mode-xiangbangyu|阿里巴巴 Aone 面向 Agent 的研发模式探索]]
- [[entities/cli-anything|CLI-Anything]]
- [[entities/aliyun-agentrun|AgentRun]]
- [[entities/opencli|OpenCLI]]
- [[comparisons/cli-tools-comparison|CLI-Tools 横向对比]]
- [[entities/gbrain|GBrain]]

## 深度分析
**24h 打工人**的架构选择折射出 Agent 系统落地的核心矛盾：如何在"让 AI 自由发挥"和"让系统可控可维护"之间找到平衡点。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]


### 文件队列优先于消息队列
作者选择文件系统作为任务队列而非数据库或消息中间件，这一选择在 Agent 系统的实验阶段有充分理由：调试成本低、AI 可直接读取、与 Git 版本控制天然兼容。但这个选择在规模化后会遇到瓶颈——文件系统的原子性、一致性远弱于专业队列系统，适合"原型验证 + 快速迭代"阶段，不适合"高并发 + 低延迟"的生产场景。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]


### SDD 本质是结构化记忆
SDD（Spec-Driven Development）不只是文档规范，更是一套结构化记忆机制。传统的 Agent 运行时丢失上下文，导致每次交互都是"从零开始"。SDD 通过 spec → plan → tasks 的分层，将模糊的需求转化成可追溯的决策链条。spec.md 记录"为什么做"，plan.md 记录"打算怎么做"，tasks.md 记录"做了什么"。这套机制解决了 Agent 系统的核心问题：无法自我纠错——因为每次迭代都有据可查。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]


### 自举能力的有条件性
系统能自己修复自己的 bug，这一能力被作者描述为"自举"，但更准确的理解是：系统具备在边界内自我修复的能力。自举的前提是 constitution.md 定义了清晰的模块边界和代码组织规范，AI 在这个边界内工作，而不是自由发挥。这说明 Agent 自举不是无条件的，需要三个充分条件：清晰的设计文档、标准化的执行路径（SDD）、以及约束性的架构文件。没有这三样，"自举"只是碰运气。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]


### 工具切换的工程价值
Tool Prober + 冷却机制解决了 AI CLI 工具的配额不可控问题。这个设计的巧妙之处在于：它不依赖任何单一工具的成功，而是把失败当作常态来设计系统。当 codex 配额耗尽，系统自动切换到 gemini-cli，这个切换对用户透明，且不会丢失任务状态。这种"容错降级"思路是 Agent 系统工程化的关键——不是追求每个工具都完美，而是让系统在任何工具失败时都能继续运行。^[raw/articles/ai-agent-exploration-path-legacy-tech.md]


### 多工具配额的经济学
Tool Prober 的三工具池（codex / gemini-cli / claude）不是冗余备份，而是一套配额池设计：AI CLI 工具经常遇到配额限制，配合 Tool Prober 定时探测可用性，单个工具挂掉只触发一次自动切换，全部不可用才等待 5 分钟探活恢复，系统因此从 4 个终端的人工并发上限扩展到 20-30 个并发任务的稳定执行。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:169-173] 更关键的是经济学判断：24h 打工人用的不是最贵的模型——codex 配额用完切 gemini，gemini 挂了切 claude，都不是顶配；作者给出的投入回报估算中，模型升级是成本 +300% 只换效果 +20%，脚手架升级是成本 +50% 换效果 +200%。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:242-247] 配额组合的本质由此浮现：把模型能力从单点依赖变成可耗尽、可替换的资源，让预算流向调度层而非 token——设计精良的系统让弱模型发挥惊人性能，烂系统则完全浪费顶级模型的能力。


### Skill 沉淀的闭环
留痕只是原料：SDD 留下的 prompts/ 与 agent.log 要回答的第四个关键问题是"哪些动作已经足够稳定，可以固化成 Skill"——没有这一判断，系统只能不断"重来一次"；有了它，系统才可能"学会下一次做得更好"。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:153-158] 沉淀之后还需持续校准：作者把"某个 Skill 是否真的提高了成功率"列为 Eval 的四个持续校准问题之一，目的在于避免"加了等于没加"——Skill 不是静态资产，而是靠成功率数据决定保留或淘汰的活组件。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:224-232] 在六步落地路径中，"高频动作沉淀为 Skill（模板 + 规则 + 代码）"排在第四步，先于调度并发与 Goal-Driven：按作者"先复盘、再重复、再规模化、最后有限自主"的次序，Skill 沉淀被定位在可复盘与可规模化之间的一环。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:356-366]


### 七天效率曲线：Vibe Coding 的实证节奏
作者记录了一条完整时间线：Day 1-3 几句话出一个完整页面，产出速度惊人；Day 7 代码开始乱，陷入"打地鼠"——修一个 bug 冒出两个新问题；Day 14 被迫亲自打开每个文件，症状是大量过度设计与冗余逻辑——三层抽象解决一个本该一个函数搞定的问题，重复的工具方法散落在五六个文件里；Day 15 整整一天做"设计与实现对齐"，比前两周加起来都累，价值也比前两周加起来都大。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:73-95] 曲线的机制是"先易后难"：前期省掉的设计时间以 10 倍 debug 时间还回来，AI 的上下文越来越混乱，每次修改都在埋雷；SDD 恰好相反，spec 写清楚后执行、验证、迭代全都有据可循——先难后易。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:90-93] 补救窗口因此被压到第三天：此时对问题已有足够理解、修改成本尚低，哪怕只写三段话——要做什么、不做什么、怎么算完成。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:95]


### 失败模式的检测与降级
作者把 demo 与系统的分界线画在"跑偏时可否归因"上：目标歧义还是分解问题？工具挂了还是权限不够？Prompt 不稳定还是边界不清？偶然成功还是可以稳定复现？——这四个问题回答不了，demo 就永远是 demo。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:207-212] 检测的基础设施是 6 维 observability：目标、当前步骤、所用工具、失败原因、是否触发重试/回退/切换、token/时间/成本——作者的判断很直接，没有这些视图，系统一复杂就只能靠猜。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:216-223] 质量劣化还有一类隐蔽来源：修复本身制造新失败，"失败切换有没有制造新错误"因此被列为持续校准问题，以避免"修了一个坑，挖了两个坑"。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:224-232] 而降级不能无限继续：工具级失败走自动切换与探活（机制已在上文工具切换一节展开），但"哪些任务失败后必须停下来"是 control plane 的权限与边界问题——容错的终点是治理，不是重试。^[raw/articles/ai-agent-exploration-path-legacy-tech.md:233-239]

## 实践启示
1. **原型阶段用文件系统，正式生产换队列系统**：24h 打工人的文件队列设计适合快速验证，但规模化后需要升级到 Redis/RabbitMQ 等专业队列，以获得原子操作、持久化、重试等企业级能力。
2. **先补 spec 再动手，避免 Vibe Coding 陷阱**：Vibe Coding 在前 3 天有明显的效率优势，但第 7 天开始债台高筑。第三天是补 spec 的最佳时间点——此时对问题有足够理解，修改成本尚低。
3. **constitution.md 是 Agent 自举的前提**：架构约束文件不需要写得多复杂，但至少覆盖三件事：目录结构约定、模块边界、命名规则。让 AI 在"框架内工作"而非"自由发挥"。
4. **脚手架投资回报率高于模型升级**：作者估算脚手架升级（成本 +50%，效果 +200%）远优于模型升级（成本 +300%，效果 +20%）。对于个人开发者和小团队，优先投资 SDD 流程、调度层、失败切换等工程化能力，而非追逐最新最贵的模型。
5. **留痕是为了进化，不是为了 debug**：SDD 的每一步文档不只是为了出错时追溯，更重要的是积累系统行为的模式。当某个 Skill 的成功率可以被量化评估，系统才能真正"学会下一次做得更好"。