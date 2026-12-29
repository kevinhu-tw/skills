---
description: "Debug a failing GitHub Actions run from the first failing step to a verified fix"
argument-hint: "[run-url | job-url | run-id]"
subagent: false
---

Use the `ci-debug` skill: load it if your agent has a skill tool, or read its
`SKILL.md`, and follow its instructions.

The user invoked `/ci-debug` with these arguments:

$ARGUMENTS

An empty argument means the most recent failed run on the current branch. A run
or job URL means that run. Start at the first failing step, separate the root
cause from the cascade, and report the layer, the evidence, the fix, and the
verification. Do not rerun before stating a hypothesis.
