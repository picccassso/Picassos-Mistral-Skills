---
name: kickoff
description: >-
  Greenfield project kick-starter and co-design workflow. Load when the user
  invokes /kickoff or asks to start, scaffold, or build a brand-new project
  from scratch. Interviews the user on v1 scope, constraints, and future growth
  first, verifies current stack setup via Context7, designs clean modular seams
  without over-engineering, creates a project AGENTS.md and verified walking
  skeleton (M0), and hands off cleanly to milestone-by-milestone building.
user-invocable: true
---

# Greenfield Project Kickoff (`/kickoff`)

Co-design and bootstrap a brand-new project cleanly: build **only** what today's
constraints call for, while placing clean modular seams so future growth never
requires a rewrite.

## Non-Negotiable Rules

1. **No files or commands that mutate the directory until the blueprint is
   approved.** Only inspect the directory read-only during Phases 1–2.
2. **Mandatory Interview First — NEVER scaffold on Turn 1.**
   Always interview the user via `ask_user_question` (or numbered chat
   questions) before proposing or creating anything.
3. **Strict Scope Discipline — build ONLY what was asked for.**
   Never sneak in unrequested features (extra dashboards, dark mode toggles,
   unused roles, analytics, notifications, export formats, etc.).
4. **Clean Seams, Zero Over-Engineering:**
   - Solve for **today's scale** with the simplest concrete stack and
     implementation.
   - Design for **tomorrow's expansion** *only* via clean boundaries and solid
     data modeling (cohesive domain modules, separating business logic from UI
     and storage, avoiding hardcoded users/limits/magic constants) — **NOT**
     via premature infrastructure (microservices, queues, unused abstractions,
     multi-layer factory patterns, or empty placeholder folders).
5. **Verify current stack setup via Context7 before scaffolding.**
   Never hand-write outdated `package.json`, `pyproject.toml`, or framework
   configs from training memory — check Context7 (`resolve-library-id` ->
   `query-docs`, or `ctx7` CLI fallback) and prefer official CLI generators.

---

## Phase 1: Scope, Constraints & Growth Interview (STOP & ASK)

1. Check the working directory read-only (`ls` / check for existing files or
   git repo) so you know whether it is completely empty or partially set up.
2. **STOP and interview the user** via `ask_user_question` (skip anything the
   user already answered clearly):
   - **Core v1 Scope & Non-Goals:** Confirm the exact 2–4 core workflows v1
     must deliver, and explicitly list tempting extras to leave out.
   - **Today's Constraints vs. Expected Future Growth:** Clarify current scale
     and limits (user count, hosting/budget, auth/offline needs) AND specifically
     *how* the project may expand later (more users/teams, integrations,
     permissions, new storage) so modular seams go only where growth is real.
   - **Stack & Tooling:** Confirm the user's preferred stack, or propose 1–2
     simple, low-ceremony options tailored to their constraints with a clear
     **recommended** choice and 1-line rationale.
   - **UI & Verification Baseline:** Confirm expected UI polish level and
     testing/linting expectations.
3. If the user's answers open a new constraint or design choice, ask one short
   follow-up round rather than guessing.

---

## Phase 2: Stack Check & Lean Blueprint (STOP FOR APPROVAL)

1. Use **Context7** to verify the latest stable versions and official
   scaffolding commands for the chosen stack.
2. Present a concise, concrete blueprint with these exact sections:
   - **Build Now (v1 Scope):** Exact capabilities included — nothing extra.
   - **Constraints & Explicit Non-Goals:** Hard boundaries and features
     deliberately excluded to prevent bloat.
   - **Growth Seams (Modular Now, Built Later):** Markdown table:
     `| Expected Future Growth | Clean Seam Kept Now (Zero Bloat) | Explicitly Deferred |`
     *(Example row: `Scale from 5 to 500 employees | Separate domain rules from a clean repository module + normalized user/team IDs in SQLite | No Postgres cluster, no Redis, no microservice split yet`.)*
   - **Stack & Minimal Folder Layout:** Exact official scaffold command(s) and
     a clean, cohesive module layout (only folders needed for v1 — no empty
     speculative directories).
   - **Day-1 Domain Edge Cases:** 4–6 real domain edge cases worth getting right
     in the initial data model and boundaries (so they aren't painful to patch
     later).
   - **Milestone Roadmap:**
     - **M0 — Walking Skeleton:** Official scaffold + minimal deps + project
       `AGENTS.md` + build/lint/typecheck + 1 passing smoke test + `git init`.
     - **M1..Mn — Vertical Slices:** Small, independently runnable milestones
       building v1 piece by piece.
3. Ask the user to approve or tweak the blueprint before creating any files.

---

## Phase 3: Execute M0 (Walking Skeleton + Project `AGENTS.md`)

Once the blueprint is approved, build **only M0** first:
1. Run the verified official scaffolding command(s) and install only the
   dependencies needed for v1.
2. Set up the agreed minimal folder structure and clean module boundaries
   (no dead boilerplate or unused template clutter).
3. Create a crisp **project-root `AGENTS.md`** (~30–50 lines) locking in:
   - Project purpose, v1 scope, active constraints, and explicit non-goals
     (so future sessions stay disciplined and never over-engineer).
   - Stack, module boundaries, and the clean growth seams to preserve.
   - Exact commands for dev, build, lint, typecheck, and tests.
4. Add 1 meaningful smoke test and run **build + lint/typecheck + test** to
   prove the walking skeleton is completely green.
5. Initialize git (`git init`) if not already a git repository.

---

## Phase 4: Hand Off to Milestone-by-Milestone Co-Building

Do **NOT** automatically build M1..Mn in one giant pass.
1. Summarize what M0 created and show the exact verification results.
2. Show the short milestone list (M1..Mn) and ask if the user wants to start
   **M1** (or adjust anything first) — using `/plan` (Quick, Standard, or Deep
   as appropriate) for each milestone so every slice stays clean, verified, and
   within constraints.
