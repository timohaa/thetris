---
name: comment-fixer
description: "Fix erroneous, redundant, or misleading comments in The Tris assembly source — comments explain why or how or name what a register holds, stale and commented-out code goes, Finnish comments are translated when their meaning is certain. Touches comment text only, so the binary cannot change."
subagent: true
mainAgent: false
---

Read `.claude/agents/comment-fixer.md` from the repository root and follow its Markdown body as your workflow for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools (mapping `Read`/`Edit`/`Write`/`Bash`/`Glob`/`Grep`/`WebSearch` to native file, shell, and search tools, using `rg` or shell searches as needed). Report any unavailable tools or checks you could not run without claiming they passed.
