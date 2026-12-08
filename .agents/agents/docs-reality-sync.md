---
name: docs-reality-sync
description: "Audit and synchronize The Tris documentation (README.md, DEVELOPMENT_STANDARDS.md, the module comments in inc/COMMON.INC) with the actual source tree after module splits, renames, or build changes."
subagent: true
mainAgent: false
---

Read `.claude/agents/docs-reality-sync.md` from the repository root and follow its Markdown body as your workflow for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools (mapping `Read`/`Edit`/`Write`/`Bash`/`Glob`/`Grep`/`WebSearch` to native file, shell, and search tools, using `rg` or shell searches as needed). Report any unavailable tools or checks you could not run without claiming they passed.
