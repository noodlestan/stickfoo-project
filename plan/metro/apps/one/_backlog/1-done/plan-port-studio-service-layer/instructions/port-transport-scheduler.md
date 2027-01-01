# Instructions: `port-transport-scheduler`

**Plan:** `port-studio-service-layer`

**Iteration Id:** `port-transport-scheduler`

**Plan file:** `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-transport-scheduler__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `port-transport-scheduler`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `port-transport-scheduler`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Replace Metro One's thin Transport wrapper with the Studio PoC scheduler — signal store, quarter-note event tick, 32nd-note UI time refresh, schedule registry, timeline-computed looping, live tempo sync — and adapt the Metronome minimally to the new `schedule()` API in the same iteration so playback keeps clicking signature beats.

This is iteration 3 of the 5-iteration plan **Port Studio Service Layer**. It ports `Transport.ts`, its store, `shouldTrigger`, and `createTransportSchedule`, converting every deprecated `Transport` singleton reference to the `getTransport()` instance (Metro already migrated in `fd8e596`), setting `timeSignature = 1` so Tone's first position component reads as cumulative quarters, and computing the loop window from the Timeline instead of the PoC hardcoded `100:0:0`–`104:0:0`. The old `scheduleBeat`/`unscheduleBeat`/`setBpm` wrapper API is retired here with no compatibility shims; the Metronome's interim per-beat BPM sync is removed because the Transport tempo effect supersedes it.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md` — the plan being executed; read the Summary, iteration `port-transport-scheduler`, Findings, and Decisions.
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

Plan knowledge (port source, Tone typings, product knowledge):

- `$POC/src/audio/services/README.md`
- `$POC/src/audio/types.ts`
- `$POC/src/audio/time/utils.ts`
- `$POC/src/audio/time/constants.ts`
- `$POC/src/audio/services/Transport/Transport.ts`
- `$POC/src/audio/services/Transport/createTransportSchedule.ts`
- `$POC/src/audio/services/Transport/constants.ts`
- `$POC/src/audio/services/Transport/types.ts`
- `$POC/src/audio/services/Transport/private/shouldTrigger.ts`
- `$POC/src/audio/services/Transport/private/store.tsx`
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
- `$POC/src/audio/services/Metronome/Metronome.ts`
- `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- `$POC/src/audio/services/Tone/Tone.ts`
- `$POC/src/data/songs/Metro/index.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Clock.js`
- `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts`
- `$METRO/node_modules/tone/build/esm/core/type/Time.js`
- `$METRO/node_modules/tone/build/esm/core/util/Emitter.d.ts`
- `$APP/knowledge/design/ux-mvp.md`
- `$PROJECT/knowledge/planning/roadmap.md`

Iteration files to modify:

- `$APP/src/app/audio/services/Transport/types.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.ts`
- `$APP/src/app/audio/services/Transport/index.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts`
- `$APP/src/app/audio/services/Transport/constants.ts`
- `$APP/src/app/audio/services/Tone/createToneService.ts`
- `$APP/src/app/audio/services/Tone/createToneService.test.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`
- `$APP/src/app/audio/services/Metronome/index.ts`
- `$APP/src/app/screens/VisualizationScreen.test.tsx`
- `$APP/src/test/helpers/transport/transportMock.ts`
- `$APP/src/test/helpers/transport/scheduledBeats.ts` (delete)
- `$APP/src/test/helpers/transport/scheduledRepeats.ts` (create)
- `$APP/src/app/audio/services/Timeline/types.ts` (to obtain `TimelineService` type)
- `$APP/src/app/audio/time/utils.ts` (to obtain `toToneTime`/`fromToneTime`)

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
npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Tone/createToneService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.test.tsx
```

Formatting before verification (from `$APP`): run `npx prettier --write` on every created or modified file.

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration replaces the Transport service, adds the schedule registry and `createTransportSchedule`, sets `timeSignature = 1` in the Tone service, adapts the Metronome minimally, and updates the transport test doubles and affected tests.

- Step 1 / 11 — Confirm dependency, setup, and baseline
- Step 2 / 11 — Rewrite `Transport/types.ts`
- Step 3 / 11 — Rewrite `Transport/createTransportService.ts`
- Step 4 / 11 — Add `private/shouldTrigger.ts`, `createTransportSchedule.ts`, and update `Transport/index.ts`
- Step 5 / 11 — Set `timeSignature = 1` in `Tone/createToneService.ts` and update its test
- Step 6 / 11 — Adapt Metronome minimally (`createMetronomeService.ts` and `Metronome/index.ts`)
- Step 7 / 11 — Update Transport test doubles (`scheduledRepeats`, `transportMock`, delete `scheduledBeats`)
- Step 8 / 11 — Rewrite/update the Transport, Metronome, and VisualizationScreen tests
- Step 9 / 11 — Verify no deprecated `Transport` singleton imports remain
- Step 10 / 11 — Format, run focused tests, and run `$APP` `npm run ci`
- Step 11 / 11 — Commit `port-transport-scheduler`

## Steps

### Step `1 / 11` — Confirm dependency, setup, and baseline

Read every file under `## Mandatory Reading`.

Dependency gate: this iteration depends on `port-timeline-services`. Confirm these exist in `$APP` and that its commit is present in `$METRO` git history (`git -C $METRO log --oneline`):

- `$APP/src/app/audio/services/Song/index.ts`
- `$APP/src/app/audio/services/SongParts/index.ts`
- `$APP/src/app/audio/services/Timeline/index.ts` (exports `timelineService`, `getLoopWindow`, `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`)
- `$APP/src/app/audio/services/Signature/index.ts` (accepts `{ songService }`, exports `signatureService`, `DEFAULT_SIGNATURE`, `DEFAULT_SIGNATURE_EVENTS`)
- `$APP/src/app/audio/services/Transport/constants.ts`
- `$APP/src/app/audio/services/Timeline/private/getLoopWindow.ts`

If any is missing, REPORT A BLOCKER and stop.

From `$METRO`, run `npm ci`. From `$APP`, run `npm run ci` to confirm the baseline is green; if already red, record the exact output and do not fix unrelated failures.

Work on branch `main` in `$METRO`.

### Step `2 / 11` — Rewrite `Transport/types.ts`

Replace the old `BeatCallback`/`scheduleBeat`/`unscheduleBeat`/`setBpm` API with the PoC-shaped types, using Metro names and explicit dependencies.

Required exports:

```ts
import type { Accessor } from 'solid-js';

import type { FooInterval, FooTime } from '../../types';
import type { SignatureService } from '../Signature/types';
import type { TempoService } from '../Tempo/types';
import type { TimelineService } from '../Timeline/types';

export type TransportFunction = (currentTime: number, time: FooTime) => void;

export type TransportSchedule = {
  id: number;
  fn: TransportFunction;
  interval: FooInterval;
  next: FooTime;
};

export type TransportServiceDependencies = {
  timelineService: TimelineService;
  signatureService: SignatureService;
  tempoService: TempoService;
};

export type TransportService = {
  isPlaying: Accessor<boolean>;
  time: Accessor<FooTime>;
  loopCount: Accessor<number>;
  isLooping: Accessor<boolean>;
  start: () => void;
  stop: () => void;
  rewind: () => void;
  goTo: (time: FooTime, interrupt?: boolean) => void;
  setLoopOn: (on: boolean) => void;
  schedule: (fn: TransportFunction, interval: FooInterval) => number;
  unschedule: (id: number) => void;
  onSkip: (fn: (time: FooTime) => void) => VoidFunction;
};
```

Delete `BeatCallback`, `scheduleBeat`, `unscheduleBeat`, and `setBpm`. The PoC `toggle` maps onto Metro's existing `start`/`stop` pair; do not add `toggle`.

If `$APP/src/app/audio/services/Timeline/types.ts` does not yet export `TimelineService`, add the exported type there (`export type TimelineService = { createTimelineTrack: Accessor<TimelineTrack> }`) before importing it.

### Step `3 / 11` — Rewrite `Transport/createTransportService.ts`

Rewrite the factory to the PoC scheduler with explicit dependencies:

```ts
export function createTransportService(
  dependencies: TransportServiceDependencies,
): TransportService;
```

Requirements:

- Destructure `{ timelineService, signatureService, tempoService }` and obtain Tone's transport once inside the factory with `const transport = getTransport();` (import `{ getTransport } from 'tone'`). Never import the deprecated `Transport` singleton.
- Per-instance state (replace the PoC module-level `transportStore` and `schedules`/`counter`; no `private/store.tsx` file is needed):
  - `const [isPlaying, setIsPlaying] = createSignal(false);`
  - `const [time, setTime] = createSignal<FooTime>({ measure: 0, beat: 0, frame: 0 });`
  - `const [loop, setLoop] = createSignal<TransportLoop>({ on: false, start: { measure: 0, beat: 0, frame: 0 }, end: { measure: 1, beat: 0, frame: 0 } });`
  - `const [loopCount, setLoopCount] = createSignal(0);`
  - `const schedules: TransportSchedule[] = [];` and `let counter = 0;`
  - `const skipListeners = new Set<(time: FooTime) => void>();` (do NOT add `@solid-primitives/event-bus`).
- Keep a per-instance sounding Timeline snapshot:
  - `let soundingTimeline = timelineService.createTimelineTrack();`
  - Refresh it with `timelineService.createTimelineTrack()` in `jumpToTime`, in `start()` when not already playing (so edits made while stopped apply on next start), and in the `loopStart` handler.
  - Use the snapshot for `fromToneTime`, `findMeasure`, `findFirstMeasure`, `resetSchedules`, `schedule`, and the `tick`'s `addInterval` calls. This keeps a timeline rebuild from changing beat mapping or signatures mid-loop; the rebuilt timeline is picked up at the next `jumpToTime`/`start`/`loopStart`.
- `setLoopOn(on: boolean)`: `setLoop(previous => ({ ...previous, on }))`, preserving `start`/`end`.
- `resetSchedules(newTime: FooTime)`: for each schedule, compute `next = nextDivision(soundingTimeline, newTime, schedule.interval)` and assign it back.
- `jumpToTime(target: FooTime)`:
  - Refresh `soundingTimeline`, find `measure = findMeasure(soundingTimeline, target.measure)`; return if missing.
  - `transport.position = toToneTime(soundingTimeline, target);`
  - `setTime(target);`
  - `signatureService.setSignature(measure.signature);`
  - `resetSchedules(target);`
- `rewind()`: `jumpToTime(TRANSPORT_START)`. Call `rewind()` once during factory creation (PoC parity).
- `goTo(target, interrupt?)`: if `!isPlaying() || interrupt`, call `jumpToTime(target)`.
- `start()`:
  - If not currently playing, refresh `soundingTimeline` first.
  - `transport.start();`
  - `setIsPlaying(true);`
  - Position is preserved. Do NOT rewind on start.
- `stop()`:
  - `transport.pause();`
  - `jumpToTime(TRANSPORT_START);`
  - `setIsPlaying(false);`
  - Never call Tone `transport.stop()`, which resets ticks to 0 — invalid at the 100-quarter offset. This preserves the UI reset-to-beat-1 behaviour.
- `schedule(fn, interval)`:
  - `const id = counter++;`
  - Compute `time = fromToneTime(transport, soundingTimeline)` and `next = nextDivision(soundingTimeline, time, interval)`.
  - Push `{ id, fn, interval, next }` and return `id`.
- `unschedule(id)`:
  - Find the schedule by id; remove it when present; no-op when absent (do not use the PoC's `splice(index, Number(index > -1))`).
- `onSkip(fn)`:
  - Add `fn` to `skipListeners`; return an unsubscribe function that deletes it.
- `processTimeline()`:
  - `const timeline = soundingTimeline;`
  - `const time = fromToneTime(transport, timeline);`
  - `const measure = findMeasure(timeline, time.measure);`
  - When `measure` is found: `setTime(time)` and, only when `time.beat === 0 && time.frame === 0`, `signatureService.setSignature(measure.signature)`.
  - Return `{ timeline, time, measure }`.
- `tick(currentTime: number)`:
  - `const { timeline, time, measure } = processTimeline();`
  - If `!measure || (measure.end && time.beat > 0)`: `transport.pause(); setIsPlaying(false); return;` — no rewind and no schedule firing (PoC `toggle()`-pause behaviour for finite non-looping playback). This is unreachable while the Metro loop is on, since Tone jumps at `loopEnd`.
  - For each schedule, if `shouldTrigger(schedule, time)` is true: call `schedule.fn(currentTime, time)` and set `schedule.next = addInterval(timeline, schedule.next, schedule.interval)`.
- `loopStart` handler:
  - Register once with `transport.on('loopStart', handleLoopStart)`.
  - Refresh `soundingTimeline`, compute `time = fromToneTime(transport, soundingTimeline)`, call `resetSchedules(time)`, push the first loop measure's signature (`findFirstMeasure(soundingTimeline).signature`) with `signatureService.setSignature(...)`, increment `loopCount` (`setLoopCount(count => count + 1)`), and emit to every skip listener with that `time`.
  - Unregister on dispose with `onCleanup(() => transport.off('loopStart', handleLoopStart))` (Tone 14.9 `Emitter.off(event, callback)` exists; see `$METRO/node_modules/tone/build/esm/core/util/Emitter.d.ts`).
  - Note: `setLoopCount` re-runs the loop effect below, which refreshes `loopStart`/`loopEnd` from the latest timeline at the loop wrap.
- Factory-scope effects with cleanup:
  - Tempo effect: `createEffect(() => { transport.bpm.value = tempoService.bpm(); });` — applies the initial bpm on creation and live changes without restart; the Tempo store stays Tone-free.
  - Loop effect: track `loop().on` and `loopCount()` — and ONLY those signals; do not track the timeline memo. Read the latest timeline with `untrack(() => timelineService.createTimelineTrack())` and compute `getLoopWindow(timeline)`:
    - When `on` is true: set `transport.loop = true`, `transport.loopStart` to the string `` `${startBeat}:0:0` ``, and `transport.loopEnd` to `` `${endBeat}:0:0` `` (quarters, valid under `timeSignature = 1`).
    - When `on` is false: `transport.loopEnd = TRANSPORT_MAX_TONE_TIME` (PoC parity; do not toggle `transport.loop` in the off branch).
    - Track both signals at the top of the effect (for example `const on = loop().on; const count = loopCount(); if (count < 0) return;`) so a `loopStart` increments the count and reapplies the window from the rebuilt timeline at the loop wrap only.
  - Musical-event repeat effect: `createEffect(() => { const id = transport.scheduleRepeat(tick, '4n', 0); onCleanup(() => transport.clear(id)); });` — musical events only: `processTimeline()`, push the barline signature, fire due schedules via `shouldTrigger`, advance each `next` with `addInterval`. Do not move events to a `32n` tick.
  - UI-time repeat effect: `createEffect(() => { const id = transport.scheduleRepeat(processTimeline, '32n', 0); onCleanup(() => transport.clear(id)); });` — refreshes the `time` signal and barline signature for the UI; never fires schedules.
  - Use `onCleanup` (not returning a function from `createEffect`); tests that assert disposal wrap creation in `createRoot`.
- Return `{ isPlaying, time, loopCount, isLooping: () => loop().on, start, stop, rewind, goTo, setLoopOn, schedule, unschedule, onSkip }`.

### Step `4 / 11` — Add `private/shouldTrigger.ts`, `createTransportSchedule.ts`, and update `Transport/index.ts`

- Add `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts` porting the PoC verbatim:

  ```ts
  import type { FooTime } from '../../../types';
  import type { TransportSchedule } from '../types';

  export const shouldTrigger = (schedule: TransportSchedule, time: FooTime): boolean => {
    const { next: when } = schedule;
    return (
      time.measure > when.measure ||
      (time.measure === when.measure && time.beat > when.beat) ||
      (time.measure === when.measure && time.beat === when.beat && time.frame >= when.frame)
    );
  };
  ```

- Add `$APP/src/app/audio/services/Transport/createTransportSchedule.ts`:
  - Signature: `createTransportSchedule(transportService: TransportService, fn: TransportFunction, interval: FooInterval, shouldSchedule?: () => boolean): void`.
  - A Solid effect that schedules while `transportService.isPlaying()` and the predicate holds (or predicate absent), unscheduling on cleanup. The PoC `inject(Transport)` becomes the explicit first parameter:
    ```ts
    createEffect(() => {
      if (transportService.isPlaying() && (!shouldSchedule || shouldSchedule())) {
        const tickId = transportService.schedule(fn, interval);
        onCleanup(() => transportService.unschedule(tickId));
      }
    });
    ```
- Update `$APP/src/app/audio/services/Transport/index.ts`:
  - Export `createTransportService`, all constants from `./constants`, `createTransportSchedule`, `shouldTrigger` (if convenient), and the types from `./types`.
  - Create and export the singleton from the Timeline/Signature/Tempo singletons:
    ```ts
    export const transportService = createTransportService({
      timelineService,
      signatureService,
      tempoService,
    });
    transportService.setLoopOn(songService.loop().on);
    ```
    (`songService` imported from `../Song`, `timelineService` from `../Timeline`, `signatureService` from `../Signature`, `tempoService` from `../Tempo`.) This makes the seeded default song loop.
- Do not add any module-level mutable scheduler state outside the factory.

### Step `5 / 11` — Set `timeSignature = 1` in `Tone/createToneService.ts` and update its test

- In `$APP/src/app/audio/services/Tone/createToneService.ts`, inside `startToneContext()`, after `await Tone.context.resume();` succeeds, set `Tone.getTransport().timeSignature = 1;` using the same dynamic `tone` import (PoC `Tone.ts` parity — this makes position's first component cumulative quarters). Then `setIsReady(true)`.
- Update `$APP/src/app/audio/services/Tone/createToneService.test.ts`:
  - Extend the `vi.mock('tone', ...)` block to also return `getTransport: () => transportMocks.transportMock` (importing `$APP/src/test/helpers/transport/transportMock.ts`), or a local `{ timeSignature }` stub.
  - Reset `transportMock.timeSignature = 4` in `beforeEach`/`afterEach` so tests are independent.
  - Assert that after `await toneService.start()` the transport's `timeSignature` is `1`, and that a rejected `context.resume()` does not mark the service ready (existing rejection-free cases stay green).

### Step `6 / 11` — Adapt Metronome minimally (`createMetronomeService.ts` and `Metronome/index.ts`)

In `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`:

- Destructure `{ toneService, signatureService, samplerService, transportService }` — stop destructuring `tempoService` (the dependency stays in `MetronomeServiceDependencies` and in the construction; the next iteration reads `bpm()` again for offset math).
- Delete `handleBeat`, `nextBeat`, and the per-beat `tempoService.bpm()` / `transportService.setBpm(...)` sync. Keep `playbackGeneration`, `isPlaying`, and `currentBeat` signals.
- Replace the `scheduleBeat`/`unscheduleBeat` usage with registration inside `start()`:
  - Keep the existing start guard and the awaited `toneService.start()` generation check.
  - After `toneService.start()` succeeds and the generation guard passes:
    - `transportService.start();`
    - `scheduledId = transportService.schedule((currentTime, time) => { samplerService.playSample(time.beat + 1, currentTime); setCurrentBeat(time.beat + 1); }, 'beat');`
    - `setIsPlaying(true);`
- In `stop()`:
  - Increment `playbackGeneration`, unschedule the stored id if defined (`transportService.unschedule(scheduledId)`), call `transportService.stop()`, reset the visible beat to `1` (`setCurrentBeat(1)`), and set `isPlaying` to false.
- In `$APP/src/app/audio/services/Metronome/index.ts`:
  - Replace the inline `createTransportService()` with the exported `transportService` singleton (`import { transportService } from '../Transport';`).
  - Keep the two `samplerService.loadSample(...)` lines and the `MEASURE_START_SAMPLE_SLOT` / `ORDINARY_SAMPLE_SLOT` imports this iteration; they are removed by `rewire-metronome-consumer`.

### Step `7 / 11` — Update Transport test doubles (`scheduledRepeats`, `transportMock`, delete `scheduledBeats`)

Under `$APP/src/test/helpers/transport/` (note the `src/` prefix):

- Create `scheduledRepeats.ts` (renamed from `scheduledBeats.ts`):
  ```ts
  export type ScheduledRepeat = {
    callback: (scheduledTime: number) => void;
    interval: string;
  };

  /** Collects the repeats scheduled through the Transport double. */
  export const scheduledRepeats: ScheduledRepeat[] = [];
  ```
- Extend `transportMock.ts` into a Tone Transport double with:
  - `bpm: transportBpmMock`
  - `position: '100:0:0'` (mutable; tests assign new values)
  - `loop: false`
  - `loopStart: '0:0:0'`
  - `loopEnd: '0:0:0'`
  - `timeSignature: 4`
  - `start: vi.fn<() => void>()`
  - `pause: vi.fn<() => void>()`
  - `stop: vi.fn<() => void>()`
  - `on(event, callback)` capturing handlers into an exported `transportHandlers` record, e.g. `export type TransportHandler = (...args: unknown[]) => void; export const transportHandlers: Record<string, TransportHandler[]> = {};`
  - `off(event, callback)` removing the handler from `transportHandlers`
  - `scheduleRepeat(callback, interval)` capturing `{ callback, interval }` into `scheduledRepeats` and returning the id (`scheduledRepeats.length`, i.e. ids are index + 1)
  - `clear: vi.fn<(id: number) => void>()`
  - Keep the existing `as unknown as typeof Transport` cast pattern; adjust only if lint/type-check rejects it.
- Delete `scheduledBeats.ts` and its `ScheduledBeat` type. Update all imports in this iteration's Transport, Metronome, and VisualizationScreen tests.

Reset responsibilities for tests:

- Unit tests that create fresh services per test reset `scheduledRepeats.length = 0`, `transportHandlers` entries, `transportMock.position = '100:0:0'`, `transportMock.loop = false`, `transportMock.loopStart = '0:0:0'`, `transportMock.loopEnd = '0:0:0'`, `transportMock.timeSignature = 4`, and `transportBpmMock.value = 120` in `beforeEach` BEFORE creating the service (factory effects register repeats and the `loopStart` handler at creation).
- `VisualizationScreen.test.tsx` imports the app singleton, which registers its `4n`/`32n` repeats and `loopStart` handler at module import time: in that file do NOT clear `scheduledRepeats` or `transportHandlers` in `beforeEach` (you may reset `transportMock.position`, `loop`, `loopStart`, `loopEnd`, `timeSignature`, and `transportBpmMock.value`).

### Step `8 / 11` — Rewrite/update the Transport, Metronome, and VisualizationScreen tests

All tests follow Metro conventions (descriptions starting `WHEN`/`GIVEN`/`FOR`, separated blocks, externalised doubles).

#### `$APP/src/app/audio/services/Transport/createTransportService.test.ts` (rewrite)

Mock `tone` with `getTransport: () => transportMock` and `vi.mock('../../../../test/helpers/...')` paths as in the current test. Use a stub `timelineService` returning fixture `TimelineTrack` objects (structural cast such as `as unknown as TimelineService`) for scheduler unit tests, and the real Timeline factory for the loop-window case. Cover:

- Creation registers both repeats (`scheduledRepeats` contains one `'4n'` and one `'32n'`), rewinds `transportMock.position` to `'100:0:0'`, registers one `loopStart` handler, and does not call `transportMock.start`.
- Tempo signal changes reach `transportBpmMock.value` without restarting playback: create with default 100 (effect sets 100), call `tempoService.setBpm(140)` and assert 140 with `transportMock.start` not called. A custom tempo (e.g. 132) is applied on creation.
- Schedules fire at beat and eighth `FooTime` divisions: schedule callbacks with intervals `'beat'` and `'eighth'`; set `transportMock.position` and invoke the captured `'4n'` callback (`scheduledRepeats` entry with interval `'4n'`). Remember `fromToneTime` reads first component + sixteenths/4, so positions are `'100:0:0'` (measure 0 beat 0 frame 0), `'100:0:2'` (frame 0.5), `'101:0:0'` (beat 1 at div 4). Assert each schedule fires at the expected positions and not before its `next` division.
- Firing the captured `loopStart` handler resets schedules (`nextDivision` per schedule), pushes the first-measure signature into `signatureService`, increments `loopCount` (e.g., 0 → 1), and emits skip listeners with the loop-start `FooTime` (from `fromToneTime`).
- The loop effect sets `transportMock.loop === true`, `loopStart === '100:0:0'`, and `loopEnd === '104:0:0'` for the seeded/default 4/4 timeline when `setLoopOn(true)`; for a single 4/8 measure it yields `loopStart === '100:0:0'` and `loopEnd === '102:0:0'`; `setLoopOn(false)` sets `loopEnd === '99999:0:0'`.
- `stop()` calls `transportMock.pause()` (never `transportMock.stop()`), rewinds to `'100:0:0'` (TRANSPORT_START / loop start of the default song), sets `isPlaying()` false, and pushes the first measure's signature.
- Signature store changes only at barlines: with a fixture `4/4` measure 0 (`startBeat 100`, `beats 4`) and `3/4` measure 1 (`startBeat 104`, `beats 3`), set `signatureService` to a distinct value; a tick at `'100:0:2'` (beat 0 frame 0.5) does not change it; a tick at `'100:0:0'` pushes 4/4; a tick at `'104:0:0'` pushes 3/4.
- `unschedule(id)` stops the callback from firing on later ticks; unscheduling an unknown id is a no-op.
- Loop-off end measure pauses without firing: with an end measure (e.g. index 1, `end: true`, `startBeat 104`, `beats 4`), `setLoopOn(false)`, set position `'105:0:0'` (end measure beat 1) and invoke the `'4n'` callback; `transportMock.pause` is called, `isPlaying()` is false, and no scheduled callback ran.
- Disposal: wrap creation in `createRoot(dispose => { createTransportService(deps); return dispose; })`, call the returned dispose function, and assert `transportMock.clear` was called for both repeats and `transportMock.off('loopStart', ...)` was called.

#### `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` (update)

Keep `createSamplerServiceDouble` with `RecordingSamplerDouble` (slot API still exists this iteration) and the tone mock. Replace `createTransportService()` with `createTransportService({ timelineService: stubTimelineService, signatureService, tempoService })`. Cover:

- Creation is inert/stopped at beat one (`currentBeat() === 1`, no context resume, no `transportMock.start`).
- Start unlocks Tone (`contextResumeMock` called), starts the transport (`transportMock.start`), and becomes playing. The tempo effect has already applied the default/custom BPM to `transportBpmMock.value` without any explicit BPM call from Metronome.
- Stopping during Tone startup keeps the generation guard: no `transportMock.start`, `isPlaying()` false, no sampler calls; adjust old assertions away from `scheduleBeat`/`clear` (Transport registers its `4n`/`32n` repeats on creation, so assert `transportStartMock` not called and sampler not called instead).
- Driving beats by setting `transportMock.position` and invoking the captured `'4n'` callback:
  - With a `signatureService` of `{ num: 8, div: 8 }` and a scheduler fixture timeline measure 0 `{ startBeat: 100, beats: 8, signature: { num: 8, div: 8 } }` (the fixture's `beats` spans the eight FooTime beats so `addInterval` stays inside measure 0) plus end measure index 1 `{ startBeat: 108, beats: 8, end: true }`, walk positions `'100:0:0'`, `'100:0:2'`, `'101:0:0'`, `'101:0:2'`, `'102:0:0'`, `'102:0:2'`, `'103:0:0'`, `'103:0:2'`; assert `currentBeat()` walks `1` to `8`, the measure-start slot sampler plays for beat 1 and the ordinary slot sampler for beats 2–8, with `currentTime` forwarded.
  - Fire the captured `loopStart` handler (set `transportMock.position = '100:0:0'` first) and invoke the `'4n'` callback at `'100:0:0'`: the measure-start sampler plays again and `currentBeat()` resets to `1`.
- Stop unschedules: after start and one tick, call `stop()`; assert `transportMock.pause` called, position reset to `'100:0:0'`, `currentBeat()` 1, `isPlaying()` false, and further `'4n'` ticks record no sampler calls.

#### `$APP/src/app/screens/VisualizationScreen.test.tsx` (mechanical update)

- Import `scheduledRepeats` (and `transportHandlers` if needed) instead of `scheduledBeats`.
- Do NOT clear `scheduledRepeats` or `transportHandlers` in `beforeEach` (the app's `transportService` singleton registered them at module import). Reset `transportMock.position = '100:0:0'`, `transportMock.loop = false`, `transportMock.loopStart = '0:0:0'`, `transportMock.loopEnd = '0:0:0'`, `transportMock.timeSignature = 4`, and `transportBpmMock.value = 120`. Keep `vi.clearAllMocks()`.
- Add a helper to select the repeat callback by interval (e.g. `scheduledRepeats.filter(candidate => candidate.interval === interval).at(-1)`), throwing when undefined. Select the `'4n'` callback for ticks and the `'32n'` callback for UI refreshes.
- Before every invocation set `transportMock.position` to the target `FooTime` under `timeSignature = 1`. At the default 4/4: `'100:0:0'` = beat 1, `'101:0:0'` = beat 2.
- Keep beat-text, flash-state, and sampler-slot assertions' intent unchanged this iteration:
  - Starting playback still schedules one `4n` repeat (filter `scheduledRepeats` by interval `'4n'` and assert length 1), applies BPM 100, and advances the visible beat when the `4n` callback fires at the corresponding positions.
  - There is no new Tone repeat on restart after Stop: the same `4n` callback is reused; after restart, invoke it again with position `'100:0:0'` then `'101:0:0'` to advance Flash.
  - Stop still resets the visible beat to 1 while the beat spaces remain rendered.

### Step `9 / 11` — Verify no deprecated `Transport` singleton imports remain

From `$METRO`, search the ported/app code for deprecated Tone `Transport` imports:

```bash
grep -rn "from 'tone'" apps/one/src
```

Confirm every Tone usage in ported code uses `getTransport()` (or `context`, `Sampler`, etc.), never importing `{ Transport }` from `'tone'`. The only allowed Tone imports are the public APIs already used (`getTransport`, `context`, `Sampler`) and type imports.

### Step `10 / 11` — Format, run focused tests, and run `$APP` `npm run ci`

From `$APP`:

1. Run `npx prettier --write` on all created/modified files.
2. Run the focused tests:
   ```bash
   npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Tone/createToneService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.test.tsx
   ```
3. Run the full package verification:
   ```bash
   npm run ci
   ```
   It MUST pass.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only in-scope files changed.

### Step `11 / 11` — Commit `port-transport-scheduler`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `port-transport-scheduler`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(transport): Port timeline scheduler and looping from Studio PoC.

- Schedule musical events at 4n and refresh UI time at 32n.
- Compute loop window from Timeline; sync tempo and barline signatures live.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/src/app/audio/services/Transport apps/one/src/app/audio/services/Tone apps/one/src/app/audio/services/Metronome apps/one/src/app/audio/services/Timeline/types.ts apps/one/src/app/audio/time/utils.ts apps/one/src/app/screens/VisualizationScreen.test.tsx apps/one/src/test/helpers/transport
   ```
   (Only include `Timeline/types.ts` / `time/utils.ts` if you actually had to modify them; do not stage unrelated files.)
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   build(transport): Port timeline scheduler and looping from Studio PoC.

   - Schedule musical events at 4n and refresh UI time at 32n.
   - Compute loop window from Timeline; sync tempo and barline signatures live.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `TransportService` exposes `isPlaying`, `time`, `loopCount`, `isLooping`, `start`, `stop`, `rewind`, `goTo`, `setLoopOn`, `schedule`, `unschedule`, `onSkip`; the old `scheduleBeat`/`unscheduleBeat`/`setBpm`/`BeatCallback` API is gone with no compatibility shims.
- Verify `createTransportService` uses `getTransport()`, per-instance state and schedules, registers `4n` and `32n` repeats with cleanup, syncs tempo live, computes loop window from `getLoopWindow`, pauses without rewind on the end measure, pauses plus rewinds on stop, handles `loopStart` (reset schedules, first-measure signature, `loopCount` increment, skip listeners), and does not track the timeline memo in the loop effect.
- Verify the sounding Timeline snapshot is refreshed at creation/jump/start-when-stopped/loopStart and used for time mapping, schedules, and ticks, so a timeline rebuild cannot change behaviour mid-loop.
- Verify `private/shouldTrigger.ts` is ported verbatim and `createTransportSchedule.ts` takes `transportService` explicitly and unschedules on cleanup.
- Verify `Tone/createToneService.ts` sets `getTransport().timeSignature = 1` after a successful `context.resume()`; its test asserts 1.
- Verify the Metronome adapter schedules via `transportService.schedule(..., 'beat')` after `transportService.start()`, unschedules on stop, no longer reads/writes tempo through the transport, and `Metronome/index.ts` uses the exported `transportService` singleton while keeping the two `loadSample` calls.
- Verify the Transport test doubles are under `$APP/src/test/helpers/transport/`, `scheduledRepeats.ts` replaces `scheduledBeats.ts` (deleted), `transportMock.ts` includes `position`, `loop`, `loopStart`, `loopEnd`, `timeSignature`, `start`/`pause`/`stop`, `on`/`off`, `scheduleRepeat`, `clear`, and `transportHandlers`.
- Verify no deprecated `{ Transport } from 'tone'` import remains in Metro One source.
- Verify focused tests and `$APP` `npm run ci` pass, with the exact commands and counts recorded in the report.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-transport-scheduler__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
