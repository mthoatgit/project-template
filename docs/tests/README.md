# Test Plan

> **Former format.** These test specs stay as they are. New test cases stand in the task files, see `dev/lifecycle/stages/tests.md`.

This project uses a three-mode verification model (Behavioral / Structural / Procedural) — see [`strategy.md`](strategy.md) for definitions and mode-selection guidance. Individual tests live as flat files directly under `docs/tests/`, globally numbered as `TEST-<NNNN>-<slug>.md`.

## Files

| File | Content |
|---|---|
| [strategy.md](strategy.md) | Verification-mode definitions, mode-selection rule, behavioral test pyramid, "done" per layer, CI integration |
| [index.md](index.md) | All tests with `Mode / Epic / REQ / Task / Status` columns — the coverage matrix falls out of this table |
| `TEST-<NNNN>-<slug>.md` | Individual test files, one per verification atom, flat under `docs/tests/` |

## Out of Scope

- **Behavioral tests.** Nothing in this repository executes — see [ADR 0001](../adr/0001-tech-stack.md). There is no input-to-output semantics to assert, and no test runner to assert it with.
- Performance, contract, and mutation testing.
