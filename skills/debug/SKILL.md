---
name: debug
description: >-
  Root-cause debugging workflow. Load when the user invokes /debug for a bug,
  crash, failing test, regression, or unexpected UI/runtime behavior. Verifies
  runtime environment first, reproduces failing conditions via a 3-rung ladder,
  challenges assumptions and fail-open/fail-closed defaults, traces upstream to
  origin, prevents shotgun-patching, and verifies the fix.
user-invocable: true
disable-model-invocation: true
---

# Root-Cause Debugging Mode (`/debug`)

## Hard Rules
1. **Verify target environment first:** Never assume the bug runs on your local OS/runtime — confirm the reporter's OS, app surface (desktop/web/mobile), and server env from logs/screenshot chrome (or ask early) before tracing platform-branched code.
2. **No speculative edits:** Do not edit production code until you can state `trigger -> file:line -> why it fails -> why fix removes root cause`.
3. **Fight confirmation bias:**
   - **Treat user labels/hypotheses as leads, not facts:** Verify whether the reported error/label matches the code and screenshot — push back if they contradict.
   - **Read full guards & wrappers:** Never conclude a branch fires from one grep match; read the entire function (including negative/exclusion lists) and enclosing middleware/wrappers.
   - **Eliminate weak hypotheses:** Only rank a hypothesis #1 if it explains **every** observed clue together (scan/write-time AND playback/UI symptoms, exact glyphs, paused vs. skipped).
4. **Fix the bug class, not just one example:**
   - **Question the default (fail-open vs. fail-closed):** When a bug is a *missed case* in a filter, classifier, or validator, weigh false-negative vs. false-positive cost. Don't band-aid a keyword allowlist when flipping the default fixes the whole class — if changing the default shifts policy or existing tests, ask via `ask_user_question` first.
   - **Inspect real caller inputs & upstream paths:** Check what the immediate caller(s) actually pass for empty/missing cases (synthetic placeholders like `"(empty)"`, `"N/A"`, `"-"`, coerced defaults) and what sibling signals (e.g., attachments, flags, metadata) already exist at the call site. Trace/test the **failing condition** upstream too — proving a healthy input works locally does not verify failure handling.
   - **Protect existing guards:** Before removing or narrowing any error matcher/guard, confirm what legitimate failures depend on it.
5. **Speed & circuit breaker:** Batch parallel `read_file`/`grep` calls. Check existing in-app debug UI/logs before proposing temporary logging. Never mask symptoms with empty `catch` / `except: pass`. If a fix fails or shifts the error, **STOP** — undo speculative edits, state what failed/disproved, and spawn a fresh `explore` subagent or ask directly.

## Workflow
1. **Trace (Read-Only):** Confirm target OS/platform, inspect logs/screenshots/existing debug UI, recent `git diff`, full enclosing functions/middleware, immediate callers, and upstream producers in parallel.
2. **Reproduce (Pick Highest Honest Rung):**
   - **Rung 1 — Failing automated test** *(logic/API/state/testable UI)*: Write & run the smallest test failing for the exact reported condition first.
   - **Rung 2 — Minimal command/script** *(CLI/build/DB/race)*: Run a targeted command or `/tmp` reproducer simulating the actual failing condition.
   - **Rung 3 — Evidence & User Repro** *(visual/UI/remote/intermittent)*: Never fake a mocked test or guess. List **2–3 ranked hypotheses** (`file:line`, scored against *all* symptoms) and ask the user via `ask_user_question` for missing env details or existing debug UI/log output before editing.
3. **Fix & Lock In:**
   - Apply the clean root-cause fix (at the true origin and/or boundary; check sibling call sites, caller-side placeholders/signals, and user-facing docs/help text).
   - Self-check your diff for dead or redundant branches (e.g., an `if (...) return false` falling straight into `return false`).
   - Remove temporary debug logs/scripts and add a regression test whenever testable.
   - Run the repro + relevant tests/lint/typecheck and report root cause (`file:line`), fix, and exact before/after results. **If existing records/data may already have been affected**, include or offer a safe dry-run audit/recovery path.
