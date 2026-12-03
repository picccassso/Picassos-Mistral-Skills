---
name: docs
description: >-
  Coordinator-led, verified, humanized documentation for single modules or
  300k+ line repos. Load for /docs or codebase/README documentation. Main agent
  coordinates only: shards doc-researcher waves, verifies cross-module links,
  delegates writing to doc-writer, and audits with doc-verifier.
user-invocable: true
disable-model-invocation: true
---

# Coordinator-Led Verified Documentation (`/docs`)

## Hard Rules
1. **Main agent coordinates only:** Interview, map shards, verify cross-module seams, and track progress. Delegate all Markdown writing/revisions to `doc-writer` subagents (1 file per writer) so main context stays clean.
2. **Zero assumptions:** Every path, symbol, config, command, and cross-module flow must come from verified code. Label anything unconfirmable `UNVERIFIED` or ask.
3. **Strict humanized prose (`doc-writer` + `doc-verifier`):** Zero em dashes (`—`), no negative-first contrast framing ("There is no...", "Unlike...", "Rather than..."), short 2 to 3 sentence paragraphs or bullet lists, plain active voice, matching regional spelling.

## Workflow
1. **Scope Interview (Read-Only):** Check top-level layout and ask via `ask_user_question` (skip what's already answered): scope (single module vs. subsystems vs. full repo), audience (dev architecture vs. user README), output path(s), and depth.
2. **Systematic Sharding & Approval:**
   - Measure file counts per directory first. **Never assign 1 researcher to an entire repo or giant app folder.**
   - **Shard budget:** ~10 to 30 source files (~3k to 15k LOC) of one cohesive domain slice per `doc-researcher`. Subdivide large apps by domain (e.g., `player`, `scanner`, `sync`, `storage`, `api`).
   - Show the Shard Manifest table (`| Shard | Paths | Est. Files | Target Doc |`) and get quick approval before spawning large runs. Track shards with `todo`.
3. **Parallel `doc-researcher` Waves:** Spawn read-only `doc-researcher` subagents (`config_name="doc-researcher"`) in waves of 3 to 5 (1 shard each) returning `file:line` Evidence Sheets with **Inbound** and **Outbound Connections**.
4. **Cross-Module Check:** Line up every shard's Outbound Connections against neighbors' Inbound Connections. Directly verify any mismatch or unclear boundary (`read_file`/`grep`) and build a concise **Verified Connection Map**.
5. **Parallel `doc-writer` Waves:** Spawn `doc-writer` (`config_name="doc-writer"`, 1 target file each) with its Evidence Sheet, relevant Connection Map entries, audience, and cross-links. For multi-file suites, finish with one `doc-writer` for the index/overview.
6. **Parallel `doc-verifier` Audit:** Spawn read-only `doc-verifier` (`config_name="doc-verifier"`, 1 to 3 docs each) to fact-check paths/claims/connections and check humanized rules. Send any `REVISE` fixes back to `doc-writer`, then report completed files and any `UNVERIFIED` items.
