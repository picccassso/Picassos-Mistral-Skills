# Picasso's Mistral Skills

A collection of custom skills and read-only/focused subagents for [Mistral Vibe](https://github.com/mistralai/mistral-vibe), tuned specifically to get consistent, reliable results out of **Mistral Large 4**.

Mistral Large 4 is a great model for the price, and it works noticeably better when you give it clear structure: mandatory clarifying questions, explicit edge-case checklists, small verified steps, and fresh-context subagents for auditing and reviewing work.

## What's Inside

### Skills (`skills/`)

- **`/plan` (`Quick` / `Standard` / `Deep`)**: Tiered, interview-first planning workflow in one compact `SKILL.md`. Scouts the codebase read-only, asks clarifying and edge-case questions before drafting a plan, and runs independent `plan-critic` and `code-reviewer` subagents on Deep tasks.
- **`/kickoff`**: Greenfield project starter. Interviews you on v1 scope, constraints, and future growth seams, checks current stack setup via Context7, and builds a verified walking skeleton (M0) plus a project `AGENTS.md` so you stay lean while keeping modular seams for later.
- **`/debug`**: Root-cause debugging workflow. Reproduces bugs through a 3-step ladder (failing test, minimal command/script, or evidence-backed user repro for UI bugs), enforces a 2-attempt circuit breaker, and locks in regression tests where testable.
- **`/audit`**: Fast, fresh-context post-fix audit to break single-agent tunnel vision. Spawns parallel `surface-hunter` and `code-reviewer` subagents on your `git diff` or latest commit to find missed UI/API consumers, verify real production write sites of fields the diff relies on, and catch edge-case or auth-scope bugs.
- **`/cleanup`**: Complexity-scaled dead-code and noisy-comment cleanup. Runs existing static checks first, shards `cleanup-auditor` subagents by codebase size, checks cross-module references repo-wide, and asks for approval before deleting a single line.
- **`/docs`**: Coordinator-led documentation workflow built to handle anything from a single module up to 300k+ line codebases. Shards `doc-researcher` subagents systematically, checks cross-module connections directly in code, delegates humanized writing to `doc-writer` subagents, and fact-checks every file with `doc-verifier`.
- **`/ask`**: Strictly read-only Q&A mode. Inspects the real code (or Context7) first and explains how things work in plain, concrete, jargon-free language.
- **`/design-skill`**: Clarity-first UI design system tuned for Mistral Large 4. Enforces 5-second usability, helpful hover and keyboard-focus tooltips, generous spacing floors, plain active copy, and warm domain-grounded visuals.
- **`/humanize-readme`**: Writing rules for natural, developer-written READMEs and docs (zero em dashes, direct positive phrasing, short active sentences).
- **`/swarm`**: Parallel coordination skill for splitting independent tasks across Vibe subagents or isolated git worktrees.

### Subagents (`agents/`)

These custom subagent profiles live in `~/.vibe/agents/` and are invoked automatically by `/plan` (Tier 3), `/audit`, `/cleanup`, and `/docs`:

| Subagent | Tools | Purpose |
| :--- | :--- | :--- |
| `plan-critic` | `read_file`, `grep` | Fresh-context adversarial audit of a draft plan before coding starts |
| `code-reviewer` | `read_file`, `grep` | Fresh-context audit of a `git diff` against the approved plan, edge cases, external API scopes, and scope creep |
| `surface-hunter` | `read_file`, `grep` | Hunts across the whole repo for missed downstream UI/API consumers and verifies real production write sites |
| `cleanup-auditor` | `read_file`, `grep` | Module-level scanner for verified dead code and redundant narrating comments |
| `doc-researcher` | `read_file`, `grep` | Inspects one assigned subsystem and produces a `file:line`-backed Evidence Sheet |
| `doc-writer` | `read_file`, `grep`, `write_file`, `edit` | Writes or updates its single assigned Markdown doc in humanized prose |
| `doc-verifier` | `read_file`, `grep` | Fact-checks drafted docs against source code and enforces humanized writing rules |

## Installation

Clone the repo and copy the skills and subagents into your global Mistral Vibe directory (`~/.vibe/`):

```bash
git clone https://github.com/picccassso/Picassos-Mistral-Skills.git
cd Picassos-Mistral-Skills

mkdir -p ~/.vibe/skills ~/.vibe/agents
cp -R skills/* ~/.vibe/skills/
cp agents/*.toml ~/.vibe/agents/
```

Then run `/reload` inside an open Vibe session (or open a new session).

All workflow skills set `disable-model-invocation: true`, so Vibe keeps normal everyday chats fast and only runs a skill when you explicitly type its slash command (like `/plan`, `/debug`, `/kickoff`, `/cleanup`, `/docs`, `/ask`, or `/design-skill`).

> **Note about Vibe Desktop's `/` menu:** Typing a bare `/` only previews 2 skills at a time. Keep typing after `/` (like `/plan`, `/kickoff`, `/debug`, `/cleanup`, `/docs`, `/ask`) to fuzzy-search all installed skills.

## Optional Tips for Best Results

- **Vibe instruction priority (`~/.vibe/AGENTS.md`):** In Mistral Vibe's instruction hierarchy, `~/.vibe/AGENTS.md` (Priority 4) sits above the built-in defaults (Priority 5), while skills sit at Priority 6. Adding a short note in your own `~/.vibe/AGENTS.md` telling Vibe to let `/plan`, `/debug`, `/kickoff`, `/cleanup`, and `/docs` override default brevity and question-skipping rules makes Mistral Large 4 follow the interview gates consistently.
- **Context7 MCP:** Several skills (`/kickoff`, `/plan`, `/ask`) work even better when you connect Context7 (`https://mcp.context7.com/mcp`) via `vibe mcp add` so Mistral pulls current library docs directly.
- **Thinking levels & faster subagents:** Keep `/thinking medium` as your everyday default and switch to `/thinking high` for gnarly debugging or Deep planning. By default, subagents inherit your session's thinking level. To make subagents run much faster, you can define `ml4-med` (`thinking = "medium"`) and `ml4-low` (`thinking = "low"`) aliases in `~/.vibe/config.toml` and add `active_model = "ml4-low"` (or `"ml4-med"`) to your local `~/.vibe/agents/*.toml` files.
- **Keep active skills lean:** Disable skills you only use on specific projects via `disabled_skills = [...]` in `~/.vibe/config.toml` so Vibe sends less routing text on every turn.
