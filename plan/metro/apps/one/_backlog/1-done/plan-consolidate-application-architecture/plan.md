# Plan: Consolidate Application Architecture

**ID:** `consolidate-application-architecture`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Stabilise the application architecture after the MVP surfaces exist.

**Description:** Ensure screens, overlays, services, and components have clear ownership and dependencies after the Flash MVP, settings, and the ported musical service layer landed.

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

Audit the delivered application (screens, settings overlay, Flash, and the ported musical services) for boundary clarity and accidental cross-layer dependencies, remove or explicitly sanction the accidental ones, and align the design knowledge with the resulting ownership model. Behaviour must not change.

The refinement audit confirmed D1, D6, and D8 as real seams to remove, D2 and the Tone-access/`timeSignature` duplication as sanctioned MVP composition to document as-is, and two further false dependencies (`Metronome` declaring an unused `tempoService`, and `VisualizationScreen` duplicating `metronomeService.currentBeat`). Four iterations follow: unify sounding ownership in `Transport`, move pure time helpers into the music-time core, remove the false `Metronome`/screen dependencies, then align the knowledge.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated application architecture.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Define screen, overlay, and service boundaries explicitly.
- Remove accidental cross-layer dependencies found by the audit (for example the `time/` ↔ `services/Timeline` lookup cycle and `makeMeasures` importing from the Signature service; SettingsForm writing the sounding store directly).
- Make `CurrentMeasure` read Transport's sounding snapshot instead of the live Timeline memo, and remove the false `Metronome` `tempoService` dependency and the screen's duplicate current-beat derivation.
- Verify and align `knowledge/design/overview.md` and `knowledge/design/components.md` with the resulting boundaries.
- Verify `knowledge/adr/application.md` against the final ownership model.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- All Phase 1–3 capability plans (DONE), including Plan: Port Studio Service Layer and Plan: Update Flash Knowledge.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Port Studio Service Layer (DONE) — `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`
- Plan: Update Flash Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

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
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (debt items D1, D2, D6, D8 are audit starting points)
- Design: Metro One Application Structure — `$APP/knowledge/design/overview.md`
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- ADR: Metro One Musical Service Layer — `$APP/knowledge/adr/musical-service-layer.md`
- ADR: Metro One Application — `$APP/knowledge/adr/application.md`

## Items:

| Iteration                                                  | Status |
| ---------------------------------------------------------- | ------ |
| Iteration: Unify Sounding-Signature Ownership in Transport | `DONE` |
| Iteration: Move Pure Time Helpers to the Music-Time Core   | `DONE` |
| Iteration: Remove False Metronome Dependencies             | `DONE` |
| Iteration: Align Architecture Knowledge                    | `DONE` |

### Iteration: Unify Sounding-Signature Ownership in Transport

**Id:** `unify-sounding-signature-ownership`

**Status:** `DONE`

**Purpose:** Make `Transport` the only production writer of the sounding signature and the only timeline `CurrentMeasure` reads, resolving D1 and D6 without changing stopped/playing edit behaviour.

**Description:** Add a guarded sounding-sync operation and a read-only sounding-timeline accessor to `Transport`; route stopped `SettingsForm` edits through that operation instead of writing `signatureService` directly; give `Song` a configured-signature read accessor so `SettingsForm` no longer reads `SongParts` directly; and switch `CurrentMeasure` from the live Timeline memo to the sounding snapshot. Sounding signature and snapshot then refresh only at `Transport` boundaries (stopped sync, `start()`, `jumpToTime`, measure entry, `loopStart`), never mid-measure during playback.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/unify-sounding-signature-ownership.md`

**Changes:**

- `$APP/src/app/audio/services/Transport/types.ts` — add `syncSoundingSignature: () => void` and `soundingTimeline: Accessor<TimelineTrack>` to `TransportService` (import `TimelineTrack` type from `$APP/src/app/audio/types`).
- `$APP/src/app/audio/services/Transport/createTransportService.ts` — implement `syncSoundingSignature` by reusing the `start()` boundary sequence (refresh the private sounding snapshot from `timelineService.createTimelineTrack()`, reset `lastSyncedMeasureIndex`, push the measure at the current `time()` through `syncSignature`), guarded to a no-op while `isPlaying()`; expose `soundingTimeline` as a read accessor over the private snapshot and return both in the service object. No Tone transport, loop-window, or scheduling behaviour changes.
- `$APP/src/app/audio/services/CurrentMeasure/types.ts` — replace the `TimelineService` dependency with `Pick<TransportService, 'time' | 'loopCount' | 'soundingTimeline'>`; drop the `Timeline` type import.
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts` — remove the `timelineService` dependency; `currentMeasure()` and `preRollCount()` read `transportService.soundingTimeline()` instead of `timelineService.createTimelineTrack()`. Keep the existing `findMeasure` import from `../Timeline` in this iteration; the music-time-core iteration moves it.
- `$APP/src/app/audio/services/CurrentMeasure/index.ts` — compose the singleton from `transportService` only; remove the `timelineService` import.
- `$APP/src/app/audio/services/Song/types.ts` and `$APP/src/app/audio/services/Song/createSongService.ts` — add `getPartSignature(partId): FooSignature`, implemented via the injected `songPartsService.getPart(partId).signature` with the `DEFAULT_SIGNATURE` fallback (add `DEFAULT_SIGNATURE` to the existing `../Signature/constants` import in the factory). This returns exactly the configured signature `SettingsForm` currently derives, including the 4/4 fallback for a missing or unsigned part.
- `$APP/src/app/settings/SettingsForm.tsx` — `configuredSignature()` delegates to `songService.getPartSignature(DEFAULT_PART_ID)`; `updateConfiguredSignature` calls `songService.updatePartSignature(...)` then `transportService.syncSoundingSignature()`; remove the `signatureService.setSignature` write, the `isPlaying()` read, and the `songPartsService` import (keep `DEFAULT_PART_ID`, sourced from `../audio/services/SongParts/constants`, and keep the supported-signature constants used for validation and the beat-unit options).
- Tests (behaviour parity is already pinned; update harnesses only where dependency shapes change, and add the cases below):
  - `$APP/src/app/audio/services/Transport/createTransportService.test.ts` — add `syncSoundingSignature` cases: a signature edit while stopped pushes the new first-measure signature and sounding timeline; the same edit while playing leaves the sounding signature and snapshot unchanged until the `loopStart` handler fires (reuse the existing queued-edit harness patterns).
  - `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` — rework the harness around a transport double exposing `time`, `loopCount`, and `soundingTimeline`; add the D6 pin: after a configured edit changes the live timeline, `currentMeasure()?.signature` still returns the sounding measure's signature and `preRollCount()` returns the sounding offset.
  - `$APP/src/app/audio/services/Song/createSongService.test.ts` — add `getPartSignature` cases: hit returns the part signature; missing part and unsigned part return the default signature.
  - `$APP/src/app/settings/SettingsForm.test.tsx` — no expectation changes: the stopped cases (sounding follows immediately) and playing cases (configured only, sounding unchanged until the loop) must pass unchanged against the new write path. Test-only store resets (`signatureService.setSignature`, `songPartsService.parts()` in the test helper) are sanctioned test code and stay.

**Dependencies:**

- None.

#### Commits:

| ID                                   | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------------------ | ---------------------------------- | -------- | --------- | ----------- |
| `unify-sounding-signature-ownership` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `8b16b9d` | `COMMITTED` |

##### Commit: `unify-sounding-signature-ownership`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(metro-one): Unify sounding-signature ownership in Transport.

- Add Transport `syncSoundingSignature` and `soundingTimeline` snapshot access.
- Route stopped Settings edits and `CurrentMeasure` through the sounding snapshot.
- Add Song `getPartSignature`; Settings no longer writes the sounding store directly.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, full test suite).
- Production grep: `signatureService.setSignature` occurs only in `createTransportService.ts` (test files excluded); `SettingsForm.tsx` imports neither the sounding-store writer nor `songPartsService`.
- Stopped-edit and queued-edit-while-playing outcomes are unchanged (existing `SettingsForm`, `Transport`, and `VisualizationScreen` cases pass).

### Iteration: Move Pure Time Helpers to the Music-Time Core

**Id:** `move-pure-time-helpers-to-time-core`

**Status:** `DONE`

**Purpose:** Break the `time/` ↔ `Timeline`/`Signature` folder cycle (D8) by moving every pure function over musical-time data into `$APP/src/app/audio/time/`, so `time/` imports only musical-time types and its own modules.

**Description:** Relocate `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`, `TimelineError` (keep the filename spelling; renaming is successor cleanup), `getLoopWindow` (with its `LoopWindow` type), and `getBeatsFromSignature` from the `Timeline` and `Signature` service folders into `audio/time/`, repoint all production and test importers, and remove the moved helpers from the `Timeline` and `Signature` barrel exports. `services/Timeline/` then contains only the reactive memo service and its private measure builders. Pure-helper relocation only: no formula, signature, or behaviour changes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/move-pure-time-helpers-to-time-core.md`

**Changes:**

- Move files (contents unchanged except import paths relative to the new folder):
  - `$APP/src/app/audio/services/Timeline/findMeasure.ts` → `$APP/src/app/audio/time/findMeasure.ts`
  - `$APP/src/app/audio/services/Timeline/findFirstMeasure.ts` → `$APP/src/app/audio/time/findFirstMeasure.ts`
  - `$APP/src/app/audio/services/Timeline/findMeasureByToneBeat.ts` → `$APP/src/app/audio/time/findMeasureByToneBeat.ts`
  - `$APP/src/app/audio/services/Timeline/TimeLineError.ts` → `$APP/src/app/audio/time/TimeLineError.ts`
  - `$APP/src/app/audio/services/Timeline/private/getLoopWindow.ts` → `$APP/src/app/audio/time/getLoopWindow.ts`
  - `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts` → `$APP/src/app/audio/time/getBeatsFromSignature.ts`
- Repoint production importers:
  - `$APP/src/app/audio/time/utils.ts` — import the four Timeline-origin helpers from `./` siblings instead of `../services/Timeline/...`.
  - `$APP/src/app/audio/services/Transport/createTransportService.ts` — replace the `../Timeline` barrel import with leaf imports from `../../time/findFirstMeasure`, `../../time/findMeasure`, and `../../time/getLoopWindow`; `Transport` then has no runtime import from the `Timeline` service (the injected `TimelineService` type dependency in `types.ts` stays).
  - `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts` — import `findMeasure` from `../../time/findMeasure` instead of the `Timeline` barrel.
  - `$APP/src/app/audio/services/Timeline/private/makeMeasures.ts` and `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts` — import `getBeatsFromSignature` from `../../../time/getBeatsFromSignature`.
  - `$APP/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts` — import `getBeatsFromSignature` from `../../../time/getBeatsFromSignature`.
  - `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` — import `createTransportSchedule` from the leaf `../Transport/createTransportSchedule` instead of the side-effectful `../Transport` barrel (the `Transport` index re-export stays for existing consumers).
- Remove barrel re-exports of moved helpers: `$APP/src/app/audio/services/Timeline/index.ts` (find helpers, `TimelineError`, `getLoopWindow`/`LoopWindow`) and `$APP/src/app/audio/services/Signature/index.ts` (`getBeatsFromSignature`). Sanctioned leaf-constant deep imports stay as-is (`Signature/constants`, `SongParts/constants`, `Transport/constants` `TRANSPORT_BEAT_OFFSET`).
- Tests follow the moves with no expectation changes: `$APP/src/app/audio/time/utils.test.ts` (`TimelineError` from `./TimeLineError`); move `$APP/src/app/audio/services/Signature/getBeatsFromSignature.test.ts` to `$APP/src/app/audio/time/getBeatsFromSignature.test.ts`; `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts` imports `getLoopWindow` from the time core. Any other test importing a moved helper via a barrel is repointed the same way.

**Dependencies:**

- Iteration: Unify Sounding-Signature Ownership in Transport `unify-sounding-signature-ownership` (it touches the same `Transport` and `CurrentMeasure` files and temporarily keeps the `Timeline` `findMeasure` import this iteration removes).

#### Commits:

| ID                                    | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `move-pure-time-helpers-to-time-core` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `060c153` | `COMMITTED` |

##### Commit: `move-pure-time-helpers-to-time-core`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(metro-one): Move pure time helpers into the music-time core.

- Move `findMeasure*` helpers, `TimelineError`, and `getLoopWindow` to `audio/time`.
- Move `getBeatsFromSignature` to `audio/time`; remove moved barrel re-exports.
- Point Transport and Metronome factories at leaf modules, not peer barrels.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, full test suite).
- Production grep: no file under `$APP/src/app/audio/time/` imports from `services/`; no production file imports `getBeatsFromSignature` from `Signature`; neither `createTransportService.ts` nor `createMetronomeService.ts` imports a peer service barrel.
- All pre-existing time-conversion, timeline, transport, and navigation tests pass with unchanged expectations.

### Iteration: Remove False Metronome Dependencies

**Id:** `remove-false-metronome-dependencies`

**Status:** `DONE`

**Purpose:** Remove two false dependency claims on the playback facade: `Metronome`'s declared-but-unused `tempoService` dependency, and `VisualizationScreen`'s duplicate current-beat derivation from `Transport.time()`.

**Description:** Drop `tempoService` from the `Metronome` dependency type and singleton composition (`Transport` remains the sole tempo-to-Tone writer; `Metronome` never reads tempo). Align `metronomeService.currentBeat` with the screen's capped derivation (beat 1 in pre-roll, otherwise `beat + 1` capped at the sounding numerator) and have `VisualizationScreen` consume it, dropping its `transportService` import and local derivation. Beat count still derives from the sounding signature in the screen.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/remove-false-metronome-dependencies.md`

**Changes:**

- `$APP/src/app/audio/services/Metronome/types.ts` — remove the `TempoService` import and the `tempoService` field from `MetronomeServiceDependencies`.
- `$APP/src/app/audio/services/Metronome/index.ts` — remove the `tempoService` import and composition entry. (`createMetronomeService.ts` already does not destructure `tempoService`; no change needed there for the dependency removal.)
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` — cap `currentBeat` at `signatureService.num()`: pre-roll (`time().measure < 0`) still returns 1, otherwise `Math.min(time.beat + 1, signatureService.num())`, matching the screen derivation being retired.
- `$APP/src/app/screens/VisualizationScreen.tsx` — delete the local `currentBeat` derivation and the `transportService` import; render `metronomeService.currentBeat()` for `BeatSpaces` and the `Beat X of Y` text. Start/Stop, sounding beat count (`signatureService.num()`), settings visibility, and About navigation are unchanged.
- Tests:
  - `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` — remove `tempoService` from the `createMetronomeService` deps object in the harness (keep the local `tempoService` for the `Transport` deps and the `bpm` option); add a cap case: with transport time beyond the sounding numerator, `currentBeat()` returns the numerator, not `beat + 1`.
  - `$APP/src/app/screens/VisualizationScreen.test.tsx` — no expectation changes; beat text, beat-space states, and start/stop cases prove the single derivation is behaviour-identical.

**Dependencies:**

- Iteration: Move Pure Time Helpers to the Music-Time Core `move-pure-time-helpers-to-time-core` (it changes the `createMetronomeService.ts` import this iteration also edits).

#### Commits:

| ID                                    | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `remove-false-metronome-dependencies` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `80a7c96` | `COMMITTED` |

##### Commit: `remove-false-metronome-dependencies`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(metro-one): Remove false Metronome dependencies and duplicate beat derivation.

- Drop unused `tempoService` dependency from Metronome.
- Cap `metronomeService.currentBeat` at the sounding numerator.
- Consume it in `VisualizationScreen`; drop its Transport import.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, full test suite).
- Production grep: `Metronome` types/index declare no `tempoService`; `VisualizationScreen.tsx` imports no `Transport` service and contains no local current-beat derivation.
- `VisualizationScreen` and `Metronome` beat assertions pass unchanged (plus the new cap case).

### Iteration: Align Architecture Knowledge

**Id:** `align-architecture-knowledge`

**Status:** `DONE`

**Purpose:** Make the design knowledge state the consolidated ownership model exactly — removed seams retired, sanctioned composition documented as-is — so the next structure plan and library extraction start from true boundaries.

**Description:** Update the application structure, components inventory, musical service layer design, and application ADR to the final boundaries, and retire debt items D1, D6, and D8 in `workarounds-and-technical-debt.md` while amending D2 as sanctioned MVP composition with its remedy deferred to Plan: Refactor MVP Structure. Documentation only; no code or behaviour changes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/align-architecture-knowledge.md`

**Changes:**

- `$APP/knowledge/design/overview.md` — state the two sanctioned composition roots (providers wire UI/system contexts only; audio singletons are composed in service `index.ts` files outside the providers, in the documented seed order `SongParts` → `Song` → `Signature` → `Timeline` → `Transport` → `Metronome`/`CurrentMeasure`); correct the `VisualizationScreen` current-beat source to `metronomeService.currentBeat()`; note the music-time core (`audio/time/`) as pure helpers over musical-time data.
- `$APP/knowledge/design/components.md` — update `VisualizationScreen` (current beat from `metronomeService.currentBeat()`, no `Transport` import), `SettingsForm` (configured signature read/written via `Song` `getPartSignature`/`updatePartSignature`; stopped sounding sync via `Transport.syncSoundingSignature`; no direct sounding-store write and no `SongParts` read), `SignatureService` (`Transport` is the only production writer), `TransportService` (`syncSoundingSignature`, `soundingTimeline` snapshot accessor), and `MetronomeService` (no `tempoService` dependency; capped `currentBeat` derivation consumed by the screen); add the missing inventory sections for `SongService`, `SongPartsService`, `TimelineService`, and `CurrentMeasureService` with their final boundaries (`CurrentMeasure` reads the sounding snapshot and has no production consumer).
- `$APP/knowledge/design/musical-service-layer.md` — correct the explicit-DI provenance claim (Tone `getTransport()`/`getDraw()` access is sanctioned platform access confined to the `Transport` factory and `Tone` service); update the services table (`CurrentMeasure` over the sounding snapshot; `Metronome` without a tempo dependency; pure lookups and `getLoopWindow` now in the time core, so `services/Timeline/` is the memo service only); list the moved helpers under the time-core paragraph; add the stopped-edit `syncSoundingSignature` boundary to the configured-vs-sounding section and remove the claim that `Settings` pushes the sounding store; update the `VisualizationScreen` derivation sentence.
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — retire D1, D6, and D8 (delete those debt bullets and renumber the remaining items sequentially, recording the mapping in the iteration report); amend the import-time-seeding item (D2) to the sanctioned MVP composition contract (index-singleton seed order, `Song` seeding, `Transport` `setLoopOn`, Tone access points) with its remedy (explicit entry-point graph construction and Tone transport injection) deferred to Plan: Refactor MVP Structure / library extraction; keep W1's `timeSignature = 1` note but name `Transport` as the owner with the `Tone` service assignment retained as a harmless redundancy.
- `$APP/knowledge/adr/application.md` — verify against the final model: amend the settings-semantics bullet so the mechanism sentence names the `Transport` stopped-sync operation (user-visible timing unchanged), and note in the seeded-song bullet / consequences that app-lifetime singletons and import-time seeding are the sanctioned MVP composition, cross-referencing the amended debt item. No decision outcomes change.

**Dependencies:**

- Iterations: `unify-sounding-signature-ownership`, `move-pure-time-helpers-to-time-core`, and `remove-false-metronome-dependencies` (the knowledge must describe the final state).

#### Commits:

| ID                             | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------------------ | ---------------------------------- | -------- | --------- | ----------- |
| `align-architecture-knowledge` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `91e23da` | `COMMITTED` |

##### Commit: `align-architecture-knowledge`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Align architecture knowledge with consolidated boundaries.

- Document sounding ownership, sanctioned composition, and the music-time core.
- Add Song, SongParts, Timeline, and CurrentMeasure component entries.
- Retire D1, D6, and D8; amend D2 as sanctioned MVP composition.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including Prettier over `knowledge/`, build, full test suite).
- Grep: no knowledge file still claims `SettingsForm` writes the sounding store, `CurrentMeasure` reads the live memo, or the pure lookups live under the `Timeline` service; D1/D6/D8 bullets are gone and remaining debt items are renumbered.

## Work

### Next

Delegate iteration `unify-sounding-signature-ownership`, then `move-pure-time-helpers-to-time-core`, `remove-false-metronome-dependencies`, and `align-architecture-knowledge`, in that dependency order.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — boundary work must preserve current behaviour and test outcomes.
- **Structure refactoring** — naming/module-boundary/dead-code cleanup is owned by Plan: Refactor MVP Structure.
- **Test consolidation** — owned by Plan: Consolidate MVP Test Coverage.

### Evidence

- Screen, overlay, and service boundaries are documented and match the code.
- Accidental cross-layer dependencies identified by the audit are removed or explicitly sanctioned in the design documents.
- Package lint, type-check, tests, and build pass for `$APP`.
- Production grep: `Transport` is the only writer of the sounding signature store; no file under `audio/time/` imports `services/`; `Metronome` declares no `tempoService` dependency; `VisualizationScreen` imports no `Transport` service.
- Code iterations pass `$APP` `npm run ci` with the full suite green and unchanged behaviour expectations (stopped/playing signature edits, loop wrap, beat display, start/stop).

### Findings

- The ported layer introduced known seams (see workarounds-and-technical-debt D1/D2/D6/D8): split sounding-signature ownership, import-time seeding, `CurrentMeasure` live-memo divergence, and the `time/` ↔ Timeline/Signature folder cycle. The refinement audit must confirm which are accidental in the current code and scope their removal accordingly.
- `overview.md`, `components.md`, and `adr/application.md` now exist (updated during the port and Flash knowledge plans); this plan verifies and aligns them rather than creating them.
- Audit: D1 is real. `SettingsForm.tsx:35` is the only non-`Transport` production `signatureService.setSignature` call (`Transport` writes at `createTransportService.ts:58,98,295`); `SettingsForm` reads `transportService.isPlaying()` (`SettingsForm.tsx:34`) only to gate that write. The D1 sub-claim that `Song.updatePartSignature` does not validate is stale: it validates against supported values at `createSongService.ts:44-51`, its only production caller is `SettingsForm.tsx:32`, and the only production `songPartsService.setParts` calls are inside the `Song` factory (`createSongService.ts:40,64`).
- Audit: `SettingsForm.configuredSignature()` (`SettingsForm.tsx:24`) reads `songPartsService.parts()` directly, bypassing the `Song` facade (whose type exposes no part-signature reader) and duplicating the missing-part fallback.
- Audit: D6 is real. `CurrentMeasure` reads the live timeline memo (`createCurrentMeasureService.ts:12`, dependency type at `types.ts:6`) while `Transport` keeps its sounding snapshot private (`createTransportService.ts:49`, refreshed at `:89,115,277`); the `currentMeasureService` singleton (`CurrentMeasure/index.ts:9`) has no production consumer, and `VisualizationScreen` does not use it (`VisualizationScreen.tsx:47-51` derives from the sounding store and `Transport.time()`).
- Audit: D8 is real at file/folder level with no runtime cycle: `time/utils.ts:1-4` deep-imports Timeline lookups and `TimelineError`; `makeMeasures.ts:2` and `makePreRollMeasures.ts:2` import `getBeatsFromSignature` from the Signature service (also `Song/private/makeArrangementTrackEvent.ts:3`); `createTransportService.ts:12` imports the Timeline barrel while Timeline private builders deep-import `TRANSPORT_BEAT_OFFSET` from `Transport/constants` (`makePreRollMeasures.ts:4`, `makeArrangementMeasures.ts:3`); `createMetronomeService.ts:4` imports the Transport barrel only for `createTransportSchedule`. The runtime index graph stays acyclic because deep leaf imports (constants files import types only) bypass the singleton barrels.
- Audit: D2 is real but confined. Import-time seeding/composition: `Song/index.ts:44-46` creates and seeds `songService`; `Transport/index.ts:21-29` creates `transportService` and calls `setLoopOn(songService.loop().on)`; the `Metronome` factory creates its Tone sampler at singleton construction (`createMetronomeService.ts:14-19`, the W9 warning source). Tone access is confined to audio services: `getTransport()` in the Transport factory (`createTransportService.ts:30`; `getDraw()` at `:185,301`) and the `Tone` service's redundant `timeSignature = 1` (`createToneService.ts:13`, owner assignment at `createTransportService.ts:34`). The "explicit dependency injection (no service locator)" claim in `musical-service-layer.md` is inaccurate for exactly these Tone access points.
- Audit: two further false dependencies. `Metronome` declares `tempoService` in its dependency type and composition (`Metronome/types.ts:11`, `Metronome/index.ts:5,17`) but the factory never destructures it (`createMetronomeService.ts:12`). `metronomeService.currentBeat` (`createMetronomeService.ts:56-60`) has no production consumer (tests only) while `VisualizationScreen.tsx:47-51` duplicates the derivation with a cap the service version lacks. `metronomeService.isReady` is exposed with no gating consumer, which the application ADR already sanctions.
- Audit: claimed clean boundaries hold. `Flash`/`BeatSpaces` are props-only with zero service imports (`Flash.tsx:6-9`, `BeatSpaces.tsx:7-10`); no screen/settings/flash file imports `tone` directly; tempo is written only by `SettingsForm` (`SettingsForm.tsx:57`, sanctioned user edit) and synced to Tone only by `Transport` (`createTransportService.ts:321`); production `transportService.start/stop` calls occur only in `Metronome` (`createMetronomeService.ts:46,53`); providers import no audio services (`AppServicesProvider.tsx` wires No Comply contexts only), so audio composition already lives in the service indexes and screens import those singletons directly.
- Audit: unused API surface with no cross-layer dependency, deferred to Plan: Refactor MVP Structure — `shouldTrigger` barrel export (`Transport/index.ts:13`) has no consumer; `Transport` `goTo`/`isLooping` have no production consumer and `onSkip` is test-only (`Transport/types.ts:27,31,35`); `TIMELINE_NUM_TRAILING_MEASURES` is unused (`Timeline/constants.ts:1`). The components inventory also omits `Song`, `SongParts`, `Timeline`, and `CurrentMeasure` sections entirely.

### Decisions

- **D1 — remove the split sounding ownership.** `Transport` becomes the only production writer of the sounding signature store (plus its existing private sounding-timeline snapshot). A guarded `Transport.syncSoundingSignature()` operation owns the stopped-edit sync that `SettingsForm` performs directly today (`SettingsForm.tsx:35`); while playing it is a no-op and the edit still applies at the next loop boundary. `Song` is the single configured-signature write path (already true) and gains a `getPartSignature` read path so `SettingsForm` reads no `SongParts` state. Behaviour parity is scoped to the seeded single-part MVP song, where the current-measure signature `Transport` pushes equals the edited signature `SettingsForm` pushes today; on multi-part arrangements the `Transport` push (actual first/current measure, with carry-forward) is the correct sounding value.
- **D6 — remove the live-memo divergence.** `CurrentMeasure`'s timeline dependency is replaced by `Transport`'s read-only `soundingTimeline` snapshot accessor, so it can never diverge from Flash during queued edits. It stays consumer-less by design (a correct-by-construction selector for future measure-level display); `VisualizationScreen` keeps deriving beat count/current beat from the sounding store via `Metronome`, and must not adopt `CurrentMeasure` over the live memo.
- **D8 — remove the helper cycle, sanction leaf constants.** Pure helpers over musical-time data (`findMeasure*`, `TimelineError`, `getLoopWindow`, `getBeatsFromSignature`) move to `audio/time/`; `Transport` and `Metronome` factories stop importing peer service barrels. Deep imports of peer leaf constant files (`Signature/constants`, `SongParts/constants`, `Transport/constants`) are sanctioned: they import types only, keeping the runtime graph acyclic. Rule: non-index production files never import a peer service index/barrel; service `index.ts` files are the only composition points.
- **D2 — sanction for the MVP, defer the remedy.** App-lifetime index singletons, import-time seeding (`Song` default song, `Transport` `setLoopOn`), sampler creation at `Metronome` construction, and Tone `getTransport()`/`getDraw()` confined to `Transport`/`Tone` are sanctioned composition for this plan, documented with their seed order. Explicit entry-point graph construction and Tone transport injection into `createTransportService` are dependency-wiring changes owned by Plan: Refactor MVP Structure (and library extraction), not this plan. The split composition roots are likewise sanctioned: providers wire UI/system contexts only; service indexes compose the audio graph; screens/settings import those singletons.
- **False dependencies — remove.** `Metronome` drops its unused `tempoService` dependency (`Transport` remains the sole tempo-sync owner). `VisualizationScreen` consumes the capped `metronomeService.currentBeat()` as the single current-beat derivation and drops its `Transport` import; its sounding beat-count read (`signatureService.num()`) stays.
- **Sanctioned as-is.** `Flash`/`BeatSpaces` props-only boundary (verified clean, no change); `Tone` service's redundant `timeSignature = 1` (W1: `Transport` sets it first, before any position assignment; the `Tone` assignment is retained harmless redundancy); direct `Tone` access confined to audio services; test-only store writes/resets used to arrange state (production writers only are constrained by the decisions above).
- **Deferred to Plan: Refactor MVP Structure.** Unused API surface listed in Findings (`shouldTrigger` export, `goTo`/`isLooping`/`onSkip` exposure, `TIMELINE_NUM_TRAILING_MEASURES`), the D2 wiring remedy, sampler-construction deferral, and filename-spelling cleanups. This plan removes only dependency claims that misstate cross-layer ownership.

### Knowledge to Update

- `$APP/knowledge/design/overview.md` and `$APP/knowledge/design/components.md` — align with final boundaries.
- `$APP/knowledge/design/musical-service-layer.md` — sounding-sync boundary, time-core contents, `CurrentMeasure`/`Metronome` rows, DI-claim correction.
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — retire debt items this plan resolves.
- `$APP/knowledge/adr/application.md` — verify against the final ownership model (mechanism wording only; no decision outcome changes).

### Follow Ups

- **Refactor MVP Structure** — executes the structural cleanup this plan bounds.
- **D2 remedy** — explicit entry-point construction of the service graph and Tone transport injection into `createTransportService`, scoped with the Refactor MVP Structure plan.
- **Unused API surface** — `shouldTrigger` export, `Transport` `goTo`/`isLooping`/`onSkip` exposure, and `TIMELINE_NUM_TRAILING_MEASURES`, scoped with the Refactor MVP Structure plan.

### Feedback

- None.
