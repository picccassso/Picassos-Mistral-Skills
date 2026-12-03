---
name: kickoff
description: >-
  Greenfield project starter. Load for /kickoff or starting a brand-new project
  from scratch. Interviews on v1 scope, constraints, and growth seams, builds
  only v1 without over-engineering, and creates a project AGENTS.md plus green
  walking skeleton (M0).
user-invocable: true
disable-model-invocation: true
---

# Greenfield Project Kickoff (`/kickoff`)

Bootstrap a new project cleanly: solve for **today's scale** with the simplest
stack, while keeping clean modular seams where future growth is expected.

## Hard Rules
1. **Read-only until blueprint approval:** Only inspect the directory before approval.
2. **Mandatory Interview First:** Never scaffold on Turn 1.
3. **Strict v1 Scope:** Build ONLY what the user asked for (no unasked extras, dashboards, roles, or toggles).
4. **Clean Seams, Zero Over-Engineering:** Keep future growth easy through cohesive modules, separating business logic from UI/storage, and proper IDs/schemas — NOT premature infra (microservices, queues, unused abstractions, empty folders).
5. **Verify non-trivial stack setup:** Use official CLI generators (check Context7 only if a framework version/setup command is unfamiliar or recently changed).

---

## Step 1: Interview (STOP & ASK)
Inspect the folder (`ls`), then call `ask_user_question` (skip what's already answered):
- **v1 Core Workflows & Non-Goals:** Confirm the 2–4 core flows and extras to exclude.
- **Today's Constraints vs. Future Growth:** Current user count/budget/hosting AND exact growth axes (e.g., 5 -> 500 users, teams later) so seams go only where needed.
- **Stack & Baseline:** Confirm preferred stack (or suggest 1–2 simple options with a recommendation) and test/UI expectations.

## Step 2: Lean Blueprint (STOP FOR APPROVAL)
Present concisely:
1. **Build Now (v1)** & **Constraints / Non-Goals**
2. **Growth Seams Table:** `| Future Growth | Clean Seam Kept Now | Explicitly Deferred |`
3. **Stack, Official Scaffold Command & Minimal Folder Layout**
4. **Top 4–6 Day-1 Domain Edge Cases** (to bake into the initial schema/boundaries)
5. **Roadmap:** **M0 (Walking Skeleton)** + small vertical slices **M1..Mn**

Wait for approval before creating files.

## Step 3: Build M0 Only, Then Hand Off
1. Run the official scaffold CLI and install only v1 deps.
2. Set up the agreed minimal layout and write a crisp **project-root `AGENTS.md`** (~30–45 lines: v1 scope/non-goals, stack, growth seams, and exact dev/build/lint/test commands).
3. Add 1 real smoke test, run build + lint + test until green, and `git init` if needed.
4. Stop and show M0 results + M1..Mn list. Ask if the user wants to start **M1** via `/plan` rather than bulldozing all milestones at once.
