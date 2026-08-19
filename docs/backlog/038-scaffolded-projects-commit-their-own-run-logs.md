---
type: bug
status: in-progress
created: 2026-08-19
updated: 2026-08-19
stage: 2
stage_attempt: 1
---

# A scaffolded project commits the run artefacts the loop writes into it

**Lifecycle:** bug — see `workflow-lifecycle-bug`

## Artefacts

- **Stage 1 (Reproduction):** reproduced in four commands without a run; Class A.
- **Stage 2 (Root cause):** the rule names a file type where the directory is the unit; nothing asserts what a scaffolded project ignores.
- **Stage 3 (Regression test):** pending
- **Stage 4 (Fix):** pending

## Symptom

`skeleton/.gitignore` ignores `*.log`, so the two transcripts the orchestrator
writes per run stay out of history. Nothing in it covers the `logs/` directory
itself, so any other artefact the loop puts there is tracked — and
`git_ops.git_commit_task` stages with `git add -A`.

The consequence in a freshly scaffolded project: the loop's own run artefacts
are committed into the first work item's commit, and into every commit after it.
Each task commit then carries a growing file describing the run that produced it.

Observed 2026-08-19 while scaffolding a throwaway project from the current
skeleton to verify the orchestrator's new run record. The record is written to
`logs/record-<run_id>.json` and matches no ignore rule.

This is not new with the record. The orchestrator repository hit the same thing
and fixed it for itself on 2026-08-17 (`chore: ignore logs/ as a directory, not
just its *.log files`), and its `.gitignore` now carries a comment saying so. The
skeleton never received the same correction, so every project scaffolded since
carries the defect.

A second consequence is quieter and worse. An untracked file under `logs/` makes
`git_ops.working_tree_dirty` non-empty, and the resume check refuses to reset a
commit when the tree is dirty — a guard added deliberately (item 009) so a reset
cannot destroy uncommitted work. After the fix that made the loop write a record,
the loop's own output can therefore block the loop's own recovery path, and the
message a reader gets names a file they never touched.

## Stage 1 — Reproduction

### Discussion

#### 2026-08-19

The recipe needs no orchestrator run, because the defect is in the ignore rules
rather than in anything the loop decides. Copy `skeleton/`, initialise a
repository, create the directory the loop creates, and ask git what it sees:

```sh
cp -r skeleton /tmp/demo && cd /tmp/demo
git init -q && git add -A && git commit -qm scaffold
mkdir -p logs && echo '[]' > logs/record-2026-01-01T00-00-00-000.json
git status --porcelain
```

```
?? logs/
```

Untracked, therefore staged by the next `git add -A`, therefore committed. The
transcripts alongside it are correctly ignored, which is what makes the gap easy
to miss: `logs/` looks handled because most of what lands in it is.

**Class A.** A structural assertion over `skeleton/.gitignore` catches it —
`git check-ignore` answers the question directly and needs neither a run nor a
model.

### Outcome

**Reproducible in four commands, without an orchestrator run.** A project
scaffolded from `skeleton/` reports `?? logs/` for any file under `logs/` whose
name does not end in `.log`, and `git add -A` therefore commits it.

Environment: any; the defect is in `skeleton/.gitignore` and depends on nothing
else.

Expected: everything the loop writes into `logs/` stays out of history, as the
two transcripts already do. Actual: only `*.log` stays out.

**Class A** — a structural assertion over the shipped ignore rules catches it.

**Approved:** 2026-08-19

## Stage 2 — Root cause

### Discussion

#### 2026-08-19

**The rule describes a file type where the directory is the unit.** `*.log` was
written when the loop produced exactly two artefacts per run and both were logs.
It is a rule about names, and it happened to cover the whole of `logs/` for as
long as everything in there was named `*.log`. The moment anything else landed
there — `last-run.md` first, `record-<run_id>.json` now — the rule kept matching
what it always matched and stopped covering what it was meant to cover.

Nothing broke; the rule simply never said what it meant. `logs/` is a per-run
artefact directory, and its contents are process residue whatever they are
called. What belongs in the ignore file is the directory.

**Why it reached every project.** The skeleton is copied at scaffold time and
never syncs afterwards, so a correction made in one project does not travel. The
orchestrator repository hit this exact case on 2026-08-17 and fixed its own
`.gitignore` — with a comment naming item 016 and the future machine-readable run
files — and that fix stayed there. The skeleton is the one copy that had to
change for the others to inherit it, and it is the one that did not.

**Why the test net missed it.** `docs/tests/` holds eight structural specs about
what the skeleton contains, and every one of them asserts the presence or absence
of files and content — no orchestrator artefacts retained, no bundled
instructions, the scaffolded project is legible. None asserts anything about what
a scaffolded project *ignores*. The ignore file is shipped content like any other
and was never treated as such.

### Outcome

**Why the behaviour emerges.** `skeleton/.gitignore` states `*.log`, a rule about
file names, where the unit that needs ignoring is the `logs/` directory. It
covered that directory only for as long as everything inside it was named
`*.log`, which stopped being true when the loop began writing other per-run
artefacts there.

**Why the test net missed it.** The skeleton's structural specs assert what a
scaffolded project *contains* and never what it *ignores*, so the shipped ignore
rules were outside every existing assertion.

**Approved:** 2026-08-19
