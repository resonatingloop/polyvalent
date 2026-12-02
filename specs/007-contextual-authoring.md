# spec: contextual authoring — one door into the ledger

status: draft

> **continuity role:** proposed transition
> **owner:** repository owner
> **created:** 2026-12-01
> **supersedes:** none
> **depends on:** `specs/005-private-relational-foundation.md`
> **follows:** `specs/006-cabinet-language-and-proportion.md`

## context

the private relational cabinet now has the right durable objects and clearer
language, but its authoring surface still exposes its implementation history.
the right rail permanently displays separate expanders for a new property,
source work, a new profile, a new connection, and a new constellation. every
form asks for all of its raw fields before the owner has said what kind of
research act is happening.

that arrangement creates two failures at once:

1. reading and authoring compete for the same attention even when no draft is
   being written;
2. code-owned vocabulary is presented as free text or raw json, so ordinary
   authoring requires remembering exact property slugs, participant roles,
   directionality, profile conventions, citation roles, and evidence shapes.

the property form is the sharpest example. it asks for `property id`,
`qualifier json`, and an optional friedman expression even though the domain
already owns seventeen accepted property definitions, typed evidence
contracts, fifteen deterministic evaluators, and source-asserted rules for the
two remaining properties. the desktop currently constructs witnesses for only
four property kinds. the interface therefore exposes a generic-looking door
that cannot prepare contract-valid evidence for much of the vocabulary behind
it.

grounding also found one existing enforcement gap at this seam. the accepted
decimal friedman and heegner evidence contracts both declare
`externalCitationRequired: true`, but manual claim acceptance currently checks
for a citation only when the property is decimal friedman. this spec does not
weaken or invent that requirement. its implementation must make acceptance
consult the exact property contract so a manual heegner draft cannot be
accepted without the source support its existing contract already requires.

the authored-relation forms have the inverse problem. their prose is
deliberately open, but recurring shapes such as a prime-index relation still
ask the owner to retype the same directionality and roles each time. a code-
owned template can remember that conventional shape without converting it
into a persisted ontology or pretending that generated wording proves the
relation.

this slice replaces the permanent form warehouse with one contextual composer.
it standardizes what is already genuinely code-owned, keeps prose open where
the research act is authored, and preserves a deliberate custom path for the
thing the catalogue has never seen before.

the broader relational-room redesign remains a later slice. the current
palette stays. the center field, held rail, visit trail, global typography,
and the visual treatment of properties, connections, constellations, profiles,
and evidence are not redesigned here beyond the space returned by removing
always-on authoring forms.

## owner view

- **one-breath change:** replace five permanent authoring expanders with one
  `+ new` composer whose chosen research kind and code-owned template reveal
  only the fields that matter, while the ordinary right rail returns to
  reading, evidence, and lifecycle work.
- **before:** the right rail is always a stack of forms; property and source
  identity are typed from memory; qualifier json is owner-facing; connection
  roles and epistemic phrases are repeatedly re-entered; source attachment
  begins from a numeric database id.
- **after:** `+ new` opens a focused composer for a property, connection,
  constellation, or profile; the catalogue supplies stable choices and typed
  fields; existing sources are searchable; custom prose and custom vocabulary
  remain available where the ledger is intentionally open.
- **authority:** this spec owns the proposed interaction and application
  transition. existing domain validators, persistence rules, contracts, and
  accepted property versions continue to own mathematical and epistemic truth.

## atelier palette

- **surface:** the private avalonia cabinet's right-hand evidence margin and
  the application contracts that prepare its authoring choices.
- **premise:** one discreet door into the ledger, not a row of clerks shouting
  their forms across the reading room.
- **protect:** active-object reading, exact draft and acceptance lifecycles,
  custom authored prose, source/capture/citation distinctions, open-world
  absence, private-by-default behavior, and the difference among properties,
  connections, constellations, and profiles.
- **keep:** the current dark palette, resonance plates, plain task language,
  central active object, held rail, visit trail, and contextual lifecycle
  actions.
- **avoid:** a general form-builder framework, runtime template editing, raw
  json as ordinary input, hidden defaults, a closed universal epistemic
  taxonomy, template-shaped claims of truth, or a broad visual redesign.
- **tension:** remember enough for the owner that repetition becomes cheap,
  while leaving enough open that a new relation can still arrive wearing a
  shape the catalogue has never seen.

## owner decisions

### one entry into authoring

- **recommendation:** use one visible `+ new` action. it opens a composer in the
  right rail while leaving the active research object visible in the center.
  the first choice is the durable object being drafted: property, connection,
  constellation, or profile.
- **alternative:** keep separate expanders and improve each form independently.
- **consequence:** the right rail is normally an evidence and lifecycle margin,
  not a permanent inventory of every record the application could create.

sources and citations are support for one of those objects, not a fifth peer
research kind. the composer can select or create a source while supporting a
draft. source management may remain reachable from contextual evidence views,
but it does not occupy the primary `+ new` kind chooser.

### code-owned templates, not persisted template entities

- **recommendation:** keep the first template catalogue in versioned code. a
  template has a stable code id, human label, durable object kind, typed field
  description, fixed or suggested vocabulary, allowed support modes, default
  preview language, and a mapper to existing application inputs. template ids
  are not written to sqlite.
- **alternative:** add editable template tables and persist a template identity
  on every authored record now.
- **consequence:** the slice gains consistent authoring without a migration,
  template lifecycle, recovery path, or claim that today's catalogue is a
  universal research taxonomy.

a saved record remains completely intelligible through its existing property
version, participants, roles, directionality, proposition, warrant, register,
members, category, body, notes, sources, and citations. reopening a record
does not depend on the creation template still existing. a later edit of a
connection, constellation, or profile may therefore use its type-safe custom
editor rather than reconstructing an unpersisted template choice.

### bounded descriptors, not a general form engine

- **recommendation:** represent the exact initial catalogue through bounded,
  discriminated application and view-model types. avalonia data templates may
  render reusable field kinds such as canonical integer, fixed choice,
  editable suggested choice, short text, long text, member rows, source
  selection, and evidence preview. xaml must not own mathematical validation or
  construct qualifier and witness json.
- **alternative:** load arbitrary field schemas or executable rules from json,
  a database, or another repository.
- **consequence:** adding a code-owned template remains an ordinary reviewed
  code change with compiler and unit-test coverage rather than a plugin system
  smuggled into a ui pass.

### property evidence follows the accepted property contract

- **recommendation:** choose a property by display name from the accepted
  property catalogue, with its stable slug shown secondarily. replace raw
  qualifier-json input with one typed authoring adapter per current property
  evidence shape.
- **alternative:** keep a property-slug textbox and expose raw qualifier and
  witness json behind a friendlier heading.
- **consequence:** ordinary property authoring cannot invent field names or
  malformed payloads, and the domain remains the only authority that can say
  the resulting evidence is valid.

for the fifteen evaluator-backed properties, the application asks the existing
domain evaluator to check the single active integer and prepare its existing
typed witness and qualifiers. this is a local draft aid only: it creates no
population run, comparison run, or coverage claim, and the resulting claim
origin remains `manual` under the existing persistence contract.

decimal friedman authoring asks for the expression and derives orderliness from
the existing parser rather than asking the owner to edit `{ "orderly": ... }`.
heegner authoring derives the existing source-sequence position from the
domain-owned finite sequence material. both expose their contract's source
requirement before acceptance. if a local evaluator or source-term adapter
does not establish positive membership, the composer explains the refusal and
writes no draft.

the acceptance service must enforce `externalCitationRequired` from the exact
accepted property's evidence contract rather than naming friedman as a special
case. this is reconciliation with current normative and code-owned contract
data, not a new evidence rule. it must be covered for both required-citation
properties and for a property whose contract does not require a citation.

this slice does not add a property definition, evaluator, witness kind,
evidence contract, population action, or coverage warrant. it only makes every
currently accepted property evidence shape authorable without raw json.

### templates standardize form, not truth

- **recommendation:** a template may fix roles, directionality, field labels,
  or generated prose and may suggest an epistemic register. it may not mark a
  relation true, accepted, sourced, or computed merely because the fields fit.
- **alternative:** treat choosing a recognized relation template as sufficient
  evidence for acceptance.
- **consequence:** `prime index / rank` can consistently produce the roles
  `index` and `prime` and wording such as `773 is the 137th prime` while its
  warrant, support, review, and acceptance remain explicit research acts.

the first prime-index template performs no new prime-rank computation in this
slice. generated proposition text is a draft preview, not a mathematical
certificate. a later bounded domain validator may be proposed if repeated use
shows that automatic rank verification is worth owning.

### suggested vocabularies retain a custom exit

- **recommendation:** where the persisted field is intentionally open text,
  present code-owned suggestions first and an explicit `custom…` path. choosing
  custom reveals the existing text field and stores exactly what the owner
  enters.
- **alternative:** replace epistemic registers, participant/member roles,
  profile categories, and citation roles with closed enums.
- **consequence:** frequent values stop drifting through casual retyping, while
  spec 005's accepted non-taxonomic register and genuinely new research
  language remain possible.

suggestions are contextual rather than universal. `computed`, `sourced`,
`observed`, `authored interpretation`, and `synchronistic association` may be
offered where relevant, but the catalogue does not declare that list complete.
the same rule applies to role, category, and citation-role suggestions.

### active context assists but does not decide

- **recommendation:** when a number is active, prefill it as the subject of a
  property or profile. for an asymmetric connection template, show the active
  number and ask which declared role it occupies before filling the other
  participant. for a constellation, begin with the active number as one
  editable member row.
- **alternative:** silently assign the active number to a template role or
  leave every field blank.
- **consequence:** context removes repetition without turning screen position
  into an epistemic assertion.

when a relation or constellation is active, the same composer remains
available but templates requiring an integer begin with an explicit number
field rather than guessing among participants or members.

### ids are visible suggestions

- **recommendation:** propose stable ids from the selected template and entered
  identity fields, show the proposal before saving, and permit an explicit
  edit. properties continue to use their existing accepted slug and require no
  new owner-entered id. collisions fail visibly and leave the composer intact;
  no hidden numeric suffix is added.
- **alternative:** require every id to be typed from memory or silently
  generate an opaque identity.
- **consequence:** routine spelling becomes consistent while the owner still
  sees and controls the durable lineage id being created.

the proposal algorithm is presentation/application behavior only. it does not
change canonical integer identity, persisted slug validation, cross-type slug
uniqueness, or accepted revision lineage.

### save, support, and exit remain honest transitions

- **recommendation:** `save draft` creates exactly the existing private draft
  and keeps the composer focused on it. source attachment remains a second
  explicit operation against that saved draft, after which `done` returns to
  reading mode. no autosave is introduced.
- **alternative:** make one visually atomic button perform draft creation,
  source creation, capture selection, and every citation attachment through a
  sequence of partially independent writes.
- **consequence:** the ui never calls a partially supported record “all saved.”
  a citation failure cannot disguise the fact that the private draft itself
  already exists.

closing an untouched composer is silent. closing a composer with unsaved
changes requires an explicit `discard changes` confirmation. after the draft
exists, leaving the composer never withdraws or deletes it. existing accept,
withdraw, revise, stage, and citation lifecycles remain contextual actions on
the saved record.

### the visual slice stops at returned attention

- **recommendation:** remove the always-on forms, give the default margin a
  quiet selected-item account and one `+ new` action, and render the composer
  as one coherent plate with progressive sections. keep the palette, center
  layout, rail widths, display face, and global type system unchanged.
- **alternative:** combine the authoring transition with the full
  glossololary-inspired relational-room redesign.
- **consequence:** this slice immediately removes much of the box-and-text
  clutter without beautifying center-field scaffolding that the later
  attention-distribution slice is expected to replace.

## initial catalogue

the exact first catalogue is deliberately small at the authored-object level
and complete at the current property-evidence level.

| template id | kind | owner-facing choice | standardized material | material that remains authored |
|---|---|---|---|---|
| `property-membership` | property | property membership | accepted property choice, property-specific typed evidence fields, generated qualifier/witness payloads, evidence preview | private note and source selection |
| `prime-index` | connection | prime index / rank | roles `index` and `prime`, directed shape, proposition preview, id suggestion | participant-role assignment for the active number, warrant, register choice, private note, sources |
| `custom-connection` | connection | custom connection | canonical integer parsing, directionality choice, required two-participant shape | roles, proposition, warrant, register, private note, sources |
| `authored-constellation` | constellation | named constellation | member-row editor, canonical integer parsing, distinct-member checks, id suggestion | name, member roles and notes, collective account, register, private note, sources |
| `synchronistic-constellation` | constellation | synchronistic constellation | member-row editor, register suggestion `synchronistic association`, no pairwise inference, id suggestion | name, roles and notes, collective account, private note, sources |
| `sourced-profile` | profile | sourced profile / lore | active integer, source-first support cue, category and register suggestions, id suggestion | title, category or custom category, register or custom register, body, private note, sources |
| `custom-profile` | profile | custom profile / lore | active integer, id suggestion, required profile shape | title, category, register, body, private note, sources |

`property-membership` delegates to the seventeen existing accepted property
definitions. it is one owner-facing template with seventeen code-owned evidence
adapters, not seventeen new research kinds.

the catalogue contains no generic `custom property` path because arbitrary
property-definition authoring, evidence-contract authoring, and evaluator
registration remain explicitly deferred architecture. choosing a current
property creates a claim against its exact accepted version; creating a new
property still requires a later accepted slice.

## composer state and visible behavior

```text
reading mode
  -> + new
  -> choose kind
  -> choose template
  -> complete revealed fields
  -> preview exact draft shape
  -> save private draft
  -> optionally select/create source and attach citation
  -> done
  -> reading mode on the created draft or its active object
```

the flow is progressive disclosure inside the right rail, not a stack of modal
dialogs and not a forced multi-page wizard. kind and template choices remain
visible above the fields so the owner can see why a field exists. changing kind
or template after entering data requires the same explicit discard decision as
closing a dirty composer.

the preview names:

- the durable object kind;
- the active or entered integer identities;
- proposed stable id where applicable;
- fixed and authored participant/member roles;
- directionality where applicable;
- generated proposition or evidence display text;
- chosen epistemic wording;
- source requirement and current support state;
- the consequence `save private draft`.

the preview never says accepted, verified, published, or computed unless that
exact state has independently been established by the owning domain or
lifecycle operation.

## source and citation behavior

the composer replaces numeric source-id entry with a searchable source list.
each result shows title, author or institution when present, and stable source
slug. selecting a source retains its existing persistence id internally; the
owner does not have to transcribe it.

`create source` opens the existing source fields in context: proposed visible
id, title, author or institution, http(s) url, and license metadata. successful
creation selects the source for the current draft. source identity remains
separate from capture identity and from the citation's role, label, and
locator.

citation role is a contextual suggested choice with `custom…`; label and
locator remain authored. the current public-safe choice appears only for claim
and profile citations, because direct relations and constellations have no
public selection or release representation. an optional capture id remains an
advanced field only where the existing relational citation contract supports
it. this slice does not create, fetch, or synchronize source captures.

## scope

in:

- one contextual `+ new` composer in the private avalonia right rail;
- reading mode that shows selected evidence, notes, citations, revision state,
  and valid lifecycle actions without permanently showing unrelated creation
  forms;
- explicit composer state, dirty-state refusal, discard confirmation, and
  return to the created draft or active object;
- a versioned code-owned initial template catalogue with stable code ids and
  contextual suggested vocabularies;
- exact application/view-model descriptors and bounded avalonia data templates
  for the initial catalogue;
- property selection by accepted display name with stable slug as secondary
  metadata;
- typed authoring adapters for all seventeen current property evidence shapes,
  including existing single-integer evaluators, friedman expression parsing,
  and heegner source-term evidence;
- generated qualifier and witness payloads validated by the existing exact
  property version contract before draft creation;
- acceptance enforcement of the existing `externalCitationRequired` property
  contract for both decimal friedman and heegner manual drafts, without
  hard-coding one property slug;
- the initial prime-index, custom-connection, authored-constellation,
  synchronistic-constellation, sourced-profile, and custom-profile templates;
- visible editable id proposals for connection, constellation, profile, and
  source lineages;
- searchable existing-source summaries and contextual source creation without
  a schema change;
- regression, application, data-query, view-model, accessibility, rendered
  native, privacy-boundary, and documentation proof using only fictional or
  public fixtures.

out:

- new property definitions, property versions, evaluator kinds, witness kinds,
  evidence contracts, population runs, comparison runs, or coverage claims;
- automatic prime-rank verification or a general mathematical-relation
  validator;
- a closed or universal taxonomy of epistemic registers, roles, categories,
  citation uses, traditions, or relation kinds;
- persisted template identities, editable template tables, runtime template
  loading, plugins, scripts, expressions, or cross-repository template sources;
- a schema migration or mutation of existing stored records;
- automatic acceptance, staging, publication, pairwise inference, reciprocal
  inference, transitive inference, or constellation expansion;
- source fetching, capture creation, web scraping, provider calls, discord,
  correspondence ingestion, or a tip spool;
- a global font change, rail-width change, center-field redesign, property-
  ledger visual redesign, social-field redesign, animation, or new visual
  assets;
- public web, public artifact, publisher, pages workflow, suggestion inbox, or
  deployment changes;
- owner-ledger inspection, migration, backup, repair, or mutation as proof;
- commit, push, publication, deployment, repository-visibility change, or
  live-state claim.

## governing contracts and decisions

- `PROJECT_BRIEF.md` makes the desktop the private authoring and investigation
  instrument and requires evidence, source, coverage, and epistemic register
  to remain distinguishable.
- `CONTRACTS.md` `epistemic-001`, `coverage-001`, `provenance-001`,
  `evidence-001`, `history-001`, `relation-002` through `relation-004`, and the
  publication contracts continue to govern every saved result.
- `DECISIONS.md` `d-006` requires a native working instrument rather than a
  copied skin; `d-008` keeps the hybrid provenance ledger; `d-010` preserves
  superseding history; `d-011` protects profile lore from forced graph edges;
  `d-012` keeps property evidence versioned and typed; `d-019` keeps authored
  connections and constellations distinct.
- accepted spec 005 requires contextual actions and explicitly defers a closed
  universal epistemic vocabulary. this slice supplies the missing contextual
  creation surface while preserving the custom exit.
- retired spec 006 established intuitive task language and deliberately
  deferred form behavior and broad geometry. this is the new bounded slice
  that owns the authoring behavior; it does not reopen spec 006.
- `InitialPropertyCatalog`, `EvidenceContractValidator`, and the accepted
  property rows own current property semantics. a ui template may call them but
  may not restate or weaken them.

no normative contract or accepted decision needs to change for this proposal.
if implementation discovers that a recommended template requires new stored
meaning or weaker evidence, that conflict blocks the slice rather than being
patched into presentation code.

## likely files and components

- `src/Polyvalent.Domain/` for a bounded single-integer property-evidence
  authoring adapter or registry that reuses the existing evaluators and
  validators without changing their semantics;
- `src/Polyvalent.Application/ResearchContracts.cs` and `ResearchService.cs`
  for code-owned authoring descriptions, source summaries, and renderer-
  independent orchestration vocabulary;
- `src/Polyvalent.Data/PolyvalentStore.cs` for a read-only searchable source
  summary query using existing tables and reconciliation of manual-claim
  citation enforcement with the exact property evidence contract;
- `src/Polyvalent.Desktop/ViewModels/` for composer state, field view models,
  id proposals, previews, dirty-state behavior, and mapping to the existing
  draft and citation commands;
- `src/Polyvalent.Desktop/MainWindow.axaml` for the reading/composer modes and
  bounded field data templates;
- existing domain, application/data, and desktop test projects for focused
  proof;
- `docs/architecture.md`, `README.md`, and `STATUS.md` only where implementation
  changes their current explanatory or operational truth;
- this spec's implementation and retirement receipts after an accepted slice
  is completed and owner-reviewed.

no migration, web, publisher, public artifact, deployment workflow, or other
resonance repository is expected to change.

## implementation by invariant

1. **record kinds remain distinct.** establish the composer state and template
   catalogue without introducing a generic persisted “evidence” record or
   merging property, connection, constellation, profile, source, and citation
   semantics.
2. **property truth stays in the domain.** add one bounded route from every
   current property choice to its exact existing qualifier and witness shape;
   validate the generated material against the exact property definition and
   write nothing when the local result is not positive or support is malformed.
   make manual acceptance enforce the exact contract's declared external-
   citation requirement instead of special-casing decimal friedman.
3. **templates remember repetition, not conclusions.** implement the authored-
   object templates as mappers to existing draft inputs. fixed roles and
   preview language remain visible; no template chooses acceptance, support,
   or epistemic authority for the owner.
4. **custom remains first-class.** every intentionally open suggested field
   provides an explicit custom route, and the custom connection, constellation,
   and profile paths preserve all existing authored capabilities.
5. **source identity becomes selectable.** add a bounded read model over
   existing sources, search by stable slug/title/author, and keep source
   creation and citation attachment as explicit outcomes.
6. **the right rail has one attention mode.** remove the permanent creation
   expanders, render the default evidence/lifecycle account, and show only the
   chosen composer fields while authoring. preserve the active center object.
7. **draft lifecycle remains legible.** distinguish unsaved composer state,
   saved private draft, attached support, accepted locked revision, staging,
   and publication in both commands and status outcomes.
8. **existing records survive the new door.** property and profile editing,
   relation and constellation revision, citations, acceptance, withdrawal,
   staging, held objects, and traversal remain reachable. records created
   before this slice require no migration or template reconstruction.
9. **appearance is proven separately from semantics.** render reading mode,
   each kind chooser, representative typed property evidence, prime-index,
   custom connection, multi-member constellation, profile, source selection,
   validation refusal, and dirty-discard states at ordinary, minimum, and
   enlarged scales.
10. **close without borrowed certainty.** reconcile documentation and report
    domain proof, view-model proof, rendered inspection, owner comfort, owner-
    ledger behavior, public behavior, and deployment as separate claims.

## change shape

| dimension | changed? | source of truth | proof |
|---|---:|---|---|
| user-visible behavior | yes | avalonia xaml and composer view models | focused state tests, accessible-name review, matched native renders, keyboard/focus inspection, owner-visible comfort review |
| persisted state or schema | no | existing migrations and repository write contracts | no migration diff; old and new draft paths produce existing record shapes; complete check |
| external or provider-visible behavior | no | explicit out-of-scope boundary | no network/provider code or calls; public boundary checks remain green |
| identifiers, secrets or privacy | yes | existing slug validation plus visible id-proposal code; private/public contracts | id proposal/collision tests, no hidden suffixes, no secret access, publication-silence and artifact scans |
| lifecycle or terminal states | yes | composer state plus existing draft/revision services | dirty/clean exit tests and unchanged accept/withdraw/revise/stage regressions |
| setup, operation or recovery | no | `README.md` and `docs/development.md` | launch, database precedence, migration, backup, and recovery commands unchanged |
| normative contract or decision | no | current contracts, decisions, and accepted spec 005 | direct trace review; any discovered new stored meaning blocks implementation |
| cross-repository dependency | no | solution/project references | dependency diff and complete cold local check |

## review visuals

- none.

## companion decision

the change atlas is the complete owner-review surface. the available cabinet
companion is intentionally not used: its append-record and scalar-foreign-key
model would misrepresent this bounded ui state machine, discriminated research
objects, and multi-participant authored records as one generic child-row save.

## validation expected after implementation

focused mechanical proof:

```text
dotnet test tests/Polyvalent.Domain.Tests/Polyvalent.Domain.Tests.csproj -c Release
dotnet test tests/Polyvalent.Data.Tests/Polyvalent.Data.Tests.csproj -c Release
dotnet test tests/Polyvalent.Desktop.Tests/Polyvalent.Desktop.Tests.csproj -c Release
dotnet build src/Polyvalent.Desktop/Polyvalent.Desktop.csproj -c Release
dotnet format Polyvalent.slnx --verify-no-changes --no-restore
git diff --check
```

focused semantic proof includes:

- one accepted positive example and one nonmember/refusal example for each of
  the seventeen property evidence adapters;
- generated qualifier and witness payload validation through the existing
  exact property contract;
- acceptance refusal for uncited decimal friedman and heegner drafts,
  acceptance after each receives a valid citation, and no invented citation
  requirement for a property whose contract omits it;
- proof that single-integer preparation creates no run, comparison, coverage,
  source, citation, acceptance, staging, or release row;
- unique stable template ids, bounded field kinds, visible custom exits, and
  no duplicate fixed vocabulary within a template;
- prime-index roles, directionality, preview, and active-number role selection
  without any claim of mathematical verification;
- custom connection, constellation, and profile parity with the existing draft
  capabilities;
- source search, selection, creation, citation attachment, source/capture
  distinction, and public-safe visibility by object kind;
- id suggestion, explicit edit, collision refusal, and no hidden suffix;
- clean cancel, dirty discard refusal, confirmed discard, saved-draft exit,
  and unchanged revision lifecycle;
- no automatic pairwise, reciprocal, transitive, property, profile,
  constellation, publication, or coverage creation.

complete repository proof:

```text
./scripts/check.sh
python3 ~/.codex/skills/manage-project-docs/scripts/check_docset.py . --require PROJECT_BRIEF.md --require CONTRACTS.md --require DECISIONS.md --require SCHEMA.md --review-claims
```

rendered native proof uses a disposable fictional ledger and covers:

- default reading mode with no composer open;
- kind and template selection;
- a locally prepared property witness and a refused nonmember;
- the prime-index template with the active number assigned once as `index` and
  once as `prime`;
- a custom connection with custom roles and register;
- a synchronistic constellation with at least four member rows;
- a sourced profile and existing-source search;
- inline source creation and the post-save support state;
- unsaved-change discard confirmation;
- ordinary owner size, the declared `1060×700` minimum, and enlarged text or
  `200%` display scale;
- keyboard-only traversal, visible focus, readable names and help, wrapped
  long labels, and absence of document-wide horizontal overflow.

owner-visible review on the actual compositor remains distinct from automated
view-model proof and disposable x11 rendering. no proof opens or copies the
owner ledger.

## done when

- the ordinary right rail shows selected evidence, notes, revision state, and
  valid lifecycle actions with one `+ new` entry rather than five permanent
  creation expanders;
- choosing property, connection, constellation, or profile reveals only the
  relevant template choices and fields;
- no ordinary property-authoring path asks the owner to type a property slug,
  qualifier json, witness kind, witness payload, or database source id;
- all seventeen current property definitions can prepare their existing exact
  evidence shape through typed fields or existing domain computation, and a
  failed positive check writes no draft;
- manual acceptance obeys the exact property's existing
  `externalCitationRequired` value, including heegner, rather than a hard-coded
  friedman-only branch;
- preparing a single manual property draft creates no run or coverage and
  retains manual origin;
- prime index / rank consistently uses the code-owned roles `index` and
  `prime`, visible directionality, and generated draft wording without
  claiming that the template verified the mathematics;
- every suggested open vocabulary has a deliberate custom exit and persists
  the owner's exact chosen text;
- constellations use add/remove member rows rather than a pipe-delimited text
  protocol while preserving roles, optional member notes, distinct canonical
  integers, and no pairwise inference;
- existing sources can be found by human-readable identity; creating and
  attaching a source remain separate, accurately reported operations;
- stable id proposals are visible and editable, collisions preserve the
  entered composer state, and no hidden suffix is invented;
- closing dirty unsaved work requires an explicit discard; leaving a saved
  draft never withdraws or deletes it;
- existing creation, revision, citation, acceptance, withdrawal, staging,
  holding, traversal, publication silence, and public-boundary proofs remain
  green;
- the current palette, center field, rails, global type system, schema,
  property meanings, public runtime, and deployment path remain unchanged;
- focused tests, complete validation, documentation continuity, formatting,
  direct diff review, rendered native inspection, and owner-visible comfort
  review are reported at their actual proof boundaries.

## risks and unknowns

- the current property evidence contract json names witness kinds and some
  qualifiers but is not a complete form schema. the authoring adapter must be
  explicit code beside the existing semantic registry rather than pretending
  the json can safely generate every field by reflection.
- the fifteen evaluators were designed for bounded population work. calling
  one over a single integer is semantically sound for witness preparation, but
  implementation must prove that it remains bounded and does not manufacture
  run or coverage history.
- correcting heegner citation enforcement may refuse an uncited manual heegner
  draft that the current hard-coded branch would accept. that stricter outcome
  is required by the already accepted property evidence contract; owner-ledger
  contents remain outside implementation proof.
- a template id is intentionally not persisted. later revision of an authored
  connection, constellation, or profile therefore reopens in its custom typed
  editor unless its durable stored fields independently determine a safe view.
  persistence of template identity would require a later migration and
  lifecycle decision.
- generated ids improve consistency but can suggest more inevitability than
  they deserve. keeping the proposal visible and editable, and refusing
  collisions without a secret suffix, preserves owner control.
- searchable source selection needs enough information to disambiguate similar
  titles without exposing private notes or capture internals in a compact
  result row.
- the initial catalogue may quickly reveal a recurring relation shape beyond
  prime index. that is expected evidence for a later code change, not a reason
  to introduce runtime template authoring now.
- removing permanent forms returns visual quiet but does not by itself give the
  center field the glossololary-like distribution of attention discussed for
  the later relational-room slice.

## open questions

none block review of this draft. owner acceptance would select the one-door
composer, code-owned/nonpersisted template boundary, complete current-property
evidence adapters, exact initial authored-object catalogue, suggested-
vocabulary custom exits, visible id proposals, source-selection behavior,
honest save/support sequence, and deferral of the broader relational-room
redesign.

microcopy and spacing may be refined through matched rendered passes when the
meaning, catalogue, lifecycle, and scope above remain unchanged.

## rollback

- revert the bounded domain adapter, application descriptions, source query,
  desktop composer, tests, and documentation diff;
- because there is no migration, existing ledgers and records require no data
  rollback;
- drafts deliberately created during disposable proof are confined to
  disposable fixtures;
- rollback must not delete owner drafts, rewrite accepted history, or treat an
  old template catalogue as a database downgrade;
- there is no public, provider, or deployment rollback because this slice
  authorizes no public, provider, or deployment action.

## authorization boundary

owner acceptance of this exact spec would authorize the bounded local
implementation and verification described above: the code-owned catalogue,
property-evidence authoring adapters, source summary query, contextual avalonia
composer, id proposals, focused tests, disposable renders, and documentation
reconciliation.

acceptance would not authorize a schema migration; new mathematical or
epistemic truth; new property or evidence definitions; owner-ledger access;
provider or network calls; discord or correspondence work; public artifact or
web changes; commit; push; publication; deployment; repository-visibility
change; or the later relational-room redesign.
