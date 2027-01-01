# Instructions: `port-music-time-foundation`

**Plan:** `port-studio-service-layer`

**Iteration Id:** `port-music-time-foundation`

**Plan file:** `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-music-time-foundation__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `port-music-time-foundation`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `port-music-time-foundation`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Land the PoC musical-time vocabulary in Metro One — types, frame constants, signature beat math, div-correct Tone conversions, and the pure Timeline lookups the utilities import — as tested pure modules with no playback behaviour change.

This is iteration 1 of the 5-iteration plan **Port Studio Service Layer**. It ports the subset of `$POC/src/audio/types.ts` Metro One needs, `$POC/src/audio/time` utilities, the pure `findMeasure*` helpers from the PoC Timeline folder, and `getBeatsFromSignature`, fixing the PoC conversion and `roundFrame` defects in the copy. Nothing consumes the new modules yet.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md` — the plan being executed; read the Summary, iteration `port-music-time-foundation`, Findings, and Decisions.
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
- `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- `$POC/src/data/songs/Metro/index.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`
- `$METRO/node_modules/tone/build/esm/core/clock/Clock.js`
- `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts`
- `$METRO/node_modules/tone/build/esm/core/type/Time.js`
- `$APP/knowledge/design/ux-mvp.md`
- `$PROJECT/knowledge/planning/roadmap.md`

Iteration files to port from and extend:

- `$POC/src/audio/services/Timeline/findMeasure.ts`
- `$POC/src/audio/services/Timeline/findFirstMeasure.ts`
- `$POC/src/audio/services/Timeline/findMeasureByToneBeat.ts`
- `$POC/src/audio/services/Timeline/TimeLineError.ts`
- `$POC/src/audio/services/Signature/getBeatsFromSignature.ts`
- `$APP/src/app/audio/services/Signature/index.ts`
- `$APP/src/app/audio/services/Signature/constants.ts`
- `$APP/src/app/audio/services/Signature/createSignatureService.ts`
- `$APP/src/app/audio/services/Signature/types.ts`
- `$APP/src/app/audio/services/Signature/createSignatureService.test.ts`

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
npm run test -- src/app/audio/time/utils.test.ts src/app/audio/services/Signature/getBeatsFromSignature.test.ts
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/audio/types.ts src/app/audio/time/constants.ts src/app/audio/time/utils.ts src/app/audio/time/utils.test.ts src/app/audio/services/Timeline/findMeasure.ts src/app/audio/services/Timeline/findFirstMeasure.ts src/app/audio/services/Timeline/findMeasureByToneBeat.ts src/app/audio/services/Timeline/TimeLineError.ts src/app/audio/services/Signature/getBeatsFromSignature.ts src/app/audio/services/Signature/getBeatsFromSignature.test.ts src/app/audio/services/Signature/index.ts
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration adds pure musical-time modules and their tests; no production consumer is wired.

- Step 1 / 8 — Confirm setup, dependency gate, and baseline
- Step 2 / 8 — Add ported audio types (`$APP/src/app/audio/types.ts`)
- Step 3 / 8 — Add frame constants and pure Timeline lookup helpers
- Step 4 / 8 — Add time utilities and div-correct Tone conversions (`$APP/src/app/audio/time/utils.ts`)
- Step 5 / 8 — Add `getBeatsFromSignature` and export it from the Signature barrel
- Step 6 / 8 — Add unit tests
- Step 7 / 8 — Format, run focused tests, and run `$APP` `npm run ci`
- Step 8 / 8 — Commit `port-music-time-foundation`

## Steps

### Step `1 / 8` — Confirm setup, dependency gate, and baseline

Read every file under `## Mandatory Reading`. This iteration has no iteration dependencies.

From `$METRO`, run `npm ci`. Confirm `$APP` type-checks and tests pass before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` for this iteration.

### Step `2 / 8` — Add ported audio types (`$APP/src/app/audio/types.ts`)

Create `$APP/src/app/audio/types.ts` with the ported subset, keeping PoC semantics and names verbatim. It MUST NOT import anything from Tone (drop the PoC deep `tone/build/esm` import that only served the dropped `LanePart`).

Exports required:

- `FooInterval` — `'measure' | 'beat' | 'eighth' | 'sixteenth' | 'frame'` (spell `eighth`, not the PoC `eigth`).
- `FooTime` — `{ measure: number; beat: number; frame: number }`.
- `FooSignature` — `{ num: number; div: number }`.
- `FooMeasure` — PoC shape: `{ index: number; end?: boolean; part: string; signature: FooSignature; beats: number; startBeat: number; partIndex: number; arrangementIndex: number; repeat: number }`.
- `ArrangementTrackEvent` — PoC shape: `{ index: number; measure: number; arrangement: Arrangement; part: SongPart; measures: number; beats: number; signature: FooSignature }`.
- `ArrangementTrack` — `{ arrangementEvents: ArrangementTrackEvent[] }`.
- `TimelineTrack` — `{ measures: FooMeasure[]; offset: number }`.
- `SignatureTrackEvent` — PoC shape: `{ measure: number; part?: string; signature: FooSignature; measures: number; beats: number }`.
- `SignatureTrack` — `{ signatureEvents: SignatureTrackEvent[] }`.
- `SongPart` — fixed minimal shape `{ id: string; name: string; signature?: FooSignature; measures?: number }` (drop PoC `colour`, `bpm`, `pattern`, `accents`, `metronome`).
- `Arrangement` — `{ part: string; repeat: number }`.
- `TransportLoop` — `{ on: boolean; start?: FooTime; end?: FooTime }`.
- `FooSong` — fixed minimal shape `{ title?: string; parts: SongPart[]; arrangement: Arrangement[]; loop: TransportLoop }`.

Drop the DAW-only PoC types (events, lanes, tracks, instruments, channels, humanization, patterns, colours, metronome modes, tempo/metronome tracks, `FooTimeWindow`, etc.).

The package uses `verbatimModuleSyntax`, so use `import type` for type-only imports everywhere in this iteration.

### Step `3 / 8` — Add frame constants and pure Timeline lookup helpers

Create `$APP/src/app/audio/time/constants.ts`:

- `FRAME_SIZE_EIGHTH = 0.5` (renamed from the PoC `FRAME_SIZE_EIGTH`).
- `FRAME_SIZE_SIXTEENTH = 0.25`.
- `FRAME_SIZE_MINIMUM = 0.125`.
- `INTERVAL_FRAME_SIZES: Record<FooInterval, number>` mapping `measure` to `NaN`, `beat` to `1`, `eighth` to `FRAME_SIZE_EIGHTH`, `sixteenth` to `FRAME_SIZE_SIXTEENTH`, `frame` to `FRAME_SIZE_MINIMUM`.

Create the pure Timeline lookup helpers in `$APP/src/app/audio/services/Timeline/` by porting the PoC files verbatim (keeping the PoC filename spelling):

- `findMeasure.ts` — `findMeasure({ measures, offset }: TimelineTrack, index: number): FooMeasure | undefined` returning `measures[index + offset]`.
- `findFirstMeasure.ts` — `findFirstMeasure(timeline: TimelineTrack): FooMeasure` returning `findMeasure(timeline, 0)!`.
- `findMeasureByToneBeat.ts` — `findMeasureByToneBeat({ measures }: TimelineTrack, targetBeat: number): FooMeasure | undefined` returning the measure where `m.startBeat <= targetBeat && m.startBeat + m.beats > targetBeat`.
- `TimeLineError.ts` — `TimelineError extends Error` with `time: FooTime`, `name = 'TimelineError'`, and message `Invalid time: ${time.measure}:${time.beat}:${time.frame}`.

Do NOT create a Timeline service or `Timeline/index.ts` in this iteration: the service and barrel are added by `port-timeline-services`, which re-exports these helpers. The helpers must be pure functions over `TimelineTrack`.

### Step `4 / 8` — Add time utilities and div-correct Tone conversions

Create `$APP/src/app/audio/time/utils.ts` porting `$POC/src/audio/time/utils.ts` with these exact requirements:

- Constants/helpers: `TOLERANCE = 1 / 1000`, `isZero(frame)` using `Math.abs(frame) < TOLERANCE`.
- Fix `roundFrame` to nearest-multiple rounding:
  ```ts
  const roundFrame = (frame: number): number =>
    Math.round(frame / FRAME_SIZE_MINIMUM) * FRAME_SIZE_MINIMUM;
  ```
  The PoC expression `Math.round(frame * FRAME_SIZE_MINIMUM) / FRAME_SIZE_MINIMUM` returns `0` for every frame in `[0, 1)`.
- Export `nextMeasure`, `nextBeat`, `nextFrame`, `nextDivision`, `addInterval`, and `addBeats` with the PoC logic and the renamed `eighth` interval key. Keep `addMeasure` / `addFrame` as the internal map helpers (not exported).
- Drop `previousBeat`, `beatOrder`, and `beatDistance` (no Metro consumer exists for them).
- Import the lookup helpers directly from the files created in Step 3 (`../services/Timeline/findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`, `TimeLineError`) and constants from `./constants`.
- Add no `console` logging.

Port the Tone-time conversions into the same `time/utils.ts`, from `$POC/src/audio/services/Transport/private/toToneTime.ts` and `$POC/src/audio/services/Transport/fromToneTime.ts`, with the beat term scaled by `4 / div` in both directions and no global Tone singleton read:

- `toToneTime(timeline: TimelineTrack, time: FooTime): string`:
  - Find the measure with `findMeasure(timeline, time.measure)`. If missing, throw `new TimelineError(time)` (PoC behaviour).
  - `quarters = measure.startBeat + (time.beat + time.frame) * (4 / measure.signature.div)`.
  - Return `` `${Math.floor(quarters)}:0:${(quarters % 1) * 4}` `` (fractional sixteenths are allowed, e.g. `'100:0:0.5'`).
  - It is BPM-free by construction, so it takes no transport argument.
- `fromToneTime(transport: { position: string }, timeline: TimelineTrack): FooTime`:
  - `transport` is structural `{ position: string }`; the value passed in production is the `getTransport()` instance, never the deprecated `Transport` singleton.
  - Parse Tone's `bars:beats:sixteenths` position: first component is cumulative quarters, third component is sixteenths; middle component is 0 under `timeSignature = 1` (set by `port-transport-scheduler`) and is ignored as in the PoC. `quarters = firstComponent + sixteenths / 4`.
  - IMPORTANT: parse the sixteenths component numerically so fractional sixteenths survive (Tone's `toBarsBeatsSixteenths()` returns decimal sixteenths, e.g. `'100:0:0.5'`). Do NOT truncate at `.` like the PoC does: truncation would break the required div 16 round trips. See `$METRO/node_modules/tone/build/esm/core/type/Time.js` `toBarsBeatsSixteenths`.
  - Find the measure with `findMeasureByToneBeat(timeline, quarters)`.
  - Missing measure fallback: keep the PoC fallback — last measure, `beat: 1`, `frame: 0` (do not add the PoC `console.warn`). The same PoC fallback applies when a found measure is the end measure and `quarters - measure.startBeat` is non-zero.
  - Otherwise compute `offset = (quarters - measure.startBeat) * (measure.signature.div / 4)`; `beat = Math.floor(offset)`; `frame = offset - beat`.
- Verify the result against the installed Tone 14.9 typings at `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`; do not add deep `tone/build/esm` imports.

Expected round-trip examples for a measure at `startBeat: 100` with `signature: { num: 4, div }`:

- `{ measure: 0, beat: 0, frame: 0.5 }`:
  - div 2 → `'101:0:0'`
  - div 4 → `'100:0:2'`
  - div 8 → `'100:0:1'` (frame 0.5 at div 8 is one sixteenth)
  - div 16 → `'100:0:0.5'`
- All four must round-trip back to `{ measure: 0, beat: 0, frame: 0.5 }`.

### Step `5 / 8` — Add `getBeatsFromSignature` and export it from the Signature barrel

Create `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts`:

```ts
import type { FooSignature } from '../../types';

export const getBeatsFromSignature = (signature: FooSignature): number =>
  signature.num / (signature.div / 4);
```

This is the verbatim PoC logic: it returns the measure length in Tone quarter notes (`4/4 → 4`, `4/8 → 2`, `3/8 → 1.5`, `6/8 → 3`, `4/2 → 8`).

Add `export { getBeatsFromSignature } from './getBeatsFromSignature';` to `$APP/src/app/audio/services/Signature/index.ts`. The existing validated `setNum`/`setDiv`/`setSignature` service is untouched this iteration. Do not create any singleton for the new time/types modules.

### Step `6 / 8` — Add unit tests

Create colocated tests following the Metro test conventions (test descriptions start with `WHEN`, `GIVEN`, or `FOR`; externalise doubles when needed; separate setup/invocation/assertion blocks with empty lines):

- `$APP/src/app/audio/services/Signature/getBeatsFromSignature.test.ts`:
  - `4/4 → 4`
  - `4/8 → 2`
  - `3/8 → 1.5`
  - `6/8 → 3`
  - `4/2 → 8` quarters
- `$APP/src/app/audio/time/utils.test.ts`:
  - Build hand-made `TimelineTrack` fixtures. Include an odd-signature fixture with cumulative `startBeat`s for `3/8`, `5/8`, and `12/8` (for example `offset: 0`, measures `{ index: 0, signature: { num: 3, div: 8 }, beats: 1.5, startBeat: 0 }`, `{ index: 1, signature: { num: 5, div: 8 }, beats: 2.5, startBeat: 1.5 }`, `{ index: 2, signature: { num: 12, div: 8 }, beats: 6, startBeat: 4 }`, plus a following measure if needed for `addBeats` boundary assertions).
  - Round-trips `FooTime → toToneTime → fromToneTime({ position })` for div 2, 4, 8, and 16 including frame fractions, using the expected values listed in Step 4. Use a single-measure fixture at `startBeat: 100` for the div table. Use `toBeCloseTo` if fractional floating-point remainder needs it.
  - `nextBeat`, `nextFrame`, `addBeats`, and `addInterval` across measure boundaries (a `4/4` fixture is suitable for the boundary assertions; `addInterval(..., 'eighth')` advances half a beat).
  - `nextFrame` rounding to the nearest `0.125` frame, pinning the `roundFrame` fix: `nextFrame(timeline, { measure: 0, beat: 0, frame: 0 }, 'frame')` returns `{ measure: 0, beat: 0, frame: 0.125 }` (the PoC formula returned `frame: 0`).
  - `eighth` advancing half a beat: `nextFrame(timeline, { measure: 0, beat: 0, frame: 0 }, 'eighth')` returns `{ measure: 0, beat: 0, frame: 0.5 }`.
  - Missing measure behaviour: `toToneTime` throws `TimelineError`; `fromToneTime` returns the last measure with `beat: 1`, `frame: 0`.

Do not touch any existing screen or service except the `Signature/index.ts` re-export.

### Step `7 / 8` — Format, run focused tests, and run `$APP` `npm run ci`

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over all created/modified files.
2. Run the focused tests:
   ```bash
   npm run test -- src/app/audio/time/utils.test.ts src/app/audio/services/Signature/getBeatsFromSignature.test.ts
   ```
3. Run the full package verification:
   ```bash
   npm run ci
   ```
   `npm run ci` runs `prettier . -c && eslint . && tsc --noEmit`, then `vite build`, then `vitest run --coverage`. It MUST pass.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the files listed in this iteration changed (plus no unrelated files).

### Step `8 / 8` — Commit `port-music-time-foundation`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `port-music-time-foundation`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(music-time): Port musical time types and utilities from Studio PoC.

- Add FooTime types, frame constants, and div-correct Tone conversions.
- Fix PoC `roundFrame` rounding and spell interval `eighth` correctly.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/src/app/audio/types.ts apps/one/src/app/audio/time/constants.ts apps/one/src/app/audio/time/utils.ts apps/one/src/app/audio/time/utils.test.ts apps/one/src/app/audio/services/Timeline/findMeasure.ts apps/one/src/app/audio/services/Timeline/findFirstMeasure.ts apps/one/src/app/audio/services/Timeline/findMeasureByToneBeat.ts apps/one/src/app/audio/services/Timeline/TimeLineError.ts apps/one/src/app/audio/services/Signature/getBeatsFromSignature.ts apps/one/src/app/audio/services/Signature/getBeatsFromSignature.test.ts apps/one/src/app/audio/services/Signature/index.ts
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   build(music-time): Port musical time types and utilities from Studio PoC.

   - Add FooTime types, frame constants, and div-correct Tone conversions.
   - Fix PoC `roundFrame` rounding and spell interval `eighth` correctly.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP/src/app/audio/types.ts` exists, imports nothing from Tone (no deep `tone/build/esm` import), exports the listed subset, spells `eighth`, and uses the fixed minimal `SongPart`/`FooSong` shapes.
- Verify `$APP/src/app/audio/time/constants.ts` exports `FRAME_SIZE_EIGHTH`, `FRAME_SIZE_SIXTEENTH`, `FRAME_SIZE_MINIMUM`, and `INTERVAL_FRAME_SIZES` with the required values and `eighth` key.
- Verify `$APP/src/app/audio/services/Timeline/` contains only the pure lookups (`findMeasure.ts`, `findFirstMeasure.ts`, `findMeasureByToneBeat.ts`, `TimeLineError.ts`) and no Timeline service, singleton, or barrel in this iteration.
- Verify `$APP/src/app/audio/time/utils.ts` has the fixed `roundFrame`, has the div-correct `toToneTime`/`fromToneTime`, omits `previousBeat`/`beatOrder`/`beatDistance`, and has no `console` logging.
- Verify `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts` implements `num / (div / 4)` and is re-exported from `Signature/index.ts`; existing signature validation tests still pass.
- Verify that no production consumer or wiring changed other than the `Signature/index.ts` re-export, and no new singleton was created for the new modules.
- Verify focused tests and `$APP` `npm run ci` pass, with the exact commands and counts recorded in the report.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/instructions/port-music-time-foundation__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
