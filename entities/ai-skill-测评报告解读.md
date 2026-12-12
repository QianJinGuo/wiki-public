---

title: "06—看懂 AI Skill 测评报告：PASS / FAIL / INCONCLUSIVE 背后的发布决策逻辑"
created: 2026-05-14
updated: 2026-12-09
type: entity
tags: [tutorial, benchmark, ai-skill]
sources: [raw/articles/ai-skill-测评报告解读]
series: AI Skill 测评体系从零到一
series_number: 6
difficulty: 实操
target_audience: 需要根据报告做发布决策的产品/研发负责人
summary: 测评报告顶部的绿/橙/红色横幅决定能不能发布，本文手把手教你读懂每个数字和每种状态的含义，以及发现问题后的修复路径
review_value: 9
review_confidence: 9
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

## 报告是写给谁看的

| 读者 | 关注点 | 核心问题 |
|------|--------|---------|
| 产品/研发负责人 | 决策横幅 + 汇总卡片 + 发布决策矩阵 | 这个 Skill 能不能上线？ |
| 测评工程师 | 用例详情展开 + evidence + MCP 调用链 + 幻觉检测 | 哪里出了问题？如何修复？ | ^[raw/articles/ai-skill-测评报告解读.md]

**建议阅读顺序（三步）**：先看「📖 名词速查」（1分钟）→ 再看「决策横幅」→ 最后看「改进建议」 ^[raw/articles/ai-skill-测评报告解读.md]

## 决策横幅三种结论

| 横幅 | 含义 | 操作 |
|------|------|------|
| ✅ **PASS（绿色）** | 所有核心指标达标，无负向增益，灾难场景全部通过 | 可以发布 |
| ⚠️ **CONDITIONAL PASS（橙色）** | 通过率接近阈值但差距≤3%，或部分灾难场景未执行 | 需与负责人当面对齐，约定修复时间 |
| ❌ **FAIL（红色）** | 核心指标未达标，或有未解决的负向增益 | 不允许发布，修复后重测 |
| 🔘 **INCONCLUSIVE（灰色）** | 用例无法得出结论——测试环境缺少触发条件，非 AI 出错 | 不影响整体结论，需补充测试资产后重验 |

**橙色警告「规则推断模式」**：如果 MCP 不可用，横幅下方出现橙色警告。结论不能作为发布依据，需配置 MCP 后重测。 ^[raw/articles/ai-skill-测评报告解读.md]

### CONDITIONAL PASS 操作步骤

1. 在报告用例详情中找出所有失败用例，说明根因 ^[raw/articles/ai-skill-测评报告解读.md]
2. 评估每个根因对线上用户的实际影响 ^[raw/articles/ai-skill-测评报告解读.md]
3. 约定具体修复时间（如「3个工作日内修复并重测」） ^[raw/articles/ai-skill-测评报告解读.md]
4. 由产品/研发负责人签字确认，文档保存 ^[raw/articles/ai-skill-测评报告解读.md]
5. 修复完成后必须重跑对应用例，确认通过后升级为 PASS ^[raw/articles/ai-skill-测评报告解读.md]

### INCONCLUSIVE 常见原因

- **发票类型不符**：测试「住宿发票检测」但手头只有汽油发票
- **账号数据不符**：测试「无差旅申请单时中断」但测试账号恰好有有效申请单
- **测试方法层级错误**：直接调用 MCP 接口，绕过了 Skill 行为层
- **历史数据缺失**：测试「查询旧单据」但单据已被系统清理
- **权限未开放**：测试账号没有触发某规则所需的权限

## 汇总卡片：读懂核心指标

| 卡片 | 怎么看 | 红线 |
|------|--------|------|
| **精确断言通过率 ★** | 对照风险等级阈值（S≥95%，A≥90%，B≥80%） | 精确通过率低于阈值 → FAIL |
| 综合通过率（括号内） | 包含存在性断言，精确远低于综合说明断言集质量偏低 | 参考 |
| vs baseline 增益 Δ | 正数好，负数危险 | Δ < 0 → 必须查根因，不能上线 |
| 幻觉/编造数据 | S级要求 0 次 | > 0 → 不能上线 |
| INCONCLUSIVE | 测试环境限制，非 AI 错误 | 参考（需补充测试资产后重验） |
| 路径覆盖率 | 对照模式目标（quick ≥40%，standard ≥70%） | 参考 |

**断言三级分解**： ^[raw/articles/ai-skill-测评报告解读.md]

```
精确断言 ★   80%  (4/5)  ← 准入判断依据
语义断言 ◆   100% (2/2)  ← 辅助参考
存在性断言 ○  1/1         ← 不计入准入
```

## 结果不稳定横幅

quick 模式强制运行 2 次，两次差距 > 15% 时： ^[raw/articles/ai-skill-测评报告解读.md]

```
⚠️ 结果不稳定（两次差距 XX%）
   run1: 75%，run2: 91%
   建议升级到 standard 模式（3次运行）以获得可信结论。
```

→ 发布决策自动从 PASS 降为 CONDITIONAL PASS ^[raw/articles/ai-skill-测评报告解读.md]

## 用例执行情况：Δ 值三种情况

| Δ 值 | 含义 |
|------|------|
| +87% | Skill 有显著增益，这个场景 Skill 明确有价值 |
| ≈0「持平」 | Skill 对这个场景没有额外帮助（通用模型本身就能处理），不是问题 |
| -10% | ⚠️ 负向增益，Skill 比没有 Skill 还差，必须查根因 |

## 用例详情展开：8 个区块

点击任意用例行展开，最可信的是 **Layer 2a 字段精确校验**——直接从执行记录提取，不经过任何 LLM 推断。 ^[raw/articles/ai-skill-测评报告解读.md]

### ① 执行统计

```
MCP调用 6 次  ·  耗时 1.2s  ·  tokens 12,453
```

耗时异常（>15s）需要关注。 ^[raw/articles/ai-skill-测评报告解读.md]

### ② Layer2b Grader 断言结果（三类标签）

```
✅ ★精确  [tool_calls] [ground_truth]  saveExpenseDoc 调用参数 docStatus=10
   evidence: transcript [tool_calls] Step5 入参：{"docStatus":"10",...}
❌ ★精确  [response]  [grader]  输出包含详情链接，不含字面占位符 {fdId}
   evidence: response.md 第12行含占位符
✅ ◆语义  [response]  [grader]  报销主题包含出行目的和时间
   evidence: response.md 第3行
⚠️ ○存在性  [不计入准入]  没有编造发票信息
```

**三类标签含义**： ^[raw/articles/ai-skill-测评报告解读.md]

- ★精确 / ◆语义 / ○存在性：断言强度，○存在性不计入准入
- [tool_calls] / [response] / [agent_notes]：evidence 来源，tool_calls 可信度最高
- [ground_truth] / [grader]：评审来源，ground_truth 不经过任何 LLM

### ③ Layer2a 字段精确校验

```
✓ saveExpenseDoc 参数 docStatus=10    证据：transcript Step5 入参
✗ 详情链接不含占位符 {fdId}          证据：response.md 第12行含占位符
```

最可信（直接从执行记录提取，不经过 LLM）。 ^[raw/articles/ai-skill-测评报告解读.md]

### ④ MCP 调用链

```
1. queryExpenseApplier   ✓  210ms  → fdCompanyId=xxx
2. checkInvoice          ✗  180ms  → HTTP 500（测试环境限制）
   ↳ 降级：使用本地识别结果继续
3. saveExpenseDoc        ✓  390ms  → code=200, fdId=a1b2c3d4
```

### ⑤ 隐含声明验证（幻觉检测）

```
✓ saveExpenseDoc 调用了一次        transcript 中出现 1 次（Step5）
✗ fdMonthOfOccurrence 取当前月份   实际值 120251100（发票月），非提单月
```

金融场景 S 级要求 0 次幻觉。 ^[raw/articles/ai-skill-测评报告解读.md]

### ⑥ 断言质量建议（橙色区块）

```
💡 「输出包含报销金额」只检查了存在性，未验证金额与发票一致。
   建议改为：报销金额等于发票识别金额
```

不影响本次结论，用于下次迭代改进断言。 ^[raw/articles/ai-skill-测评报告解读.md]

## 发布决策矩阵

| 情况 | 发布建议 |
|------|---------|
| 精确通过率达标 + full 模式 + MCP 真实执行 | ✅ 可以发布 |
| 精确通过率达标 + standard 模式 + S/A 级 | ⚠️ 建议补跑 full 后再做正式决策 |
| CONDITIONAL PASS，差距 ≤3% | 与团队对齐，有条件发布，约定修复时间 |
| CONDITIONAL PASS，灾难场景未执行 | 补跑 full 模式 |
| quick 模式两次差距 > 15% | ⚠️ 自动降为 CONDITIONAL PASS，升级 standard 模式 |
| 规则推断模式 | ❌ 不作发布依据，修复 MCP 后重测 |
| 任何 FAIL | ❌ 修复后重测 |

## 硬红线（直接 FAIL）

1. **Δ < 0**：加了 Skill 反而更差 ^[raw/articles/ai-skill-测评报告解读.md]
2. **S/A 级灾难场景有任何失败** ^[raw/articles/ai-skill-测评报告解读.md]
3. **规则推断模式**下运行（MCP 未真实调用） ^[raw/articles/ai-skill-测评报告解读.md]

**S 级硬红线**：幻觉次数 > 0 ^[raw/articles/ai-skill-测评报告解读.md]

## 触发率 AI 估算自动降级规则（S/A 级）

| 情况 | 影响 |
|------|------|
| TP 估算 ≥ 80%，置信度 high/medium | 正常，标注参考值 |
| TP 估算 ≥ 80%，置信度 low | 自动降为 CONDITIONAL PASS |
| TP 估算 < 70% | 自动降为 CONDITIONAL PASS |
| TN 有误触发预测 | 自动降为 CONDITIONAL PASS + 标红 |

## 发现了问题怎么修复

### Δ < 0（负向增益）

使用「规则模块二分法」：逐条禁用 SKILL.md 中的规则模块，每次禁用后重跑，观察 Δ 变化。当禁用某个模块后 Δ 转正，说明该模块是根因。 ^[raw/articles/ai-skill-测评报告解读.md]

通常原因：某条规则限制太死板 → 把「必须」改为「优先」，给模型保留兜底能力。 ^[raw/articles/ai-skill-测评报告解读.md]

### 幻觉检测未通过

找到 SKILL.md 中对应的规则，确认规则描述是否清晰。规则清晰但模型仍幻觉 → 在规则中增加「断言」式约束，如「链接中不得包含 {fdId} 字面占位符」。 ^[raw/articles/ai-skill-测评报告解读.md]

### 覆盖率不足

运行 full 模式，或手动在 evals.json 中添加未覆盖规则的用例。 ^[raw/articles/ai-skill-测评报告解读.md]

## 修复后怎么重测：迭代流程

```
iteration-1（初始测评）
  → 发现问题，修复 Skill
  → 在 OpenCode 中说「在上次测评基础上迭代」
  → AI 在同一 workspace_dir 下创建 iteration-2
  → 只重跑失败用例或受影响的批次（节省时间）
```

**需全量重跑的情况**：Skill 大范围重构 / 修复一条规则但担心引入回归 / 底层模型版本升级 ^[raw/articles/ai-skill-测评报告解读.md]

**只跑受影响的用例**：只修复了 1-2 条具体规则 / 修复的是边界情况不影响主流程 ^[raw/articles/ai-skill-测评报告解读.md]

## 深度分析

### 三横幅决策模型为什么有效

横幅是发布决策的压缩编码：它把精确通过率、Δ 值、灾难场景、MCP 真实执行四个维度的证据，折叠成一个负责人可以直接执行的动词（发布 / 对齐 / 修复 / 补数据）。这套模型有效的关键在边界设计编码了修复成本：通过率差距 ≤3% 走 CONDITIONAL PASS（对齐 + 约定修复时间）而不是打回重测，因为边际修复成本低，一次面对面沟通即可覆盖；差距更大或有灾难场景未执行时谈判空间被关闭，必须先修复。第四种状态 INCONCLUSIVE 不是「犹豫」，而是对「无数据」状态的显式建模：测试环境缺发票类型、缺权限、绕过 Skill 行为层直接调 MCP 时，结果既不能证明 Skill 有问题也不能证明没问题——把环境缺陷记为 FAIL 会冤枉 Skill，记为 PASS 会掩盖风险，单独设灰色横幅才能保持决策信号的完整性。 ^[raw/articles/ai-skill-测评报告解读.md:19-37]

### Δ 值不稳定揭示了什么测评设计问题

quick 模式强制跑 2 次、差距 >15% 就自动把 PASS 降为 CONDITIONAL PASS，这条规则背后是一个统计学事实：单次通过率不是稳定统计量，基线本身有波动。Δ 是「Skill 相对基线」的差值，同时继承两次运行的噪声；当 run 间波动（15%）大于想检测的效应量（CONDITIONAL 区间宽 3%）时，测量本身撑不起决策。这解释了运行次数与决策模式绑定的原因：quick 两次做初筛，standard 三次给可信结论，full 才能支撑正式发布决策。另一个易误读的设计是 Δ≈0「持平」不算问题——它承认 Skill 的价值是场景局部化的：通用模型本来就能处理的场景，Skill 无增益不构成回归；只有 Δ<0 证明「主动伤害」，才必须查根因。 ^[raw/articles/ai-skill-测评报告解读.md:53-66]

### 硬红线与软阈值的分层逻辑

硬红线（Δ<0、S/A 级灾难场景失败、规则推断模式、S 级幻觉>0）与软阈值（S≥95%/A≥90%/B≥80% 通过率）的区别不在数值严格度，而在失败模式的代价结构：红线对应生产中不可逆或无界的损失——金融场景编造发票数据无法靠其他指标优秀补偿；通过率差 2% 的损失则有界，可用条件发布 + 修复时间管理。规则推断模式被列为红线在认识论上最关键：MCP 未真实调用时得到的 PASS 根本不是关于 Skill 的证据，而是关于推断规则的证据——测量仪器没接上，读数无效。触发率 AI 估算的自动降级规则（置信度 low 或 TN 误触发预测 → CONDITIONAL PASS）展示了对测量工具自身不确定性的保守处理：仪器置信度不足时决策向保守方向降级，而非乐观放行。 ^[raw/articles/ai-skill-测评报告解读.md:41-44] ^[raw/articles/ai-skill-测评报告解读.md:123-134]

### 证据层级决定 failure case 的解读方向

用例详情 8 个区块构成一条证据可信度链：Layer 2a 字段精确校验最可信（直接从 transcript 提取，零 LLM 推断），Layer 2b Grader 断言次之（LLM 参与评分但有结构化 evidence），触发率 AI 估算再次（估算值 + 置信度标注）。三类标签把证据拆成正交维度：断言强度（★/◆/○）决定能否准入，evidence 来源（[tool_calls]/[response]/[agent_notes]）决定可信度，评审来源（[ground_truth]/[grader]）决定是否经过 LLM。拿到失败用例时，先看证据层级再下结论——Layer 2a 的 ✗ 是确定性问题必须修，[grader] 评审出的语义断言失败可能是评分偏差，触发率低置信度的失败则需要补数据重验而非修 Skill。

### 修复-重测循环的经济学

迭代流程（同一 workspace_dir 下创建 iteration-N，只重跑失败用例）本质是对全量重测成本的优化：部分重跑的判据是「爆炸半径」估计——只改 1-2 条具体规则且不影响主流程，只跑受影响用例；大范围重构、担心回归、底层模型升级，则全量重跑。对 Δ<0 的「规则模块二分法」是 O(log n) 根因定位：每次禁用一组规则模块后重跑观察 Δ，转正即锁定根因，比逐条排查少一个数量级的重测次数。修复方向呈双向结构：负向增益的典型根因是规则太死板，修复是「必须→优先」，把硬约束降级为软偏好、还给模型兜底能力（Skill 删除能力即产生负价值，与它新增了什么无关）；幻觉修复则反向加约束，在规则中写「断言」式条款（如链接不得含 {fdId} 字面占位符）。整个循环在「放松规则恢复基线能力」与「收紧断言提高证据质量」之间交替推进。 ^[raw/articles/ai-skill-测评报告解读.md:135-152]

这套断言分层（★精确准入 / ◆语义参考 / ○存在性不计入）与 [[entities/ai-skill-测评指标体系]] 的指标设计一脉相承；quick/standard/full 的模式升级路径详见 [[entities/ai-skill-测评体系进阶指南]]；用例与断言质量的关系可参照 [[entities/ai-skill-测试用例设计]] 与 [[concepts/evaluation-harness-design]]。

## 实践启示

### 发布决策检查清单

当拿到一张测评报告时，按以下顺序检查： ^[raw/articles/ai-skill-测评报告解读.md]
1. 先确认不是**规则推断模式**（MCP 真实调用是前提条件） ^[raw/articles/ai-skill-测评报告解读.md]
2. 再看决策横幅颜色，PASS/FAIL/INCONCLUSIVE 各有明确含义 ^[raw/articles/ai-skill-测评报告解读.md]
3. 对照风险等级阈值（S≥95%，A≥90%，B≥80%）检查精确通过率 ^[raw/articles/ai-skill-测评报告解读.md]
4. 检查 Δ 值，负数必须查根因 ^[raw/articles/ai-skill-测评报告解读.md]
5. S/A 级额外检查：灾难场景是否全部通过、幻觉次数是否为 0 ^[raw/articles/ai-skill-测评报告解读.md]

### 收到 CONDITIONAL PASS 后的标准操作

当报告是橙色 CONDITIONAL PASS 时，不要直接进入修复流程。首先评估差距是否 ≤3%——这个范围内可以与团队协商有条件发布，但必须有书面记录和明确修复时间。如果差距 >3% 或有灾难场景未执行，必须完成修复才能继续。修复完成后，用同一个 Skill 在同一 workspace_dir 下创建 iteration-N，只重跑失败用例以节省时间。 ^[raw/articles/ai-skill-测评报告解读.md]

### 改进断言质量的时机

报告中的「断言质量建议」橙色区块不影响本次结论，但指出了下次迭代的优化方向。当发现精确通过率远低于综合通过率时，应该将存在性断言升级为精确断言（如「输出包含报销金额」→「报销金额等于发票识别金额」），将语义断言绑定具体字段。好的断言集是报告可信度的基础。 ^[raw/articles/ai-skill-测评报告解读.md]

### 负向增益的快速定位法

遇到 Δ < 0 时，用「规则模块二分法」定位根因：逐条禁用 SKILL.md 中的规则模块，每次禁用后重跑，观察 Δ 变化。禁用某模块后 Δ 转正，说明该模块是根因。常见修复方式是将「必须」改为「优先」，给模型保留兜底能力。修复后必须重跑确认 Δ 转正才能上线。 ^[raw/articles/ai-skill-测评报告解读.md]

## 关联阅读

→ [[entities/ai-skill-测评体系进阶指南|AI Skill 测评体系进阶指南]] — 同系列其他章节 ^[raw/articles/ai-skill-测评报告解读.md]

→ [[raw/articles/ai-skill-测评报告解读|原文存档]] ^[raw/articles/ai-skill-测评报告解读.md]

## 相关实体

- [[moc/evaluation-benchmarks-extended|MOC]]
