---
name: build-lint-format-fixer
description: "Build The Tris with Turbo Assembler in headless DOSBox-X and run the source format lint, then fix every assembler or linker error, warning, and lint finding in scope until both are clean. Owns src/, inc/, MAKE.BAT and THETRIS.LNK; never touches gfx/."
subagent: true
mainAgent: false
---

Read `.claude/agents/build-lint-format-fixer.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore its YAML frontmatter (`model`, `tools`, `mcpServers`), which configures Claude Code only. Use your available Antigravity tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
