---
name: cleanup
description: >-
  Safe, complexity-scaled dead-code and noisy-comment cleanup. Load for
  /cleanup or pruning unused code/comments. Confirms scope, runs static checks
  first, scales cleanup-auditor subagents by size, verifies cross-module refs,
  and asks approval before deleting.
user-invocable: true
disable-model-invocation: true
---

# Dead-Code & Comment Cleanup (`/cleanup`)

## Hard Rules
1. **Read-only until approved:** Never edit files before the user approves the cleanup list.
2. **Verify repo-wide:** Confirm 0 references across source, tests, configs, routes, and scripts before marking code safe.
3. **Protect what matters:** Never remove framework entry points/routes/migrations/scripts, dynamic/reflection targets, intentional growth seams in `AGENTS.md`, non-obvious *why* comments, active `TODO`/`FIXME`, license headers, or linter/type pragmas (`eslint-disable`, `@ts-expect-error`, `# noqa`, `# type: ignore`, `// ignore:`).

## Workflow
1. **Confirm Scope (if unspecified):** Check `git status --short` and file count, then ask via `ask_user_question`:
   - Scope: *Recent diff/branch [Recommended]*, *Specific folder*, or *Whole repo*
   - Target: *Both dead code + noisy comments [Recommended]*, *Dead code only*, or *Comments only*
2. **Static Checks First:** Run fast existing linters/analyzers read-only (`tsc --noEmit`, `eslint`, `ruff`, `dart analyze`, `knip`, etc.) for ground-truth unused diagnostics.
3. **Scale Read-Only Audit:**
   - **`<= 10` files / tight diff:** Audit directly with batched parallel `read_file`/`grep`.
   - **`11–40` files:** Spawn 2 parallel `cleanup-auditor` subagents (`config_name="cleanup-auditor"`): Dead Code + Noisy Comments.
   - **`40+` files / whole repo:** Shard parallel `cleanup-auditor` subagents by top-level module (~15–30 files each), then run repo-wide `grep` on every dead-code candidate so Module A never breaks Module B.
4. **Approval Gate (`STOP & ASK`):** Present concise `file:line` groups (**High-Confidence Safe**, **Needs Confirmation**, **Protected/Kept**) and ask via `ask_user_question` which to apply.
5. **Apply & Verify:** Apply approved edits cleanly (grouped by module if large), run full build/typecheck/lint/tests once at the end (or per major group on huge sweeps), immediately revert anything that breaks a check, and report `git diff --stat` + verification output.
