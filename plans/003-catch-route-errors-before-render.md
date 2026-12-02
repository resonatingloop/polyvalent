# Plan 003: Catch non-canonical integer and malformed URI errors before React render

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat c97f60f..HEAD -- web/src/App.tsx web/src/router.test.ts`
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

`resolvePage` in `web/src/App.tsx` wraps returning `<IntegerPage index={index} value={decodeURIComponent(integerMatch[1])} />` in `try/catch`, which only catches `decodeURIComponent` errors — it cannot catch `canonicalInteger` throwing later during React's render of `IntegerPage`. Meanwhile, `decodeURIComponent(propertyMatch[1])` has no `try/catch` at all, and there is no React ErrorBoundary. Navigating to `/integer/01`, `/integer/+5`, `/integer/abc`, or `/property/%E0%A4%A` crashes the entire public React tree to a blank screen instead of rendering `<NotFound />`.

## Current state

- `web/src/App.tsx:88-101` — `resolvePage(path, index)` routes `/`, `/integer/:value`, `/property/:slug`, or `<NotFound />`.
- `web/src/integer.ts` — exports `canonicalInteger(raw)` which validates canonical decimal integer strings and throws on invalid input.
- `web/src/pages/IntegerPage.tsx:9` — calls `getInteger(index, value)` → `canonicalInteger(value)`.
- `web/src/router.test.ts` — Vitest test suite for routing behavior.

Current excerpt (`web/src/App.tsx:88-101`):

```tsx
function resolvePage(path: string, index: ReturnType<typeof indexCorpus>) {
  if (path === "/" || path === "") return <HomePage index={index} />;
  const integerMatch = path.match(/^\/integer\/([^/]+)\/?$/);
  if (integerMatch) {
    try {
      return <IntegerPage index={index} value={decodeURIComponent(integerMatch[1])} />;
    } catch {
      return <NotFound label="noncanonical integer" />;
    }
  }
  const propertyMatch = path.match(/^\/property\/([^/]+)\/?$/);
  if (propertyMatch) return <PropertyPage index={index} slug={decodeURIComponent(propertyMatch[1])} />;
  return <NotFound label="unknown coordinate" />;
}
```

Contract constraints (`AGENTS.md`):
- Public web must remain strictly static with no new runtime dependencies (`check-public-boundary` validates runtime dependency count = 2).

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Web typecheck | `npm --prefix web run typecheck` | exit 0 |
| Web tests | `npm --prefix web test` | all pass |
| Complete local check | `./scripts/check.sh` | exit 0 |

## Scope

**In scope** (the only files you should modify):
- `web/src/App.tsx`
- `web/src/router.test.ts`

**Out of scope** (do NOT touch):
- `web/package.json` or `web/package-lock.json` (no new dependencies)
- `web/public/data/*`

## Git workflow

- Do NOT commit, push, deploy, or publish.

## Steps

### Step 1: Validate canonical integer and decode property slug inside `try/catch` in `resolvePage`

In `web/src/App.tsx`:
1. Import `canonicalInteger` from `./integer`.
2. Export `resolvePage` (or a small pure helper `parseRoute(path)`) so `router.test.ts` can test it directly.
3. In `resolvePage`:
   - For `integerMatch`: inside `try`, call `const value = canonicalInteger(decodeURIComponent(integerMatch[1]));` and then return `<IntegerPage index={index} value={value} />`. On `catch`, return `<NotFound label="noncanonical integer" />`.
   - For `propertyMatch`: wrap `decodeURIComponent(propertyMatch[1])` in `try/catch`, returning `<NotFound label="malformed property coordinate" />` on `URIError`.
4. Add a minimal React class `RouteErrorBoundary` inside `web/src/App.tsx` (zero external dependencies) wrapping `{resolvePage(path, index)}` so any unexpected render error falls back to `<NotFound label="unrenderable coordinate" />` instead of a blank screen.

**Verify**: `npm --prefix web run typecheck && npm --prefix web test` → exit 0, all tests pass.

## Test plan

Add Vitest tests in `web/src/router.test.ts` (modeling after existing tests in that file and `SuggestionBox.test.tsx` if rendering):
1. `/integer/01`, `/integer/+5`, `/integer/abc`, and `/integer/%E0%A4%A` resolve to `<NotFound label="noncanonical integer" />` without throwing.
2. `/property/%E0%A4%A` resolves to `<NotFound ... />` without throwing `URIError`.
3. Valid `/integer/1729` and `/property/prime` still resolve to `<IntegerPage />` and `<PropertyPage />`.

**Verify**: `./scripts/check.sh` → exits 0, all web and `.NET` tests pass, public source boundary check passes.

## Done criteria

- [ ] `npm --prefix web run typecheck` exits 0
- [ ] `npm --prefix web test` exits 0 with new route-validation tests passing
- [ ] `./scripts/check.sh` exits 0 (including public source & built-output boundary checks)
- [ ] No files outside `Scope` are modified (`git status`)
- [ ] `plans/README.md` status row for `003` updated to `DONE`

## STOP conditions

Stop and report back if:
- `scripts/check.sh` public-source-boundary check fails due to file count or import rules (keep `RouteErrorBoundary` inside `web/src/App.tsx` so source file count does not change).
- `canonicalInteger` has a different export name or signature in `web/src/integer.ts`.

## Maintenance notes

- Note that `STATUS.md` records `22` public source files in the public source boundary check — keeping `RouteErrorBoundary` inside `App.tsx` avoids unnecessary churn in boundary-count checks.
