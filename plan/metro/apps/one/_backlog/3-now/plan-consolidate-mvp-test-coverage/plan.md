# Plan: Consolidate MVP Test Coverage

**ID:** `consolidate-mvp-test-coverage`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce one reliable MVP test and coverage surface.

**Description:** Consolidate all phase coverage into the repository’s standard unit and integration test commands.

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

Audit the full MVP test surface as delivered phase by phase (service unit tests, playback tests, screen/settings/app suites, transport doubles), remove duplicate or exploratory tests, add missing cross-layer tests, and confirm that coverage reporting and the repository CI command exercise the whole MVP surface through the standard commands. The refinement audit (Findings) found 191 runtime tests in 17 files with no exploratory or `AudioProof`-era tests remaining; the consolidation work is therefore extracting the duplicated transport-driving and DOM test helpers into `src/test/helpers`, removing one subset-duplicate case, extending the screen cases to drive real Settings UI edits through Start and the loop wrap, and confirming coverage and root CI wiring without changing production behaviour.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated MVP test and coverage surface.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Extract duplicated transport-driving, timeline-fixture, recording-sampler, and DOM helpers into `$APP/src/test/helpers/`; remove only the one proven subset-duplicate test case (no unique assertion is dropped).
- Add missing cross-layer coverage at the Settings UI seam: stopped UI edits through Start (no flash-back, new loop window), playing UI edits queued until the wrap, and a UI tempo edit reaching the transport BPM.
- Confirm coverage reporting: exclude type-only `types.ts` files, keep executable barrels and the dialog workaround visible, and add no thresholds.
- Confirm the repository CI command (`npm run ci` at `$METRO`, also run by lefthook pre-commit) exercises the MVP, and align `$APP/knowledge/design/testing-and-mocking.md` with the consolidated surface.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Refactor MVP Structure (DONE) — consolidation runs against the refactored structure.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Refactor MVP Structure (DONE) — `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`
- Plan: Consolidate Flash Tests (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-flash-tests/plan.md`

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

- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (D2 mock-fidelity limits are audit starting points)

## Items:

| Iteration                                 | Status  |
| ----------------------------------------- | ------- |
| Iteration: Extract Shared Test Helpers    | `READY` |
| Iteration: Pin Settings Playback Seam     | `READY` |
| Iteration: Confirm Coverage and CI Wiring | `READY` |

### Iteration: Extract Shared Test Helpers

**Id:** `extract-shared-test-helpers`

**Status:** `READY`

**Purpose:** Replace the duplicated transport-driving, fixture, recording-sampler, and DOM setup copied across the service, screen, settings, and app suites with shared helpers under `$APP/src/test/helpers/`, without dropping any unique assertion.

**Description:** The doubles themselves are already shared (`transportMock`, `scheduledRepeats`, `ToneSamplerDouble`, browser stubs), but every suite re-implements the driving layer around them: transport resets, repeat-callback lookup, tick/loop-start firing, timeline fixtures, recording samplers, render/flush harnesses, and labelled-control queries. This iteration extracts those drivers once, preserves each suite's local `vi.mock('tone')` wiring and semantic differences (first vs last repeat callback, the screen suite's no-BPM-reset rule), deletes the unused `getDrawMock` helper export, and removes the one test case proven to be a subset of another. No production file changes and no test titles or assertions change beyond that single removal (191 runtime tests become 190).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/extract-shared-test-helpers.md`

**Changes:**

- `$APP/src/test/helpers/transport/resetTransportMock.ts` — create `resetTransportMock` clearing `scheduledRepeats` and `transportHandlers` and resetting `position` to `'100:0:0'`, `loop` to `false`, `loopStart`/`loopEnd` to `'0:0:0'`, `timeSignature` to `4`, and `transportTicksMock` to `undefined`, with an optional BPM reset (Transport and Metronome suites reset `transportBpmMock` to `120`; `VisualizationScreen.test.tsx:51-52` deliberately does not reset BPM, so the helper must not force it).
- `$APP/src/test/helpers/transport/getRepeatCallback.ts` — create shared repeat/loop drivers: `getRepeatCallback(interval, selection)` preserving the first-match semantics of `createTransportService.test.ts:76-84` and `createMetronomeService.test.ts:114-122` (`Array.find`) versus the last-match semantics of `VisualizationScreen.test.tsx:134-142` (`filter(...).at(-1)`); `getLoopStartHandler()` from `createTransportService.test.ts:86-95`; and a tick driver equivalent to `tickAt` in `createMetronomeService.test.ts:124-127` and `VisualizationScreen.test.tsx:144-147` (set `transportMock.position`, then invoke the repeat). The screen suite's `refreshAt('32n')` driver (`VisualizationScreen.test.tsx:149-152`) uses the same helper with interval `'32n'`.
- `$APP/src/test/helpers/timeline/makeTimelineFixture.ts` — create shared `makeMeasureFixture`/`makeTimelineFixture` covering `createTransportService.test.ts:35-58` (parameterised measures) and `createMetronomeService.test.ts:50-72` (fixed default timeline with the end measure at `startBeat: 104`). Subject-specific composition (`makeTransportService`, `makeSongTransportService`, `makeRealTimelineService`, `makeMetronomeService`) stays in its suite.
- `$APP/src/test/helpers/sampler/createRecordingSamplerDoubleClass.ts` — create a factory returning a `ToneSamplerDouble` subclass that registers each instance into a caller-supplied array, covering `createMetronomeService.test.ts:21-26` and the in-factory subclass at `VisualizationScreen.test.tsx:29-34` (the screen suite passes its `vi.hoisted` registry from `:19`). `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts:10-22` keeps its Sampler-specific `toDestination` counting override on top of the shared class.
- `$APP/src/test/helpers/browser/` — add `flushAsync.ts` (the identical double-timeout flush at `app.test.tsx:76-79` and `VisualizationScreen.test.tsx:129-132`), `findLabelledControl.ts` (merging `VisualizationScreen.test.tsx:97-108` root-scoped lookup with `SettingsForm.test.tsx:53-62` document-scoped lookup), `findButtonByAccessibleName.ts` (from `app.test.tsx:46-55` / `VisualizationScreen.test.tsx:110-122`), and `setInputValue.ts` with the select variant (from `VisualizationScreen.test.tsx:124-127` and `SettingsForm.test.tsx:64-72`). Add `$APP/src/test/helpers/browser/renderApplication.ts`, a shared render harness for `renderApp` (`app.test.tsx:24-44`) and `renderVisualizationApp` (`VisualizationScreen.test.tsx:176-198`) that installs both browser stubs, sets `/`, renders `App`, flushes, and returns container plus a dispose that restores the stubs; the app suite's synchronous (unflushed) use remains available via the harness flush option.
- `$APP/src/test/helpers/transport/transportMock.ts` — remove the unused `getDrawMock` export (`:27`, zero consumers in `$APP/src`; deferred to this plan by Plan: Refactor MVP Structure). Keep `drawMock` and all other exports unchanged.
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts`, `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`, `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`, `$APP/src/app/screens/VisualizationScreen.test.tsx`, `$APP/src/app/settings/SettingsForm.test.tsx`, `$APP/src/app.test.tsx` — replace the local helper copies above with the shared imports. Keep each file's local `vi.mock('tone')` factory, `beforeEach`/`afterEach` service resets (song/signature/tempo singletons), and every test title and assertion unchanged, except the one removal below. No change to `createToneService.test.ts` (its partial Tone mock needs none of the extracted drivers).
- `$APP/src/app/settings/SettingsForm.test.tsx` — delete the case `renders the current signature` (`:141-148`): its input-value assertions for `6`/`8` are a strict subset of `WHEN rendered while stopped it reflects the current tempo and the configured and sounding signature` (`:150-167`), which additionally asserts tempo and both signature stores from the same setup. This is the only test removal in the plan (191 runtime tests become 190); the superficially similar invalid-numerator loops at `:114-121` and `:181-196` both stay (different starting signatures; the latter also asserts the sounding store).

**Dependencies:**

- None. Plan: Refactor MVP Structure is `DONE`; this iteration runs against the refactored structure.

#### Commits:

| ID                            | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ----------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `extract-shared-test-helpers` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `extract-shared-test-helpers`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(metro-one): Extract shared transport and DOM test helpers.

- Add reset, repeat, loop-start, and timeline-fixture helpers under `src/test/helpers`.
- Share flush, render, labelled-control, button, and input/set-value helpers across screen suites.
- Remove subset `renders the current signature` case and unused `getDrawMock` export.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (lint including type-check, build, and `test:ci` coverage run).
- Runtime test count is 190 (191 minus the one subset case); no other test title or assertion is removed or weakened, and the diff touches only test files and `$APP/src/test/helpers/`.
- Grep of `$APP/src` shows no remaining local copies of `makeMeasureFixture`, `tickAt`, `flushAsync`, or the reset blocks in the six consumer suites, and `getDrawMock` has no hits.
- Semantic differences preserved: first-match repeat lookup in the Transport/Metronome suites, last-match in the screen suite, and no BPM reset in the screen suite's `beforeEach`.

### Iteration: Pin Settings Playback Seam

**Id:** `pin-settings-playback-seam`

**Status:** `READY`

**Purpose:** Pin at the real Settings UI seam the behaviours currently covered only separately at service level or via manual service calls: a stopped UI signature edit surviving Start with the new loop window, a playing UI edit applying at the wrap, and a UI tempo edit reaching the transport.

**Description:** The service layers already pin the underlying contracts (Transport start reapplying the loop window, div edits applying at the wrap) and the Settings form tests pin configured-versus-sounding stores, but no test drives the actual dialog through to playback: the screen suite's stopped case mirrors the Settings stopped branch by calling `songService`/`signatureService` directly (`VisualizationScreen.test.tsx:420-423`), its playing case edits via `songService` directly (`:470`), and its stopped dialog case asserts the tempo service only, never the transport BPM (`:532`). This iteration extends those three existing screen cases to open the real dialog, so `SettingsForm`'s `syncSoundingSignature` call (`SettingsForm.tsx:20-23`) and the Transport tempo effect (`createTransportService.ts:318-320`) are the code under test. No production changes; if an assertion fails, that is a production defect to report, not to fix here.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/pin-settings-playback-seam.md`

**Changes:**

- `$APP/src/app/screens/VisualizationScreen.test.tsx` — case `WHEN a signature edit is applied while stopped THEN the display shows the new beat count and pressing Start keeps it` (`:411-446`): delete the manual mirror calls and comment at `:420-423`; instead open Settings through the trigger while stopped, set Beats per measure to `3` through the labelled control, and close, reusing the dialog helpers already in this file (`:503-516`). Keep the pre-Start assertions (`Beat 1 of 3`, three beat spaces) and add: after closing and pressing Start, the display still shows `Beat 1 of 3` (no flash-back), `transportMock.loopStart` is `'100:0:0'` and `transportMock.loopEnd` is `'103:0:0'`, and the existing ticks still advance to `Beat 2 of 3`.
- `$APP/src/app/screens/VisualizationScreen.test.tsx` — add one stopped beat-unit case beside it: while stopped, open Settings, set Beat unit to `8`, close, then Start; assert the sounding signature div is `8`, Flash still shows four beat spaces (numerator unchanged), and `transportMock.loopEnd` is `'102:0:0'` (four eighth beats span two quarters). This pins the dialog Select path (`SettingsForm.tsx:32-37`) through to the loop window, which today is pinned only from `songService` at `createTransportService.test.ts:667-704`.
- `$APP/src/app/screens/VisualizationScreen.test.tsx` — case `WHEN a signature edit is queued while playing THEN Flash keeps the old beat count until loopStart fires` (`:448-494`): replace the direct `songService.updatePartSignature` call at `:470` with a real dialog edit while playing (open Settings, set Beats per measure to `3`, close). Keep the pre-wrap assertions and add that `transportMock.loopEnd` remains `'104:0:0'` before the wrap; after the existing `loopStart` firing (`:482-485`) and refresh, assert `Beat 1 of 3` and `transportMock.loopEnd` `'103:0:0'`.
- `$APP/src/app/screens/VisualizationScreen.test.tsx` — case `WHEN Settings is opened while stopped THEN editing beats per measure and tempo reaches the services and the Flash beat spaces` (`:496-549`): after the tempo input edit to `140` (`:529-532`), additionally assert `transportBpmMock.value` is `140`, pinning the dialog → `tempoService` → transport-effect chain. Keep the existing cleanup that resets the tempo via `tempoService.setBpm(DEFAULT_BPM)` (`:542`).
- No changes to `$APP/src/app/settings/SettingsForm.test.tsx` (stopped/playing configured-vs-sounding cases at `:105-139` and `:198-210` already pin the form stores), `$APP/src/app/audio/services/Transport/createTransportService.test.ts` (loop-window contracts at `:626-758` stay as the service-level pins), or any production file.

**Dependencies:**

- Iteration: Extract Shared Test Helpers `extract-shared-test-helpers` — this iteration rewrites dialog-driving setup inside `VisualizationScreen.test.tsx` and must build on the shared helpers, not the local copies.

#### Commits:

| ID                           | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ---------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `pin-settings-playback-seam` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `pin-settings-playback-seam`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(settings): Pin Settings edits through playback to Flash and loop window.

- Drive stopped dialog edits through Start; assert no flash-back and new `loopEnd`.
- Drive a playing dialog edit to the wrap; assert old window until `loopStart`, then `103:0:0`.
- Assert the dialog tempo edit reaches `transportBpmMock`.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes, and `npm run test -- src/app/screens/VisualizationScreen.test.tsx` passes standalone.
- The manual-mirror comment and direct `songService`/`signatureService` stopped-branch calls are gone from the stopped case; both signature cases now edit through the rendered dialog.
- Runtime test count is at least 190 (190 after iteration 1, plus the new stopped beat-unit case); the diff touches only `VisualizationScreen.test.tsx`.

### Iteration: Confirm Coverage and CI Wiring

**Id:** `confirm-coverage-and-ci-wiring`

**Status:** `READY`

**Purpose:** Make coverage reporting honest about what it measures, verify that the repository CI command and pre-commit hook exercise the whole MVP surface, and align the testing knowledge with the consolidated suite.

**Description:** The audit verified the wiring already works: `$APP` `ci` runs lint (Prettier, ESLint, `tsc --noEmit`), build, and `test:ci` (Vitest with v8 coverage); the `$METRO` root `ci` runs root lint plus `turbo run ci` over the sole workspace package; and lefthook pre-commit runs the root `ci`. The defects are presentational: type-only `types.ts` files are included in coverage and report `0%`, diluting the summary, while executable `index.ts` singleton composition (for example `CurrentMeasure/index.ts:8`) is legitimately uncovered and must stay visible. This iteration excludes only the type-only files, adds no thresholds and no reporter change, verifies root CI and the hook by running/reading them, and documents the consolidated helpers, seam cases, and coverage inclusions/exclusions in the testing knowledge. The partially covered `deferDetachedDialogShow.ts` workaround stays included and documented rather than excluded (Decisions).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/confirm-coverage-and-ci-wiring.md`

**Changes:**

- `$APP/vite.config.ts` — in `test.coverage` (`:23-35`) add `'src/**/types.ts'` to `exclude`, alongside the existing test-file and `src/test/**` excludes. Keep the `include` list (`src/app.tsx`, `src/app/**`, `src/providers/**`) unchanged, keep every barrel `index.ts` included, and do not add coverage thresholds or a reporter/output-directory change (coverage continues to write the default `coverage/` directory, gitignored at `$METRO` via `**/coverage`). `src/index.tsx` (entry bootstrap, renders `App` at `:13`) stays outside `include` by design (Decisions).
- `$METRO/package.json`, `$METRO/turbo.json`, `$METRO/lefthook.yml` — verify only, no edits expected: root `ci` (`package.json:49`) is `ci:root` (root Prettier) plus `turbo run ci`; the Turbo `ci` task (`turbo.json:15-18`) is `cache: false` and depends on `^ci`; workspaces resolve to the sole package `@stickfoo/metro-one`, whose `ci` (`$APP/package.json:45`) is lint, build, then `test:ci`. Lefthook pre-commit (`lefthook.yml:11-12`, step `2-ci`) runs the root `npm run ci` after clean and peer checks. If verification fails at execution time, report a blocker with evidence instead of changing wiring silently.
- `$APP/knowledge/design/testing-and-mocking.md` — update Test Shape and the transport-double sections: shared drivers now live under `$APP/src/test/helpers/` (transport reset/repeat/loop-start, timeline fixtures, recording samplers, browser/DOM helpers) while each suite keeps its local `vi.mock('tone')` factory; the screen suite pins the Settings UI → Start/loop/tempo seam; verification stays `npm run ci` in `$APP` with no thresholds configured; record the coverage include/exclude facts (type-only `types.ts` excluded, executable barrels included, `src/index.tsx` entry and `src/test/**` excluded, `deferDetachedDialogShow.ts` intentionally included despite partial coverage). Keep the Contract Pins and Known Fidelity Limits sections unchanged — they remain accurate.

**Dependencies:**

- Iteration: Pin Settings Playback Seam `pin-settings-playback-seam` — the knowledge alignment describes the final helper and seam-case surface, including the test count after both prior iterations.

#### Commits:

| ID                               | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| -------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `exclude-types-from-coverage`    | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |
| `document-test-coverage-surface` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `exclude-types-from-coverage`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
configs(metro-one): Exclude type-only files from coverage reporting.

- Add `src/**/types.ts` to the coverage excludes in `vite.config.ts`.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes, including the `test:ci` coverage run with the same runtime test count as before this commit.
- The coverage report contains no `types.ts` rows; barrel `index.ts` and `deferDetachedDialogShow.ts` rows remain, and no thresholds are configured.

##### Commit: `document-test-coverage-surface`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Document consolidated test helpers and coverage surface.

- Record helper locations, seam cases, and coverage inclusions/exclusions.
- State that no coverage thresholds are configured and root `npm run ci` exercises the MVP.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` passes (documentation-only change), and `npm run ci` at `$METRO` root passes with Turbo reporting the single `@stickfoo/metro-one` package successful.
- `$APP/knowledge/design/testing-and-mocking.md` no longer describes per-suite local drivers as the shape; its include/exclude and no-thresholds statements match `vite.config.ts` after the previous commit.

## Work

### Next

Delegate iteration `extract-shared-test-helpers`, then `pin-settings-playback-seam`, then `confirm-coverage-and-ci-wiring`, in dependency order.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`, including coverage via `test:ci`).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New product behaviour** — test work must not change production behaviour; production fixes discovered during the audit are reported, not folded in silently.
- **Real-audio verification** — automated tests do not replace browser listening evidence (see testing-and-mocking knowledge).

### Evidence

- Duplicated helpers are consolidated and the one subset-duplicate case is removed without losing unique assertions (suite stays green); no exploratory tests remain to remove.
- Shared test helpers under `$APP/src/test/helpers/` replace the duplicated per-suite transport/DOM drivers; runtime count is 190 after the single proven subset-case removal.
- Missing cross-layer tests identified by the audit are added and pass: real Settings dialog edits are driven through Start (no flash-back, new `loopEnd`), through the playing wrap, and to the transport BPM.
- Coverage reporting is confirmed working through the standard commands, with type-only files excluded and no thresholds configured.
- The repository CI command exercises the complete MVP surface (`npm run ci` at `$METRO` root green).

### Findings

- The suite currently passes 191 tests across 17 files via `npm run test` / `npm run test:ci` (coverage, no thresholds configured). The refinement audit must inventory overlap between phase suites (for example duplicated transport-driving helpers across screen/app tests) before proposing removals.
- Audit inventory (runtime counts from a Vitest JSON report; 169 `it`/`test` declarations expand to 191 because `createSignatureService.test.ts:22,30,57,80` uses `it.each`): `$APP/src/app.test.tsx` (6 — App shell mount, default route, Settings open/close, About navigation), `$APP/src/app/flash/BeatSpaces.test.tsx` (8 — beat-space count/numbering/states/custom property), `$APP/src/app/screens/VisualizationScreen.test.tsx` (9 — Start/Stop/restart, Flash advance, signature edits, dialog edit), `$APP/src/app/settings/SettingsForm.test.tsx` (14 — tempo/signature form application and invalid input), `$APP/src/app/audio/time/utils.test.ts` (35 — time conversion/step arithmetic), `$APP/src/app/audio/time/getBeatsFromSignature.test.ts` (5 — signature→quarters), `$APP/src/app/audio/services/Transport/createTransportService.test.ts` (25 — scheduler, loop window, signature sync boundaries), `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` (10 — start/stop, sample triggers, tempo/div changes), `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts` (10 — pure accent notes), `$APP/src/app/audio/services/Signature/createSignatureService.test.ts` (30 — supported/invalid numerators and denominators, track derivation), `$APP/src/app/audio/services/Song/createSongService.test.ts` (8 — arrangement/signature updates), `$APP/src/app/audio/services/SongParts/createSongPartsService.test.ts` (3 — part lookup/fallback), `$APP/src/app/audio/services/Tempo/createTempoService.test.ts` (7 — BPM bounds/rounding), `$APP/src/app/audio/services/Tone/createToneService.test.ts` (4 — context resume lifecycle), `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts` (4 — sampler readiness isolation), `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts` (6 — pre/post-roll, fallback, loop window), `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` (7 — sounding-snapshot selector). Verified by running `npm run test` and `npm run test:ci` in `$APP` read-only: 17 files, 191 tests passed.
- Audit (a) duplication is in setup/drivers, not mostly in assertions: transport resets are copied at `createTransportService.test.ts:147-162`, `createMetronomeService.test.ts:141-156`, and `VisualizationScreen.test.tsx:44-53` (the last deliberately skips the BPM reset, `:51-52`); repeat-callback lookup at `createTransportService.test.ts:76-84` (first match), `createMetronomeService.test.ts:114-122` (first `4n`), and `VisualizationScreen.test.tsx:134-142` (last match) — a real semantic difference the shared helper must preserve; `tickAt` at `createMetronomeService.test.ts:124-127` and `VisualizationScreen.test.tsx:144-147`; `makeMeasureFixture`/`makeTimelineFixture` at `createTransportService.test.ts:35-58` and `createMetronomeService.test.ts:50-72`; `RecordingSamplerDouble` at `createMetronomeService.test.ts:21-26`, `createSamplerService.test.ts:10-22` (adds `toDestination` counting), and inside the `vi.mock` factory at `VisualizationScreen.test.tsx:29-34`; render harnesses at `app.test.tsx:24-44` and `VisualizationScreen.test.tsx:176-198`; identical `flushAsync` at `app.test.tsx:76-79` and `VisualizationScreen.test.tsx:129-132`; button/labelled-control/input helpers at `app.test.tsx:46-55`, `VisualizationScreen.test.tsx:67-127`, and `SettingsForm.test.tsx:53-72`. The doubles themselves are already shared under `$APP/src/test/helpers/` (`transportMock.ts`, `scheduledRepeats.ts`, `ToneSamplerDouble.ts`, browser stubs), and `getDrawMock` (`transportMock.ts:27`) has zero consumers.
- Audit (a, assertions): cross-layer overlaps are mostly intentional contract pins at different levels — pure `getLoopWindow` (`createTimelineService.test.ts:115-143`) versus transport loop strings (`createTransportService.test.ts:543-578`), props-only `BeatSpaces` states (`BeatSpaces.test.tsx:82-125`) versus playback-driven Flash states, pure `getMetronomeNotes` accents versus Metronome integration triggers — and keep their unique assertions. The one strict subset found is SettingsForm `renders the current signature` (`SettingsForm.test.tsx:141-148`), subsumed by the following case (`:150-167`) from the same setup with strictly more assertions. App-shell mount assertions (`app.test.tsx:81-128`) versus the screen structure case (`VisualizationScreen.test.tsx:273-287`) overlap only partially (heading/Start/location versus regions/no-mode-selector) and both stay.
- Audit (b) exploratory leftovers: none remain. Grep of `$APP/src`, `$APP/knowledge`, and config for `AudioProof` returns no hits (the component was removed in an earlier phase; only stale references were cleaned by Plan: Refactor MVP Structure), and there are no `.skip`/`.todo`/`.only` cases or POC-named suites in the 17 files. `CurrentMeasure` has no production consumer beyond its own singleton (`$APP/src/app/audio/services/CurrentMeasure/index.ts:8` is its only `src` hit) but is sanctioned consumer-less by design (`$APP/knowledge/design/musical-service-layer.md:36`), so its 7 tests are kept, not treated as exploratory.
- Audit (c) cross-layer gaps are seams, not whole behaviours: service-level loop reapplication on Start is pinned (`createTransportService.test.ts:626-665` for numerator→`'103:0:0'`, `:667-704` for div→`'102:0:0'`) and SettingsForm pins stopped/playing stores (`SettingsForm.test.tsx:105-139,198-210`), but the screen stopped case mirrors the form's stopped branch with direct service calls instead of the dialog (`VisualizationScreen.test.tsx:411-446` at `:420-423`, comment included), so the actual `SettingsForm.tsx:20-23` `syncSoundingSignature` call plus Start no-flash-back plus loop window is never driven through the UI together; the playing screen case likewise edits via `songService` directly (`:470`) rather than the dialog, though it does pin Flash-until-`loopStart` (`:482-490`); and the stopped dialog case asserts `tempoService.bpm()` only (`:532`), never `transportBpmMock`, so the dialog→Tempo→transport-effect chain (`createTransportService.ts:318-320`) is pinned only from factory-created tempo services (`createTransportService.test.ts:176-199`).
- Audit (d) coverage state: `test:ci` is `vitest run --coverage` (`$APP/package.json:43`) with config in `vite.config.ts:23-35` (no separate Vitest config file, no `thresholds`, no `reporter` keys); `include` is `src/app.tsx`, `src/app/**`, `src/providers/**`, `exclude` is test files plus `src/test/**`, so the entry bootstrap `src/index.tsx` (render at `:13`) and all test helpers are unmeasured; output goes to the default `$APP/coverage/` directory (HTML/JSON/clover produced on the audit run, gitignored via `$METRO/.gitignore` `**/coverage`). Measured summary: Statements 95.6%, Branches 79.5%, Functions 97.29%, Lines 95.31%. Notable uncovered rows: type-only `types.ts` files at 0%, executable barrels such as `CurrentMeasure/index.ts` line 8 at 0%, and the dialog workaround `deferDetachedDialogShow.ts` at 31.57% statements (uncovered `:8,17-35`; it is the temporary upstream workaround marked at `:3`, invoked at import from `SettingsDialog.tsx:9`).
- Audit (e) CI wiring already exercises the full MVP surface, verified by running it: `$APP` `ci` (`$APP/package.json:45`) is lint (Prettier check, ESLint, `tsc --noEmit`), build, then `test:ci`; `$METRO` root `ci` (`$METRO/package.json:49`) is root Prettier plus `turbo run ci`, Turbo 2.11.10 reported exactly one package in scope (`@stickfoo/metro-one`, the only workspace under `apps/*`) and finished `12.639s` green, with the Turbo `ci` task `cache: false` (`$METRO/turbo.json:15-18`); lefthook pre-commit additionally runs root `npm run ci` as its `2-ci` step (`$METRO/lefthook.yml:11-12`) after clean and peer checks. No wiring change is needed; confirmation and documentation are the remaining work.

### Decisions

- **Deduplicate helpers, remove only the proven subset** — iteration `extract-shared-test-helpers` extracts the transport reset/repeat/loop-start drivers, timeline fixtures, recording-sampler class, and DOM/render helpers into `$APP/src/test/helpers/`, deletes the unused `getDrawMock` export, and removes only SettingsForm `renders the current signature` (`SettingsForm.test.tsx:141-148`, strict subset of `:150-167`). Every other overlapping assertion stays: the pure/service/screen layers pin distinct contracts (loop-window object vs transport strings, props states vs driven Flash states, pure notes vs integration triggers, shell vs structure cases), so dropping any of them would lose a unique pin.
- **No exploratory tests to remove; keep `CurrentMeasure`** — no `AudioProof`/POC/`skip`/`todo` leftovers exist in the current tree (Findings). `CurrentMeasure`'s 7 tests stay even though the service has no production consumer, because the architecture consolidation sanctioned it consumer-less by design for a future measure-level display; deleting its tests while keeping the service would only hide it.
- **Add seam coverage only where the UI path is unpinned** — iteration `pin-settings-playback-seam` extends the three existing `VisualizationScreen` cases to edit through the real dialog (stopped numerator → Start keeps the display and applies `loopEnd '103:0:0'`; stopped beat unit → `loopEnd '102:0:0'`; playing numerator queued until `loopStart`; UI tempo → `transportBpmMock`), replacing the manual service-call mirror in the stopped case. The Transport-level loop tests and SettingsForm store tests stay unchanged as the service-level pins; no production fix is folded in if an assertion exposes a defect — it is reported.
- **Coverage: exclude type-only files, keep the rest visible, add no thresholds** — iteration `confirm-coverage-and-ci-wiring` adds `src/**/types.ts` to the coverage excludes (all are type-only, currently reporting a meaningless 0%) but keeps barrel `index.ts` files included even where singleton-composition lines are uncovered (`CurrentMeasure/index.ts:8`), keeps `src/index.tsx` outside `include` (bootstrap only; `App` composition is tested via `app.test.tsx`), and keeps `deferDetachedDialogShow.ts` included despite its 31.57% partial coverage — it is a temporary upstream workaround (`:3`) whose detached-dialog retry needs real dialog-connection timing, so silently excluding it to raise the percentage would be dishonest; it leaves with the upstream fix instead. No thresholds are added: none are configured today, and inventing a gate is a separate policy decision from confirming the existing reporting works.
- **CI wiring needs confirmation, not changes** — root `npm run ci` already runs the sole workspace package's full lint/build/`test:ci` chain non-cached via Turbo, and lefthook pre-commit runs the same root command. This plan verifies and documents that rather than editing `$METRO/package.json`, `turbo.json`, or `lefthook.yml`.

### Knowledge to Update

- `$APP/knowledge/design/testing-and-mocking.md` — reflect the consolidated surface and any double improvements: shared-helper locations under `$APP/src/test/helpers/` (transport reset/repeat/loop-start drivers, timeline fixtures, recording samplers, browser/DOM helpers) with per-suite local `vi.mock('tone')` factories retained, the Settings UI → Start/loop/tempo seam cases in `VisualizationScreen.test.tsx`, and the coverage facts (include/exclude lists, type-only exclusion, `src/index.tsx` and `src/test/**` unmeasured, no thresholds configured, root `npm run ci` verification). Contract pins and fidelity limits unchanged (iteration `confirm-coverage-and-ci-wiring`).

### Follow Ups

- **Complete MVP Cleanup** — runs against the consolidated test surface.

### Feedback

- None.
