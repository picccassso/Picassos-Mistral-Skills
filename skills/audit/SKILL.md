---
name: audit
description: >-
  Fast, fresh-context post-fix audit to catch single-agent tunnel vision. Load
  when the user invokes /audit after a fix or commit. Spawns parallel
  surface-hunter and code-reviewer subagents on the git diff to find missed
  UI/API consumers, verify real production write sites of fields the diff
  relies on, and catch edge-case or test gaps before offering to fix them.
user-invocable: true
disable-model-invocation: true
---

# Fresh-Context Post-Fix Audit (`/audit`)

Break single-agent tunnel vision after implementing a fix by running two
parallel, fresh-context read-only subagents against the real `git diff` and the
rest of the codebase.

## Hard Rules
1. **Strictly read-only until approved:** Do not edit project files during the
   audit. Present verified `file:line` findings and ask before applying fixes.
2. **Audit the right diff automatically:**
   - If the working tree has uncommitted changes (`git status --short`), capture
     `git diff` (plus any untracked file paths) to `/tmp/vibe-audit.patch`.
   - If the working tree is clean, capture the latest commit (`git show HEAD >
     /tmp/vibe-audit.patch`) unless the user specified another commit/range.

## Workflow
1. **Capture Diff (1 turn):** Run `git status --short` and write the target
   diff to `/tmp/vibe-audit.patch`. Note in 2–3 lines what the diff changes and
   any untracked files.
2. **Spawn 2 Parallel Fresh-Context Subagents (Read-Only):**
   Pass `/tmp/vibe-audit.patch` (plus any new file paths and the user's original
   bug/goal if known) to both in parallel:
   - **`surface-hunter` (`config_name="surface-hunter"`):**
     1. Trace **all** upstream write/creation sites of affected models (both in-app handlers AND background sync/ingestion/webhook jobs) and list **every** table, sibling schema model, column, event, or field affected there — then grep the **entire repo** for every other UI surface, query, banner, timeline, feed, notification, or API endpoint reading those same fields that the diff missed.
     2. For every DB column, config key, or fallback value the diff reads (e.g., `a || b || c`), grep its **actual production write sites** and flag any mismatch between what production writes and what the diff/tests assume.
   - **`code-reviewer` (`config_name="code-reviewer"`):**
     Audit the diff for logic bugs, fail-open/fail-closed gaps, half-wired props/helpers, over-narrow DB `where` filters covering only one creation mode, weakened existing tests, external API/OAuth scope regressions, and tests that mock assumptions instead of testing real production shapes.
3. **Synthesize & Ask (`STOP & ASK`):**
   Also run a zero-warning lint check (`eslint --max-warnings=0` or equivalent) on modified files if available, then present a crisp, deduplicated report citing exact `file:line` evidence:
   - **MISSED SURFACES / CONSUMERS**
   - **WRITE-SITE REALITY MISMATCHES**
   - **LOGIC, EDGE-CASE & TEST GAPS**
   Clean up `/tmp/vibe-audit.patch` when done, then call `ask_user_question`:
   - *Fix all verified findings now [Recommended]*
   - *Pick specific findings to fix*
   - *Report only (leave code untouched)*
