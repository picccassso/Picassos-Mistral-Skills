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
   - **Eliminate weak hypotheses (symptom-first):** Only rank a hypothesis #1 if it explains **every** observed clue together (scan/write-time AND playback/UI symptoms, exact glyphs, paused vs. skipped). When the reporter says *"X works, Y is broken"*, start at broken Y and trace backward — never patch the already-working X side.
4. **Fix the bug class, not just one example:**
   - **Question the default (fail-open vs. fail-closed):** When a bug is a *missed case* in a filter, classifier, or validator, weigh false-negative vs. false-positive cost. Don't band-aid a keyword allowlist when flipping the default fixes the whole class — if changing the default shifts policy or existing tests, ask via `ask_user_question` first.
   - **Trace ALL upstream producers & protect guards:** Check **every** creation/update path of affected records (both in-app handlers AND background sync/ingestion/webhook jobs — especially any producer stamping a fixed connector/owner/system user onto `authorId`/`userId`). Test/trace the **failing condition** (missing/unreadable path, bad payload) through the upstream write path — proving a healthy input works locally does not verify failure handling. Before removing or narrowing any error matcher/guard, confirm what legitimate failures depend on it.
   - **Already-affected data, sibling paths & secondary surfaces:** If existing records/users may already have been hit by the bug, handle historical rows at the read/display layer or build a safe dry-run recovery path alongside the forward fix; check sibling inputs, sibling schema models, and secondary UI/API surfaces (timelines, banners, dashboards, notifications — spawn `surface-hunter` on data/display bugs).
   - **Never weaken existing tests:** Never alter an existing test's inputs, fixtures, mocks, or assertions just to make a new edit pass. Treat a failing existing test as a red flag that your edit broke a deliberate backward-compatibility, OAuth/API scope, or domain invariant — stop and fix the production code instead.
5. **Speed & circuit breaker:** Batch parallel `read_file`/`grep` calls. Check existing in-app debug UI/logs before proposing temporary logging. Never mask symptoms with empty `catch` / `except: pass`. If a fix fails or shifts the error, **STOP** — undo speculative edits, state what failed/disproved, and spawn a fresh `explore` subagent or ask directly.

## Workflow
1. **Trace (Read-Only):** Confirm target OS/platform, inspect logs/screenshots/existing debug UI, recent `git diff`, full enclosing functions/middleware, and upstream producers in parallel.
2. **Reproduce (Pick Highest Honest Rung):**
   - **Rung 1 — Failing automated test** *(logic/API/state/testable UI)*: Write & run the smallest test failing for the exact reported condition first.
   - **Rung 2 — Minimal command/script** *(CLI/build/DB/race)*: Run a targeted command or `/tmp` reproducer simulating the actual failing condition.
   - **Rung 3 — Evidence & User Repro** *(visual/UI/remote/intermittent)*: Never fake a mocked test or guess. List **2–3 ranked hypotheses** (`file:line`, scored against *all* symptoms) and ask the user via `ask_user_question` for missing env details or existing debug UI/log output before editing.
3. **Fix & Lock In:**
   - Apply the clean root-cause fix (at the true origin and/or boundary; check sibling call sites, related inputs, and docs/help text).
   - Self-check your diff for dead/redundant branches, **half-wired props/helpers** (e.g., a prop passed in but never called), and **over-narrow DB `where` filters** that only cover one creation mode (e.g., app-created records while silently excluding externally synced/imported records).
   - Remove temporary debug logs/scripts and add a **new** regression test using realistic production shapes whenever testable (without weakening existing tests).
   - Run the repro + relevant tests, typecheck, and **zero-warning lint** (e.g., `eslint --max-warnings=0` on modified files — treat unused-var/prop warnings as unfinished wiring) and report root cause (`file:line`), fix, and exact before/after results (or manual check if Rung 3).
