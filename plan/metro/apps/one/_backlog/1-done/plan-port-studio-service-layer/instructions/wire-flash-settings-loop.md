# Instructions: `wire-flash-settings-loop`

**Plan:** `port-studio-service-layer`

**Iteration Id:** `wire-flash-settings-loop`

**Plan file:** `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/wire-flash-settings-loop__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `wire-flash-settings-loop`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence, the commit hash and message, and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                     |
| ------------ | ------------------------------------------------ | ------------------------------------------- |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context.  |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.   |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.            |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.              |
| `$POC`       | `checkouts/studio/apps/sandbox`                  | Studio Sandbox PoC; port source, read-only. |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                 |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `wire-flash-settings-loop`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Point the UI at the new time source: Flash beats and bar position derive from `Transport.time` via the CurrentMeasure selector, and settings signature edits apply at the next loop while tempo stays live.

This is iteration 5 of the 5-iteration plan **Port Studio Service Layer**. It ports the `CurrentMeasure` selector pattern, drives `VisualizationScreen`/`BeatSpaces` inputs from transport `FooTime` instead of service-local counters, and makes Settings signature edits write the configured song part signature (rebuilding the Timeline) while the sounding signature — and therefore Flash — only changes when the loop wraps.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md` — the plan being executed; read the Summary, iteration `wire-flash-settings-loop`, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-application/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-solidjs/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-jsx/art/index.md`

Plan knowledge (port source, Tone typings, product knowledge):

- `$POC/src/audio/services/README.md`
- `$POC/src/audio/types.ts`
- `$POC/src/audio/time/utils.ts`
- `$POC/src/audio/time/constants.ts`
- `$POC/src/audio/services/Transport/Transport.ts`
- `$POC/src/audio/services/Transport/createTransportSchedule.ts`
- `$POC/src/audio/services/Transport/private/toToneTime.ts`
- `$POC/src/audio/services/Transport/fromToneTime.ts`
- `$POC/src/audio/services/Timeline/Timeline.ts`
- `$POC/src/audio/services/Timeline/private/makeMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makePreRollMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makeArrangementMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makeFallbackMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makePostRollMeasures.ts`
- `$POC/src/audio/services/Song/Song.ts`
- `$POC/src/audio/services/Song/private/makeArrangementTrackEvent.ts`
- `$POC/src/audio/services/SongParts/SongParts.ts`
- `$POC/src/audio/services/CurrentMeasure/CurrentMeasure.ts`
- `$POC/src/audio/services/CurrentMeasure/private/eventContainsMeasure.ts`
- `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- `$POC/src/data/songs/Metro/index.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Clock.js`
- `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts`
- `$METRO/node_modules/tone/build/esm/core/type/Time.js`
- `$APP/knowledge/design/ux-mvp.md`
- `$APP/knowledge/design/overview.md`
- `$APP/knowledge/design/components.md`
- `$APP/knowledge/adr/tonejs.md`
- `$PROJECT/knowledge/planning/roadmap.md`

Iteration files to modify:

- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts` (create)
- `$APP/src/app/audio/services/CurrentMeasure/types.ts` (create)
- `$APP/src/app/audio/services/CurrentMeasure/index.ts` (create)
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` (create)
- `$APP/src/app/screens/VisualizationScreen.tsx`
- `$APP/src/app/screens/VisualizationScreen.test.tsx`
- `$APP/src/app/settings/SettingsForm.tsx`
- `$APP/src/app/settings/SettingsForm.test.tsx`
- `$APP/src/app/audio/services/Transport/createTransportService.ts` (only if the timing guard needs adjustment; verify first)
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts` (only if the timing guard needs adjustment; verify first)
- `$APP/src/app/flash/BeatSpaces.test.tsx` (must stay unchanged; run it)

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root.

### Verifying Completion

From `$APP`:

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

Focused tests for this iteration (from `$APP`):

```bash
npm run test -- src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/flash/BeatSpaces.test.tsx
```

Formatting before verification (from `$APP`): run `npx prettier --write` on every created or modified file.

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration adds the CurrentMeasure selector, rewires the Visualization screen to transport time, moves Settings signature edits to the configured song part, verifies the next-loop timing guard, and pins everything with tests.

- Step 1 / 10 — Confirm dependency, setup, and baseline
- Step 2 / 10 — Add CurrentMeasure service (`$APP/src/app/audio/services/CurrentMeasure/`)
- Step 3 / 10 — Rewire `VisualizationScreen.tsx` derivations to transport time
- Step 4 / 10 — Move Settings signature edits to the configured song part (`SettingsForm.tsx`)
- Step 5 / 10 — Verify the Transport loop-window timing guard
- Step 6 / 10 — Verify Start/Stop UX semantics
- Step 7 / 10 — Add/update unit tests
- Step 8 / 10 — Verify BeatSpaces remains props-only
- Step 9 / 10 — Format, run focused tests, and run `$APP` `npm run ci`
- Step 10 / 10 — Commit `wire-flash-settings-loop`

## Steps

### Step `1 / 10` — Confirm dependency, setup, and baseline

Read every file under `## Mandatory Reading`.

Dependency gate: this iteration depends on `rewire-metronome-consumer`. Confirm these exist in `$APP` and that its commit is present in `$METRO` git history (`git -C $METRO log --oneline`):

- `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` (uses `createTransportSchedule`, own sampler, derived `currentBeat`, exposes `isReady`)
- `$APP/src/app/audio/services/Sampler/createSamplerService.ts` (exposes `createSampler`; slot API retired unless the previous iteration reported the escape hatch)
- `$APP/src/app/audio/services/Transport/index.ts` (exports `transportService`, `createTransportService`, `createTransportSchedule`, constants)
- `$APP/src/app/audio/services/Timeline/index.ts` (exports `timelineService`, `getLoopWindow`, `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`)
- `$APP/src/app/audio/services/Song/index.ts` (exports `songService`, `DEFAULT_SONG`, `createSongService`)
- `$APP/src/app/audio/services/SongParts/index.ts` (exports `songPartsService`, `DEFAULT_PART_ID`)
- `$APP/src/app/audio/services/Signature/index.ts` (exports `signatureService`, `createSignatureService`, `DEFAULT_SIG_NUM`, `DEFAULT_SIG_DIV`, `SUPPORTED_SIG_NUMS`, `SUPPORTED_SIG_DIVS`)

If any is missing, REPORT A BLOCKER and stop.

From `$METRO`, run `npm ci`. From `$APP`, run `npm run ci` to confirm the baseline is green; if already red, record the exact output and do not fix unrelated failures.

Work on branch `main` in `$METRO`.

### Step `2 / 10` — Add CurrentMeasure service (`$APP/src/app/audio/services/CurrentMeasure/`)

Create the folder ported from `$POC/src/audio/services/CurrentMeasure/` with explicit factory dependencies (no `inject()`):

- `types.ts`:
  ```ts
  import type { FooMeasure } from '../../types';
  import type { TransportService } from '../Transport/types';
  import type { TimelineService } from '../Timeline/types';

  export type CurrentMeasureServiceDependencies = {
    timelineService: Pick<TimelineService, 'createTimelineTrack'>;
    transportService: Pick<TransportService, 'time' | 'loopCount'>;
  };

  export type CurrentMeasureService = {
    currentMeasure: () => FooMeasure | undefined;
    currentMeasureIndex: () => number;
    isPreRoll: () => boolean;
    preRollCount: () => number;
    loopCount: () => number;
    isPostRoll: () => boolean;
  };
  ```
- `createCurrentMeasureService.ts`: factory `createCurrentMeasureService({ timelineService, transportService }: CurrentMeasureServiceDependencies): CurrentMeasureService`:
  - `currentMeasure()`: `const timeline = timelineService.createTimelineTrack(); const index = transportService.time().measure; return findMeasure(timeline, index);`
  - `currentMeasureIndex()`: the current measure's `index`, or `-1` when undefined.
  - `isPreRoll()`: `transportService.time().measure < 0`.
  - `preRollCount()`: `timelineService.createTimelineTrack().offset` (4 for the default timeline).
  - `loopCount()`: `transportService.loopCount()` (delegates to the Transport service).
  - `isPostRoll()`: `currentMeasure()?.end === true`.
    - This is the deliberate correction of the PoC formula `time.measure >= measures.length + offset`, which double-counts the pre-roll offset. Pin the corrected behaviour with a test.
- `index.ts`:
  - Export `createCurrentMeasureService` and its types.
  - Export the singleton:
    ```ts
    export const currentMeasureService = createCurrentMeasureService({
      timelineService,
      transportService,
    });
    ```
    using the `timelineService` from `../Timeline` and `transportService` from `../Transport` singletons.
- Do not port `private/eventContainsMeasure.ts` (not needed by this service).

### Step `3 / 10` — Rewire `VisualizationScreen.tsx` derivations to transport time

In `$APP/src/app/screens/VisualizationScreen.tsx`, keep all handlers, labels, the error alert, and disabled states unchanged. Replace only the beat/spaces derivations:

- Import `currentMeasureService` from `../audio/services/CurrentMeasure`, `transportService` from `../audio/services/Transport`, and keep `signatureService` as the fallback.
- Add:
  ```ts
  const beatsPerMeasure = () =>
    transportService.isPlaying()
      ? signatureService.num()
      : (currentMeasureService.currentMeasure()?.signature.num ?? signatureService.num());

  const currentBeat = () => {
    const t = transportService.time();
    return t.measure < 0 ? 1 : Math.min(t.beat + 1, beatsPerMeasure());
  };
  ```
  Why: settings edits rebuild the Timeline immediately, so `currentMeasure().signature.num` would show a queued signature before the loop wraps. While playing, the sounding `signatureService.num()` (pushed by Transport at barlines/`loopStart`) is authoritative; while stopped, the configured `currentMeasure().signature.num` applies immediately. This preserves the Decision **Signature changes apply next loop**.
- Feed these to `BeatSpaces` and the beat text:
  - `<BeatSpaces beatsPerMeasure={beatsPerMeasure()} currentBeat={currentBeat()} />`
  - `Beat {currentBeat()} of {beatsPerMeasure()}`
- Remove the `signatureService.num()` / `metronomeService.currentBeat()` derivations from those two places (`metronomeService` is still used for `isPlaying`, `start`, and `stop`).
- Do NOT change `$APP/src/app/flash/BeatSpaces.tsx`; it is props-only.

### Step `4 / 10` — Move Settings signature edits to the configured song part (`SettingsForm.tsx`)

In `$APP/src/app/settings/SettingsForm.tsx`:

- The displayed numerator/denominator come from the configured part:
  ```ts
  const configuredSignature = () =>
    songPartsService.parts().find(part => part.id === DEFAULT_PART_ID)?.signature ?? {
      num: DEFAULT_SIG_NUM,
      div: DEFAULT_SIG_DIV,
    };
  ```
  Import `DEFAULT_PART_ID` and `songPartsService` from `../audio/services/SongParts`, `songService` from `../audio/services/Song`, and `DEFAULT_SIG_DIV`, `DEFAULT_SIG_NUM`, `SUPPORTED_SIG_DIVS`, `SUPPORTED_SIG_NUMS` from `../audio/services/Signature`.
- `handleNumChange(value)`: parse with the existing `parseNumber`; keep the existing integer and `SUPPORTED_SIG_NUMS.includes(num)` validation; on success call `songService.updatePartSignature(DEFAULT_PART_ID, { ...configuredSignature(), num })`.
- `handleDivChange(value)`: parse; keep `SUPPORTED_SIG_DIVS.includes(div)`; on success call `songService.updatePartSignature(DEFAULT_PART_ID, { ...configuredSignature(), div })`.
- `NumberInput` value for "Beats per measure" uses `String(configuredSignature().num)`; `Select` value for "Beat unit" uses `String(configuredSignature().div)`.
- The sounding `signatureService` is no longer written by the UI at all. Transport pushes it at barlines/`loopStart`, so the form may legitimately show a queued signature that differs from Flash while playing.
- Tempo handlers and the tempo field are unchanged and stay live through the Transport tempo effect.
- When stopped, an edit applies on next start because `stop()` rewinds to the loop start and the first `processTimeline` pushes the rebuilt first measure's signature (and the screen's stopped derivation reads `currentMeasure`).

### Step `5 / 10` — Verify the Transport loop-window timing guard

Inspect `$APP/src/app/audio/services/Transport/createTransportService.ts` and confirm:

- The loop effect tracks only `loop().on` and `loopCount()` — never the Timeline memo directly. It must read the latest timeline inside `untrack(() => timelineService.createTimelineTrack())` so a bare timeline rebuild cannot move `loopStart`/`loopEnd` mid-cycle or jump the position.
- The loop effect reapplies `loopStart`/`loopEnd` only when the loop toggles or at `loopStart` (which increments `loopCount`), using `getLoopWindow(latestTimeline)`.
- Schedules re-arm from the rebuilt timeline only at `loopStart` or `jumpToTime` resets (`resetSchedules`), never on a bare timeline rebuild.
- The sounding Timeline snapshot is refreshed at creation/`jumpToTime`/`start` when stopped/`loopStart` and used for `fromToneTime`, `findMeasure`, `resetSchedules`, `schedule`, and `tick`, so a mid-cycle signature edit cannot change beat mapping or push a new signature mid-loop.

If the implementation already satisfies all of this (as instructed by `port-transport-scheduler`), make no change. If it does not, adjust the Transport service and its tests so that a mid-cycle `songService.updatePartSignature` does not change `loopStart`/`loopEnd` or the sounding signature until the captured `loopStart` handler fires, then record the adjustment in the report.

### Step `6 / 10` — Verify Start/Stop UX semantics

Verify (and cover with the tests in Step 7):

- Stop calls `transportService.stop()`, which pauses and rewinds to `TRANSPORT_START` (`'100:0:0'`), so Flash returns to beat 1 of the still-sounding signature while beat spaces remain rendered.
- Start begins playback from the loop start (the transport keeps its current position, which Stop reset to `TRANSPORT_START`).
- Existing labels (`Playing`/`Stopped`, `Beat X of Y`), the failure alert (`Failed to start metronome.`), and disabled states on Start/Stop are preserved.
- No count-in screen behaviour is added; pre-roll measures stay structural.

### Step `7 / 10` — Add/update unit tests

Follow Metro test conventions (descriptions start with `WHEN`/`GIVEN`/`FOR`, separated blocks).

#### `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` (create)

Use the real Timeline factory with the seeded default song (`songService`/`signatureService` singletons or fresh seeded factories) and a signal-backed minimal transport double exposing only `time()` and `loopCount()` accessors. Cover:

- `currentMeasure()` and `currentMeasureIndex()` track the transport `time` signal (e.g. measure 0 at `{ measure: 0, beat: 0, frame: 0 }` returns arrangement measure 0 and index 0).
- Pre-roll detection: negative measure (e.g. `{ measure: -1, beat: 0, frame: 0 }`) returns a pre-roll measure, `isPreRoll()` true, `isPostRoll()` false.
- `preRollCount()` is 4 (timeline `offset`).
- `isPostRoll()` is true only on the end measure (default song: measure index 1 is the post-roll end measure, so `{ measure: 1, ... }` → true; measure 0 and pre-roll → false).
- `loopCount()` delegates to the transport double's `loopCount()` (change signal and assert).

#### `$APP/src/app/screens/VisualizationScreen.test.tsx` (update)

Keep the existing render setup and existing mocks/helpers. Update/update/add cases:

- Drive UI refresh by setting `transportMock.position` and invoking the captured `'32n'` repeat callback; use the `'4n'` tick for audio/signature pushes (the repeat callbacks are registered on the app transport singleton at module import, so keep the iteration 3 test setup that does not clear them).
- Assert beat spaces and `Beat X of Y` follow transport time: at default 4/4, position `'100:0:0'` shows beat 1 of 4, position `'101:0:0'` shows beat 2 of 4 with beat space states `is-previous`/`is-current`/`is-upcoming`.
- A signature edit queued while playing (through the Settings controls or `songService.updatePartSignature(DEFAULT_PART_ID, { num: 3, div: 4 })`) keeps the old beat count (`Beat X of 4` and 4 beat spaces) until the captured `loopStart` handler fires; after setting `transportMock.position = '100:0:0'`, firing `transportHandlers.loopStart`'s handler, and flushing, Flash resets to beat 1 with the new count (`Beat 1 of 3` and 3 beat spaces).
- Stop resets to beat 1 while keeping the beat spaces rendered: tick to a later beat, click Stop, assert `Beat 1 of N`, `Stopped`, and the spaces remain.
- Keep all existing error/start/restart/sampler tests green, updating their expected sampler calls for iteration 4's `C1`/`C2` behaviour if not already done.

#### `$APP/src/app/settings/SettingsForm.test.tsx` (update)

- `afterEach` must reset BOTH:
  - the configured signature: `songService.updatePartSignature(DEFAULT_PART_ID, { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV });`
  - the sounding store: the existing `signatureService.setSignature({ num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV });` reset, kept.
- "renders the current signature" seeds the configured part (`songService.updatePartSignature(DEFAULT_PART_ID, { num: 6, div: 8 })`) instead of the sounding store, and asserts the controls show 6/8.
- Num/div edits update the configured part signature in `songPartsService` (find `DEFAULT_PART_ID`) and do NOT immediately change sounding `signatureService.num()`/`div()`.
- Tempo edits remain immediate (`tempoService.bpm()` changes).
- Unsupported numerator/denominator inputs still leave the configured signature unchanged (update assertions that previously checked `signatureService` to check the configured part signature).

#### `$APP/src/app/flash/BeatSpaces.test.tsx`

Leave the file unchanged; run it to prove the props-only boundary held.

### Step `8 / 10` — Verify BeatSpaces remains props-only

Confirm `$APP/src/app/flash/BeatSpaces.tsx` and `BeatSpaces.test.tsx` are unchanged from `HEAD` (`git diff -- apps/one/src/app/flash/BeatSpaces.tsx apps/one/src/app/flash/BeatSpaces.test.tsx` must be empty).

### Step `9 / 10` — Format, run focused tests, and run `$APP` `npm run ci`

From `$APP`:

1. Run `npx prettier --write` on all created/modified files.
2. Run the focused tests:
   ```bash
   npm run test -- src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/flash/BeatSpaces.test.tsx
   ```
3. Run the full package verification:
   ```bash
   npm run ci
   ```
   It MUST pass.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only in-scope files changed.

### Step `10 / 10` — Commit `wire-flash-settings-loop`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `wire-flash-settings-loop`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(flash): Drive Flash from transport time and next-loop signatures.

- Derive beats from CurrentMeasure and transport time.
- Apply signature edits at next loop; keep tempo live.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration:
   ```bash
   git add apps/one/src/app/audio/services/CurrentMeasure apps/one/src/app/screens/VisualizationScreen.tsx apps/one/src/app/screens/VisualizationScreen.test.tsx apps/one/src/app/settings/SettingsForm.tsx apps/one/src/app/settings/SettingsForm.test.tsx
   ```
   (Add `apps/one/src/app/audio/services/Transport/createTransportService.ts` and its test only if Step 5 required an adjustment.)
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   build(flash): Drive Flash from transport time and next-loop signatures.

   - Derive beats from CurrentMeasure and transport time.
   - Apply signature edits at next loop; keep tempo live.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `CurrentMeasure` exposes `currentMeasure`, `currentMeasureIndex`, `isPreRoll`, `preRollCount`, `loopCount`, and `isPostRoll`; `isPostRoll()` is `currentMeasure()?.end === true` (not the PoC formula); `index.ts` exports the factory and `currentMeasureService` singleton built from the Timeline and Transport singletons.
- Verify `VisualizationScreen.tsx` derives `beatsPerMeasure` from the sounding `signatureService` while playing and the configured current measure while stopped, derives `currentBeat` from `transportService.time()` (pre-roll → 1, clamped to beats), feeds `BeatSpaces` and `Beat X of Y`, keeps handlers/labels/error/disabled states, and leaves `BeatSpaces.tsx` unchanged.
- Verify `SettingsForm.tsx` displays and edits the configured `DEFAULT_PART_ID` part signature through `songService.updatePartSignature`, keeps existing validation, does not write the sounding `signatureService`, and leaves tempo live.
- Verify the Transport timing guard: loop effect tracks only `loop().on` and `loopCount()`, reads the timeline untracked, and a mid-cycle signature edit does not change `loopStart`/`loopEnd` or the sounding signature until `loopStart`; schedules re-arm only at `loopStart`/`jumpToTime`.
- Verify Stop resets Flash to beat 1 keeping the beat spaces rendered, Start resumes from the loop start, and existing labels/alerts/disabled states are intact.
- Verify all four focused test suites pass, including unchanged `BeatSpaces.test.tsx`, and `$APP` `npm run ci` passes, with exact commands and counts recorded in the report.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/wire-flash-settings-loop__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
