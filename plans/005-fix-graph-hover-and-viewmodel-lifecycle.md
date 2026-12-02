# Plan 005: Reset `RelationGraph` hover state on navigation and fix desktop ViewModel lifecycle bugs

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat c97f60f..HEAD -- web/src/pages/IntegerPage.tsx web/src/RelationGraph.tsx web/src/RelationGraph.test.ts src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: plans/004-add-viewmodel-characterization-tests.md
- **Category**: bug
- **Planned at**: commit `c97f60f`, 2026-12-01

## Why this matters

Two small but jarring UI state bugs affect daily use across both surfaces:
1. In the public web UI, `<RelationGraph>` keeps `hovered`/`focused` in local state without resetting when `center.value` changes, so clicking a node navigates to that integer while leaving the entire next graph dimmed until you hover and leave another node.
2. In the private desktop `MainWindowViewModel`, `OpenIntegerCoreAsync` never clears `ProfileSupersedesRevisionId` (poisoning profile creation on the next integer), `PrepareProfileRevisionAsync` says a draft was created when only form fields were populated, `MoveTrailAsync` mutates `_trailIndex` before `OpenReferenceAsync` succeeds, and `WithdrawActiveDirectRelationAsync` opens raw `SearchText` instead of `SelectedInteger`.

## Current state

- `web/src/pages/IntegerPage.tsx:110` — renders `<RelationGraph index={index} center={integer} relations={relations} />` without `key={integer.value}`.
- `web/src/RelationGraph.tsx:53-58` — holds `hovered` and `focused` in `useState`.
- `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs`:
  - `PrepareProfileRevisionAsync` (lines 411-420): sets `ProfileSupersedesRevisionId = profile.RevisionId;` and `StatusMessage = "new revision draft created. the accepted version is unchanged.";` without saving.
  - `WithdrawActiveDirectRelationAsync` (lines 578-585): calls `Hold(new ResearchObjectRef(ResearchObjectKind.Integer, SearchText, SearchText));` and `await OpenIntegerCoreAsync(SearchText, recordVisit: true);`.
  - `OpenIntegerCoreAsync` (lines 692-743): does not clear `ProfileSupersedesRevisionId`.
  - `MoveTrailAsync` (lines 800-814): assigns `_trailIndex = target;` before `await OpenReferenceAsync(_trail[_trailIndex], recordVisit: false);`.

Current excerpts (`src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs`):

```csharp
// lines 411-420
private Task PrepareProfileRevisionAsync() => GuardAsync(() =>
{
    var profile = SelectedProfile is { Status: "accepted" } accepted
        ? accepted
        : throw new InvalidOperationException("select an accepted profile before revising it.");
    LoadProfileBench(profile);
    ProfileSupersedesRevisionId = profile.RevisionId;
    StatusMessage = "new revision draft created. the accepted version is unchanged.";
    return Task.CompletedTask;
});

// lines 578-585
private Task WithdrawActiveDirectRelationAsync() => GuardAsync(async () =>
{
    var relation = RequireActiveDirectRelationDraft();
    await _research.WithdrawDirectRelationAsync(relation.RevisionId);
    Hold(new ResearchObjectRef(ResearchObjectKind.Integer, SearchText, SearchText));
    await OpenIntegerCoreAsync(SearchText, recordVisit: true);
    StatusMessage = "connection draft withdrawn. its history is still recorded.";
});

// lines 810-812
_trailIndex = target;
await OpenReferenceAsync(_trail[_trailIndex], recordVisit: false);
```

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Web tests | `npm --prefix web run typecheck && npm --prefix web test` | all pass |
| Desktop tests | `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` | all pass |
| Complete local check | `./scripts/check.sh` | exit 0 |

## Scope

**In scope** (the only files you should modify):
- `web/src/pages/IntegerPage.tsx`
- `web/src/RelationGraph.tsx`
- `web/src/RelationGraph.test.ts`
- `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs`
- `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`

**Out of scope** (do NOT touch):
- `web/public/data/*`
- `src/Polyvalent.Data/*` or `src/Polyvalent.Domain/*`

## Git workflow

- Do NOT commit, push, deploy, or publish.

## Steps

### Step 1: Reset `RelationGraph` hover/focus state on `center.value` change

1. In `web/src/pages/IntegerPage.tsx:110`, add `key={integer.value}` to `<RelationGraph key={integer.value} index={index} center={integer} relations={relations} />`.
2. In `web/src/RelationGraph.tsx`, also reset `setHovered(null); setFocused(null);` in a `useEffect(() => { setHovered(null); setFocused(null); }, [center.value]);` so any direct consumer of `<RelationGraph>` without a `key` prop is equally protected.

**Verify**: `npm --prefix web run typecheck && npm --prefix web test` → exit 0, all pass.

### Step 2: Fix the four state-lifecycle bugs in `MainWindowViewModel.cs`

In `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs`:
1. In `OpenIntegerCoreAsync`: reset `ProfileSupersedesRevisionId = null;` whenever opening an integer (so preparing a profile revision on integer A cannot poison creating a new profile on integer B).
2. In `PrepareProfileRevisionAsync`: update `StatusMessage` to accurately reflect that the form is loaded for revision and not yet saved (e.g., `"revision form loaded from accepted profile. save draft to record the new revision; the accepted version is unchanged."`). Check if any existing test in `MainWindowViewModelTests.cs` asserts the old wording and update only if needed.
3. In `MoveTrailAsync`: call `await OpenReferenceAsync(_trail[target], recordVisit: false);` **before** assigning `_trailIndex = target;`, so a failed open leaves `_trailIndex` intact.
4. In `WithdrawActiveDirectRelationAsync`: use `var fallbackInteger = string.IsNullOrWhiteSpace(SelectedInteger) ? "1" : SelectedInteger;` (and check `WithdrawActiveConstellationAsync` for the same pattern if present) instead of raw `SearchText` when holding and reopening an integer after withdrawal.

**Verify**: `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` → all pass.

## Test plan

1. In `web/src/RelationGraph.test.ts`: add a test verifying that hovering/focusing a relation node and then re-rendering `<RelationGraph>` with a new `center` clears the dimmed/tracing state.
2. In `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`: add regression `[Fact]` tests for:
   - Preparing a profile revision on integer A, navigating to integer B, and creating a new profile on integer B succeeds (`ProfileSupersedesRevisionId` was cleared).
   - Withdrawing an active direct-relation draft after typing invalid text into `SearchText` still reopens `SelectedInteger` cleanly without error.
   - `MoveTrailAsync` failing on an unopenable target leaves `_trailIndex` at the prior valid position.

**Verify**: `./scripts/check.sh` → exits 0, all `.NET` and web tests pass.

## Done criteria

- [ ] `npm --prefix web run typecheck && npm --prefix web test` exits 0
- [ ] `dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release` exits 0
- [ ] `./scripts/check.sh` exits 0 with 0 warnings
- [ ] No files outside `Scope` are modified (`git status`)
- [ ] `plans/README.md` status row for `005` updated to `DONE`

## STOP conditions

Stop and report back if:
- `MainWindowViewModelTests.cs` has an explicit spec-006 assertion on the exact `PrepareProfileRevisionAsync` status string that contradicts Step 2.2 (in that case, check `specs/006-cabinet-language-and-proportion.md` and report before changing wording).
- `./scripts/check.sh` fails twice after a fix attempt.

## Maintenance notes

- If `specs/007-contextual-authoring.md` is accepted later, the contextual composer should inherit the `ProfileSupersedesRevisionId` reset invariant on target switches.
