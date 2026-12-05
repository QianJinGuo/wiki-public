---

title: "CDP Bridge MCP：让 LLM 操作真实浏览器"
type: entity
tags: [agent, browser, llm, tool]
created: 2026-05-21
updated: 2026-12-04
review_value: 7
review_confidence: 7
sources: [raw/articles/cdp-bridge-mcp-real-browser-agent]
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# CDP Bridge MCP：让 LLM 操作真实浏览器
> CDP Bridge MCP 是一个连接 MCP 客户端与真实浏览器会话的桥接服务。它通过配套的 Chromium 扩展接入浏览器页面，让大模型客户端可以读取标签页、扫描页面、执行 JavaScript、截图、导航和读取 Cookie。

## 核心理念
不同于 Playwright MCP 或 Chrome DevTools MCP 的"新开浏览器实例"模式，CDP Bridge MCP 关注的是让 LLM **直接接管用户正在使用的真实浏览器会话**： ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

- **复用真实登录态**：连接已打开、已登录的标签页，无需重新登录或搬运 Cookie
- **更适合日常协作**：模型在用户当前页面做读取、分析、点击前判断、脚本执行、截图等交互式任务
- **页面内容对 LLM 友好**：`browser_scan` 对 HTML 做简化，过滤脚本/样式/不可见元素，减少 token 浪费
- **启动链路轻量**：`uvx cdp-bridge@latest` 即可启动，浏览器加载扩展即可连接

## 可用工具
| 工具名 | 说明 |
|--------|------|
| `browser_get_tabs` | 获取已连接标签页列表 |
| `browser_scan` | 扫描当前页面内容，返回简化 HTML 或纯文本 |
| `browser_execute_js` | 在当前标签页执行 JavaScript |
| `browser_switch_tab` | 切换活动标签页 |
| `browser_navigate` | 跳转当前标签页到指定 URL |
| `browser_screenshot` | 获取页面截图 |
| `browser_cookies` | 读取 Cookie |

## 安装与配置
1. 浏览器加载扩展：加载 `src/cdp_bridge/tmwd_cdp_bridge` 文件夹到 Chrome 扩展页面
2. 安装运行：`uvx cdp-bridge@latest`
3. MCP 客户端配置：标准 JSON 配置或 `claude mcp add cdp-bridge uvx cdp-bridge@latest`

## 注意事项
- 需要 Python 3.10+
- 浏览器扩展和 MCP Server 需同时运行
- 页面自动化运行在真实浏览器会话中，只连接受信任的 MCP 客户端

## 项目信息
- GitHub：https://github.com/Unagi-cq/cdp-bridge-mcp
- 受 GenericAgent (GA) 项目影响，使用其浏览器插件框架
- 三黄工作室第二个开源项目

## 相关实体
- [[entities/agentic-ai-system-architecture-harness-skill-mcp]]
- [[entities/browser-harness-github]]
- [[entities/four-browser-automation-tools-comparison]]
- [[entities/cong-30-fen-zhong-shou-gu-agent-dao-harness-cheng-wei-xin-hou-duan]]
- [[entities/从-30-分钟手搓-agent到-harness-成为新后端]]

→ [[raw/articles/cdp-bridge-mcp-real-browser-agent|原文存档]] ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

## 深度分析

CDP Bridge MCP 解决了一个被现有浏览器自动化工具忽视的根本性问题：大多数工具（包括 Playwright MCP 和 Chrome DevTools MCP）都假设需要创建一个全新的浏览器实例，这意味着每次运行时都需要重新完成登录、设置偏好等准备工作。在需要模型频繁与真实 Web 应用交互的场景下，这种"每次从零开始"的模式效率极低。CDP Bridge MCP 通过接入用户已有的浏览器会话，实现了状态的复用——这不仅包括登录态，还包括用户的浏览上下文、历史记录和已建立的会话。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

`browser_scan` 工具对 HTML 的简化处理体现了对 LLM 工作方式的深刻理解。传统网页抓取往往返回完整的 HTML 源码，其中包含大量的脚本、样式表、隐藏元素和布局信息，这些内容对于理解页面语义毫无价值，却会大量消耗 token 限额。通过过滤这些噪声内容，`browser_scan` 能够返回对 LLM 真正友好的简化内容。在 GPT-4o 等模型仍然受限于上下文窗口的现实约束下，这种 token 优化策略是让模型能够处理复杂长页面的关键。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

安全模型的构建是 CDP Bridge MCP 的重要考量。由于系统直接连接用户的真实浏览器会话，必须确保只有受信任的 MCP 客户端才能进行连接。这种设计隐含地假设了一个受控的环境——用户主动选择将某个 MCP 客户端与自己的浏览器会话连接，而非在后台静默进行。这与"浏览器扩展 + MCP Server 双组件必须同时运行"的架构设计相吻合：扩展负责浏览器端的接入控制，而 Server 端则负责验证客户端身份。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

与 GenericAgent 项目的渊源揭示了 CDP Bridge MCP 的技术积累路径。GenericAgent 是一个浏览器插件框架，CDP Bridge MCP 复用其插件架构来实现浏览器端的 CDP 协议接入。这种技术复用表明 MCP 生态中的工具正在从"独立项目"向"可组合组件"演进——开发者可以基于现有框架构建新的工具，而非从零开始。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

### 桥接模式的本质：从"新开实例"到"接管真实会话"

浏览器自动化工具的主流范式是每次运行都生成一个全新的浏览器实例：Playwright MCP 与 Chrome DevTools MCP 都属于这一类，模型面对的永远是一个干净、无登录态的空白环境。这种范式对无人值守的批量任务是合理的，但对"模型协作用户日常工作"的场景构成了根本障碍——真实工作状态（登录态、Cookie、已打开的标签页、页面上的操作进度）全部留在用户自己的浏览器里，新实例无法继承。CDP Bridge MCP 的核心创新在于把桥接方向反过来：不是让工具生成浏览器，而是让 MCP 客户端通过 CDP（Chrome DevTools Protocol）桥接层接入用户正在使用的真实浏览器会话。原始资料用四个要点概括其价值取向：复用真实登录态，连接已打开、已登录的标签页，无需重新登录或搬运 Cookie；更适合日常协作，模型在用户当前页面做读取、分析、点击前判断、脚本执行、截图；页面内容对 LLM 友好，`browser_scan` 对 HTML 做简化以减少 token 浪费；启动链路轻量，`uvx cdp-bridge@latest` 即可启动、浏览器加载扩展即可连接。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:15-19]

这个方向选择背后的深层判断是：对 agent 而言，"浏览器状态"本身就是稀缺资源。重新登录不仅是操作摩擦，还可能触发风控验证、丢失双因素会话、破坏只有真实会话才有的个性化配置。桥接模式把这些状态当作可复用资产来对待，这与 MCP 生态强调的"连接已有系统而非重建系统"的哲学一致——工具的价值不在于替用户再造一个环境，而在于无缝嵌入用户已有的环境。

### 真实浏览器代理的架构：扩展、桥接层与七原语工具面

架构上，CDP Bridge MCP 由两个必须同时运行的组件构成：浏览器端的 Chromium 扩展负责接入页面、采集内容并执行注入的脚本；本地的 MCP Server 通过 CDP 协议与扩展通信，向 MCP 客户端暴露统一的工具面。由此形成"浏览器扩展 → CDP 桥接 → MCP Server → MCP 客户端"的链路，任何一层缺席功能即不可用——这正是"浏览器扩展和 MCP Server 需同时运行"这一运行约束的架构来源。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:13-13] ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:35-37]

工具面由七个原语构成，覆盖浏览器交互的完整闭环：`browser_get_tabs` 枚举已连接标签页，`browser_switch_tab` 切换活动标签页，`browser_scan` 扫描当前页面并返回简化 HTML 或纯文本，`browser_execute_js` 在当前标签页执行 JavaScript，`browser_navigate` 跳转到指定 URL，`browser_screenshot` 获取页面截图，`browser_cookies` 读取 Cookie。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:23-29] 这组原语的分工设计值得注意：读取类（tabs/scan/cookies）、执行类（execute_js/navigate）、感知类（screenshot）边界清晰，模型可以按"先 scan 了解页面 → 再 execute_js 操作 → 最后 screenshot 验证"的节奏组合它们，无需为特定网站编写定制集成。部署路径同样刻意保持轻量：浏览器加载扩展文件夹、`uvx cdp-bridge@latest` 启动服务、MCP 客户端用标准 JSON 配置或一条 `claude mcp add` 命令接入，全程不修改浏览器本体、不安装原生依赖。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:31-33]

### 运维启示：安全边界、版本约束与工具定位

运维层面有三个不可回避的约束。第一，安全模型完全建立在"只连接受信任的 MCP 客户端"这一前提上：由于工具面直接运行在用户真实会话中，`browser_execute_js` 与 `browser_cookies` 分别等价于任意脚本执行与会话凭证读取能力，一旦 Server 被不可信客户端接入，风险等同于把整个登录态交出去。第二，版本与运行时约束明确：需要 Python 3.10+，且扩展与 Server 是配套运行的双组件，升级时应两端同步而非只更新一侧。第三，项目的技术积累路径清晰：受 GenericAgent (GA) 项目影响并复用其浏览器插件框架，说明"桥接真实会话"这类能力可以站在既有插件框架上快速搭建，而不必从零实现 CDP 通信；该项目是三黄工作室的第二个开源作品，GitHub 上以 Unagi-cq/cdp-bridge-mcp 开源。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:39-41]

对使用者的直接推论是工具定位问题：CDP Bridge MCP 应被当作"个人受控环境中的日常协作工具"而非"服务器端批量自动化基础设施"——前者正是复用登录态、轻量启动、页面友好扫描三项优势的适用域，后者应交给隔离实例类工具承担。页面自动化运行在真实浏览器会话中这一事实，决定了它天然不适合多租户或无人值守场景；在受控环境下，则可以把 `browser_scan` 的文本通道与 `browser_screenshot` 的视觉通道组合使用，弥补简化 HTML 可能丢失的视觉语义。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:37-37]

从故障排查的视角看，四层链路也定义了排障顺序：模型报告"看不到浏览器"时，应先确认扩展已加载且指向了正确的标签页，再确认 MCP Server 进程存活，最后检查客户端配置——与"先 scan 后 execute_js"的操作节奏一样，分层归因比盲目重试更有效。此外，`browser_scan` 支持返回简化 HTML 或纯文本两种形态，提示使用者可以按任务粒度选择通道：需要定位元素、构造选择器时用简化 HTML，只需要摘要语义时用纯文本，两者结合能把同一页面的 token 成本压到最低。这种"通道分层 + 形态可选"的组合，正是真实会话桥接模式区别于"截图交给多模态模型识别"这类粗粒度方案的地方：它让模型以结构化、低噪声的方式消费真实页面，而不是把像素识别的成本转嫁给推理过程。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md:24-24]

## 实践启示

在选择浏览器自动化方案时，应根据任务类型决定技术选型：需要完整隔离环境（如测试爬虫）时使用 Playwright；需要复用用户已有登录态的日常协作场景时使用 CDP Bridge MCP。两者并非替代关系，而是覆盖不同使用场景的互补工具。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

部署 CDP Bridge MCP 时必须重视安全边界。连接到用户真实浏览器会话的能力是一把双刃剑——它既提供了便利性，也带来了风险暴露。建议仅在受信任的本地环境中使用，避免在多用户共享服务器或公有云环境中暴露 MCP Server。对于企业场景，应考虑额外的身份验证层。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

`browser_scan` 的简化 HTML 输出是其核心能力之一，但在某些场景下可能丢失重要信息（如 CSS 隐藏但对理解页面有用的内容）。开发者应根据具体任务需求决定是否需要使用 `browser_screenshot` 补充视觉信息，或在 prompt 中引导模型关注关键元素的位置特征而非仅依赖简化文本。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]

对于 MCP 协议的工具开发者，CDP Bridge MCP 展示了如何基于现有框架（GenericAgent）快速构建新工具。这种组件化思路有助于降低 MCP 工具的开发成本，并促进生态内的技术积累。新的 MCP 工具开发者应优先研究是否有可复用的框架，而非从头构建一切。 ^[raw/articles/cdp-bridge-mcp-real-browser-agent.md]
