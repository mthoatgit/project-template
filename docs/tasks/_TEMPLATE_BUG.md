---
status: template              # remove this line when filling the file
epic: E<N>-<slug>
source: <NNN-slug>            # backlog item
depends_on: [TASK-<NNNN>]     # optional, remove the line if there are none
---

# BUG-<NNNN> — <Bug Title>

> **Template.** This file defines the canonical structure for every bug file in this project. To create a new bug file:
>
> 1. Copy this file to `BUG-<NNNN>-<slug>.md` directly under `docs/tasks/` — no per-Epic subdirectory, no `cross/`. `NNNN` is the next free four-digit global counter across `docs/tasks/TASK-*` and `docs/tasks/BUG-*` (they share one namespace).
> 2. Fill in placeholders. Remove the line `status: template` and the comments in the frontmatter, keep the rest of it.
> 3. Remove this banner.
> 4. Add a row to `docs/tasks/index.md` with `Type: bug`.
>
> Only bugs that an automated test can catch get such a file. All others are fixed by hand.
>
> **Note on content vs source.** This BUG-file is the orchestrator's interface — enough context for the fix to happen. The substantive Reproduction recipe, full Root Cause analysis, and design discussion live in the source bug item (in `docs/backlog/archive/`) under its Stage 1-4 Discussion + Outcome sub-sections. Do NOT duplicate that content here. This file is intentionally thin.

## Symptom

<One paragraph — plain description of the wrong behavior. This is the browsable summary; full Reproduction recipe lives in the source bug item's Stage 1 Outcome.>

## Cause

<One or two sentences — why it happens. Short form of Stage 2 of the source bug item.>

## Fix approach

<One or two sentences — the minimal code change that fixes the cause. Short form of Stage 4 of the source bug item, enough to plan the fix without repeating the analysis.>

## Acceptance Criteria

<What must be true after the fix. Required, at least one criterion, usually one
sentence with the expected behavior from Stage 1. It names the requirement
statement that the bug violates, if there is one.

Each criterion has at least one test case below it: the situation and the
expected result. The test code names a test case as `BUG-<NNNN> AC-1.1`. Numbers count within this file and are
never changed or reused.>

### AC-1: <Criterion> (REQ-<NNNN>.<N>)

- **AC-1.1** <Situation>
  Expected: <result>
- **AC-1.2** <Situation>
  Expected: <result>
