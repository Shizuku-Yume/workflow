# Changelog

What changed in each version and what an existing project has to do about it.
Usage lives in the README and in `--help`.

## 2.14.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then `workflow update` on the main
branch and commit the refreshed skills and shared files.

### Changes

- **Task framing skills (`flow-sharpen`, `flow-reframe`)**: new substantive requests
  automatically receive a compact professional framing pass without scope expansion.
  Ambiguous problem shapes can be explicitly reframed with verified domain terms before
  `flow-grill`; existing tasks with a settled brief do not repeat either pass.

## 2.13.2

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then `workflow update` on the main
branch and commit the refreshed CLI.

### Changes

- **Pre-commit hook under `Docs: local`**: the hook judges only what a commit carries
  (no staged local docs, a valid `standards.md`). A half-written card of a task running
  in another window no longer blocks unrelated code commits; `validate`, `next`, and
  `task archive` still judge the docs on disk.

## 2.13.1

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then `workflow update` on the main
branch and commit the refreshed shared files.

### Changes

- **Leave no leftovers (`CONVENTIONS §8`, `flow-implement`, `flow-verify`, `flow-close`,
  `AGENTS.md`)**: tests, scripts, and checks remove the temp directories, files,
  processes, and ports they create, in teardown that also runs on failure; keeping
  scratch needs an explicit opt-in that prints the path. Every task ends by checking
  the system temp directory, the home directory, and the repo root for what its runs
  left, fixing the leaking code, and deleting what the project created. The review
  brief flags leaking tests, and `flow-close` sweeps the effort's worktrees, branches,
  and leftovers.
- **`validate`**: a missing `.workflow/tasks/` directory is a normal state (git drops
  empty directories; `task archive` removes emptied ones) and no longer warns on every
  commit.

## 2.13.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # add --force if managed files were edited locally and you want the refreshed copies
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into active branches and worktrees so every environment uses the
updated rules and CLI.

- The bundled review agents changed: `workflow-reviewer` and `security-reviewer` are
  replaced by two read-only advisory agents, `oracle` (requirements, proof, code
  quality, trust boundaries, design calls) and `design-advisor` (visible UI).
  `workflow update` installs the new files and prunes the old managed copies; delete
  any locally kept copies of the old agents by hand.
- **If the project's root `.gitignore` ignores `.workflow/` or `.agents/` as a whole:**
  remove those lines first, then run `workflow update --local-docs`. The shared set
  (rules, skills, CLI, `standards.md`, `AGENTS.md`, `.agents/`) becomes committable
  again while the development docs stay local through the generated allowlist
  `.workflow/.gitignore`; run `git rm -r --cached` on any local doc path that is
  already tracked, and commit the shared set. The archive ledger seeds itself from
  the done/ tasks present at the switch. Keep a backup before checking out commits
  from before the switch, and never run `git clean -x` inside a linked worktree —
  the shared queue there is a symlink into the main checkout.
- `standards.md` gains three optional lines: `Docs: tracked | local` (written by
  `init`/`update --local-docs`), `Gates:` (project-wide check commands every task
  passes before landing), and `Design:` (design-system sources for UI work).
- Projects that patched `.workflow/bin/workflow-core.py` to add an `Executor:` field:
  the field is now upstream, so run `workflow update --force` to replace the patched
  copy (`update` skips an edited CLI otherwise).

### Changes

- **Advisory agents replace the bundled reviewers (`CONVENTIONS §3, §5`, `flow-verify`)**:
  - `oracle` runs every `flow-verify` review: the workflow-specific checklist that
    lived in `workflow-reviewer.md`/`security-reviewer.md` (requirements & proof,
    docs hygiene, code quality, trust-boundary checks) now travels in the review
    brief `flow-verify` hands it, since the agent files are zero-shot and
    project-agnostic. The same agent covers trust-boundary review, `flow-close`
    effort review, small changes at trust boundaries, unresolved high-impact design
    calls in `flow-grill`/`flow-spec`, and the replan when a Check fails twice with
    no clear cause.
  - `design-advisor` reviews any change to visible UI once the implementer has saved
    screenshots tagged with the flow step to the Evidence directory (it never
    captures evidence itself); it runs in parallel with `oracle` in `flow-verify`,
    sets visual direction in `flow-grill`/`flow-spec`, and reviews the final screens
    of a UI effort in `flow-close`. Findings that break the `Design:` sources in
    `standards.md` are blocking.
  - Fallback when the host has no agent by that name: the host's review/advisor role
    or a fresh read-only subagent with `.agents/agents/<name>.md` as its brief.
    `Review: skipped — <agent tried>: <error>` is valid only after a spawn attempt
    failed. Canonical pass line: `Review: pass (base <sha>, reviewer oracle)`.
  - Blocking scope rule: blocking only for problems the diff introduces or the
    task's acceptance explicitly covers; pre-existing defects are nonblocking and
    go to `technical-debt.md`. A blocking finding that shows a plan or design
    assumption is false goes to replan, never to a waiver. Review rounds are counted
    mechanically by `Review: blocked` lines; in unattended runs the second one means
    `Status: blocked`, never a third round.
- **Local docs mode (`Docs: local`)**: `standards.md` carries the mode; the CLI keeps
  the shared set (`.workflow/bin`, rules, `standards.md`, `.workflow/.gitignore`,
  `.agents/`, `AGENTS.md`) committed and everything else under `.workflow/` local
  through an allowlist `.workflow/.gitignore`. Linked git worktrees get symlinks into
  the main checkout's local docs so every worktree sees one queue. The archive
  ledger `.workflow/done/.ledger` replaces HEAD comparisons for new-archive
  judgement; switching a project to local mode seeds it from existing archives.
  `validate --staged` errors on staged paths outside the shared set; `doctor`
  cross-checks ignore/tracking drift in both modes.
- **CLI additions and fixes**:
  - `workflow task show <task>` — read-only: resolved path, fields, Status, proof
    lines, and the problems `task archive` would report now.
  - `--format json` on `task archive` and `task land`: one JSON object on stdout,
    exit codes unchanged. `task land` runs `git merge --abort` when the merge fails
    and tells you to merge the target into the task branch, rerun Check, and retry.
  - Optional `Executor:` task field (who or what runs the task), shown in
    `workflow next` text and JSON output.
  - `Review:` base SHAs must be 7–40 hex and resolve to a commit (warning for
    existing archives, error for open tasks and new archives); proof-gate error
    messages carry a passing example in their fix line.
  - `next` deduplicates in-progress checklist-complete tasks, collapses non-task
    files under `tasks/` into one warning, counts the actually changed files of
    active task branches in file-overlap warnings, and prints one line when archived
    tasks lack proof records. `validate --audit` applies the `## Progress` size
    warnings to done/ tasks. When the project's CLI is a minor version or more
    behind, `validate`/`next` end with an upgrade warning, and `update` crossing a
    minor version runs `validate --audit` afterwards with a one-line violation count.
  - `task archive` refuses an open task whose last `Review:` is `blocked` and names
    the paths forward (fix and re-review, `Review: waived`, or `Status: blocked`
    plus `## Blocked` and a `flow-break` amend).
- **Rules and skills**:
  - `flow-break` runs each new task's Check on the base commit and records the
    outcome next to it (`(on base: passes | fails at …)`); generated artefacts
    (dist, bundles, locale files) route to a single owner task; when one task
    `Delivers` what another wires up, the consumer's checklist names it
    (`- [ ] wire <deliverable> from NN`) and `flow-close` checks every `Delivers`
    has a consumer.
  - Pre-existing failure claims are valid only when reproduced on a clean checkout
    of the merge-base, with the command and receipt recorded (`CONVENTIONS §6`).
  - Archive hygiene: before archiving, collapse `## Progress` to proof lines, root
    cause, and one line per review round; full reports go to the Evidence directory
    and `Review:` lines cite Evidence paths, never session URLs or machine-local
    absolute paths (`CONVENTIONS §2.1`).
  - `flow-close` closeout's Shipped section carries one line per task (ref, Check
    result, Review outcome, base SHA); with 2+ reworked tasks or efforts with more
    than 2 review rounds it drafts a retro entry instead of a one-line suggestion.
  - Before recording a user correction or objection in `decisions.md`, restate it
    and get confirmation (`CONVENTIONS §1`).
  - `STYLE.md`: reports follow the language of the user's latest message even after
    long tool runs; product-facing docs carry no defensive caveats, rotting pinned
    versions, or unrequested implementation detail.
  - Agents put scratch output in the Evidence directory, never at the repo root.

## 2.12.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # add --force if AGENTS.md or log headers were edited locally and you want the updated blocks
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into active branches and worktrees so every environment uses the
updated rules and CLI.

- `workflow update` refreshes unmodified `<!-- workflow:start --> ... <!-- workflow:end -->`
  headers in `decisions.md`, `technical-debt.md`, and `glossary.md`; pass `--force` to
  upgrade legacy unmarked headers above `## Entries` / `## Terms` without touching existing
  entries.
- `Review: pass` now requires a detail such as `Review: pass (base <sha>)` and rejects
  self-review; open `Check` commands redirecting output to `/tmp` or `/var/tmp` trigger a
  `validate` warning (cite receipts in the Evidence directory instead).

### Changes

- **Proof, review routing, and `## Progress` bounds (`CONVENTIONS §2.1, §5`)**:
  - `Review: pass` rejects bare `pass` with no detail and rejects self-review
    (`self-review`, `自审`, `自我审查`) in both `workflow task archive` and
    `workflow validate`; existing `Review: pass (base <sha>)` lines remain valid.
  - Reviewer selection falls back in order: registered `workflow-reviewer` → host's dedicated
    code-review agent or review model role with `.agents/agents/workflow-reviewer.md` → a
    fresh read-only subagent or isolated worker session; `workflow-reviewer.md` also inspects
    visual/screenshot receipts in the Evidence directory when UI changes.
  - `workflow validate` warns when an open task's `Check` redirects or pipes output to `/tmp/`
    or `/var/tmp/`, while still allowing runtime isolation such as `HOME=/tmp/...` or
    `mktemp -d`.
  - Removed the 16,384-byte whole-file size warning on open tasks so specs and checklists
    have no byte cap; `validate` instead warns when `## Progress` contains a fenced code
    block over 25 inner lines or exceeds 60 non-empty visible lines or 8,000 characters.
  - `workflow task archive` strips `Base branch` alongside `Status` and removes
    `.workflow/tasks/<effort>/` when emptied; `validate` checks `Base branch` ref existence
    only on open tasks under `tasks/`.
- **Atomic `workflow task land`, effort `Blocked by`, and parallel/unattended rules (`CONVENTIONS §1, §2, §4, §7`)**:
  - Added `workflow task land <task> [--cleanup]`, serialized via an exclusive repository lock
    (`<git-common-dir>/workflow-land.lock`). It verifies a clean working tree and that the
    target branch (`Integration branch` or main) is an ancestor of the task commit, creates a
    `--no-ff` merge onto target, and with `--cleanup` removes the task worktree and branch
    when invoked outside that worktree.
  - `specs/<effort>.md` accepts optional `**Blocked by:** <effort>[, <effort>/<NN>]`, and
    task files accept `effort:<slug>` in `Blocked by:`. Unsatisfied effort blockers hold
    tasks under `Waiting on dependencies` in `workflow next` and are validated for existence
    and cycles.
  - `workflow next` deduplicates `Goal:` lines and names checked-out worktree paths under
    `Integrating on another branch` so `workflow -C <path> next` can inspect them directly.
  - Added conventions for intra-task slice parallelism (lock shared interfaces first, fan out
    over disjoint files, converge shared status/ledger updates in one final gate task),
    unattended run discipline (never invoke interactive question tools, conservative defaults,
    strict `Status: blocked` criteria), `flow-close` receipt reuse when a final gate task
    already verified the shipping tree, and `flow-grill` preferring structured question
    tools when available.
- **CLI and templates**:
  - Added `workflow -C <dir> <command>` to run any command against another directory.
  - Honored `--no-color` and `NO_COLOR` across all `bin/workflow` commands (`doctor`, `hook`,
    `init`, `update`, `uninstall`), matching `workflow-core.py`.
  - Wrapped format headers in `templates/project/.workflow/{decisions,technical-debt,glossary}.md`
    with `<!-- workflow:start --> ... <!-- workflow:end -->` for managed refreshes on
    `workflow update` (`uninstall` still leaves these user-owned files untouched).
  - Expanded `STYLE.md` with chat-shape, plain-language, matter-of-fact error, and
    status/report formatting rules, aligned the `AGENTS.md` template's `STYLE.md` summary
    sentence, and added Evidence screenshot/visual receipt inspection to `workflow-reviewer.md`.

## 2.11.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # add --force if AGENTS.md was edited locally and you want the updated block
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into active branches and worktrees so every environment uses the
updated rules and CLI.

- `workflow update` moves `.workflow/maps/` to `.workflow/research/` (an entry whose name
  already exists there stays in `maps/` with a warning) and creates `.workflow/.gitignore`,
  or adds whichever of `worktrees/` and `HANDOFF.md` it is missing.
- Run `workflow hook install` if the project never installed the hook: only `workflow init`
  installs it by default.
- `standards.md` is project-owned, so add by hand what applies: `Evidence: <path>` for check
  logs and receipts, `Worktrees:` for the worktree root, and `Shared resources:` for devices,
  ports, or anything else only one task can use at a time.
- Tasks archived from now on need a `Review:` line and a `Check after:` or `Check waived:`
  in `## Progress`. Archives already committed are not re-judged unless `--audit` is passed.
- User waivers are recorded in the task (`Check waived: …`, `Review: waived …`) instead of
  `decisions.md`.
- Research notes list unresolved items as `- [ ]` under `## Open questions`; a migrated map
  that already uses that heading keeps showing in `workflow next`.
- JSON consumers of `workflow next --format json` rename `open_maps` to `open_research`.
- The `decisions.md` header is project-owned: add the optional `Effort:` field and drop
  `newest last` by hand if wanted.

### Changes

- **Proof and review records (`CONVENTIONS §2.1, §5`)**:
  - One archive gate now serves `workflow task archive` and `workflow validate` (new archives,
    or all with `--audit`): it requires a `Check after:` or `Check waived:` with a real value,
    a `Review:` outcome of `pass | blocked | skipped | waived` with a reason for `skipped` and
    `waived`, a `Check after` that does not cite `/tmp` or `/var/tmp`, and no `<...>`
    placeholder `Base commit`. Spike tasks are exempt from the proof and review rules but still
    need every item ticked and a filled-in `## Findings`.
  - `Check after` values that record no result (`n/a`, `not run`, `pending`, `跳过`, …) are
    rejected. A narrower observation such as a passing build does not satisfy a Check that
    asked for more.
  - `Review:` outcomes live in `## Progress` (`pass`/`blocked` with the base SHA,
    `skipped — <reason>`, `waived — <finding>; user, <date>`); the last line wins.
  - Degraded mode: when a reviewer subagent cannot be spawned or fails, record
    `Review: skipped — <reason>` and tell the user. `flow-close` reviews every skipped task
    before the effort can close.
  - The closeout gains a section listing tasks with `Check waived` or `Review: skipped|waived`.
  - Two failed attempts at the same `Check` now force a replan for every task type, not only
    bugfixes.
  - When the work ports or must match an existing reference, at least one spec `W` check
    compares against the reference itself instead of an item list derived from it.
- **`workflow next` reports more (`CONVENTIONS §2, §7`)**:
  - New sections: open research questions, checklist-complete tasks not yet archived, efforts
    ready to close, specs without tasks, shared-resource overlaps across ready tasks, and
    stale worktrees whose branch is already merged (first five, all with `--all`), each naming
    the `git worktree remove` command.
  - JSON gains `open_research`, `unarchived`, `ready_to_close`, `specs_without_tasks`,
    `resource_overlaps`, and `stale_worktrees`; `open_maps` is gone.
  - These sections print even when there are no task files, respect `--effort`, and count as
    activity for `--brief`.
  - `workflow task archive` prints `Last open task of <effort>: run flow-close <effort>` when
    the last task of an unfinished effort is archived.
- **Evidence, worktrees, shared resources, research notes (`CONVENTIONS §2, §7`)**:
  - `standards.md` names one `Evidence:` directory; `Check after` cites receipts there, never
    `/tmp` or another temporary directory.
  - The worktree root is `Worktrees:` in `standards.md`, defaulting to `.workflow/worktrees/`
    and ignored through `.workflow/.gitignore`.
  - `Shared resources:` declares things only one task can use at a time, with how to claim and
    release them; tasks list them in `Resources:` and run one after another.
  - `research/<slug>.md` replaces `maps/<slug>.md` for durable notes that specs and tasks
    cite in `Read first`; unresolved items are `- [ ]` under `## Open questions`.
- **Bounded files (`CONVENTIONS §2.1, §5`)**:
  - `validate` warns on a `standards.md` over 80 lines and on an open task file over 16384
    bytes.
  - `## Progress` holds current state: superseded attempts collapse to one line each and long
    logs move to the Evidence directory.
  - `decisions.md` accepts an optional `Effort:` field; entries are cited by date and title
    because union merge interleaves them.
- **Fixes**:
  - `init` and `update` create `.workflow/.gitignore` (`worktrees/`, `HANDOFF.md`) or add
    whichever pattern is missing. It is generated rather than shipped because npm strips
    `.gitignore` files from tarballs. `uninstall` removes it only when it still matches.
  - `workflow task start` no longer prefixes inserted header fields with `- ` unless the
    existing header is a bullet list, and warns about uncommitted files outside `.workflow/`
    that `flow-verify` will review as part of the task.
  - A new archive with a placeholder `Base commit` is rejected by both `workflow task archive`
    and `workflow validate`; a leftover `Status` under `done/` is rejected by `validate`.
- **Install and upgrade**:
  - `workflow init` installs the pre-commit hook unless `--no-hook` is passed; a foreign hook
    is left untouched with a hint naming `workflow hook install --append`. `workflow hook
    install` remains for fresh clones and existing projects.
  - `next`, `validate`, `task`, `doctor`, and `hook` warn on stderr when the project's
    `.workflow/.workflow-version` differs from the running CLI. `doctor` also reports a newer
    toolkit on `PATH`, an unignored worktree directory, and — as an informational line, not a
    problem — a missing hook.

## 2.10.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # add --force if AGENTS.md was edited locally and you want the updated block
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into active branches and worktrees so every environment uses the
updated rules and CLI.

- If using parallel worktrees, ensure `.workflow/worktrees/` is ignored by git
  (e.g. by adding `.workflow/worktrees/` to your project `.gitignore`).
- If using pre-commit hooks, run `workflow hook install` to update to the index-staged
  validator.

### Changes

- **Atomic task lifecycle CLI (`workflow task start` and `workflow task archive`)**:
  - Added `workflow task start <task>` (accepts bare number or `<effort>/<NN>`): records
    current git HEAD as `Base commit:`, sets `Status: active`, and advances matching
    spec to `in progress` with full rollback if the spec update fails.
  - Added `workflow task archive <task>`: verifies all checklist items are ticked,
    verifies `Check after:` proof in `## Progress` (or `## Findings` for spike tasks),
    removes `Status`, moves the file to `.workflow/done/<effort>/`, preserves file
    mode/permissions, and runs repository validation on the resulting state with full
    rollback if the newly archived task introduces errors.
  - Defends task resolution and spec matching against path traversals (such as
    `Effort: ../../../outside`) and symlinks escaping `.workflow/tasks`.
- **Worktree sandboxing and review bounds**:
  - Moved default parallel worktree path into the project sandbox at
    `.workflow/worktrees/<effort>-<NN>` (with `.gitignore` rules in templates and
    `.workflow/`), avoiding permission and path escape issues outside the repository
    (`CONVENTIONS §7`, `flow-implement`).
  - Capped review-fix cycles at 2 rounds in `flow-verify` (`CONVENTIONS §5`), automatically
    stopping and escalating to the user on persistent blocking findings.
  - Updated `flow-implement` to invoke `workflow task start` and `workflow task archive`.
- **Git hook staged validation**:
  - `workflow hook install` pre-commit hook now runs `workflow validate --staged`,
    inspecting the staged git index (`git ls-files --stage`) rather than the working tree,
    allowing dirty unstaged worktree edits while blocking commits with malformed task,
    spec, or decision metadata.
- **CLI and engine hardening**:
  - Consolidated per-file `.workflow-managed` dotfiles into `.workflow/.workflow-version`
    manifest; `workflow update` migrates and removes legacy `.workflow-managed` dotfiles
    automatically.
  - Batched `workflow next` git object inspection via `git cat-file --batch` and
    `--batch-check`, deduplicating `.workflow/done` trees.
  - Made `**Supersedes:**` in `decisions.md` append-only (no modification of older entries,
    preserving git union merge safety). Supported `**Decided by:** user | agent`.
  - Hardened CLI tempfile handling with cleanup traps on signals and exit.
  - Robust JSON output parsing in `workflow doctor` without regex scraping.

## 2.9.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # add --force if AGENTS.md was edited locally and you want the updated block
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into active branches and worktrees so every environment uses the
updated rules and CLI.

- If `standards.md` cites `CONVENTIONS.md` section numbers, renumber them: sizing and
  routing is now §3, state and handoff §4, review §5, bugs §6, branches §7, lean code §8.
- If you reopen an older closed spec effort, rename `done/<effort>/retrospective.md` to
  `done/<effort>/closeout.md` before running `flow-close`.

### Changes

- **Consolidated rulebook and skills**:
  - Folded `phase-boundaries.md`, `merge-strategy.md`, and `spike-tasks.md` into
    `CONVENTIONS.md`; `workflow update` deletes unedited copies.
  - Retired `flow-map`: `flow-grill` now writes `maps/<slug>.md` directly when open
    questions span sessions.
  - Added user-invoked `flow-retro` to turn concrete session friction into automated
    checks, layout pointers, or rule reductions (`flow-architect` also stays
    user-invoked; `flow-spec`, `flow-break`, and `flow-close` are agent-invocable again
    so hand-offs work in Claude Code).
  - Dropped the `thorough` argument from `flow-implement`; run `flow-architect` directly
    for audits.
- **Leaner templates, routing, and review**:
  - Separated requirement clarity (`flow-grill` when scope is open) from change size
    (small edit, 1–3 tasks without spec/`flow-close`, multi-task spec effort) across
    `AGENTS.md`, `CONVENTIONS.md`, and READMEs.
  - Renamed `flow-close`'s acceptance record from `done/<effort>/retrospective.md` to
    `done/<effort>/closeout.md` (`# Closeout: <effort>`), avoiding confusion with
    `flow-retro`.
  - Simplified `flow-break`: removed redundant `Delivers:` from the default task
    template (`validate` still accepts it), removed `Question:` / `Time box:` ceremony
    from `spike` tasks, and set specs to `in progress` on the landing branch when
    writing tasks to avoid parallel worktree conflicts.
  - Streamlined `standards.md` with `<TODO: ...>` placeholders (dropping `Evidence` and
    `What we do not do` boilerplate) and removed `glossary.md`'s stale `doctor` syntax
    note.
  - Calibrated `workflow-reviewer` with plain `Requirements & proof` and `Code quality`
    sections (replacing `Brief A`/`Brief B`), flagging docs only when a change leaves
    existing statements stale or contradicted.
- **CLI**:
  - Replaced `workflow pulse` with `workflow next --brief` (compact snapshot, silent
    when idle, no repeated prompt directives).
  - Replaced `**Mine:** yes | no` in `decisions.md` with `**Decided by:** user | agent`
    (existing `Mine:` lines remain accepted).
  - Dropped unused legacy task/spec fields and aliases in `workflow validate` (`started`,
    `finished`, `done when`, `scope`, `spec`, `dependencies`, `notes`, `goal`, `urgent`,
    `Base:`, `Type:`) and dropped glossary syntax linting and task-draft counters in
    `workflow doctor`.
  - Narrowed `workflow doctor` placeholder detection on `standards.md` so code generics
    and HTML tags (`Result<void>`, `<div>`) no longer trigger false positives, and
    cleaned up `workflow update` summary output.

## 2.8.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then on the main branch with a
clean tree run:

```sh
workflow update   # use --force if AGENTS.md was previously customized and you want the new Scope limits block
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Merge the main branch into every active branch and worktree so all environments run
the same rules and CLI.

- `standards.md` is preserved by `update`. Its template now suggests naming any
  untrusted exposure or adversary under `## What this project is` (otherwise a
  cooperating local operator is assumed, CONVENTIONS §10).

### Changes

- **Scope limits and Anti-OverDefense (`AGENTS.md`, `CONVENTIONS §10`, `STYLE.md`)**:
  Always-loaded HERO guardrails bound proposed fixes without suppressing bug discovery —
  blocking unpaid hashes (`H`), unreachable corner-case hardening (`E`), rubric/re-verification
  loops (`R`), and unrequested flags/wrappers/compat layers (`O`), adding the minimalism
  ladder (codebase → stdlib → platform → installed dep → minimal code) and
  clean-deliverable rules (no defense transcripts, trial-and-error traces, leaked
  prompt rules, or AI signatures). Reviewers (`workflow-reviewer`, `security-reviewer`)
  are calibrated with Find-vs-Propose and cooperating-local-operator defaults.
- **Streamlined rulebook and skills (~25–30% shorter)**: Removed cross-file duplication,
  the Spec `Convergence gate` rubric, rigid report line-count mandates, the
  `Review boundary:` pseudo-grammar, and redundant check reruns on no-op rebases
  (`merge-strategy.md` now reruns suites on landing only when the landing branch actually
  moved ahead).
- **Direct task breakdown & PR doc stacking (`CONVENTIONS §2, §4, §5`)**: Clear 1–3
  task work needing no durable spec skips `flow-spec` and `flow-close` and goes straight
  to `flow-break`; under `Landing: pr`, task 01 may stack on an unmerged planning PR
  branch (`Base branch:`) instead of stalling on doc-only PRs.
- **Whole-effort DAG orchestration (`flow-implement <effort>`, `CONVENTIONS §9`)**: Passing
  `<effort>` runs a wave-by-wave coordinator over
  `workflow next --effort <effort> --all --format json`, dispatching non-overlapping tasks
  into parallel worktrees, serializing `file_overlaps`, harvesting completed subagents
  immediately without waiting for batches, and taking over or amending blockers stuck for
  two rounds.
- **Combined leaf review fast-path (`CONVENTIONS §7`, `flow-verify`)**: Localized leaf
  tasks (no trust boundary, no contract/spec change, ≤3 files or mechanical batch) can
  run a single combined A+B `workflow-reviewer` pass instead of two separate cold-start
  subagents.
- **Grounded handoffs and ephemeral `.workflow/HANDOFF.md` (`CONVENTIONS §6`, `flow-start`, `phase-boundaries.md`)**:
  Handoffs reconcile with disk artifacts without rerunning settled checks, record failed
  routes/counterexamples, and support a read-and-retire `.workflow/HANDOFF.md` when
  switching sessions with no active task file.

### CLI

- `workflow next` adds `--effort SLUG` and `--all`, reports shared `Files:` paths across
  ready tasks, and expands `--format json` ready entries with `task`, `path`, `branch`,
  `files`, plus top-level `file_overlaps`.
- New `workflow pulse [--effort SLUG] [--quiet-idle] [--format text|json]`: compact queue
  snapshot + anti-drift execution reminder for multi-hour autonomous runs (stays silent
  when idle under `--quiet-idle`).

## 2.7.1

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then `workflow update` on the main
branch and commit the result.

### Fixes

- `validate` no longer prints `DeprecationWarning` lines on Python 3.13 and later
  (positional `maxsplit`/`count` in the decision-log parser). The core tests now fail
  on any deprecation warning.

## 2.7.0

### Upgrade

Run `npm install --global @shizuku-yume/workflow`, then in each project, on the main
branch with a clean tree:

```sh
workflow update
git add .workflow .agents AGENTS.md && git commit   # plus .claude CLAUDE.md if used
```

Then merge the main branch into every branch and worktree still in use: each tree
runs the rules it has checked out, so an uncommitted or unmerged update reaches
nobody else. `doctor` now says when a branch runs a different version than main.

- **`validate` may report new errors**, each on a real inconsistency:
  - a task file being archived (in `done/` but not yet in `HEAD`) with an unticked
    checklist item, or without `Check after:` (a spike: without `## Findings`);
  - a spec just set to `done` whose retrospective has no `**Accepted:**` line (one
    more than its `## Reopened` sections);
  - a spec that says `done` while a task of its effort is still under `tasks/`. This
    one can show up in old projects: set the spec back to `in progress` or archive
    the task.

  Archives already committed are never re-judged.
- `standards.md` is yours, so `update` leaves it alone. The template gained two
  lines worth copying: `Real path:` (how to run the product as a user does, and
  where test credentials come from) and `Evidence:` (where receipts go).

### Changes

- **Proof runs on the real path.** A Check proves what it runs against; one that
  uses a fixture, mock or recorded reply says so, and behaviour that depends on a
  real service is checked against it (CONVENTIONS §2.1). A spec has at least one
  check that walks the main use end to end. The reviewer brief treats stand-in-only
  evidence as missing.
- **Closing an effort reruns its checks on what ships.** `flow-close` runs every spec
  check on the landing branch's head, built the way a user gets it; task Checks and
  earlier receipts were taken on the pieces and don't count. The demo goes through
  the real entry point.
- **Only the user accepts an effort.** Passing checks are not acceptance. The spec
  stays `in progress` until the user says yes, recorded as `**Accepted:**` in the
  retrospective; anything short of it is reported as what it is (CONVENTIONS §6).
- **Replacing behaviour starts with a map of it.** For a port, migration, rewrite or
  engine swap, `flow-grill` first maps each old flow and concept to its counterpart
  and treats every difference as an open decision; the spec adds a check that the
  main flows still behave as before.
- **Delegation keeps the proof with the task** (new CONVENTIONS §9). Whoever
  archives a task has run its Check before and after, the real path and the review;
  a subagent told to skip checks builds a piece. No task archives on the promise
  that a later gate checks it. Briefs name the absolute worktree, and parallel
  subagents share neither a tree nor the product's runtime state.
- **One place for each state.** Task state in the task file, effort state in the
  spec header, what's next from `next`; other documents link instead of restating,
  and superseded plans leave the spec. Status answers lead with done or not and
  what is left (STYLE).
- **Integration branches.** An effort that can't land piece by piece names
  `**Integration branch:**` in its spec header. `flow-break` cuts it after the plan
  commit; task branches start from it and land on it; the main branch is merged in,
  never rebased; `flow-close` runs there and lands it on main by fast-forward or one
  merge commit, never by replacing main's tree (`merge-strategy.md`).
- **Landing rules close the gaps that let work drift.** A landing needs a clean
  tree: stop and ask instead of routing work around unclaimed changes. One task,
  one branch; restarts go through `attempt/<effort>-<NN>`. Worktrees live beside
  the repository, never in a temporary directory. Evidence goes where
  `standards.md` says, one current receipt per Check.
- **Archiving needs a finished task.** Every checklist item is ticked, or deleted
  with the reason in `## Progress`.
- **Speed cuts repetition, not proof.** An instruction to go faster drops reruns of
  unchanged checks, re-reviews and replayed history; skipping a task's Check or the
  real-path run needs the user to name it (CONVENTIONS Precedence).
- `flow-break` cuts the first task of a multi-module effort as a thin end-to-end
  slice, and treats a task with many blockers as a gate that checks the whole.
- After a compaction or resume, reread `next` and the active task file before acting.

### CLI

- `next` names the branch and commit it read when that is not the main branch, and
  how far main is ahead. It lists tasks already landed on main but still open in
  this tree, shows an effort integrating on another branch as one line (run `next`
  there for its tasks), and names tasks that several branches claim. JSON gains
  `tree`, `integrating` and `duplicate_claims`.
- `validate` checks archive completeness, a done spec with an open task, and a
  spec marked done without a recorded acceptance (see Upgrade).
- `doctor` warns when this branch's workflow version differs from the main
  branch's, and when the last `update` is not committed.
- `update` ends by saying to commit on the main branch, and warns when run on
  another branch.

## 2.6.4

### Upgrade

Run `npm install --global @shizuku-yume/workflow` to update the global CLI, then `workflow update` in existing projects.

### Changes

- Scope a review round to a boundary: a comparison point, its paths, and the deliverable and trust boundaries. A fix inside the boundary needs no new round; a `blocking` finding or a boundary-moving fix gets one delta round carrying every such fix at once. The reviewer names the boundary and `flow-implement` records it in `## Progress` and the pause handoff (CONVENTIONS §7, §6).
- Trigger the security pass on a named trust-boundary list instead of any file path, and review the boundary closure rather than the whole change set. Adds the `security-reviewer` agent brief; CONVENTIONS §7 names the agent and the fallback brief.
- `flow-verify` effort mode reuses each task's `Review boundary` record and runs a fixed assembly checklist (spec checks, the integration diff from the effort's true base, cross-task interfaces, generated/config/schema/API compatibility, the aggregate trust-boundary inventory), instead of re-reviewing tasks that already passed.
- A rebase, a landing or an integration merge starts a new review round (`merge-strategy.md`).

### Fixes

- `next` reads every branch naming a task, not just the newest, and treats an archive carried by any branch — including an integration branch not named after the task — as finished-not-landed. A stale slice branch no longer masks a task that is already archived elsewhere.

## 2.6.3

### Upgrade

Run `npm install --global @shizuku-yume/workflow` to update the global CLI, then `workflow update` in existing projects.

### Changes

- Add `workflow hook install --append` to inject a managed pre-commit validation block into an existing hook and remove only that block on `hook uninstall` or `uninstall`.
- Recognize `Base branch` in task metadata and `next`, surfacing stackable tasks when blockers are finished on unlanded branches and treating blockers archived on a recorded `Base branch` as satisfied.
- Validate `Priority` and `Status` across all `.workflow/specs/*.md` files even before tasks are broken down, and verify recorded `Base branch` refs.
- Sort remote task branches by committer date and support multi-slash remote names.
- Instruct `flow-start` to populate unfilled `.workflow/standards.md` placeholders from repository configs on first run.

### Fixes

- Let single-tree local tasks switch back to main for landing; with separate
  worktrees, land from main's tree and remove the task tree before its branch.
- Preserve the original dirty-file record on resume so a task's own unfinished changes are not mistaken for unrelated work.
- Prepend the managed `AGENTS.md` workflow block to existing content and leave one blank separator line between them during `init` and `update`.

## 2.6.2

### Upgrade

Run `npm install --global @shizuku-yume/workflow` to update the global CLI, or `workflow update` in existing projects.

### Changes

- Complete npm package distribution and Trusted Publishing release automation.

## 2.6.1

### Upgrade

Install the npm CLI with `npm install --global @shizuku-yume/workflow`, then run
`workflow update` from the target project. If the project uses the pre-commit hook,
rerun `.workflow/bin/workflow hook install` to refresh it. No new task fields are
required.

### Fixes

- Keep pre-commit validation fail-closed when Python, the validator core, or the
  project's copied CLI is unavailable; normal validation warnings still pass.
- Let `next` resolve blockers from the legacy flat archive layout when the task file
  carries its `Effort`.
- Keep pause and PR task claims visible through the committed branch state, and keep
  reopened effort retrospectives append-only.
- Use the shared decision-log threshold in planning, implementation and review;
  routine choices and declined nonblocking suggestions no longer require bookkeeping.
- Remove module/decision counts and the 30-line re-review threshold. Judge task size
  by impact, and re-review fixes that change scope or introduce a new risk.
- Do not reconfirm settled answers or force a new map session for each question.

## 2.6.0

### Upgrade

From the toolkit checkout, in each project:

```sh
~/tools/workflow/bin/workflow update
git add .workflow .agents AGENTS.md && git commit
```

- **The review agent count changed.** `workflow-reviewer` now carries two briefs and
  `workflow-process` is gone; `update` deletes the unedited agent file, and the
  `.claude/agents/` copy with it.
- **`validate` may report new errors.** Three field values it never checked are now
  checked, and each is a real bug when wrong:
  - a `Covers` ID the effort's spec does not define;
  - a `Status` that is not `active`, `paused` or `blocked` on a task in `tasks/`,
    including `done` (that task belongs in `done/`, with no `Status`);
  - a task-level `Priority`, which nothing ranked by.

  The first stays silent for an effort with no spec, or one whose checks carry no
  IDs; the `Status` and `Priority` errors are warnings inside `done/`. An unknown
  spec `Priority` is a warning, since it only ranks as `normal`. Run `validate` after
  `update` and fix what it names.
- Nothing else needs doing. `standards.md` and `technical-debt.md` are yours, and
  `update` leaves them alone.

### Changes

- **One review agent, two briefs.** `flow-verify` ran three axes across two agents.
  The process axis was a mechanical checklist — evidence recorded, documents still
  true, decisions logged, no leftovers, scope respected — so it moved into the brief
  that already reads the task file, and `workflow-process.md` is gone. Two
  invocations of `workflow-reviewer` remain, so neither review sees the other's
  conclusions. Effort mode runs one brief: each task was reviewed for quality when
  it landed.
- **`Covers` is checked.** `validate` reports a `Covers` ID the spec does not define.
  The coverage gate in `flow-break` was prose only, so a typo or a stale ID passed in
  silence. The gate still runs the other direction, which the CLI cannot see.
- **A closed effort can be reopened.** Nothing set a spec back from `done`, so a task
  added later left the spec settled while the task was open, and the next
  `flow-close` overwrote the retrospective. Adding a task to a closed effort now sets
  the spec back to `in progress` (CONVENTIONS §6), and the close appends a
  `## Reopened <date>` section instead of rewriting.
- **Three silent gaps closed.** `Status: banana` made a started task look ready
  again — the exact failure 2.5.1 fixed for a missing `Status` — because `next`
  treated an unknown value as "not started". A task-level `Priority` was accepted and
  never read. A typo in a spec's `Priority` silently demoted the effort to `normal`.
  `validate` now names all three.
- **The fix loop is bounded.** CONVENTIONS §8 said to revert a failed fix and try
  again, with no limit. Two failed attempts now mean the cause is still unknown: stop
  and make finding it a `spike`.
- **The second of a kind buys a check.** Recurring bugs on the fast path or in
  `maintenance` never reached the retrospective that turns patterns into checks.
  Fixing the same class of bug twice now adds the check in that same change.
- **Who starts a skill is written down.** `flow-close`, `flow-architect` and
  `flow-break` amend change records other sessions read; they start when the user
  asks, or after one line saying why.
- **Decision entries have a threshold.** The five-field entry was required for
  anything affecting scope, interfaces, compatibility, risk or maintenance, which is
  most choices. It now takes all three of: hard to reverse, surprising to a later
  reader, and a real alternative lost.
- **CONVENTIONS §2 lists what `init` installs.** `phase-boundaries.md` and
  `bin/workflow-core.py` were missing from the tree, and `skills_lint.py` now
  compares the tree against the templates, so the next drift fails the suite.
- **Worktrees are documented.** Six places told you to run parallel tasks in separate
  worktrees and none said how. `merge-strategy.md` now has the commands to add,
  remove and prune one, why `.workflow/` needs no copying, and the claim that git
  enforces for free: two worktrees cannot hold one branch.
- **CONVENTIONS §2 is split.** The task-file grammar, 24 lines that only
  `flow-break` and `flow-implement` act on, moved to §2.1. The skills that read §2
  for paths — `flow-verify`, `flow-start`, the planning skills — no longer load it.
- **`spike-tasks.md` says each thing once.** Its example task stays, because the lint
  validates it against `validate`; the prose around it no longer restates the
  definition three times.
- `flow-break` amend splits the blocked task's two outcomes into separate steps.


## 2.5.1

### Upgrade

From the toolkit checkout, in each project: `~/tools/workflow/bin/workflow update`,
then commit. Teams sharing a remote should set `Landing: pr` in `standards.md`.
When you next draft a follow-up for an older hotfix entry, write `Hotfix:` into its
`Read first` so the grep below finds it.

### Changes

- **`next` sees task branches.** Under `local-merge` and `pr` a started task's
  file lives on its branch until it lands, so from the main branch a paused or
  blocked task looked ready: a fresh session would try to start it, find the
  branch and conclude someone else had claimed it, and `flow-break` amend
  couldn't see `## Blocked`. `next` now reads `<effort>/<NN>-<slug>` branches,
  local and remote, and lists those tasks as paused, needing replanning, in
  progress or finished-not-landed, with the branch name. Tasks with a `Status` in
  the working tree count as started too (2.5.0 offered an `active` task as
  ready). JSON output gains an `in_progress` list; the `(Status: blocked, needs
  replanning)` pseudo-blocker is gone from `blockers`.
- **Resuming from a branch is written down:** `flow-start` and `flow-implement`
  check out the task's branch to resume; a blocked task's file is committed on
  its branch, `flow-break` amend reads it there and carries its `Base commit` and
  `## Progress` to the main branch; a task whose deliverable changed gets its old
  branch renamed to `attempt/<effort>-<NN>`.
- **`local-merge` is for one person, `pr` for teams.** `local-merge` pushes
  nothing, so teammates never saw its claims. `merge-strategy.md` and the
  `standards.md` template now say so.
- **Hotfix follow-ups are greppable:** the hotfix decision entry is headed
  `## <date> - Hotfix: <title>` and the follow-up task cites that heading, so
  `grep -rl 'Hotfix:' .workflow/tasks/` lists every open one.
- **`next` output:** started tasks come first, paused ones at the top; a blocked
  task is named instead of shown as a pseudo-blocker; `Goal: (not specified)` is
  no longer printed.
- `init` mentions that `flow-start` can fill `standards.md` from the repository.
- `flow-map` and `flow-architect` are written in the same plain voice as the other
  skills.

## 2.5.0

Lighter: fewer files, fewer commands, fewer stops, no Bash 4. Plus the gaps a
review against Trellis and mattpocock/skills turned up.

### Upgrade

From the toolkit checkout, in each project:

```sh
~/tools/workflow/bin/workflow update
git add .workflow .agents AGENTS.md .gitattributes && git commit    # plus .claude CLAUDE.md with the Claude adapter
```

- **Runtime:** Bash 3.2 or newer (stock macOS now works without Homebrew), git
  and python3. `validate` and `next`, and therefore the pre-commit hook, run on
  python3.
- **Efforts:** effort definitions are gone. For each `.workflow/efforts/<slug>.md`,
  copy its `Priority:` into the header of `.workflow/specs/<slug>.md` (rename the
  spec to the effort's slug if it differs), then `git rm -r .workflow/efforts`.
  Goal, scope and success criteria already live in the spec.
- **Hotfixes:** each open hotfix entry should have a `Task type: bugfix` follow-up
  task whose `Read first` names it; draft the missing ones. Entries already marked
  `resolved` stay as history.
- **technical-debt.md** is yours, so `update` leaves it alone. When convenient,
  move to the flat format in the new template: drop the status sections and IDs,
  delete resolved items, and turn accepted ones into decision entries.
- **standards.md** is yours too. The template no longer has "Where things go"
  or the tracker sentence; delete them from yours if you like.
- `update` deletes the old CLI files in `.workflow/bin/` and `.workflow/thinking.md`
  when you haven't edited them.

### Changes

- **Six commands removed:** `tasks`, `deps`, `decisions`, `effort`, `debt` and
  `hotfix-review`, with the shell completions. Agents read the Markdown directly:
  the end of `decisions.md` plus `grep`, `technical-debt.md`, and `next` for tasks.
  The CLI is `init`, `update`, `uninstall`, `doctor`, `hook`, `validate`, `next`.
  `validate --fix` is gone because CRLF files now parse like LF and are no longer
  reported; `next --interactive` is gone too. Removed commands and options say so
  and exit 2.
- **`validate` prints its report on stdout,** like other linters, so it pipes into
  `grep` or `less`; `--format json` keeps stdout pure JSON. Usage errors and side
  warnings stay on stderr. Scripts that read the 2.4 report from stderr need to
  switch.
- **No Bash 4.** `bin/workflow` runs on Bash 3.2; `validate` and `next` moved to
  `bin/workflow-core.py` (stdlib only). The CLI went from eleven Bash files (about
  4,700 lines) to two files (about 2,700 lines).
- **Effort merged into spec.** The spec (`specs/<effort>.md`) carries `Status` and
  `Priority` and is an effort's only state machine. Two parallel lifecycles moved
  by the same skills at the same moments became one.
- **`flow-close` only for efforts with a spec.** A lone bugfix or `maintenance`
  task no longer triggers a demo and a retrospective.
- **Plans get committed.** Planning skills commit what they wrote before any task
  branch is cut. Before, task files could ride into the first task's commit, and
  archiving an untracked task file with `git mv` failed.
- **Other people's changes stay out of your commits.** A task records the paths
  already dirty when it started and stages its own paths by name; `git add -A` is
  gone from the review rules.
- **Refactor tasks** have a Check that passes before and after, instead of being
  told to fail first.
- **Small tasks have a landing rule:** `small/<slug>` under `local-merge` and `pr`.
- **Precedence is written down:** the user's instruction, then `standards.md` and
  the repository's own conventions (commit style from `git log`), then
  CONVENTIONS, then STYLE. STYLE no longer bans `chore:` in repos that use it.
- **Hotfixes are tracked by their follow-up task,** not by a command and a field
  rewrite. `decisions.md` is now strictly append-only apart from `Superseded by`.
- **Technical debt is a flat list.** An entry is deleted by the task that fixes
  it, or by a decline recorded as a decision.
- **One plan review.** When spec and breakdown happen in one session, the user
  approves both at once instead of twice.
- **Union merge** for `decisions.md` and `glossary.md` (`.gitattributes`), so
  branches that each add an entry don't conflict.
- **Brownfield start:** `flow-start` fills `standards.md` placeholders from the
  repository and asks once.
- **Retrospectives prefer checks to rules:** a mechanical pattern becomes a lint
  rule, test or CI step; only a judgement call becomes a line in `standards.md`.
- **Wide refactors** are planned expand → migrate in batches → contract.
- **A failed fix is reverted,** not built on: back to the root cause.
- **Smaller always-loaded text:** the AGENTS.md block is a short set of pointers
  and invariants; `flow-implement` reads only the CONVENTIONS sections it uses;
  `quick` is gone (trivial work is a small task); `thinking.md` was folded into
  `flow-grill`; `phase-boundaries.md` and `STYLE.md` were cut down to rules.

## 2.4.0

### Upgrade

From the toolkit checkout, in each project:

```sh
~/tools/workflow/bin/workflow update
git add .workflow .agents AGENTS.md && git commit    # plus .claude CLAUDE.md with the Claude adapter
```

`standards.md` is yours, so `update` doesn't touch it. Add a `Landing:` line
(see the new "Branches and landing" section in the template). Without one,
tasks land as `local-merge`: a branch per task, fast-forwarded into the main
branch locally. Projects that commit straight to the main branch should write
`Landing: direct`.

### Changes

- **A wrong plan gets fixed in the plan.** `flow-implement` used to stop with
  "report it" and nothing after. Now the task gets `Status: blocked` and a
  `## Blocked` section, the spec is fixed (through `flow-grill` when a decision
  is open), and `flow-break` has an amend mode that goes through every remaining
  task of the effort. `workflow next` no longer offers a `Status: blocked` task;
  it reports it under its own blocker.
- **`flow-close`, the ninth skill.** Tasks were each checked against their own
  baseline, and nothing checked that they added up to the spec. `flow-close`
  runs the spec's checks against the finished effort, reviews it with
  `flow-verify` in its new effort mode, demos it to the user, revisits the
  effort's `Revisit when` conditions, writes the retrospective, and settles
  statuses. Spec checks get IDs (`W1`, `W2`); tasks list the ones they make pass
  in `Covers`, and `flow-break` checks every ID is covered or left to the close.
- **Every status has an owner.** Spec, effort, map and task statuses are in one
  table (CONVENTIONS §6) that says which skill moves each one. Before, nothing
  moved a spec out of `proposed` or an effort out of `planning`, and nothing
  wrote `paused` or `blocked`.
- **Paused tasks carry a handoff.** `## Progress` in the task file says what is
  done, the next step, open review findings, and where uncommitted work is, so a
  fresh session can resume without the old conversation.
- **Building always goes through a task file.** `flow-spec` no longer suggests
  skipping `flow-break` for one-session work, which left `flow-implement` and
  `flow-verify` without a task or Base commit. A one-task breakdown skips the
  review round.
- **Bugs have a procedure** (CONVENTIONS §8): reproduce, failing check, root
  cause written down, fix, check sibling callers. Unknown causes get an
  investigation spike first. A hotfix now also leaves a `bugfix` task for the
  proper fix.
- **Checks must fail first.** `flow-implement` runs the task's Check before
  building and records `Check before` and `Check after` in `## Progress`.
- **Review rules in one place** (CONVENTIONS §7). Reviewers mark findings
  `blocking` or `nonblocking`; only the user waives a blocking one. Fixes larger
  than the finding go back to the reviewer as a delta. The security pass runs on
  every path, small tasks and hotfixes included, instead of only at `standard`.
  "Capture what the task taught" moved before the review so the process reviewer
  sees those document edits.
- **Landing modes.** The default branch model (branch per task) combined with
  "don't push unless told to" left finished tasks on branches nobody merged, so
  their dependents never became ready. `Landing: direct | local-merge | pr`
  decides, `flow-implement` lands as its last step, a task branch is the claim
  on a task, `pr` allows stacking with `Base branch`, and reviews after a rebase
  compare against the merge base.
- **One task at a time,** instead of one task per session, which
  `phase-boundaries.md` contradicted. What matters is not interleaving tasks.
- **Small-task tripwires.** Classification is provisional; changing a public
  interface or persisted data, adding a dependency, reaching a third module, or a
  third decision upgrades the task on the spot.
- **What gets written down gets read.** Reversed decisions get a
  `Superseded by` pointer; `flow-start` surfaces unresolved hotfixes and fix-now
  debt; `flow-break` looks for debt in the area it touches; the retrospective
  records plan versus actual and turns repeated review findings into
  `standards.md` rules; `flow-implement` reports the decisions it made on the
  user's behalf.
- **One routing table.** `flow-start` had its own copy of CONVENTIONS §5 and the
  two had started to differ.

## 2.3.0

### Upgrade

From the toolkit checkout, in each project:

```sh
~/tools/workflow/bin/workflow update          # --claude to add the Claude Code adapter
git add .workflow/bin && git commit
```

Optional: move tasks into their effort directory, one `git mv` per task, e.g.
`git mv .workflow/tasks/03-cache.md .workflow/tasks/api-v2/03-cache.md`. Tasks
left directly under `tasks/` keep working.

### Changes

- **The CLI is committed with the project.** `init` and `update` copy `bin/`
  into `.workflow/bin/`, and the skills call `.workflow/bin/workflow`. Before
  this, the skills called `workflow` from PATH, which only existed on the
  machine that ran `init`. An edited CLI file is kept on `update` unless
  `--force`, like an edited skill.
- **Claude Code adapter.** `--claude` installs the skills into
  `.claude/skills/`, the review agents into `.claude/agents/` (with Claude Code's
  capitalised tool names), and a `CLAUDE.md` block that imports `AGENTS.md`. On
  by default when the project already has `CLAUDE.md` or `.claude/`.
- **Tasks live in `tasks/<effort>/`.** Numbers were already per effort, but all
  efforts shared one directory, so `01-setup.md` in two efforts collided.
  `validate` now errors when a task's directory and `Effort` disagree, and
  `effort rename` moves the directory.
- **Every command finds tasks the same way.** `tasks` and `next` read only the
  top level of `tasks/` while `deps`, `effort` and `validate` read
  subdirectories, so a nested task was counted by one and invisible to another.
  All of them use `wf_task_files` in `workflow-lib.bash` now.
- **`doctor` runs `validate`** instead of a second, 250-line copy of the task
  and decision checks that disagreed with it (doctor rejected tasks without
  `Base commit`, which CONVENTIONS calls optional, and rejected lowercase
  `none`, which every other command accepts). Validate errors count as doctor
  problems; validate warnings are shown but don't fail it. `validate` took over
  the one check only doctor had: heading number vs filename number. Doctor's
  draft/started count now goes by a real `Base commit` or `Started`, not by the
  absence of the `<commit-sha>` placeholder.
- **Tasks are named `<effort>/<NN>` everywhere,** with at least two digits.
  `deps` printed `demo/1`, `next` printed `[1] [demo]`, `tasks` printed
  `1 [demo]`. This also changes the `dependency` strings in
  `next --format json` (`core/7` is now `core/07`); task `number` fields stay
  numeric. `tasks` no longer prints `Status: N/A` for tasks that were never
  interrupted.
- **`workflow hook install`** writes a pre-commit hook that runs `validate` and
  blocks on errors only. It won't overwrite a hook it didn't write.
- **`effort create` works for an effort that tasks already name.** It refused
  with "already exists" as soon as any task named the effort, which is the
  order flow-break uses and the fix `validate` suggests.
- **Rules have one home.** The small-task and hotfix criteria were written out
  in the README, CONVENTIONS §4 and flow-start, and the README copy had already
  lost the rollback criterion. They live in CONVENTIONS §4 now, together with
  the hotfix decision entry fields; the others point there.
- **Fixes found by running on macOS for the first time.** `workflow update` always
  failed there with "could not prepare the AGENTS.md workflow block": BSD awk
  rejects a multi-line `-v` value, so the block now goes through the
  environment. `workflow debt add` and `debt list --format json` failed with an
  awk syntax error from an unparenthesised `?:` inside `printf`.
- CI on Ubuntu and macOS (macOS with the system awk, so BSD awk is covered).
  `ENHANCEMENTS.md` became this file.

## 2.2.0

Published in one commit together with 2.1.0.

- Eight CLI commands: `tasks`, `deps`, `decisions`, `effort`, `debt`,
  `hotfix-review`, `validate`, `next`, with JSON output where it makes sense,
  Bash and Zsh completion, and a test suite.
- Effort definitions (`efforts/<slug>.md`), technical-debt tracking, merge
  strategy and spike-task guides.
- `flow-start`, the eighth skill.

## 2.1.0

- `thinking.md` (first-principles decomposition) and `phase-boundaries.md`
  (continue, clear, compact, switch session, or delegate).

## 2.0.0

- Project-local install: skills and rules are copied into the project and
  committed with it.
- `STYLE.md`, `flow-implement`, and the two review agents.
- Seven skills.

## Before 2.0

- The first six skills: grill, spec, break, verify, architect, map.
