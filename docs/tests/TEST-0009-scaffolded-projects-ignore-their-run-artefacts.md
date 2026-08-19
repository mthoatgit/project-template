# TEST-0009 — A scaffolded project ignores everything the loop writes into `logs/`

**Epic:** none
**Mode:** structural
**Source:** [[038-scaffolded-projects-commit-their-own-run-logs]]
**REQ:** none — the skeleton's ignore rules predate this repository's REQ numbering
**Task:** BUG-0009-ignore-the-logs-directory

## Assertion

A project scaffolded from `skeleton/` MUST ignore every file the orchestrator
writes into `logs/`, whatever it is called — the two transcripts, the run record,
and anything a later change puts beside them. `git check-ignore` MUST answer yes
for a `.log` file, for a `.json` file, and for a `.md` file under that directory.

The rule MUST be the directory rather than a set of file names, so a new artefact
type does not need a new rule. The existing `*.log` line MAY stay, since a stray
log outside `logs/` is still noise, but it MUST NOT be the only thing covering
that directory.

## Verified by

Run against `skeleton/` in this repository. One-shot at the task's acceptance and
whenever the ignore rules change — there is no suite here to carry it.

```sh
set -e
tmp=$(mktemp -d)
cp -r skeleton "$tmp/demo"
cd "$tmp/demo"
git init -q
mkdir -p logs

for name in orchestrator-2026-01-01-00-00.log record-2026-01-01T00-00-00-000.json last-run.md; do
  git check-ignore -q "logs/$name" \
    || { echo "NOT IGNORED: logs/$name"; exit 1; }
done

# The rule is the directory, not a list of names.
grep -qE '^logs/$' .gitignore || { echo "no logs/ directory rule"; exit 1; }

git add -A
git status --porcelain | grep -q '^A.*logs/' \
  && { echo "a logs/ file was staged"; exit 1; }
echo OK
```

## Notes

The third filename is deliberate. `last-run.md` no longer exists — the
orchestrator removed it when it began writing a machine-readable record — and it
is asserted anyway, because the point of the rule is that it holds for artefacts
nobody has thought of yet. A test that only listed the two names in use today
would have to be edited the next time this happens, which is exactly what did not
happen the last time.

The final check is the one that matches the symptom rather than the rule:
`git add -A` is what the loop's own commit step runs, and staging is where the
defect actually bit.
