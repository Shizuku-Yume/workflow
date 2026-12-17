---
name: flow-sharpen
description: >-
  Deepen a substantive request without expanding its scope before routing or
  implementation. Apply automatically once to new feature, bugfix, refactor,
  performance, architecture, migration, and UI work.
---

# Flow: Sharpen

Apply once to a new substantive request before choosing a workflow path. This is an internal framing pass: keep moving into the task instead of stopping at a rewritten prompt.

## 1. Decide whether to sharpen

Sharpen feature work, bug fixes, refactors, performance work, architecture, migrations, UI changes, and requests with multiple steps or unstated success criteria. Skip direct questions, tiny obvious edits, and a task or spec that already contains a concrete brief and proof plan. Never sharpen by inventing scope, requirements, or user preferences.

## 2. Start from raw evidence

Read the material closest to the behavior: source code and direct callers, tests, configuration, runtime output or traces, version history, and the real user or service entry point. Treat a user summary as a hypothesis until the repository or a run confirms it. For a UI task, read the actual screen and the project's `Design:` sources when available.

## 3. Add professional depth

Answer these four questions in the working brief:

1. What would a top professional in this field do here that the request does not say?
2. What raw material would they inspect or measure first instead of relying on a summary?
3. Which concrete methods, tools, or experiments settle the technical uncertainty?
4. What independent observation, test, trace, user flow, or reviewer would show the result is right?

Keep only additions that change the implementation, experiment, or proof. Do not turn the brief into a checklist of generic best practices.

## 4. Separate experiments from choices

Prototype or measure any choice an experiment can settle, then recommend from what was observed. Leave goals, scope, risk tolerance, product behavior, and other preference choices to the user. Record an experiment as a `spike` when it cannot finish in the current session or needs multiple sessions (CONVENTIONS §3).

## 5. Route the sharpened brief

- If the problem itself has no stable name or two or more technical problem shapes fit, explicitly invoke `flow-reframe`; do not invoke it for a clear task.
- If user-owned requirements or trade-offs remain, continue with `flow-grill`.
- Otherwise keep the sharpened brief in working context and follow the normal sizing rules in CONVENTIONS §3.

Do not run this pass again when the current task or spec already records the same sharpened brief. If sharpening finds no material improvement, preserve the user's original wording and route normally.
