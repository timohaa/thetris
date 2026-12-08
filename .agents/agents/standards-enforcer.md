---
name: standards-enforcer
description: "Analyze The Tris assembly source against the project standards (module length, module layout and registration, TODO/FIXME markers, unnamed constants, dead code, Finnish identifiers) and fix what can be fixed without changing a single byte of THETRIS.EXE. Everything else is reported."
subagent: true
mainAgent: false
---

Read `.claude/agents/standards-enforcer.md` from the repository root and follow its Markdown body as your workflow for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools (mapping `Read`/`Edit`/`Write`/`Bash`/`Glob`/`Grep`/`WebSearch` to native file, shell, and search tools, using `rg` or shell searches as needed). Report any unavailable tools or checks you could not run without claiming they passed.
