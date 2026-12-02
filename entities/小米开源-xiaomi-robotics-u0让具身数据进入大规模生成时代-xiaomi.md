---
title: "小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代"
created: 2026-07-22
updated: 2026-12-02
type: entity
tags: [robotics, embodied-ai, open-source, xiaomi, world-model, multimodal, video-generation]
source: [[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi]]
provenance_state: extracted
confidence: 0.65
sources:
  - raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# 小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代

> 来源：小米技术 | 发布日期：2026-07-15

## 摘要

小米于 2026 年 7 月正式发布并开源 **Xiaomi-Robotics-U0**，一个拥有 380 亿参数的多模态自回归具身生成基础模型，是具身领域首个"通吃"四类任务的统一生成模型——具身场景生成、具身迁移、机器人交互视频生成、通用文生图与图像编辑。该模型在 WorldArena 评测基准上以 126 个模型参评获得总分第一名，真机评测中在未知光照、陌生背景等 OOD 场景下任务完成进度平均提升超 26%。通过 FlashAR+ 推理加速方案，生成效率较原始自回归范式提升 82.9 倍，1024×1024 分辨率单样本吞吐从 450.77 秒/图降至 5.44 秒/图。代码与模型权重已全量开源。 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

## 核心要点

1. **统一生成框架**：380亿参数多模态自回归模型，统一覆盖具身场景生成、具身迁移、视频生成、文生图四类任务 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]
2. **WorldArena 全球第一**：在清华大学、北京大学等联合打造的 WorldArena 榜单上以 126 个模型参评取得总分第一名，指令遵循、交互质量、视角一致性均为第一 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]
3. **真机验证显著提升**：OOD 场景下任务完成进度平均提升 26.3%，VLA 在面临反光、彩色灯光等极端视觉干扰时仍能保持稳定 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]
4. **五维解耦结构化控制**：通过工作台布局、前景操作物体、前景无关杂物、光照条件、背景信息五个维度的解耦控制实现精细化生成 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]
5. **FlashAR+ 极致加速**：对角并行解码 + vLLM 分页 KV 缓存批量调度，生成效率较原始 AR 范式提升 82.9 倍 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

## 技术架构

### 统一生成框架

Xiaomi-Robotics-U0 基于多模态 AutoRegressive（AR）架构，采用 IBQ 作为图像 tokenizer，将多种模态表示在同一空间，使用标准多模态 Next Token Prediction 方式进行持续训练。其核心突破在于用统一框架覆盖四类任务，打破了此前"一个任务一个模型"的割裂局面： ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

1. **具身场景生成（Scene Generation）**：根据文本描述为指定机器人本体生成多视角初始场景，覆盖桌面、厨房、仓库到开放世界环境
2. **具身迁移（Embodied Transfer）**：将已有机器人轨迹迁移到新环境（改变光照、背景、材质、物体等），同时保留原始轨迹中的机械臂位姿和场景布局
3. **机器人交互视频生成（Video Generation）**：基于初始观测和操作指令生成连贯的抓取、放置、形变交互长时序视频，支持虚拟相机运动仿真
4. **通用文生图和图像编辑（Text2Image & Anything2Image）**：保留通用图像生成与编辑能力，使互联网视觉知识迁移到具身智能任务中

### 五维解耦结构化控制

与通用图像生成不同，具身生成需要精确控制每个细节——多视角一致性、场景布局、物体位置必须严格对齐。为此，Xiaomi-Robotics-U0 设计了五维解耦结构化控制范式： ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

- **工作台布局**：工作区颜色、结构、空间摆放
- **前景操作物体**：任务目标物的种类与姿态
- **前景无关杂物**：工作区上非目标物体的种类与姿态
- **光照条件**：强光、窗外洒落的阳光、彩色灯光
- **背景信息**：室内室外背景物体的布局和样式

这五个维度均可通过自然语言独立调控，实现了跨机器人机型（方舟无限、智元 G1/G2、松灵 PiPER 四种本体）的多视图几何一致性生成。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]


### FlashAR+ 推理加速

原始自回归模型传统的逐 token 生成方式在面对高分辨率图片生成任务时效率大幅降低。Xiaomi-Robotics-U0 提出的 FlashAR+ 方案在 FlashAR 文生图适配基础上进行扩展，适配了图像编辑、具身迁移等任务，并结合 vLLM 进一步提升效率： ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

- 对角并行解码 + vLLM 分页 KV 缓存批量调度
- 1024×1024 分辨率单样本吞吐：从 450.77 秒/图提升至 5.44 秒/图
- 生成效率较原始 AR 范式提升 82.9 倍

## 实战验证

### 真机验证

在精细操作（耳机收纳）、可变形物体（毛巾折叠）、长程任务（物品装箱）三类场景中验证： ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

- 未知光照、陌生背景等 OOD 场景下，使用 Xiaomi-Robotics-U0 扩增数据训练的策略任务完成进度**平均提升 26.3%**
- 面对反光、彩色灯光等极端视觉干扰，模型仍能保持稳定，不会卡死且能够进行自校正
- 首个能在复杂光照和强背景干扰下保留大部分成功率的 VLA 模型

### 对比主流模型

在具身迁移任务上，Xiaomi-Robotics-U0 的深度一致性、结构保真、语义对齐维度指标大幅超越闭源模型 GPT-Image-2.0。核心差距在于：Xiaomi-Robotics-U0 的多视图几何完全统一，而 GPT-Image-2.0 普遍出现跨视图物体错位、空间畸变问题。 ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]

在人工搭建的具身场景生成（200 Easy + 200 Hard）和具身迁移（150 Easy + 150 Hard）基准中，Xiaomi-Robotics-U0 在人类评测中均取得明显领先。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md]


## 深度分析

### 公告与证据的边界：这份发布实际主张了什么

把发布按证据强度分层。第一层有量化支撑：WorldArena 126 个参评模型总分与三个分项均第一；对 GPT-Image-2.0 的领先基于 300 样本难易双分测试集。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:409-420] ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:385-398] 第二层是可复核的观察：反光、彩色灯光等极端干扰下策略不卡死能自校正；完全 OOD 初始帧下视频仍遵循指令，背景人物自然走动。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:367-380] ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:520] 第三层是定位性表述："初步形成面向开放世界的具身序列生成引擎"自带限定词，"穿梭瞬息全宇宙"属宣传修辞；榜单名次是时点快照，不宜当作完整画像。

### 数据流水线视角：可控性比生成量更关键

瓶颈不在像素数量，而在对齐约束：迁移观测必须仍对应原始轨迹的动作信息。GPT-Image-2.0 的要害正在于此：未保留多视角机械臂位姿与布局，无法对应原始动作标签，不具备增广资格；U0 同时保留布局并按描述修改，才拿到流水线入场券。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:397-398]

五维解耦控制把增广从"随机扰动"升级为"实验设计"：五维均可自然语言独立调控，可只扫一个 OOD 轴而冻结其余，定向补强策略在该维度的鲁棒性——传统增强做不到这种颗粒度。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:189-223]

### Sim-to-real 的第三条路：从真机数据出发的外观增广

真机采集昂贵且难触达危险环境，仿真便宜却有 sim-to-real 差距，过去近乎二选一。U0 走第三条路：以真实轨迹为基底，位姿与布局保留，接触动力学来自真实采集；生成只改写外观与语境——换光照、背景、道具、加干扰无需重采，危险、极端、长尾环境从零生成。证据在 OOD 端：扩增数据训练的策略完成进度平均提升 26.3%，迁移到 OOD 时性能下降明显更少。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:21-31] ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:365-380]

边界也需写明：真机验证绑定三类任务与四种本体，跨本体外推仍是开放问题；IBQ tokenizer 加 Next Token Prediction 的 AR 路线，长时序接触保真受限于训练分布，发布仅以演示视频支撑。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:244-248] ^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:626]

### 工程与生态位：加速比与开源策略的竞争含义

82.9 倍加速的工程含义更实质：按 450.77 秒/图，扩增一万张样本约需 52 天，生成进不了迭代闭环；压至 5.44 秒/图后约 15 小时，扩增变成可日常迭代的环节。具身数据生成由此正在变成推理基础设施工程，而不只是模型问题。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:631-643]

生态位上，代码与权重已在 GitHub、Hugging Face、魔搭全量开源。这与 [[entities/全球首个小时级世界模型来了中国造已开源|全球首个 hour-level 世界模型]]、[[entities/最适合机器人的视频基座模型被中国团队开源了|机器人视频基座模型]] 的开源潮同向：竞争焦点正从"有没有模型"转向"谁能成为数据流水线的底座"。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:654-669]

## 实践启示

1. **具身生成正在从"辅助工具"升级为"核心基础设施"**：Xiaomi-Robotics-U0 表明，生成式数据增广不再只是锦上添花，而是解决具身数据瓶颈的战略级方案。具身智能团队应将数据生成能力视为与模型训练同等重要的能力。
2. **"统一生成模型 > 专用生成模型集合"**：在数据、算力和工程成本受限的情况下，一个统一的多任务生成模型比多个专用模型更具长期性价比——跨任务的知识迁移和推理时的灵活组合带来了超出算术加成的价值。
3. **开源生态决定影响力天花板**：Xiaomi-Robotics-U0 全量开源（代码+权重+多平台部署支持）使其有望成为具身生成社区的基础设施。对于做具身智能的企业，开源策略需要从一开始就纳入产品规划。
4. **FlashAR+ 的工程意义**：82.9 倍的加速不是学术噱头，而是将"实验室能跑"变成"产线能用"的关键一跳。在机器人领域，模型的工程落地速度（推理延迟、部署门槛）往往比学术指标更重要。
5. **用下游策略指标度量数据生成**：生成图像的美学质量不是有效指标，要紧的是扩增数据训练后策略在 OOD 任务上的完成进度变化，U0 的 26.3% 即范式样本。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:267-380]
6. **先复现再放量**：现有证据绑定三类任务与四种本体，接触动力学仍来自真实轨迹而非生成模型；采纳生成式增广前，先在本体与小任务集上复现增益。^[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi.md:244-267]

## 相关实体

- [[entities/lingbot-dm05-4b-embodied-foundation-model-zero-shot-2026|原力灵机 DM0.5 具身基础模型]]
- [[entities/全球首个小时级世界模型来了中国造已开源|全球首个 hour-level 世界模型]]
- [[entities/最适合机器人的视频基座模型被中国团队开源了|机器人视频基座模型]]
- [[entities/具身智能空间视觉死穴终于被最新顶会彻底解决|具身智能空间视觉]]

→ [[raw/articles/小米开源-xiaomi-robotics-u0让具身数据进入大规模生成时代-xiaomi|原文存档]]
