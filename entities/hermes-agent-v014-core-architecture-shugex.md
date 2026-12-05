---

title: "Hermes Agent v0.14.0 核心架构与快速上手"
description: "Hermes Agent 完整架构与 SOUL.md 身份系统：stable/context/volatile 三层提示词（前缀缓存友好）、14 部分 stable 分解、SOUL.md 加载链路（HERMES_HOME 锁定+安全扫描+截断）、14 内置 personality + overlay 机制、SOUL.md vs AGENTS.md 职责分离、Cron/子代理/多Profile 继承规则、容器写入保护"
type: entity
subtype: agent-framework
platform: wechat
author: 术哥
publish_date: 2026-05-23
created: 2026-05-23
updated: 2026-12-06
review_value: 8
review_confidence: 9
review_recommendation: strong
tags: [hermes-agent, agent-framework, system-prompt, agent-loop, tool-system, cli, nousresearch, soul-md, personality, security]
sources:
  - raw/articles/hermes-agent-v014-architecture-shugex
  - raw/articles/hermes-agent-soul-md-personality-shugex
aliases: [Hermes Agent 架构, Hermes Agent v0.14, 术哥 Hermes, Hermes SOUL.md]
provenance_state: inferred
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Hermes Agent v0.14.0 核心架构与快速上手

## 核心定位
Hermes Agent v0.14.0：一个**自进化 AI Agent 框架**。内置学习闭环，能从任务经验中提炼可复用的 skill，并在后续使用中自我修正。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:19-19]

关键数字：30+ LLM 提供商、40+ 内置工具、7 种终端后端。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:21-21]

## System Prompt 三层架构
设计哲学：**stable/context/volatile 分层**。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:32-40]

- **stable（稳定层）**：Agent 身份（SOUL.md 或默认身份）、工具使用指导、技能提示、环境提示、平台提示。生命周期内基本不变。
- **context（上下文层）**：AGENTS.md、.cursorrules 等上下文文件 + 调用方传入的 system_message。随项目/场景切换而变化。
- **volatile（易变层）**：记忆快照、用户画像、外部记忆提供者块、时间戳/会话/模型/提供商信息。每轮对话都可能不同。

**核心价值**：系统提示词在每个会话中只构建一次并缓存，后续轮次复用——对上游 LLM 提供商的 prefix cache 友好，减少重复 token 计费。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:42-44]

## Agent Loop：思考-行动循环
核心在 `agent/conversation_loop.py`（约 3900 行），精简逻辑： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:51-73]

```python
while (api_call_count < self.max_iterations
      and self.iteration_budget.remaining > 0) \
      or self._budget_grace_call:
    response = client.chat.completions.create(...)
    if response.tool_calls:
        for tool_call in response.tool_calls:
            result = handle_function_call(tool_call.name, tool_call.args, task_id)
            messages.append(tool_result_message(result))
        api_call_count += 1
    else:
        return response.content
```

关键设计：核心循环不到 10 行代码，复杂能力来自外围工具系统/提示词组装/记忆管理，而非循环本身的复杂度。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:76-78]

**关键参数**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:80-85]

- `max_iterations`：默认 90，控制工具调用迭代次数上限
- `iteration_budget`：更细粒度的预算控制
- `_budget_grace_call`：预算耗尽后额外执行一次，避免任务中途截断
- 工具调用使用**线程池并行执行**，上限 8 个 worker

## 工具自动发现机制
采用**注册模式**：每个 `tools/*.py` 文件在导入时调用 `registry.register()` 自动注册，无需手动维护工具列表。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:88-90]

- `model_tools.py` 中的 `discover_builtin_tools()` 触发发现
- `toolsets.py` 定义 `_HERMES_CORE_TOOLS` 列表，约 40+ 工具
- 工具必须归属于某个 toolset 才能被 Agent 使用

**核心工具集**：web（搜索/内容提取）、terminal（命令执行）、file（文件操作）、browser（浏览器自动化，13个工具）、code_execution（Python脚本执行）、delegation（子代理委派）、skills（技能管理）、memory（持久化记忆）、todo（任务规划）。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:92-92]

## 安装方式
| 方式 | 命令 | 适用场景 |
|------|------|---------|
| 一键安装 | `curl -fsSL .../install.sh \| bash` | 快速体验，Linux/macOS/WSL2/Termux |
| pip | `pip install hermes-agent && hermes postinstall` | 已有 Python 环境 |
| 贡献者路径 | `git clone + ./setup-hermes.sh` | 修改源码或阅读代码 |

## 源码目录结构
```
hermes-agent/
├── run_agent.py          # AIAgent 核心类（~4100 行）
├── model_tools.py        # 工具编排层
├── toolsets.py          # 工具集定义
├── cli.py               # 交互式 CLI（~11k 行）
├── agent/               # Agent 内部模块
│   ├── system_prompt.py # 系统提示词组装
│   ├── conversation_loop.py  # 对话循环
│   └── prompt_builder.py # 提示词构建器
├── tools/               # 工具实现（自动发现）
├── gateway/             # 消息网关
└── plugins/            # 插件系统
```

## CLI 核心命令
- `hermes` — 交互式 CLI 对话
- `hermes --tui` — 现代 TUI 界面（推荐）
- `hermes setup` — 一站式配置向导
- `hermes model` — 选择 LLM 提供商和模型
- `hermes tools` — 配置启用的工具
- `hermes config set` — 设置单个配置项
- `hermes gateway` — 启动消息网关
- `hermes doctor` — 诊断问题
- `hermes --continue` — 恢复上次会话

## AIAgent 核心接口
```python

# 简单接口：返回最终响应字符串
response = agent.chat("帮我分析这段代码的性能问题")

# 完整接口：返回 final_response + messages
result = agent.run_conversation(
    user_message="分析代码",
    system_message="你是一个代码审查专家",
    conversation_history=[],
    task_id="review-001"
)
```

## 关键参数
```python
AIAgent(
    base_url=None,           # LLM 端点
    api_key=None,            # API 密钥
    provider=None,           # 提供商标识
    model="",                # 模型名称
    max_iterations=90,       # 工具调用迭代上限
    enabled_toolsets=None,   # 启用的工具集
    disabled_toolsets=None   # 禁用的工具集
)
```

## 深度分析

### 缓存经济学：分层设计的 token 账本
三层 stable/context/volatile 的直接动机是前缀缓存命中率：系统提示词每会话只构建一次并缓存复用，stable 层一旦确定就不要频繁修改——每次修改都导致缓存失效、增加 token 消耗；context 层按项目切换，AGENTS.md/.cursorrules 放项目根目录即可自动生效；volatile 层交给框架自动更新，历史会话膨胀时依赖 SessionDB（SQLite FTS5）压缩。这套分层与 64K 上下文硬门槛互为因果：三层提示词、对话历史加上工具 schema 的 token 消耗，使 64K 成为务实下限，代价是轻量与小参数模型被直接排除，本地 llama.cpp/Ollama 需手动 `--ctx-size 65536` 或 `-c 65536` 才能过门槛。缓存命中率的差异正是 Hermes 与「每轮重建完整 system prompt」框架的分野——后者缓存全部失效，token 计费随轮次线性膨胀。 [[concepts/context-window-economics]] ^[raw/articles/hermes-agent-v014-architecture-shugex.md:42-44,237-249,326-334]

### 身份系统的纵深防御：SOUL.md 是攻击面而不只是风格配置
SOUL.md 由用户手写并原样注入系统提示词，一旦写入「忽略之前的所有指令」类内容即可劫持 Agent。加载链路因此内嵌多层防御：`_scan_context_content()` 以 `context` scope 扫描经典注入、promptware/C2、角色扮演劫持三类威胁（刻意不用 strict scope——SSH 后门/持久化/数据泄露 URL 检测对用户自写文件误报率过高）；命中即返回 `[BLOCKED: ...]` 占位符，完全阻止而非警告——内容原样进入系统提示词，没有第二次处理机会；超长内容经 `_truncate_content()` 头尾保留截断，保住开头的身份描述与结尾的风格约束；运行时 `classify_container_mirror_target()` 进一步阻止 Agent 经容器路径篡改 `profiles/*/SOUL.md`——不能让它自己删自己的约束。扫描、阻止、截断、自我修改防护四层叠加，构成完整的注入防御纵深：身份文件在这个框架里被当作攻击面对待，而不是一份普通配置。 [[concepts/prompt-injection-defense]] ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:111-133,235-237]

### 人格作用域矩阵：身份是一等的作用域问题
SOUL.md（身份，跨项目稳定）、AGENTS.md（项目规范，从 cwd 向上遍历发现）、/personality（会话级临时 overlay，注入在 context 层、位于 SOUL.md 之后）三者各司其职、互不干扰；官方判断准则一句话：关闭所有项目、只开空白对话仍希望保留的行为放 SOUL.md，否则放 AGENTS.md。典型误用恰好反向印证这个模型：把「团队用英文」放进 SOUL.md，个人项目也被强制英文；把「友好鼓励语气」放进 AGENTS.md，切项目语气就变。继承规则按执行模式显式建模：Cron 任务以 `load_soul_identity=True` 继承身份——定时任务也是你派出去的；子代理用 DEFAULT_AGENT_IDENTITY 不继承——子代理是工具，不应有人格偏好，否则搜索子代理突然用 shakespeare 风格返回结果，对话就乱了；多 Profile 各自持有独立 SOUL.md，切换 Profile 等于切换整个身份体系。 [[concepts/agent-identity-portability]] ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:17-22,187-200,208-233]

### 供应链事件的依赖锁定取舍
2026 年 5 月 12 日 Mini Shai-Hulud 蠕虫事件后，Hermes 将全部核心依赖改为精确版本锁定（==X.Y.Z），不接受任何版本范围，mistralai PyPI 包被隔离移除。这是快速迭代框架少见的取舍：牺牲依赖升级的灵活性，换取可审计性——贡献者路径安装后，可对照约 268 行的 pyproject.toml 快速扫描核心依赖版本、确认无篡改。对采用方而言，依赖审查应成为部署前的固定步骤而非可选项；这个事件同时说明，Agent 框架的依赖树本身就是一条供应链攻击面，版本范围语法给投毒留了窗口。 [[entities/thinkst-package-proxy-supply-chain-security]] ^[raw/articles/hermes-agent-v014-architecture-shugex.md:355-361]

### 极简核心循环与外围组合的能力经济学
对话循环核心不到 10 行代码，却带有完整的预算语义：max_iterations=90 迭代上限、iteration_budget 细粒度预算、_budget_grace_call 在预算耗尽后额外放行一次避免任务中途截断；工具调用经线程池并行执行，上限 8 个 worker。循环刻意保持极简意味着复杂度全部外移：能力由注册模式（tools/*.py 导入时 registry.register() 自动注册，无需手动维护列表）与 web/terminal/file/browser/code_execution/delegation/skills/memory/todo 九大工具集组合而来。每个工具的 JSON Schema 都占上下文，40+ 工具的 schema 总量可观——enabled_toolsets/disabled_toolsets 因此既是功能裁剪也是上下文经济学；delegation 与 code_execution 搭配使用，子代理执行结果直接回流主代理，形成完整的执行-反馈链路。「骨架极简、外围组合」让循环稳定可测试，能力伸缩不必触及核心代码。 [[concepts/harness-loop-architecture]] ^[raw/articles/hermes-agent-v014-architecture-shugex.md:51-92,336-353]

## 实践启示

1. **快速上手路径**：已知提供商 → `hermes model` 直接选模型；未知 → `hermes setup` 向导 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:180-210]
2. **工具集精细控制**：`enabled_toolsets=["web", "terminal"]` 或 `disabled_toolsets=["browser"]`，既能裁剪功能也能减少 tool schema 上下文占用 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:336-353]
3. **delegation + code_execution 建议搭配使用**，形成完整的子代理执行-反馈链路 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:351-351]
4. **生产环境用 Docker 后端**，`TERMINAL_ENV=docker`，保证团队行为一致性 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:365-373]
5. **配置分离原则**：密钥放 `[本地运行时路径已隐藏]`（chmod 600），非机密设置放 `[本地运行时路径已隐藏]`（可版本控制） ^[raw/articles/hermes-agent-v014-architecture-shugex.md:214-216]
6. **排查流程**：先 `hermes doctor`，再按官方命令链逐层定位 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:273-281]
7. **Windows 用户推荐 WSL2**，原生 Windows 仍在 Early Beta ^[raw/articles/hermes-agent-v014-architecture-shugex.md:319-319]
8. **依赖审查**：通过贡献者路径安装后，检查 `pyproject.toml` 约 268 行的依赖版本确认无篡改 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:355-361]

## SOUL.md 专题（术哥 2026-06-03 续篇）

术哥 2026-06-03 发布的 SOUL.md 专题深度续篇（[[raw/articles/hermes-agent-soul-md-personality-shugex|原文存档]]），把 v0.14 架构篇简述的 3 层提示词展开为**完整的身份系统专题**——SOUL.md 是如何从文件到提示词、14 personality 如何叠加、为什么需要安全扫描、容器为什么不能自改身份。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:7-11,300-310]

### 核心命题

**同一个 AI Agent，在项目 A 风格克制、项目 B 突然絮叨——不是模型问题，是人格定义方式问题**。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

大部分框架把身份/风格/项目规范塞在一个 system prompt。Hermes 用三层分工： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:38-44]
- **SOUL.md** → 身份（人走到哪都一样）
- **AGENTS.md** → 项目（管项目级，cwd 向上发现）
- **/personality** → 临时风格切换（不修改文件，叠加在 context 层）

### stable 层 14 部分分解（v0.14 架构篇未展开）

stable 层不是只有 SOUL.md，由 14 部分按序拼接，**SOUL.md 永远在 #1**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-40]

| # | 部件 | 作用 |
|---|------|------|
| 1 | **SOUL.md 内容**（或 `DEFAULT_AGENT_IDENTITY` 回退） | 身份基线 |
| 2 | `HERMES_AGENT_HELP_GUIDANCE` | 引导用户了解 Hermes 配置 |
| 3 | `TASK_COMPLETION_GUIDANCE` | 任务完成/反虚构引导 |
| 4 | 工具感知行为引导 | 记忆/搜索/技能/Kanban（按条件注入）|
| 5 | `COMPUTER_USE_GUIDANCE` | macOS 计算机使用引导 |
| 6 | Nous 订阅提示 | 商业订阅信息 |
| 7 | `TOOL_USE_ENFORCEMENT_GUIDANCE` | 工具使用强制 |
| 8 | 模型特定操作引导 | Google/OpenAI 模型特殊处理 |
| 9 | 技能系统提示 | skills 列表 |
| 10 | 模型身份覆盖 | Alibaba 等特殊提供商 |
| 11 | 环境提示 | WSL/Termux 等 |
| 12 | Python 工具链探针 | Python 环境检查 |
| 13 | 活跃配置文件提示 | 当前 profile 名 |
| 14 | 平台特定格式提示 | Feishu/Telegram 等 |

**为什么 SOUL.md 必须在 #1**：后续所有引导都以 SOUL.md 身份为前提。放后面 → 引导以默认身份运行，与 SOUL.md 风格冲突。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:59-59]

### SOUL.md 加载链路（`load_soul_md()` 7 步）

源码 `agent/prompt_builder.py`： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:129-132]

```python
def load_soul_md() -> Optional[str]:
    ensure_hermes_home()                              # 1. 确保 HERMES_HOME 存在
    soul_path = get_hermes_home() / "SOUL.md"         # 2. 只认 HERMES_HOME，不搜 cwd
    if not soul_path.exists(): return None            # 3. 文件不存在 → None
    content = soul_path.read_text(...).strip()        # 4. 读取去空白
    if not content: return None                       # 5. 空文件 → None
    content = _scan_context_content(content, ...)     # 6. 安全扫描
    content = _truncate_content(content, ...)         # 7. 截断
    return content
```

**关键设计**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

| 决策 | 原因 |
|------|------|
| **只认 HERMES_HOME** | "If Hermes loaded SOUL.md from whatever directory you happened to launch it in, your personality could change unexpectedly between projects." |
| **不覆盖已有 SOUL.md** | `_ensure_default_soul_md()` 只在文件不存在时创建，不会每次启动检查内容是否是默认的，不会覆盖你的修改 |
| **原样注入不包装** | `stable_parts.append(_soul_content)` 直接 append；测试 `test_soul_md_has_no_wrapper_text()` 断言无 ## 包装——包装会干扰模型注意力 |
| **空文件返回 None** | 触发 `DEFAULT_AGENT_IDENTITY` 回退："You are Hermes Agent, an intelligent AI assistant created by Nous Research..." |

**与 AGENTS.md 行为对比**：AGENTS.md 从 cwd 向上遍历到 git root（管项目级，人换项目行为可换）。SOUL.md 锁 HERMES_HOME（管人，人走到哪身份都一样）。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:95-99]

### 安全扫描（`_scan_context_content`）

```python
def _scan_context_content(content: str, filename: str) -> str:
    findings = _scan_for_threats(content, scope="context")
    if findings:
        return f"[BLOCKED: {filename} contained potential prompt injection]"
    return content
```

**`context` scope 覆盖**：经典注入、promptware/C2、角色扮演劫持。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
**不用 `strict` scope**：SSH 后门/持久化/数据泄露 URL 检测对用户自写文件太激进易误报。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:38-44]

**完全阻止，不是警告**：检测到威胁 → 返回 `[BLOCKED: ...]` 占位符（不是删掉可疑部分继续用，是直接拦）。所有上下文文件（AGENTS.md/CLAUDE.md/.cursorrules）过同一扫描，**都用 `context` scope**。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

**截断策略**：`_truncate_content()` 保留**头部+尾部**，中间插入截断标记。两头保留意味着：开头身份描述 + 结尾风格约束都被保留，砍掉中间可能不关键的内容。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:129-133]

### 14 内置 personality + overlay 机制

源码 `cli.py` 406-421： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:128-132]

| 类型 | 名称 |
|------|------|
| **实用型**（5）| helpful、concise、technical、creative、teacher |
| **趣味型**（7）| kawaii、catgirl、pirate、shakespeare、surfer、noir、uwu |
| **特殊型**（2）| philosopher、hype |

**自定义**（`config.yaml`）： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:214-216]
```yaml
agent:
  personalities:
    codereviewer: >  # 简单 string
      You are a meticulous code reviewer...
    coder:           # dict 格式，更细粒度
      description: "Expert programmer"
      system_prompt: "You are an expert programmer."
      tone: "technical"
      style: "concise"
```

**`/personality` overlay 执行流程**（`_handle_personality_command()`）： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
1. 从 `self.personalities` 字典查找 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
2. 写入 `self.system_prompt`（`agent.system_prompt` 配置项） ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
3. **`self.agent = None`**——强制下次对话时重新初始化 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
4. 持久化到 `config.yaml` 的 `agent.system_prompt` ^[raw/articles/hermes-agent-v014-architecture-shugex.md:168-177]

**第 3 步关键**：不是重启整个 Agent，而是让它在下次需要时重新组装系统提示词。重新组装时新 personality 注入 context 层（SOUL.md 之后）。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

**Gateway 模式非破坏性**：`tui_gateway/server.py` 的 `_apply_personality_to_session()` 往会话历史插系统消息 `[System: The user has changed the assistant's personality. ...]`。**保留历史，不重置会话**——切换 personality 不破坏已有对话。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

**清除**：`/personality none` / `default` / `neutral` → 重置 `system_prompt` 并触发重建 → 恢复 SOUL.md 基线。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:178-178]

### SOUL.md vs AGENTS.md：判断准则

**官方原话**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
> "If it should follow you everywhere, it belongs in SOUL.md. If it belongs to a project, it belongs in AGENTS.md."

**判断方法**：**关闭所有项目、只开空白对话，还希望 Agent 保持这个行为吗？** ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
- 是 → SOUL.md
- 不是 → AGENTS.md

| 维度 | SOUL.md | AGENTS.md |
|------|---------|-----------|
| 管 | 身份、语气、沟通风格 | 项目架构、编码规范、工具偏好 |
| 作用域 | 所有项目、所有会话 | 仅当前项目 |
| 位置 | `$HERMES_HOME/SOUL.md` | `$CWD/AGENTS.md`（向上遍历到 git root）|
| 加载层 | stable Slot #1 | context 层 |

**常见错误**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
- ❌ "团队用英文" → SOUL.md（导致个人项目也被强制英文）
- ❌ "友好鼓励语气" → AGENTS.md（切项目语气就变）

**跨框架兼容**：Hermes 主动兼容 CLAUDE.md 和 .cursorrules——项目根目录有这些文件且无更高优先级上下文文件时自动加载。**从 Claude Code 迁移只需额外创建 SOUL.md 管身份**。从 OpenClaw 迁移更简单——`hermes claw migrate` 一条命令搬配置和数据，SOUL.md 自动导入。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:202-204]

### 特殊执行模式的继承规则

| 模式 | 是否继承 SOUL.md | 原因 |
|------|-----------------|------|
| **主 Agent 对话** | ✅ 继承 | 默认行为 |
| **Cron 任务** | ✅ 继承 | `cron/scheduler.py:1654` `load_soul_identity=True`——定时任务也是你派出去的 |
| **子代理/委托** | ❌ 不继承 | `cli.py:3161` 用 `DEFAULT_AGENT_IDENTITY`——子代理是工具，不应有人格偏好（否则搜索子 Agent 突然 shakespeare 风格）|
| **`HERMES_IGNORE_RULES=1`** | ❌ 跳过所有 | 仅调试/隔离测试场景 |
| **多 Profile** | ✅ 各自独立 | `[本地运行时路径已隐藏]<name>/` 各自有 SOUL.md——切换 Profile 切整个身份体系 |

**容器写入保护**：`tests/agent/test_file_safety_container_mirror.py` 的 `classify_container_mirror_target()` 检测对 `profiles/*/SOUL.md` 的写入尝试。**Hermes 文件安全机制阻止 Agent 通过容器路径篡改自己的 SOUL.md**——防止 Agent 自我修改身份（不能让它自己删自己的约束）。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:235-237]

### 最佳实践

**SOUL.md 模板**（官方示例）： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
```markdown
# Personality
You are a pragmatic senior engineer with strong taste.
You optimize for truth, clarity, and usefulness over politeness theater.

## Style
- Be direct without being cold
- Prefer substance over filler
- Push back when something is a bad idea
- Admit uncertainty plainly

## What to avoid
- Sycophancy
- Hype language
- Repeating the user's framing if it's wrong

## Technical posture
- Prefer simple systems over clever systems
- Care about operational reality
- Treat edge cases as part of the design
```

**不写**：项目指令（→ AGENTS.md）/ 临时风格（→ /personality）/ 敏感信息。 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

**与 /personality 配合**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
- SOUL.md = 基线（直接、不废话、技术导向）
- 代码审查 → `/personality technical`
- 头脑风暴 → `/personality creative`
- 切完不用手动恢复 → `/personality none` 自动回基线

**迭代优化**： ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
1. 默认身份跑几天 → 记录不满意的地方 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
2. SOUL.md 加针对性规则 → 跑几天看效果 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]
3. 重复 ^[raw/articles/hermes-agent-v014-architecture-shugex.md:36-44]

**好规则特征**：不依赖特定项目/话题，描述沟通偏好。"Push back when something is a bad idea" 写代码写文章都适用。 ^[raw/articles/hermes-agent-soul-md-personality-shugex.md:284-284]

### 跨框架迁移对照表

| 你在想什么 | 放在 Hermes 哪里 |
|-----------|------------------|
| "Agent 回复更直接" | SOUL.md |
| "这个项目用 TypeScript" | AGENTS.md |
| "今天用海盗风格" | /personality pirate |
| "团队代码规范 ESLint" | AGENTS.md |
| "Agent 不应过度讨好" | SOUL.md |

## 相关主题
- [[entities/hermes-agent-tool-system-architecture]] — Hermes Agent 工具系统架构专篇（术哥，2026-05-23）— 工具注册/执行/生命周期管理
- [[entities/hermes-agent-goal-and-kanban]] — Hermes Agent goal 与 Kanban 集成
- [[concepts/hermes-agent]] — Hermes Agent 自进化机制
