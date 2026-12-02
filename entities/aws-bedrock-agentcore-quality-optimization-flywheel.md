---

title: "AWS Bedrock Agentcore Quality Optimization Flywheel"
type: entity
tags: [agent, aws, context, evaluation, model, production, prompt]
created: 2026-05-21
updated: 2026-12-02
review_value: 7
review_confidence: 9
sources: [raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Introducing agent quality optimization in AgentCore, now in preview
_Generate recommendations from production traces, validate them with batch evaluation and A/B testing, and ship with confidence._ ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]
AI agents that perform well at launch don’t stay that way. As models evolve, user behavior shifts, and prompts get reused in new contexts they were never designed for. Agent quality quietly degrades. In most teams, the improvement process still looks the same: without automatic feedback loops, when a user complains, a developer reads through traces, forms a hypothesis, rewrites the prompt, tests a handful of cases, and ships the fix. Then the cycle repeats, often introducing a new issue for a different user. Up until today, [Amazon Bedrock AgentCore](<https://aws.amazon.com/bedrock/agentcore/>) provided the pieces for you to debug it manually or build custom implementations: check the evaluation scores to detect quality drop, deep dive into the traces to determine the root cause and update the agent with an improved configuration. The developer is the performance engine relying on intuition rather than on systematic data-backed evidence. Dedicated science teams and large centralized benchmarks help, but they are neither a practical nor timely solution for most product teams. Even when you have that machinery, it tends to move on weekly or monthly cycles, while agents drift in production every day. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]
AgentCore is the platform to build, connect, and optimize agents at scale, with security enforced at the infrastructure layer. Thousands of developers already use AgentCore to build agents that reason, plan, and act across complex workflows. Today we are announcing new capabilities in AgentCore that complete the observe, evaluate, improve loop for agent performance and quality: recommendations and two ways to validate them. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]
[Recommendations](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/optimization-recommendations.html>) analyze production traces and evaluation outputs to optimize your system prompt or tool descriptions for the evaluator you specify. [Batch evaluation](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/batch-evaluations.html>) helps test the recommendation against a pre-defined test dataset and reports aggregate scores, catching regressions on cases you know matter. When hand-authored scenarios aren't enough, you can also [simulate a dataset](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/simulation.html>) using an LLM-backed actor to play the role of an end user. [A/B testing](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/ab-testing.html>) runs a controlled comparison between versions of an agent through [AgentCore Gateway](<https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html>), splitting live production traffic at the percentage you configure and reporting results with confidence intervals and statistical significance. Recommendations propose changes, batch evaluation and A/B testing validate them, and together they replace the manual cycle of reading traces, guessing at fixes, and deploying blind. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]

## 深度分析

### Why the manual loop cannot scale: quality decay is environmental

The opening diagnosis goes beyond slow manual work: quality decays because the environment moves — models evolve underneath the agent, users shift behavior, prompts get reused in contexts they were never designed for — so degradation is quiet, not loud. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:16-17] The manual cycle (read traces, hypothesize, rewrite, spot-test, ship) is non-convergent — each fix can regress another cohort. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:16-17] Even science teams and centralized benchmarks are cadence-mismatched: weekly or monthly cycles versus daily drift. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:16-17] Optimization must match drift's tempo, and only automation affords it. The pieces existed (eval scores, trace dives, config updates); the developer ceased to be the connective "performance engine". ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:17-18]

### The loop as a three-stage control system

Stage one — generation: the Recommendations API reads a trace Log group; the operator picks a reward signal (built-in or custom evaluator) and a target (system prompt or tool descriptions); the service reflects and proposes changes, sharpening descriptions without touching implementations. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:22-23] Stage two — offline validation: the change ships as a configuration bundle, an immutable versioned snapshot (model ID, prompt, tool descriptions) keyed by runtime ARN; the agent reads it via the SDK, so swaps are config changes, not code changes. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:24-25] Batch evaluation runs the bundle against a curated dataset, comparing aggregate scores to baseline; teams wire it into CI/CD so nothing ships without passing known-good cases. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:24-25] The trace substrate is OpenTelemetry-compatible capture of every model call, tool invocation, and reasoning step — the telemetry-first layering of [[concepts/llm-observability-4-layer-model|LLM observability models]]; no traces, no raw material. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:22-22] Stage three — online validation: AgentCore Gateway splits live traffic between control and treatment (bundles on one runtime for config-only changes; separate targets for code changes), scoring each session with confidence intervals and p-values; promotion is explicit; rollback is cheap — pausing the test reverts the agent. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:26-26]

### Evidence, compounding, and boundary conditions

The performance claims are testimonial, not benchmarked: NTT DATA — weeks of manual prompt tuning became rapid repeatable cycles; NRI — each winning configuration becomes the next cycle's baseline, so improvement "compounds". ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:19-19] ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:27-27] Compounding is the thesis: each validated promotion enriches the trace corpus and baseline that feeds the next recommendation. Boundary conditions: preview scope is system prompts and tool descriptions only, on AgentCore Runtime with Observability and Evaluations, in Evaluations-available regions. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:34-34] The preview is developer-triggered (when to generate, which evaluator, whether to promote) — a powered crank, not yet a self-spinning wheel. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:29-29] Core risk: recommendations optimize exactly the named evaluator, so a mis-specified signal gets efficiently optimized against (Goodhart); the roadmap answers with multi-evaluator weighting. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:23-23] The Market Trends Agent makes failure modes concrete: advice ignoring a broker's stated strategy, wrong tool selection across sectors — defects manual review catches only at high human cost. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:31-32]

### Trajectory: from powered crank to autonomous flywheel

The roadmap adds four autonomy increments: multi-evaluator recommendations with surfaced trade-offs; the optimization surface extending to skills, proposed or refined from production usage; trace clustering of failures into patterns addressed before they multiply; alarms launching recommendation-plus-validation when an evaluator drops below threshold, into a review queue. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:29-29] The division of labor is constant — the system does detection, proposal, statistical validation; the human retains ship authority. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:29-29] The offline gate productionizes [[concepts/evaluation-harness-design|evaluation harness design]] — curated cases, aggregate scoring, pass/fail before release — in a change-agnostic envelope: the model-upgrade example was chosen because the pattern is identical for prompt refactors, tool-set updates, and framework upgrades. ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md:21-21]


## 实践启示

**建立系统化的评估体系**：在引入 AgentCore 之前，团队应首先明确自己的 reward signal——即衡量 agent 质量的核心指标。AgentCore 支持内置 evaluator（目标成功率、工具选择准确性、有用性、安全性）和自定义 LLM-as-judge 评分体系。建议从一开始就定义好评估维度并建立 ground-truth 对比基准，这将直接影响后续 Recommendations 的优化方向。没有清晰的评估标准，数据驱动的优化无从谈起。 ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]

**从小处着手，逐步扩大闭环**：初次使用 AgentCore 时，建议选择特定的、高价值的场景作为切入点。例如选择"模型升级"场景作为第一个完整的优化循环——因为这类变更相对清晰且影响可量化。通过 Market Trends Agent 示例验证完整流程：生成推荐发现 agent 在个性化建议或跨部门工具选择上的不足，将变更打包为配置 bundle，通过 Batch Evaluation 验证修复效果，最终通过 A/B Testing 在真实 broker 会话中确认统计显著的改进后再推广到全量生产流量。 ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]

**将质量验证嵌入 CI/CD 流程**：Batch Evaluation 的关键价值在于回归测试——确保每次配置变更不会破坏已有的已知良好用例。建议将 Batch Evaluation 集成到 CI/CD 流水线中，任何配置 bundle 在到达生产环境前都必须通过预设测试集的质量门槛。这种"门禁"机制可以有效防止负向优化累积，让团队在保持迭代速度的同时不牺牲质量稳定性。 ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]

**设计有效的 A/B 测试策略**：在线上进行 A/B 测试时，需要合理配置流量分割比例以在统计显著性和业务风险之间取得平衡。NTT DATA 和 Nomura Research Institute 的实践表明，通过从生产 trace 数据中导出改进建议，再用 A/B 测试验证其实际影响，可以在保证准确性和有效性的前提下实现规模化的高效改进。建议在测试初期采用较小流量比例（如 5-10%），待积累足够数据后再做出统计显著的判断。 ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]

## 相关实体
- [[entities/sap-intelligent-procurement-assistant-solution]]
- [[entities/using-amazon-bedrock-agentcore-openclaw-multi-5]]
- [[entities/introducing-os-level-actions-in-amazon-bedrock-agentcore-browser]]
- [[concepts/harness-engineering-framework]]
- [[entities/agent-harness-12-components-7-decisions]]
- [[moc/prompt-engineering-guide|MOC]]

→ [[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel|原文存档]] ^[raw/articles/aws-bedrock-agentcore-quality-optimization-flywheel.md]
