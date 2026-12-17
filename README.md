# Workflow

[English](README_EN.md) | 简体中文

面向 AI 编程智能体与开发者的轻量级项目工作流工具。通过 `workflow init` 将规则、技能（Skills）、文档模板与任务调度 CLI 直接写入目标 Git 仓库，减少日常开发中的沟通和上下文管理开销。

---

## 设计要点

- **随仓库提交**：规则、技能与 CLI 保存在仓库内（`.workflow/`、`.agents/` 及可选的 `.claude/`），克隆即可使用，无需全局配置。
- **先查代码再提问**：提问前先查代码、配置与提交历史；可逆细节选合理默认值，只把方向性决定或高成本取舍交给用户。
- **真实路径验证**：每个任务附带可执行的 `Check` 验证命令。修复 Bug 先复现失败，交付前在真实 CLI 或服务入口跑通验证。
- **克制实现**：优先复用现有代码与标准库；处理真实可达的问题，不写臆想场景的防御逻辑、空封装或未要求的兼容开关。
- **独立上下文审查**：由独立上下文的只读顾问代理 `oracle` 审查需求落实、验证证据与代码质量，触及鉴权、外部输入等信任边界时附加边界检查；可见 UI 改动由 `design-advisor` 依据截图并行把关。
- **并行隔离与决策留痕**：`workflow next` 调度任务，提示文件冲突、共用资源冲突与分支已合并的 worktree；并行任务在独立 Git worktree 中执行，根目录由 `standards.md` 的 `Worktrees:` 指定，默认 `.workflow/worktrees/`；难以回退的技术决定记入 `.workflow/decisions.md`，项目术语维护在 `glossary.md`，跨会话的调研笔记放在 `research/<slug>.md`。

---

## 日常怎么用

按改动规模与确定性选择最短路径，不需要每次走完完整流程：

1. **小改动 / 普通 Bug**：直接改代码 → 跑测试和真实入口验证 → 提交。不建任务卡，不走审查流程。
2. **明确的 1–3 个任务**：`flow-break` 拆任务卡 → `flow-implement` 完成并归档。不写 Spec，不走 `flow-close`。
3. **多任务复杂功能 / 涉及接口或数据结构变更**：`flow-spec` → `flow-break` → `flow-implement` → `flow-close`。

每个新的非平凡请求先由 `flow-sharpen` 自动深化一次；如果问题本身叫不清或存在多种技术解释，再显式运行 `flow-reframe`。需求或方案仍未定时进入 `flow-grill`，之后进入上面对应的路径；需要跨会话摸索的未知问题记入 `research/<slug>.md`，未决项以 `- [ ]` 列在 `## Open questions` 下，`workflow next` 会持续提示。

---

## 11 个工作流技能（Skills）

日常开发大部分时候只用到 2–4 个技能。技能分为**日常主流程**与**按需辅助**两类：

### 日常主流程技能

| 技能 | 适用场景 | 作用 |
| :--- | :--- | :--- |
| `flow-start` | 新开会话 / 恢复工作 / 不确定下一步干什么 | 读取项目标准与任务队列，给出下一步建议或推进任务。 |
| `flow-sharpen` | 新的非平凡请求 | 自动补齐专业工作、原始证据、方法与验收证据，不扩大范围，然后继续正常路由。 |
| `flow-grill` | 需求未定 / 新功能起步 | 查清代码现状与需求取舍。方案明确后转入 `flow-spec` 或 `flow-break`；需跨会话摸索的记入 `research/<slug>.md`，未决项以 `- [ ]` 留在 `## Open questions` 下。 |
| `flow-spec` | 方案未定 / 多任务复杂功能 | 将确认的设计整理为精简技术方案（`specs/<effort>.md`）；1–3 个明确任务直接跳过。 |
| `flow-break` | 拆解可执行任务卡 | 把技术方案或明确需求拆为带依赖（`Blocked by`）和验证命令（`Check`）的任务卡片。 |
| `flow-implement` | 执行单个任务或整组任务 | 完成单个任务或整组任务的编码、验证、审查与归档；传入 `<effort>` 时按依赖波次在 `Worktrees:` 指定的根目录下调度并行任务。 |
| `flow-verify` | 合并前代码审查 | 把需求、证据与代码质量清单交给独立上下文的 `oracle` 审查，信任边界附加安全检查，UI 改动并行跑 `design-advisor`，并把 `Review:` 结论写回任务；审查子代理起不来时记为 `Review: skipped` 并告知用户。 |

### 按需辅助技能

| 技能 | 适用场景 | 作用 |
| :--- | :--- | :--- |
| `flow-reframe` | 问题无法命名 / 存在多种技术解释 | 用经过核实的专业术语重新定义问题，再交回 `flow-grill` 或正常流程；仅显式调用。 |
| `flow-close` | 技术方案（Spec）整组收尾验收 | 在真实交付构建上跑通 Spec 检查与主流程，先补审标记为 `Review: skipped` 的任务，经用户确认后写 closeout（列出 `Check waived` 与 `Review: skipped|waived` 的任务）并归档。 |
| `flow-retro` | 会话卡壳 / 协作摩擦复盘 | 复盘会话卡壳与协作摩擦，提炼为自动化检查、规则精简或配置补充（需用户同意）。 |
| `flow-architect` | 改动阻力大 / 排查技术债 | 排查高频修改模块中的冗余、死代码与过度封装，整理并跟踪可执行清理项。 |

---

## 安装与初始化

### 1. 安装 CLI

通过 npm 全局安装：

```bash
npm install --global @shizuku-yume/workflow
```

或克隆本仓库后直接调用 `bin/workflow`。

### 2. 初始化目标项目

在目标 Git 仓库根目录运行：

```bash
workflow init
```

常用参数：
- `--claude`：同时生成 Claude Code 适配目录（`.claude/` 与 `CLAUDE.md`；仓库已有相关文件时自动开启）。
- `--no-claude`：仅生成通用 `.agents/` 与 `AGENTS.md`。
- `--no-hook`：不安装提交前校验钩子。
- `--force`：强制覆盖本地修改过的受管模板文件。

`init` 默认安装提交前校验钩子；非 Git 目录会跳过，遇到已有的第三方钩子则原样保留并提示 `workflow hook install --append`。

开发文档默认随仓库提交。若希望工作流机制（技能、规则、CLI）随仓库提交、而 specs/tasks/done/research/decisions 等开发文档只留在本地，运行 `workflow init --local-docs`（或 `workflow update --local-docs` 切换现有项目；`--tracked-docs` 切回）。本地模式下 `.workflow/.gitignore` 由 CLI 生成白名单，链接的 git worktree 通过符号链接共享主检出的一份任务队列；`workflow doctor` 检查两种模式下的忽略/误提交错位。

### 3. 提交前校验钩子

钩子在提交前检查任务卡片格式与依赖关系。`init` 已经装好；新克隆的仓库或此前没装过钩子的项目手动安装：

```bash
workflow hook install
```

---

## CLI 命令速查

可在全局运行 `workflow [-C <dir>] <command>`，也可直接运行项目内的 `.workflow/bin/workflow [-C <dir>] <command>`（`-C <dir>` 可从任意目录切到目标仓库；所有子命令均支持 `--no-color` 与 `NO_COLOR`）。

### 日常调度与检查

- `workflow next [--effort SLUG] [--all] [--brief] [--format text|json]`
  按优先级列出可开工任务、进行中/暂停/阻塞任务，并提示共用文件与共用资源冲突（共用文件同时按声明的 `Files:` 与任务分支实际改动统计）；任务带有 `Executor:` 时在输出中标注。同时列出等待前置 effort（`Blocked by`）的条目、仍有未决问题的调研笔记、清单已完成但未归档的任务（进行中任务只出现一次）、可收尾的 spec、没有任务的 spec、在其他分支或 worktree 集成的 effort，以及分支已合并的陈旧 worktree；存在缺少证明记录的归档任务时提示运行 `workflow validate --audit`。`--brief` 输出精简简报，空闲时不输出。当项目内 CLI 版本落后当前工具包一个小版本以上时，`next` 与 `validate` 末尾附一行升级提示。
- `workflow task show <task>`
  只读查看任务（待办或已归档）：解析路径、字段、Status、已记录的证明行，以及现在执行 `task archive` 会报告的问题清单；不改动任何文件。
- `workflow task start <task>`
  激活任务，以当前 HEAD 记录 `Base commit`，设置 `Status: active`，并在需要时将对应 spec 推进为 `in progress`；`.workflow/` 之外有未提交改动时给出警告，这些改动会被 `flow-verify` 一并审查。
- `workflow task archive <task> [--format text|json]`
  核验清单已勾选、`Check after:` 或 `Check waived:` 有实际结果、`Review:` 记录了 `pass | blocked | skipped | waived`（`pass` 须附带 base SHA 或审查者说明，禁止自审；spike 任务只核验清单与 `## Findings`），移除 `Status` 与 `Base branch`，归档至 `.workflow/done/<effort>/`（若 `tasks/<effort>/` 变空则一并清理）并校验全库状态；归档的是某个未完成 effort 的最后一个任务时，提示运行 `flow-close`。
- `workflow task land <task> [--cleanup] [--format text|json]`
  在仓库级排他锁下原子合入已归档任务：检查工作区干净且目标分支（spec 的 `Integration branch` 或主分支）为源提交的祖先，再执行 `--no-ff` 合入；合入失败时自动 `git merge --abort` 还原目标 worktree，并提示先把目标分支合进任务分支、重跑 Check 后重试。传入 `--cleanup` 且当前不在该任务 worktree 内时，一并清理任务 worktree 与分支。`--format json` 输出单个 JSON 对象（`archive` 同），退出码不变。
- `workflow validate [--strict] [--audit] [--staged] [--format text|json]`
  检查 `tasks/`、`done/`、`specs/`（含 spec 级 `Blocked by` 与任务级 `effort:<slug>` 依赖）及 `decisions.md` 的字段格式与依赖完整性；任务卡接受可选 `Executor:` 字段。不限制任务卡整体字节大小，仅警告超过 80 行的 `standards.md`、未归档任务中重定向到 `/tmp` 的 `Check` 输出，以及臃肿的 `## Progress`（超过 25 行的代码块或过长内容，`--audit` 时连归档任务一起查）；仅对未归档任务校验 `Base branch` 引用存在性，`--audit` 连历史归档一起复查。`Review:` 的 base SHA 须为 7–40 位十六进制且能解析为提交。本地文档模式下，`validate --staged`（提交前钩子）会对误暂存的 `.workflow/` 本地文档报错并提示 `git restore --staged`。
- `workflow doctor`
  检查工作流文件是否齐全、分支版本是否同步、钩子与 worktree 忽略规则是否就位，并运行 `validate`。
- `workflow hook install|uninstall|status [--force|--append]`
  管理 Git `pre-commit` 自动校验钩子；`init` 默认已安装。
- `workflow version`
  查看版本号。

### 安装与维护

- `workflow init [--force] [--claude|--no-claude] [--no-hook] [--local-docs|--tracked-docs]`：在当前项目安装工作流文件与 CLI，默认安装提交前钩子；`--local-docs` 把 `Docs: local` 写入 standards.md 并按白名单生成 `.workflow/.gitignore`。
- `workflow update [--force] [--claude|--no-claude] [--no-hook] [--local-docs|--tracked-docs]`：升级受管技能、规则与 CLI，删除不再随包分发的旧受管审查代理，刷新 `decisions.md`、`technical-debt.md` 与 `glossary.md` 中未修改的格式说明头（`--force` 可升级旧版无标记文件头且不改动已有条目），保留本地改写过的内容；把旧的调研笔记目录迁到 `research/`，并补齐 `.workflow/.gitignore`；不带 `--local-docs`/`--tracked-docs` 时保持 standards.md 里的 `Docs:` 取值。跨小版本升级后自动跑一次 `validate --audit` 并汇总既往违规计数（不影响升级本身）。`update` 从不安装钩子，`--no-hook` 是空操作。
- `workflow uninstall`：移除未改动的受管工作流文件，保留项目自身配置、任务与决策记录。

---

## 目录结构

执行 `workflow init` 后的目录结构：

```
AGENTS.md                        # Agent 入口规则（带 workflow 标记块）
.agents/
  skills/<name>/SKILL.md         # 9 个工作流技能步骤
  agents/oracle.md              # 只读资深工程顾问（审查与高影响设计裁决）
  agents/design-advisor.md      # 只读 UI/UX 设计顾问
.workflow/
  bin/workflow                   # 随仓库提交的 CLI（Bash）
  bin/workflow-core.py           # 校验与任务队列脚本（Python 3 标准库）
  CONVENTIONS.md                 # 工作流通用规则
  STYLE.md                       # 表达与汇报风格规则
  standards.md                   # 项目命令、目录说明、Evidence 目录、worktree 根目录与分支合入方式
  glossary.md                    # 项目术语表（Git union merge）
  decisions.md                   # 架构与技术决策记录（Git union merge）
  technical-debt.md              # 待清理技术债记录
  .gitignore                     # 忽略 worktrees/ 与 HANDOFF.md（由 CLI 生成）
  specs/<effort>.md              # 多任务功能的技术方案（Spec）
  tasks/<effort>/<NN>-<slug>.md  # 待完成任务卡片
  research/<slug>.md             # 跨会话调研笔记，未决项列在 ## Open questions 下
  done/<effort>/                 # 已归档任务与验收记录
```

---

## 环境要求

- **系统**：Linux / macOS（POSIX 环境）
- **Shell**：Bash 3.2+（兼容 macOS 自带 Bash）
- **Python**：Python 3.8+（仅用标准库，供 `validate` 与 `next` 使用）
- **Git**：版本控制与分支状态读取
- **Node.js**（可选）：Node.js 14+（仅通过 npm 全局安装时需要）

---

## 许可证

MIT
