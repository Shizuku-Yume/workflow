# Workflow

English | [简体中文](README.md)

Lightweight, repo-local workflow skills and CLI for coding agents and developers. Running `workflow init` writes conventions, skills, templates, and a task-queue CLI directly into your Git repository so planning, task breakdown, implementation, and review stay consistent without heavy project-management overhead.

---

## Design Principles

- **Committed to the Repo**: Rules, skills, and the CLI live inside the repository (`.workflow/`, `.agents/`, and optional `.claude/`). Collaborators and CI clone and run without global configuration.
- **Check Code Before Asking**: Search code, configs, and git history before asking questions. Pick sensible defaults for reversible details; bring only user-owned direction or costly architectural trade-offs to the user.
- **Real-Path Verification**: Every task carries a runnable `Check` command. Reproduce bugs before fixing them, and verify changes through the real CLI or application entry point rather than mocks alone.
- **Lean Implementation**: Reuse existing code and standard libraries before adding new code. Fix real reachable bugs without speculative defenses, passthrough wrappers, or unrequested compatibility flags.
- **Fresh-Context Review**: reviews go to the read-only advisory agents in a fresh context — `oracle` checks requirement completion, proof, and code quality with trust-boundary checks at auth or external input, while `design-advisor` judges visible UI changes from the implementer's screenshots in parallel.
- **Parallel Worktrees & Logged Decisions**: `workflow next` schedules ready tasks and flags shared-file and shared-resource overlaps, plus worktrees whose branch is already merged. Parallel tasks run in isolated Git worktrees rooted at `Worktrees:` in `standards.md` (default `.workflow/worktrees/`). Difficult-to-reverse technical decisions append to `.workflow/decisions.md` (Git union merge prevents conflicts), project terms live in `glossary.md`, and cross-session research notes live in `research/<slug>.md`.

---

## How It Works in Practice

Pick the shortest path for the size and clarity of the change:

1. **Small change or bugfix**: edit code directly → run tests and the real entry point → commit. No task files, no review ceremonies.
2. **1–3 clear tasks**: `flow-break` writes task cards → `flow-implement` builds and archives them. No spec, no `flow-close`.
3. **Multi-task feature or contract/schema change**: `flow-spec` → `flow-break` → `flow-implement` → `flow-close`.

Every new substantive request runs through `flow-sharpen` once automatically. Invoke `flow-reframe` explicitly only when the problem itself is unnamed or has competing technical interpretations. If requirements or design remain unsettled, continue with `flow-grill`, then take the matching path above. Record unknowns that require multi-session exploration in `research/<slug>.md`, with unresolved items as `- [ ]` under `## Open questions`; `workflow next` lists notes that still have some.

---

## The 11 Workflow Skills

Most days only require 2–4 skills. The toolkit divides skills into **daily core skills** and **on-demand supporting skills**:

### Daily Core Skills

| Skill | When to Use | What It Does |
| :--- | :--- | :--- |
| `flow-start` | Session start / resuming / unsure what's next | Loads project standards, inspects queue state, and recommends or resumes the next step. |
| `flow-sharpen` | New substantive request | Deepens the brief with professional work, raw evidence, methods, experiments, and proof without expanding scope, then returns to normal routing. |
| `flow-grill` | Unclear requirements / open scope | Clarifies requirements and trade-offs against code facts. Moves directly to `flow-spec` or `flow-break` once settled, or saves a `research/<slug>.md` note with open items as `- [ ]` under `## Open questions`. |
| `flow-spec` | Unsettled architecture / complex multi-task effort | Writes a concise technical spec (`specs/<effort>.md`); skipped for 1–3 clear tasks. |
| `flow-break` | Splitting scope into tasks | Breaks specs or clear goals into task files with `Blocked by` dependencies and runnable `Check` commands. |
| `flow-implement` | Building a task or an effort queue | Builds, verifies, reviews, and archives tasks; coordinates parallel waves across worktrees under the `Worktrees:` root when given `<effort>`. |
| `flow-verify` | Pre-merge code review | Hands the requirements/proof/code-quality checklist to a fresh `oracle` subagent, adds security checks at trust boundaries, runs `design-advisor` in parallel for UI changes, and records the `Review:` outcome in the task; when the reviewer spawn itself fails it records `Review: skipped` and tells the user. |

### On-Demand Supporting Skills

| Skill | When to Use | What It Does |
| :--- | :--- | :--- |
| `flow-reframe` | The problem is unnamed / has competing technical interpretations | Rewrites the problem with verified expert terms, then hands back to `flow-grill` or the normal path; explicit invocation only. |
| `flow-close` | Wrapping up a spec effort | Runs all spec checks and the main flow on the delivery build, reviews any task marked `Review: skipped`, records acceptance upon user sign-off in a closeout that lists tasks with `Check waived` or `Review: skipped|waived`, and marks the spec done. |
| `flow-retro` | Rough session / workflow friction | Reviews session friction and proposes concrete automated checks, layout notes, or rule reductions (requires user approval). |
| `flow-architect` | High change friction / technical debt | Audits high-friction modules for duplication, dead code, and leaky abstractions, tracking actionable cleanup tasks. |

---

## Installation & Setup

### 1. Install the CLI

Via npm:

```bash
npm install --global @shizuku-yume/workflow
```

Or clone this repository and run `bin/workflow` directly.

### 2. Initialize a Project

From the root of your Git repository:

```bash
workflow init
```

Options:
- `--claude`: Also install Claude Code adapter files (`.claude/` and `CLAUDE.md`; auto-enabled when already present).
- `--no-claude`: Install `.agents/` and `AGENTS.md` only.
- `--no-hook`: Skip the pre-commit hook.
- `--force`: Overwrite locally edited managed files.

`init` installs the pre-commit hook by default; a non-git directory skips it, and an existing third-party hook is left untouched with a hint naming `workflow hook install --append`.

Development docs are committed with the repository by default. To keep the workflow machinery (skills, rules, CLI) committed while specs/tasks/done/research/decisions stay local and never pushed, run `workflow init --local-docs` (or `workflow update --local-docs` to switch an existing project; `--tracked-docs` switches back). In local mode the CLI-generated `.workflow/.gitignore` is an allowlist, linked git worktrees share the main checkout's single task queue through symlinks, and `workflow doctor` checks both modes for ignored-but-shared or tracked-but-local drift.

### 3. Pre-Commit Hook

The hook validates task files and decision formatting before each commit. `init` already installs it; install it by hand on a fresh clone or in a project that never had it:

```bash
workflow hook install
```

---

## CLI Reference

Use `workflow [-C <dir>] <command>` globally, or `.workflow/bin/workflow [-C <dir>] <command>` (`-C <dir>` targets another directory; all subcommands honor `--no-color` and `NO_COLOR`).

### Daily Commands

- `workflow next [--effort SLUG] [--all] [--brief] [--format text|json]`
  Lists ready tasks by priority, shows active/paused/blocked tasks, and warns on shared-file and shared-resource overlaps (counting both declared `Files:` and the files actually changed on task branches); tasks with an `Executor:` field are marked in the output. It also lists items waiting on upstream efforts (`Blocked by`), research notes with open questions, checklist-complete tasks not yet archived (an in-progress task appears only once), efforts ready to close, specs without tasks, efforts integrating on another branch or worktree, and stale worktrees whose branch is already merged; when archived tasks lack proof records it prints a hint to run `workflow validate --audit`. `--brief` prints a compact snapshot and stays silent when idle. When the project's copy is a minor version or more behind the toolkit, `next` and `validate` end with a one-line upgrade warning.
- `workflow task show <task>`
  Read-only view of one task (open or archived): resolved path, fields, Status, the proof lines found, and the problems `task archive` would report right now; changes nothing.
- `workflow task start <task>`
  Activates a task, records current HEAD as `Base commit`, sets `Status: active`, and advances matching spec to `in progress` if needed; warns about uncommitted files outside `.workflow/`, which `flow-verify` will review as part of the task.
- `workflow task archive <task> [--format text|json]`
  Verifies completed checkboxes, a `Check after:` or `Check waived:` with a real result, and a `Review:` outcome of `pass | blocked | skipped | waived` (`pass` requires detail such as base SHA or reviewer and rejects self-review; spikes need only their checkboxes and `## Findings`), strips `Status` and `Base branch`, moves to `.workflow/done/<effort>/` (removing `tasks/<effort>/` when empty), and validates repository state; when the last task of an unfinished effort is archived it prints the `flow-close` hint.
- `workflow task land <task> [--cleanup] [--format text|json]`
  Atomically lands an archived task under a repository-wide lock: verifies a clean tree and that the target branch (spec `Integration branch` or main) is an ancestor of the task commit, then creates a `--no-ff` merge; when the merge fails it runs `git merge --abort` so the target worktree is clean again and tells you to merge the target into the task branch, rerun Check, and retry. With `--cleanup`, removes the task worktree and branch when invoked outside that worktree. `--format json` prints a single JSON object (same for `archive`); exit codes unchanged.
- `workflow validate [--strict] [--audit] [--staged] [--format text|json]`
  Validates task files, archived tasks, specs (including spec `Blocked by` and task `effort:<slug>` dependencies), and `decisions.md`; task files accept an optional `Executor:` field. Imposes no whole-file byte cap on task files, instead warning on a `standards.md` over 80 lines, open `Check` redirections to `/tmp`, or bloated `## Progress` sections (code blocks over 25 lines or excess length, applied to archives with `--audit`); checks `Base branch` existence on open tasks only, while `--audit` re-checks historical archives. A `Review:` base SHA must be 7–40 hex characters and resolve to a commit. In local docs mode, `validate --staged` (the pre-commit hook) errors on staged `.workflow/` paths outside the shared set with a `git restore --staged` fix.
- `workflow doctor`
  Checks installed workflow files, branch version sync, the hook, worktree ignore rules, and `validate`.
- `workflow hook install|uninstall|status [--force|--append]`
  Manages the Git pre-commit validation hook; `init` installs it already.
- `workflow version`
  Prints the toolkit version.

### Setup & Maintenance

- `workflow init [--force] [--claude|--no-claude] [--no-hook] [--local-docs|--tracked-docs]` — Install workflow files and CLI into the current repo, including the pre-commit hook by default; `--local-docs` writes `Docs: local` into standards.md and generates the allowlist `.workflow/.gitignore`.
- `workflow update [--force] [--claude|--no-claude] [--no-hook] [--local-docs|--tracked-docs]` — Refresh unmodified skills, rules, and CLI while preserving local edits; prunes superseded managed review agents; refreshes unmodified format headers in `decisions.md`, `technical-debt.md`, and `glossary.md` (`--force` upgrades legacy unmarked headers without touching user entries); moves the old research-note directory to `research/` and fills in `.workflow/.gitignore`; without `--local-docs`/`--tracked-docs` it keeps the `Docs:` value in standards.md. An update crossing a minor version runs `validate --audit` afterwards and prints a one-line count of pre-existing violations (never failing the update). `update` never installs the hook, so `--no-hook` is a no-op.
- `workflow uninstall` — Remove unmodified managed files while keeping project standards, specs, tasks, and decisions.

---

## Project Layout

Created by `workflow init`:

```
AGENTS.md                        # Entry rules for agents (marked block)
.agents/
  skills/<name>/SKILL.md         # 9 workflow skill definitions
  agents/oracle.md              # Read-only senior engineering advisor (review and design calls)
  agents/design-advisor.md      # Read-only UI/UX design advisor
.workflow/
  bin/workflow                   # Repo-local CLI (Bash)
  bin/workflow-core.py           # Validator and queue engine (Python 3 stdlib)
  CONVENTIONS.md                 # Shared workflow conventions
  STYLE.md                       # Writing and reporting rules
  standards.md                   # Project commands, layout, Evidence directory, worktree root, Landing mode
  glossary.md                    # Domain terms (Git union merge)
  decisions.md                   # Consequential decisions log (Git union merge)
  technical-debt.md              # Tracked technical debt
  .gitignore                     # Ignores worktrees/ and HANDOFF.md (generated by the CLI)
  specs/<effort>.md              # Technical specifications
  tasks/<effort>/<NN>-<slug>.md  # Open task cards
  research/<slug>.md             # Durable research notes, open items under ## Open questions
  done/<effort>/                 # Archived tasks and closeout notes
```

---

## Requirements

- **OS**: Linux / macOS (POSIX)
- **Shell**: Bash 3.2+ (stock macOS Bash compatible)
- **Python**: Python 3.8+ (standard library only, for `validate` and `next`)
- **Git**: Version control and branch inspection
- **Node.js** (Optional): Node.js 14+ (only for global npm installation)

---

## License

MIT
