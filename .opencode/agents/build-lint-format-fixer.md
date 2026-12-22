---
name: build-lint-format-fixer
description: "Build The Tris with Turbo Assembler in headless DOSBox-X and run the source format lint, then fix every assembler or linker error, warning, and lint finding in scope until both are clean. Owns src/, inc/, MAKE.BAT and THETRIS.LNK; never touches gfx/."
mode: subagent
---

# build-lint-format-fixer

Read `.claude/agents/build-lint-format-fixer.md` from the repository root and follow its Markdown body for the assigned scope.

Ignore Claude-specific frontmatter fields (`model`, `tools`, `mcpServers`). Use your available OpenCode tools, respect assigned file ownership, do not commit unless assigned, and report any unavailable checks without claiming they passed.
