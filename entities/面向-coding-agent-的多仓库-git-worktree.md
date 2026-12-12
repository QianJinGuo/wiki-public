---
title: "面向 Coding Agent 的多仓库 Git Worktree"
created: 2026-08-05
updated: 2026-12-07
type: entity
tags: [ai-coding, coding-agent, git, worktree, parallel-development, harness, multi-agent]
sources: [raw/articles/面向-coding-agent-的多仓库-git-worktree]
confidence: 0.75
provenance_state: extracted
reviewed: 2026-09-07
review_verdict: keep
review_category: practice
---

# 面向 Coding Agent 的多仓库 Git Worktree

**来源**: 百度Geek说
**作者**: 王伟、付笑
**发布日期**: 2026-07-27
**评分**: v=7 c=7 s=4 vxc=49

## 核心论点

百度 LLM Arena 平台采用 Git Submodule 管理多个代码仓库（多仓库架构）。将 Git worktree 应用于多仓库场景时，父仓库的 worktree 只创建主仓库工作目录，Submodule 仍需单独初始化并按 Gitlink 检出对应 commit。文章记录为多仓库场景设计面向 Coding Agent 的 worktree 工作流，处理子模块初始化、REQ-ID 编号冲突和多 Agent 编排等问题，最终沉淀出「推理与执行分离、优先复用已有约束、明确方案边界」三个原则。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## 多仓库 worktree 的目录结构与初始化

目标结构：每个需求一个独立 worktree（如 `versus-REQ-001/`、`versus-REQ-002/`），各自包含完整子模块（versus-server、versus-fe），可由不同 Coding Agent 并行操作。父仓库 worktree 有独立工作目录、独立索引和当前分支，共享父仓库 Git 对象库。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

**子模块初始化**：在 worktree 中需执行 `git submodule sync --recursive` + `git submodule update --init --recursive`。手动执行繁琐；让 Coding Agent 临时推理生成步骤不仅消耗额外 token，还易因上下文差异产生不稳定行为。因此编写 `wt.sh` 脚本，将 worktree 创建、子模块初始化、端口分配和环境配置固化为确定性流程。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

**Git Submodule 限制**：Git 官方文档指出多 worktree 场景下 Submodule 支持仍不完整，不推荐对 superproject 进行多重检出，方案需结合实际 Git 版本验证。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## wt.sh 设计：确定性流程固化

`wt.sh` 的核心设计目标：每个需求一个独立 worktree（代码任务真正并行互不干扰）、每个 worktree 分配独立端口（后端 9000+N / 前端 4000+N，接口测试可并行）、数据库共享 dev 不隔离、不改入库业务代码（端口与代理只在 worktree 内本地改 + assume-unchanged）、代码提交复用 commit.sh（百度 iCode Gerrit 评审流程）。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

```bash
# wt.sh 用法
./scripts/wt.sh new <id>                    # 创建 worktree (id 如 req-030 / REQ-030 / 030)
./scripts/wt.sh list                        # 列出所有 worktree + 端口 + 状态
./scripts/wt.sh go <id>                     # 切换到 worktree
./scripts/wt.sh remove <id> [--keep-branch] # 删除 worktree
./scripts/wt.sh info <id>                   # 查看单个 worktree 详情
./scripts/wt.sh current                     # 查看当前目录属于哪个 worktree
```

## worktree-manager Agent：Agent 化封装

在原有 Harness 闭环（6 个 Sub-Agent 实现需求开发）中新增 `worktree-manager` Agent，在 requirement-designer 之前触发，确保每个需求获得独立 Git Worktree + 独立端口和运行时环境。本质是 wt.sh 的 Agent 化封装：**Agent 负责理解意图和编排步骤，脚本负责执行确定性的底层操作**。REQ-ID 生成从需求设计阶段前移到 worktree 创建阶段。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## REQ-ID 冲突：复用 Git 互斥而非自建锁

两个 Session 进入不同 worktree 却生成相同 REQ-ID（都读到 `REQ-30` 为最新，都计算 `REQ-31`）——典型的并发竞争，与数据库「丢失更新」问题同构。解决思路：**复用 Git 已有的互斥保护**，不另外实现一套锁：
- 所有 worktree 共享同一 Git 引用空间
- `git worktree add -b <branch>` 创建新分支；分支已存在则默认失败
- Git 默认禁止同一本地分支被多个 worktree 同时检出

实现：让 REQ-ID 参与分支命名，把创建 `feat/<REQ-ID>` 分支作为编号预占操作。即使两个进程计算出相同 REQ-ID，也只有一个能成功创建分支；失败一方重新扫描分配新编号。同时 `wt.sh` 在主仓库 `.wt` 目录记录已分配 REQ-ID（注册表，.gitignore 已忽略），分配前先扫描元数据再尝试 Git 分支创建完成最终确认。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

**方案边界**：这套互斥机制依赖同一份本地 Git 引用空间，只能解决同一台机器、同一父仓库的并发分配。多工程师跨机器并行开发时本地分支无法形成全局互斥——需改用中心化服务、数据库唯一约束或远程原子引用等全局协调机制。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## /teamwork-preview：Skill 封装的多 Agent 工作流

最初 7 个 Sub-Agent 的编排规则都定义在 `versus/CLAUDE.md`，每次启动要重复输入相同指令。受 Google Antigravity Agent Teams（7 月 14 日 `/teamwork-preview` 演示）启发，实现 `/teamwork-preview`：用一条稳定指令启动完整协作流程，将 CLAUDE.md 中的编排规则迁移到 Skill 中集中管理。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

```text
用户: "开启 7 个 Agent 协作实现 XXX 需求"
▼ [0] worktree-manager → 创建隔离 worktree + 分配端口
▼ [1] requirement-designer → 产出 PRD.md + 分配需求 ID（人工审核）
▼ [2] go-api-implementer → 产出 Go 代码 + api-summary.md
▼ [3] frontend-engineer → 产出 React 代码
▼ [4] test-case-designer → 产出 api-test-cases.json + e2e-test-cases.json
▼ [5] integration-test-runner (worktree端口) / [6] e2e-test-executor (worktree端口+1)
     → has_bugs: Bug 修复循环 | all_passed: 流水线完成
```

本质：基于 Skill 编排 Sub-Agent 的工作流——Skill 组织领域知识和操作流程降低重复上下文成本、外部状态文件记录执行进度增强恢复能力、管理类 Skill 编排工作流 + 能力类 Skill 增强各个 Sub-Agent。^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## 三个原则与启示

Coding Agent 提升代码生成和任务执行速度，却不会让并发竞争、状态一致性和资源隔离等经典工程问题自动消失；Agent 越多、并行度越高，问题越容易暴露。沉淀出的三个原则：
1. **将推理与执行分离**——Agent 负责理解需求和编排流程，脚本负责执行可重复、可验证的底层操作
2. **优先复用已有约束**——使用 Git 分支创建的失败保护完成本地互斥，比另行维护脆弱的锁机制更简单
3. **明确方案边界**——本地 Git 引用只能协调单机并发；跨机器场景需要真正的全局协调机制

「AI 可以替我们完成更多操作，但不能替我们理解系统。恰恰因为开发速度更快、并行规模更大，我们更需要掌握底层原理，并用清晰的架构约束 Agent 的行为。」^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md]

## 深度分析

这篇文章的真正议题不是 worktree 命令本身，而是多 Agent 并行共享一套工程资源时，经典并发问题如何被吸收进工作流设计。

### 问题结构：worktree 只解决隔离，多仓库补的是环境完整性

单仓库场景下一条 `git worktree add` 即可得到可开发目录；多仓库架构下这条路只走了一半^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:42-50]。父仓库的 worktree 具备独立工作目录、独立索引和当前分支，共享父仓库 Git 对象库，可由不同 Coding Agent 并行操作——但子模块目录可能还是空的或尚未初始化^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:75-81]。worktree 的隔离语义天然作用于父仓库，而 Submodule 的初始化状态属于「环境完整性」，需额外执行 `git submodule sync --recursive` 与 `git submodule update --init --recursive` 才能按父仓库的 Gitlink 检出对应 commit^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:89-90]。wt.sh、worktree-manager、REQ-ID 预占这一整套设计都围绕这个缺口展开：隔离是 Git 白送的，完整环境要靠工程流程补齐。Git 官方文档也提醒：多 worktree 下 Submodule 支持仍不完整、不推荐对 superproject 多重检出，须按实际 Git 版本验证^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:94-98]。

### 复用 Git 互斥：把编号预占挂在现成的原子操作上

REQ-ID 冲突是典型的读-算-写竞争：两个 Session 都读到 `REQ-30` 为最新，都算出 `REQ-31`，合并回父仓库时需求目录与文件路径必然冲突^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:142-146]，结构与数据库「丢失更新」问题同构^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:150]。作者没有自建锁，而是枚举 Git 已有的三重互斥：所有 worktree 共享同一引用空间；`git worktree add -b` 遇同名分支默认失败；Git 默认禁止同一本地分支被多个 worktree 同时检出^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:152-156]。让 REQ-ID 参与分支命名，创建 `feat/<REQ-ID>` 分支即是编号预占——两进程算出相同编号时只有一个能成功，失败方重新扫描再分配^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:158]。

两个细节：`.wt` 注册表（.gitignore 已忽略）只加速查询、缩小重试窗口，分支创建才是最终裁决^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:160]——缓存可乐观，裁决必须原子。错误也分类处理：同名分支冲突则上层 Agent 重分配编号重试，其他错误直接上报避免无意义重试^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:169]；实跑中两个并行 Agent 获得 REQ-42、REQ-43，无冲突^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:178]。这套「用平台现成的失败语义当锁」的做法与 [[entities/claude-code-agentic-harness-design-patterns|Claude Code Harness 设计模式]] 取向一致：最可靠的锁往往已内建在基础设施里。

### 确定性脚本与 Agent 推理的分工边界

让 Coding Agent 临时推理「如何初始化子模块」有两个代价：消耗额外 token，且因上下文差异产生不稳定行为^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:92]。wt.sh 把 worktree 创建、子模块初始化、端口分配和环境配置整体固化为确定性流程，设计目标连资源粒度都写死：每 worktree 独立端口（后端 9000+N / 前端 4000+N）使接口测试可并行，数据库共享 dev 不隔离、E2E 手动顺序执行，不改入库业务代码——端口与代理只在 worktree 内本地改配 `assume-unchanged`，提交复用 commit.sh 走百度 iCode Gerrit 评审^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:104]。worktree-manager 被明确定义为 wt.sh 的 Agent 化封装：Agent 理解意图、编排步骤，脚本执行确定性底层操作^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:132]。这条边界可推广：凡结果必须一致的步骤都降级为脚本调用，Agent 只保留意图理解与编排——可复现系统与碰运气系统的分界。

### 方案边界写进方案本身

这套互斥依赖同一份本地 Git 引用空间，只能解决同一台机器、同一父仓库内的并发分配；多名工程师跨机器并行时本地分支无法形成全局互斥，仍可能撞号^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:193]。作者同时给出升级路径——中心化服务、数据库唯一约束或远程原子引用^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:195]，并把「单机多 Agent 已满足需求」的前提写进正文。并行度越高，声明适用前提的价值越大：边界不是免责声明，而是防止机制被误用的契约。

### Skill 编排：把流程从人脑搬进仓库

七个 Sub-Agent 的编排规则原本都写在 `versus/CLAUDE.md` 中，每次启动都要人工重复输入同一条指令^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:226-228]。受 7 月 14 日 Google Antigravity Agent Teams 的 `/teamwork-preview` 演示启发^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:230]，作者把编排规则迁移到同名 Skill，触发方式、执行顺序、状态流转、异常恢复集中管理^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:239]，外部状态文件记录进度、管理类 Skill 编排工作流、能力类 Skill 增强各 Sub-Agent^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:243-245]。流水线上 worktree-manager 居 [0] 号位，在 requirement-designer 之前完成隔离创建，主会话再切入 worktree^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:224]——隔离是第一道工序。稳定入口 + 可恢复状态 + 分层 Skill，比更聪明的模型更能保证流水线成功率，与 [[concepts/agent-orchestration-patterns|Agent 编排模式]] 的分层一致，也呼应 [[concepts/agent-harness-engineering-paradigm|Harness Engineering 范式]] 的母题。

### 收束：并行度是经典工程问题的放大器

作者的结论：Coding Agent 提升了代码生成和执行速度，却不会让并发竞争、状态一致性和资源隔离自动消失，Agent 越多、并行度越高，问题反而越容易暴露^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:253]。三个原则^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:255-259]由此不是 worktree 专用技巧，而是把经典并发工程经验接入 Agent 工作流的桥接件——AI 可以替我们完成更多操作，但不能替我们理解系统^[raw/articles/面向-coding-agent-的多仓库-git-worktree.md:261]。

## 实践启示

1. 为并行 Agent 分配资源，先找平台现成的原子操作（分支创建、唯一约束）挂预占动作，而不是自建锁。
2. 初始化、配置类步骤固化成脚本，Agent 只编排不现场发明流程——省 token 更省排错。
3. 并发机制要写明「何时失效」：单机 Git 互斥管不了跨机器编号。
4. REQ-ID 这类唯一标识的生成时机应前移到资源创建阶段，与资源绑定。
5. 多 Agent 工作流用 Skill 封装成一条指令启动，进度写外部状态文件，失败可从断点恢复。
6. 并行度不会消掉经典并发问题，只会更快暴露——评审先问「这里的并发模型是什么」。

## 相关实体

- [[entities/codex-goal-agent-runtime|Codex Goal Agent]] — Coding Agent 运行时
- [[entities/claude-code-agentic-harness-design-patterns|Claude Code Agentic Harness 设计模式]] — Sub-Agent 编排体系
- [[entities/end-to-end-codingagent-design-taobao-subsidy-2026|端到端 CodingAgent 设计]] — 另一团队 CodingAgent 工程化
- [[concepts/agent-harness-engineering-paradigm|Harness Engineering 范式]] — 驾驭工程约束 Agent 行为
- [[concepts/agent-orchestration-patterns|Agent 编排模式]]
- [[concepts/sdd-specification-driven-development-harness|SDD 规格驱动开发]] — 需求 ID 分配与流程编排参照
- Agent 部署策略

→ [[raw/articles/面向-coding-agent-的多仓库-git-worktree|原文存档]]
