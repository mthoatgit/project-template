---
status: template              # remove this line when filling the file
epic: E<N>-<slug>
source: <NNN-slug>            # backlog item
depends_on: [TASK-<NNNN>]     # optional, remove the line if there are none
---

# TASK-<NNNN> — <Task Title>

> **Template.** This file defines the canonical structure for every task in this project. To create a new task:
>
> 1. Copy this file to `TASK-<NNNN>-<slug>.md` directly under `docs/tasks/` — no per-Epic subdirectory. `NNNN` is the next free four-digit global counter across `docs/tasks/TASK-*` and `docs/tasks/BUG-*` (they share one namespace); `<slug>` is a kebab-case topical keyword.
> 2. Fill in placeholders. Remove the line `status: template` and the comments in the frontmatter, keep the rest of it.
> 3. Remove this banner **and any optional sections that don't apply**.
> 4. Add a row to `docs/tasks/index.md` with `Type: task`.
> 5. Commit.
>
> Task IDs are stable — never reused, never renumbered. One task per file. All task and bug files live flat directly under `docs/tasks/`; there are no `E<N>/` or `cross/` subdirectories. Epic ownership is expressed via the field `epic`, not by the folder. The status is only in `docs/tasks/index.md`.

## Requirements

<REQ-IDs this task implements or contributes to. Required — at least one REQ.

REQ IDs are stable and never renumbered — if a REQ later gets superseded, its ID stays; this task's reference remains an honest record of what it originally implemented, and a new task is created for the superseding REQ.

Every task belongs to at least one REQ. There is no direct-task shortcut without a REQ — small changes still enter the featurework lifecycle at Stage 2 (REQ + Epic-Birth) before Stage 4 (Task-Breakdown) produces this file.>

- **<REQ-ID>** — <optional one-line reminder of what the REQ covers>
- **<REQ-ID>** — <optional one-line reminder>

<!--
Optional section — add when the task's implementation is constrained by one or more ADRs (technology choice, boundary rule, dependency stance). Remove the header entirely if no ADR constrains the task.

## Related ADRs

- **ADR-<NNNN>** — <one-line reminder of what the ADR constrains>
-->

## Goal

<One sentence: what does completing this task achieve. Required.>

## Steps

<Concrete, ordered steps to complete the task. Required.>

- <Concrete step 1>
- <Concrete step 2>
- <Concrete step 3>

## Acceptance Criteria

<What must be true after this task. Required, at least one criterion. Each
criterion names the requirement statement it comes from. Only a purely
technical criterion has no reference.

Stage 4 writes the criteria. Stage 5 adds the test cases below them, at least
one per criterion: the situation and the expected result. The test code names
a test case as `TASK-<NNNN> AC-1.1`. Numbers count within this file and are
never changed or reused.>

### AC-1: <Criterion> (REQ-<NNNN>.<N>)

- **AC-1.1** <Situation>
  Expected: <result>
- **AC-1.2** <Situation>
  Expected: <result>

### AC-2: <Criterion> (REQ-<NNNN>.<N>)

- **AC-2.1** <Situation>
  Expected: <result>
