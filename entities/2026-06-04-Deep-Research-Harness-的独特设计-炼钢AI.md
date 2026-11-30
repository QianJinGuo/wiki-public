---
title: "1.前言"
created: 2026-08-01
updated: 2026-11-30
type: entity
tags: ['raw', 'article']
sources: [raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---
# Deep Research Harness 的独特设计
> -> [[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md|原文存档]]

## 摘要

炼钢AI 公众号深度解析 MiroFlow（MiroThinker 产品背后的 deep research agent 脚手架）的独特设计，与 Claude Code 这类 code agent 脚手架逐项对比。文章先指出两类任务的本质差异：code 目标清晰可验证、操作本地文件系统、5–50 个工具调用、错误成本高；deep research 目标模糊、操作不可控外部世界、可能需要几百轮操作、错误几乎无副作用但需要更强容错。MiroFlow 的关键设计包括：当天日期硬编码进 system prompt（避免模型按训练 cutoff 判断"今年"写出诡异 query）、强制每次 response 只返回一个工具调用（与 Claude Code 鼓励并行调用相反，因为 deep research 的工具调用之间有强依赖，必须把每步中间结果纳入推理）^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md]

工具层：MiroFlow 不用原生 function call，而是在 system prompt 写死 XML 格式、客户端正则解析——这是为自训练模型 MiroThinker（基于 Qwen 后训练）做的协议 co-design，对 GPT/Claude 等通用模型不友好；全工具依托 MCP server（仅 6 类十来个工具 vs Claude Code 40 多个），走"少而重"路线（一次 google_search 拉 10 条结构化结果、scrape_website 用 Jina Reader 转整页 markdown）。agent loop 前后各有独特处理：开头用强模型分析题面陷阱（把"理解题"与"解题"解耦，题面误读是 deep research 最廉价又最致命的失败模式），结尾用两次 LLM 调用把总结编译成评测格式（先判 number/date/time/string 类型再套格式 prompt）。context 管理采用"仅保留最近工具结果 + 占位符替换"（默认关闭 keep_tool_result=-1，为 32K 小模型服务）和 summary 阶段 retry-and-rollback（优先删最近的死循环挣扎 turn）；sub agent 模式下 main agent 仅保留 reasoning 工具，context 增长按子任务数而非工具调用数线性 ^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md]

## 关键要点

- 工具调用本质是 prompt-based：所谓结构化 dict 会被 provider 序列化进 chat template，模型输出的特殊 token 字符串由服务端解析——MiroFlow 干脆绕开原生协议，在用户控制的 system prompt 里写死 XML 格式。
- 六类 MCP 工具：searching（google_search/wiki/存档网页/scrape）、reading（markitdown 转 markdown）、code（E2B 沙箱 + 长存活 Jupyter Kernel，变量跨轮次存续）、image-video、audio（Whisper 转写）、reasoning（外包给 o3/Claude extended thinking）。
- search_archived_webpage 基于 Wayback Machine 查历史快照——查"2018 年 Q3 财报数字"这类已下架内容的关键能力，Claude Code 没有。
- 评测公平性问题：MiroFlow 论文中 "MiroThinker 打过 Claude" 严格说只证明"自家训练 + 框架联合设计在自家协议下胜出"，公平比较需给每个模型配其最擅长的脚手架协议（co-design 系统）。
- 工程哲学：给 main agent loop model 减负——格式约束、题面分析、最终答案编译都剥离给外部 LLM 调用兜底，让小模型只负责"工具调用 + 信息整合"。

## 深度分析

### 任务差异是一切设计决策的源头

文章的方法论价值在于先把两类任务的差异摆清再谈设计：code 任务目标清晰可验证、操作可控的本地文件系统、5–50 次工具调用即可完成、出错直接破坏工程；deep research 任务目标模糊、操作不可控的外部世界、可能需要几百轮操作、单步错误几乎无副作用^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:20-34]。这组差异逐项映射为脚手架取舍：code agent 需要几十个细粒度工具、权限系统与并行调用；deep research 脚手架则需要强容错重试、重结果工具与串行推理^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:16-19]。对照 wiki 已有的 [[concepts/tool-use-patterns-ai-agents|Agent 工具使用模式]]，本文补上了"任务性质决定工具形态"这一维度——MiroFlow 与 Claude Code 的分野不是工程水平差异，而是任务函数不同。

### prompt-based 工具调用与模型-框架 co-design

MiroFlow 最反常识的决定是弃用原生 function call：模型从头到尾只看 token 序列，所谓结构化 dict 会被 provider 序列化进自家 chat template，所有工具调用本质上都是 prompt-based^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:108]。MiroFlow 把工具描述直接写进用户可控的 system prompt，要求模型输出自定义 XML、由客户端正则解析^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:110-149]。这与任务性质无关、与产品生态有关：配套自训练的 MiroThinker（基于 Qwen 后训练）按这套 XML 训练，天然 in-distribution；GPT/Claude 等通用模型没在这个格式上训练过，只能完全依赖 in-context learning^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:151]。由此引出本文最锋利的评测批判：论文中"MiroThinker 打过 Claude"严格说只证明自家训练+框架联合设计在自家协议下胜出；公平比较需给每个模型配其最擅长的协议并单独调参，等于维护三套完整脚手架——模型训练与脚手架设计是 co-design 系统^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:153]。这一结论与 [[entities/miroflow-deep-research-agent-harness-mirothinker|MiroFlow 脚手架实体]] 互为印证。

### 少而重的工具集：按调用边际成本设计

工具集仅 6 类、十来个工具，全部依托 MCP server 打包成"独立可执行的子系统"——因为 deep research 的工具本来就是网络服务/沙箱（Serper、Jina Reader、E2B、o3 reasoning），包成 MCP server 等于显式化既有子系统边界，几乎没有额外开销^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:157-159]。"少而重"的关键是调用的边际成本：google_search 一次几百 ms、scrape_website 走 Jina Reader 常 3–10s，再加配额限流的不确定性，所以一次拉 10 条结构化结果、一整页 markdown，让模型在响应里慢慢消化^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:189]。值得记录的工具细节：google_search 用 tbs 参数按时间过滤，避免旧预印本淹没"最近一年"类 query^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:195]；search_archived_webpage 依托 Wayback Machine 查历史快照，找回已下架的财报类内容，这是 Claude Code 没有的能力^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:210]；E2B 沙箱挂长期存活的 Jupyter Kernel，变量与 import 跨轮次存续^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:216-220]。沙箱路线呼应 [[concepts/agent-sandbox|Agent 沙箱]]，成本视角见 [[concepts/context-window-economics|Context 窗口经济学]]。

### 前后处理与 context 管理：给主模型减负

agent loop 之前用强模型分析题面陷阱、作为提示而非结论拼进 user message——题面误读是 deep research 最廉价又最致命的失败模式，在开头做最大幅度防御最划算；且刻意不输出计划，因为计划会随搜到的新信息不断重写，而"题面陷阱"是不变量^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:242-260]。loop 结束后用两次独立 LLM 调用把总结编译成评测格式：先判 number/date/time/string 四类型，再按类型套精确到"$100 必须输出 100"的格式 prompt，体现"给 main agent loop model 减负"的工程哲学^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:264-270]。context 管理上，仅保留首条 user 消息加最近 N 条工具结果，中间替换为占位符——且因 messages API 强校验 tool_use/tool_result 配对，只能替换 content、不能删消息，是协议层面的工程妥协^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:274-300]。这套裁剪默认关闭（keep_tool_result=-1，主用 200K context 的 Claude-3.7 打榜不会爆），真正派上用场的是接 32K 本地小模型的场景^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:302]。summary 阶段超长则从最近的 turn 优先回滚删除，赌的是"最近的 turn 统计上更可能是死循环挣扎的产物"^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:304-312]。sub agent 模式下 main agent 仅保留 reasoning 工具，context 增长按子任务数而非工具调用数线性，与 [[concepts/subagent-spawning-pattern|Sub-agent 派生模式]] 和 [[concepts/multi-agent-context-isolation|多 Agent 上下文隔离]] 直接对应^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:314-330]。

## 实践启示

1. 深研究脚手架慎用并行工具调用：调用间强依赖（第二次 search 的 query 取决于第一次的结果），强制 one-tool-per-message 才能把每步中间结果纳入推理^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:49-50]。
2. 把当天日期硬编码进 system prompt：不注入真实日期，模型按训练 cutoff 判断"今年"会写出诡异 query——低成本高收益的细节^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:44-46]。
3. 把"理解题"与"解题"解耦：强推理模型负责题面分析与复杂推理，专门训练的轻量模型负责工具执行，大幅降低整体成本；reasoning 工具是同一哲学的延伸^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:248-252]。
4. 工具成本决定工具粒度：调用昂贵时"一次拉大量结构化结果"优于"多次轻量调用"；调用近乎免费时（本地 Read）则相反^[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md:189]。
5. 评测结论先问协议归属：跨脚手架比较分数前，确认每个模型是否配了其最适配的协议与脚手架，否则比较的是 co-design 系统而非模型本身能力。
6. context 裁剪要尊重 API 协议约束：tool_use/tool_result 强配对意味着只能替换 content、不能删消息；裁剪机制按模型 context 大小选择性开启，并下放给 summary 阶段做 retry-and-rollback 兜底。

## 来源

- 原文: [[raw/articles/2026-06-04-Deep-Research-Harness-的独特设计-炼钢AI.md|1.前言]]
