# Plan: Refactor MVP Structure

**ID:** `refactor-mvp-structure`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Remove prototype structure that should not remain in the MVP.

**Description:** Refactor naming, module boundaries, state ownership, and dependency wiring without changing behaviour.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Summary

After the architecture consolidation, audit the delivered code for prototype leftovers and structural debt. This plan removes the proven-dead API surface deferred from that audit, renames the `--beats` SCSS custom property to `--__beats`, and aligns the `$APP` knowledge with the result — without changing behaviour. The proven Tone scheduling model (timeline, window firing, Draw UI sync) is preserved exactly. The deferred dependency-wiring remedy (explicit entry-point graph construction, Tone transport injection) and consolidation of the duplicated sounding-sync transitions are deferred beyond this plan with rationale in Decisions: both reopen proven wiring/scheduling boundaries for no MVP consumer benefit.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the refactored MVP structure.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Remove dead prototype code found by the audit (`shouldTrigger`, Transport `goTo`/`isLooping`/`onSkip`, `TIMELINE_NUM_TRAILING_MEASURES`).
- Rename the `--beats` SCSS custom property to `--__beats` (producer, stylesheet, and focused test together).
- Align `$APP` knowledge with the refactored surface and record the deferred remedies accurately.
- Preserve the proven Tone.js scheduling model exactly; dependency-wiring remedy and duplicated-transition consolidation are deferred (Decisions).

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Consolidate Application Architecture (DONE) — boundaries and sanctioned seams are defined there; this plan executes the structural cleanup within them.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Consolidate Application Architecture (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`
- Plan: Port Studio Service Layer (DONE) — `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Delegating Work — `$DOMAINS/work/workflows/delegating-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (deferred unused API surface and D2 remedy are audit starting points)
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md` (`--beats` custom-property reference)
- ADR: Metro One Musical Service Layer — `$APP/knowledge/adr/musical-service-layer.md`
- ADR: Metro One Tone.js Playback Services — `$APP/knowledge/adr/tonejs.md` (stale `AudioProof` references)

## Items:

| Iteration                                          | Status  |
| -------------------------------------------------- | ------- |
| Iteration: Remove Dead API Surface                 | `READY` |
| Iteration: Rename BeatSpaces Custom Property       | `READY` |
| Iteration: Align Knowledge With Refactored Surface | `READY` |

### Iteration: Remove Dead API Surface

**Id:** `remove-dead-api-surface`

**Status:** `READY`

**Purpose:** Remove the proven-dead Transport and Timeline API surface deferred from the architecture consolidation, without changing playback behaviour.

**Description:** Delete `shouldTrigger` (function, private file, and barrel export), Transport `goTo`/`isLooping`/`onSkip` (type, implementation, and the test-only `skipListeners` plumbing), and `TIMELINE_NUM_TRAILING_MEASURES` (constant and barrel export). No scheduling, loop-window, tempo, or signature-sync logic changes; the private `jumpToTime` helper and the internal loop signal stay for their existing production callers.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/remove-dead-api-surface.md`

**Changes:**

- `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts` — delete the file (its only other reference is the barrel export below; the scheduler fires by quarter-window comparison in `createTransportService.ts`, not via `shouldTrigger`).
- `$APP/src/app/audio/services/Transport/index.ts` — remove the `shouldTrigger` barrel export.
- `$APP/src/app/audio/services/Transport/types.ts` — remove `isLooping`, `goTo`, and `onSkip` from `TransportService`.
- `$APP/src/app/audio/services/Transport/createTransportService.ts` — remove the `goTo`, `isLooping`, and `onSkip` implementations and their service-object entries; remove the `skipListeners` set and its notification in `handleLoopStart`. Leave `jumpToTime`, `rewind`, `stop`, `start`, the loop signal, and `setLoopOn` otherwise unchanged.
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts` — minimal edits only, required by the `onSkip` removal: drop the `onSkip` registrations and `skippedTimes` assertions from the two loop-start cases and drop "emits skip listeners" from the first case title. Keep the loop-count, sounding-signature, and schedule-reset assertions unchanged. No other test changes (test consolidation is owned by Plan: Consolidate MVP Test Coverage).
- `$APP/src/app/audio/services/Timeline/constants.ts` — remove `TIMELINE_NUM_TRAILING_MEASURES` (keep `TIMELINE_NUM_PRE_ROLL_MEASURES`).
- `$APP/src/app/audio/services/Timeline/index.ts` — remove `TIMELINE_NUM_TRAILING_MEASURES` from the barrel export.

**Dependencies:**

- None.

#### Commits:

| ID                                | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| --------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `remove-dead-transport-api`       | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |
| `remove-unused-timeline-constant` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `remove-dead-transport-api`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(transport): Remove dead Transport API surface.

- Remove `shouldTrigger` file and barrel export.
- Remove `goTo`, `isLooping`, and test-only `onSkip`.
- Drop `skipListeners` plumbing from loop-start handling.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (lint including type-check, build, full test suite); behaviour unchanged.
- Grep of `$APP/src` for `shouldTrigger`, `goTo`, `isLooping`, and `onSkip` returns no hits.

##### Commit: `remove-unused-timeline-constant`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(timeline): Remove unused `TIMELINE_NUM_TRAILING_MEASURES`.

- Keep `TIMELINE_NUM_PRE_ROLL_MEASURES`; post-roll stays one end measure.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (lint including type-check, build, full test suite); behaviour unchanged.
- Grep of `$APP/src` for `TIMELINE_NUM_TRAILING_MEASURES` returns no hits.

### Iteration: Rename BeatSpaces Custom Property

**Id:** `rename-beats-custom-property`

**Status:** `READY`

**Purpose:** Align the internal BeatSpaces custom property with the SCSS conventions-required `--__` prefix, per the milestone follow-up.

**Description:** Rename `--beats` to `--__beats` in the producer, the stylesheet consumer, and the focused test assertion together, so the rendered beat-number sizing is unchanged.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/rename-beats-custom-property.md`

**Changes:**

- `$APP/src/app/flash/BeatSpaces.tsx` — set `'--__beats'` instead of `'--beats'` in the list `style` object; keep the same style-object shape and component structure.
- `$APP/src/app/flash/BeatSpaces.module.scss` — consume `var(--__beats, 4)` instead of `var(--beats, 4)`.
- `$APP/src/app/flash/BeatSpaces.test.tsx` — update the custom-property case title and the `getPropertyValue('--__beats')` assertion; expectations otherwise unchanged.

**Dependencies:**

- None.

#### Commits:

| ID                             | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ------------------------------ | ---------------------------------- | -------- | ------- | ---------- |
| `rename-beats-custom-property` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `rename-beats-custom-property`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
rename(flash): Rename `--beats` custom property to `--__beats`.

- Set `--__beats` in `BeatSpaces` and consume it in `BeatSpaces.module.scss`.
- Update the beat-count custom-property assertion in `BeatSpaces.test.tsx`.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (lint including type-check, build, full test suite); behaviour unchanged.
- Grep of `$APP/src` for the exact `--beats` property returns no hits; `--__beats` occurs only in the producer, stylesheet, and focused test.

### Iteration: Align Knowledge With Refactored Surface

**Id:** `align-knowledge-with-refactored-surface`

**Status:** `READY`

**Purpose:** Make the `$APP` knowledge describe the post-refactor surface and record the sanctioned/deferred seams accurately.

**Description:** Documentation-only alignment: rename the `--beats` references, remove the stale `AudioProof` references (no such component exists in `src`), update the D1 deferral destination now that this plan does not take the wiring remedy, and correct the D4 loop-window call-site description to match the code. No code changes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/align-knowledge-with-refactored-surface.md`

**Changes:**

- `$APP/knowledge/design/components.md` — BeatSpaces entry: `--beats` becomes `--__beats`.
- `$APP/knowledge/design/ux-mvp.md` — Flash sizing line: `var(--beats, 4)` becomes `var(--__beats, 4)`.
- `$APP/knowledge/adr/tonejs.md` — remove the `AudioProof` sentence from Context and the `AudioProof` consequence bullet. No other ADR rewrite in this plan (final knowledge is owned by Plan: Update MVP Knowledge).
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — D1: the wiring remedy is no longer deferred to this plan; state it remains deferred to library extraction / post-MVP entry-point construction, with the sanctioned MVP composition unchanged. D4: correct the loop-window call sites to `start()` and the `loopCount` effect (`jumpToTime` refreshes the sounding snapshot without applying the window). Other debt items unchanged.
- `$APP/knowledge/design/musical-service-layer.md` and `$APP/knowledge/design/overview.md` — verify by grep that no `shouldTrigger`/`goTo`/`isLooping`/`onSkip`/`TIMELINE_NUM_TRAILING_MEASURES`/`AudioProof`/exact-`--beats` references remain; no edit expected (the sanctioned `CurrentMeasure` entries stay as-is).

**Dependencies:**

- Iteration: Remove Dead API Surface `remove-dead-api-surface`
- Iteration: Rename BeatSpaces Custom Property `rename-beats-custom-property`

#### Commits:

| ID                                        | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ----------------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `align-knowledge-with-refactored-surface` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `align-knowledge-with-refactored-surface`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Align knowledge with refactored MVP surface.

- Rename `--beats` references to `--__beats` in component and UX design.
- Remove stale `AudioProof` references from Tone.js ADR.
- Point D1 remedy deferral beyond this plan; correct D4 call sites.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (lint including type-check, build, full test suite); behaviour unchanged (documentation only).
- Grep of `$APP/knowledge` for `AudioProof` and the exact `--beats` property returns no hits; the D1 bullet no longer claims the remedy is deferred to this plan.

## Work

### Next

Delegate iterations in dependency order: `remove-dead-api-surface`, then `rename-beats-custom-property`, then `align-knowledge-with-refactored-surface` (all `READY`).

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`) after every iteration; behaviour must not change.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — refactoring preserves behaviour and test outcomes; the Tone scheduling model (timeline, window firing, loop, Draw sync) is explicitly preserved.
- **Test consolidation** — owned by Plan: Consolidate MVP Test Coverage (tests may be moved/renamed only as needed to follow moved code).
- **Cleanup polish** (scripts, docs links, temporary files) — owned by Plan: Complete MVP Cleanup.

### Evidence

- Dead prototype code and unused exports identified by the audit are removed (or explicitly sanctioned with rationale).
- Grep of `$APP/src` returns no hits for the removed symbols; the renamed `--__beats` property occurs only in its producer, stylesheet, and focused test.
- Grep of `$APP/knowledge` returns no `AudioProof` or exact-`--beats` references, and D1 no longer claims its remedy is deferred to this plan.
- Package lint, type-check, tests, and build pass for `$APP` with behaviour unchanged.

### Findings

- The architecture audit deferred unused API surface to this plan: `shouldTrigger` barrel export, Transport `goTo`/`isLooping` (no production consumer) and test-only `onSkip`, unused `TIMELINE_NUM_TRAILING_MEASURES`. The refinement audit must re-verify each against current consumers before removal.
- Debt item D2's remedy (explicit entry-point graph construction, Tone transport injection) was deferred to this plan by the architecture consolidation; refinement must scope whether it belongs here or stays deferred with rationale.
- The milestone follow-up to rename the `--beats` SCSS custom property to the conventions-required `--__beats` prefix (production style + test assertion) is a candidate structural cleanup for this plan.
- Audit: `shouldTrigger` is wholly dead, not merely an unused barrel export — only its definition (`$APP/src/app/audio/services/Transport/private/shouldTrigger.ts:4`) and the barrel (`$APP/src/app/audio/services/Transport/index.ts:13`) match in `$APP/src`; the scheduler fires by quarter-window comparison (`createTransportService.ts:259-283`) and never calls it. Removal deletes the private file.
- Audit: Transport `goTo` (`types.ts:33`, `createTransportService.ts:123-127`, returned at `:378`) and `isLooping` (`types.ts:27`, `createTransportService.ts:372`) have no `.goTo(`/`.isLooping(` consumers in `$APP/src`; the private `jumpToTime` (wrapped only by `goTo`) stays for `rewind`/`stop`, and the internal loop signal stays for `setLoopOn`/loop handling.
- Audit: Transport `onSkip` (`types.ts:37`, `createTransportService.ts:175-181`, `skipListeners` at `:49`, notified at `:324-326`) is test-only — its only consumers are `createTransportService.test.ts:451` and `:489`. Removing the surface and plumbing keeps the loop-count, signature, and schedule-reset assertions in those cases.
- Audit: `TIMELINE_NUM_TRAILING_MEASURES` (`$APP/src/app/audio/services/Timeline/constants.ts:1`, barrel at `$APP/src/app/audio/services/Timeline/index.ts:9`) has no consumer; `TIMELINE_NUM_PRE_ROLL_MEASURES` is used (`makePreRollMeasures.ts:5`), and post-roll is a single end measure hardcoded in `makePostRollMeasures.ts:9`, so the constant (value 10) describes nothing current.
- Audit: `CurrentMeasure` is consumer-less in production (the singleton at `$APP/src/app/audio/services/CurrentMeasure/index.ts:8` is its only `src` hit) but was explicitly sanctioned consumer-less by the architecture consolidation (`$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` D6 decision: a correct-by-construction selector for future measure-level display). Sanctioned, not removed (Decisions).
- Audit: there is no `AudioProof` component in `$APP/src` (zero hits); the only references are stale knowledge at `$APP/knowledge/adr/tonejs.md:17` and `:35`. No code-removal iteration is needed — knowledge alignment only.
- Audit: `--beats` occurs only at `$APP/src/app/flash/BeatSpaces.tsx:26`, `$APP/src/app/flash/BeatSpaces.module.scss:18`, and `$APP/src/app/flash/BeatSpaces.test.tsx:137,144`, plus knowledge at `$APP/knowledge/design/components.md:47` and `$APP/knowledge/design/ux-mvp.md:38`. Producer, consumer, and assertion rename together.
- Audit (wiring debt): the remedy deferred from the architecture consolidation is current debt D1 in `$APP/knowledge/design/workarounds-and-technical-debt.md:47` (renumbered from D2 when architecture debt was retired) — explicit entry-point graph construction plus Tone transport injection into `createTransportService`. Evidence of current wiring: import-time singletons and seeding (`$APP/src/app/audio/services/Song/index.ts:44-46`, `$APP/src/app/audio/services/Transport/index.ts:21-29`), direct singleton imports by production consumers (`$APP/src/app/screens/VisualizationScreen.tsx:5-6`, `$APP/src/app/settings/SettingsForm.tsx:5-8`), and sanctioned Tone access at `createTransportService.ts:32` (`getTransport()`), `:201,317` (`getDraw()`), and `$APP/src/app/audio/services/Tone/createToneService.ts:13`. `createTransportService(` has one production construction site (`Transport/index.ts:22`) and eight test construction sites in `createTransportService.test.ts` plus one in `createMetronomeService.test.ts:89`.
- Audit (duplicated transitions): sounding-timeline refresh assignments repeat at `createTransportService.ts:51,68,105,131,293`; signature pushes use three patterns — deduped `syncSignature` (`:54-61`), reset-then-sync (`:72-73`, `:138-139`), and direct `setSignature` with manual tracker reset (`:114`, `:311`); `applyLoopWindow` (`:81-96`) is called only from `start()` (`:143`) and the `loopCount` effect (`:345`) — `jumpToTime` (`:104-117`) refreshes the snapshot without applying the window, contrary to one clause of debt D4 (`workarounds-and-technical-debt.md:50`). Consolidation deferred (Decisions).
- Audit (observed, deferred): some barrel re-exports have no barrel consumer while the constants stay used via sanctioned leaf deep imports (for example `TRANSPORT_BEAT_OFFSET`, imported from `Transport/constants` by Timeline private builders; the `PRE_ROLL` SongParts constant family; the unused `getDrawMock` test-helper export at `$APP/src/test/helpers/transport/transportMock.ts:27`). Public-surface pruning belongs with the deferred library-extraction surface design (D1) and test consolidation, not this plan (Decisions).

### Decisions

- **Remove dead Transport/Timeline surface** — `shouldTrigger` (file and barrel), Transport `goTo`/`isLooping`/`onSkip` (plus `skipListeners` plumbing and the minimal loop-start test edits), and `TIMELINE_NUM_TRAILING_MEASURES` are removed in iteration `remove-dead-api-surface`. Each has provably no production consumer (Findings); `jumpToTime`, the loop signal, and pre-roll/post-roll construction are untouched.
- **Sanction `CurrentMeasure`** — kept consumer-less by design per the architecture consolidation D6 decision (a correct-by-construction selector over the sounding snapshot for future measure-level display). No code change in this plan; only a future consumer adoption is a follow-up.
- **`AudioProof` needs no code removal** — the component is already absent from `$APP/src`; iteration `align-knowledge-with-refactored-surface` removes only its stale Tone.js ADR references.
- **Rename `--beats` to `--__beats`** — in scope as its own iteration (`rename-beats-custom-property`): producer, stylesheet, and focused test rename together, so sizing behaviour is unchanged.
- **Defer the D1 wiring remedy beyond this plan** — explicit entry-point graph construction and Tone transport injection stay deferred to library extraction / post-MVP construction. Rationale: the remedy touches all ten service `index.ts` compositions, the app entry/providers, both direct-singleton production consumers, and nine test construction sites; it puts the W1 `timeSignature = 1` ordering and `createRoot` ownership at risk in the proven scheduling factory; and no MVP consumer needs it (non-Tone dependencies are already factory-injected and Tone is doubled in tests). A transport-only injection slice would be inconsistent (`getDraw()` and the Tone service would remain global) while churning Transport tests ahead of the test-consolidation plan. The knowledge iteration updates the D1 bullet so it no longer claims this plan owns the remedy.
- **Defer duplicated-transition consolidation** — the three sounding-signature push patterns are semantically distinct at the proven sync boundaries (deduped vs forced re-push after a timeline refresh), and extracting the repeated sounding-timeline refresh alone saves little while reopening W1–W5-sensitive code this plan must preserve exactly. Revisit together with the deferred D1 Transport wiring work, when the factory is opened anyway; debt D4 stays recorded (with its call-site description corrected by the knowledge iteration).
- **Defer public barrel-surface pruning** — barrel re-exports whose constants remain used via sanctioned leaf deep imports, and the unused `getDrawMock` test-helper export, are left for the library-extraction surface design and Plan: Consolidate MVP Test Coverage respectively. This plan removes only symbols with no internal or external consumer.

### Knowledge to Update

- `$APP/knowledge/design/components.md` — `--beats` becomes `--__beats` in the BeatSpaces entry.
- `$APP/knowledge/design/ux-mvp.md` — Flash sizing line uses `var(--__beats, 4)`.
- `$APP/knowledge/adr/tonejs.md` — remove the stale `AudioProof` references (component absent from `src`).
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — D1 deferral destination corrected (remedy deferred beyond this plan); D4 loop-window call sites corrected. No debt item is retired by this plan: D1 and D4 remain open by decision.

### Follow Ups

- **Consolidate MVP Test Coverage** — runs against the refactored structure.
- **Library extraction / post-MVP construction** — explicit entry-point graph construction and Tone transport injection (debt D1), duplicated sounding-sync/loop-window transition consolidation (debt D4), and public barrel-surface design (including the deferred wiring observations in Findings).
- **`CurrentMeasure` consumer adoption** — when a measure-level display consumer lands, route it through the sanctioned consumer-less selector instead of re-deriving measure state in the screen.

### Feedback

- None.
