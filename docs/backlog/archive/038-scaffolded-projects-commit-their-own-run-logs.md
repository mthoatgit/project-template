---
type: bug
status: done
created: 2026-08-19
updated: 2026-08-19
stage: 4
stage_attempt: 1
---

# A scaffolded project commits the run artefacts the loop writes into it

**Lifecycle:** bug — see `workflow-lifecycle-bug`

## Artefacts

- **Stage 1 (Reproduction):** reproduced in four commands without a run; Class A.
- **Stage 2 (Root cause):** the rule names a file type where the directory is the unit; nothing asserts what a scaffolded project ignores.
- **Stage 3 (Regression test):**
  - [TEST-0009](../../tests/TEST-0009-scaffolded-projects-ignore-their-run-artefacts.md) - a scaffolded project ignores everything the loop writes into `logs/`; RED before the fix.
- **Stage 4 (Fix):**
  - [BUG-0009](../../tasks/BUG-0009-ignore-the-logs-directory.md) - the fix artefact.
  - `skeleton/.gitignore` - `logs/` ignored as a directory.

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

## Stage 3 — Regression test

### Discussion

#### 2026-08-19

**Three filenames, and the third one no longer exists.** The assertion checks a
`.log`, a `.json` and a `last-run.md` under `logs/`. That last file was removed
from the orchestrator when it began writing a machine-readable record, and it is
asserted anyway: the rule has to hold for artefacts nobody has thought of yet,
and a test listing only the two names in use today would need editing the next
time this happens — which is exactly what did not happen the last time.

**Two levels of assertion, deliberately.** One checks the rule (`logs/` is a
directory rule, not a list of names), the other checks the symptom (`git add -A`
stages nothing under `logs/`). The second is what actually bit, because staging
is where the defect turned into commits; the first is what stops the fix being a
patch that names today's files.

**Verified RED.** Against the unfixed skeleton, `.log` is ignored and both the
`.json` and the `.md` are not, and there is no `logs/` rule at all.

### Outcome

[TEST-0009](../../tests/TEST-0009-scaffolded-projects-ignore-their-run-artefacts.md)
in `docs/tests/`, structural, with a shell assertion that scaffolds a throwaway
copy of `skeleton/` and asks `git check-ignore` directly.

RED confirmed by running it: `logs/record-….json` and `logs/last-run.md` are both
reported not ignored, and `.gitignore` carries no `logs/` rule.

**Approved:** 2026-08-19

## Stage 4 — Fix

### Discussion

#### 2026-08-19

One line, and the comment above it is the part that has to survive. `logs/` goes
in above the existing `*.log`, which stays — a stray log outside the directory is
still noise. What the comment records is why the unit is the directory: the loop
writes several kinds of artefact there, `git_commit_task` stages with
`git add -A`, and a rule about file names lets every new artefact type into the
history. Without that sentence the next reader sees two overlapping rules and
deletes the one that looks redundant.

The wording deliberately mirrors the orchestrator repository's own `.gitignore`,
which received this correction on 2026-08-17 and carries the same reasoning.
Two copies of a rule that must not drift is worth one sentence of duplication;
the alternative was the situation this bug is about.

**Executed by hand.** The class is A, and the regression test is a shell
assertion rather than a suite entry, because this repository has no test runner —
its verification has always been structural specs run at acceptance.

### Outcome

[BUG-0009](../tasks/BUG-0009-ignore-the-logs-directory.md) in `docs/tasks/`, and
the fix in `skeleton/.gitignore`: `logs/` added above `*.log` with a comment
naming why.

TEST-0009 verified GREEN against the fixed skeleton — all three filenames ignored,
the directory rule present, and `git add -A` stages nothing under `logs/`.

**Approved:** 2026-08-19
