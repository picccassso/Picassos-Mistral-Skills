---
name: swarm
description: >-
  Coordinate multiple agents working in parallel on independent parts of a task
  in Mistral Vibe. Load when the user invokes /swarm or when work cleanly splits
  into independent research streams, non-overlapping implementation slices, or
  parallel implement-and-verify roles.
user-invocable: true
---

# Swarm Coordination (Mistral Vibe)

Split complex work into independent, non-overlapping pieces and delegate them
to parallel Vibe subagents or isolated peer sessions while you act as the
coordinator.

## Choose the Right Parallelism Primitive

1. **In-session subagents (`agents.spawn`)** — Best for parallel read-only
   research, audits, reviews, or well-scoped subtasks within the current
   session:
   - Use `explore` (`config_name: "explore"`) for read-only codebase research,
     tracing call sites, or gathering context across separate subsystems.
   - Spawn generic subagents (without `config_name`, or using a custom
     `agent_type = "subagent"` profile from `~/.vibe/agents/`) when workers need
     full session tools.
   - Never assign two subagents to edit the same file concurrently.
2. **Parallel coding sessions (`start_session`, `list_sessions`, `read_session`, `send_to_session`)** — Best
   when available (e.g., Vibe Desktop / app-server host) for long-running or
   mutating workstreams that benefit from independent git worktrees:
   - Pass `placement: "new_worktree"` whenever a worker session will edit files
     that another session or the coordinator may also touch.
   - Pass `placement: "current_checkout"` only for read-only analysis or when
     the worker must inspect uncommitted changes in the main checkout.
   - Check progress on demand with `read_session` (never busy-poll in a loop)
     and follow up with `send_to_session`.
3. **Git worktree CLI fallback (`worktree` skill)** — If `start_session` is not
   available, load the built-in `worktree` skill to isolate parallel branches
   before running separate headless `vibe -p` workers or merging changes.

## Coordinator Rules

1. **Partition strictly by ownership:** Assign each worker explicit files,
   modules, or questions—and state what it must *not* touch. Two workers
   editing the same file is the main failure mode to design out up front.
2. **Write self-contained briefs:** Every subagent or spawned session starts
   fresh with no memory of your conversation. Each brief must include:
   - Exact goal and scope
   - Files/directories owned vs. off-limits
   - Non-obvious constraints, interfaces, or conventions
   - Exact definition of "done" (including tests/checks to run and what to report back)
3. **Keep the swarm lean:** Only parallelize genuinely independent slices.
   Sequential dependencies (e.g., defining a shared interface before consumers)
   should run in stages rather than all at once.
4. **Verify before integrating:** Dedicate a read-only check (or a verifier
   subagent) to review diffs, run the full test/build suite after combining
   results, and catch integration mismatches before reporting completion.
