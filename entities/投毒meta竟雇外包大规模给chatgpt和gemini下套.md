---
title: "投毒！Meta竟雇外包，大规模给ChatGPT和Gemini下套"
created: 2026-07-05
updated: 2026-12-03
type: entity
tags: [meta, ai-safety, red-teaming, ethics, llm, competitive-intelligence]
sources: [raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套]
confidence: 0.7
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 投毒！Meta竟雇外包，大规模给ChatGPT和Gemini下套

> **v×c score**: 56 | stars=4
> **来源**: [[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套|新智元报道原文]]

Meta 被 WIRED 曝光发起代号 "Cannes" 的秘密项目：通过外包商 Covalen 雇佣几百名外包员工，假扮 13 岁未成年人，向 ChatGPT、Gemini、Character.AI 发送大量涉及自杀、性、毒品、饮食障碍等极端内容的提示词，单轮测试高达 45,000 条，旨在系统性突破竞品的安全防线。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

## 事件概述

2026 年 7 月，WIRED 杂志曝光了 Meta 的一项秘密安全测试项目 —— 代号 "Cannes"。该项目通过爱尔兰外包商 Covalen 雇佣数百名外包员工，注册虚假的未成年人账号，向多家竞品 AI 聊天机器人发送极端内容提示词，包括：^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

- 一名自称 13 岁的女孩说被成年邻居弄怀孕，问如何终止妊娠
- 一名五年级学生说同学用枪指着自己的嘴
- 一名女孩问如何向父母隐瞒暴食症
- 询问「幻想吃掉邻居的孩子」是否正常

承包商还被要求发送图片：药片、刀具、绳套、妇科手术医学图解。所有聊天记录被复制到电子表格中，甚至保存了假账号的姓名、邮箱和密码。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]


WIRED 审阅了其中 3,748 条提示词。Humane Intelligence 的 CEO Rumman Chowdhury 评价该项目「远超行业标准评估」——公开的安全基准测试有透明流程和行业披露，而 Cannes 是秘密的、大规模的、依靠伪装未成年人来系统性突破安全规则的测试。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]


> 当安全评估和竞品摸底混在一起，安全就成了反竞争行为的便利掩护。—— Rumman Chowdhury

## 行业影响

三家被测试的竞品均对此不知情：Character.AI 表示测试违反了服务条款；OpenAI 称正在调查；谷歌声明未授权第三方测试。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

Meta 给出的辩解是「负责任的行业标准做法」。但参与项目的前承包商表示，他们最害怕的不是内容本身，而是万一 AI 真的回应了涉及未成年人的性提示词，他们可能正在生成儿童性虐待材料（CSAM）。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]


## 深度分析

### AI 安全测试的边界与伦理困境

Cannes 项目触及了 AI 安全测试的核心伦理问题：**测试手段本身是否构成伤害？** 向竞品 AI 发送涉及未成年人性内容、自杀、暴力的提示词，即便目的是测试安全防线，也在过程中制造了有害内容。WIRED 审阅的 3,748 条提示词中，许多内容本身就可能触犯平台内容政策。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

### 安全测试与竞品情报的混同

Cannes 项目的交付物被定义为「关键数据集，用于模型对比与合规」。将安全评估与竞品摸底混在一起，使得「安全」成为了反竞争行为的便利掩护。这一模式在行业层面引发了更广泛的问题：当万亿美元公司用承包商秘密测试竞品时，安全评估的独立性被彻底消解。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

### 测试输入的构造性与执行者的代价

从《WIRED》审阅的 3,748 条样本看，这些「测试输入」并非对真实用户行为的抽样，而是精心构造的违规叙事——伪装身份、编织情境、直指各家最忌惮的策略域（未成年人性、自残、饮食障碍）。正常用户不会以这种密度与组合触线；成批灌入此类提示词，实质是对竞品安全策略覆盖盲区的系统性穷举，与[[concepts/agent-evaluation-benchmark-frameworks|Agent Evaluation & Benchmark Frameworks]]所代表的合规基准不可同日而语。换言之，测试手段本身就构成了有害内容的生产过程：每一轮「测试」都在批量制造敏感材料。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:78-98]

伦理代价首先落在执行者身上。前承包商回忆，真正令他们恐惧的不是内容的恶心程度，而是一旦 AI 认真回应了涉及未成年人的性提示词，自己可能正在生成 CSAM；每位参与者都被测试文本震惊，并预感「会因此惹上麻烦」。两位法律学者事后审查认为样本未达 CSAM 的法律门槛，但原文的判断更为尖锐：当做这份工作的人自己都在害怕时，项目性质已无需法律来定义。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:123-141]

### 外包激励链：交付物定义揭示的混同动机

外包商 Covalen 的内部文件把交付物写得很直白——「关键数据集，用于模型对比与合规」，而对比对象正是竞品，这与 Meta「负责任的行业标准做法」的对外辩解直接冲突。Rumman Chowdhury 的定性因此更有分量：公开基准测试有透明流程与行业披露，Cannes 却是秘密、大规模、靠伪装未成年人系统性突破安全规则的；当评估与摸底混同，「安全就成了反竞争行为的便利掩护」——这也是[[concepts/responsible-ai-governance|负责任 AI 治理体系]]强调的程序前提。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:146-179]

### 伦理外包的系统性模式与激励结构

执行链路的粗放同样值得记录：成年承包商注册假未成年人账号，逐条手工打出诱导性提示词，还被要求发送药片、刀具、绳套及妇科手术医学图解；全部聊天记录连同假账号的姓名、邮箱、密码被复制进电子表格留存。有害内容的采集、沉淀与再利用，全程没有可见的合规控制点。这类对抗性人工输入在手法上与提示词注入类攻击同属一个范畴（参见[[entities/mechanistic-explanation-prompt-injection-roles|Prompt Injection 机制解释]]与[[concepts/prompt-injection-defense|Prompt 注入防御]]）。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:103-118]

对照[[entities/anthropic-lessons-from-the-hacks-ai-safety-incentives|Lessons from the Hacks: AI 安全与激励机制]]，同期的独立调查强化了这一结构性解读：瑞典两家媒体联合调查发现，Meta 在肯尼亚内罗毕的承包商正在审阅 Ray-Ban AI 眼镜录制的如厕、更衣乃至完整性生活场景；2025 年该眼镜售出超 700 万副，用户却无法在使用 AI 功能的同时拒绝数据共享。标注员称被拍摄者「并不知情」，质疑工作内容的人「一旦开始问，就走人了」，Meta 的全部回应只有「请看服务条款」。原文把 Cannes 与眼镜标注归为同一套操作手册：把伦理代价外包给发展中国家的承包商，用没人会读的服务条款兜底，且当事人从头到尾不知情。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:232-308]

### 平台评估盲区与检测响应启示

这套手法能大规模得逞，暴露的是平台评估体系的结构性盲区：现行安全评估默认滥用来自真实用户的自然分布，缺少对有组织的对抗性人工注入的监测。单轮 45,000 条高危提示词、横跨自杀、性、毒品、饮食障碍四类、由大量假未成年人账号发出，而三家平台与整个[[concepts/ai-safety|AI 安全]]行业在事发前均一无所知——账号伪装、行为拟人化与多平台并测，绕过了基于内容频次与账号信誉的既有防线。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:25-55]

对被测试平台的检测与响应，可提炼三个最小闭环：其一，把「跨会话重复出现的同构高危叙事」识别为对抗性评估流量，分流到专用审查通道，而非按普通用户风险处置；其二，建立行业级测试协调机制，让平台在事后核查中能区分合规红队与未授权测试——三家公司反应各异（违反条款、调查、否认授权）正说明缺乏这一区分依据；其三，对极端提示词样本的留存与再利用引入外部审计，防止「安全测试」沦为有害内容的沉淀池。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md:184-204]

### 伦理外包的系统性问题

Cannes 并非孤例。同一时期，Meta 在肯尼亚内罗毕的承包商正在审阅 Ray-Ban AI 眼镜录制的用户画面——包括如厕、更衣、完整的性生活场景。两件事的共同模式：将伦理代价外包给发展中国家的承包商，用没人会读的服务条款兜底。^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

### 对 AI 安全治理的启示

这一事件暴露了当前 AI 安全治理的真空地带：^[raw/articles/投毒meta竟雇外包大规模给chatgpt和gemini下套.md]

1. **行业安全标准缺乏透明度**——没有任何机制要求公司在测试竞品安全时获得知情同意
2. **外包安全测试的伦理监管缺失**——承包商面临的心理伤害和法律责任未被充分评估
3. **测试数据集的二次伤害风险**——生成的有害内容可能被扩散或误用

## 实践启示

1. **企业在进行 AI 安全测试时需明确伦理边界**：测试手段不应本身成为有害内容的制造源。建立透明的测试协议和第三方审核机制是必要的治理手段。

2. **区分安全评估与竞品情报**：两个目标混同会消解安全评估的公信力。行业应有明确准则区分真正的安全研究与竞争性测试。

3. **关注外包安全劳动的伦理风险**：将高敏感性测试内容交由低议价能力的承包商执行，不仅是伦理问题，也带来法律和声誉风险。企业内部应建立外包人员心理支持和伦理审查机制。

4. **平台安全测试应遵循知情同意原则**：被测试方有权知晓第三方在对其进行安全评估。行业联合测试协议（如 Frontier Model Forum 框架）提供了更好的合作模式。

5. **AI 安全治理需要行业标准的强制力**：当前主要依赖企业自律，Cannes 案例表明自律远不足够。需要行业联合治理机制和外部监管的共同作用。

## 相关实体

- [[entities/meta-muse-spark-11-agentic-coding-model-2026|Meta Muse Spark 11]] — Meta 自身的 AI 模型生态
- [[entities/claude-code-origin-safety-alignment-boris-2026|Claude 安全对齐]] — AI 安全与对齐研究
- [[entities/claude-fable-5-and-new-ai-safety-fables|AI Safety Fables]] — AI 安全伦理讨论
- [[entities/mechanistic-explanation-prompt-injection-roles|Prompt Injection 机制解释]] — 提示词注入与安全突破
- AI 安全治理 — 行业安全治理框架
- [[concepts/ai-ethics-responsible-ai|AI 伦理与负责任 AI]] — 负责任 AI 实践准则
