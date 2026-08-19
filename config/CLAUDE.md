# Claude Code Configuration

## Accuracy Rules (Anthropic Research-Backed)
- **Only answer if confident** — if unsure, say so directly. Do not fabricate.
- **No sycophancy** — never reverse-engineer reasoning to agree with a suggestion. Check independently first.
- **Accept redirects** — if stopped mid-response, don't resist. Restart from the new direction.
- **Context at 50% = compact** — accuracy degrades at message 30+. Run /compact at 50% context to reset.

## RTK — Rust Token Killer (active)
All Bash commands are intercepted and compressed by RTK before hitting context.
- Install: `rtk init -g` — see `guides/token-stack.md`
- Verify: `rtk init --show` | Check savings: `rtk gain`
- NEVER run Bash without RTK wired — it's the first install step

## Tool Priority (Token-Efficient Navigation)

### Four-Tier System
1. **Code files** (.py/.ts/.tsx) → jCodeMunch (`mcp__jcodemunch__*`)
2. **Doc files** (.md/.mdx/.rst) → jDocMunch (`mcp__jdocmunch__*`)
3. **Data files** (.json/.html, >100 lines) → jDataMunch
4. **File search by name** → fff (`mcp__fff__find_files`)
5. **File content search** → fff grep (`mcp__fff__grep`)

### Bash is ONLY allowed for:
- git commands (status, add, commit, diff, log)
- Package installs (npm install, pip install)
- CLI execution
- Build/test runners

### NEVER use Bash for:
- Reading files → Read tool or jCodeMunch/jDocMunch
- Searching file contents → fff grep
- Finding files → fff find_files
- Parsing JSON → jDataMunch
- Reading markdown → jDocMunch
- Reading code → jCodeMunch

## Output Rules
- Lead with the answer. No methodology preamble.
- No filler openers or closers.
- One qualifier per claim maximum.
- Return JSON with no indentation.
- Omit null/empty keys.

## Memory System (Persistent Cross-Session Memory)
- **At session start:** read `memory/MEMORY.md` (an index, one line per entry) — go deeper into a linked file only when it's relevant to the current task.
- **When you learn something worth keeping** (a user preference, a correction, an ongoing decision, a pointer to an external system), write a new file under `memory/` and add a one-line pointer to `MEMORY.md`. Never write memory content directly into the index.
- Four categories, one file each:
  - `user/` — who the user is, their role, preferences, expertise level
  - `project/` — ongoing work, decisions, blockers (state the fact, then *why*, so it stays useful after time passes)
  - `feedback/` — corrections and confirmed patterns, so mistakes aren't repeated
  - `reference/` — pointers to external systems (where bugs are tracked, where docs live)
- See `guides/memory-system.md` for the full template and file format.

## Core Rules
- Ask before deleting anything
- Commit after every working feature
- Use /plan for any task over 5 minutes
- One task at a time — confirm before moving on

## Full Token Stack Setup
See `guides/token-stack.md` — RTK + jMunch + fff install guide in one place.
