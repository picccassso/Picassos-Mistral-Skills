---
name: debug
description: >-
  Root-cause debugging workflow. Load when the user invokes /debug for a bug,
  crash, failing test, regression, or unexpected UI/runtime behavior.
  Reproduces via a 3-rung ladder, challenges assumptions against real code and
  evidence, traces upstream to origin, prevents shotgun-patching, and verifies
  the fix.
user-invocable: true
disable-model-invocation: true
---

# Root-Cause Debugging Mode (`/debug`)

## Hard Rules
1. **No speculative edits:** Do not edit production code until you can state `trigger -> file:line -> why it fails -> why fix removes root cause`.
2. **Fight confirmation bias:**
   - **Treat user labels/hypotheses as leads, not facts:** Verify whether the reported error/label actually matches the code and screenshot — push back if they contradict.
   - **Read full guards & wrappers:** Never conclude a branch fires from one grep match; read the entire function (including negative/exclusion lists) and enclosing middleware/wrappers.
   - **Reconcile every observed symptom:** Every detail in screenshots/logs (paused vs. skipped, status dots, exact characters) must fit your causal chain.
3. **Trace upstream & protect guards:**
   - Check how the bad state entered the system (ingestion, scanner, write path), not just where playback/reading fails.
   - Before removing or narrowing any error matcher/guard, confirm what legitimate failures depend on it.
4. **Speed & circuit breaker:** Batch parallel `read_file`/`grep` calls. Never mask symptoms with empty `catch` / `except: pass`. If a fix fails or shifts the error, **STOP** — undo speculative edits, state what failed/disproved, and either spawn a fresh `explore` subagent or ask the user directly.

## Workflow
1. **Trace (Read-Only):** Inspect error/logs, screenshots, recent `git diff` (if regression), full enclosing functions/middleware, and upstream producers in parallel.
2. **Reproduce (Pick Highest Honest Rung):**
   - **Rung 1 — Failing automated test** *(logic/API/state/testable UI)*: Write & run the smallest test failing for the exact reported reason first.
   - **Rung 2 — Minimal command/script** *(CLI/build/DB/race)*: Run a targeted command or `/tmp` reproducer.
   - **Rung 3 — Evidence & User Repro** *(visual/UI/browser-only/intermittent)*: Never fake a mocked test or guess. List **2–3 ranked hypotheses** (`file:line`) and ask the user via `ask_user_question` for the exact missing signal (screenshot, console/network log, steps, or temporary debug logging) before editing.
3. **Fix & Lock In:**
   - Apply the minimal root-cause fix (at the true origin and/or boundary; check sibling call sites).
   - Remove temporary debug logs/scripts and add a regression test whenever testable.
   - Run the repro + relevant tests/lint/typecheck and report root cause (`file:line`), fix, and exact before/after results (or manual UI check if Rung 3).
