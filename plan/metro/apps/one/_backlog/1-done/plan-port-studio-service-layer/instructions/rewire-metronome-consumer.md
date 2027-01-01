# Instructions: `rewire-metronome-consumer`

**Plan:** `port-studio-service-layer`

**Iteration Id:** `rewire-metronome-consumer`

**Plan file:** `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/rewire-metronome-consumer__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `rewire-metronome-consumer`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence, the commit hash and message, and a **Blockers** section (write `NONE` when there are none). If the Sampler slot-API grep escape hatch below fires, record it explicitly in the report.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `rewire-metronome-consumer`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the Metronome a timeline consumer: scheduled per beat through `createTransportSchedule`, generating accent-pattern notes with div-aware subdivisions, and ending the counter-wrap implementation.

This is iteration 4 of the 5-iteration plan **Port Studio Service Layer**. It ports `getMetronomeNotes` (accent table, velocities) with Metro frame semantics and arithmetic audio-time offsets, generalizes the PoC subdivision rule (only `div` 8) to `div` 16, constructs the Metronome's own `C1`/`C2` sampler via the PoC sampler factory, and retires the slot sampler API once its last production consumer (the Metronome) has moved.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md` — the plan being executed; read the Summary, iteration `rewire-metronome-consumer`, Findings, and Decisions.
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
- `$POC/src/audio/services/Sampler/Sampler.ts`
- `$POC/src/data/songs/Metro/index.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Clock.js`
- `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts`
- `$METRO/node_modules/tone/build/esm/core/type/Time.js`
- `$APP/knowledge/design/ux-mvp.md`
- `$PROJECT/knowledge/planning/roadmap.md`

Iteration files to modify:

- `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts` (create)
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`
- `$APP/src/app/audio/services/Metronome/types.ts`
- `$APP/src/app/audio/services/Metronome/index.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`
- `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts` (create)
- `$APP/src/app/audio/services/Sampler/createSamplerService.ts`
- `$APP/src/app/audio/services/Sampler/types.ts`
- `$APP/src/app/audio/services/Sampler/index.ts`
- `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`
- `$APP/src/app/audio/services/Sampler/constants.ts` (delete when all constants are retired)
- `$APP/src/app/screens/VisualizationScreen.test.tsx`
- `$APP/src/test/helpers/sampler/ToneSamplerDouble.ts`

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
npm run test -- src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts src/app/screens/VisualizationScreen.test.tsx
```

Formatting before verification (from `$APP`): run `npx prettier --write` on every created or modified file.

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration adds `getMetronomeNotes`, replaces the slot sampler with the PoC `createSampler` factory, rewires the Metronome as a `createTransportSchedule` consumer, and updates tests/doubles.

- Step 1 / 10 — Confirm dependency, setup, and baseline
- Step 2 / 10 — Add `Metronome/private/getMetronomeNotes.ts`
- Step 3 / 10 — Extend Sampler with `createSampler` and retire the slot API
- Step 4 / 10 — Rewire `Metronome/createMetronomeService.ts`, `types.ts`, and `Metronome/index.ts`
- Step 5 / 10 — Record velocity in `ToneSamplerDouble`
- Step 6 / 10 — Add/rewrite unit tests
- Step 7 / 10 — Verify slot-API retirement and production consumers
- Step 8 / 10 — Verify no playback wiring regressions
- Step 9 / 10 — Format, run focused tests, and run `$APP` `npm run ci`
- Step 10 / 10 — Commit `rewire-metronome-consumer`

## Steps

### Step `1 / 10` — Confirm dependency, setup, and baseline

Read every file under `## Mandatory Reading`.

Dependency gate: this iteration depends on `port-transport-scheduler`. Confirm these exist in `$APP` and that its commit is present in `$METRO` git history (`git -C $METRO log --oneline`):

- `$APP/src/app/audio/services/Transport/index.ts` exports `transportService`, `createTransportService`, `createTransportSchedule`, and constants.
- `$APP/src/app/audio/services/Transport/createTransportSchedule.ts`
- `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts`
- `$APP/src/test/helpers/transport/scheduledRepeats.ts`
- `$APP/src/app/audio/services/Metronome/index.ts` uses the exported `transportService` singleton.

If any is missing, REPORT A BLOCKER and stop.

From `$METRO`, run `npm ci`. From `$APP`, run `npm run ci` to confirm the baseline is green; if already red, record the exact output and do not fix unrelated failures.

Work on branch `main` in `$METRO`.

### Step `2 / 10` — Add `Metronome/private/getMetronomeNotes.ts`

Create `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts`.

Export:

```ts
export type MetronomeNote = {
  note: string;
  velocity: number;
  offsetSeconds: number;
};
```

Keep the PoC `steps` accent table (indexes 3–16) verbatim, including its 0-based accent lists:

```ts
const steps = [
  ,
  ,
  ,
  { accents: [1] }, // 3
  { accents: [2] }, // 4
  { accents: [2, 4] }, // 5
  { accents: [3] }, // 6
  { accents: [3, 5] }, // 7
  { accents: [3, 6] }, // 8
  { accents: [4, 7] }, // 9
  { accents: [4, 8] }, // 10
  { accents: [5, 8] }, // 11
  { accents: [5, 10] }, // 12
  { accents: [6, 11] }, // 13
  { accents: [6, 12] }, // 14
  { accents: [4, 10, 13] }, // 15
  { accents: [4, 10, 14] }, // 16
];
```

Requirements:

- Signature: `getMetronomeNotes(num: number, div: number, time: FooTime, bpm: number): MetronomeNote[]`.
- Return only the current beat's notes. The PoC's beat filter is replaced by generating the notes for `time.beat` directly (main note plus that beat's subdivision notes).
- Velocity rules, verbatim:
  - First beat (`beat === 0 && frame === 0`) → note `C1`, velocity `1`.
  - Subdivision frame (`frame > 0`) → note `C2`, velocity `0.2`.
  - Accented beat → note `C2`, velocity `1`.
  - Ordinary beat → note `C2`, velocity `0.5`.
  - The accent lookup is `steps[num]?.accents || []` and membership is `accents.includes(beat)` with the **0-based** `time.beat`. Keep the table exactly; do not renumber.
- Subdivisions, expressed in Metro beat-frame fractions (do NOT copy the PoC frame-`2` sixteenths encoding):
  - `div === 8` adds frame `0.5`.
  - `div === 16` adds frames `0.25`, `0.5`, `0.75`.
  - `div === 2` and `div === 4` add none.
  - The main note is always frame `0`.
- `offsetSeconds = frame * (4 / div) * (60 / bpm)`, computed arithmetically in quarter units. For the main note (frame `0`) the offset is `0`.
- Do NOT import Tone or any `tone/build/esm` path. Verify the installed 14.9 typings during implementation before considering any `Time` API; arithmetic is the planned path.
- No `console` logging.

### Step `3 / 10` — Extend Sampler with `createSampler` and retire the slot API

Rewrite the Sampler service to the PoC factory shape:

- `$APP/src/app/audio/services/Sampler/types.ts`:
  ```ts
  import type { Accessor } from 'solid-js';
  import type { Sampler, ToneAudioBuffer } from 'tone';

  export type SamplesMap = {
    [note: string]: string | AudioBuffer | ToneAudioBuffer;
  };

  export type SamplerOptions = { map: SamplesMap };

  export type SamplerInstance = {
    isReady: Accessor<boolean>;
    sampler: Sampler;
  };

  export type SamplerService = {
    createSampler: (options: SamplerOptions) => SamplerInstance;
  };
  ```
  Remove `SampleSlot` and `SampleSource`.
- `$APP/src/app/audio/services/Sampler/createSamplerService.ts`:
  - Keep the injected dependency signature `createSamplerService({ Sampler: SamplerImpl = Sampler }: SamplerServiceDependencies = {}): SamplerService` with `type SamplerServiceDependencies = { Sampler?: typeof Sampler }`.
  - Implement `createSampler({ map }: SamplerOptions): SamplerInstance`:
    - per-instance `const [isReady, setReady] = createSignal(false);`
    - `const sampler = new SamplerImpl(map, { onload: () => setReady(true) }).toDestination();`
    - return `{ isReady, sampler }`.
  - Remove `loadSample`, `isSampleReady`, `playSample`, and all slot state.
- `$APP/src/app/audio/services/Sampler/index.ts`:
  - Export `createSamplerService`, the new types, and `export const samplerService = createSamplerService();`.
  - Remove all constants exports and slot API exports.
- `$APP/src/app/audio/services/Sampler/constants.ts`: all constants (`ORDINARY_SAMPLE_SLOT`, `MEASURE_START_SAMPLE_SLOT`, `SAMPLE_NOTE`, `SAMPLE_DURATION`) are retired; delete the file once nothing imports it.

Escape hatch: planning verified the only production consumers of the slot API are the Metronome factory and `Metronome/index.ts`'s loading lines, both rewritten in Step 4. If implementation grep finds another production consumer, KEEP the slot API, say so in the report, and do not force this removal.

### Step `4 / 10` — Rewire `Metronome/createMetronomeService.ts`, `types.ts`, and `Metronome/index.ts`

`$APP/src/app/audio/services/Metronome/createMetronomeService.ts`:

- Destructure all dependencies, including `tempoService` again: `const { toneService, tempoService, signatureService, samplerService, transportService } = dependencies;`
- Read `tempoService.bpm()` only (offset math); never write to the Transport's bpm from the Metronome.
- Own sampler instance:
  ```ts
  const { isReady, sampler } = samplerService.createSampler({
    map: {
      C1: '/audio/metronome/click.wav',
      C2: '/audio/metronome/wood.mp3',
    },
  });
  ```
  The assets exist at `$APP/public/audio/metronome/click.wav` and `$APP/public/audio/metronome/wood.mp3`; do not port the PoC's bundled sample imports.
- Internal `const [isOn, setIsOn] = createSignal(false);` plus the `isPlaying` signal and `playbackGeneration` counter.
- `tick`:
  ```ts
  const tick = (currentTime: number, time: FooTime) => {
    const div = signatureService.div();
    for (const { note, velocity, offsetSeconds } of getMetronomeNotes(
      signatureService.num(),
      div,
      time,
      tempoService.bpm(),
    )) {
      sampler.triggerAttackRelease(note, `${div}n`, currentTime + offsetSeconds, velocity);
    }
  };
  ```
  Read `signatureService.num()` / `div()` at trigger time — the sounding signature that Transport pushed.
- Register once at factory scope:
  ```ts
  createTransportSchedule(transportService, tick, 'beat', () => isOn());
  ```
- `start()`:
  - Keep the `if (isPlaying()) return;` guard, the `playbackGeneration` capture, the awaited `toneService.start()`, and the generation/isPlaying guard after the await.
  - Then call `transportService.start(); setIsOn(true); setIsPlaying(true);`.
- `stop()`:
  - Increment `playbackGeneration`, set `isOn` false and `isPlaying` false, and call `transportService.stop()` (the schedule effect cleanup unschedules). Delete the manual schedule-id handling and all counter state (`nextBeat`, `scheduledBeatId`) from the previous iteration's adapter.
- Public API:
  - Keep `{ isPlaying, currentBeat, start, stop }` and add `isReady`.
  - Replace the `currentBeat` signal with a derivation of transport time:
    ```ts
    const currentBeat = () => {
      const t = transportService.time();
      return t.measure < 0 ? 1 : t.beat + 1;
    };
    ```
- `$APP/src/app/audio/services/Metronome/types.ts`: add `isReady: Accessor<boolean>` to `MetronomeService`. Keep `MetronomeServiceDependencies` with all five services (`toneService`, `tempoService`, `signatureService`, `samplerService`, `transportService`).
- `$APP/src/app/audio/services/Metronome/index.ts`:
  - Delete the two global `samplerService.loadSample(...)` lines and the `MEASURE_START_SAMPLE_SLOT`/`ORDINARY_SAMPLE_SLOT` imports.
  - Construct with the exported `transportService` singleton (no inline `createTransportService()`):
    ```ts
    export const metronomeService = createMetronomeService({
      toneService,
      tempoService,
      signatureService,
      samplerService,
      transportService,
    });
    ```

### Step `5 / 10` — Record velocity in `ToneSamplerDouble`

Update `$APP/src/test/helpers/sampler/ToneSamplerDouble.ts`:

- Add `velocity: number | undefined` to each entry of `triggerAttackReleaseCalls`.
- Change `triggerAttackRelease` to accept the fourth argument `velocity?: number` and push `{ note, duration, scheduledTime, velocity }`.
- Existing assertions that use `toEqual` on `triggerAttackReleaseCalls` must now include `velocity` for every call.

### Step `6 / 10` — Add/rewrite unit tests

Follow Metro test conventions (descriptions start with `WHEN`/`GIVEN`/`FOR`, setup/invocation/assertions separated by blank lines).

#### `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts` (create)

Cover:

- Accent velocities for numerators 5, 7, and 12, using the verbatim table:
  - `num: 5` accents beats 2 and 4 → velocity 1; beats 1 and 3 → 0.5.
  - `num: 7` accents beats 3 and 5 → velocity 1.
  - `num: 12` accents beats 5 and 10 → velocity 1.
- First beat (`beat: 0, frame: 0`) returns `C1` at velocity 1.
- Ordinary beats return `C2` at velocity 0.5.
- `div` 8 yields the halfway subdivision at velocity 0.2 with offset `0.5 * (4 / 8) * (60 / bpm)` (for example 0.25 s at bpm 60).
- `div` 16 yields frames `0.25`, `0.5`, `0.75` at velocity 0.2 with offsets `frame * (4 / 16) * (60 / bpm)` (for example 0.0625, 0.125, 0.1875 s at bpm 60).
- `div` 4 and `div` 2 yield no subdivision notes (only the main note at frame 0).
- Offsets scale inversely with the `bpm` argument (halving bpm doubles offsets).
- The main note's `offsetSeconds` is 0, and a subdivision note on beat 0 still has velocity 0.2 and note `C2` (the `isFirst` rule requires `frame === 0`).

#### `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts` (rewrite)

Replace the slot tests with `createSampler` cases:

- `createSampler({ map })` constructs the injected `Sampler` double with the supplied map and `{ onload }`, and calls `.toDestination()`.
- `isReady()` is false before `onload` and true after calling the double's `options.onload()`.
- Per-instance isolation: two services/sampler instances have independent readiness; `onload` on one does not flip the other.
- The sampler map supplied to the double equals the requested `map` (for example `{ C1: 'click.wav', C2: 'wood.mp3' }`).

Keep the `RecordingSamplerDouble` registry pattern already used in the file.

#### `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` (rewrite playback cases)

Use the real `createTransportService` with a fixture `timelineService` (structural cast) and real Signature/Tempo factories, the tone mock from the current file, and the `RecordingSamplerDouble` registry. Cover:

- Start unlocks Tone and starts transport; `isPlaying()` becomes true.
- Ticking across positions triggers `C1` only on beat 0 and `C2` otherwise, with `${div}n` durations and accent velocities forwarded. At default 4/4: position `'100:0:0'` (beat 0) → `C1`, duration `'4n'`, velocity `1`, `scheduledTime = currentTime`; position `'101:0:0'` (beat 1) → `C2`, duration `'4n'`, velocity `0.5`; position `'102:0:0'` (beat 2) → `C2`, velocity `1` (accent `[2]`); position `'103:0:0'` (beat 3) → `C2`, velocity `0.5`.
- After firing the captured `loopStart` handler (set `transportMock.position = '100:0:0'` first) and ticking at `'100:0:0'`, beat 0 triggers `C1` again.
- Changing `div` while playing changes subdivision density from the next beat/barline push: with a 4/4 fixture, after start set `signatureService.setSignature({ num: 4, div: 8 })`, set position `'101:0:0'` (beat 1, so no barline signature overwrite), invoke the `'4n'` tick, and assert two notes for that beat (`C2` frame 0 velocity 0.5 and `C2` frame 0.5 velocity 0.2) with duration `'8n'` and offsets `0` and `0.5 * (4 / 8) * (60 / bpm)` (at default 100 bpm, `0.15` s; use `toBeCloseTo` for floating point).
- Stop unschedules: after start and one tick, call `stop()`; assert `isPlaying()` false, `currentBeat()` 1, and further `'4n'` ticks record no additional sampler calls.
- The stops-during-startup generation-guard case is retained: no `transportMock.start`, `isPlaying()` false, no sampler calls.

Note: `createMetronomeService` registers its schedule through `createTransportSchedule`; wrap creation in `createRoot` when you need to assert disposal or cleanup, otherwise the effect runs immediately outside a root as well.

#### `$APP/src/app/screens/VisualizationScreen.test.tsx` (update sampler assertions)

- Update the sampler lookup: there is now ONE sampler instance with map `{ C1: '/audio/metronome/click.wav', C2: '/audio/metronome/wood.mp3' }`. Update `findSamplerBySource` to find by `Object.values(candidate.sampleMap).includes(source)` (the keys are now `C1`/`C2`, not `C4`), and call `sampler.options.onload()` once.
- Expected calls at the default 4/4 signature and bpm 100:
  - Beat 1 (position `'100:0:0'`): `{ note: 'C1', duration: '4n', scheduledTime: 1.25, velocity: 1 }`.
  - Beat 2 (position `'101:0:0'`): `{ note: 'C2', duration: '4n', scheduledTime: 1.5, velocity: 0.5 }`.
  - Where the existing tests pass `1.25`/`1.5` as the scheduled time, preserve those values (offset 0 on main beats).
- Keep the flash/beat assertions' intent unchanged. All sampler calls now record `velocity`.

### Step `7 / 10` — Verify slot-API retirement and production consumers

From `$METRO`:

```bash
grep -rn "loadSample\|isSampleReady\|playSample\|ORDINARY_SAMPLE_SLOT\|MEASURE_START_SAMPLE_SLOT\|SAMPLE_NOTE\|SAMPLE_DURATION\|SampleSlot\|SampleSource" apps/one/src
```

- Expect no production matches. Test files should also no longer import the retired slot API.
- If a production consumer other than the rewired Metronome/index is found: keep the slot API, add no forced removal, and record the finding in the report (per the plan's escape hatch).

Also verify the Metronome's sampler map and assets:

```bash
grep -rn "createSampler" apps/one/src/app/audio/services
ls apps/one/public/audio/metronome
```

- `click.wav` and `wood.mp3` exist; the Metronome calls `createSampler` with `C1` → click and `C2` → wood.

### Step `8 / 10` — Verify no playback wiring regressions

Confirm this iteration does not change:

- `$APP/src/app/audio/services/Transport/`, `Timeline/`, `Song/`, `SongParts/`, `Signature/`, `Tempo/`, `Tone/`
- `$APP/src/app/audio/time/`, `$APP/src/app/audio/types.ts`
- `$APP/src/app/flash/BeatSpaces.tsx`, `BeatSpaces.test.tsx`, `$APP/src/app/settings/`

Only the Metronome, Sampler, their tests, `ToneSamplerDouble`, and `VisualizationScreen.test.tsx` should change.

### Step `9 / 10` — Format, run focused tests, and run `$APP` `npm run ci`

From `$APP`:

1. Run `npx prettier --write` on all created/modified files.
2. Run the focused tests:
   ```bash
   npm run test -- src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts src/app/screens/VisualizationScreen.test.tsx
   ```
3. Run the full package verification:
   ```bash
   npm run ci
   ```
   It MUST pass.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only in-scope files changed.

### Step `10 / 10` — Commit `rewire-metronome-consumer`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `rewire-metronome-consumer`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(metronome): Rewire Metronome as a transport-schedule consumer.

- Add accent patterns and div-aware subdivisions incl. div 16.
- Give Metronome its own C1/C2 sampler; retire slot sampler API.
```

Execute from `$METRO`:

1. Stage only the files created/modified/deleted by this iteration:
   ```bash
   git add apps/one/src/app/audio/services/Metronome apps/one/src/app/audio/services/Sampler apps/one/src/app/screens/VisualizationScreen.test.tsx apps/one/src/test/helpers/sampler/ToneSamplerDouble.ts
   ```
   (Use `git add -A` on those paths or `git rm` for the deleted `Sampler/constants.ts` as needed so the deletion is included.)
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   build(metronome): Rewire Metronome as a transport-schedule consumer.

   - Add accent patterns and div-aware subdivisions incl. div 16.
   - Give Metronome its own C1/C2 sampler; retire slot sampler API.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `Metronome/private/getMetronomeNotes.ts` carries the PoC accent table verbatim (0-based indexes), returns only the current beat's notes as `{ note, velocity, offsetSeconds }[]`, applies the velocity rules, adds div 8 frame 0.5 and div 16 frames 0.25/0.5/0.75, computes offsets arithmetically via `frame * (4 / div) * (60 / bpm)`, and imports no Tone code.
- Verify the Sampler service exposes only `createSampler({ map }) → { isReady, sampler }` (using the injected `Sampler` and `.toDestination()` with `onload` readiness), and that the slot API, its types, and all slot/note/duration constants are removed from source and exports (or report the grep escape hatch).
- Verify `Metronome/createMetronomeService.ts` uses its own `C1`/`C2` sampler, registers `createTransportSchedule(transportService, tick, 'beat', () => isOn())`, reads `signatureService`/`tempoService` at trigger time, exposes `isReady` and a transport-derived `currentBeat`, and has no `nextBeat`/`scheduledBeatId` counter state.
- Verify `Metronome/index.ts` has no global `loadSample` calls and uses the exported `transportService` singleton.
- Verify `ToneSamplerDouble` records velocity and all affected tests assert it.
- Verify focused tests and `$APP` `npm run ci` pass, with the exact commands and counts recorded in the report.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/rewire-metronome-consumer__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
