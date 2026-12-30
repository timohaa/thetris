---
name: polish
description: Run the full quality pipeline on The Tris — build/lint fix, standards enforcement, comment cleanup, docs sync, AGENTS.md tightening, and a final markdown lint and rebuild that proves THETRIS.EXE is byte-identical. Scopes to changed files by default; pass `full` for a whole-repo sweep.
---

# Polish

Run the quality pipeline as a sequence of subagents plus an inline
preflight and finalize step. The project has no test suite; the
SHA-256 of `THETRIS.EXE` takes its place. Polish never changes the
binary, so the hash before the pipeline must equal the hash after it.

## Scope

Determine the scope once, before step 1, and split it in two:

- **Source files** — `src/*.ASM`, `inc/*`, `MAKE.BAT`, `THETRIS.LNK`.
- **Docs and config** — `*.md`, `tools/`, `.claude/`, `.agents/`,
  `.codex/`, `.cursor/`.

Collect them from `git status --porcelain`; if the working tree is
clean, use the files touched by the most recent commit
(`git show --name-only --format= HEAD`). Pass the relevant file list
explicitly in each agent's prompt — the agents default to
changed-files-only, so do not widen their scope.

**`/polish full`** requests an explicit **"full sweep of the entire
codebase"** from every agent and runs every step regardless of the
skip checks below.

## Preflight (inline, no agent)

```bash
tools/build.sh
```

- **Exit 0:** the last line is the **baseline hash**. Pass it to every
  agent that edits source files.
- **Exit 1:** the tree does not build or has warnings. There is no
  baseline yet; step 1 repairs the build and its final hash becomes
  the baseline.
- **Exit 2:** `dosbox-x` or `TASM_DIR` is missing. Say so at the
  start. Step 1 runs lint only, `standards-enforcer` reports without
  editing, and the summary states that the binary was not verified.

## Pipeline

Run the steps in order, waiting for each to finish. Steps 4 and 5
touch disjoint files and run no build, so launch them together in one
message.

1. **build-lint-format-fixer** (source) — makes the build and the lint
   clean, so later agents work on code that assembles.
   *Skip if no source files are in scope and the preflight exited 0.*
2. **standards-enforcer** (source) — module length, layout,
   registration and hygiene. Runs before step 3 so comments are not
   polished in a module about to be split.
   *Skip if no source files are in scope.*
3. **comment-fixer** (source) — comment cleanup on the final module
   structure.
   *Skip if no source files are in scope.*
4. **docs-reality-sync** (`README.md`, `DEVELOPMENT_STANDARDS.md`,
   module comments in `inc/COMMON.INC`). Pass it the scope plus the
   files that steps 1–3 added, removed, or split.
   *Skip if no source files or `tools/` files are in scope, no doc is
   in scope, and steps 1–3 changed nothing.*
5. **agents-md-enforcer** (`AGENTS.md`).
   *Skip if `AGENTS.md`, `DEVELOPMENT_STANDARDS.md`, `tools/` and
   `.claude/` are not in scope.*

**Hard stop:** if step 1 cannot make the build green and the toolchain
is present, stop and report — enforcing standards on code that does
not assemble is wasted work.

### Finalize (inline, no agent — one Bash call where possible)

1. **Lint:** `tools/lint.sh` must exit 0.
2. **Rebuild:** `tools/build.sh` must exit 0 and print the baseline
   hash. Skip only when the toolchain is missing.
3. **Markdown:** over every `.md` modified in scope or touched by the
   pipeline, run `npx markdownlint-cli2 --config .markdownlint.json --fix`,
   then `markdown-table-formatter`, then a final `npx markdownlint-cli2`
   verify. Report residual findings in the summary rather than
   spawning an agent for them.

If the final hash differs from the baseline, the pipeline changed the
program. Do not paper over it: find the step with
`git diff --stat` and the agents' summaries, undo that step's edit to
the offending file, rebuild, and report what happened.

## Workflow

For each step:

1. Announce the step (e.g. **"Step 2/5: standards enforcement..."**).
2. Launch the agent with `subagent_type` set to the agent name above.
3. In the prompt to each agent, include an explicit cap:
   **"Return a final summary under 300 words. Do not include detailed
   file-by-file findings — only totals and notable issues."**
   Include the scope file list (see **Scope** above) unless running
   `/polish full`.

   Add these step-specific lines:
   - **Steps 1 and 2:** "The baseline SHA-256 of THETRIS.EXE is
     `<hash>`. Every edit you make must leave `tools/build.sh`
     printing that hash." Omit it for step 1 when the preflight
     exited 1.
   - **Step 2:** "The build and the lint were just verified clean, so
     skip your own initial build."
   - **Step 3:** "Do not run the build; the pipeline rebuilds after
     you finish."
4. Summarize the result in one sentence.

After the finalize step, print a summary table:

```markdown
## Polish Complete

| Step | Agent                   | Result |
|------|-------------------------|--------|
| —    | preflight (build)       | ...    |
| 1    | build-lint-format-fixer | ...    |
| 2    | standards-enforcer      | ...    |
| 3    | comment-fixer           | ...    |
| 4    | docs-reality-sync       | ...    |
| 5    | agents-md-enforcer      | ...    |
| —    | finalize (lint + build) | ...    |

**Binary:** IDENTICAL (`<hash>`) | CHANGED | NOT VERIFIED
```

Mark skipped steps as "skipped — nothing in scope" or "not run —
toolchain missing". Below the table, list the report-only findings
from `standards-enforcer` (long procedures, dead code, Finnish
identifiers, suspected bugs); those are the user's decisions.

## Notes

- **Why this order.** Step 1 makes the code assemble. Standards
  enforcement produces the final module structure. The comment pass
  works on that structure, docs sync describes it, and finalize proves
  the binary did not move.
- **No agent in this pipeline changes program behaviour.** A fix that
  needs different bytes is reported, never applied.
- **No agent launches the game or a DOSBox-X window.** The build runs
  headless; play-testing is the user's.
- The pipeline depends on the PostToolUse and PreToolUse hooks in
  `.claude/settings.json` staying in place.
- If a step fails or surfaces errors that cannot be auto-fixed, note
  it in the summary and continue (except the step 1 hard stop).
- **Never publish.** No agent in this pipeline tags a release or runs
  the GitHub Pages workflow.
