---

title: "We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7"
type: entity
tags: [newsletter, ai, security]
created: 2026-05-15
updated: 2026-12-10
review_value: 7
sources: [raw/articles/wetesteddeepseekv4proandflashagainstclau]
review_confidence: 8
review_recommendation: worth-reading
review_stars: 3
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7

## 核心要点
- AI/ML 技术文章
- 技术分析和方法论
→ [[raw/articles/wetesteddeepseekv4proandflashagainstclau.md|原文存档]]^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]

## 相关实体
> [[moc/cybersecurity-privacy|主题导航]]

- [[entities/wetesteddeepseekv4proandflashagainstclau.md|We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7 and Kimi K2.6]]
- [[entities/deepseek-v4-pro-vs-claude|We Tested DeepSeek V4 Pro and Flash Against Claude Opus 4.7 and Kimi K2.6]]
- We Tested DeepSeek V4 Pro and Flash Against Claude

## 深度分析
### 1. 同一 spec 下的成绩分层：表面差距收窄，深层正确性仍是分水岭
本次测试沿用 Opus 4.7 vs Kimi K2.6 的同一套 FlowGraph spec——一个带 20 个端点、持久状态、租约管理、重试和事件流的工作流编排后端，是刻意加重的基础设施级测试。四个模型在同一提示词、同一评分下拉开成清晰梯队：[[entities/claude-opus-47|Claude Opus 4.7]] 以 91 分居首，DeepSeek V4 Pro 以 77 分落在两者之间，Kimi K2.6 得 68 分，DeepSeek V4 Flash 以 60 分垫底。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:17-18] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:22]

比分数更重要的是证据获取方式：只看模型自我总结，两个 DeepSeek 实现会比实际更接近 Opus——直接代码审查加对隔离 SQLite 库的定向复现，才暴露出真实的缺陷集合。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:29] Pro 甚至出现了"npm test 通过但 npm run build 失败"的组合。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:28] 系列测试的老规律本轮再次成立：开源权重与前沿闭源模型在表面代码覆盖率上的差距已经很窄，但涉及时间、恢复和移动部件协调的硬代码路径里的正确性差距依然存在——不过也在收窄。 [[concepts/agent-evaluation-benchmark-frameworks|评估基准设计]] 在此得到印证：Opus 4.7 本轮只有一个可复现 bug，其余三个模型都比它多——91 分的优势更多来自第一遍就少踩恢复与时序的坑。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:62] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:65]

### 2. 租约与恢复逻辑：所有模型第一遍都会失守的区域
spec 的租约语义并不复杂：worker 认领 step 时获得有超时的租约；worker 卡死则租约过期、其他 worker 可接手；一旦过期，原 worker 不再拥有该 step，不应再把工作标记为完成。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:32] 但四个模型无一例外在这里出错，只是形态不同。

DeepSeek V4 Pro 在心跳路径上执行了过期检查，却漏掉 completion 路径：把租约推入过去后请求将 step 标记为成功完成，API 仍返回 200 并记录成功——而 Pro 自己的 README 明确写了"租约过期后 worker 不能完成"，文档承诺与实现直接背离。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:33-34] DeepSeek V4 Flash 带有一模一样的过期租约完成 bug， [[entities/deepseek-v4|DeepSeek V4]] 系列在此暴露同一处共性问题。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:51] 对照组同样不干净：Opus 4.7 有相关的多过期租约 bug，Kimi K2.6 则干脆缺失实时事件流。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:50]

Flash 的恢复逻辑还叠加批处理顺序缺陷：启动时一次性加载所有过期 step 再逐个处理，若批内第一个耗尽重试并使父 run 失败，同批后面的 step 仍可能被提升为"待重试"而非 blocked。复现中 step a 正确死亡、父 run 正确失败，但 step b 落在 waiting_retry——轮询 worker 会为已失败的 run 继续执行工作。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:44-49] 恢复逻辑在竞争条件下始终是这个 spec 中最难一次做对的部分。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:50]

### 3. Flash 的失败模式解剖：入口缺失、验证收窄与"测试通过≠系统可用"
Flash 的 $0.02 全程价格是这个测试从未出现过的区间，其内部逻辑大体说得通，问题集中在公共 API 层。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:39] 致命伤是路由挂载：spec 要求创建 workflow run 的入口端点挂在 `/workflows/key/:key/runs`，Flash 实际挂在 `/runs/key/:key/runs`，按 spec 路径请求返回 404，而 README 又照 spec 路径写文档——客户端按文档走永远进不了系统。没有这个入口就没有 run 可认领、没有事件可流、没有 step 可完成，系统其余部分全部失去意义。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:41-42]

测试套件没抓住它的原因很典型：Flash 的测试直接调用内部函数而非走 HTTP API，从测试视角一切正常，从真实客户端视角系统入口缺失。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:43] 这与 Pro 的"测试过但构建失败"共同构成同一类问题的两个变体——测试覆盖率与实际可用性可能完全脱节。另一个更隐蔽的缺陷是验证收窄：spec 允许 workflow run 的 input 和 metadata 携带任意 JSON（含数组、字符串、数字），实现却只接受 JSON 对象，合法的数组输入会被 400 拒绝。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:52] Flash 的缺陷模式（路由挂载错位、验证过严、恢复边界条件）指向的不是能力不足，而是把"典型用法"当成了全部 spec。

### 4. 价格轴改写了结论的形状
Flash 的输出 token 价格不到 Kimi K2.6 的 1/14、约为 Opus 4.7 的 1/89，每分成本比 Kimi 便宜约 30 倍、比 Opus 约 100 倍。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:20] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:59] 60 分本身不构成使用复杂后端构建的理由，但绝对金额小到同一任务跑三四次对比尝试仍比一次 Kimi 运行便宜——评估维度由此从"单次质量"转向"每次尝试的成本 × 可重复次数"。在全价下它也大幅低于既有经济档（Gemini 3.1 Flash Lite、Claude Haiku 4.5），实际上开启了一个此前不存在的品类。 [[concepts/ai-cost-optimization-framework|AI 成本优化框架]] 的"以重试换质量"策略第一次有了可量化的价格支撑。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:64] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:67]

Pro 的结论同样被价格改写：本次运行在官方折扣生效前执行，标价 $2.25 比 Kimi 更贵；若按 75% 促销重算（持续至 2026 年 5 月 31 日，输入约 $0.036/M、输出 $0.87/M，双轴均低于 Kimi，全线输入缓存价格还永久降至原来的十分之一），同一次运行约 $0.55——绝对成本低于 Kimi K2.6 的同时高出 9 分。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:21] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:61] 综合而言 Pro 是 Kimi K2.6 的升级选项：失败形态相似但结构更干净、spec 级缺口更少，折扣期内成本差距拉大而质量差距保持。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:63] ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md:66] 详细的两两对比见 [[entities/deepseek-v4-pro-vs-claude|DeepSeek V4 Pro vs Claude 对比实体]]。

## 实践启示
### 1. 在 AI 编程评估中纳入代码正确性深层检查
团队不应仅依赖测试套件通过率评估 AI 生成的代码。DeepSeek V4 Pro 的 npm test 通过但 npm run build 失败——必须将构建成功、端点可达性、HTTP API 实际响应等指标纳入评估体系，才能发现表面覆盖下隐藏的缺陷 。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]

### 2. 对工作流系统中的租约/过期逻辑必须进行专项测试
租约过期后的处理是几乎所有模型都会出错的领域。在评估用于构建工作流编排系统的 AI 模型时，应设计专门的测试用例：验证 worker 崩溃后租约是否正确释放、过期租约的 step 是否真正被阻止完成、并发竞争条件下的调度是否正确 。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]

### 3. 利用低成本模型进行快速原型探索
DeepSeek V4 Flash 的 $0.02 成本使其适合用于：需求验证阶段的多方案快速尝试、技术可行性探索时的大量小任务并行探索。在最终方案确定后，再使用更高质量的模型进行精化。关键是将 AI 输出定位为"受控的一次性尝试"而非最终可用代码 。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]

### 4. 为 Flash 级别模型建立差异化的代码审查清单
DeepSeek V4 Flash 的典型缺陷集中在：HTTP 路由挂载错误、验证逻辑过于严格（拒绝合法输入）、状态机恢复逻辑中的边界条件。审查其输出时应重点检查：端点路由是否与 spec 一致、输入验证是否允许 spec 范围内的所有 JSON 类型、失败恢复时是否存在孤立的 step 状态 。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]

### 5. 结合促销价格评估模型的真实成本效益
DeepSeek 75% 折扣将 V4 Pro 的成本从 $2.25 降至约 $0.55，低于 Kimi K2.6 的同时分数高出 9 分。评估 AI 模型成本时，应关注实际促销价格而非列表价格，尤其对于有明确截止日期的促销活动，应计算折扣期内的最优使用窗口 。 ^[raw/articles/wetesteddeepseekv4proandflashagainstclau.md]
