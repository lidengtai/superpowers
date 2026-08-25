# Superpowers — Code Wiki

> 版本：6.3.0 · License：MIT · 仓库：https://github.com/obra/superpowers
>
> 本文档基于对仓库源码的分析整理，描述项目整体架构、主要模块职责、关键代码与函数、依赖关系以及运行方式。当代码与本文档冲突时，以代码为准。

---

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 项目整体架构](#2-项目整体架构)
  - [2.1 核心设计哲学](#21-核心设计哲学)
  - [2.2 三层架构模型](#22-三层架构模型)
  - [2.3 跨 harness 集成三种形态](#23-跨-harness-集成三种形态)
  - [2.4 工作流总览](#24-工作流总览)
- [3. 目录结构](#3-目录结构)
- [4. 主要模块职责](#4-主要模块职责)
  - [4.1 `skills/` — 技能库（真相之源）](#41-skills--技能库真相之源)
  - [4.2 `hooks/` — Session 引导启动钩子](#42-hooks--session-引导启动钩子)
  - [4.3 各 harness 插件清单（dotdir）](#43-各-harness-插件清单dotdir)
  - [4.4 进程内插件扩展](#44-进程内插件扩展)
  - [4.5 `scripts/` — 构建与发布脚本](#45-scripts--构建与发布脚本)
  - [4.6 `tests/` 与 `evals/` — 测试体系](#46-tests-与-evals--测试体系)
  - [4.7 `docs/` — 文档与设计记录](#47-docs--文档与设计记录)
- [5. 核心技能详解](#5-核心技能详解)
- [6. 关键代码与函数说明](#6-关键代码与函数说明)
  - [6.1 `hooks/session-start`（Shape A 引导注入）](#61-hookssession-startshape-a-引导注入)
  - [6.2 `brainstorming/scripts/server.cjs`（可视化伴侣服务器）](#62-brainstormingscriptsservercjs可视化伴侣服务器)
  - [6.3 `.opencode/plugins/superpowers.js`（OpenCode 插件）](#63-opencodepluginssuperpowersjsopencode-插件)
  - [6.4 `.pi/extensions/superpowers.ts`（Pi 扩展）](#64-piextensionssuperpowerstspi-扩展)
  - [6.5 `.hermes-plugin/__init__.py`（Hermes 插件）](#65-hermes-plugin__init__pyhermes-插件)
  - [6.6 SDD 辅助脚本](#66-sdd-辅助脚本)
- [7. 依赖关系](#7-依赖关系)
  - [7.1 零运行时依赖设计](#71-零运行时依赖设计)
  - [7.2 跨 harness 能力矩阵](#72-跨-harness-能力矩阵)
  - [7.3 技能间调用关系](#73-技能间调用关系)
- [8. 项目运行方式](#8-项目运行方式)
  - [8.1 安装（按 harness）](#81-安装按-harness)
  - [8.2 本地开发与测试](#82-本地开发与测试)
  - [8.3 版本管理与发布](#83-版本管理与发布)
- [9. 贡献约束](#9-贡献约束)

---

## 1. 项目概述

**Superpowers** 是一套面向编码智能体（coding agent）的完整软件开发方法论，构建在一组可组合的 skills（技能）之上，并配合少量启动指令确保智能体真正使用这些技能。

它不是一个传统意义上的库或应用，而是一个**横跨多种编码智能体 harness（Claude Code、Codex、Cursor、Gemini CLI、OpenCode、Pi、Hermes、Antigravity、Kimi Code、Copilot CLI、Grok Build、Devin、Factory Droid 等）的插件包**。安装后，从会话开始的那一刻起，技能会自动触发：在写代码前先头脑风暴，写出可被严格遵循的实现计划，用 TDD 驱动实现，用子智能体驱动开发，并在每个环节做代码审查。

核心价值：**技能是塑造智能体行为的内容，而非散文**。它们在会话启动时被注入上下文，强制智能体在采取任何行动前先检查相关技能。

---

## 2. 项目整体架构

### 2.1 核心设计哲学

参见 [CLAUDE.md](file:///workspace/CLAUDE.md) 与 [README.md](file:///workspace/README.md) 的 Philosophy 一节：

- **Test-Driven Development** — 永远先写测试
- **Systematic over ad-hoc** — 流程胜过猜测
- **Complexity reduction** — 简洁是首要目标
- **Evidence over claims** — 声称成功前先验证

两条贯穿全局的不变式（invariants）：

1. **技能命名动作，不命名工具** — 技能正文只描述“调用一个 skill / 读一个文件 / 派发一个 subagent / 创建一个 todo”，从不写死具体工具名。这让一份技能正文能在所有 harness 上原样运行。
2. **一切通过 harness 自身的安装机制交付，绝不编辑用户文件** — bootstrap、skills、tool mapping 都作为插件安装产物的一部分交付，绝不写入用户全局配置（`~/.bashrc`、`settings.json`、`~/.gemini/config/AGENTS.md` 等）。

### 2.2 三层架构模型

Superpowers 在每个 harness 上都是相同内容，变化的只是一层薄薄的适配层。三个组件（详见 [docs/porting-to-a-new-harness.md](file:///workspace/docs/porting-to-a-new-harness.md) Part 1）：

| 层 | 性质 | 职责 |
|---|---|---|
| **Skills（技能）** | harness 无关 | `skills/` 下所有内容是真相之源，被每个 harness 原样共享。技能只描述*动作*，从不点名具体工具 |
| **Tool mapping（工具映射）** | 每 harness 不同 | 把动作词汇翻译成 harness 的真实工具名，位于 `skills/using-superpowers/references/<harness>-tools.md` 或 bootstrap 注入器内联 |
| **Bootstrap（引导）** | 每 harness 不同 | 会话启动时把完整 `skills/using-superpowers/SKILL.md` 包在 `<EXTREMELY_IMPORTANT>` 标签内注入模型上下文，并附上工具映射。**bootstrap 就是整个集成**——没有它，技能文件只是磁盘上的死物，永不会被调用 |

### 2.3 跨 harness 集成三种形态

按 *bootstrap 如何到达模型* 分为三种结构形态（详见 porting 指南 Part 4）：

#### Shape A — Shell-hook（外壳钩子）
Harness 在会话启动时运行一个 shell 命令并读取其 stdout 的 JSON。
- 参考实现：[hooks/session-start](file:///workspace/hooks/session-start)、[hooks/run-hook.cmd](file:///workspace/hooks/run-hook.cmd)、[hooks/hooks.json](file:///workspace/hooks/hooks.json)（Claude Code）、[hooks/hooks-cursor.json](file:///workspace/hooks/hooks-cursor.json)（Cursor）
- 清单：`.claude-plugin/plugin.json`、`.cursor-plugin/plugin.json`
- 脚本 `cat` 整个 `SKILL.md`，转义后按 harness 的 JSON 形状打印（Cursor 用 `additional_context`；Claude Code 用 `hookSpecificOutput.additionalContext`；Copilot/SDK 标准用 `additionalContext`）

#### Shape B — In-process plugin（进程内插件）
Harness 加载一个 JS/TS 模块并暴露生命周期回调，在代码里注册 skills 目录并通过修改消息数组注入 bootstrap。
- 参考实现：[.opencode/plugins/superpowers.js](file:///workspace/.opencode/plugins/superpowers.js)（JS）、[.pi/extensions/superpowers.ts](file:///workspace/.pi/extensions/superpowers.ts)（TS）、[.hermes-plugin/__init__.py](file:///workspace/.hermes-plugin/__init__.py)（Python）
- 在代码里组装字符串：读 `SKILL.md` → 剥离 YAML frontmatter → 拼装 `<EXTREMELY_IMPORTANT>` + 前言 + 正文 + 内联工具映射 + `</EXTREMELY_IMPORTANT>`
- **作为 user-role 消息注入（非 system 消息）**，避免每轮重复的 token 膨胀与多 system 消息破坏某些模型的问题
- 必须实现：去重守卫、compaction（压缩后重注入）、per-harness 的消息对象形状

#### Shape C — Instructions-file（指令文件）
Harness 既无 shell hook 也无代码插件，其会话启动面是一个**由已安装扩展自带、并由清单声明**的上下文文件（如 Gemini 的 `contextFileName`）。
- 参考实现：[gemini-extension.json](file:///workspace/gemini-extension.json)（清单，含 `contextFileName`）、[GEMINI.md](file:///workspace/GEMINI.md)（两个 `@`-include：bootstrap 技能 + 工具映射参考）
- 没有注入器，因此**不剥离 frontmatter、不拼装字符串**；harness 原样加载被引用内容，`SKILL.md` 自带 `<EXTREMELY-IMPORTANT>` 块

### 2.4 工作流总览

基本工作流（七步，技能自动触发，非建议而是强制流程）：

1. **brainstorming** — 写代码前激活，通过提问提炼想法，分节呈现设计待确认
2. **using-git-worktrees** — 设计批准后激活，在隔离工作区建分支、跑项目初始化、验证干净测试基线
3. **writing-plans** — 有批准设计后激活，把工作拆成 2-5 分钟的小任务，每任务有确切文件路径、完整代码、验证步骤
4. **subagent-driven-development** 或 **executing-plans** — 有计划后激活，每任务派发新鲜子智能体并两阶段审查（spec 合规 + 代码质量），或带人类检查点批量执行
5. **test-driven-development** — 实现期间激活，强制 RED-GREEN-REFACTOR
6. **requesting-code-review** — 任务间激活，按计划审查、按严重度报告
7. **finishing-a-development-branch** — 任务完成后激活，验证测试、给出集成选项（merge/PR/keep/discard）、清理 worktree

> **铁律**：智能体在执行任何任务前必须检查相关技能。

---

## 3. 目录结构

```
/workspace
├── skills/                      # 技能库（真相之源，harness 无关）
│   ├── using-superpowers/        # 引导技能 + 各 harness 工具映射 references/
│   ├── brainstorming/            # 头脑风暴技能 + 可视化伴侣 server.cjs
│   ├── writing-plans/            # 编写实现计划
│   ├── executing-plans/          # 批量执行计划
│   ├── subagent-driven-development/  # SDD + scripts/(sdd-workspace, task-brief, review-package)
│   ├── test-driven-development/  # RED-GREEN-REFACTOR
│   ├── systematic-debugging/     # 四阶段根因调试
│   ├── verification-before-completion/
│   ├── requesting-code-review/  # + code-reviewer.md
│   ├── receiving-code-review/
│   ├── finishing-a-development-branch/
│   ├── using-git-worktrees/
│   ├── dispatching-parallel-agents/
│   └── writing-skills/           # 编写技能的元技能 + render-graphs.js
├── hooks/                        # Shape A 引导启动
│   ├── session-start             # 读 SKILL.md 并按 harness 打印 JSON
│   ├── run-hook.cmd               # 跨平台 polyglot 包装器
│   ├── hooks.json                 # Claude Code 钩子配置
│   └── hooks-cursor.json          # Cursor 钩子配置
├── .claude-plugin/               # Claude Code 插件清单 + marketplace.json
├── .cursor-plugin/               # Cursor 插件清单（Shape A）
├── .codex-plugin/                # Codex 插件清单（原生技能发现，无 session hook）
├── .devin-plugin/                # Devin 插件清单
├── .kimi-plugin/                 # Kimi Code 插件清单
├── .hermes-plugin/               # Hermes 插件（Shape B, Python）+ plugin.yaml
├── .opencode/                    # OpenCode 插件（Shape B, JS）+ INSTALL.md
├── .pi/                          # Pi 扩展（Shape B, TS）
├── .trae-html-share-packages/    # 打包资源
├── gemini-extension.json         # Gemini 扩展清单（Shape C）
├── GEMINI.md                     # Gemini 指令文件（@-include bootstrap）
├── package.json                  # 仓库根包（Pi 字段 + OpenCode main）
├── scripts/                      # 构建与发布脚本
├── tests/                        # 插件基础设施测试
├── docs/                         # 文档、设计 spec、移植指南
├── assets/                       # 应用图标
├── .version-bump.json            # 版本同步追踪配置
├── CLAUDE.md                     # 贡献者指南（agent 必读）
├── GEMINI.md                     # Gemini 指令文件
├── README.md                     # 项目主文档
└── RELEASE-NOTES.md
```

---

## 4. 主要模块职责

### 4.1 `skills/` — 技能库（真相之源）

仓库的核心。每个技能是一个目录，至少含一个 `SKILL.md`（YAML frontmatter `name` + `description`，加正文）。技能正文是**塑造行为的代码**，经过对抗性压力测试调优，不可随意改写。

技能描述动作而非工具——例如“invoke a skill”“dispatch a subagent”“create a todo”，从不写死 `Task`/`TodoWrite` 之类工具名。这就是一份 `SKILL.md` 能跨所有 harness 运行的根本原因。

详见 [第 5 节](#5-核心技能详解)。

### 4.2 `hooks/` — Session 引导启动钩子

负责 Shape A harness 的 bootstrap 注入：

- [hooks/session-start](file:///workspace/hooks/session-start)：核心脚本。读取 `skills/using-superpowers/SKILL.md` 全文，转义后包裹进 `<EXTREMELY_IMPORTANT>` 块，按检测到的 harness 环境变量打印对应 JSON 形状（三种分支）。
- [hooks/run-hook.cmd](file:///workspace/hooks/run-hook.cmd)：**polyglot 跨平台包装器**——同一文件既是合法 Windows 批处理（找 Git Bash 并调度脚本）又是合法 Unix shell 脚本（首行 `:` 让批处理块成为 no-op）。Hook 脚本刻意**无扩展名**（不用 `session-start.sh`），因为 Claude Code 的 Windows 处理会对含 `.sh` 的命令前置 `bash` 导致双重调用。
- [hooks/hooks.json](file:///workspace/hooks/hooks.json) / [hooks/hooks-cursor.json](file:///workspace/hooks/hooks-cursor.json)：注册 session-start 钩子，命令调用 `run-hook.cmd`。两者的 schema 不同（Claude Code 用 `SessionStart` + `matcher` + `type` + `async`，Cursor 用 `version` + 小写 `sessionStart` + 相对路径命令），不能互相照搬。

### 4.3 各 harness 插件清单（dotdir）

每个 harness 一个 dotdir，内含 `plugin.json`（或对应格式），声明 `name`/`version`/`description`/`skills` 路径/`hooks` 等：

| Harness | 清单 | 形态 | 说明 |
|---|---|---|---|
| Claude Code | [.claude-plugin/plugin.json](file:///workspace/.claude-plugin/plugin.json) | A | 不设 `skills`/`hooks` 字段，按约定自动发现 `skills/` 与 `hooks/hooks.json` |
| Cursor | .cursor-plugin/plugin.json | A | 指向 `./skills/` 与 `hooks-cursor.json` |
| Codex | [.codex-plugin/plugin.json](file:///workspace/.codex-plugin/plugin.json) | （原生） | 声明空 `hooks` 以抑制 `hooks.json` 自动发现——Codex 原生暴露 skills，不跑 session hook |
| Devin / Kimi | .devin-plugin/ .kimi-plugin/ | — | 各自 manifest |
| Hermes | [.hermes-plugin/plugin.yaml](file:///workspace/.hermes-plugin/plugin.yaml) | B | YAML，声明 `provides_hooks: pre_llm_call` |

清单版本由 [.version-bump.json](file:///workspace/.version-bump.json) 统一追踪，确保 `scripts/bump-version.sh` 同步更新所有清单的 version 字段。

### 4.4 进程内插件扩展

Shape B harness 的 bootstrap 注入器：

- [.opencode/plugins/superpowers.js](file:///workspace/.opencode/plugins/superpowers.js)：通过 `config` 钩子把 skills 目录注入 OpenCode 配置（无需 symlink），通过 `experimental.chat.messages.transform` 在每 agent step 把 bootstrap 注入首条 user 消息。模块级缓存避免每步重复读盘解析。
- [.pi/extensions/superpowers.ts](file:///workspace/.pi/extensions/superpowers.ts)：通过 `resources_discover` 注册 skillPaths，用 `context` 事件注入 user 消息。生命周期标志：`session_start`/`session_compact` 置位、`agent_end` 清位，确保压缩后重注入。
- [.hermes-plugin/__init__.py](file:///workspace/.hermes-plugin/__init__.py)：Python 实现。`_skills_dir()` 兼容 git-clone 与扁平两种安装布局；`register()` 用 `ctx.register_skill` 注册每个技能，并注册 `pre_llm_call` 钩子，仅在 `is_first_turn` 时返回 `{"context": bootstrap}`。

### 4.5 `scripts/` — 构建与发布脚本

- `bump-version.sh`：依据 `.version-bump.json` 同步所有清单的 version 字段，并对未追踪的版本号做审计
- `sync-to-codex-plugin.sh`：把受追踪的插件文件 rsync 到独立的 Codex fork 仓库并开 PR（带锚定的 include/exclude 列表）
- `package-codex-plugin.sh`、`lint-shell.sh`

### 4.6 `tests/` 与 `evals/` — 测试体系

两类测试分开（见 [docs/testing.md](file:///workspace/docs/testing.md)）：

- **`tests/`** — 插件非 LLM 代码的集成测试（bash + node + python）。覆盖 brainstorm-server JS、OpenCode 插件加载、codex-plugin sync、Kimi manifest 等，通过各目录的 `run-*.sh` 或 `npm test` 运行。
- **`evals/`** — 技能行为评估（需从 [superpowers-evals](https://github.com/prime-radiant-inc/superpowers-evals/) clone 到 `evals/`）。Drill 是 harness，驱动真实 tmux 中的 Claude Code/Codex/Gemini CLI 会话，用 LLM actor + verifier 判定技能合规。场景位于 `evals/scenarios/*.yaml`，单场景 3-30+ 分钟，目前不在 CI 中。

### 4.7 `docs/` — 文档与设计记录

- `docs/porting-to-a-new-harness.md`：移植指南，本质上是跨 harness 架构文档
- `docs/superpowers/specs/`：批准的设计 spec（`YYYY-MM-DD-<topic>-design.md`）
- `docs/superpowers/plans/`：实现计划与设计记录
- `docs/testing.md`、`docs/windows/polyglot-hooks.md`、`docs/README.<harness>.md`

---

## 5. 核心技能详解

每个技能的 frontmatter `description` 决定其触发条件。按工作流顺序：

### 5.1 `using-superpowers`（引导技能 / Meta）
> Use when starting any conversation - establishes how to find and use skills, requiring skill invocation before ANY response including clarifying questions

整个集成的入口。**铁律**：在任意响应或行动（包括澄清提问、探索代码库、检查文件）之前，先调用相关技能。会话启动时其全文被 bootstrap 注入。含“Red Flags”表识别合理化借口（“这只是一个简单问题”→ 问题也是任务，先查技能）。提供技能优先级规则：流程技能（brainstorming、systematic-debugging）先于实现技能。子智能体被派发执行特定任务时应忽略此技能（`<SUBAGENT-STOP>`）。

### 5.2 `brainstorming`（头脑风暴）
> You MUST use this before any creative work...

写代码前的硬性前置。先分类请求为三条路径，并大声宣布分类：
- **Spike**：可行性探测，输出是答案而非保留的代码；2-3 句呈现探测计划、获点头、调查、报告建议
- **Bounded**：对已存在流程的范围明确的改动；问澄清问题、在聊天里呈现短设计、**STOP 等明确 yes** 才实现；无 spec 文件、无计划文档
- **Architectural**：新项目/新子系统/重构组件接口；走完整流程：问题→2-3 方案→分节设计→写 spec 到 `docs/superpowers/specs/YYYY-MM-DD-<topic>-design.md`→spec 自审→用户审 spec→转 writing-plans

核心约束 `<HARD-GATE>`：在告知人类伙伴意图并获批准前，不得调用任何实现技能、写任何代码。“太简单不需要批准”是反模式——随简洁度缩放的是产物长度，批准门槛永不缩放。可选的 Visual Companion（浏览器伴侣）按需 just-in-time 提供，不预 upfront。

### 5.3 `using-git-worktrees`（Git 工作树）
> Use when starting feature work that needs isolation...ensures an isolated workspace exists via native tools or git worktree fallback

设计批准后激活。确保隔离工作区存在：优先用原生 worktree 工具，回退到 `git worktree`；检测已有隔离工作区、submodule 守卫、基于同意的创建。绝不在无人类伙伴明确同意下于 main/master 分支开始实现。

### 5.4 `writing-plans`（编写计划）
> Use when you have a spec or requirements for a multi-step task, before touching code

把已批准设计拆成细粒度任务。每任务有：确切文件路径、完整代码、测试/运行/实现/验证/提交步骤。计划存于 `docs/superpowers/plans/`。自审 checklist，并在结束时选择执行方式：subagent-driven-development（同会话）或 executing-plans（另开会话）。

### 5.5 `subagent-driven-development`（SDD）/ `executing-plans`
> Use when executing implementation plans with independent tasks in the current session（SDD）

**SDD** 是核心执行引擎。原则：**每任务派发新鲜 implementer 子智能体 + 任务审查（spec 合规 + 代码质量）+ 末尾全分支审查**。关键机制：
- **连续执行**：任务间不暂停请示；唯有四类情况停下（不可逆/破坏性操作、安全敏感、工作区外副作用、计划彻底破碎）
- **裁决而非停滞**：冲突/歧义/计划缺陷由控制器当场裁定，记入 ledger 的 `Ruling:` 行
- **Ledger 恢复图**：每计划独占工作区 `<repo>/.superpowers/sdd/<plan-basename>/`，`progress.md` 是压缩后的恢复依据，`Task <N>: complete` 行表示已完成（不重派发）
- **修复循环**：最多 5 轮。轮 1-3 恢复原 implementer，轮 4-5 派发更新鲜、更强模型的 implementer；每轮后派发**范围受限的 re-review**；第 5 轮仍未收敛则“跳闸”，控制器逐条裁决开放发现（停泊或裁定）
- **模型选择**：机械任务用便宜模型，集成/判断用标准模型，架构/全分支审查用最强模型；派发时必须显式指定模型
- 末尾全分支审查派发最强模型，用 `requesting-code-review/code-reviewer.md`

**executing-plans**：在另开会话中带审查检查点批量执行计划；读计划→批判性审查→建 todos→按步执行→验证→标记完成→转 finishing。

### 5.6 `test-driven-development`（TDD）
> Use when implementing any feature or bugfix, before writing implementation code

铁律：**先写测试，看它失败，写最小代码，看它通过，重构**。RED 阶段写一个最小行为测试并强制验证失败；GREEN 阶段写最小实现并强制验证通过；REFACTOR 阶段清理但不加行为。先于测试写的代码会被删除。含测试反模式参考。

### 5.7 `systematic-debugging`（系统化调试）
> Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes

铁律：**NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST**。四阶段必须顺序完成：
1. **Phase 1 根因调查**：细读错误、一致复现、检查近期变更、多组件系统在每个边界加诊断仪表、追踪数据流
2. **Phase 2 模式分析**：找同库可工作示例、完整读参考实现、列举所有差异
3. **Phase 3 假设与测试**：形称单一假设、最小改动测试、一次一变量
4. **Phase 4 实现**：先建失败测试、单一修复、验证；若 ≥3 次修复失败则停下质疑架构

含 `root-cause-tracing.md`、`defense-in-depth.md`、`condition-based-waiting.md` 等子文档。

### 5.8 `requesting-code-review` / `receiving-code-review`（代码审查）
- **requesting**：完成任务/重大特性/合并前派发审查子智能体，按严重度（Critical 阻塞）报告
- **receiving**：处理审查反馈：读→理解→验证→评估→响应→实现。不明反馈先澄清，外部建议先验证，YAGNI 检查，避免表演式同意或盲从实现

### 5.9 `finishing-a-development-branch`（收尾分支）
> Use when implementation is complete, all tests pass, and you need to decide how to integrate the work

验证测试后给出**恰好**允许的集成选项：本地 merge / push 建 PR / 保留分支原样。检测环境、确定 base 分支、merge 后验证。

### 5.10 其他技能
- **verification-before-completion**：声称完成/修复/通过前，必须运行验证命令并确认输出；evidence before assertions
- **dispatching-parallel-agents**：面对 2+ 无共享状态、无顺序依赖的独立任务时并发派发
- **writing-skills**：创建/编辑/验证技能的元技能，含 `anthropic-best-practices.md`、`persuasion-principles.md`、`render-graphs.js`、子智能体测试方法学

---

## 6. 关键代码与函数说明

### 6.1 `hooks/session-start`（Shape A 引导注入）

[hooks/session-start](file:///workspace/hooks/session-start) 的核心流程：

1. `PLUGIN_ROOT="$(cd "${SCRIPT_DIR}/.." && pwd)"` 自行用 `dirname` 重定根，不依赖 harness 提供的变量
2. `cat` 整个 `using-superpowers/SKILL.md`（含 frontmatter，原样发出）
3. `escape_for_json()` 用 bash 参数替换逐字符转义（`\`、`"`、`\n`、`\r`、`\t`），比逐字符循环快几个数量级
4. 组装 `session_context`：`<EXTREMELY_IMPORTANT>` + “You have superpowers…”前言 + 转义后的技能正文 + `</EXTREMELY_IMPORTANT>`
5. 按环境变量分支输出 JSON（**陷阱**：发错字段或多个字段会导致 bootstrap 不注入或双重注入——Claude Code 读 `additional_context` 与 `hookSpecificOutput` 两者且不去重）：
   - `CURSOR_PLUGIN_ROOT` 已设 → `{ "additional_context": "…" }`
   - `CLAUDE_PLUGIN_ROOT` 已设且 `COPILOT_CLI` 未设 → `{ "hookSpecificOutput": { "hookEventName": "SessionStart", "additionalContext": "…" } }`
   - 否则（Copilot CLI/SDK 标准）→ `{ "additionalContext": "…" }`

### 6.2 `brainstorming/scripts/server.cjs`（可视化伴侣服务器）

零依赖 Node HTTP + WebSocket 服务器（[server.cjs](file:///workspace/skills/brainstorming/scripts/server.cjs)），为 brainstorming 的 Visual Companion 提供“推屏”能力。关键函数：

- **WebSocket 协议（RFC 6455）自实现**：`computeAcceptKey()`、`encodeFrame(opcode, payload)`、`decodeFrame(buffer)`——手写帧编解码，`MAX_FRAME_PAYLOAD_BYTES = 10MB`，强制客户端掩码
- **配置**：`preferredPort()` 优先 `BRAINSTORM_PORT` → 端口文件记录的上次端口（重启复用、已开标签页重连）→ 随机高端口；`HOST` 默认 `127.0.0.1`
- **认证**：`generateToken()` 生成 32 字节 hex 会话密钥；`isAuthorized(req)` 同时支持 `?key=` 与 cookie，均用 `timingSafeEqualStr` 常量时间比较——跨回环/隧道/远程绑定统一鉴权，抵御 DNS rebinding
- **品牌/遥测**：`brandMarkup()`/`renderBranding(html)`。默认从 `primeradiant.com` 加载 logo（含版本号做粗略使用统计），`SUPERPOWERS_DISABLE_TELEMETRY`/`DISABLE_TELEMETRY`/`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 任一为真则禁用
- **HTTP 处理** `handleRequest(req, res)`：`/` 返回最新屏（`getNewestScreen()` 按 mtime 取最新 `.html`，完整文档原样返回否则 `wrapInFrame`）；`/files/` 静态资源（`isRegularFileInsideContentDir` 防目录穿越/符号链接）；带 `Set-Cookie` 把 key 镜像进 HttpOnly SameSite=Strict cookie
- **文件监听**：`fs.watch(CONTENT_DIR, …)` + 100ms 防抖；新文件触发 `screen-added`（清空 events、`maybeOpenBrowser`），更新触发 `screen-updated`，均 `broadcast({type:'reload'})`
- **生命周期**：`maybeOpenBrowser()` 仅首次屏就绪、`BRAINSTORM_OPEN=1` 且 loopback 时用 `browserLauncherForPlatform(url)` 平台探测（macOS `open`、Win/WSL `rundll32.exe`、Linux 有 DISPLAY 时 `xdg-open`）；`ownerAlive()` 监控 `BRAINSTORM_OWNER_PID`；`IDLE_TIMEOUT_MS` 默认 4 小时空闲退出；`shutdown(reason)` 写 `server-stopped`、销毁所有 WebSocket 套接字后 `server.close()`
- **导出**：`computeAcceptKey`、`encodeFrame`、`decodeFrame`、`browserLauncherForPlatform`、`OPCODES`、`MAX_FRAME_PAYLOAD_BYTES`（供测试）

配套脚本 [start-server.sh](file:///workspace/skills/brainstorming/scripts/start-server.sh) 处理会话目录、owner PID 解析（grandparent）、Windows/MSYS2 与 `CODEX_CI` 下自动 foreground（避免后台进程被回收）、端口/令牌持久化。

### 6.3 `.opencode/plugins/superpowers.js`（OpenCode 插件）

[.opencode/plugins/superpowers.js](file:///workspace/.opencode/plugins/superpowers.js) 导出 `SuperpowersPlugin({client, directory})`，返回两个钩子：

- **`config(config)`**：把 `superpowersSkillsDir` 注入 `config.skills.paths`，让 OpenCode 懒发现时自动加载 skills 目录（无需 symlink）
- **`experimental.chat.messages.transform(input, output)`**：在每 agent step 触发（OpenCode 每步从 DB 重载消息）。`getBootstrapContent()` 模块级缓存（`_bootstrapCache`）读 `SKILL.md`、`extractAndStripFrontmatter` 剥离 frontmatter、拼装含内联 tool mapping 的 `<EXTREMELY_IMPORTANT>` 串；找到首条 user 消息，**去重守卫**（若已含 `EXTREMELY_IMPORTANT` 则跳过）后把 bootstrap 作为文本 part unshift 到首位

注意：OpenCode 的前言假设存在 `skill` 工具；无 skill 工具的 harness 应改用 Pi 的措辞。

### 6.4 `.pi/extensions/superpowers.ts`（Pi 扩展）

[.pi/extensions/superpowers.ts](file:///workspace/.pi/extensions/superpowers.ts) 默认导出 `superpowersPiExtension(pi: ExtensionAPI)`：

- `pi.on("resources_discover", …)` 返回 `{ skillPaths: [skillsDir] }` 注册 skills
- `pi.on("session_start"/"session_compact", …)` 置 `injectBootstrap = true`；`pi.on("agent_end", …)` 清位
- `pi.on("context", event)`：若需注入且消息未含 bootstrap（`messageContainsBootstrap`），用 `getBootstrapContent()`（缓存）构造 user 消息，`firstNonCompactionSummaryIndex` 找到首个非压缩摘要位置后插入——确保压缩后重注入
- `piToolMapping()`：说明 Pi 有原生 skills 但无 Claude 的 `Skill` 工具——加载技能靠 `read` SKILL.md；子智能体/任务列表工具为可选 companion 包，缺失时不得伪造 `Task` 调用

### 6.5 `.hermes-plugin/__init__.py`（Hermes 插件）

[.hermes-plugin/__init__.py](file:///workspace/.hermes-plugin/__init__.py)：

- `_skills_dir()`：兼容 git-clone（`../skills`）与扁平（`skills`）两种布局；找不到则大声报错（静默跳过会让坏安装伪装成好安装）
- `_build_bootstrap(skills_dir)`：读 `using-superpowers/SKILL.md`（`_strip_frontmatter`）+ `references/hermes-tools.md`，拼装 `<EXTREMELY_IMPORTANT>` 串，说明用 `skill_view("superpowers:skill-name")` 加载技能
- `register(ctx)`：用 `ctx.register_skill(name, Path(skill_md))` 注册每个技能（`Path` 而非 str，否则 Hermes 静默禁用整个插件）；注册 `pre_llm_call` 钩子，**仅 `is_first_turn` 时**返回 `{"context": bootstrap}`（`on_session_start` 返回值被忽略，`ctx.inject_message` 在该钩子被拒）

注意：Hermes 无 post-compaction 钩子，超长会话压缩后 bootstrap 丢失，需开新会话。

### 6.6 SDD 辅助脚本

`skills/subagent-driven-development/scripts/` 下三个 bash 脚本，是 SDD 工作流的基础设施：

- **`sdd-workspace PLAN_FILE`**：解析并确保每计划独占的工作目录 `<repo>/.superpowers/sdd/<plan-basename>/`，打印绝对路径。在 `base/.gitignore` 写 `*\n` 自忽略，避免污染 `git status`/误提交。单源真相，防 task-brief 与 review-package 漂移到不同目录。位于工作树（非 `.git/`）下，因 Claude Code 把 `.git/` 视为保护路径、拒绝 agent 写入。
- **`task-brief PLAN_FILE N [OUTFILE]`**：用 awk 从计划抽出第 N 个任务的完整文本到 `task-N-brief.md`，让 implementer 一次 Read 调用读完，任务文本不必经过控制器上下文粘贴
- **`review-package PLAN_FILE BASE HEAD [OUTFILE]`**：生成审查包（commit 列表 + stat 摘要 + `-U10` 带上下文的 net diff）写到按范围命名的文件，让审查者一次 Read 读完。用记录的 per-task BASE（非 `HEAD~1`，后者会静默丢弃多提交任务的提交）

---

## 7. 依赖关系

### 7.1 零运行时依赖设计

Superpowers 是**零运行时依赖插件**（见 [CLAUDE.md](file:///workspace/CLAUDE.md)）。唯一的 carve-out 是新增 harness 支持时允许引入集成严格必需的依赖，且仅限类型导入（编译期消除）等非运行时包。`brainstorming/scripts/server.cjs` 只用 Node 内置模块（`crypto`/`http`/`fs`/`path`/`os`/`child_process`）手写 WebSocket；Pi 扩展的 `import type { ExtensionAPI }` 之所以可行，是因为 Pi 直接运行 `.ts` 并在加载时提供该类型，仓库从不在 CI 中类型检查该文件。

### 7.2 跨 harness 能力矩阵

不同 harness 提供不同能力，技能按可降级方式编写（缺工具时回退，绝不伪造调用）：

| 能力 | 用途 | 缺失时 |
|---|---|---|
| 会话启动自动注入（硬性） | bootstrap 注入 | harness 无法支持 |
| 技能发现+调用 | 按需加载技能正文 | 回退为 `read` SKILL.md |
| 文件读/写/编辑 | 几乎所有技能 | 不可缺，无替代 |
| 运行 shell 命令 | TDD/验证/git | 不可缺 |
| 子智能体/任务派发 | SDD/并行 | 降级：内联做或报告缺失，绝不伪造 `Task` |
| Todo/任务跟踪 | 多技能进度跟踪 | 降级：用 plan 文件或 `TODO.md` |
| Web fetch/search | 少数技能 | 可降级 |

### 7.3 技能间调用关系

技能在工作流中按既定顺序交接（terminal state 是路径绑定的）：

```
brainstorming (architectural 路径)
   └─ 唯一下一步 → writing-plans
        ├─ subagent-driven-development (同会话)
        └─ executing-plans (另开会话)
              ├─ 使用 test-driven-development
              ├─ 任务间用 requesting-code-review / receiving-code-review
              └─ 末尾 → finishing-a-development-branch
```

- **brainstorming 的 architectural 终态**：唯一可调用的下一步是 `writing-plans`——绝不能调用 frontend-design、mcp-builder 等实现技能
- **brainstorming 的 bounded 终态**：批准后直接走正常开发流程（含 TDD），无计划文档
- **brainstorming 的 spike 终态**：报告建议；保留 spike 代码是新请求，需重新分类
- **systematic-debugging** 与 brainstorming 是最常见的流程技能，优先于实现技能
- **verification-before-completion** 在声称成功前强制运行验证，与 TDD/systematic-debugging 协同
- 用户指令（CLAUDE.md/AGENTS.md/GEMINI.md/直接请求）优先级 > 技能 > 默认行为

---

## 8. 项目运行方式

### 8.1 安装（按 harness）

安装因 harness 而异，用多个 harness 时需分别安装。详见 [README.md](file:///workspace/README.md) Installation 一节。代表性命令：

| Harness | 安装命令 |
|---|---|
| Claude Code | `/plugin install superpowers@claude-plugins-official`（或 superpowers-marketplace） |
| Cursor | `/add-plugin superpowers` |
| Codex CLI | `/plugins` → 搜 superpowers → Install |
| Gemini CLI | `gemini extensions install https://github.com/obra/superpowers` |
| OpenCode | 让 agent fetch `.opencode/INSTALL.md` 并照做 |
| Pi | `pi install git:github.com/obra/superpowers`（本地开发 `pi -e /path/to/superpowers`） |
| Hermes | `hermes plugins install obra/superpowers --enable` |
| Antigravity | `agy plugin install https://github.com/obra/superpowers` |
| Kimi Code | `/plugins install https://github.com/obra/superpowers` |

安装后，bootstrap 在会话启动时自动注入，无需 per-session opt-in。**验收测试**：在干净会话发送 `Let's make a react todo list`，应在写任何代码前自动触发 `brainstorming` 技能——这是集成是否生效的唯一保证。

### 8.2 本地开发与测试

**插件基础设施测试**（`tests/`）：

```bash
# brainstorm-server JS 测试套件
cd tests/brainstorm-server && npm test

# 各 harness 集成测试
tests/hooks/test-session-start.sh          # 验证各 harness JSON 输出形状
tests/opencode/run-tests.sh                # OpenCode 插件加载/缓存/工具注册
tests/codex-plugin-sync/test-sync-to-codex-plugin.sh
tests/kimi/run-tests.sh
```

**技能行为评估**（`evals/`，需先 clone harness）：

```bash
cd evals
uv sync --extra dev
export ANTHROPIC_API_KEY=sk-...
uv run drill run triggering-test-driven-development -b claude
```

Drill 驱动真实 tmux 会话，单场景 3-30+ 分钟，目前不在 CI 中。

**本地开发加载**（Shape B）：用本地路径注册，如 OpenCode 的 `opencode.json` plugin 条目指向本地路径，或 Pi 的 `pi -e /path/to/superpowers`。改完需重装并重启 harness（bootstrap 在启动时加载）。

### 8.3 版本管理与发布

[.version-bump.json](file:///workspace/.version-bump.json) 追踪需同步 version 的文件清单：

```json
{
  "files": [
    { "path": "package.json", "field": "version" },
    { "path": ".hermes-plugin/plugin.yaml", "field": "version" },
    { "path": ".claude-plugin/plugin.json", "field": "version" },
    { "path": ".cursor-plugin/plugin.json", "field": "version" },
    { "path": ".codex-plugin/plugin.json", "field": "version" },
    { "path": ".devin-plugin/plugin.json", "field": "version" },
    { "path": ".kimi-plugin/plugin.json", "field": "version" },
    { "path": ".claude-plugin/marketplace.json", "field": "plugins.0.version" },
    { "path": "gemini-extension.json", "field": "version" }
  ],
  "audit": { "exclude": [...] }
}
```

`scripts/bump-version.sh` 据此同步所有清单版本，并对未追踪版本号做审计。新增带版本的清单必须登记于此，否则会发布过期版本。

分发渠道因 harness 而异：原生 marketplace（Claude Code）、外部 fork sync（Codex，`scripts/sync-to-codex-plugin.sh`）、git-URL 安装（Gemini/Kimi/OpenCode）、包清单字段（Pi）、本地 installer（Antigravity，`agy plugin install` 落 context 文件）。

---

## 9. 贡献约束

Superpowers 维护 94% 的 PR 拒绝率（见 [CLAUDE.md](file:///workspace/CLAUDE.md)），约束严格：

- **所有 PR 必须指向 `dev` 分支**（非 `main`），一个 PR 解决一个问题，完整填写 [.github/PULL_REQUEST_TEMPLATE.md](file:///workspace/.github/PULL_REQUEST_TEMPLATE.md)
- **必须自查现有 PR**（open + closed），重复即停手
- **必须识别自己**：披露所用模型、harness、harness 版本、所有已装插件；隐瞒 agent 生成身份会被关闭
- **必须有人类伙伴审阅完整 diff** 才能提交
- **零运行时依赖**：除新增 harness 外不引入第三方依赖
- **不修改技能正文以“合规”**：技能是精心调优的行为塑造代码，重写/重排需对抗性 eval 证据
- **领域/项目特定技能不属于 core**：发独立插件
- **新增 harness** 必须附完整会话转录证明 bootstrap 在启动时加载且 brainstorming 自动触发
- **技能改动需用 `writing-skills` 开发测试**，跑对抗性压力测试，PR 附 before/after eval 结果

移植新 harness 的完整程序见 [docs/porting-to-a-new-harness.md](file:///workspace/docs/porting-to-a-new-harness.md)。
