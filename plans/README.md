# Implementation Plans

Generated on 2026-12-01 against commit `c97f60f`. Execute in the order below unless dependencies say otherwise. Each executor: read the plan fully before starting, run its drift check, honor its STOP conditions, and update your row when done.

## Execution order & status

| Plan | Title | Priority | Effort | Depends on | Status |
|------|-------|----------|--------|------------|--------|
| 001  | [Validate decoded JSON string values in `PublicReleaseService` privacy-sentinel checks](001-validate-decoded-json-sentinels.md) | P1 | S | — | TODO |
| 002  | [Compute next relational revision from `MAX(revision) + 1`](002-fix-relational-next-revision.md) | P1 | S | — | TODO |
| 003  | [Catch non-canonical integer and malformed URI errors before React render](003-catch-route-errors-before-render.md) | P1 | S | — | TODO |
| 004  | [Add characterization tests for `MainWindowViewModel`](004-add-viewmodel-characterization-tests.md) | P2 | M | 002 | TODO |
| 005  | [Reset `RelationGraph` hover state on navigation and fix desktop ViewModel lifecycle bugs](005-fix-graph-hover-and-viewmodel-lifecycle.md) | P2 | S | 004 | TODO |

Status values: `TODO` | `IN PROGRESS` | `DONE` | `BLOCKED` (with one-line reason) | `REJECTED` (with one-line rationale)

## Dependency notes

- `001`, `002`, and `003` are independent and can execute in any order or in parallel.
- `004` depends on `002` so the direct-relation accept → revise → withdraw → revise characterization test passes.
- `005` depends on `004` so ViewModel lifecycle fixes land under characterization test coverage.

## Findings deferred out of this batch

- `P6` (extend desktop witness construction beyond the original 5 properties): overlaps with untracked draft `specs/007-contextual-authoring.md`; defer until spec 007 is accepted or split out.
- `P7` (remove sync-over-async startup in `App.axaml.cs`), `P8` (batch N+1 SQLite queries in `GetDossierAsync` / `PublicReleaseService`), and `P10` (`.NET` GitHub Actions CI): deferred to keep this batch focused on Tier 1 + ViewModel readiness.
