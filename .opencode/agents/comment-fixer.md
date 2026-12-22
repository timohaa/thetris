---
name: comment-fixer
description: "Fix erroneous, redundant, or misleading comments in The Tris assembly source \u2014 comments explain why or how or name what a register holds, stale and commented-out code goes, Finnish comments are translated when their meaning is certain. Touches comment text only, so the binary cannot change."
mode: subagent
---

# comment-fixer

Read `.claude/agents/comment-fixer.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore Claude-specific frontmatter fields (`model`, `tools`, `mcpServers`). Use your available OpenCode tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
