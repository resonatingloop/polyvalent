# Plan 002: Compute next relational revision from `MAX(revision) + 1`

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat c97f60f..HEAD -- src/Polyvalent.Data/PolyvalentStore.Relational.cs tests/Polyvalent.Data.Tests/RelationalResearchTests.cs`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: bug
- **Planned at**: commit `c97f60f`, 2026-12-01

## Why this matters

`PrepareDirectRelationRevisionAsync` and `PrepareConstellationRevisionAsync` insert `accepted.Revision + 1`, while `002_private_relational_foundation.sql` enforces `UNIQUE (direct_relation_id, revision)` and `UNIQUE (constellation_id, revision)` across all revision statuses (including `withdrawn`). If an accepted direct relation or constellation has a revision draft prepared (revision `N+1`) and then withdrawn, the withdrawn row stays in history per `history-001` and every subsequent attempt to revise that accepted record computes `N+1` again, failing with SQLite `UNIQUE constraint failed` and permanently wedging the lineage. Using `NextRevisionAsync` (matching `CreateManualClaimDraftAsync` and `CreateProfileDraftAsync`) fixes the bug cleanly.

## Current state

- `src/Polyvalent.Data/PolyvalentStore.Relational.cs:152-159` — `PrepareDirectRelationRevisionAsync` passes `accepted.Revision + 1`.
- `src/Polyvalent.Data/PolyvalentStore.Relational.cs:327-334` — `PrepareConstellationRevisionAsync` passes `accepted.Revision + 1`.
- `src/Polyvalent.Data/PolyvalentStore.cs:122, 398` — exemplar usage of `NextRevisionAsync(connection, transaction, ...)` for claims and profiles.

Current excerpts (`src/Polyvalent.Data/PolyvalentStore.Relational.cs`):

```csharp
// lines 152-159
var revisionId = await InsertDirectRelationRevisionAsync(
    connection,
    transaction,
    accepted.LineageId,
    accepted.Revision + 1,
    acceptedRevisionId,
    input,
    cancellationToken);
```

```csharp
// lines 327-334
var revisionId = await InsertConstellationRevisionAsync(
    connection,
    transaction,
    accepted.LineageId,
    accepted.Revision + 1,
    acceptedRevisionId,
    input,
    cancellationToken);
```

Contract constraints (`CONTRACTS.md` & `SCHEMA.md`):
- Withdrawn revisions remain immutable in history (`history-001`); never delete withdrawn rows.
- Do NOT alter SQLite schema migrations (`002_private_relational_foundation.sql`).

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Data tests | `dotnet test tests/Polyvalent.Data.Tests/Polyvalent.Data.Tests.csproj -c Release` | all pass |
| Complete local check | `./scripts/check.sh` | exit 0 |

## Scope

**In scope** (the only files you should modify):
- `src/Polyvalent.Data/PolyvalentStore.Relational.cs`
- `tests/Polyvalent.Data.Tests/RelationalResearchTests.cs`

**Out of scope** (do NOT touch):
- `src/Polyvalent.Data/Migrations/*`
- `src/Polyvalent.Data/PolyvalentStore.cs` (read only to inspect `NextRevisionAsync` signature)

## Git workflow

- Do NOT commit, push, deploy, or publish.

## Steps

### Step 1: Use `NextRevisionAsync` in `PrepareDirectRelationRevisionAsync` and `PrepareConstellationRevisionAsync`

1. Inspect `NextRevisionAsync` in `src/Polyvalent.Data/PolyvalentStore.cs` to confirm its exact signature and table/column allowlist (if it takes table and key column names, verify `"direct_relation_revisions"` / `"direct_relation_id"` and `"constellation_revisions"` / `"constellation_id"` are accepted, or compute `SELECT COALESCE(MAX(revision), 0) + 1 FROM direct_relation_revisions WHERE direct_relation_id = $id` inside the same transaction).
2. Replace `accepted.Revision + 1` in `PrepareDirectRelationRevisionAsync` (`PolyvalentStore.Relational.cs:156`) with the `MAX(revision) + 1` value for `accepted.LineageId`.
3. Replace `accepted.Revision + 1` in `PrepareConstellationRevisionAsync` (`PolyvalentStore.Relational.cs:331`) with the `MAX(revision) + 1` value for `accepted.LineageId`.

**Verify**: `dotnet test tests/Polyvalent.Data.Tests/Polyvalent.Data.Tests.csproj -c Release` → all existing tests pass.

## Test plan

Add two `[Fact]` tests to `tests/Polyvalent.Data.Tests/RelationalResearchTests.cs` (modeling after existing direct-relation and constellation revision tests):
1. **Direct relation accept → revise → withdraw → revise again**: accept revision 1, call `PrepareDirectRelationRevisionAsync` (revision 2), withdraw revision 2, call `PrepareDirectRelationRevisionAsync` again on revision 1, assert it succeeds with `Revision == 3` and `SupersedesRevisionId == rev1Id`, and accept revision 3.
2. **Constellation accept → revise → withdraw → revise again**: same lifecycle for a constellation, asserting revision 3 succeeds and retains withdrawn revision 2 in history.

**Verify**: `./scripts/check.sh` → exits 0, all tests pass.

## Done criteria

- [ ] `dotnet test tests/Polyvalent.Data.Tests/Polyvalent.Data.Tests.csproj -c Release` exits 0 with both new regression tests passing
- [ ] `./scripts/check.sh` exits 0 with 0 warnings
- [ ] No files outside `Scope` are modified (`git status`)
- [ ] `plans/README.md` status row for `002` updated to `DONE`

## STOP conditions

Stop and report back if:
- `NextRevisionAsync` in `PolyvalentStore.cs` cannot be called from `PolyvalentStore.Relational.cs` without modifying `PolyvalentStore.cs` — in that case, use a local private `NextRelationalRevisionAsync` helper in `PolyvalentStore.Relational.cs` instead of expanding scope.
- Any existing relational revision test fails.

## Maintenance notes

- Every append-only revision table with `UNIQUE(lineage_id, revision)` must compute the next revision from `MAX(revision) + 1` across *all* statuses, never `accepted.Revision + 1`.
