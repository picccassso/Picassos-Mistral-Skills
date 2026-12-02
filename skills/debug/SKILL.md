---
name: debug
description: >-
  Root-cause debugging workflow. Load automatically when the user reports a
  bug, crash, failing test, regression, or unexpected UI/runtime behavior, or
  invokes /debug. Reproduces via a 3-rung ladder, isolates root cause before
  editing, prevents shotgun-patching, and verifies the fix.
user-invocable: true
---

# Root-Cause Debugging Mode (`/debug`)

## Hard Rules
1. **No speculative edits:** Do not edit production code until you can state `trigger -> file:line -> why it fails -> why fix removes root cause`.
2. **Batch reads in parallel** while tracing; never mask symptoms with empty `catch` / `except: pass` or arbitrary sleeps.
3. **2-Attempt Circuit Breaker:** If a fix fails or shifts the error, STOP. Undo speculative edits, state what failed/disproved, and either spawn a fresh `explore` subagent or ask the user directly.

## Workflow
1. **Trace (Read-Only):** Inspect error/logs, recent `git diff` (if regression), and exact call path in parallel (`read_file`/`grep` or `explore` for wide flows).
2. **Reproduce (Pick Highest Honest Rung):**
   - **Rung 1 — Failing automated test** *(logic/API/state/testable UI)*: Write & run the smallest test failing for the exact reported reason first.
   - **Rung 2 — Minimal command/script** *(CLI/build/DB/race)*: Run a targeted command or `/tmp` reproducer.
   - **Rung 3 — Evidence & User Repro** *(visual/UI/browser-only/intermittent)*: Never fake a mocked test or guess. List **2–3 ranked hypotheses** (`file:line`) and ask the user via `ask_user_question` for the exact missing signal (screenshot, console/network log, steps, or temporary debug logging) before editing.
3. **Fix & Lock In:**
   - Apply the minimal root-cause fix (check sibling call sites for the same bug).
   - Remove any temporary debug logs/scripts and keep a regression test whenever testable.
   - Run the repro + relevant tests/lint/typecheck and report root cause (`file:line`), fix, and exact before/after results (or manual UI check if Rung 3).
