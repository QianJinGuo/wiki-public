---

title: "Vera Arrives: NVIDIA's First CPU Built for Agents Lands at Top AI Labs"
type: entity
tags: [nvidia, cpu, agentic-ai, hardware, vera]
created: 2026-05-20
updated: 2026-12-11
review_value: 8
review_confidence: 8
review_recommendation: strong
source_url:
sources: [raw/articles/blogs.nvidia.com-vera-cpu-delivery, raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026]
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---
# Vera Arrives: NVIDIA's First CPU Built for Agents Lands at Top AI Labs
## 核心要点
- **发布背景**：NVIDIA 创始人兼 CEO Jensen Huang 在 2026 年 3 月 GTC San Jose 上正式发布 Vera CPU，这是 NVIDIA 首个独立 CPU 产品线，被定位为下一个数十亿美元业务
- **首批交付对象**：Anthropic（旧金山）、OpenAI（Mission Bay）、SpaceXAI（帕洛阿尔托）、Oracle Cloud Infrastructure（圣克拉拉），均由 NVIDIA VP Ian Buck 亲自送货上门
- **核心架构**：88 个 NVIDIA 自研 Olympus 核心，1.2 TB/s 内存带宽，核心性能较传统设计提升 50%，专为高并发、实时 AI 代理工作负载设计
- **应用场景**：AI 代理的沙箱执行、工具调用编排、长上下文检索操作；SpaceXAI 评估用于强化学习工作负载和基于代理的模拟训练管道
- **商业落地**：OCI 计划 2026 年部署数十万颗 Vera CPU，是首个超大规模部署 Vera 的云厂商；Vera 还是 Vera Rubin NVL72 的主机处理器，与 Rubin GPU 通过第二代 NVLink-C2C 互联

## 背景与定位
Agentic AI 对 CPU 有与传统数据中心完全不同的需求。NVIDIA CEO 黄仁勋在 GTC 上推出 Vera CPU 时，将其定位为 NVIDIA 下一个多亿美元业务线。随着 AI 模型从"回答问题"向"执行行动"演进，专门为这种工作负载设计的 CPU 成为必要。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:18-20]
AI 代理并非只运行在 GPU 上——每个代理沙箱、每次工具调用、每个编排层、每次长上下文检索操作，都是 CPU 的工作。Vera 正是为这种现实需求从头设计的新类别 CPU。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:22-24]

## 技术规格与设计理念
Vera 专门针对并发、实时任务的严酷挑战而设计，这是传统核心密度优先架构从未重点优化的方向。Vera 的关键参数包括： ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:24]

- **88 个 Olympus 核心**：NVIDIA 自研 CPU 核心，非标准 ARM 架构
- **1.2 TB/s 内存带宽**：远超传统 CPU，确保大模型上下文快速加载
- **50% 更快的每核性能**：持续负载下任务更快完成，提升整个 AI 工厂效率
Ian Buck 表示："当 AI 模型被提问时，答案通常不是预先准备好的。模型实际上需要生成一些 Python 代码来得出正确答案——这是 Vera CPU 擅长的任务。这就是我们看到 CPU 需求飙升的原因。" ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:47-48]

## 首批交付详情
### Anthropic
首批交付地点是 Anthropic 位于旧金山 SoMa 区的办公室。Anthropic 计算负责人 James Bradbury 接收了 Vera 系统，并表达了积极评价："扩展计算是模型增长的重要加速器。我们很高兴看到 Vera 成为解决代理工作负载生态系统中有前景的一部分。" ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:26-30]

### OpenAI
在 OpenAI 位于 Mission Bay 的总部，OpenAI 计算基础设施负责人 Sachin Katti 在开放式阳台接收了送货。Buck 甚至用螺丝刀打开机箱盖，展示了系统内部构造。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:33-36]

### SpaceXAI
当天最后一站是 SpaceXAI 位于帕洛阿尔托的办公室。NVIDIA 团队向 Elon Musk 展示了系统内部，Musk 就核心数量、内存布局和散热方案提出了一系列问题。SpaceXAI 正在评估 Vera 用于强化学习工作负载和驱动其训练栈的基于代理的模拟管道。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:39-42]

### Oracle Cloud Infrastructure
周一，OCI 客户成功负责人 Gary Miller 和产品管理负责人 Karan Batta 在 Oracle AI 客户卓越中心接收了完整的 Vera CPU 系统。OCI 计划 2026 年部署数十万颗 NVIDIA Vera CPU，因为代理 AI 需要大规模持续性能。Karan Batta 表示："Vera 的架构专为高吞吐量推理工作负载而生，提供 OCI 所需的效率、密度和占用空间，为下一代企业 AI 提供动力。"OCI 是首个超大规模部署 Vera 的云厂商。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:45-52]

## 在 NVIDIA 平台中的位置
Vera 是 NVIDIA 极端协同设计故事的一部分，同系列产品还包括 NVIDIA Rubin GPU、BlueField 4 DPU、Spectrum-X 和 MGX 机架架构。Vera 不仅驱动独立 CPU 系统，还是 Vera Rubin NVL72 的主机处理器——在该系统中，Vera 通过第二代 NVIDIA NVLink-C2C 与一对 Rubin GPU 配对。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:53-55]
在这些系统中，Vera 和 Rubin 共享统一内存架构，保持加速计算的高利用率。Vera 的快速 CPU 核心和互联负责编排、控制和数据传输，以 2 倍于传统基础设施的能效为 GPU 供数。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:56-57]

## 行业意义
代理 AI 时代有了专用 CPU，名字叫 Vera。这标志着 NVIDIA 从 GPU 公司向全栈 AI 基础设施供应商的进一步扩展——不仅有 GPU，还有专门的 CPU 来处理 AI 代理工作中大量的编排、控制和实时处理任务。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:58]

## 深度分析

### 为什么代理工作负载把计算压力压回 CPU

传统数据中心的 CPU 设计以吞吐量密度为核心指标，而代理（agentic）工作负载的瓶颈结构与此根本不同：一个代理会话由大量短促、并发、相互依赖的 CPU 任务组成——每次[[concepts/agent-sandbox|沙箱]]创建、每次工具调用、每层编排、每次长上下文检索都是纯 CPU 工作，GPU 只在模型推理环节介入。原文将其概括为"代理并非只运行在 GPU 上"，Vera 正是以这一现实为起点设计的新类别 CPU。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:22-24]

Ian Buck 对 CPU 需求飙升的微观解释切中要害：当模型被提问时，答案往往并非现成，"模型实际上需要生成一些 Python 代码来得出正确答案"——代码生成、执行、结果校验这一闭环完全落在 CPU 侧。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:47-48] 换言之，随着模型从"回答问题"转向"执行行动"，每单位智能输出所消耗的 CPU 周期在上升而非下降。这也解释了 NVIDIA 为什么把 Vera 的发布称为"AI 工厂的 CPU 时刻"而非又一次常规硬件迭代：工作负载结构变了，CPU 的角色随之改变。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:21-22]

### 88 核 Olympus 与 1.2 TB/s：为并发实时任务重定义核心设计

Vera 的三个关键参数——88 个自研 Olympus 核心、1.2 TB/s 内存带宽、50% 更快的每核性能——分别对应代理负载的三个痛点：高并发任务调度、大上下文数据的就近供给、持续负载下的响应速度。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:24] 值得注意的是，NVIDIA 选择自研核心而非采用现成的标准 ARM 授权，说明其判断代理场景所需的微架构特性无法从通用核心中获得，宁可承担自研成本也要拿到架构控制权。

第二来源的数据进一步印证了这一设计取向：Olympus 定制核心相较竞品的芯粒（chiplet）方案，单线程性能提升 2 倍、核间带宽提升 3 倍、内存延迟降低 40%。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md:50] 这组数字的针对性极强——行业主流路线以芯粒堆核心数量，NVIDIA 反向押注单线程质量与核间通信，恰恰匹配"大量相互依赖的短任务"型负载：对代理会话而言，任务间等待时间（延迟）比单核峰值算力更能决定总时长。

### NVLink-C2C 统一内存：CPU 从"配套件"变为"供数引擎"

Vera 不只是独立 SKU，它同时是 Vera Rubin NVL72 的主机处理器，通过第二代 NVLink-C2C 与一对 Rubin GPU 配对。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:53-55] 在该系统中 Vera 与 Rubin 共享统一内存架构，由 CPU 的快速核心与互联承担编排、控制和数据搬运，以传统基础设施 2 倍的能效为 GPU 供数。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:56-57] 这重新定义了 AI 工厂中 CPU 的角色：不是 GPU 旁的"配套件"，而是决定 GPU 利用率上限的供数引擎——GPU 空转等待数据的时间，正是统一内存架构要消除的浪费。

第二来源的全栈基准数据为这一协同设计提供了量化注脚：Vera Rubin NVL72 在 DeepSeek-R1 上每兆瓦吞吐量较 Grace Blackwell NVL72 提升 10 倍，NVIDIA 将其归因于从芯片到电网的全栈协同设计，而 CPU 恰好位于这条链路的编排层。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md:32] 对采购方而言，这意味着评估 Vera 不能只看 CPU 单体规格，而要看它在 NVL72 系统中的供数效率与每瓦 token 成本。

### 交付即信号：四家首选客户的部署姿态

Ian Buck 亲自把首批系统送到四家客户手中，这个极具仪式感的动作本身就是一个市场信号：Vera 已从"发布"进入"交付"阶段，且首批客户经过了精心选择。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:16-20] 四家姿态各有代表性：Anthropic 将扩展算力视为"模型增长的重要加速器"，把 Vera 纳入代理工作负载生态的候选；^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:26-30] OpenAI 的接收仪式中 Buck 用螺丝刀打开机箱展示内部，交付对象是计算基础设施负责人而非研究团队，说明 CPU 已进入其基础设施采购视野；^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:33-36] SpaceXAI 的评估方向最值得关注——强化学习工作负载与驱动训练栈的基于代理的模拟管道，Elon Musk 就核心数量、内存布局和散热方案连环追问，说明专用代理 CPU 的用途早已超出推理编排，延伸到训练侧；^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:39-42] OCI 则代表规模化路径，计划自 2026 年起部署数十万颗 Vera CPU，成为首个超大规模部署 Vera 的云厂商，其理由直指"代理 AI 需要大规模持续性能"。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md:45-52]

综合来看，四类客户覆盖了从前沿模型研究、RL 训练到企业级云部署的完整光谱，Vera 的需求侧验证因此不依赖单一场景。真正值得跟踪的指标不是发布时的规格数字，而是 OCI 数十万级部署的落地节奏，以及 SpaceXAI 的 RL 评估是否转化为正式订单——两者将检验"代理需要专用 CPU"这一命题在真实生产环境中是否成立。
## 实践启示
### 对 AI 基础设施选型的启示
AI 团队在评估代理基础设施时，需要重新审视 CPU 的角色。传统观点认为 GPU 是瓶颈，CPU 不重要——但对于需要频繁沙箱创建、工具调用、上下文检索的代理工作负载，CPU 可能才是真正的瓶颈。1.2 TB/s 的内存带宽意味着 Vera 可以将大量上下文数据保留在近端，避免频繁从 GPU HBM 交换数据，这对于长上下文代理场景尤为重要。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md]

### 对云厂商战略的参考
OCI 快速拥抱 Vera 并宣布"数百千"级别部署计划，反映出企业级客户对 AI 代理生产力的真实需求。云厂商如果希望在这个新兴市场保持竞争力，需要提前布局专用代理 CPU，而非依赖通用 CPU。SpaceXAI 将 Vera 用于强化学习工作负载和模拟训练管道，暗示专用 CPU 在非推理场景中同样有竞争力。 ^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md]

### 对 AI 代理架构设计的建议
基于 Vera 的设计理念，AI 代理架构师应关注：(1) 减少跨进程/跨沙箱通信延迟；(2) 利用 CPU 端的高带宽进行上下文缓存；(3) 将代码生成、工具编排等 CPU 密集型任务与 GPU 推理解耦。Vera 的发布将推动整个行业重新思考代理架构中的 CPU 角色。^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md]

## 第 2 来源 — Vera Rubin 平台性能基准 (2026-07, NVIDIA 英伟达)

2026 年 7 月，NVIDIA 发布 Vera Rubin 平台的首批性能基准数据，Vera Rubin NVL72 在 DeepSeek-R1 上实现每兆瓦吞吐量比 Grace Blackwell NVL72 提升 10 倍。这一提升源于从芯片到电网的全栈协同设计。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

### 芯片与系统架构

Vera Rubin 平台由七款芯片和五种机架托盘构成，包括 Vera Rubin NVL72、Vera CPU 机架、Groq 3 LPX、Spectrum-6 SPX 和 Vera BlueField-4 STX，作为一个完整系统而非通用产品拼凑而成。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

Vera CPU 搭载定制 Olympus 核心，专为智能体时代设计：单线程性能较竞品芯粒方案提升 2 倍、核间带宽提升 3 倍、内存延迟降低 40%。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

### 网络与互联

第六代 NVLink 纵向扩展技术在复杂工作负载下，吞吐量相比通用以太网提升超过 2 倍、延迟降低 1/3、数据包处理速率提升 10 倍。横向扩展方面，Spectrum-X 以太网集成 102.4T Spectrum-6 交换机系统、1.6T ConnectX-9 SuperNIC，RDMA 带宽比通用以太网高出 1.6 倍。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

NVIDIA 光电一体化封装（CPO）技术用于横向扩展，能效比传统可插拔收发器提升 5 倍，平均无故障间隔时间提升 10 倍。CoreWeave、Lambda 和 OCI 率先采用该技术。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

### 开放生态与部署

NVLink Fusion 向第三方 XPU 开放 NVIDIA 基础设施平台，使合作伙伴能借助成熟的 NVLink 纵向扩展堆栈快速上市。Vera Rubin NVL72 实现托盘内无电缆、无风扇、无液冷软管设计，计算托盘组装时间压缩至 1 分钟。45°C 液冷进水温度设计使系统无需冷水机组，每兆瓦每年可节省数百万加仑水资源。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

供应量覆盖 30 个国家 350 多家工厂，CoreWeave、Google Cloud、Microsoft Azure、Mistral 等合作伙伴已部署 Vera Rubin 机架。^[raw/articles/nvidia-vera-rubin-performance-per-watt-token-cost-2026.md]

## 相关实体
- [[entities/vera-arrives-nvidia-s-first-cpu-built-for-agents-lands-at-top-ai-labs]]
- [[entities/nvidia-agentic-systems-extreme-co-design]]
- [[entities/sap-unveils-the-autonomous-enterprise]]
- [[entities/nvidia-nemotron-3-ultra-sagemaker-jumpstart-moe-agentic]]
- [[entities/nemotron-3-5-content-safety]]
- [[moc/nvidia-gpu-acceleration|MOC]]

→ [[raw/articles/blogs.nvidia.com-vera-cpu-delivery|原文存档]]^[raw/articles/blogs.nvidia.com-vera-cpu-delivery.md]