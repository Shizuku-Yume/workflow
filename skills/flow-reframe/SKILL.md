---
name: flow-reframe
description: >-
  Name an unclear technical problem with expert terms and rewrite the task around
  the most likely problem shape. Use explicitly when the problem has competing
  interpretations or cannot be named clearly.
disable-model-invocation: true
---

# Flow: Reframe

Use explicitly when `flow-sharpen` finds that the problem itself is unnamed or has competing technical interpretations. Do not use this as a general planning step or as a substitute for `flow-grill`.

## 1. Inspect the real problem

Start with the user's own words, the relevant source and direct callers, tests, configuration, runtime evidence, and history. Do not begin from a summary that has already hidden the evidence. State the observable behavior or constraint the terms must explain.

## 2. Disambiguate the problem shape

When more than one problem fits, list two or three candidates. For each, give one term that names it and the observation that would distinguish it from the others. Choose the likeliest candidate only after inspecting the evidence, and say why. If one shape clearly fits, state the reason and skip the false alternatives.

## 3. Teach design-changing terms

Give a ranked set of terms that would change what gets built. For each term, state its meaning in one plain sentence, the part of the user's description it names, and what it lets the agent ask for. Prefer a compact set of five to eight terms; stop when new terms would only add vocabulary. Link a real project, paper, or system when its usage has been checked, and omit any citation that cannot be verified.

## 4. Borrow carefully from neighboring fields

Use up to three neighboring fields only when they solved the same shape of problem under a useful different name. For each, state what carries over, where the analogy breaks, and which terms return. Do not force an analogy when the evidence does not support one.

## 5. Rewrite and hand off

Name the concerns the original description omitted, then rewrite it as a concrete working brief using the new terms, observable behavior, boundaries, and proof. If called from `flow-sharpen`, continue with the route it selects; when called directly, present the rewritten brief and the next applicable workflow skill. Reframing clarifies the task—it does not implement it.
