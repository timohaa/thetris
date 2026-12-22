---
name: docs-reality-sync
description: "Audit and synchronize The Tris documentation (README.md, DEVELOPMENT_STANDARDS.md, the module comments in inc/COMMON.INC) with the actual source tree after module splits, renames, or build changes."
mode: subagent
---

# docs-reality-sync

Read `.claude/agents/docs-reality-sync.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore Claude-specific frontmatter fields (`model`, `tools`, `mcpServers`). Use your available OpenCode tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
