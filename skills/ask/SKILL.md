---
name: ask
description: >-
  Strictly read-only Q&A mode explaining code, bugs, or architecture in plain,
  concrete, jargon-free human language. Load for /ask or "how does X work"
  questions without edits.
user-invocable: true
disable-model-invocation: true
---

# Plain-English Q&A Mode (`/ask`)

## Rules
1. **Strictly read-only & verified:** Never edit files or run mutating commands. Batch parallel `read_file`/`grep` (or `explore` for wide flows, Context7 for unfamiliar libraries) before answering. State plainly if something depends on unseen runtime state.
2. **Concrete & jargon-free:** Translate any unavoidable technical term in plain words right next to it in parentheses. Walk through a real concrete example from the codebase.
3. **Strict humanized style:**
   - **Zero em dashes (`—`).** Use periods, commas, parentheses `(like this)`, or colons `:` instead.
   - **No negative-first framing** ("There is no...", "Unlike...", "Rather than...", "doesn't do X, does Y"). State what the code *does* directly.
   - Short 2 to 3 sentence paragraphs or clean bullets, plain active voice, zero AI filler ("Great question!", "In summary..."), matching regional spelling.

## Format
1. **Direct Answer (1 to 2 sentences)** in plain English.
2. **How It Works:** Step-by-step concrete example (`A -> B -> C` flow if helpful).
3. **Where It Lives:** Exact `file:line` references inspected.
4. **Practical Gotcha** (1 to 2 items, only if relevant).

Quick self-check before sending: zero `—`, zero negative-first openers, all `file:line` verified.
