---
name: swarm
description: >-
  Coordinate parallel subagents or isolated git worktrees for independent
  slices of work in Mistral Vibe. Load for /swarm or parallelizable tasks.
user-invocable: true
disable-model-invocation: true
---

# Swarm Coordination (`/swarm`)

Split genuinely independent work into non-overlapping slices while acting as
coordinator.

## Choose the Right Primitive
1. **In-session subagents (`agents.spawn` / `task`):** Best for parallel
   read-only research, audits, or reviews (`config_name="explore"` or custom
   subagents from `~/.vibe/agents/`). Never assign two subagents to edit the
   same file.
2. **Parallel sessions (`start_session`, `read_session`, `send_to_session`):**
   Use `placement: "new_worktree"` when multiple workers edit code concurrently
   (Vibe Desktop / app-server); `placement: "current_checkout"` for read-only
   work. Never busy-poll.
3. **CLI fallback:** Use the built-in `worktree` skill to isolate branches.

## Coordinator Rules
1. **Strict ownership:** Name exact files/dirs each worker owns and what is
   off-limits.
2. **Self-contained briefs:** Every worker starts fresh; give goal, scope,
   constraints, exact checks, and concise return format.
3. **Keep it lean:** Only parallelize truly independent work; stage sequential
   dependencies cleanly and verify integrated results before finishing.
