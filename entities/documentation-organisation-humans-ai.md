---

title: "Your documentation is still in your Mum's filing cabinet"
description: "Gerí Reid 论文档组织的根本问题：文件夹层级结构是存储机制而非知识架构，AI 暴露了人类多年来的信息发现问题。"
created: 2026-06-26
updated: 2026-12-08
type: entity
tags: ["documentation", "knowledge-management", "ai-engineering", "information-architecture", "design-systems", "semantic-web"]
sources:
  - raw/articles/documentation-organisation-humans-ai
confidence: 0.85
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: tech
---

# Your documentation is still in your Mum's filing cabinet

> **来源**: [https://gerireid.com/blog/organising-documentation-for-humans-and-ai/](https://gerireid.com/blog/organising-documentation-for-humans-and-ai/)

## 摘要

Gerí Reid 从一个简单的观察出发：大多数文档仍然按照 1970 年代 Xerox PARC 发明的桌面隐喻组织——文件夹套文件夹的树状结构。但知识很少服从这种层级关系。一个组件的无障碍决策可能同时影响设计、工程、内容和客服——你把它放在哪个文件夹里？AI 检索系统的出现使这一问题变得无可回避：AI 不关心你把东西存在哪里，它通过意义、上下文和关系来发现信息。文档的未来不是更大的文件柜和更好的标签，而是可以从多个方向发现的知识网络。^[raw/articles/documentation-organisation-humans-ai.md]

## 核心要点

### 文件柜隐喻的遗产

现代 GUI 直接借用了物理办公室概念——文档、文件夹、归档系统——因为它们对办公室工作者来说很熟悉。但五十年后，30 岁以下的人中有多少真正使用过物理文件柜？Reid 记述了一位同事将所有文件直接保存在 Mac 桌面上，通过空间位置和肌肉记忆来导航——他甚至没有意识到文件实际上存储在桌面文件夹的目录结构中。这揭示了一个深层问题：我们的数字工具强加了一种用户可能并不自然的组织心智模型。^[raw/articles/documentation-organisation-humans-ai.md]

### 信息觅食理论

Peter Pirolli 和 Stuart Card 的 [Information Foraging](https://www.nngroup.com/articles/information-foraging/) 理论将人类描述为"信息觅食者"——像獾觅食小无脊椎动物一样，人类寻找有用信息可能在附近的线索，并不断决定是否继续搜索。这解释了为什么文档用户常常：^[raw/articles/documentation-organisation-humans-ai.md]


- 优先搜索而非浏览
- 探索几层后就停止
- 直接问同事
- 创建重复文档

信息往往存在，但人们本能地找不到它的位置。对建档者来说合理的层级结构，对使用者来说可能深藏在"冬季毛衣和登山袜"之间。^[raw/articles/documentation-organisation-humans-ai.md]

### AI 暴露了问题

现代 AI 检索系统不依赖文件夹结构。一个 design token 页面可以因为它提到了颜色对比度而被检索到，而不是因为它位于 `Design System → Foundations → Accessibility → Colour` 路径下。AI 使一个早已存在但被人类习惯性绕过的问题变得无可回避：**文件夹是存储机制，不是知识架构**。^[raw/articles/documentation-organisation-humans-ai.md]


### 无障碍设计的隐含智慧

无障碍设计的一个反复出现的主题是：信息不应依赖单一路径。我们不单独依赖颜色、形状或视觉位置来传达意义。同样的原则适用于文档——当人们可以通过搜索、导航、链接、元数据和相关内容到达信息时，信息变得更容易发现。无障碍设计可能一直在指向文档组织的正确方向。^[raw/articles/documentation-organisation-humans-ai.md]

## 深度分析

### 文件柜隐喻：一个从未被选择的心智模型

Reid 的出发点是考古学式的：现代桌面隐喻是 1970 年代 Xerox PARC 的产物，早期图形界面大量借用物理办公室概念——文档、文件夹、归档系统——理由仅仅是它们对当时的办公室工作者来说熟悉。五十年过去，用户早已换代，心智模型却没有：30 岁以下的人里有多少真正用过物理文件柜？她记述的那位把所有文件直接堆在 Mac 桌面上的同事尤其有说服力——他靠屏幕上的空间分区和肌肉记忆导航，甚至不知道桌面之下还藏着目录结构。这说明文件夹层级并非用户天然的组织直觉，而是工具强加的历史遗产。^[raw/articles/documentation-organisation-humans-ai.md:17-29]

这个判断其实早有理论伏笔：1990 年代早期的 Semantic File Systems 研究就主张信息应通过属性和意义而非物理位置来检索，因为人思考信息用的是主题和任务，而文件系统组织信息用的是位置。Reid 的贡献在于点破这个已知局限从未被真正解决，只是不断换容器——从本地目录到网站信息架构，再到企业 wiki。^[raw/articles/documentation-organisation-humans-ai.md:58]

### 信息觅食：用户的真实行为推翻设计者的想象

Pirolli 和 Card 的 Information Foraging 理论把信息需求者描述为"觅食者"：循着线索走，不断权衡是否值得继续搜索，而不是系统地遍历层级。这解释了 Reid 列出的四种典型行为——先搜索后浏览、翻几层就放弃、直接问同事、新建重复文档。这些行为常被归咎于"用户习惯不好"，但在觅食框架下它们是理性的：当检索成本高于重建成本时，重写一份文档就是最优解。^[raw/articles/documentation-organisation-humans-ai.md:33-44]

"深藏在第几层抽屉、和冬季毛衣登山袜混在一起"的比喻击中了层级组织的核心矛盾：对建档者合理的结构，对寻找者可能不可达。Reid 还补充了当代语境——在浏览器标签、应用、消息之间不停切换的世界里，要求任何人记住某份文档的"唯一正确位置"越来越不现实。层级结构的问题不在工具，而在它把发现这件事押注在记忆上。^[raw/articles/documentation-organisation-humans-ai.md:72-74]

### AI 作为揭示者：存储机制与知识架构的分离

文章最锐利的观察是：AI 检索根本不看文件夹。一个 design token 页面能被找到，是因为它提到了颜色对比度，而不是因为它位于 `Design System → Foundations → Accessibility → Colour` 路径下。AI 一旦接入文档库，完全不关心东西归档在哪里——它通过意义、上下文和关系来检索。Reid 由此得出全文的核心判断：**文件夹是存储机制，不是知识架构**。这个区分值得强调：文件夹并非无用，只是被高估了——人类多年来靠搜索、问同事、建副本在"绕过"层级，AI 只是把这种绕过变成了默认路径。^[raw/articles/documentation-organisation-humans-ai.md:60-68]

值得注意的是 Reid 并不主张推翻树结构——它嵌在太多工具和工作流里，短期内不会消失。她把问题改写成更可行的一种：如何让层级结构内部的信息更容易被找到。这不是"文件夹已死"的宣言，而是把投资方向从"选对存放位置"转向"多方向可达"。^[raw/articles/documentation-organisation-humans-ai.md:74-76]

### 多路径发现：无障碍原则在文档组织中的投影

文章的结构性主张落在"多路径"上：与其给知识找唯一的家，不如让它可以从搜索、元数据、标签、交叉链接、相关内容、引用、语义关系等多个方向被发现。Reid 借 Chase McCoy 的《Design systems as knowledge graphs》支撑这一转向——设计系统本质上是互联知识的集合，理解概念之间的关系往往比知道任何单条信息存在哪里更有价值。她自己使用 Obsidian 的体验也印证了这一点：标签和链接生成的关系图谱，比任何文件夹结构都更接近知识实际运作的方式。^[raw/articles/documentation-organisation-humans-ai.md:74-88]

最有意思的是无障碍视角的引入。无障碍设计的公理是：信息绝不应依赖单一路径传达——我们不单独用颜色、形状或视觉位置传递意义。Reid 指出文档发现遵循完全同构的原则：当人们能通过搜索、导航、链接、元数据和相关内容到达信息时，信息才真正可发现。更进一步，帮助人类发现的特性同样帮助 AI 检索：清晰的结构、有意义的标题、有用的元数据和描述、一致的语言、概念之间的强关系。这个"同一组特征、两类受益者"的收敛是全文最实用的结论——无障碍优先的组织方式恰好就是检索优先的组织方式，为一个受众优化等于同时为另一个优化。文章开头那个例子在此闭环：一个同时影响设计、工程、内容、客服的组件无障碍决策，不该被囚禁在任何单一抽屉里，它应是图谱中连接所有相关领域的节点——目标是让任何一条路线都能到达，而非找到完美的存放位置。^[raw/articles/documentation-organisation-humans-ai.md:48-56] ^[raw/articles/documentation-organisation-humans-ai.md:90-102]


## 实践启示

- **文档架构师**：放弃"找到完美位置"的执念，转而投资多路径发现——搜索、元数据、标签、交叉引用、相关内容
- **AI 工程师**：在构建 RAG 系统时，不仅依赖语义向量搜索，还应利用文档的结构化元数据（tags、links、hierarchy）作为检索信号
- **设计系统团队**：将设计系统视为知识图谱而非资产库——组件之间的关系（依赖、替代、组合）与组件本身同样重要
- **工具选择**：优先支持双向链接、标签系统和图谱可视化的工具（如 Obsidian、Logseq），而非仅提供文件夹结构的传统 wiki

## 相关实体

- 知识图谱 — 以关系为核心的知识表示方法
- Design Systems — 设计系统的理论与实践
- [[entities/consistency-excellence-jim-nielsen|Consistency, But in Excellence]] — 系统化 vs 个体卓越的张力
- RAG (Retrieval-Augmented Generation) — AI 检索增强生成

→ [[raw/articles/documentation-organisation-humans-ai|原文存档]] ^[raw/articles/documentation-organisation-humans-ai.md]

---
## 关联
- 相关概念: [[concepts/harness-engineering-framework|Harness Engineering]]

