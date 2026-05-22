# AI 工程工作流：OpenSpec + OhMyOpenCode + Superpowers + gstack 实战组合

## 三个痛点

如果你用 AI 编程工具做过正经项目，大概率遇到过这三个问题：

**需求偏差**：你说"加个用户登录"，AI 给你做了 Session 认证，但你想要的是 JWT。你说"支付扫描"，AI 集成了真实支付 SDK，而你只是要一个 Demo。等你审完代码才发现不对，Token 和时间已经烧了。

**缺乏工程纪律**：默认行为是"收到需求就开始写代码"。没有规格约束、没有测试先行、没有 Code Review。出了问题不知道哪里错了，回滚也很痛苦——因为 AI 直接改了 main 分支。

**决策不可追溯**：为什么用 bcrypt 而不是 argon2？为什么 API 前缀是 `/api` 而不是 `/v1`？上周的设计决策跟着对话一起消失了。三个月后没人记得原因，新来的同事没有任何上下文。

这三个问题靠更好的 prompt 解决不了——需要不同层面的工具配合。这四个工具不是"选哪个更好"的关系，而是**各负责一段 pipeline** 的互补关系：OpenSpec 管需求层，OhMyOpenCode 管执行层，Superpowers 管纪律层，gstack 管审计层。

---

## 四剑客的定位

就像建房子需要图纸、施工队、监理和验收：这四个工具的分工天然对应软件工程的四个阶段。

| 工具 | 负责阶段 | 核心价值 | 不可替代的原因 |
|---|---|---|---|
| **OpenSpec** | 需求规格化 + 归档 | 把一句话需求展开为结构化文档，永久保存设计决策 | 需求不会随对话消失，三个月后仍可追溯 |
| **OhMyOpenCode** | 多模型编排 + 并行执行 | 按任务类型路由最优模型，多个专家并行工作 | 前端用 Gemini、逻辑用 GPT、规划用 Claude，各尽其能 |
| **Superpowers** | 编码纪律 | TDD 强制、系统调试、任务级审查 | 先写测试再写代码，删除未测试代码，两阶段审查 |
| **gstack** | 方案审计 + 发布管理 | 多角色自动审计、diff 级结构审查、一键发布 | CEO/设计/工程/DX 四视角审查，ship 自动创建 PR |

---

## 各工具的核心能力与原理

### OhMyOpenCode：多模型编排引擎

OhMyOpenCode（Oh My OpenAgent）不是又一个 AI 编程工具，而是**编排层基础设施**。它把单个 AI 代理变成一支协调的开发团队：

**核心代理体系**：

| 代理 | 职责 | 使用场景 |
|---|---|---|
| **Sisyphus** | 主编排器 | 分析意图、制定计划、委派任务 |
| **Prometheus** | 战略规划 | 面试式需求澄清，生成详细计划 |
| **Atlas** | 任务执行 | 按任务清单分发到子代理，验证完成 |
| **Oracle** | 架构咨询 | 复杂架构决策、调试难题的 read-only 咨询 |
| **Librarian** | 文档搜索 | 官方文档、GitHub 代码示例、远程仓库分析 |
| **Explore** | 代码库探索 | 快速上下文 grep，映射项目结构 |

**分类代理系统**：不选模型，选类别——系统自动映射最优模型：

| 类别 | 映射模型 | 适用任务 |
|---|---|---|
| `visual-engineering` | Gemini 3.1 Pro | 前端、UI/UX、样式、动画 |
| `ultrabrain` | GPT-5.5 (xhigh) | 深度逻辑推理、复杂架构决策 |
| `artistry` | Gemini 3.1 Pro | 创意任务、新颖方案 |
| `quick` | GPT-5.4-mini | 单文件修改、typo 修复 |
| `deep` | GPT-5.5 (medium) | 自主研究、端到端实现 |
| `writing` | Kimi K2.5 | 文档、技术写作 |

**原生基础设施**：

- **并行执行**：同时触发 5+ 后台代理，研究/实现/验证并行
- **LSP + AST-grep**：工作区重命名、跳转定义、查找引用、预构建诊断、AST 感知重写
- **内置 MCP**：Exa（网络搜索）、Context7（官方文档）、Grep.app（GitHub 搜索）
- **意图门**：先分析用户真实意图（研究/实现/调查/修复），再路由
- **生产力特性**：Ralph Loop（自引用循环直到完成）、Todo 执行器、评论检查器
- **哈希锚定编辑**：LINE#ID 内容哈希验证每次修改，零 stale-line 错误

**关键区别**：Claude Code 处理一件事串行执行，OhMyOpenCode 按任务类型路由到最优模型并并行执行。它不是 Claude Code 的插件，而是**替代 Claude Code 的编排层**。

### OpenSpec：规格驱动约束

OpenSpec 的核心理念是把**经初步梳理后的需求**展开为四个结构化文档，让后续所有工作基于文档而非原始描述。核心流程围绕五个命令：

| 命令 | 作用 |
|---|---|
| `/opsx:explore` | 探索模式，和 AI 讨论想法、梳理思路 |
| `/opsx:propose <需求>` | 生成四份文档：proposal + spec + design + tasks |
| `/opsx:apply` | 按 spec 逐任务实现代码 |
| `/opsx:sync` | 将增量 Spec 合并到主 Spec 目录 |
| `/opsx:archive` | 归档变更至 archive 目录，保持规格与代码同步 |

流程分两种入口：

**入口 A：你已有明确需求**
```
/opsx:propose <需求> → /opsx:apply → /opsx:archive
```

**入口 B：你只有一个点子，毫无思路**
```
/opsx:explore →（讨论、对比、梳理后）→ /opsx:propose → /opsx:apply → /opsx:archive
```

`/opsx:explore` 是**无结构约束的探索性对话**，可以讨论想法、比较技术方案、梳理边界条件。当思路清晰后，再过渡到 `/opsx:propose` 生成四份正式文档。如果直接对有歧义的需求运行 `/opsx:propose`，AI 可能自行补全缺失的上下文，导致 proposal 偏离你的真实意图。

propose 阶段生成的四份文档各有明确用途：

- `proposal.md`：为什么做、范围是什么、**关键是不做什么**（防止 AI 自行加戏）
- `design.md`：技术决策及其理由——为什么选 Redis 不选 Caffeine、TTL 设多久、Key 命名规范
- `specs/`：用 GIVEN/WHEN/THEN 描述行为规格，描述的是**期望行为**而非实现步骤
- `tasks.md`：实施清单，每个任务 2-5 分钟可完成

关键价值：**这些文档不会随对话消失。** 三个月后你可以打开 `design.md` 看到当初的设计理由，新同事可以从 `specs/` 理解行为契约。archive 会同步增量 Spec 并归档变更，保持规格与代码的长期一致。

但 OpenSpec 的局限在 apply 阶段：有规格约束但没有质量兜底。AI 可能在实现时偏离规格，没有 TDD 先测试后编码的要求，没有 Code Review 把关。就像有完美的建筑图纸但没有施工监理。

### Superpowers：编码纪律约束

Superpowers 是安装在 AI 编程工具中的 Skill 框架。安装后，AI 不再拿到需求就直接编码，而是自动进入强制流程：

```
brainstorming → writing-plans → TDD 编码 → code-review → verification
```

**brainstorming**：创建功能或组件前自动触发。先和你讨论需求边界、技术选型、实现方案，确认对齐后才进入下一步。

**writing-plans**：需求确认后分解为任务清单，每个任务有明确验收标准。

**编码纪律类 Skill**（由 `using-superpowers` 主 Skill 根据上下文自动匹配并触发）：

| Skill | 触发时机 | 作用 |
|---|---|---|
| test-driven-development | 实现功能或修复 bug 前 | 先写失败测试再写实现。甚至会删除先于测试编写的代码——防止先写代码再补测试 |
| systematic-debugging | 遇到 bug、测试失败时 | 按固定流程定位问题，而非随机尝试 |
| requesting-code-review | 完成主要实现步骤后 | 自动审查代码质量 |
| verification-before-completion | 声称工作完成前 | 强制运行验证命令，有证据才能声称完成 |
| dispatching-parallel-agents | 2+ 个独立任务可并发时 | 自动触发并行执行 |

Superpowers 解决了工程纪律问题：有 TDD 兜底、有 Code Review 把关、有 Git Worktree 分支隔离。`using-superpowers` 作为主 Skill，会根据当前上下文自动匹配并触发对应 Skill。

但 brainstorming 的设计文档仅保存为单次文件（`docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`），不具备 OpenSpec 那样按版本归档、增量合并的能力。下次 brainstorm 创建新文件覆盖工作目录中的上下文，旧版本仅存于 git 历史。

### gstack：全流程工程审计与发布管理

gstack 是 Y Combinator CEO Garry Tan 开源的 Claude Code 技能包，包含 23 个工具化的工程角色。与本文工作流直接相关的核心命令：

| 命令 | 角色 | 作用 |
|---|---|---|
| `/autoplan` | 自动审计管线 | 串行运行 CEO/设计/工程/DX/Codex 五轮审查并自动决策。读取磁盘上的设计文档，按 6 条决策原则自动输出审计报告，仅在最终审批门停留 |
| `/review` | 代码审查 | 分析当前分支 diff 与 base branch 的差异，检查 SQL 安全、LLM 信任边界违反、条件副作用等结构性缺陷。自动修复明显问题 |
| `/ship` | 发布管理 | 同步 base 分支、运行测试、审计覆盖率、更新版本号和 CHANGELOG、创建 PR。一键完成从代码到 PR 的全流程 |
| `/qa` | QA 测试 | 打开真实浏览器测试页面，发现 bug 并生成回归测试 |
| `/cso` | 安全审计 | OWASP Top 10 + STRIDE 威胁建模 |
| `/investigate` | Bug 调试 | 系统化根因追踪，三次修复失败后停止并上报 |

---

## 能力矩阵：重合与独特

### 各自的短板

| 能力 | OpenSpec | OhMyOpenCode | Superpowers | gstack |
|---|---|---|---|---|
| 需求规格化 | ✅ propose（四份文档） | ❌ 无原生支持 | ⚠️ brainstorming（单次文件） | ❌ 不擅长 |
| 方案审计 | ⚠️ 无强制架构图 | ✅ Oracle 代理咨询 | ❌ 无 | ✅ /autoplan（自动审计管线） |
| 任务分解 | ✅ tasks.md（持久化） | ✅ Prometheus + Atlas | ✅ writing-plans | ✅ 自动测试矩阵 |
| 多模型编排 | ❌ | ✅ 分类代理自动路由 | ❌ | ❌ |
| TDD 强制 | ❌ | ❌ 不强制 | ✅ 自动触发 | ❌ |
| 代码审查 | ❌ | ❌ 无原生审查工作流 | ✅ 任务级自动触发 | ✅ /review（diff 级结构审查） |
| 完成前验证 | ❌ | ✅ lsp_diagnostics | ✅ 自动触发 | ✅ /ship（发布前全流程检查） |
| 规格持久化 | ✅ 文件级归档 | ❌ | ⚠️ 单次覆盖 | ❌ |
| 发布管理 | ❌ | ❌ | ⚠️ finishing-a-branch | ✅ /ship（版本号+CHANGELOG+PR） |
| 并行执行 | ❌ | ✅ 后台代理并行 | ✅ dispatching-parallel-agents | ❌ |
| 浏览器测试 | ❌ | ✅ playwright skill | ❌ | ✅ /qa（原生集成） |
| 安全审计 | ❌ | ❌ | ❌ | ✅ /cso（独一无二） |
| Git 工作流 | ❌ | ✅ git-master skill | ✅ using-git-worktrees（编码前隔离） | ✅ /ship 管理发布（版本+CHANGELOG+PR），不管理分支创建 |

### 独一无二的不可替代性

| 工具 | 独一无二的能力 | 为什么不可替代 |
|---|---|---|
| **OpenSpec** | 持久化规格文档体系（proposal + specs + design + tasks） | 需求不会随对话消失，新成员可读，三个月后仍可追溯决策理由 |
| **OhMyOpenCode** | 多模型编排 + 原生并行基础设施 | 前端用 Gemini、逻辑用 GPT、规划用 Claude，各尽其能；5+ 代理并行执行 |
| **Superpowers** | TDD 铁律（删除先于测试的代码）+ 自动触发编码纪律 | 保证先测试后代码，两阶段审查（规格合规 + 代码质量），系统调试 4 阶段流程 |
| **gstack** | 角色化自动审计管线 + 发布闭环 + 真实浏览器测试 | CEO/设计/工程/DX 四视角自动审查；一键 ship 到 PR；/qa 打开真实浏览器 |

### 能力重合时的选择

| 重合能力 | 涉及工具 | 选择建议 | 原因 |
|---|---|---|---|
| **任务分解** | OpenSpec tasks.md vs Superpowers writing-plans | **选 OpenSpec** | tasks.md 持久化归档，writing-plans 单次覆盖 |
| **代码审查** | Superpowers 任务级 vs gstack diff 级 | **两者都用** | 任务级在实现中把关，diff 级在完成后做结构审查 |
| **Git 工作流** | worktrees（编码前隔离） vs ship（完成后发布） | **两者在不同阶段** | ship 管理发布（版本+CHANGELOG+PR），worktrees 管理编码前隔离。禁用 worktrees 是因为隔离目录无法访问 openspec/ 和 .omo/，而非 ship 替代了它 |
| **调试** | Superpowers systematic-debugging vs gstack /investigate | **选 Superpowers** | 4 阶段系统化流程，与 TDD 衔接更紧密 |
| **浏览器测试** | OhMyOpenCode playwright skill vs gstack /qa | **选 gstack** | /qa 原生集成审查就绪仪表板，自动生成回归测试 |
| **并行执行** | OhMyOpenCode 后台代理 vs Superpowers dispatching-parallel-agents | **选 OhMyOpenCode** | 基础设施级并行，支持跨模型、跨任务类型的真正并行 |

---

## 四者配合：正确的工作流

### 两条路径的选择

四剑客组合不是唯一的正确路径。根据项目规模和团队成熟度，有两条可选路线：

| 路径 | 步骤 | 适合场景 | 优势 | 劣势 |
|---|---|---|---|---|
| **路径 A：纯 OpenSpec** | explore → propose → apply → archive | 小型项目、单兵作战、快速原型 | 简洁，无需配置其他工具 | 无 TDD 强制、无 Code Review、无审计 |
| **路径 B：四剑客组合** | explore → propose → autoplan → apply/start-work → review → ship → archive | 生产项目、团队协作、需要工程纪律 | TDD 强制、多模型并行、自动审计、一键发布 | 工具多、配置复杂、集成需要显式桥接 |

本文默认讲解**路径 B**，但会标注哪些步骤需要手动桥接、哪些是原生集成。

### 为什么是这个顺序

```
OpenSpec（探索+规格化）        gstack（审计）         OpenSpec / OhMyOpenCode（编码）       gstack（审查）         gstack（发布）      OpenSpec（归档）
    ↓                             ↓                              ↓                           ↓                    ↓                    ↓
┌────────────────────┐    ┌────────────────┐    ┌─────────────────────────────┐    ┌────────────┐    ┌────────────┐    ┌────────────────────┐
│ /opsx:explore      │    │  /autoplan     │    │  /opsx:apply（原生执行）    │    │  /review   │    │  /ship     │    │  /opsx:archive     │
│ （一句话需求→思路） │    │ 自动审计管线   │    │  或                         │───→│ diff 审查   │───→│ 版本+PR    │───→│ 归档变更           │
│        ↓           │    │ CEO审查       │    │  /start-work（增强执行）*   │    │ 结构性缺陷  │    │            │    │                    │
│ /opsx:propose      │───→│ 设计审查       │    │  Superpowers 自动触发       │    │ 自动修复    │    │            │    │                    │
│ 生成四份文档       │    │ 工程审查       │    │  TDD + code-review          │    │            │    │            │    │                    │
│ proposal.md       │    │ DX审查        │    │  verification               │    │            │    │            │    │                    │
│ design.md         │    └────────────────┘    └─────────────────────────────┘    └────────────┘    └────────────┘    └────────────────────┘
│ specs/            │
│ tasks.md          │
└────────────────────┘

* /start-work 需要 AGENTS.md 中显式桥接指令，详见下文
```

**完整流程（8 步）：**

| 步骤 | 命令 | 主导工具 | 产出 | 备注 |
|---|---|---|---|---|
| 0 | `/opsx:explore` | OpenSpec | 思路澄清、方案对比、边界确认 | |
| 1 | `/opsx:propose <需求>` | OpenSpec | 需求产物（四份文档） | |
| 2 | 人工审阅 proposal.md、design.md | 你 | 确认范围、技术方案无偏差 | |
| 3 | `/autoplan` | gstack | 自动审计报告（架构/测试/风险） | 需先运行桥接脚本将 OpenSpec 产物复制到 gstack 路径 |
| 4 | `/opsx:apply`（方式一，推荐）或 `/start-work`（方式二，暂不推荐） | OpenSpec 或 OhMyOpenCode | 按 tasks.md 实现代码 | 方式一原生支持 Superpowers TDD；方式二需 oh-my-superpowers fork 和桥接脚本 |
| 5 | `/review` | gstack | diff 审查 + 自动修复 | |
| 6 | `/ship` | gstack | PR 创建 | |
| 7 | `/opsx:archive` | OpenSpec | 归档变更 | |

**Step 0（explore）是起点**。无论是一句话需求还是一个模糊点子，都从 `/opsx:explore` 开始。如果需求已经很清晰（如"加个 JWT 登录"），explore 可能只需要 1-2 轮确认边界，然后立即进入 propose；如果需求模糊（如"我想做个工具"），explore 可能需要 3-5 轮讨论才能收敛。但无论哪种情况，**explore 都是不可跳过的第一站**——它确保后续生成的四份文档基于经过讨论的真实意图，而非 AI 对一句话的自行解读。

**Step 1（propose）是结构化的转折点**。explore 的输出是讨论记录，propose 的输出是四份正式文档（proposal + design + specs + tasks）。gstack 的 `/autoplan` 需要读取这些设计文档来审计，编码阶段需要 tasks.md 来执行。没有 OpenSpec 的产物，后续步骤缺少审计和执行的输入。

**Step 3（autoplan）在 propose 之后、apply 之前**，因为审计应在编码前完成。如果在编码后再审计，发现架构问题已经晚了——代码写完了，重构成本很高。

**Step 4 的分支隔离由 AGENTS.md 前置规则自动处理**。禁用 Superpowers `using-git-worktrees` 的原因不是"不需要分支隔离"，而是 worktree 的隔离目录无法访问 `openspec/changes/` 和 `.omo/` 等共享产物。分支隔离本身仍然是必须的——它由 AGENTS.md 中的声明式规则自动执行：Sisyphus 在收到任何编码指令（`/opsx:apply`、`/start-work` 等）之前，先检查当前分支，如果是 main/master，自动创建 feature 分支并切换过去。这不是手动步骤，而是**编码为规则的工程纪律**。

**Step 4 的执行阶段：TDD 是强制纪律**

执行阶段的核心不是"谁来写代码"，而是"代码必须以什么纪律写出来"。在这个工作流中，**Superpowers TDD 是强制铁律**——先写测试再写实现，否则删除已写代码。

两种执行方式的区别在于"谁来调度任务"和"TDD 在哪生效"：

- **方式一（原生，推荐）**：`/opsx:apply` —— OpenSpec 原生的任务执行器。直接读取 `openspec/changes/<id>/tasks.md` 并逐个执行。如果已安装 Superpowers，TDD 会在 apply 的每个任务粒度内自动触发（RED-GREEN-REFACTOR）。这是 OpenSpec 官方支持与 Superpowers 集成的路径（OpenSpec PR #970 合并了 `superpowers-bridge` schema）。无需额外桥接配置，** today 就能跑通**。

- **方式二（增强，暂不推荐）**：`/start-work` —— OhMyOpenCode Atlas 接管任务调度，按类别将任务路由到不同模型（前端→Gemini、逻辑→GPT）。但存在两个已知限制：
  1. Atlas 读取 `.omo/plans/*.md`（Prometheus 生成的计划），**不会自动扫描 `openspec/changes/` 下的 `tasks.md`**；
  2. Superpowers 与 OhMyOpenCode **架构不兼容**（Superpowers Issue #352 被 upstream 关闭为 "won't fix"），TDD 无法在 Atlas 中自动触发。
  要使用方式二，需先安装社区 fork `oh-my-superpowers`，再运行桥接脚本将 `tasks.md` 复制到 `.omo/plans/`。社区 fork 的维护状态不确定，因此**当前不推荐在生产中使用方式二**。

**如何选择方式一还是方式二？**

| 条件 | 推荐方式 | 原因 |
|---|---|---|
| 第一次尝试这个工作流 | **方式一** `/opsx:apply` | 先跑通基础流程，再逐步叠加工具 |
| 需要前端 + 后端并行开发 | **方式二** `/start-work` | Atlas 自动将 UI 任务路由到 Gemini，逻辑任务路由到 GPT |
| 需要多模型并行加速 | **方式二** `/start-work` | Atlas 的分类路由让每类任务都用最合适的模型 |
| 快速原型，验证想法 | **方式一** `/opsx:apply` | 减少配置开销，focus 在功能验证 |
| 任务依赖复杂，需并行 | **方式二** `/start-work`（需 oh-my-superpowers fork） | Atlas 分类路由 + fork 提供的并行能力。生产环境暂不推荐 |

> **注意**：TDD 不是"可选增强"，而是 Superpowers 的强制铁律。方式一中，TDD 在 `/opsx:apply` 的每个任务粒度内自动触发。方式二因 Superpowers 与 Atlas 的架构冲突，TDD 需通过 `oh-my-superpowers` fork 实现——当前暂不推荐。无论选哪种方式，RED-GREEN-REFACTOR 都是不可跳过的。

**Step 5（review）在 apply/start-work 之后**，因为这是对完整 diff 的结构性审查（而非单个任务级的 code-review）。gstack 的 review 检查的是跨文件的结构性缺陷——SQL 注入、信任边界违反、竞态条件——这些是任务级 code-review 覆盖不到的。

**Step 7（archive）在 ship 之后执行**。归档必须发生在发布确认之后，否则变更尚未定型就归档会丢失上下文。

### 为什么第一步是 `/opsx:explore`，而不是其他组件？

四个工具都有"讨论需求"的能力，但它们的定位、产出形式和使用时机完全不同。如果把它们都放在第一步，会互相干扰：

| 工具/命令 | 定位 | 产出 | 为什么不适合做第一步 |
|---|---|---|---|
| **Superpowers brainstorming** | 需求讨论 + 方案对比 | 单次设计文件（`docs/superpowers/specs/...`） | 产物不持久、不版本化；与 OpenSpec propose 功能重叠，**已在 AGENTS.md 中禁用** |
| **OhMyOpenCode Prometheus** | 面试式需求澄清 + 任务规划 | `.omo/plans/` 目录下的详细计划 | 它是**规划器**而非探索器——假设需求已知，负责把需求拆成任务，不负责帮你理清"到底该做什么" |
| **gstack /office-hours** | CEO 视角产品发现 | 设计文档（写往 `~/.gstack/projects/`） | 偏向商业价值和用户痛点，不擅长技术方案对比和边界条件梳理 |
| **OpenSpec /opsx:explore** | 规格前探索 | 讨论记录（无固定格式，可随时转为 propose） | 唯一"无结构约束→结构化产出"的桥梁：先自由讨论，收敛后再生成四份正式文档 |

**决策过程**：

1. **排除 brainstorming**：Superpowers 的 brainstorming 与 OpenSpec propose 在"收到新需求时"触发条件重叠。如果两者同时启用，AI 会先触发 brainstorming 生成一份设计文件，再触发 propose 生成四份文档——你会得到两套不一致的产物。AGENTS.md 中已明确禁用 brainstorming，由 OpenSpec 接管需求阶段。

2. **排除 Prometheus**：Prometheus 是 OhMyOpenCode 的规划代理，它在 `/start-work` 阶段被 Atlas 调用。它的职责是"把已确认的需求拆成可执行的任务"，而非"帮你理清需求本身"。如果你给 Prometheus 一个模糊点子，它会强行拆出一个计划——但这个计划可能建立在错误的假设上。

3. **排除 /office-hours**：gstack 的 `/office-hours` 是产品发现工具，问你六个 forcing questions 来挖掘用户痛点。它很有价值，但属于"产品管理"层而非"工程工作流"层。如果你的需求是"给现有系统加个缓存层"，/office-hours 会追问"用户真的需要缓存吗？"——这偏离了工程执行的主线。

4. **选择 `/opsx:explore`**：它是唯一兼顾"自由讨论"和"向结构化过渡"的工具。你可以从一句话需求开始，AI 通过 clarifying questions 帮你梳理边界，对比 2-3 个技术方案，讨论 trade-offs。当思路清晰后，**同一个对话上下文**可以直接过渡到 `/opsx:propose`——不需要切换工具、不需要重复输入上下文。这是其他三个工具做不到的连续性。

**一句话总结**：explore 是"想清楚"，propose 是"写下来"，autoplan 是"审一遍"，start-work 是"做出来"，ship 是"发出去"。其他工具的"讨论"功能要么被禁用（brainstorming），要么不在正确的阶段（Prometheus、/office-hours）。

### Core Profile vs Extended Profile：选哪个？

OpenSpec 提供两个 profile。本文默认使用 **core profile**（8 步流程），但 **extended profile** 也是官方支持的正式选项，适合需要额外验证闸口的团队。

**core profile 命令**：

| 命令 | 作用 |
|---|---|
| `/opsx:explore` | 探索模式 |
| `/opsx:propose` | 生成四份文档 |
| `/opsx:apply` | 按 spec 实现代码 |
| `/opsx:sync` | 合并增量 spec |
| `/opsx:archive` | 归档变更 |

**extended profile 额外命令**：

| 命令 | 作用 | 为什么存在 |
|---|---|---|
| `/opsx:verify` | 检查代码实现是否与 specs/ 中的行为规格一致 | 显式校验"代码做了规格要求的事"，而非依赖测试间接推断 |
| `/opsx:ff` | 快速前进：一次性生成所有 artifacts | 跳过逐步交互，适合经验丰富的用户 |
| `/opsx:new` | 新建变更脚手架 | 手动控制 artifact 生成节奏 |
| `/opsx:continue` | 基于依赖生成下一个 artifact | 增量式规划 |
| `/opsx:bulk-archive` | 批量归档多个变更 | 大型项目清理 |
| `/opsx:onboard` | 引导式教程 | 新团队上手 |

**为什么本文默认推荐 core profile？**

在这个四工具组合中，验证已被三层机制覆盖：

| 验证层级 | 工具 | 覆盖的检查 |
|---|---|---|
| **任务级** | Superpowers `verification-before-completion` | 每个任务完成前强制运行测试 |
| **结构级** | gstack `/review` | diff 级结构缺陷（SQL 注入、信任边界、竞态条件） |
| **发布级** | gstack `/ship` | 完整测试套件 + 覆盖率审计 |

这三层已经覆盖了 `/opsx:verify` 的核心价值（"实现是否符合规格"）。因此 core profile 的 8 步流程对大多数团队足够。

**什么时候应该切换到 extended profile？**

| 场景 | 推荐 profile | 原因 |
|---|---|---|
| 小型项目，团队熟悉 AI 工作流 | **core** | 8 步简洁，验证由 Superpowers + gstack 覆盖 |
| 大型项目，规格文档是合规要求 | **extended** | `/opsx:verify` 提供显式"规格→代码"对齐报告，供审计留痕 |
| 多团队协作，需要批量归档 | **extended** | `/opsx:bulk-archive` 管理大量变更 |
| 新团队上手，需要引导 | **extended** | `/opsx:onboard` 提供交互式教程 |
| 测试覆盖率不足，希望多一层保险 | **extended** | `/opsx:verify` 作为 ship 前的补充检查 |

**切换方式**：

```bash
openspec config profile  # 选择 expanded
openspec update            # 刷新 AI 指令
```

如果选择 extended profile，8 步流程变为 **9 步**：

```
explore → propose → 审阅 → autoplan → start-work → review → verify → ship → archive
```

`/opsx:verify` 的插入位置在 `/review` 之后、`/ship` 之前——作为"结构审查已确认安全，现在核对是否严格遵循了规格"的专门步骤。

### 如何确保不发生冲突

三者共用的关键冲突点是技能（Skill）触发条件重叠。以下逐一解决：

| 冲突点 | 触发时机 | 解决方案 |
|---|---|---|
| brainstorming vs propose | 收到新需求时 | 在 AGENTS.md 中禁用 brainstorming，由 propose 替代 |
| writing-plans vs tasks.md | 设计文档确定后 | 在 AGENTS.md 中禁用 writing-plans，由 tasks.md 替代 |
| using-git-worktrees 与共享产物 | 开始编码时 | 禁用 worktrees（隔离目录无法访问 openspec/ 和 .omo/），改为 AGENTS.md 前置规则自动创建分支 |
| TDD vs apply | 开始实现任务时 | 方式一（/opsx:apply）中 Superpowers TDD 自动触发；方式二（/start-work）与 Superpowers 不兼容，需 oh-my-superpowers fork |
| code-review vs review | 代码完成时 | 不冲突：code-review 在任务级触发（start-work 内部），review 在 diff 级触发（完成后） |

**核心原则**：通过 AGENTS.md 的优先级机制（AGENTS.md > Skills > 系统提示词），声明式地路由技能触发行为。Superpowers 的技能不会在 start-work 之外意外触发，gstack 的审计会在正确的时间读取正确的输入。

---

## AGENTS.md 配置（关键）

以下 AGENTS.md 配置是四剑客正常协作的基石。**没有它，四个工具会在同一需求上打架。**

在项目根目录的 `AGENTS.md` 中添加以下内容：

```markdown
## AI 工作流路由（OpenSpec + OhMyOpenCode + Superpowers + gstack）

### 新功能开发流程

所有新功能必须遵循以下 8 步流程。第 4 步有两种执行方式，按需选择：

0. `/opsx:explore <一句话需求或点子>` — 讨论、对比方案、梳理边界（需求清晰时可快速通过）
1. `/opsx:propose <经梳理后的需求>` — 生成 proposal、design、specs、tasks 四份文档
2. 人工审阅 `proposal.md`（重点检查 Out of Scope）和 `design.md`
3. `/autoplan` — 自动执行五轮审查（CEO + 设计 + 工程 + DX + Codex）
   - 先运行桥接脚本将 OpenSpec 产物复制到 gstack 路径，再执行审计
   - 输出架构图、失败模式、测试矩阵
4. 编码执行（二选一）：
   - **方式一（基础）**：`/opsx:apply` — OpenSpec 原生执行，直接读取 tasks.md
   - **方式二（增强）**：`/start-work` — Atlas 执行，需 AGENTS.md 桥接（见下方桥接指令）
5. `/review` — 审查完整 diff 的结构性缺陷
6. `/ship` — 运行测试、更新版本、创建 PR
7. `/opsx:archive` — 归档变更到 archive 目录（在 /ship 完成后执行）

### 桥接指令（关键）

**问题**：gstack `/autoplan` 不会自动读取 `openspec/changes/` 下的文档（它预期路径是 `~/.gstack/projects/<slug>/`）；Atlas（`/start-work`）不会自动读取 OpenSpec 的 `tasks.md`（它读取 `.omo/plans/*.md`）。需要显式桥接。

**方案 A：最小桥接（推荐新手和当前所有用户）**

直接使用方式一 `/opsx:apply` 执行编码。`/autoplan` 运行前先执行桥接脚本：

```bash
> powershell -ExecutionPolicy Bypass -File scripts/bridge-to-gstack.ps1
> /autoplan
```

脚本会自动将 `openspec/changes/<latest>/` 下的 `proposal.md`、`design.md`、`specs/` 复制到 `~/.gstack/projects/<slug>/`，使 gstack 按原生路径找到审计输入。

**方案 B：完整桥接（仅推荐方式二探索者）**

如果你已安装 `oh-my-superpowers` 社区 fork 并坚持使用方式二 `/start-work`，需额外配置两个桥接：

1. **gstack 桥接**：同方案 A，运行 `scripts/bridge-to-gstack.ps1`
2. **OMO 桥接**：运行 `scripts/bridge-to-omo.ps1` 将 `tasks.md` 转换为 `.omo/plans/<id>.md`

然后 Atlas 才能从 `.omo/plans/` 加载任务并分类路由。注意：此路径依赖社区 fork 的维护状态，生产环境暂不推荐。

### 技能启用/禁用（关键路由）

技能按以下规则启用或禁用，防止功能重叠：

- **brainstorming**：禁用（与 OpenSpec propose 功能重叠。propose 已替代 brainstorming）
- **writing-plans**：禁用（与 OpenSpec tasks.md 功能重叠。tasks.md 已替代 writing-plans）
- **using-git-worktrees**：禁用（worktree 隔离目录无法访问 openspec/changes/ 等共享产物，且 gstack 的 autoplan/review/ship 需在主工作区运行。分支隔离由下方前置规则自动处理，不依赖此 skill）
- **test-driven-development**：启用（在 `/opsx:apply` 的每个任务粒度内自动触发 RED-GREEN-REFACTOR）
- **requesting-code-review**：启用（在 `/opsx:apply` 的每个任务完成后触发任务级审查）
- **verification-before-completion**：启用（每个任务完成前强制运行验证命令）
- **dispatching-parallel-agents**：启用（在 `/opsx:apply` 中，tasks.md 存在 2+ 个无依赖任务时由 Superpowers 自动并行执行。方式二 `/start-work` 中 Atlas 自带并行调度，两者不冲突因方式二暂不启用）
- **systematic-debugging**：启用（遇到测试失败或异常行为时执行 4 阶段定位流程）

### 分支隔离前置规则（自动执行）

```markdown
## 分支隔离规则（不可跳过）

在执行任何会产生代码变更的命令之前（包括 `/opsx:apply`、`/start-work` 等）：
1. 检查当前 git 分支
2. 如果是 main 或 master：
   - 读取 `openspec/changes/` 下最新的变更目录名作为 change-id
   - 运行 `git checkout -b feature/<change-id>`
   - 切换成功后继续执行原命令
3. 如果已经是 feature 分支：直接继续执行
4. 如果既不是 main 也不是 feature 分支：询问用户是否继续

此规则优先级高于所有 skill 和系统提示词。确保 main 始终可部署。
```

### gstack 路由映射

当用户需求匹配以下场景时自动调用对应 gstack 命令：
- 新功能开发 → 遵循上方 8 步流程
- 方案审计 / 设计评审 → 先运行桥接脚本，再运行 `/autoplan`
- 代码审查 / diff 检查 → 运行 `/review`
- 发布 / 创建 PR → 运行 `/ship`（完成后立即自动归档）
- Bug 调试 → 运行 `/investigate`
- 安全审计 → 运行 `/cso`
- QA 测试 → 运行 `/qa`

### 发布后归档规则

`/ship` 运行成功后，AI 必须**立即且自动**执行 `/opsx:archive`。
如果 archive 因任何原因失败，AI 必须明确提示用户："归档失败，请手动运行 /opsx:archive，变更 ID：<id>"。
不要依赖用户记得归档——这是 AI 的强制纪律。

### OhMyOpenCode 分类路由

Sisyphus 在委派任务时按以下规则选择类别：
- 前端工作（UI/UX/样式/动画）→ `visual-engineering`（Gemini 3.1 Pro）
- 深度逻辑 / 复杂架构 → `ultrabrain`（GPT-5.5 xhigh）
- 架构咨询 / 调试难题 → `oracle`（GPT-5.5）
- 文档 / 技术写作 → `writing`（Kimi K2.5）
- 快速修复 / 单文件修改 → `quick`（GPT-5.4-mini）
```

### 配置优先级详解

```
AGENTS.md > Superpowers 技能 > 系统提示词
```

这意味着：

1. **AGENTS.md 中声明的规则优先级最高**。如果 AGENTS.md 说"禁用 brainstorming"，即使 Superpowers 的 brainstorming skill 被触发条件匹配，也不会执行。
2. **Superpowers 的 `using-superpowers` 主 Skill** 会自动匹配当前上下文的 skill，但在触发前会检查 AGENTS.md 中是否有禁用声明。
3. **gstack 的 AGENTS.md 路由规则** 是第二层映射——它回答的是"用户这句话该调哪个命令"而非"该不该禁用某个技能"。

所以四者的协作机制可以总结为：

| 层 | 作用 | 谁负责 |
|---|---|---|
| AGENTS.md | 声明式路由规则 | 你（项目配置） |
| OhMyOpenCode | 多模型编排与并行执行 | Sisyphus + Atlas |
| Superpowers skills | 按上下文自动匹配触发 | 主 Skill 框架 |
| gstack commands | 按需手动或自动调用 | 你和 AI |

### 反模式：不要这样做

**❌ 把 OhMyOpenCode 当 Claude Code 用**
OhMyOpenCode 不是 Claude Code 的换皮。它的核心价值是多模型编排和并行执行。如果你只用一个模型、不触发后台代理、不利用分类路由，那你只发挥了 10% 的能力。

**❌ 同时启用 brainstorming 和 propose**
两者都会在收到新需求时尝试干预。结果是 AI 先触发 brainstorming 问一轮问题，再触发 propose 又生成一轮文档，最后你得到两套不统一的产物。**禁用 brainstorming 是唯一正确的选择。**

**❌ 假设 Atlas 会自动发现 OpenSpec 的 tasks.md**
Atlas 读取 `.omo/plans/*.md`（Prometheus 生成的计划），不会自动扫描 `openspec/changes/`。如果不配置桥接就运行 `/start-work`，Atlas 要么使用自己的计划（与 OpenSpec 无关），要么报错找不到计划。**当前推荐直接使用方式一 `/opsx:apply`**。方式二需要 oh-my-superpowers fork 和桥接脚本，暂不推荐。

**❌ 在 apply 过程中手动调 review**
Superpowers 的 `requesting-code-review` 已在每个任务粒度自动触发（方式一 `/opsx:apply`）。此时手动调 gstack 的 `/review` 会触发冗余审查。`/review` 的正确时机是编码完成之后——对整个 diff 的统一结构性审查。

**❌ 跳过 autplan 直接 start-work**
审计在编码前完成，才能避免架构问题拖到代码写完后才发现。autoplan 的五轮审查（CEO + 设计 + 工程 + DX + Codex）是建筑图纸的审核阶段，跳过后面的重构成本会很高。

**❌ 在 main 分支上执行 apply/start-work**
如果 AGENTS.md 中的分支隔离规则未生效，编码会直接修改 main。main 应始终处于可部署状态，所有编码工作必须在 feature 分支上进行。禁用 `using-git-worktrees` 不等于不要分支隔离——AGENTS.md 的前置规则会在编码前自动检查并创建 feature 分支。如果规则缺失，手动执行 `git checkout -b feature/<change-id>` 作为兜底。

**❌ 在 apply 阶段叠加太多工具**
如果你是第一次尝试这个工作流，不要一次性启用所有工具。推荐渐进式采纳：
- 第 1 周：只用 OpenSpec（explore → propose → apply → archive）
- 第 2 周：加入 gstack（+ autoplan + review + ship）
- 第 3 周：加入 Superpowers（TDD 强制）
- 第 4 周：加入 OhMyOpenCode（多模型并行）

一次性启动所有工具，配置复杂度和调试成本会指数级增长。

---

## 工具桥接脚本（必需）

以下脚本是让 gstack `/autoplan` 能读取 OpenSpec 产物的必要配置。在 repo 根目录创建 `scripts/` 文件夹并放置这两个脚本。

### `scripts/bridge-to-gstack.ps1`

在运行 `/autoplan` 之前执行：

```powershell
# 将 OpenSpec 产物复制到 gstack 原生路径
$changeDir = Get-ChildItem openspec\changes -Directory |
    Sort-Object LastWriteTime -Descending | Select-Object -First 1

if (-not $changeDir) {
    Write-Error "openspec/changes/ 为空，先运行 /opsx:propose"
    exit 1
}

$slug = $changeDir.Name
$dest = "$env:USERPROFILE\.gstack\projects\$slug"
New-Item -ItemType Directory -Force -Path $dest | Out-Null

Copy-Item "$($changeDir.FullName)\proposal.md" "$dest\" -Force
Copy-Item "$($changeDir.FullName)\design.md" "$dest\" -Force
if (Test-Path "$($changeDir.FullName)\specs") {
    Copy-Item "$($changeDir.FullName)\specs" "$dest\" -Recurse -Force
}

Write-Host "✓ OpenSpec artifacts bridged to ~/.gstack/projects/$slug/"
```

> **为什么需要这个脚本？** gstack `/autoplan` 读取的是 `~/.gstack/projects/<slug>/` 下的设计文档，不会自动扫描 `openspec/changes/`。脚本将 OpenSpec 产物复制到 gstack 原生路径，使审计管线能基于正确的输入运行。

### `scripts/bridge-to-omo.ps1`（仅方式二需要，暂不推荐）

如果你已安装 `oh-my-superpowers` fork 并坚持使用方式二 `/start-work`，需先将 `tasks.md` 转换为 Atlas 可读的 `.omo/plans/` 格式：

```powershell
$changeDir = Get-ChildItem openspec\changes -Directory |
    Sort-Object LastWriteTime -Descending | Select-Object -First 1

$planDir = ".omo\plans"
New-Item -ItemType Directory -Force -Path $planDir | Out-Null

$tasksMd = "$($changeDir.FullName)\tasks.md"
if (-not (Test-Path $tasksMd)) {
    Write-Error "tasks.md not found"
    exit 1
}

$planContent = @"
# Plan: $($changeDir.Name)
$(Get-Content $tasksMd -Raw)
"@

Set-Content -Path "$planDir\$($changeDir.Name).md" -Value $planContent
Write-Host "✓ tasks.md bridged to .omo/plans/$($changeDir.Name).md"
```

---

## 完整工作流实战

分两个场景演示：场景 A 是你已经有明确需求（入口 A），场景 B 是你只有一个模糊点子（入口 B）。

---

### 场景 A：已有明确需求（入口 A）

目标：用户认证 API（Express + MongoDB + JWT）。需求已经清晰，直接 propose。

#### Step 1：需求规格化（OpenSpec）

```bash
> /opsx:propose User auth API with Express + MongoDB + JWT.
> Features: registration (username+email+password), login (return JWT),
> get current user (requires auth).
> Security: bcrypt password encryption, JWT auth for private endpoints.
```

OpenSpec 生成四份文档。**你的动作**：打开 `proposal.md`，重点检查 **Out of Scope** 部分——确认 AI 没有自行添加 OAuth 或密码重置功能。打开 `design.md`，确认技术决策合理。如果有偏差，直接编辑文件修正。

### Step 2：确认需求文档

花 3 分钟检查以下内容：
- `proposal.md` 的 Out of Scope 防止了哪些不必要的功能膨胀？
- `design.md` 的技术选型是否合理？JWT 密钥是否提到环境变量？
- `specs/` 的行为规格是否覆盖了注册→登录→获取用户的完整路径？
- `tasks.md` 的任务粒度是否都在 2-5 分钟？

### Step 3：自动审计（gstack autoplan）

运行 `/autoplan` 之前，先执行桥接脚本将 OpenSpec 产物复制到 gstack 预期路径：

```bash
> powershell -ExecutionPolicy Bypass -File scripts/bridge-to-gstack.ps1
> /autoplan
```

gstack 自动串行运行五轮审查（CEO + 设计 + 工程 + DX + Codex 对抗性审查），仅在最终审批门停留：

```
自动审计管线运行中...
├─ CEO审查 → 范围确认：6个文件（<8，通过）
├─ 设计审查 → 架构图生成
│   用户请求 → Express Router → AuthService → MongoDB → JWT 返回
├─ 工程审查 → 失败模式表
│   ├─ MongoDB 连接失败 → 返回 503
│   ├─ JWT 密钥未配置 → 启动时检查
│   └─ bcrypt work factor 上限 12
├─ DX审查 → 开发体验
├─ Codex对抗性审查 → 边界条件与假设挑战
└─ 最终审批门：autoplan 输出审计报告
    └─ 如无高风险，自动通过；如有，停在审批门等你确认
```

> **为什么需要桥接脚本？** gstack `/autoplan` 读取的是 `~/.gstack/projects/<slug>/` 下的设计文档，不会自动扫描 `openspec/changes/`。脚本将 `proposal.md`、`design.md`、`specs/` 复制到 gstack 原生路径，审计才能基于正确的输入运行。

### Step 4：编码执行（OpenSpec apply + Superpowers TDD）

```bash
> /opsx:apply
```

OpenSpec 读取 `tasks.md` 并逐个执行。如果已安装 Superpowers，TDD 在每个任务粒度自动触发：

```
Reading tasks.md:
- [ ] 1.1 Create ThemeContext
- [ ] 1.2 Add CSS custom properties
- [ ] 1.3 Implement localStorage persistence

Working on 1.1: Create ThemeContext...
├─ TDD: 写失败测试 (RED) ✓
├─ TDD: 写最小实现 (GREEN) ✓
├─ TDD: 重构保持通过 ✓
├─ Code Review → 通过 ✓
├─ Verification → 通过 ✓
✓ 1.1 Complete

Working on 1.2: Add CSS custom properties...
[Updates src/styles/globals.css]
✓ 1.2 Complete

...

所有任务完成 ✓
```

注意：Superpowers 的 `test-driven-development`、`requesting-code-review`、`verification-before-completion` 在此阶段自动生效。**你不需要手动触发任何 Superpowers 命令。**

> **为什么不展示方式二（/start-work）？** 方式二需要 `oh-my-superpowers` 社区 fork 和桥接脚本将 `tasks.md` 复制到 `.omo/plans/`，当前暂不推荐。如果未来 fork 稳定成熟，可以参照方式二的分类路由将 UI 任务派给 Gemini、逻辑任务派给 GPT——届时所有任务仍必须遵守 RED-GREEN-REFACTOR。

### Step 5：代码审查（gstack review）

start-work 完成后，对整个 diff 做结构性审查：

```bash
> /review
```

gstack 分析当前分支与 base branch 的差异：

```
审查结果：
├─ 自动修复: 2 个问题（硬编码字符串提取为常量）
├─ 需确认: 1 个问题
│   └─ JWT 密钥未从环境变量读取 → 已在 design.md 中声明，但实现中遗漏
│      → 自动修复已应用 ✓
└─ 未发现问题: SQL安全、信任边界、竞态条件
```

### Step 6+7：发布（gstack ship）+ 归档（OpenSpec archive）

```bash
> /ship
```

```
运行测试... 42 → 51 (+9)
更新版本号... v1.2.3 → v1.3.0
更新 CHANGELOG...
创建 PR... github.com/you/app/pull/42
```

```bash
> /opsx:archive
```

将当前变更归档到 `openspec/changes/archive/YYYY-MM-DD-<id>/`。归档完成后，下次会话 AI 读取的是干净的规格基线，不会把本次变更的规格混入新功能讨论中。

---

### 场景 B：只有模糊点子（入口 B）

目标："我想做个能帮助团队管理 API 文档的工具，但具体怎么做还没想清楚。"

#### Step 0：探索与梳理（OpenSpec explore）

```bash
> /opsx:explore
> 我想做一个团队内部用的 API 文档管理工具。
> 现在的问题是：我们用 Postman 但版本混乱，Swagger 注解又和代码耦合太紧。
> 想要一个解耦的方案，支持多环境切换，还能让非技术人员看懂。
```

`/opsx:explore` 会启动无结构约束的对话，AI 可能引导你讨论以下问题：

```
AI: 几个 clarifying questions：
1. "非技术人员看懂"意味着需要可视化界面，还是导出 PDF/Word 就够了？
2. "多环境切换"是指 dev/staging/prod 的 API 基地址切换，还是文档内容本身按环境区分？
3. "解耦"是指文档和代码仓库分离，还是文档格式不绑定特定框架？

你回答后，AI 可能提出 2-3 个方案：
├─ 方案 A：独立 Web 服务，手动维护文档，支持环境变量注入
├─ 方案 B：Git 驱动，Markdown + 元数据，CI 自动发布
└─ 方案 C：IDE 插件，直接读取代码注释生成文档，不侵入源码
```

经过 3-5 轮对话，你确认：**选方案 A，但文档格式用 Markdown 方便非技术人员编辑，环境切换通过前端配置实现**。

#### Step 1：需求规格化（OpenSpec propose）

思路清晰后，进入 propose：

```bash
> /opsx:propose Internal API docs portal. Markdown-driven, environment-aware,
> team-managed. Not code-coupled.
> Features: upload/edit Markdown docs, environment selector (dev/staging/prod),
> API endpoint registry, search, role-based access (viewer/editor/admin).
> Out of scope: auto-generation from code, CI/CD integration, versioning.
```

**关键区别**：此时你对范围、技术方向、边界条件已有判断，propose 生成的文档才会准确。如果一开始直接 propose，AI 可能自行选择"代码自动生成"或"CI 集成"等你并未打算做的功能。

后续步骤（Step 2-7）与场景 A 完全一致：人工审阅 → `/autoplan`（需桥接脚本） → `/opsx:apply` → `/review` → `/ship` → `/opsx:archive`。

---

## 安装与配置

### 前提条件

- OhMyOpenCode（OpenCode 插件安装）
- Node.js 20.19.0+（OpenSpec 需要）
- Git
- Bun（gstack 需要）

### 安装 OpenSpec

```bash
npm install -g @fission-ai/openspec@latest
cd your-project
openspec init
```

### 安装 gstack

在 AI 编程工具中运行：

```
> Install gstack: run git clone --single-branch --depth 1
  https://github.com/garrytan/gstack.git ~/.claude/skills/gstack
  && cd ~/.claude/skills/gstack && ./setup
```

### 安装 Superpowers

在 AI 编程工具中运行：

```
> /plugin install superpowers@claude-plugins-official
```

或者从 Superpowers 市场安装：

```
> /plugin marketplace add obra/superpowers-marketplace
> /plugin install superpowers@superpowers-marketplace
```

### 安装 OhMyOpenCode

按照 [OhMyOpenCode 官方文档](https://github.com/code-yeongyu/oh-my-openagent) 安装 OpenCode 插件。配置 `AGENTS.md` 启用 Sisyphus 主代理、Prometheus 规划器和 Atlas 执行器。注意：仓库已从 `oh-my-opencode` 更名为 `oh-my-openagent`，但 npm 包名保持不变。

### 配置 AGENTS.md

将上文"AGENTS.md 配置"部分的工作流路由规则添加到项目根目录的 `AGENTS.md` 中。如果 `AGENTS.md` 尚不存在，直接创建。

---

## 总结

这套组合的本质是**把人类的工程最佳实践（需求规格化、方案审计、多模型编排、TDD、Code Review、决策记录、发布管理）编码为 AI 必须遵守的规则**。关键不在于用多少个工具，而在于**正确的执行顺序和清晰的路由配置**。

四个工具的分工：

| 工具 | 负责阶段 | 核心价值 |
|---|---|---|
| OpenSpec | 需求规格化 + 归档 | 把一句话需求展开为结构化文档，永久保存设计决策 |
| OhMyOpenCode | 多模型编排 + 并行执行 | 按任务类型路由最优模型，多个专家并行工作 |
| Superpowers | 编码纪律 | 在编码阶段自动施加 TDD、Code Review、验证等纪律约束 |
| gstack | 方案审计 + 代码审查 + 发布管理 | 自动审计架构风险，审查代码缺陷，一键发布 |

默认 8 步流程（core profile）：**explore → propose → 审阅文档 → autoplan（需桥接脚本） → 创建分支 → apply（方式一，推荐） → review → ship → archive**。

编码执行推荐方式一 `/opsx:apply`（OpenSpec 原生，直接读取 `tasks.md`，Superpowers TDD 自动触发）。方式二 `/start-work`（Atlas 分类路由）因 Superpowers 与 OhMyOpenCode 架构不兼容，需 `oh-my-superpowers` 社区 fork 和桥接脚本，**当前暂不推荐**。如需额外规格对齐验证（extended profile），插入第 8 步 `/opsx:verify` 变为 9 步：review 之后、ship 之前运行。

AGENTS.md 是四者协作的"交通规则"——通过声明式路由防止技能打架，确保每个工具在正确的时间做正确的事。记住核心原则：**禁用 brainstorming 和 writing-plans**（由 OpenSpec 替代），**保留 TDD、code-review、verification**（在编码阶段自动生效），**gstack 的 autoplan、review、ship 按流程手动调用**，**OhMyOpenCode 的分类路由让每类任务都用最合适的模型**，**core profile 对大多数团队足够，extended profile 按需启用**，**编码前由 AGENTS.md 前置规则自动创建 feature 分支**（禁用 worktrees 不等于不要分支隔离）。

从小处开始：先用 OpenSpec 解决需求对齐问题，感觉执行效率不够就加 OhMyOpenCode，编码缺纪律就加 Superpowers，需要审计和发布管理就加 gstack。工具服务于目标，不是反过来。最终目标不是"让 AI 写更多代码"，而是**让 AI 生成的代码和有纪律的人类工程师写的代码一样可靠、可维护、可追溯**。

## 参考资料

- [code-yeongyu/oh-my-openagent — GitHub](https://github.com/code-yeongyu/oh-my-openagent)
- [Fission-AI/OpenSpec — GitHub](https://github.com/Fission-AI/OpenSpec)
- [obra/superpowers — GitHub](https://github.com/obra/superpowers)
- [garrytan/gstack — GitHub](https://github.com/garrytan/gstack)
- [OpenSpec 命令文档](https://github.com/Fission-AI/OpenSpec/blob/main/docs/commands.md)
- [gstack /autoplan SKILL.md](https://github.com/garrytan/gstack/blob/main/autoplan/SKILL.md)
- [gstack /ship SKILL.md](https://github.com/garrytan/gstack/blob/main/ship/SKILL.md)
