---
name: comment-fixer
description: "Fix erroneous, redundant, or misleading comments in The Tris assembly source — comments explain why or how or name what a register holds, stale and commented-out code goes, Finnish comments are translated when their meaning is certain. Touches comment text only, so the binary cannot change."
subagent: true
mainAgent: false
---

Read `.claude/agents/comment-fixer.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
