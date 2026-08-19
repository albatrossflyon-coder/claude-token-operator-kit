# The Memory System

Persistent, cross-session memory for Claude Code — so it stops re-asking things you already told it, and stops repeating mistakes you already corrected.

Without this, every session starts from zero. With it, Claude reads a short index at session start and only pulls in the detail it actually needs for the task at hand — cheap by default, thorough when it matters.

---

## Directory Structure

```
~/.claude/projects/<project-id>/memory/
├── MEMORY.md              # the index — always loaded, keep it short
├── user-role.md
├── feedback-testing.md
├── project-migration-2026-q3.md
└── reference-bug-tracker.md
```

`MEMORY.md` is loaded into context every session. Everything else is loaded on demand — only when its topic is relevant to the current task. This is the whole reason it stays cheap even as it grows: a hundred memory files cost nothing at session start beyond their one-line index entries.

## Step 1 — Create the Directory

```bash
mkdir -p ~/.claude/projects/$(basename $(pwd))/memory
```

## Step 2 — Create the Index

`MEMORY.md` has no frontmatter — it's a plain index, one line per entry, newest or most-relevant first:

```markdown
# Memory Index

- [Prefers terse responses, no trailing summaries](feedback-terse-responses.md) — corrected 2026-08-01
- [Migration to Postgres 16 in progress](project-postgres-migration.md) — blocked on staging creds
- [Bugs tracked in Linear project INGEST](reference-linear-ingest.md)
```

Keep each line under ~150 characters. If the index itself starts running long, that's a sign to prune or consolidate — a bloated index defeats the point.

## Step 3 — Write Individual Memory Files

Each memory file gets frontmatter plus a short body:

```markdown
---
name: feedback-terse-responses
description: "User wants terse responses, no trailing summaries — corrected 2026-08-01"
metadata:
  type: feedback
---

Don't summarize what was just done at the end of a response — the user can read the diff/output directly.

**Why:** told explicitly after repeated unwanted summaries.
**How to apply:** end responses right after the last action, no wrap-up paragraph.
```

**Four categories** (put this in the `type` field):

| Type | For | Example |
|------|-----|---------|
| `user` | Who they are, role, preferences, expertise level | "Senior backend engineer, new to this repo's frontend" |
| `project` | Ongoing work, decisions, blockers | "Migration blocked on staging creds, resume once unblocked" |
| `feedback` | Corrections and confirmed patterns | "Don't mock the DB in integration tests — real incident last quarter" |
| `reference` | Pointers to external systems | "Bugs tracked in Linear project INGEST, not GitHub Issues" |

For `feedback` and `project` entries specifically, lead with the fact/rule, then a **Why:** line and a **How to apply:** line — the reasoning is what lets Claude judge edge cases later instead of blindly following a rule out of context.

## Step 4 — Keep It Current

- Update or delete entries that turn out wrong — a stale memory is worse than no memory, since it gets trusted by default.
- Don't duplicate — check if an existing file covers the topic before writing a new one.
- Don't put in memory what's already derivable from the code (architecture, file paths, conventions) — that goes stale the moment the code changes, and `git log`/reading the code is the authoritative source anyway.

---

Wired into `config/CLAUDE.md`'s **Memory System** section — that's what tells Claude to actually read/write this on its own each session, not just that the folders exist.
