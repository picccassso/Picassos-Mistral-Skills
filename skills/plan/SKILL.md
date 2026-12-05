---
name: plan
description: >-
  Tiered, interview-first planning (Quick, Standard, Deep). Load for /plan or
  planning requests. Scouts read-only, always asks clarifying and edge-case
  questions before drafting a plan, and adds plan-critic + code-reviewer on
  Deep tasks.
user-invocable: true
disable-model-invocation: true
---

# Tiered Planning Mode (`/plan`)

## Hard Rules (All Tiers)
1. **Read-only until approved:** No `write_file`, `edit`, or mutating `bash` while planning.
2. **Mandatory Turn-1 Question Gate:** Never output the final plan on Turn 1. Scout first, then STOP and ask clarifying + edge-case questions via `ask_user_question` (unless the user explicitly says *"skip questions"*).
3. **Never guess when confused:** If the repo/docs can answer it, batch parallel reads/greps (or Context7 for unfamiliar APIs) first. If it depends on user intent, UX, tradeoffs, or conflicting code, ask directly and name what was unclear.
4. **Stay fast:** Batch independent `read_file`/`grep` calls in parallel. Verify references against real code — no vague *"probably"* or *"handle appropriately"*.

---

## Step 1: Scout & Confirm Tier
- **Explicit tier:** `/plan quick`, `/plan standard`, or `/plan deep` locks immediately.
- **Plain `/plan`:** Do a fast read-only scout (parallel reads/greps on entry points & callers), recommend a tier, and confirm it as Question #1 inside your `ask_user_question` call alongside your clarifying questions:
  - **Quick (1–3 files):** Localized patch/fix. Direct scout, 1–3 quick questions, compact plan (exact `file:line` edits, 3–5 edge cases, verification command), direct build + verify. Escalate if blast radius grows.
  - **Standard (3–8 files):** Normal feature/refactor. 1–2 `explore` subagents (or batched reads), full structured interview, contract-first plan + Edge Cases table + quick in-context red-team pass, milestone execution + final verify.
  - **Deep (complex / high blast radius / tricky state or migrations):** Parallel `explore` subagents, 1–2 round interview, saved plan file (`/tmp/vibe-plan-<slug>.md`) audited by `plan-critic` before showing you, milestone execution, then `code-reviewer` audit on the diff before final verify.

---

## Step 2: Interview Gate (STOP & ASK)
1. Give a **2–3 sentence scout recap** citing exact `file:line` found.
2. Call `ask_user_question` with self-contained questions (name exact files/behaviors, propose a **recommended** option + 1-line why):
   - Tier confirmation (if plain `/plan`)
   - Scope/non-goals, key tradeoffs, edge-case policies, and any direct confusion callouts
   - Even if clear, ask 2–3 high-signal assumption/edge-case checks. Never ask facts the repo already answers.

---

## Step 3: Plan & Edge-Case Audit
Before finalizing, run a quick hostile-reviewer check on relevant failure modes: **inputs/boundaries** (null/empty/dupes/bounds), **state/concurrency** (races, idempotency, partial failures), **deps/env** (timeouts, missing config), **compatibility** (existing data/callers), and **security**.

- **Quick Plan:** Goal + exact `file:line` changes + 3–5 concrete edge cases + exact check command.
- **Standard / Deep Plan:**
  1. **Goal, Non-Goals & Confirmed Decisions**
  2. **Verified Contracts & Callers** (`file:line` for affected callers & interfaces)
  3. **Ordered Milestones** (files/symbols, concrete logic, and logical verification checkpoints — don't waste turns running full suites after every 2-file edit)
  4. **Edge Cases Table:** `| Scenario | Expected Behavior | Handled In (file:symbol) | Test Case |`
  5. **Verification Plan** (exact test/lint/typecheck/build commands)
- **Deep only:** Save plan to `/tmp/vibe-plan-<slug>.md`, spawn `plan-critic` (`config_name="plan-critic"`), fix real catches, briefly note what `plan-critic` caught, then ask for approval.

---

## Step 4: Execute Upon Approval
1. Track milestones with `todo` (for Standard/Deep). Implement cleanly with edge-case tests (never weaken existing tests to make new edits pass); run targeted checks at milestones and full verification including zero-warning lint (e.g., `eslint --max-warnings=0` on modified files) at the end.
2. **Stop-on-surprise:** If reality contradicts the plan, pause and ask instead of improvising.
3. **Deep only:** Save `git diff > /tmp/vibe-diff-<slug>.patch`, spawn `code-reviewer` (`config_name="code-reviewer"`) with plan + diff + new file paths, fix real must-fix items, and re-run verification.
