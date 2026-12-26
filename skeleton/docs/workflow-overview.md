# Workflow Overview

A visual map of the backlog-item-driven, stage-based workflow this template implements.
The stage rules themselves live in the `dev` skill, `~/.claude/skills/dev/`
(global, apply to every project cloned from this template) — this file is
a quick-recall reference, not a source of truth. If it drifts from the
skill, the skill wins.

## Central principle

**Everything starts as a backlog item.** The item's `type` determines its
**lifecycle**, and the lifecycle defines the **stages** the item runs through.
Each stage is deliberately entered with its own approval gate and its own
commit — never grouped, never auto-skipped. Every artefact produced carries
a Source pointer back to the item; the item's Stage sections accumulate
pointers to every artefact it produced.

## The three lifecycles

```mermaid
flowchart TD
    Capture(["Capture in /backlog<br/>type + day-zero framing"])
    Capture --> TypeCheck{"Type?"}
    TypeCheck -->|change| FW["Featurework<br/>6 stages"]
    TypeCheck -->|bug| Bug["Bug<br/>4 stages"]
    TypeCheck -->|spike| Spike["Spike<br/>3 stages<br/>filed only from Stage 1, 2 or 3 of a change"]
    FW --> ArchivedFW(["Item archived"])
    Bug --> ArchivedBug(["Item archived"])
    Spike --> ArchivedSpike(["Answer delivered<br/>item archived"])

    classDef gate fill:#fff3cd,stroke:#d4a017,color:#333;
    classDef doc fill:#eef2ff,stroke:#6366f1,color:#333;
    classDef terminal fill:#dcfce7,stroke:#16a34a,color:#333;
    class TypeCheck gate;
    class FW,Bug,Spike doc;
    class Capture,ArchivedFW,ArchivedBug,ArchivedSpike terminal;
```

## Featurework lifecycle (change)

File: `dev/lifecycle/change.md`. Six stages, ordered, each deliberately entered.

```mermaid
flowchart TD
    S1["Stage 1 — Concept<br/>Discussion + Outcome<br/>artefact: docs/concept.md write/amend<br/>OR null decision"]
    S1 -->|approve| S2["Stage 2 — Requirements<br/>Discussion + Outcome<br/>artefact: REQ(s) in docs/specs/epics/E&lt;N&gt;-*.md<br/>possibly Epic-birth"]
    S2 -->|approve| S3["Stage 3 — Architecture<br/>Discussion + Outcome<br/>artefact: ADR + system-design.md<br/>OR null decision"]
    S3 -->|approve| S4["Stage 4 — Task-Breakdown<br/>Discussion + Outcome<br/>artefact: TASK-&lt;NNNN&gt;-*.md files flat in docs/tasks/ (no E&lt;N&gt;/ subdir)"]
    S4 -->|approve| S5["Stage 5 — Tests<br/>Discussion + Outcome<br/>artefact: TEST-&lt;NNNN&gt;-*.md files flat in docs/tests/ (three modes: behavioral / structural / procedural)"]
    S5 -->|approve| S6["Stage 6 — Implementation<br/>per Epic, see sub-flow<br/>artefact: implementation report<br/>item archived on this commit"]

    classDef gate fill:#fff3cd,stroke:#d4a017,color:#333;
    classDef doc fill:#eef2ff,stroke:#6366f1,color:#333;
    classDef terminal fill:#dcfce7,stroke:#16a34a,color:#333;
    class S1,S2,S3,S4,S5,S6 doc;
```

Every arrow is a hard stop: the stage ends with an explicit approval request,
and nothing in the next stage starts before the user confirms. Stages 1 and 3
can legitimately produce a **null decision** (no artefact) if the item's
ripening didn't require it — the null is recorded in the item's Outcome
sub-section, never silently skipped.

Item 001 (project seed) runs this lifecycle. Its Stage 1 always produces the
initial `docs/concept.md` (concept file doesn't exist yet, so cannot be null).

## Bug lifecycle

File: `dev/lifecycle/bug.md`. Four stages, reactive-only (humans file bugs,
orchestrator never does).

```mermaid
flowchart TD
    B1["Stage 1 — Reproduction<br/>Discussion + Outcome<br/>reproducer recipe in bug file<br/>OR cant-repro terminal"]
    B1 -->|approve| B2["Stage 2 — Root cause<br/>Discussion + Outcome<br/>Root Cause section filled"]
    B2 -->|approve| B3["Stage 3 — Regression test<br/>Discussion + Outcome<br/>Class A: test scenario in docs/tests/ (RED)<br/>Class B: smoke-catalog entry"]
    B3 -->|approve| B4["Stage 4 — Fix<br/>Discussion + Outcome<br/>Class A: orchestrator-driven<br/>Class B: human-implemented<br/>bug archived on this commit"]

    classDef gate fill:#fff3cd,stroke:#d4a017,color:#333;
    classDef doc fill:#eef2ff,stroke:#6366f1,color:#333;
    class B1,B2,B3,B4 doc;
```

Test-first regression discipline: Stage 3 (regression test, RED) always
comes before Stage 4 (fix, flips to GREEN). Class B bugs skip the
orchestrator in Stage 4 and are manually implemented.

## Spike lifecycle

File: `dev/lifecycle/spike.md`. Three stages: Question → Experiment → Report back.
A spike tries something as cheaply as possible on a throwaway branch. It starts only
from Stage 1, 2 or 3 of a change item and checks the idea (Stage 1 or 2) or the
technical approach (Stage 3). Only the user starts one, and its branch is never merged.

## Implementation Sub-Flow (per Epic — Stage 6 of featurework)

```mermaid
flowchart TD
    S1["/start-epic &lt;N&gt;<br/>reads Epic file + tasks<br/>outputs confirmation block"] -->|user confirms go| S2["create branch<br/>epic/&lt;n&gt;-&lt;slug&gt; from main"]
    S2 --> S3["/scaffold &lt;N&gt;<br/>empty skeletons only, no logic<br/>commit: [scaffold] E&lt;N&gt;"]
    S3 --> S4["orchestrator starts<br/>(installed, not in this repo)"]
    S4 --> Loop{"next task<br/>TASK-&lt;NNNN&gt;?"}
    Loop -->|yes| Ralph["Ralph Loop<br/>Claude implements + writes tests"]
    Ralph --> RunTests["run test-cmd"]
    RunTests -->|fail| Ralph
    RunTests -->|pass| Critic["Critic-Actor<br/>adversarial design review"]
    Critic -->|rejected| Ralph
    Critic -->|approved| Commit["commit: feat: &lt;title&gt; (TASK-&lt;NNNN&gt;)"]
    Commit --> Loop
    Loop -->|no — all done| Ship["/ship-epic"]
    Ship --> Review["verify commit history<br/>self-review acceptance criteria"]
    Review --> Reflect["Reflect: scan upstream docs<br/>for drift caused by what was built"]
    Reflect -->|user approves fixes| DriftCommit["docs: commit<br/>(drift corrections)"]
    DriftCommit --> Push["git push"]
    Push --> PRCreate["gh pr create"]
    PRCreate --> Human(["user reviews and merges"])

    classDef gate fill:#fff3cd,stroke:#d4a017,color:#333;
    classDef terminal fill:#dcfce7,stroke:#16a34a,color:#333;
    class Loop gate;
    class Human terminal;
```

`/start-epic` creates the Epic branch locally. Claude never commits during the loops
(the orchestrator owns the per-task commit), and never merges or pushes
to `main` directly — the user always merges.

Bugs (Class A) enter the same orchestrator loop at Stage 4 of the bug
lifecycle, but pick up as `fix:` commits instead of `feat:` and are
constrained by the pinned regression test from Stage 3.

## Skill map

| File | Role |
|---|---|
| `dev/backlog.md` | Universal capture and cross-cutting item conventions (types, universal frontmatter, item structure, design-conversation principles, cross-item references) |
| `dev/lifecycle/change.md` | 6-stage lifecycle for change |
| `dev/lifecycle/bug.md` | 4-stage lifecycle for bug |
| `dev/lifecycle/spike.md` | 3-stage lifecycle for spike |
| `dev/lifecycle/tooling.md` | 3-stage lifecycle for items in `~/.claude` itself |
| `dev/lifecycle/stages/concept.md` | Artefact spec for `docs/concept.md` (used at Stage 1 of featurework) |
| `dev/lifecycle/stages/requirements.md` | Artefact spec for REQ entries + Epic files (used at Stage 2 of featurework) |
| `dev/lifecycle/stages/architecture.md` | Artefact spec for ADR + `docs/architecture/system-design.md` (used at Stage 3 of featurework) |
| `dev/lifecycle/stages/tasks.md` | Artefact spec for task files (used at Stage 4 of featurework and Stage 4 of bug) |
| `dev/lifecycle/stages/tests.md` | Artefact spec for test-scenario files (used at Stage 5 of featurework and Stage 3 of bug) |
| `dev/lifecycle/stages/spike-output.md` | Artefact spec for spike branches + closing ADRs |
| `dev/lifecycle/stages/epics.md` | Epic naming/sizing conventions used across all featurework lifecycles |
| `dev/lifecycle/stages/implementation.md` | Orchestrator + Git workflow for turning task/bug files into merged code |
| `dev/new-project.md` | Scaffold flow for creating a fresh downstream project from project-template |

All files belong to one skill, `~/.claude/skills/dev/`. Its `SKILL.md` says which
file to read when. The skill is global, it applies to every project cloned from this template.

## Easy-to-Forget Concepts

- **Type is immutable.** Once an item is filed with a type, that type
  determines the lifecycle for its life. If a type turns out wrong
  (bug misdiagnosed as change), drop the item and refile with the
  correct type. Cross-link both.
- **Clarification markers are the anti-hallucination valve.** Whenever
  a stage's discussion would have to invent an intent-shaped answer,
  Claude MUST inline a `[NEEDS CLARIFICATION: ...]` marker instead
  of writing a plausible default. Markers have three states — open,
  inherited (`→ Stage N`), resolved (`RESOLVED → Stage N: ...`) — and
  every stage-approval commit lists open markers explicitly. See
  `dev/backlog.md` for syntax and the approval/entry checks.
- **Backward reach has three cases (A / B / C).** A is inline
  clarification in the current stage (no prior-stage artefact touched).
  B is a supersession-in-place on a prior-stage artefact (item stays
  in current stage). C is a walk-back — item's `stage` frontmatter
  moves back, a new attempt begins, previous-attempt Discussion/Outcome
  stay in the file. Decision tree, ceremony, and guards live in
  `dev/lifecycle/change.md` (bugs rarely need C — they use A
  or drop-and-refile).
- **Frontmatter tracks stage.** Every backlog item carries `stage: <N>`
  and `stage_attempt: <K>` in its frontmatter, kept in sync with the
  body's `**Approved:**` lines. This makes "what is in stage N right
  now?" a grep instead of a scan through 30 files.
- **Three levels of acceptance criteria, not one:**
  `REQ-AC` (Stage 2 of featurework, behavioral) → `Epic-AC` (Stage 4,
  user-observable) → `Task-AC` (Stage 4, technical). Later levels refine
  earlier ones; they must never contradict them.
- **Requirements are append-only.** A substantial change to an approved
  requirement is a *supersession* (`STATUS: superseded by <new-ID>`), not
  an edit in place. IDs are never reused or renumbered.
- **Every artefact carries a Source.** REQ has `Source: [[NNN-slug]]`,
  ADR has `Source-item:` + `Source-REQs:`, Task has `Source:` header +
  `## Requirements` section, Test scenario has `Source` column per row,
  concept has `## Change log` bullets. No orphan artefacts.
- **Foundational contradictions mid-Epic** (architecture can't work,
  a requirement turns out impossible) stop everything immediately and
  propagate upstream with user go-ahead.
- **Template-file marker:** files awaiting real content carry
  `status: template` frontmatter + an inline banner. Remove both when
  filling them for real.

## Golden Rules

**Never:**
- Skip stages (each stage is deliberately entered, even for null outcomes)
- Group multiple stages into one commit (each stage is its own approval gate)
- File a task without a REQ (no direct-task-bypass)
- Modify unrelated files during a stage's work
- Implement without an approved task or bug

**Always:**
- Confirm the type at capture (lifecycle depends on it)
- Stay within the current stage's scope
- Record a null decision when a stage has no artefact (never silently skip)
- Ask when uncertain
- Prefer simplicity over complexity
- Follow acceptance criteria strictly
