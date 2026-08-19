# Build Log: claude-token-operator-kit

Open-source Claude Code OS. Reduces token consumption 50-75% for multi-step automations.
**Rule: Update this file every time a file is added, changed, or a feature ships.**

## Tech Stack

- **Languages**: YAML, Bash, PowerShell, Python
- **AI/ML**: Claude Code, MCP Protocol
- **Dev Tools**: fff-mcp, jCodeMunch/jDocMunch/jDataMunch, RTK, jragmunch, cto (claude-token-optimizer)

---

## What This Is

Full Claude Code operating system: config, guides, skills, and tools to run Claude Code efficiently. Public repo, portfolio piece, and productivity toolkit.

---

## File Map

| Folder | Purpose |
|--------|---------|
| `config/` | Claude Code configuration templates |
| `guides/` | Usage guides and documentation |
| `skills/` | Reusable skill definitions |
| `tools/` | CLI tools and utilities |
| `README.md` | Public-facing documentation |

---

## Status

- **Repo:** `github.com/albatrossflyon-coder/claude-token-operator-kit` (public)
- **Local:** `C:\Repos\claude-token-operator-kit`
- Last updated: 2026-08-19

---

## Tool Versions: Current (2026-08-19)

| Tool | Version | Location |
|------|---------|----------|
| jcodemunch-mcp | 1.108.271 | pip (user), MCP scope: user |
| jdatamunch-mcp | 1.31.7 | pip (user), MCP scope: user |
| jdocmunch-mcp | 1.135.0 | pip (user), MCP scope: user |
| jmunch-mcp | 0.2.1 | pip (user) |
| fff-mcp | 0.9.6 (nightly) | `C:\Users\albat\.local\bin\fff-mcp.exe`, MCP scope: user |
| RTK | 0.42.4 | `C:\Users\albat\.cargo\bin\rtk.exe` |

All four MCP servers (fff, jcodemunch, jdatamunch, jdocmunch) registered in `~/.claude.json` at user scope: active in all Claude Code projects after restart.

**2026-07-26:** binary was present on disk this whole time but had fallen out of the actual MCP registration in `~/.claude.json` (name mismatch confused earlier lookups too: the binary is `fff-mcp.exe`, not `fff`). Re-registered as `fff-mcp` at user scope, confirmed connected. Real source repo identified and cloned to `C:\Repos\fff`: `github.com/dmtrKovalenko/fff`: same project as the `fff.nvim` Neovim plugin, different binding of the same Rust core (`fff-search`). A newer nightly (0.9.7) may be available upstream: not checked/updated this pass.

fff has no stable release channel: only nightlies. Latest nightly (0.9.7-nightly.e0a9e08, Jun 30 2026) includes MCP server. Installed binary reports as 0.9.6.

## Pending

- [ ] Add recent skills (bash-scripting, multi-agent-patterns, etc.)
- [ ] Update README with latest token savings benchmarks
- [ ] Add RTK (Rust Token Killer) integration docs
- [ ] Update CLAUDE.md template to mention fff for file search
