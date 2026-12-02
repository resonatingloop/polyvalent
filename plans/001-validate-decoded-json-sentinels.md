# Plan 001: Validate decoded JSON string values in `PublicReleaseService` privacy-sentinel checks

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat c97f60f..HEAD -- src/Polyvalent.Data/PublicReleaseService.cs tests/Polyvalent.Publication.Tests/PublicReleaseTests.cs`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: security
- **Planned at**: commit `c97f60f`, 2026-12-01

## Why this matters

`PublicJsonContext` uses `System.Text.Json`'s default encoder (`JavaScriptEncoder.Default`), which escapes `'`, `<`, `>`, `&`, `+`, `"`, `\`, and non-ASCII characters as `\uXXXX` in the serialized JSON bytes. `PublicReleaseService.ValidateArtifact` currently checks privacy sentinels only via `dataText.Contains(sentinel, StringComparison.Ordinal)` on the raw serialized JSON text. Any sentinel containing those characters bypasses the fail-closed release guard even though `JSON.parse` in the browser decodes it back to the exact secret string. Checking every decoded JSON string value (and property name) in addition to the raw text closes this privacy-boundary gap.

## Current state

- `src/Polyvalent.Data/PublicProjection.cs:65-70` — `PublicJsonContext` serializes `PublicCorpus` and `PublicManifest` with default `System.Text.Json` escaping.
- `src/Polyvalent.Data/PublicReleaseService.cs:675-685` — `ValidateArtifact` checks `dataText` and `manifestText` against `sentinels`.
- `tests/Polyvalent.Publication.Tests/PublicReleaseTests.cs` — tests publication allowlisting, sentinel failure, and artifact determinism.

Current excerpt (`src/Polyvalent.Data/PublicReleaseService.cs:675-685`):

```csharp
var dataText = Encoding.UTF8.GetString(dataBytes);
var manifestText = Encoding.UTF8.GetString(manifestBytes);
foreach (var sentinel in sentinels)
{
    if (dataText.Contains(sentinel, StringComparison.Ordinal)
        || manifestText.Contains(sentinel, StringComparison.Ordinal))
    {
        throw new InvalidOperationException("a registered private sentinel reached the public artifact.");
    }
}
```

Contract constraints (`AGENTS.md` & `CONTRACTS.md`):
- Private research data must never be reachable by the public runtime or included in a public artifact.
- Public output is strictly allowlisted.
- Do NOT change `PublicJsonContext` escaping or regenerate tracked `web/public/data/` release bytes (the tracked `reference-v6` digest must remain unchanged).
- Never touch `.env`, owner ledgers, commit, push, or deploy.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Publication tests | `dotnet test tests/Polyvalent.Publication.Tests/Polyvalent.Publication.Tests.csproj -c Release` | all pass |
| Complete local check | `./scripts/check.sh` | exit 0, 0 warnings, unchanged public digest |

## Scope

**In scope** (the only files you should modify):
- `src/Polyvalent.Data/PublicReleaseService.cs`
- `tests/Polyvalent.Publication.Tests/PublicReleaseTests.cs`

**Out of scope** (do NOT touch):
- `src/Polyvalent.Data/PublicProjection.cs` (do not change JSON serialization format or escaping)
- `web/public/data/*` (tracked public artifact must remain byte-identical)
- `.env` or any private ledger

## Git workflow

- Do NOT commit, push, deploy, or publish.

## Steps

### Step 1: Traverse decoded JSON strings in `PublicReleaseService.ValidateArtifact`

In `src/Polyvalent.Data/PublicReleaseService.cs`:
1. Add a private static helper `ContainsSentinelInJson(ReadOnlyMemory<byte> utf8Json, IReadOnlyList<string> sentinels)` (or `byte[] utf8Json`):
   - Parse with `using var document = JsonDocument.Parse(utf8Json);`
   - Recursively (or with an explicit `Stack<JsonElement>`) walk `document.RootElement`:
     - For `JsonValueKind.String`: call `element.GetString()` and check each sentinel with `decoded.Contains(sentinel, StringComparison.Ordinal)`.
     - For `JsonValueKind.Object`: check each `property.Name` against every sentinel and push `property.Value`.
     - For `JsonValueKind.Array`: push each item.
2. In `ValidateArtifact`, keep the existing raw-text check AND also call `ContainsSentinelInJson(dataBytes, sentinels) || ContainsSentinelInJson(manifestBytes, sentinels)` — throwing the same `InvalidOperationException("a registered private sentinel reached the public artifact.")` on match.

**Verify**: `dotnet test tests/Polyvalent.Publication.Tests/Polyvalent.Publication.Tests.csproj -c Release` → all existing tests pass.

## Test plan

Add a `[Fact]` test to `tests/Polyvalent.Publication.Tests/PublicReleaseTests.cs` (modeling after existing sentinel tests in that file):
- **Escaped sentinel rejection**: stage a public text field containing a fictional sentinel with characters that `System.Text.Json` escapes — e.g. `"witch's <cauldron> & café"` — register that exact sentinel in the publication check, run publication/validation, and assert `InvalidOperationException` with `"registered private sentinel"` is thrown (even though the raw JSON contains `\u0027`, `\u003C`, `\u0026`, `\u00E9`).

**Verify**: `./scripts/check.sh` → exits 0, all `.NET` and web tests pass, public artifact digest unchanged.

## Done criteria

- [ ] `dotnet test tests/Polyvalent.Publication.Tests/Polyvalent.Publication.Tests.csproj -c Release` exits 0 with the new escaped-sentinel test passing
- [ ] `./scripts/check.sh` exits 0 with 0 warnings and unchanged `reference-v6` digest
- [ ] No files outside `Scope` are modified (`git status`)
- [ ] `plans/README.md` status row for `001` updated to `DONE`

## STOP conditions

Stop and report back if:
- `PublicReleaseService.ValidateArtifact` no longer matches the excerpt above.
- `./scripts/check.sh` reports a digest mismatch on `web/public/data/`.

## Maintenance notes

- Keep both the raw-text check and decoded-JSON traversal: raw-text catches structural/non-string leaks, while decoded traversal catches `\uXXXX` and JSON-escaped string leaks.
