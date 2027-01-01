# Plan: Consolidate Flash Tests

**ID:** `consolidate-flash-tests`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consolidate coverage for the complete MVP interaction surface.

**Description:** Test Flash rendering, playback synchronisation, settings editing, controls, and About navigation.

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

Consolidate the automated coverage of the integrated Flash MVP interaction surface: beat-space rendering, playback synchronisation, settings editing, Start/Stop controls, and Visualization/About navigation. The Flash screen, beat state, and Flash-to-playback binding are delivered; the Settings overlay is `DONE` (`tempo-input`, `signature-inputs`, and the `ui-review` pair session complete); Start/Stop and About navigation already exist. This plan turns the scattered assertions into scoped, per-behaviour tests and folds in the deferred test findings from the Flash plans, without changing product behaviour.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated MVP interaction-surface tests.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Test beat-state rendering with scoped, per-behaviour cases.
- Test playback synchronisation, split by advancement, Stop reset, and restart.
- Test settings overlay input and application to the reactive tempo and signature services.
- Test Start/Stop controls and Flash reset.
- Test Visualization/About navigation and the default-route composition.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Render Flash Screen (DONE). Flash regions and screen layout exist.
- Plan: Render Beat State (DONE). Beat-space rendering and states exist.
- Plan: Connect Flash to Playback (DONE). Playback-to-Flash synchronisation exists.
- Plan: Implement Metronome Settings Overlay (DONE). Editable BPM and signature inputs are delivered, including the `ui-review` polish and fixes.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`
- Plan: Render Flash Screen (DONE) — `$PROJECT/_backlog/1-done/plan-render-flash-screen/plan.md`
- Plan: Render Beat State (DONE) — `$PROJECT/_backlog/1-done/plan-render-beat-state/plan.md`
- Plan: Connect Flash to Playback (DONE) — `$PROJECT/_backlog/1-done/plan-connect-flash-to-playback/plan.md`
- Plan: Implement Metronome Settings Overlay (DONE) — `$PROJECT/_backlog/1-done/plan-implement-metronome-settings-overlay/plan.md`
- Plan: Implement Start and Stop Controls (DONE, superseded by the audible proof) — `$PROJECT/_backlog/6-plan/plan-implement-start-and-stop-controls/plan.md`
- Plan: Implement Visualization About Button (DONE, superseded by Phase 1) — `$PROJECT/_backlog/6-plan/plan-implement-visualization-about-button/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- Design: Metro One Application Structure — `$APP/knowledge/design/overview.md`
- ADR: Metro One Tone.js Playback Services — `$APP/knowledge/adr/tonejs.md`
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`
- Conventions: TypeScript Testing — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Items:

| Iteration / Instructions                                                                   | Status |
| ------------------------------------------------------------------------------------------ | ------ |
| Iteration: Consolidate Beat-Space Coverage (inlined in iteration)                          | `DONE` |
| Iteration: Split Flash Playback Coverage (inlined in iteration)                            | `DONE` |
| Iteration: Consolidate Settings Coverage `./instructions/consolidate-settings-coverage.md` | `DONE` |
| Iteration: Consolidate Application Surface Coverage (inlined in iteration)                 | `DONE` |

### Iteration: Consolidate Beat-Space Coverage

**Id:** `consolidate-beat-space-coverage`

**Status:** `DONE`

**Purpose:** Make the `BeatSpaces` tests isolated and behaviour-specific so rendering and state regressions fail locally.

**Description:** Scope every query to the rendered beat list, split the combined count/numbering and state-mapping cases into per-behaviour tests, and keep the custom-property assertion.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- In `$APP/src/app/flash/BeatSpaces.test.tsx`, render each case into a container owned by the test and query within it instead of `document.body`.
- Split the space-count and numbering coverage into one case per configured measure: 4/4, an odd numerator (3), and the 12-beat maximum; each case asserts one list item per beat and the 1-based numbers.
- Split the state mapping into explicit first-beat, middle-beat, last-beat, and default-current-beat cases.
- Keep the `--beats` custom-property assertion scoped to the rendered list and assert the list's accessible name.
- Do not change `$APP/src/app/flash/BeatSpaces.tsx`, its styles, or dependencies; this iteration changes tests only.

**Instructions:**

Execute the Changes above in `$APP` (inside `$METRO`); do not move this plan or edit the milestone/index.

## Mandatory Reading

::READ `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` (Conventions) — Test naming, structure, mocking, and style rules.

- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`

Before starting:

- Confirm `$APP/src/app/flash/BeatSpaces.tsx` and `$APP/src/app/flash/BeatSpaces.test.tsx` exist and that the current suite is green.
- From `$METRO`, run `npm ci` if dependencies are not installed.
- Do not change production components, styles, dependencies, or lockfiles.

Steps:

1. Render each case into a container element created by the test (appended to `document.body` as the mount point, removed on cleanup) and query within that container; remove `document.body`-wide queries and per-case `innerHTML` resets.
2. Ensure the count/numbering coverage is one case per configured measure: 4/4, an odd numerator (3), and the 12-beat maximum. Each case asserts one list item per beat and the 1-based numbers. These cases already exist as separate cases; keep that split and re-scope their queries per step 1 instead of merging or duplicating them.
3. Ensure the state mapping is covered by explicit first-beat, middle-beat, last-beat, and default-current-beat cases (also already separate; keep and re-scope them).
4. Keep the custom-property case scoped to the rendered list and assert the list's accessible name (the rendered `ol` carries `aria-label="Beats"`, queried within the case container).
5. From `$APP`, run `npm run test -- src/app/flash/BeatSpaces.test.tsx` and confirm every case passes.

After executing:

- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- Commit `consolidate-beat-space-coverage` with the message `test(flash): Consolidate beat-space rendering coverage.` and the `NOPUSH` policy; do not push.

**Dependencies:**

- None.

#### Commits:

| ID                                | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| --------------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `consolidate-beat-space-coverage` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `5d98219f41a55d76d75fa6bb817451fe73c48986` | `COMMITTED` |

##### Commit: `consolidate-beat-space-coverage`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(flash): Consolidate beat-space rendering coverage.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Every `BeatSpaces` case queries only its own rendered container.
- Count/numbering is covered for 4/4, an odd numerator, and the 12-beat maximum; state mapping is covered for the first, a middle, the last, and the default beat.
- The `--beats` custom property and the list's accessible name are asserted.
- No production file changes; the worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: Split Flash Playback Coverage

**Id:** `split-flash-playback-coverage`

**Status:** `DONE`

**Purpose:** Localise playback-synchronisation failures by splitting the combined beat-integration test into per-behaviour cases.

**Description:** Extract shared render/start setup in `$APP/src/app/screens/VisualizationScreen.test.tsx`, split advancement, Stop reset, and restart into separate tests, and scope beat-state queries to the beat-space region.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Extract a shared setup for rendering `App`, flushing startup, starting the metronome, and disposing/restoring stubs per case.
- Scope beat-state queries to the `[data-flash-beat-spaces]` region instead of `document.body`.
- Split the combined integration test into separate advancement, Stop reset, and restart cases.
- Fold the existing Stop case's assertions into the Stop-reset case and remove the duplicate test.
- Preserve the Tone-startup failure case, the sample-trigger case, the screen-structure case, and the two existing signature-application cases (stopped: the sounding store updates immediately; playing: Flash keeps the old count until `loopStart` fires).
- Do not change `$APP/src` production source.

**Instructions:**

Execute the Changes above in `$APP` (inside `$METRO`); do not move this plan or edit the milestone/index.

## Mandatory Reading

::READ `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` (Conventions) — Test naming, structure, mocking, and style rules.

- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`

Before starting:

- Confirm `$APP/src/app/screens/VisualizationScreen.test.tsx` and its helpers are green before changing them.
- Preserve the existing `vi.mock('tone', ...)` wiring when extracting any setup helper: `getDraw: () => drawMock` and `getTransport: () => transportMock` (from `$APP/src/test/helpers/transport/transportMock.ts`, with `scheduledRepeats` from `$APP/src/test/helpers/transport/scheduledRepeats.ts`). The ported Transport service calls `getDraw().schedule(...)` (`drawMock` executes the callback immediately) and `transport.getTicksAtTime(...)`.
- From `$METRO`, run `npm ci` if dependencies are not installed.
- Do not change production source, dependencies, or lockfiles.

Steps:

1. Extract per-case setup helper(s) that install the browser stubs, set the `/` location, render `App`, flush startup, and return the disposal and restore handles; start the metronome only in cases that play (the Tone-startup-failure, screen-structure, and pre-Start signature cases must not be forced through a started variant). Preserve the existing per-case sampler handling (`findSamplerBySource(...).options.onload()` before/with the started cases that assert samples) and the `beforeEach`/`afterEach` transport-mock and service resets.
2. Scope the beat-state query helper to `[data-flash-beat-spaces] li`.
3. Split the combined test into three cases — advancement, Stop reset, and restart — driving ticks the current way: set `transportMock.position` (e.g. `'100:0:0'`, then `'101:0:0'`) and then invoke the latest `'4n'` callback collected in `scheduledRepeats` with a scheduled-seconds number (e.g. `1.25`, `1.5`). The mock's `getTicksAtTime` ignores its argument and derives ticks from `position` (or from `transportTicksMock.value` when set), so set position/ticks before invoking; do not pass a position/tick object as the callback argument. Restart reuses the single `'4n'` repeat (the `'4n'` repeat count stays `1`; no new repeat is scheduled) and advances again the same way.
4. Fold the assertions of the existing Stop test into the Stop-reset case and delete the now-duplicated test.
5. Keep the Tone-startup failure, sample-trigger, and screen-structure cases unchanged in intent, and keep the two signature-application cases unchanged in intent: the stopped case pushes the sounding signature immediately, and the playing case keeps the old beat count while driving `'32n'` refresh repeats until the `loopStart` handlers in `transportHandlers.loopStart` are invoked with Tone-style `(tickTime, transportSeconds)` arguments (e.g. `handler(1, 60)`) after setting `transportMock.position`.
6. From `$APP`, run `npm run test -- src/app/screens/VisualizationScreen.test.tsx` and confirm every case passes.

After executing:

- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- Commit `split-flash-playback-coverage` with the message `test(flash): Split playback synchronisation coverage per behaviour.` and the `NOPUSH` policy; do not push.

**Dependencies:**

- None.

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| ------------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `split-flash-playback-coverage` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `f1c4416ceb6ddea05feb6301736c146551289675` | `COMMITTED` |

##### Commit: `split-flash-playback-coverage`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(flash): Split playback synchronisation coverage per behaviour.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Advancement, Stop reset, and restart each fail independently.
- Beat-state queries are scoped to the beat-space region.
- No production source changes; the worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: Consolidate Settings Coverage

**Id:** `consolidate-settings-coverage`

**Status:** `DONE`

**Purpose:** Cover the editable Settings overlay end to end: open, edit BPM and time signature, apply to the reactive services, and close.

**Description:** Extend the settings tests delivered by `implement-metronome-settings-overlay` with application-boundary cases proving edited values reach the Tempo and Signature services and the Flash beat spaces, including invalid input.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/consolidate-settings-coverage.md`

**Changes:**

- Extend `$APP/src/app/settings/SettingsForm.test.tsx` for BPM and time-signature application, invalid values ignored, and service defaults reset between cases.
- Extend `$APP/src/app/screens/VisualizationScreen.test.tsx` with an open → edit → apply → close case while stopped: applying a signature numerator pushes the sounding signature immediately and re-renders the matching number of beat spaces (while playing it would only apply at the next `loopStart`, already covered by the existing signature cases in that file), and applying a BPM reaches `tempoService.bpm()`.
- Keep the app-level Settings open/close case in `$APP/src/app.test.tsx` as the route-level smoke check; do not duplicate the form cases there.

**Dependencies:**

- Plan: Implement Metronome Settings Overlay `$PROJECT/_backlog/1-done/plan-implement-metronome-settings-overlay/plan.md` must be `DONE`; the settings inputs and their tests must exist.
- Iteration: Split Flash Playback Coverage `split-flash-playback-coverage` (extends the same `VisualizationScreen.test.tsx`).

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| ------------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `consolidate-settings-coverage` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `4aa5dc133c9c25a8c307b30b5175c0261400ce20` | `COMMITTED` |

##### Commit: `consolidate-settings-coverage`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(settings): Consolidate settings overlay coverage.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- BPM and time-signature edits reach the owning services; invalid values are ignored.
- Applying a signature numerator while stopped re-renders the matching beat-space count (the sounding signature is pushed immediately; while playing it applies only at the next `loopStart`).
- The route-level Settings open/close case still passes.
- No production source changes; the worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: Consolidate Application Surface Coverage

**Id:** `consolidate-app-surface-coverage`

**Status:** `DONE`

**Purpose:** Make the application-shell tests focused per behaviour, with route, controls, and About navigation asserted separately.

**Description:** Rework `$APP/src/app.test.tsx` into isolated per-behaviour cases for the default route, Start control, beat spaces, Settings open/close, and About navigation, asserting location separately from landmark labels.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Split the combined mount case into separate cases: heading, Start control, Visualization landmark, and default beat-space count.
- Assert the default `/` location separately from the Visualization landmark label, and assert heading count and text separately.
- Prefer semantic role/accessible-name queries over raw tag/text filtering where the DOM exposes them.
- Keep the Settings open/close and About `/` → `/about` → `/` flows as separate cases with their own setup and cleanup.
- Do not change `$APP/src` production source.

**Instructions:**

Execute the Changes above in `$APP` (inside `$METRO`); do not move this plan or edit the milestone/index.

## Mandatory Reading

::READ `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` (Conventions) — Test naming, structure, mocking, and style rules.

- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`

Before starting:

- Confirm `$APP/src/app.test.tsx` is green before changing it.
- Preserve the existing `vi.mock('tone', ...)` wiring (`getDraw: () => drawMock`, `getTransport: () => transportMock`, plus the Sampler/context doubles) when extracting any per-case setup; the ported services call `getDraw().schedule(...)`.
- Confirm `implement-metronome-settings-overlay` is `DONE`; its iterations edit the Settings assertions in the same `$APP/src/app.test.tsx`. If it is not, REPORT A BLOCKER and stop.
- From `$METRO`, run `npm ci` if dependencies are not installed.
- Do not change production source, dependencies, or lockfiles.

Steps:

1. Split the combined mount case into one case each for the heading, the Start control, the Visualization landmark, and the default beat-space count.
2. Assert `window.location.pathname` separately from the Visualization landmark label, and assert heading count and heading text separately.
3. Prefer queries by semantic role and accessible name where the DOM exposes them; keep raw selectors only where no role exists.
4. Keep the Settings open/close and About navigation flows as separate cases, each with its own render, stub installation, and cleanup.
5. From `$APP`, run `npm run test -- src/app.test.tsx` and confirm every case passes.

After executing:

- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- Commit `consolidate-app-surface-coverage` with the message `test(one): Consolidate application surface coverage.` and the `NOPUSH` policy; do not push.

**Dependencies:**

- Plan: Implement Metronome Settings Overlay must be `DONE`; it edits the Settings assertions in the same `$APP/src/app.test.tsx`.

#### Commits:

| ID                                 | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| ---------------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `consolidate-app-surface-coverage` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `880bf5fdc8f12823a8aae1f7b8e17898c6cfeb3d` | `COMMITTED` |

##### Commit: `consolidate-app-surface-coverage`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
test(one): Consolidate application surface coverage.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Heading, Start control, Visualization landmark, and beat-space count are separate cases.
- Route location is asserted separately from the landmark label.
- Settings open/close and About navigation remain covered as separate flows.
- No production source changes; the worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

## Work

### Next

All four iterations are `DONE`: `consolidate-beat-space-coverage` → `split-flash-playback-coverage` → `consolidate-settings-coverage` → `consolidate-app-surface-coverage`.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New product behaviour** — this plan consolidates coverage; it does not add new MVP features.
- **Browser audio/listening evidence** — automated tests do not replace the manual listening evidence already required by playback proof work.
- **Playback service or UI architecture rewrites** — limit changes to tests and minimal testability seams justified by the consolidated coverage.
- **SCSS custom-property rename** — renaming `--beats` to the conventions-required `--__beats` is a production style change tracked by the milestone follow-up, not test consolidation.

### Evidence

- Beat-state rendering tests cover current, previous, and upcoming states per behaviour and are scoped to their rendered containers.
- Settings tests cover BPM and time-signature input and application to reactive services, including the Flash beat-space reaction.
- Start/Stop tests cover playback start, stop, and Flash reset to beat 1 as separate behaviours.
- Navigation tests cover Visualization/About flow and return path.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- Flash screen, beat state, and Flash-to-playback are delivered; settings editing is delivered and `DONE` (inputs plus the `ui-review` pair session: layout spacing, dialog reopen fix, live tempo).
- Start/Stop controls and Visualization/About navigation already exist in the current app (delivered by the audible proof and Phase 1 screen shell); consolidated tests should cover these existing behaviours in the final Flash context rather than depending on the superseded Start/Stop/About implementation outlines.
- Deferred test findings from the Flash plans: `BeatSpaces` queries `document.body` instead of the rendered list; the beat-integration test combines advancement, Stop reset, and restart; the screen tests query the document instead of the beat-space region. These are folded into this plan.
- The `--beats` SCSS custom property does not follow the `--__` internal-prefix convention, but fixing it changes production styles and the test assertion; it stays with the milestone follow-up.
- The audible proof added focused playback interaction tests; this plan consolidates coverage across the complete MVP surface once Flash and settings are integrated.

### Decisions

- **Consolidate after integration** — write the consolidated surface tests after the Flash and settings behaviours exist, avoiding speculative tests for undelivered UI.
- **Reality over milestone outline deps** — do not depend on the superseded Start/Stop and About implementation plans; depend on the actual remaining Flash/settings deliverables.
- **Fold in test-only findings** — fix test scoping and split combined per-behaviour cases here; leave production-style findings to their own follow-up.
- **One unit under test per file** — keep `BeatSpaces`, `VisualizationScreen`, Settings, and the application shell in their own focused test files.

### Knowledge to Update

- Update `$APP/knowledge/design/overview.md` or `$APP/knowledge/design/components.md` only if test consolidation reveals a stable naming/ownership clarification worth recording.

### Follow Ups

- **Update Flash Knowledge** captures the integrated screen and interaction model after tests consolidate.
- **Rename the `--beats` SCSS property** to the conventions-required `--__beats` prefix, updating `BeatSpaces.module.scss` and its test assertion; tracked by the milestone follow-up.
- Tighten the "no mode selector" assertion if a non-`select` visualisation-mode selector is ever introduced.

### Feedback

- None.
