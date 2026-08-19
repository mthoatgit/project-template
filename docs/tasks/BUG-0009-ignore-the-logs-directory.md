# BUG-0009 — A scaffolded project commits the run artefacts the loop writes into it

**Epic:** none
**Source:** [[038-scaffolded-projects-commit-their-own-run-logs]]
**Class:** A
**Related Task(s):** none — the skeleton's ignore rules predate this repository's task numbering
**Pinned regression test:** TEST-0009
**Fix commit:** see `git log --follow skeleton/.gitignore`

## Symptom

`skeleton/.gitignore` ignores `*.log` and nothing else under `logs/`, so every
other per-run artefact the orchestrator writes there is untracked — and
`git_commit_task` stages with `git add -A`. A scaffolded project therefore
commits the loop's own run artefacts into the first work item's commit and every
one after it. An untracked file under `logs/` additionally makes
`working_tree_dirty` non-empty, which is what the resume check refuses to reset
against.

## Fix approach

Ignore the directory rather than a file type: add `logs/` above the existing
`*.log`, with a comment naming why the unit is the directory. Mirrors the
correction the orchestrator repository already made for itself on 2026-08-17.

---

Full reproduction, root cause and the reasoning behind the regression test's
choice of filenames live in
[[038-scaffolded-projects-commit-their-own-run-logs]].
