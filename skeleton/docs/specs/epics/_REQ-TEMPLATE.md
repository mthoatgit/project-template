---
status: template                          # active; later possibly superseded
epic: E<N>-<slug>
source: <NNN-slug>                        # backlog item
architecture_impact: pending (see Stage 3) # or: none (no ADR), or: ADR-<NNNN> (<reminder>)
---

# REQ-<NNNN> — <one-line title>

> **Template.** Canonical structure for per-REQ files in
> `docs/specs/epics/E<N>-<slug>/`. To create a new REQ file:
>
> 1. Copy this file into the Epic folder as `REQ-<NNNN>-<slug>.md`
>    (NNNN = next free four-digit global counter across all REQ files
>    in `docs/specs/epics/*/`; slug = topical keyword from the REQ)
> 2. Fill in the frontmatter, the requirement text and `## Acceptance`
> 3. Set `status: active`, remove the comments in the frontmatter and this
>    banner
> 4. Add an index entry in the Epic overview file's
>    `## Functional Requirements` section pointing at this file
> 5. Commit
>
> Only what an automated test can check becomes a requirement. What a person
> has to judge goes into the Goal of the Epic.

<Full requirement text — one or more paragraphs in RFC 2119 normative
style (MUST / SHOULD / MAY). Preserve load-bearing raw language from
the source backlog item verbatim where it tips the meaning.>

## Acceptance

<Numbered list. Each entry is one single statement that can be checked on
its own: observable behavior from the user's point of view, product framing
OK, tech stack NOT. Tasks refer to an entry as `REQ-<NNNN>.1`, so numbers
are never changed or reused.>

1. <Statement 1>
2. <Statement 2>

<!-- Optional -->

## Rationale

<Why this REQ exists / what constraint or discussion produced it.
Optional. Remove if empty.>

## Related

<Other REQs, backlog items, or artefacts that constrain or are
constrained by this one. Optional. Remove if empty.>

- [[REQ-NNNN]] — <reason>
- [[NNN-other-item]] — <reason>

<!--
Supersession — if this REQ is later superseded by another:
- Change `status` from `active` to `superseded`
- Add `superseded_by: REQ-<NNNN>` to the frontmatter
- Do NOT edit the requirement text or the Acceptance — those are the historical record.
-->
