# spec: cabinet language and active-object proportion

status: retired

> **continuity role:** proposed transition
> **owner:** repository owner
> **created:** 2026-11-20
> **accepted:** 2026-12-01
> **accepted draft sha-256:** `9f01258767f1ac12552fd70ce9d3d44c0856c663c008d8620b4cd1d694bdcc9c`
> **retired:** 2026-12-01
> **supersedes:** none
> **depends on:** `specs/005-private-relational-foundation.md`

the repository owner accepted the fingerprinted draft and explicitly cleared
the bounded implementation on 2026-12-01. the authorization boundary at the
end of this document remains controlling.

## context

the implemented private relational room is mechanically complete and has now
been opened by the owner. owner-visible use exposed two connected presentation
problems:

1. primary interface copy often repeats specification, schema, and provenance
   terms where ordinary task language would be faster and clearer;
2. the active integer title uses a `58`-pixel font inside a forced `60`-pixel
   line box. in the owner-visible `343` state, the tight glyph box makes the
   numeral appear cropped and makes the whole center field feel less balanced
   than it may actually be.

the first problem is a language-boundary failure, not a request to weaken the
domain model. exact terms such as revision, epistemic register, warrant,
supersession, and stable lineage still belong in code, storage, contracts, and
secondary explanatory metadata. they do not all need to be the first words an
owner must parse while opening, editing, or accepting a record.

the second problem should be tested locally before changing the room's larger
geometry. one clipped identity mark can create a false impression that column
widths, panel proportions, or type scale are all wrong. the numeral should
receive its full glyph bounds first; only the active-object header's local
spacing may then move if the same-state render still feels cramped.

## owner view

- Change: make the private cabinet speak in intuitive task language and
  give the active-object title enough room to render without clipping.
- Before: primary controls expose internal phrases such as `epistemic
  margin`, `warrant`, `authored proposition`, `stable relation slug`, and
  `prepare superseding draft`; the large active integer sits in an almost
  one-to-one font-size/line-height box.
- After: controls say what the owner is doing and what will happen, exact
  terms remain available where they add precision, and the active title keeps
  its visual authority without cropped glyphs or an unnecessary broad layout
  rewrite.
- Authority: this markdown spec; rendered comparisons and owner reaction
  judge appearance but do not silently expand its scope.

## atelier palette

- **surface:** the private avalonia cabinet's visible headings, prompts,
  controls, status and recovery messages, plus the active-object header.
- **premise:** a serious research cabinet with a strange atmosphere and a
  plain-speaking front desk.
- **protect:** mathematical meaning, provenance distinctions, lifecycle
  consequences, privacy labels, keyboard access, focus cues, the current
  three-panel room, and the large central identity.
- **keep:** `private relational cabinet`, `held in this room`, `visit trail`,
  `constellation`, sources, private notes, and the current palette and material
  treatment.
- **avoid:** schema language as primary copy, vague terminal actions, a broad
  redesign, shrinking the number to conceal clipping, or changing data and
  navigation behavior under cover of a visual pass.
- **tension:** exact internal language must remain available without making
  ordinary operation require translation; the number must breathe without
  making the header feel inflated.

## owner decisions

### primary language and exact terms

- **recommendation:** use intuitive task language first. retain an exact domain
  term only when it is already ordinary language or when it appears as
  secondary metadata, accessible help, or a concise explanation beside the
  task wording.
- **alternative:** retain specification terms as the primary labels and add
  explanatory tooltips.
- **consequence:** the interface becomes faster to read while code, persisted
  names, tests, contracts, and historical decisions keep their exact
  vocabulary.

### lifecycle language

- **recommendation:** name both the action and its consequence. use plain
  labels such as `accept + lock`, `revise this`, `withdraw draft`, and `stage
  for next release`, with status text that confirms accepted content is locked
  and staging did not publish anything.
- **alternative:** shorten every action to a single verb and leave the
  consequence to documentation.
- **consequence:** irreversible or publication-adjacent actions remain legible
  without exposing phrases such as `prepare superseding draft` as the primary
  control text.

### active-object title geometry

- **recommendation:** preserve the large title scale, remove or loosen the
  forced `60`-pixel line height, and render the same `343` state before changing
  any column width or global typography. permit a small local margin or row-gap
  adjustment only if the unclipped title still crowds the first section.
- **alternative:** immediately rebalance the main columns or reduce the title
  size.
- **consequence:** the smallest plausible cause is tested first, and the
  central number remains the room's strongest identity mark.

### copy coverage

- **recommendation:** review every owner-visible string in the private desktop:
  headings, expander titles, buttons, placeholders, accessible names, status
  confirmations, errors, and recovery guidance. do not rename user-authored
  content, property names, epistemic values, source titles, database fields,
  domain types, commands, or public-web copy.
- **alternative:** change only the most conspicuous relation and constellation
  labels.
- **consequence:** the cabinet speaks one coherent language rather than mixing
  plain and schema-facing registers across adjacent controls.

### identifiers and form behavior

- **recommendation:** relabel manually entered slugs as object ids in the
  primary prompt, with concise format help where needed. do not introduce id
  generation, form reordering, validation changes, new dialogs, or hidden
  defaults in this slice.
- **alternative:** auto-generate ids from titles or propositions.
- **consequence:** the copy improves without smuggling in identity or workflow
  behavior that would need separate design and proof.

## interface language baseline

the following map is the implementation baseline. small wording refinements
are permitted during rendered review when they preserve the stated meaning and
consequence.

| current primary copy | proposed primary copy | precision retained elsewhere |
|---|---|---|
| `research object / active record` | `active record` | object type remains directly below it |
| `one room / three occupants` | `number · connection · constellation` | tagged object identity remains in application state |
| `property states & evidence` | `properties & evidence` | claim state and revision metadata remain on each record |
| `authored direct relations` | `connections` | `direct relation` may remain as secondary type metadata |
| `constellation memberships` | `constellations` | member roles remain visible in each account |
| `profile entries / contextual lore` | `profiles & lore` | profile category and revision metadata remain visible |
| `selected revision operations` | `selected item` | exact revision id and state remain visible in metadata |
| `authored proposition` | `connection` | proposition remains the stored field name |
| `warrant` | `why this holds` | warrant remains the domain and persistence term |
| `authored company` | `constellation` | collective account and member roles remain visible |
| `epistemic margin / private` | `notes & evidence / private` | `epistemic register` may appear as secondary help |
| `new direct relation draft` | `new connection` | draft state remains visible after creation |
| `stable relation slug` | `connection id` | stable lineage semantics remain unchanged |
| `first integer` / `second integer` | `first number` / `second number` | canonical integer validation remains unchanged |
| `first role` / `second role` | `its part in the connection` | role remains the domain field |
| `rendered proposition` | `what connects them?` | proposition remains stored exactly as entered |
| `warrant / account` | `why do they belong together?` | warrant remains stored exactly as entered |
| `epistemic register` | `how is this known?` | exact term available as help or metadata |
| `write direct-relation draft` | `save connection draft` | no acceptance or publication is implied |
| `stable constellation slug` | `constellation id` | stable lineage semantics remain unchanged |
| `collective account` | `what makes this a group?` | account remains the domain field |
| `integer | role | optional note` | `one per line: number | part | optional note` | parser and stored roles remain unchanged |
| `prepare superseding draft` | `revise this` | confirmation states that a new draft was created |
| `save draft aggregate` / `save collective draft` | `save draft` | aggregate transaction semantics remain unchanged |
| `accept` / `accept draft` | `accept + lock` | confirmation states that the accepted version is immutable |
| `stage exact claim` / `stage exact profile` | `stage for next release` | the exact selected revision remains the staged identity |
| `approve citation for public staging` | `allow this source in a public release` | public-safe citation state remains unchanged |

copy that is already direct may remain unchanged, including `open`, `back`,
`forward`, `private note`, `create source`, `save draft edits`, and `attach
source`, subject to consistency review in context.

## status, error, and recovery language

status and error text must lead with the outcome, then state the boundary that
matters. it must not read like a database trace.

examples:

| current shape | proposed shape |
|---|---|
| `direct relation accepted and frozen; publication remains unchanged.` | `connection accepted and locked. it is still private.` |
| `exact accepted claim staged; no release was generated.` | `staged for the next release. nothing was published.` |
| `profile content copied into a new draft; the accepted revision is untouched.` | `new revision draft created. the accepted version is unchanged.` |
| `held integer 343; no research state changed.` | `held 343 for this session. no research data changed.` |
| `a claim draft cannot change property identity; create another draft instead.` | `this draft cannot switch properties. create a new draft for the other property.` |

errors must name the action needed to recover. status messages must continue to
distinguish saving, accepting, staging, publishing, holding, and navigating;
plain language is not permission to collapse those states.

## scope

in:

- private avalonia interface copy in `MainWindow.axaml`;
- private desktop status, error, and recovery copy owned by
  `MainWindowViewModel` where the affected workflow is already implemented;
- accessible names or concise help needed to preserve the exact meaning of a
  newly plain-language prompt;
- the active-object title's local line-height and immediately adjacent spacing;
- focused desktop tests whose assertions intentionally cover consequential
  copy or unchanged command behavior;
- same-state native renders at normal and minimum window sizes, plus enlarged
  text or display scale;
- documentation reconciliation and an implementation receipt after owner
  acceptance and implementation.

out:

- domain, application, persistence, migration, publication, or web changes;
- renaming types, fields, commands, database objects, ids, property names,
  source titles, or user-authored records;
- automatic id generation, new validation, form reordering, new dialogs, new
  navigation, or new lifecycle transitions;
- changing which actions are enabled, which records are mutable, or what
  acceptance, withdrawal, staging, publication, hold, or traversal does;
- global font replacement, theme redesign, column-width redesign, graph work,
  animation, or new visual assets;
- owner-ledger inspection or mutation as implementation proof;
- commit, push, publication, deployment, provider calls, or repository
  visibility changes.

## governing contracts and decisions

- `PROJECT_BRIEF.md` requires a dense private research instrument whose visual
  language serves investigation rather than a generic dashboard.
- `CONTRACTS.md` owns the distinctions among accepted evidence, private state,
  staging, publication, and open-world absence; interface copy may clarify but
  may not weaken those boundaries.
- `DECISIONS.md` `d-006` requires a native resonance-family working instrument
  and owner-visible rendered comparison.
- `DECISIONS.md` `d-019` owns the semantic difference between direct relations
  and constellations and their immutable revision lifecycles.
- `specs/005-private-relational-foundation.md` owns the implemented room,
  contextual actions, held rail, visit trail, and private-only relational
  boundary. this spec refines their presentation only.
- `AGENTS.md` distinguishes conversational voice from artifact language:
  interface operation uses intuitive task language first, while exact terms
  remain secondary when useful.

## likely files and components

- `src/Polyvalent.Desktop/MainWindow.axaml`
- `src/Polyvalent.Desktop/ViewModels/MainWindowViewModel.cs`
- `tests/Polyvalent.Desktop.Tests/MainWindowViewModelTests.cs`
- `STATUS.md`
- this spec's implementation receipt after the accepted slice is complete

`src/Polyvalent.Desktop/Themes/ResonancePlate.axaml` is not expected to change.
it enters scope only if rendered proof shows that a reusable existing text
style, rather than the active-title instance, owns the clipping. that finding
must be reported before widening the edit.

## implementation by invariant

1. **task language is primary.** inventory every visible private-desktop
   string and replace specification-facing primary copy according to the
   baseline map. keep user-authored content and exact internal identifiers
   unchanged.
2. **consequences remain explicit.** revise lifecycle and status copy so
   accepting says the version locks, staging says nothing was published,
   revising says a new draft was created, and holding or traversal says no
   research data changed.
3. **precision remains reachable.** where a plain prompt could erase a useful
   distinction, retain the exact term as visible secondary metadata,
   accessible help, or a concise contextual explanation. do not rely on color
   or placeholder text alone for consequential meaning.
4. **the numeral receives the first visual trial.** preserve its visual scale,
   remove or loosen the forced line-height constraint, and render the same
   `343` state. adjust only the header's local gap or margin if the full glyph
   still crowds the first section.
5. **larger geometry is presumed innocent.** do not change the main column
   definitions, panel padding, global type scale, or theme in this slice unless
   the owner separately expands scope after reviewing the numeral-first render.
6. **behavior remains identical.** existing commands, enablement, lifecycle
   transitions, persistence, privacy, and navigation tests continue to pass.
   add focused proof only where copy communicates a consequential state.
7. **appearance is judged in matched states.** compare before and after using
   the same fictional fixture, active object, window size, display scale, and
   theme. keep ordinary, minimum-window, and enlarged renders separate from
   owner comfort on the actual desktop.

## change shape

| dimension | changed? | source of truth | proof |
|---|---:|---|---|
| user-visible behavior | yes | avalonia xaml and desktop status/error copy | focused copy review, matched native renders, keyboard/focus inspection, owner-visible comfort review |
| persisted state or schema | no | existing migrations and repository layer | no migration or data diff; complete project check |
| external or provider-visible behavior | no | public boundary and out-of-scope declaration | no network/provider change; public boundary checks remain green |
| identifiers, secrets or privacy | no | existing domain identities and privacy contracts | ids and bindings unchanged; private/public language review |
| lifecycle or terminal states | no | existing commands, services, and database guards | focused command regressions and full suite |
| setup, operation or recovery | no | `README.md` and `docs/development.md` | launch and recovery commands unchanged |
| normative contract or decision | no | current contracts, `d-006`, `d-019`, and accepted spec 005 | documentation review confirms presentation-only refinement |
| cross-repository dependency | no | solution and project references | no dependency or external asset diff |

## review visuals

- none.

## validation expected after implementation

focused mechanical proof:

```text
dotnet build src/Polyvalent.Desktop/Polyvalent.Desktop.csproj -c Release
dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release
dotnet format Polyvalent.slnx --verify-no-changes --no-restore
git diff --check
```

complete repository proof:

```text
./scripts/check.sh
python3 ~/.codex/skills/manage-project-docs/scripts/check_docset.py . --require PROJECT_BRIEF.md --require CONTRACTS.md --require DECISIONS.md --require SCHEMA.md --review-claims
```

rendered proof uses a disposable fictional ledger and the same active states
before and after:

- integer `343` at the ordinary owner window size;
- integer `343` at the documented `1060×700` minimum;
- integer `343` at enlarged text or `200%` display scale;
- one accepted direct relation and one accepted constellation at ordinary size
  to review the changed terminology in context;
- keyboard-only traversal of every changed control, with visible focus and
  readable accessible names;
- inspection for cropped title glyphs, clipped controls, unexpected wrapping,
  and horizontal overflow.

owner-visible proof on the actual desktop remains distinct from x11 or
automated rendering.

## done when

- no primary private-desktop label requires the owner to translate
  `epistemic`, `warrant`, `superseding`, `aggregate`, `authored proposition`,
  `authored company`, `stable relation slug`, or `rendered proposition` before
  performing the ordinary task;
- exact object type, revision state, source role, privacy boundary, and
  lifecycle consequence remain available in visible or accessible context;
- accepting, revising, withdrawing, staging, holding, and navigating still say
  materially different things and still perform exactly their existing
  actions;
- the full `343` numeral renders without visible clipping at ordinary,
  minimum-window, and enlarged scale while retaining its large identity role;
- the first implementation pass changes no main column width, global font,
  theme, domain model, schema, data, publication path, or public-web copy;
- changed controls remain keyboard reachable, expose readable accessible
  names, and retain visible focus;
- focused proof, the complete project check, documentation continuity check,
  formatting verification, and direct diff review pass;
- owner-visible review decides whether the local header adjustment is kept and
  whether any later proportion pass is warranted;
- `STATUS.md` and this spec's implementation receipt distinguish mechanical
  proof, rendered proof, and owner comfort.

## risks and unknowns

- `how is this known?` is clearer than `epistemic register`, but some values
  may describe the mode of a claim rather than a method of proof. the exact
  term should remain reachable instead of pretending the concepts are perfect
  synonyms.
- `accept + lock` names immutability but may sound stronger than the actual
  ability to create a later superseding revision. nearby `revise this` copy and
  status confirmation must preserve that distinction.
- longer plain-language prompts may wrap sooner at the minimum width. rendered
  review must judge comprehension and geometry together rather than treating
  fewer words as automatically clearer.
- font metrics may differ between x11 proof and the owner's compositor or
  display scale. owner-visible clipping remains the final visual evidence.
- placeholder-only prompts can disappear after entry. changed consequential
  controls may need accessible names or persistent nearby labels, but this
  slice does not authorize a wholesale form-component redesign.

## open questions

none inside the proposed slice. owner acceptance selects the plain-language
boundary, lifecycle consequence wording, copy coverage, numeral-first visual
hypothesis, and stated deferrals. exact microcopy may still be refined through
matched rendered passes as long as it preserves this spec's semantics and
scope.

## authorization boundary

owner acceptance of this exact spec would authorize a bounded local
implementation of the private-desktop copy and active-title geometry described
above, its focused tests, disposable rendered proof, and documentation
reconciliation.

acceptance would not authorize domain, schema, persistence, publication,
public-web, provider, dependency, deployment, owner-ledger, commit, push, or
repository-visibility changes. a later request to alter main panel proportions
after the numeral-first render is a separate scope decision unless it remains
strictly inside the header-local margin allowed here.

## implementation receipt

implemented locally on 2026-12-01 without owner-ledger access, commit, push,
provider call, publication, or deployment:

- `MainWindow.axaml` now uses task language for the private cabinet's primary
  headings, prompts, and actions. exact stable-slug, participant-role, and
  epistemic-register terms remain available through bound metadata or
  accessible help;
- lifecycle controls now name both action and consequence, including `accept +
  lock`, `revise this`, `withdraw draft`, and `stage for next release`;
- `MainWindowViewModel` now reports outcome first and preserves the important
  boundary in plain language: accepted versions lock, staged items are not
  published, revisions leave accepted versions unchanged, and session holding
  or traversal changes no research data;
- the active title keeps its `58`-pixel scale and removes only the forced
  `60`-pixel line height. the main columns, panel padding, global type scale,
  theme, domain model, schema, persisted data, publication path, and public web
  remain unchanged;
- desktop tests cover consequential save, recovery, lock, revision, traversal,
  and non-pairwise-constellation messages without changing command behavior;
- focused release build, desktop tests, formatting verification, and
  `git diff --check` passed;
- `./scripts/check.sh` passed with `118` .net tests and `38` web tests, zero
  build warnings or errors, an unchanged public artifact digest, clean public
  source and built-output boundaries, and a successful production web build;
- the documentation continuity checker reported zero errors and zero warnings,
  and the generated change atlas is current with this retired spec;
- exact old-head/new-head direct-surface renders used the same fictional
  ledger and integer `343` at `1240×764`, `1060×700`, and `150%` avalonia scale
  at `1590×1050`. all new surfaces preserve the complete numeral, fit the plain
  labels without horizontal overflow, and require no wider geometry change.

the old direct x11 surfaces did not reproduce the clipping visible in the
owner's actual-desktop screenshot. the matched evidence therefore establishes
that the bounded line-box change introduces no rendered regression and that
the new state is unclipped; it does not erase the compositor-specific owner
observation or substitute for owner review on that compositor.

owner-visible review on the actual compositor completed on 2026-12-01. the
owner reported that the interface looked materially better, explicitly kept
the local title adjustment, and directed that this spec be retired.

keyboard-only tactile traversal remains unclaimed rather than being inferred
from that visual verdict. by explicit owner decision it is not a retirement
blocker for this bounded presentation slice; accessible names, help text,
bindings, command behavior, visible focus treatment, and automated regressions
remain the recorded mechanical evidence.

## retirement receipt

retired by the repository owner on 2026-12-01 after actual-desktop review. the
implemented plain-language boundary and numeral-first geometry are retained.
no broader proportion redesign was needed, and any later data or presentation
tweaks belong to a new slice rather than extending this one.
