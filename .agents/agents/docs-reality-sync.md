---
name: docs-reality-sync
description: "Audit and synchronize The Tris documentation (README.md, DEVELOPMENT_STANDARDS.md, the module comments in inc/COMMON.INC) with the actual source tree after module splits, renames, or build changes."
subagent: true
mainAgent: false
---

Read `.claude/agents/docs-reality-sync.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
