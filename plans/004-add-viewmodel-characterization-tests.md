# Plan 004: Add characterization tests for `MainWindowViewModel`

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat c97f60f..HEAD -- src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: M
- **Risk**: LOW
- **Depends on**: plans/002-fix-relational-next-revision.md
- **Category**: tests
- **Planned at**: commit `c97f60f`, 2026-12-01

## Why this matters

`MainWindowViewModel.cs` is 1,081 lines long and the highest-churn file in recent commits, yet `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs` currently has only 2 `[Fact]` tests (compared to 60 domain tests and 41 data tests). Adding characterization tests over the core authoring, lifecycle, held-rail, and visit-trail flows creates a safety net before Plan 005's ViewModel fixes and before any future work on draft `specs/007-contextual-authoring.md`.

## Current state

- `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs` — owns integer/relation/constellation room navigation, held-object rail, visit trail, claim/profile/direct-relation/constellation draft/accept/withdraw/revise commands, and status messages.
- `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs` — existing 2-test suite showing how to construct an isolated temporary SQLite database, `ResearchService`, `LedgerInspector`, and `MainWindowViewModel` without touching any owner ledger.

Contract constraints (`AGENTS.md`):
- Use fictional fixtures and temporary disposable SQLite databases only. Never open, copy, or inspect any owner ledger.
- Test-only plan: do NOT modify production source code in `src/` during this plan.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Desktop tests | `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` | all pass |
| Complete local check | `./scripts/check.sh` | exit 0 |

## Scope

**In scope** (the only files you should modify):
- `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`

**Out of scope** (do NOT touch):
- `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs` (production fixes belong in Plan 005)
- `specs/007-contextual-authoring.md`

## Git workflow

- Do NOT commit, push, deploy, or publish.

## Steps

### Step 1: Read `MainWindowViewModelTests.cs` and add characterization tests for core workflows

Read `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs` to match its disposable DB setup helper, then add `[Fact]` tests covering:
1. **Claim draft → accept → stage boundary**: create a manual claim draft on an integer (e.g., `prime` on `7` or a valid `decimal-friedman` expression), verify `StatusMessage`, accept it, and assert the accepted claim appears in the dossier while remaining unstaged until explicitly staged.
2. **Profile draft → accept → revise workflow**: create a profile draft on an integer, accept it, trigger `PrepareProfileRevisionCommand`, save the superseding draft, and verify both revisions exist with the accepted version unchanged until accepted.
3. **Direct relation draft → accept → revise → withdraw → revise**: exercise `MainWindowViewModel`'s direct-relation create, accept, prepare-revision, withdraw, and second prepare-revision (relying on Plan 002), asserting status messages and active-object state.
4. **Constellation draft → accept → withdraw**: create a constellation with 3+ members, verify non-pairwise rendering/members, accept or withdraw draft, and verify history retention.
5. **Held-object rail & visit trail non-mutation**: open integer A → open direct relation → hold integer A → navigate back/forward through the visit trail, asserting dossier/ledger counts are unchanged.
6. **Error recovery via `GuardAsync`**: invoke invalid search input (e.g., `"not-an-integer"`) and verify `StatusMessage` reports the error cleanly without throwing an unhandled exception.

**Verify**: `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` → all existing + 6 new tests pass.

## Test plan

All 6 new `[Fact]` tests live in `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs` and run under `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` and `./scripts/check.sh`.

## Done criteria

- [ ] `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` exits 0 with at least 8 passing tests (2 existing + 6 new)
- [ ] `./scripts/check.sh` exits 0 with 0 warnings
- [ ] Zero files under `src/` are modified (`git status`)
- [ ] `plans/README.md` status row for `004` updated to `DONE`

## STOP conditions

Stop and report back if:
- Any characterization test uncovers a crash in current behavior other than the known bugs scheduled for Plan 005 (`ProfileSupersedesRevisionId` across integer navigation, `MoveTrailAsync` error index, `WithdrawActiveDirectRelationAsync` invalid `SearchText`). Do NOT write tests asserting those known-broken behaviors as desired; Plan 005 will add regression tests for those exact fixes.

## Maintenance notes

- These tests directly de-risk Plan 005 and any future decomposition of `MainWindowViewModel` (such as `specs/007-contextual-authoring.md`).
