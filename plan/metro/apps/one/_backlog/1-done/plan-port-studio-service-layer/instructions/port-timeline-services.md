# Instructions: `port-timeline-services`

**Plan:** `port-studio-service-layer`

**Iteration Id:** `port-timeline-services`

**Plan file:** `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-timeline-services__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `port-timeline-services`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `port-timeline-services`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Produce the PoC Timeline in Metro One: Song/SongParts data services, the Signature track derivation, and measure generation including pre-roll at the 100-quarter offset, plus the computed loop window — with no playback consumer yet.

This is iteration 2 of the 5-iteration plan **Port Studio Service Layer**. It ports `Song`, `SongParts`, the Signature track derivation, and the Timeline service (`makeMeasures`, arrangement/pre-roll/fallback/post-roll measures, `findMeasure`, `findMeasureByToneBeat`) with explicit factory dependencies instead of the PoC `inject()` service locator, and per-instance stores created per factory instance instead of module-level singletons. It preserves the `TRANSPORT_BEAT_OFFSET` of 100 quarters: Tone ticks cannot go negative, and the headroom is what allows pre-roll measures with negative indexes.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md` — the plan being executed; read the Summary, iteration `port-timeline-services`, Findings, and Decisions.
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
- `$POC/src/audio/services/Song/private/store.ts`
- `$POC/src/audio/services/SongParts/SongParts.ts`
- `$POC/src/audio/services/SongParts/constants.ts`
- `$POC/src/audio/services/SongParts/private/store.ts`
- `$POC/src/audio/services/Signature/Signature.ts`
- `$POC/src/audio/services/Signature/constants.ts`
- `$POC/src/audio/services/CurrentMeasure/CurrentMeasure.ts`
- `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- `$POC/src/data/songs/Metro/index.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Clock.js`
- `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts`
- `$APP/knowledge/design/ux-mvp.md`
- `$PROJECT/knowledge/planning/roadmap.md`

Iteration files to port from and extend:

- `$POC/src/audio/services/Timeline/index.ts`
- `$POC/src/audio/services/Timeline/private/makeMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makePreRollMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makeArrangementMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makeFallbackMeasures.ts`
- `$POC/src/audio/services/Timeline/private/makePostRollMeasures.ts`
- `$POC/src/audio/services/Transport/constants.ts`
- `$APP/src/app/audio/services/Signature/index.ts`
- `$APP/src/app/audio/services/Signature/constants.ts`
- `$APP/src/app/audio/services/Signature/createSignatureService.ts`
- `$APP/src/app/audio/services/Signature/createSignatureService.test.ts`
- `$APP/src/app/audio/services/Signature/types.ts`
- `$APP/src/app/audio/services/Timeline/findMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findFirstMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findMeasureByToneBeat.ts`
- `$APP/src/app/audio/services/Timeline/TimeLineError.ts`
- `$APP/src/app/audio/services/Transport/constants.ts` (to be created)
- `$APP/src/app/audio/services/SongParts/` (to be created)
- `$APP/src/app/audio/services/Song/` (to be created)
- `$APP/src/app/audio/services/Timeline/` (to be extended)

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
npm run test -- src/app/audio/services/SongParts/createSongPartsService.test.ts src/app/audio/services/Song/createSongService.test.ts src/app/audio/services/Signature/createSignatureService.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts
```

Formatting before verification (from `$APP`): run `npx prettier --write` on every created or modified file (the new `SongParts`, `Song`, `Timeline` files, updated `Signature` files, new `Transport/constants.ts`, and their test files).

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration adds the Timeline data layer (SongParts → Song → Signature track → Timeline → loop window) and wires no playback consumer.

- Step 1 / 10 — Confirm dependency, setup, and baseline
- Step 2 / 10 — Add SongParts service (`$APP/src/app/audio/services/SongParts/`)
- Step 3 / 10 — Add Song service and default song seed (`$APP/src/app/audio/services/Song/`)
- Step 4 / 10 — Extend Signature service with the signature track (`$APP/src/app/audio/services/Signature/`)
- Step 5 / 10 — Add Transport constants (`$APP/src/app/audio/services/Transport/constants.ts`)
- Step 6 / 10 — Add Timeline service, measure generators, and loop window (`$APP/src/app/audio/services/Timeline/`)
- Step 7 / 10 — Add unit tests
- Step 8 / 10 — Verify no playback wiring changed
- Step 9 / 10 — Format, run focused tests, and run `$APP` `npm run ci`
- Step 10 / 10 — Commit `port-timeline-services`

## Steps

### Step `1 / 10` — Confirm dependency, setup, and baseline

Read every file under `## Mandatory Reading`.

Dependency gate: this iteration depends on `port-music-time-foundation`. Confirm these exist in `$APP` and that its commit is present in `$METRO` git history (`git -C $METRO log --oneline`):

- `$APP/src/app/audio/types.ts`
- `$APP/src/app/audio/time/constants.ts`
- `$APP/src/app/audio/time/utils.ts`
- `$APP/src/app/audio/services/Timeline/findMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findFirstMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findMeasureByToneBeat.ts`
- `$APP/src/app/audio/services/Timeline/TimeLineError.ts`
- `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts`

If any is missing, REPORT A BLOCKER and stop. Do not re-implement the previous iteration.

From `$METRO`, run `npm ci`. From `$APP`, run `npm run ci` to confirm the baseline is green; if already red, record the exact output and do not fix unrelated failures.

Work on branch `main` in `$METRO`.

### Step `2 / 10` — Add SongParts service (`$APP/src/app/audio/services/SongParts/`)

Create the folder with:

- `constants.ts`:
  - `MISSING_PART_ID = 'MISSING_PART'`
  - `MISSING_PART_NAME = '<missing part>'`
  - `MISSING_PART: SongPart = { id: MISSING_PART_ID, name: MISSING_PART_NAME }`
  - `PRE_ROLL_PART_ID = 'PRE_ROLL'`
  - `PRE_ROLL_PART_NAME = 'pre-roll'`
  - `PRE_ROLL: SongPart = { id: PRE_ROLL_PART_ID, name: PRE_ROLL_PART_NAME }`
  - Metro-only `DEFAULT_PART_ID = 'metro'`
  - Drop the PoC's unused `@/data/patterns` import.
- `types.ts`:
  ```ts
  import type { Accessor } from 'solid-js';

  import type { SongPart } from '../../types';

  export type SongPartsService = {
    parts: Accessor<SongPart[]>;
    setParts: (parts: SongPart[]) => void;
    getPart: (id: string) => SongPart;
  };
  ```
- `createSongPartsService.ts`: per-instance `const [parts, setParts] = createSignal<SongPart[]>([]);` (no module-level store) and `getPart(id) => parts().find(part => part.id === id) || MISSING_PART`. Return `{ parts, setParts, getPart }`.
- `index.ts`: export `createSongPartsService`, the constants and types, and `export const songPartsService = createSongPartsService();`.

### Step `3 / 10` — Add Song service and default song seed (`$APP/src/app/audio/services/Song/`)

Create the folder with:

- `types.ts`:
  ```ts
  import type { Accessor } from 'solid-js';

  import type {
    Arrangement,
    ArrangementTrack,
    FooSignature,
    FooSong,
    TransportLoop,
  } from '../../types';
  import type { SongPartsService } from '../SongParts/types';

  export type SongServiceDependencies = {
    songPartsService: SongPartsService;
  };

  export type SongService = {
    title: Accessor<string | undefined>;
    arrangement: Accessor<Arrangement[]>;
    loop: Accessor<TransportLoop>;
    createArrangementTrack: Accessor<ArrangementTrack>;
    setData: (song: FooSong) => void;
    setTitle: (title: string | undefined) => void;
    updatePartSignature: (partId: string, signature: FooSignature) => void;
  };
  ```
- `private/makeArrangementTrackEvent.ts`: port `$POC/src/audio/services/Song/private/makeArrangementTrackEvent.ts` verbatim, with signature:
  ```ts
  export const makeArrangementTrackEvent = (
  	index: number,
  	getPart: (id: string) => SongPart,
  	arrangement: Arrangement,
  	previousEvent?: ArrangementTrackEvent,
  ): ArrangementTrackEvent => ...
  ```
  PoC logic, unchanged:
  - `part = getPart(arrangement.part)`
  - `measure = previousEvent ? previousEvent.measure + previousEvent.measures : 0`
  - `signature = part.signature || previousEvent?.signature || DEFAULT_SIGNATURE` (carry-forward)
  - `measures = arrangement.repeat * (part.measures || 1)`
  - `beats = measures * getBeatsFromSignature(signature)`
  - returns `{ index, measure, arrangement, part, measures, beats, signature }`.
    Import `getBeatsFromSignature` from `../../Signature/getBeatsFromSignature` and `DEFAULT_SIGNATURE` from `../../Signature/constants` (concrete files, not the `Signature/index.ts` barrel, to avoid an ESM cycle with `Signature/index.ts` importing `songService`).
- `createSongService.ts`: factory `createSongService({ songPartsService }: SongServiceDependencies): SongService`:
  - Per-instance signals: `title` (`string | undefined`, initial `undefined`), `arrangement` (`Arrangement[]`, initial `[]`), `loop` (`TransportLoop`, initial `{ on: false, start: { measure: 0, beat: 0, frame: 0 }, end: { measure: 1, beat: 0, frame: 0 } }`).
  - `setData({ title, parts, arrangement, loop }: FooSong)`: sets `title` and `arrangement`, writes `parts` through `songPartsService.setParts(parts)`, and stores `loop` (add the `loop` accessor; the PoC `setData` dropped it).
  - `setTitle(title: string)`.
  - `createArrangementTrack = createMemo((): ArrangementTrack => { ... })`: reduce `arrangement()` with `makeArrangementTrackEvent(index, songPartsService.getPart, item, acc[index - 1])`, returning `{ arrangementEvents }`. Remove the PoC `console.info`.
  - New Metro API `updatePartSignature(partId: string, signature: FooSignature): void`, implemented through `songPartsService.setParts`: replace the matching part with `{ ...part, signature }`, leave other parts untouched (no-op if the part is missing). The arrangement memo must rebuild when called.
  - `title` accessor, `arrangement` accessor, `loop` accessor.
- `index.ts`:
  - Export `DEFAULT_SONG` (the default song object), `createSongService`, and its types.
  - `export const songService = createSongService({ songPartsService });` using the `songPartsService` singleton from `../SongParts`.
  - Seed it with `DEFAULT_SONG`:
    - `parts: [{ id: DEFAULT_PART_ID, name: 'metro', signature: { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV } }]`
    - `arrangement: [{ part: DEFAULT_PART_ID, repeat: 1 }]`
    - `loop: { on: true, start: { measure: 0, beat: 0, frame: 0 }, end: { measure: 1, beat: 0, frame: 0 } }`
  - Import `DEFAULT_SIG_NUM` / `DEFAULT_SIG_DIV` from `../Signature/constants` (concrete file, not the barrel).
  - Repeat 1 plus the Tone loop (next iteration) is the unbounded groove; `loop.end` is stored, but the loop window itself is computed from measures.

### Step `4 / 10` — Extend Signature service with the signature track (`$APP/src/app/audio/services/Signature/`)

- Update `Signature/types.ts`:
  - `SignatureService` keeps `num`, `div`, `setNum`, `setDiv`, `setSignature` and gains `createSignatureTrack: Accessor<SignatureTrack>` (import type `SignatureTrack` from `../../types`).
  - Add `SignatureServiceDependencies = { songService?: SongService }` (import type `SongService` from `../Song/types` — type-only, no runtime cycle).
- Update `Signature/constants.ts`:
  - Keep `DEFAULT_SIG_NUM = 4`, `DEFAULT_SIG_DIV = 4`, `SUPPORTED_SIG_NUMS`, `SUPPORTED_SIG_DIVS`.
  - Add `DEFAULT_SIGNATURE: FooSignature = { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV }`.
  - Add `DEFAULT_SIGNATURE_EVENTS: SignatureTrackEvent[] = [{ measure: 0, signature: DEFAULT_SIGNATURE, measures: 1, beats: 4 }]`. Satisfies `SignatureTrackEvent` (the PoC literal lacked `measures`/`beats` and carried a stray `repeat`); `measure` is the literal `0` because Transport constants are not ported until the end of this iteration and this file must not import the Transport barrel.
- Update `Signature/createSignatureService.ts`:
  - Signature `createSignatureService({ songService }: SignatureServiceDependencies = {}): SignatureService` — optional dependency so existing no-argument test constructions keep working.
  - Keep the existing validated `num`/`div`/`setNum`/`setDiv`/`setSignature` behaviour unchanged.
  - Add `createSignatureTrack = createMemo((): SignatureTrack => { ... })`:
    - If `songService` is absent: return `{ signatureEvents: DEFAULT_SIGNATURE_EVENTS }`.
    - If present: read `songService.createArrangementTrack()` and, for each `arrangementEvent` where `part.signature` is truthy, push `{ measure, part: part.id, signature: part.signature, beats, measures }`. Parts without a signature are skipped in the track (carry-forward happens in Song/`makeArrangementMeasures`, not here). If no events were derived, fall back to `DEFAULT_SIGNATURE_EVENTS`.
    - Remove the PoC `console.info`.
- Update `Signature/index.ts`:
  - Keep existing exports and `getBeatsFromSignature`.
  - Export `DEFAULT_SIGNATURE` and `DEFAULT_SIGNATURE_EVENTS` (and existing constants).
  - Import `songService` from `../Song` and construct `export const signatureService = createSignatureService({ songService });`.

### Step `5 / 10` — Add Transport constants (`$APP/src/app/audio/services/Transport/constants.ts`)

Add only this file to the existing Transport folder (do not rewrite the thin Transport service in this iteration):

```ts
import type { FooTime } from '../../types';

export const TRANSPORT_BEAT_OFFSET = 100;

export const TRANSPORT_START: FooTime = { measure: 0, beat: 0, frame: 0 };
export const TRANSPORT_MAX_TONE_TIME = '99999:0:0';
```

`$APP/src/app/audio/services/Transport/index.ts` and `createTransportService.ts` stay unchanged this iteration; Timeline and its generators import `TRANSPORT_BEAT_OFFSET` directly from `../Transport/constants`.

### Step `6 / 10` — Add Timeline service, measure generators, and loop window (`$APP/src/app/audio/services/Timeline/`)

Keep the pure lookup files from `port-music-time-foundation` in place (no move).

Add:

- `constants.ts`:
  - `TIMELINE_NUM_TRAILING_MEASURES = 10`
  - `TIMELINE_NUM_PRE_ROLL_MEASURES = 4`
- `types.ts`:
  - `TimelineServiceDependencies = { songService: SongService; signatureService: SignatureService }`
  - `TimelineService = { createTimelineTrack: Accessor<TimelineTrack> }`
- `private/makeMeasures.ts`: port the PoC verbatim:
  ```ts
  export const makeMeasures = (
  	part: string,
  	signature: FooSignature,
  	startMeasure: number,
  	startBeat: number,
  	measures: number = 1,
  	repeat: number = 1,
  	end?: boolean,
  ): FooMeasure[] => ...
  ```
  Each generated measure has `{ index: startMeasure + index, part, signature, beats, startBeat: startBeat + index * beats, partIndex: index % measures, arrangementIndex: Math.floor(index / measures) % repeat, repeat, end }` where `beats = getBeatsFromSignature(signature)`.
- `private/makePreRollMeasures.ts`: port the PoC verbatim:
  - `signature = signatureEvents[0].signature`
  - `beats = getBeatsFromSignature(signature)`
  - `repeatPreRoll = TIMELINE_NUM_PRE_ROLL_MEASURES`
  - `startBeat = TRANSPORT_BEAT_OFFSET - beats * repeatPreRoll`
  - `makeMeasures(PRE_ROLL_PART_ID, signature, -repeatPreRoll, startBeat, repeatPreRoll, 1)`.
- `private/makeArrangementMeasures.ts`: port the PoC verbatim over `arrangementEvents` starting from `preRollMeasures`:
  - `previousMeasure = acc[acc.length - 1]`
  - `startBeat = previousMeasure ? previousMeasure.startBeat + previousMeasure.beats : TRANSPORT_BEAT_OFFSET`
  - `currentSignature = event.part.signature || (previousMeasure ? previousMeasure.signature : DEFAULT_SIGNATURE)`
  - `makeMeasures(part.id, currentSignature, event.measure, startBeat, event.part.measures || 1, repeat)`.
- `private/makeFallbackMeasures.ts`: port the PoC verbatim:
  - If `measures.length > repeatPreRoll`, return `[]`.
  - Otherwise one `makeMeasures(MISSING_PART_ID, DEFAULT_SIGNATURE, 0, lastMeasure.startBeat + lastMeasure.beats)` measure at index 0.
- `private/makePostRollMeasures.ts`: port the PoC verbatim:
  - `lastMeasure = measures[measures.length - 1]`
  - `atMeasure = lastMeasure.index + 1`, `atBeat = lastMeasure.startBeat + lastMeasure.beats`
  - `makeMeasures('', lastMeasure.signature, atMeasure, atBeat, 1, 1, true)`.
- `private/getLoopWindow.ts`: new loop-window helper:
  ```ts
  export type LoopWindow = { startBeat: number; endBeat: number };

  export const getLoopWindow = (timeline: TimelineTrack): LoopWindow => ...
  ```
  - Filter `timeline.measures` to measures with `measure.index >= 0 && !measure.end`.
  - `startBeat` = the first qualifying measure's `startBeat` (100 with pre-roll headroom; the fallback measure qualifies when the arrangement is empty).
  - `endBeat` = the last qualifying measure's `startBeat + beats`.
  - Pre-roll and post-roll measures are excluded. If no measure qualifies, return `{ startBeat: 0, endBeat: 0 }` (unreachable for a valid TimelineTrack).
- `createTimelineService.ts`: factory `createTimelineService({ songService, signatureService }: TimelineServiceDependencies): TimelineService`:
  - `createTimelineTrack = createMemo((): TimelineTrack => { ... })` composing in exact PoC order:
    1. `const { signatureEvents } = signatureService.createSignatureTrack();`
    2. `const { arrangementEvents } = songService.createArrangementTrack();`
    3. `const preRollMeasures = makePreRollMeasures(signatureEvents);`
    4. `const repeatPreRoll = preRollMeasures.length;`
    5. `const measures = makeArrangementMeasures(arrangementEvents, preRollMeasures);`
    6. `const fallbackMeasures = makeFallbackMeasures(measures, repeatPreRoll);`
    7. `const postRollMeasures = makePostRollMeasures(measures);`
    8. `measures.push(...fallbackMeasures, ...postRollMeasures);`
    9. return `{ measures, offset: repeatPreRoll }` (`offset` is the pre-roll count, 4).
  - Remove the PoC `console.info`.
  - Note: when the arrangement is empty, `makePostRollMeasures` receives the pre-roll-only `measures` array (the PoC order), so the post-roll end measure and the fallback measure can both carry index 0 at `startBeat: 100`. Tests must assert the fallback as the first non-end index 0 measure and the post-roll as the `end: true` measure.
- `index.ts`:
  - Export `createTimelineService` and its types.
  - Export `getLoopWindow`.
  - Re-export the pure helpers `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat` from their files (and optionally `TimelineError`).
  - Export `export const timelineService = createTimelineService({ songService, signatureService });` using the Song and Signature singletons.

Wire NO playback consumer yet: Metronome, Transport service, and screens are untouched this iteration. Note that `Signature/index.ts` now transitively imports `Song/index.ts`, so the default-song seed runs whenever the Signature singleton is imported — harmless signal writes, covered by existing tests still passing.

### Step `7 / 10` — Add unit tests

Add colocated tests:

- `$APP/src/app/audio/services/SongParts/createSongPartsService.test.ts`:
  - `getPart` returns a matching part and falls back to `MISSING_PART` for an unknown id.
  - Two instances created with `createSongPartsService()` are isolated (setting parts on one does not affect the other).
- `$APP/src/app/audio/services/Song/createSongService.test.ts`:
  - `setData` builds arrangement events across parts: measure/beats accumulation, signature carry-forward when a part omits one, and `repeat × measures` (for example: Part A 4/4 measures 1; Part B no signature; Part C 4/8 measures 2; arrangement A×2, B×1, C×2 → measures 2, 1, 4; beats 8, 4, 8; signatures 4/4, 4/4 (carried), 4/8; start measures 0, 2, 3).
  - `updatePartSignature` rebuilds the arrangement memo (`createArrangementTrack()` reflects the new signature and recomputed `beats`/following `measure`).
  - The seeded default singleton (`DEFAULT_SONG` / `songService`) has one part `{ id: 'metro', name: 'metro', signature: { num: 4, div: 4 } }`, arrangement `[{ part: 'metro', repeat: 1 }]`, loop `{ on: true, start: measure 0, end: measure 1 }`. If the test mutates the singleton, restore it with `setData(DEFAULT_SONG)`.
- `$APP/src/app/audio/services/Signature/createSignatureService.test.ts` (extend the existing file):
  - Keep every existing validation test unchanged.
  - Track derivation with a `songService` dependency: signature-less parts are skipped (for example part A without signature followed by part B with 4/8 yields only B's event, with B's accumulated `measure`).
  - Default-event fallback with an empty arrangement and when no `songService` dependency is passed (`{ signatureEvents: DEFAULT_SIGNATURE_EVENTS }`).
- `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts` using the real `createSongService`/`createSignatureService` factories (fresh instances per test):
  - Single-part 4/4 cumulative `startBeat`s: pre-roll indexes `-4..-1` with startBeats `84, 88, 92, 96`, arrangement index 0 at `startBeat 100`, `offset 4`.
  - Single-part 4/8: `getBeatsFromSignature` returns `2` quarter beats, so pre-roll indexes `-4..-1` have startBeats `92, 94, 96, 98`, arrangement index 0 has `startBeat 100`, `beats 2`; post-roll index 1 at `startBeat 102`.
  - Multi-part accumulation across different `div`s: 4/4 then 4/8 counts 4 then 2 quarters (second measure `startBeat 104`, `beats 2`).
  - Pre-roll indexes are `-4..-1` with `startBeat` below 100 and `offset` is 4.
  - Empty arrangement: fallback measure at index 0 / `startBeat 100` / part `MISSING_PART_ID`, and the post-roll end measure present (`end: true`, part `''`).
  - `getLoopWindow` for one 4/8 bar equals `{ startBeat: 100, endBeat: 102 }` and excludes pre-roll and post-roll.
  - `getLoopWindow` for the seeded default 4/4 song equals `{ startBeat: 100, endBeat: 104 }`.

### Step `8 / 10` — Verify no playback wiring changed

Confirm the diff does not touch:

- `$APP/src/app/audio/services/Transport/createTransportService.ts`, `Transport/index.ts`, `Transport/types.ts`
- `$APP/src/app/audio/services/Metronome/`
- `$APP/src/app/audio/services/Sampler/`
- `$APP/src/app/audio/services/Tempo/`
- `$APP/src/app/audio/services/Tone/`
- `$APP/src/app/screens/`, `$APP/src/app/settings/`, `$APP/src/app/flash/`
- `$APP/src/app/audio/time/` and `$APP/src/app/audio/types.ts` (from iteration 1, unless a strictly necessary fix is discovered — if so, report it explicitly).

### Step `9 / 10` — Format, run focused tests, and run `$APP` `npm run ci`

From `$APP`:

1. Run `npx prettier --write` on all created/modified files.
2. Run the focused tests:
   ```bash
   npm run test -- src/app/audio/services/SongParts/createSongPartsService.test.ts src/app/audio/services/Song/createSongService.test.ts src/app/audio/services/Signature/createSignatureService.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts
   ```
3. Run the full package verification:
   ```bash
   npm run ci
   ```
   It MUST pass.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only in-scope files changed.

### Step `10 / 10` — Commit `port-timeline-services`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `port-timeline-services`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(timeline): Port Timeline and Song services from Studio PoC.

- Add SongParts, Song, Signature-track, and Timeline factories with explicit DI.
- Compute loop window from measures; seed the default one-part groove song.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration:
   ```bash
   git add apps/one/src/app/audio/services/SongParts apps/one/src/app/audio/services/Song apps/one/src/app/audio/services/Signature apps/one/src/app/audio/services/Timeline apps/one/src/app/audio/services/Transport/constants.ts
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   build(timeline): Port Timeline and Song services from Studio PoC.

   - Add SongParts, Song, Signature-track, and Timeline factories with explicit DI.
   - Compute loop window from measures; seed the default one-part groove song.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `SongParts` is a factory with per-instance `parts` signal and `MISSING_PART` fallback; `DEFAULT_PART_ID` is `'metro'`.
- Verify `Song` builds the arrangement track with carry-forward, `repeat × measures`, and `updatePartSignature` via `songPartsService.setParts`; the `loop` accessor exists and the default seed matches the plan.
- Verify `Signature` accepts the optional `songService` dependency, skips signature-less parts in `createSignatureTrack`, falls back to `DEFAULT_SIGNATURE_EVENTS`, keeps existing validation untouched, and `Signature/index.ts` passes the `songService` singleton.
- Verify `Transport/constants.ts` exports `TRANSPORT_BEAT_OFFSET = 100`, `TRANSPORT_START`, and `TRANSPORT_MAX_TONE_TIME = '99999:0:0'`, and the thin Transport service is unchanged.
- Verify `Timeline` composes pre-roll, arrangement, fallback, and post-roll measures in PoC order, returns `offset: 4`, and `Timeline/index.ts` exports the factory, singleton, `getLoopWindow`, and the three lookup helpers; no `console.info` remains in ported files.
- Verify `getLoopWindow` for a single 4/8 bar is `{ startBeat: 100, endBeat: 102 }` and excludes pre/post-roll; verify single-part, multi-part, empty-arrangement, fallback, and post-roll cases pass.
- Verify no playback consumer changed and no new dependency was added.
- Verify focused tests and `$APP` `npm run ci` pass, with the exact commands and counts recorded in the report.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-timeline-services__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
