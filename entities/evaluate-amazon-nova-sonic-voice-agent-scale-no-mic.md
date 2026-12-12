---

title: "Evaluate your Amazon Nova Sonic voice agent at scale, no microphone required"
created: 2026-06-09
updated: 2026-12-11
type: entity
tags: [aws, nova-sonic, voice-agent, evaluation, speech-to-speech]
sources: [raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr]
review_value: 7
review_confidence: 7
review_stars: 4
confidence: 0.75
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# Evaluate your Amazon Nova Sonic voice agent at scale, no microphone required

> **Source archive**: [[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr|原文存档]] ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

## Evaluate your Amazon Nova Sonic voice agent at scale, no microphone required

Voice agents are transforming how businesses interact with customers, handling appointment bookings, order inquiries, account management, and more through natural spoken conversation. But as these agents grow more capable, a fundamental challenge emerges: how do you test them? ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

Unlike text-based chatbots where you can script inputs and assert outputs, voice agents operate in a fundamentally different paradigm. They stream audio bidirectionally, respond non-deterministically, maintain context across multi-turn conversations, and use tools in real time. The only way most teams test today is to have someone physically talk to the system and listen to what comes back. That’s slow, inconsistent, and doesn’t scale. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

This testing gap creates two critical problems for teams building voice applications: ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

  1. **Iterating system prompts and tool configurations is painfully slow.** Every time you tweak a prompt or adjust tool definitions to improve accuracy, you need to manually re-test dozens of conversation scenarios to see if things got better or worse. Without automated feedback, prompt engineering becomes guesswork. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
  2. **There’s no reliable evaluation framework for voice agent quality.** You can’t run a regression suite before deploying a change. You can’t measure whether your agent handles edge cases correctly across hundreds of scenarios. You can’t catch subtle regressions, like the agent suddenly forgetting to confirm a booking, until a real customer hits them. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]



If you have 50 conversation scenarios across 3 user personas, you’re looking at 150 manual tests, each taking several minutes of real-time interaction. Run that after every prompt change and you will burn days on QA. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

In this post, we walk you through the [Nova Sonic Test Harness](<https://github.com/aws-samples/sample-amazon-nova-sonic-eval-harness>), an open source framework that we built to solve both problems. It serves as a rapid iteration tool for tuning system prompts and tool configurations (run a conversation, see results, adjust, repeat) and as a comprehensive evaluation framework for validating voice agent quality at scale. It runs complete multi-turn conversations with [Amazon Nova Sonic](<https://docs.aws.amazon.com/nova/latest/userguide/speech.html>) automatically, evaluates them using LLM-as-judge techniques, and can even detect cases where the model’s audio output doesn’t match its text output (audio hallucinations). No microphone required. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

## Why speech-to-speech testing is different

If you’ve tested text-based large language models (LLMs) before, you might wonder why you can’t just adapt those tools. Here’s what makes voice agent testing fundamentally harder: ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

**Bidirectional streaming.** Speech-to-speech models don’t use request-response. They maintain a persistent, full-duplex connection where audio and text flow in both directions simultaneously. Standard HTTP testing tools can’t interact with this protocol. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

**Non-deterministic responses.** Ask the same question twice and you will get different wording, different audio timing, even different tool call ordering. You can’t write assertions like “expect exact string X.” ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

**Multi-turn context.** A single turn tells you almost nothing. The interesting behavior happens across turns: does the model remember what the caller said earlier? Does it follow up appropriately? Does it know when the conversation is done? ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

**Audio-text divergence.** Speech-to-speech models produce text and audio at the same time, and they can say different things. The text might read “3:00 PM” while the audio says “3:30 PM.” You can’t catch this by reading transcripts alone. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

**Session limits.** Connections time out after about 8 minutes. If your test conversation is longer, you must handle reconnection and history replay. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

The test harness handles all of these. Let’s look at how it works. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

## How the test harness works

At a high level, the harness does four things: it configures a test scenario, runs a full conversation with Nova Sonic, evaluates the result, and produces a report. The entire pipeline runs unattended. You define the scenario in a JSON file and come back to the results. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

_Figure 1: Architecture overview. The test harness coordinates a user simulator, Nova Sonic, and an LLM judge across AWS services._ ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

Let’s walk through each phase. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

### Defining a test scenario

Every test starts with a JSON configuration file. Think of it as describing a conversation scenario: who is Nova Sonic pretending to be, who is the caller, what tools are available, and what does “success” look like? ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

Here’s a real example, testing an appointment booking agent: ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]


    { ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "test_name": "healthcare_appointment_booking", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "sonic_system_prompt": "You are the receptionist at Dr. Smith's office...", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "sonic_voice_id": "tiffany", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "sonic_tool_config": { ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
            "tools": [{"toolSpec": {"name": "checkAvailability", "..."}}] ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        }, ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "user_model_id": "claude-haiku", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "user_system_prompt": "You are a patient calling to book an appointment...", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "max_turns": 8, ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "auto_evaluate": true, ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        "evaluation_criteria": { ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
            "user_goal": "Book an appointment for next Tuesday", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
            "evaluation_aspects": ["Goal Achievement", "Response Accuracy", "Tool Usage", "Conversation Flow"], ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
            "rubrics": { ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
                "Goal Achievement": [ ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
                    "Did the agent confirm a specific date and time?", ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
                    "Did the agent collect the patient name?" ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
                ] ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
            } ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
        } ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]
    } ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

The key insight is that you’re defining _goals_ and _evaluation criteria_ , not expected outputs. Because Nova Sonic responds differently every time, we evaluate against rubrics rather than checking for exact strings. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]

A model registry (`models.yaml`) maps short aliases like `claude-haiku` to full Amazon Bedrock model IDs, so configurations don’t break when model versions change. ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:82-82]

## 深度分析

1. **语音测试与文本 LLM 测试有根本性差异**。语音到语音模型测试无法复用传统 HTTP 测试工具，核心挑战包括：双向流式传输（全双工连接）、非确定性响应（相同输入产生不同输出）、多轮上下文记忆、以及最危险的音文分歧（Audio-Text Divergence）——模型可能说出与文本输出一致的信息，却说出完全不同的数字或日期 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。这意味着基于断言的文本测试范式完全失效。

2. **LLM-as-Judge 的分层评估架构有效应对非确定性**。Test Harness 采用 Critical / Important / Advisory 三层指标体系，将"Goal Achievement"和"Response Accuracy"设为关键指标——必须全部通过才能得到 PASS 结论，而"Voice Formatting"等建议级指标仅作报告用途 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。这种设计在保证核心质量判断的同时，为非确定性响应提供了合理的评估弹性空间。

3. **SessionContinuationManager 将复杂的长对话处理透明化**。Nova Sonic 的 ~8 分钟连接超时是一个容易被测试编写者忽视的细节。Test Harness 在第 6 分钟自动创建新会话并重放历史上下文，测试场景代码无需感知这一过程 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。这是框架封装复杂性的典范案例。

4. **Audio Hallucination 检测需要多服务链式调用**。检测音文分歧涉及 S3 上传音频 → Amazon Transcribe 转录 → LLM 比对文本输出与实际语音内容三个步骤 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。虽然链路较长，但在医疗、金融等传达具体事实（时间、价格、药物名称）的场景中，发现一次 hallucination 就可能防止一次用户损失。

5. **输入模式选择本质上是一种测试经济学决策**。Text（最快，支持最高并行度）、Polly TTS（测试完整 ASR  pipeline）、Scripted（精确可重现）、Dataset-driven（大规模基准评估）四种模式覆盖了从快速迭代到合规验证的完整测试生命周期 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。

### 裁决机制的精密度：从六项指标到可定位的失败归因

LLM judge 与测试配置完全隔离：只看到对话记录和评价标准，防止评测偏置 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:110-110]。六项内置指标分 Critical / Important / Advisory 三层（Goal Achievement、Response Accuracy / Tool Usage、Conversation Flow、System Prompt Compliance / Voice Formatting），判定逻辑由层级决定：两条 Critical 必须全部通过才判整体 PASS，Important 计入 pass rate，Advisory 只报告不影响结论 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:114-125]。每个指标由多条 rubric 问题构成，判定为严格 YES/NO，全部问题通过指标才算通过——失败可定位到具体问题并直接读取 judge 推理 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:127-127]。

### 对话循环的工程细节：两阶段文本流与内联工具调用

单轮循环内：LLM 用户模拟器读取目前对话并保持人设生成下一句（例如不耐烦的客户），消息以文本事件或 Polly 合成音频进入 Nova Sonic（后者覆盖完整语音识别管线），返回的文本、音频与工具调用经响应式流异步处理 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:93-95]。回合结束判定靠两阶段文本机制——speculative 块全部定稿即完成，比静音检测或超时推断更可靠 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:96-96]；工具调用在流内执行并回传，连接不断开，文本、音频 WAV、工具调用与计时元数据全部落盘 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:97-98]。这一设计是评测框架方法在语音领域的具体化（参见 [[concepts/evaluation-harness-design]]）。

### 长会话续接的时间预算

约 8 分钟的连接超时给长对话测试设定硬性约束。SessionContinuationManager 监控连接年龄，默认在第 6 分钟（早于超时阈值）创建新会话并重放对话历史，测试场景代码对此完全无感 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:106-106]。跨会话多轮记忆仍可完整评测，但历史由框架二次注入——解读多轮一致性时应意识到上下文重建机制本身是测试基础设施的一部分。

### 音文分歧的三级判定

检测链路（音频上传 S3 → Transcribe 转录 → LLM 比对 → 差异分类）之后，每一轮得到三值裁决 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:145-148]：CONSISTENT（只有填充词或无差异）、MINOR_DIFFERENCES（同义改写）、HALLUCINATION（文本与音频间数字、日期、名称或主张的事实性分歧）^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:152-156]。该分级把无害口语变体与事实性错误分开，避免误报正常口语化表达；在预约时间、价格、电话号码、药物名称、确认码等事实承载场景，只有 HALLUCINATION 级别直接对应潜在用户损失 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:160-160]。

### 规模化评测的统计纪律

部署前须跨场景、跨人设、跨对话路径重复运行以对冲非确定性 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:164-164]。batch runner 把这条纪律参数化：--scenarios-dir 并行运行整组场景、--repeat 10 重复测方差、--dataset 一次加载 100 条评估数据 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:171-178]；批次后仪表盘给出 pass rate、per-metric 分解、co-failure 相关性与两次 run 的并排对比，prompt 改动的改善与回归一目了然 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:182-182]。输入模式补充统计视角：Text 最快且并行度最高，Scripted 以相同输入保证回归可复现，Polly 覆盖含 ASR 误识别的真实音频路径 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:195-195]，与通用智能体评估基准框架同构（参见 [[concepts/agent-evaluation-benchmark-frameworks]]）。

## 实践启示

1. **生产级语音代理必须启用 Audio Hallucination 检测**。在医疗预约、银行转账、订单确认等场景中，一次数字/日期/名称的音文分歧可直接导致用户损失。该功能依赖 Amazon S3 + Amazon Transcribe + LLM 三步链路，建议在上线前作为必选评估项纳入 CI pipeline ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。

2. **为垂类场景构建自定义 Rubric 是评估质量的关键差异化**。内置六指标体系是通用基准，但医疗场景需验证保险信息、银行场景需验证转账金额确认步骤。自定义 Rubric 问题可精确捕获领域特定的质量缺陷 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。

3. **使用内置 Scenario Pack 快速建立评估基线**。框架提供 12 个医疗场景、8 个银行场景、5 个客服场景开箱即用。在自建场景之前，先用这些预制场景建立 pass rate 基线，能快速发现 Nova Sonic 在特定领域的系统性弱点 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md:179-179]。

4. **将 Test Harness 集成到 CI/CD 的质量门禁**。PASS/FAIL 二值输出和 numeric pass rate 设计可直接作为自动化部署条件。对每次 prompt 或 tool config 的变更跑一遍 batch eval，可在上线前捕获回归性问题 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。

5. **单次测试结果不足以代表质量——对关键场景使用 `--repeat N` 测量方差**。由于 Nova Sonic 响应具有非确定性，单次运行结果可能存在偶然性。建议对核心场景至少重复 3-5 次，观察 pass rate 稳定性后再判断变更质量 ^[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr.md]。

## 相关实体
- [[entities/real-time-voice-agents-with-stream-vision-agents-and-amazon-nova-2-sonic]]
- [[entities/scalable-voice-agent-design-with-amazon-nova-sonic-multi-agent-tools-and-session]]
- [[entities/build-real-time-voice-streaming-with-amazon-nova-sonic-and-webrtc]]
- [[entities/restrict-access-to-sensitive-documents-in-your-amazon-quick-knowledge-bases-for-]]
- [[entities/bedrock-agentcore-coding-agent-hosting]]
- [[moc/evaluation-benchmarks-extended|MOC]]

→ [[raw/articles/evaluate-your-amazon-nova-sonic-voice-agent-at-scale-no-micr|原文存档]]
