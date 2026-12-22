---
name: agents-md-enforcer
description: "Audits and tightens AGENTS.md and the files it links or imports \u2014 keeps it <= 5 KB (excluding any turnwarden block), checks entrypoint layout (no CLAUDE.md, GEMINI.md is @AGENTS.md, no .cursorrules/.cursor/rules/*.mdc) and cross-tool agent/skill parity, and removes derivable or stale facts. Prunes without inventing policy."
mode: subagent
---

# agents-md-enforcer

Read `.claude/agents/agents-md-enforcer.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore Claude-specific frontmatter fields (`model`, `tools`, `mcpServers`). Use your available OpenCode tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
