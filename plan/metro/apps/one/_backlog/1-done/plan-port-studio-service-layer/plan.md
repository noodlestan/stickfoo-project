# Plan: Port Studio Service Layer

**ID:** `port-studio-service-layer`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Port the hand-written musical-time service layer of the Studio Sandbox PoC into Metro One, preserving its semantics, so beat-unit behaviour, live tempo and signature changes, accents, and future groove arrangements work correctly and the layer can later be extracted into libraries.

**Description:** Replace Metro One's thin Tone wrappers (Metronome counter-wrap over `scheduleRepeat('4n')`) with the PoC architecture under `checkouts/studio/apps/sandbox/src/audio`: a musical timeline (measures with signatures), a custom Transport scheduler ticking in quarter notes, live tempo/signature application at barlines and loop boundaries, and the Metronome as a timeline consumer with accent patterns. Ported names and semantics are preserved (`Song`, `SongPart`, `Arrangement`, `Timeline`, `FooTime`); adaptations are limited to explicit dependency injection, the `getTransport()` Tone API, and div-correct time conversions.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                     |
| ------------ | ------------------------------------------------ | ------------------------------------------- |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context.  |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.   |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.            |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.              |
| `$POC`       | `checkouts/studio/apps/sandbox`                  | Studio Sandbox PoC; port source, read-only. |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                 |

## Summary

Metro One's audio layer was adapted from the Studio Sandbox PoC service boundaries but simplified: the Metronome wraps a beat counter, the scheduler hardcodes quarter notes, and the beat-unit (`div`) setting has no effect on playback. The PoC's full abstraction — timeline measures, a custom scheduler, signature/tempo application at barlines, accent patterns — was designed by the requester and already contains the semantics Metro One needs, including arrangements that map onto the roadmap's groove switching, Pattern Mode, and Song Mode.

This plan ports that layer in five iterations: musical-time foundation, Timeline and Song data services, the Transport scheduler, the Metronome rewired as a timeline consumer, and Flash/Settings wiring against the new time source. Names and semantics from the PoC are kept verbatim so the result can later be extracted into libraries without a second rename; the metro UI may alias concepts locally (for example "groove") in components, but the ported services keep `Song`/`SongPart`/`Arrangement` terminology.

Known PoC defects are fixed during the port rather than copied: the Tone-time conversions ignore `div` scaling on the beat term, the loop window is hardcoded, the `eigth` interval name is misspelled, every PoC file imports the deprecated `Transport` singleton, and `roundFrame` multiplies by `FRAME_SIZE_MINIMUM` instead of dividing (returning 0 for any frame in `[0, 1)`).

Iterations are `READY` with one commit blueprint each. Every iteration needs file-by-file instructions (new service folders, rewritten test doubles, new API shapes), so each carries `INSTRUCTIONS_SELF_CONTAINED_FILE` mode and a self-contained instruction file under `./instructions/`.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the ported musical-time service layer in its audio services.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Add musical-time types, frame constants, and time utilities ported from `$POC/src/audio`, plus the pure Timeline lookup helpers those utilities depend on.
- Add the Timeline service built from Song arrangement and signature tracks, including pre-roll measures at the `100`-quarter offset.
- Replace the thin Transport wrapper with the PoC scheduler (`tick` at `4n`, UI time refresh at `32n`, schedule registry, loop handling computed from the timeline).
- Rewire the Metronome as a transport-schedule consumer with accent patterns and div-aware subdivisions.
- Drive Flash and the settings signature cycle from transport time; signature edits apply at the next loop.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Implement Metronome Settings Overlay (DONE) — the `ui-review` findings (beat unit has no effect; tempo needs restart) are the originating defects this plan resolves.
- Plan: Analyze Studio Sandbox Playback and Visualization POC (DONE) — identified the PoC service boundaries adapted by the current playback services.

### (Scope) Repository: Studio Sandbox PoC

**Record:** `$POC/package.json`

**Role:** Read-only port source under `src/audio/services`, `src/audio/time`, and `src/audio/types.ts`.

**Partial:**

- `path` — `$POC/src/audio/`

**Changes:**

- None. The PoC is not modified; it remains the reference implementation and future library-extraction source.

**Operations:**

- None.

**Dependencies:**

- None.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`. The PoC under `$POC` is read-only reference material.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Implement Metronome Settings Overlay (DONE) — `$PROJECT/_backlog/1-done/plan-implement-metronome-settings-overlay/plan.md`; its `ui-review` session found that changing the beat unit has no effect and that tempo changes require a restart.
- Plan: Analyze Studio Sandbox Playback and Visualization POC (DONE) — `$PROJECT/_backlog/1-done/plan-analyze-studio-sandbox-poc/plan.md`
- Plan: Establish Transport Scheduling (DONE) — `$PROJECT/_backlog/1-done/plan-establish-transport-scheduling/plan.md`; the thin scheduler this plan replaces.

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

- PoC services index — `$POC/src/audio/services/README.md`
- PoC types — `$POC/src/audio/types.ts` (`FooTime`, `FooSignature`, `FooMeasure`, `SongPart`, `Arrangement`, `FooSong`)
- PoC time utilities — `$POC/src/audio/time/utils.ts`, `$POC/src/audio/time/constants.ts`
- PoC Transport — `$POC/src/audio/services/Transport/Transport.ts`, `$POC/src/audio/services/Transport/createTransportSchedule.ts`; conversions in `$POC/src/audio/services/Transport/private/toToneTime.ts` and `$POC/src/audio/services/Transport/fromToneTime.ts` (ported into the time utilities with the div fix and fractional-sixteenth preservation)
- PoC Timeline — `$POC/src/audio/services/Timeline/Timeline.ts` and `private/make*Measures.ts`
- PoC Song data services — `$POC/src/audio/services/Song/Song.ts`, `private/makeArrangementTrackEvent.ts`, `$POC/src/audio/services/SongParts/SongParts.ts`
- PoC CurrentMeasure — `$POC/src/audio/services/CurrentMeasure/CurrentMeasure.ts`
- PoC Metronome notes — `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- PoC Metro demo song — `$POC/src/data/songs/Metro/index.ts` (one measure, loop on; its part carries no signature and `loop.end` measure 4 is ignored by the PoC Transport)
- Tone 14.9 API — `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts`, `Clock.js`, `$METRO/node_modules/tone/build/esm/core/context/Context.d.ts` (`getTransport()`, `lookAhead` 0.1s, tick-based loop jump)
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Roadmap — `$PROJECT/knowledge/planning/roadmap.md` (saved setups, bar counter, subdivisions, Pattern Mode, Song Mode)

## Items:

| Iteration / Instructions                                                                          | Status |
| ------------------------------------------------------------------------------------------------- | ------ |
| Iteration: Port Music-Time Foundation `./instructions/port-music-time-foundation.md`              | `DONE` |
| Iteration: Port Timeline and Song Services `./instructions/port-timeline-services.md`             | `DONE` |
| Iteration: Port Transport Scheduler `./instructions/port-transport-scheduler.md`                  | `DONE` |
| Iteration: Rewire Metronome Consumer `./instructions/rewire-metronome-consumer.md`                | `DONE` |
| Iteration: Wire Flash and Settings to Transport Time `./instructions/wire-flash-settings-loop.md` | `DONE` |

### Iteration: Port Music-Time Foundation

**Id:** `port-music-time-foundation`

**Status:** `DONE`

**Purpose:** Land the PoC musical-time vocabulary — types, frame constants, signature beat math, div-correct Tone conversions, and the pure Timeline lookups the utilities import — as tested pure modules with no playback behaviour change.

**Description:** Port the subset of `$POC/src/audio/types.ts` Metro One needs, `$POC/src/audio/time` utilities, the pure `findMeasure*` helpers from the PoC Timeline folder, and `getBeatsFromSignature`, fixing the PoC conversion and `roundFrame` defects in the copy. Nothing consumes the new modules yet.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/port-music-time-foundation.md`

**Changes:**

- Add `$APP/src/app/audio/types.ts` with the ported subset, keeping PoC semantics and names: `FooTime`, `FooSignature`, `FooInterval`, `FooMeasure`, `TimelineTrack`, `SignatureTrack`, `SignatureTrackEvent`, `ArrangementTrack`, `ArrangementTrackEvent`, `SongPart`, `Arrangement`, `TransportLoop`, `FooSong`. Spell the interval `eighth` instead of the PoC `eigth`. Fixed minimal shapes: `SongPart` is `{ id, name, signature?, measures? }` and `FooSong` is `{ title?, parts, arrangement, loop }`. Drop DAW-only types (events, lanes, tracks, instruments, channels, humanization, patterns, colours, metronome modes) and the PoC deep `tone/build/esm` import (it only served the dropped `LanePart`), so this file imports nothing from Tone.
- Add `$APP/src/app/audio/time/constants.ts` ported from the PoC: `FRAME_SIZE_EIGHTH` 0.5 (renamed from `FRAME_SIZE_EIGTH`), `FRAME_SIZE_SIXTEENTH` 0.25, `FRAME_SIZE_MINIMUM` 0.125, and `INTERVAL_FRAME_SIZES` mapping `measure` to `NaN`, `beat` 1, `eighth` 0.5, `sixteenth` 0.25, `frame` 0.125.
- Add the pure Timeline lookup helpers ported from `$POC/src/audio/services/Timeline/` into `$APP/src/app/audio/services/Timeline/`: `findMeasure.ts` (`measures[index + offset]`), `findFirstMeasure.ts`, `findMeasureByToneBeat.ts`, and `TimeLineError.ts` (keep the PoC filename spelling). These are pure functions over `TimelineTrack`; the PoC `time/utils.ts` imports them, so the utilities below cannot land without them. No Timeline service or singleton exists in this folder yet — the service is added by the next iteration, which re-exports these helpers.
- Add `$APP/src/app/audio/time/utils.ts` porting `nextMeasure`, `nextBeat`, `nextFrame`, `addBeats`, `addInterval`, and `nextDivision` (plus the internal `addMeasure`/`addFrame` map helpers), importing the lookups above exactly as the PoC does. Keep `TOLERANCE` 1/1000 and `isZero`; fix `roundFrame` to nearest-multiple rounding, `Math.round(frame / FRAME_SIZE_MINIMUM) * FRAME_SIZE_MINIMUM`, because the PoC expression `Math.round(frame * FRAME_SIZE_MINIMUM) / FRAME_SIZE_MINIMUM` returns 0 for every frame in `[0, 1)`. Drop `previousBeat`, `beatOrder`, and `beatDistance` (no metro consumer exists for them). Add no `console` logging.
- Port the conversions into the same `time/utils.ts`, from PoC `Transport/private/toToneTime.ts` and `Transport/fromToneTime.ts`, with the beat term scaled by `4 / div` in both directions and no global Tone singleton read:
  - `toToneTime(timeline, time): string` — quarters = `measure.startBeat + (time.beat + time.frame) * (4 / measure.signature.div)`; return `` `${Math.floor(quarters)}:0:${(quarters % 1) * 4}` `` (fractional sixteenths allowed). Throw `TimelineError` when the measure is missing (PoC behaviour). Bpm-free by construction, so it takes no transport argument.
  - `fromToneTime(transport, timeline): FooTime` — `transport` is structural `{ position: string }` (the value passed in production is the `getTransport()` instance; never the deprecated `Transport` singleton). Parse the position as cumulative quarters = first component + sixteenths/4 (middle component is 0 under `timeSignature = 1`, set in the Transport iteration; parse the sixteenths component numerically so fractional sixteenths such as `'100:0:0.5'` survive — do not truncate at `.` as the PoC does, because div 16 round-trips require fractional sixteenths). Foo offset = (quarters − `measure.startBeat`) × (`div / 4`); `beat` = floor, `frame` = remainder. Missing measure keeps the PoC fallback: last measure, beat 1, frame 0.
    Verify against the installed Tone 14.9 typings at `$METRO/node_modules/tone/build/esm/core/clock/Transport.d.ts` during implementation; do not add deep `tone/build/esm` imports.
- Add `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts` with the verbatim PoC logic `num / (div / 4)`, and export it from `Signature/index.ts`. The existing validated `setNum`/`setDiv`/`setSignature` service is untouched this iteration.
- Add unit tests following the colocated pattern:
  - `Signature/getBeatsFromSignature.test.ts` (formula `num / (div / 4)`): 4/4 → 4, 4/8 → 2, 3/8 → 1.5, 6/8 → 3, 4/2 → 8 quarters.
  - `time/utils.test.ts`, with hand-built `TimelineTrack` fixtures (odd signatures 3/8, 5/8, 12/8 with cumulative `startBeat`s): round-trips `FooTime → toToneTime → fromToneTime({ position })` for div 2, 4, 8, 16 including frame fractions (frame 0.5 at div 8 is one sixteenth); `nextBeat`/`nextFrame`/`addBeats`/`addInterval` across measure boundaries; `nextFrame` rounding to the nearest 0.125 frame (pins the `roundFrame` fix); `eighth` advancing half a beat.
- No production consumers and no wiring changes this iteration: existing services and screens are untouched (other than the `Signature/index.ts` re-export), and no singleton is created for the new modules.

**Dependencies:**

- None.

#### Commits:

| ID                           | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| ---------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `port-music-time-foundation` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `6a151784617955b6814febbef9773cd38423dd78` | `COMMITTED` |

##### Commit: `port-music-time-foundation`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(music-time): Port musical time types and utilities from Studio PoC.

- Add FooTime types, frame constants, and div-correct Tone conversions.
- Fix PoC `roundFrame` rounding and spell interval `eighth` correctly.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, tests).
- Conversion round-trip tests pass for div 2, 4, 8, and 16; new modules have no production consumers yet.

### Iteration: Port Timeline and Song Services

**Id:** `port-timeline-services`

**Status:** `DONE`

**Purpose:** Produce the PoC Timeline in Metro One: Song/SongParts data services, the signature track, and measure generation including pre-roll at the 100-quarter offset, plus the computed loop window — with no playback consumer yet.

**Description:** Port `Song`, `SongParts`, the Signature track derivation, and the Timeline service (`makeMeasures`, arrangement/pre-roll/fallback/post-roll measures, `findMeasure`, `findMeasureByToneBeat`) with explicit factory dependencies instead of the PoC `inject()` service locator, and module-private stores created per factory instance instead of module-level singletons. Preserve the `TRANSPORT_BEAT_OFFSET` of 100 quarters: Tone ticks cannot go negative, and the headroom is what allows pre-roll measures with negative indexes.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/port-timeline-services.md`

**Changes:**

- Add `$APP/src/app/audio/services/SongParts/` ported from the PoC, following metro factory naming: `createSongPartsService.ts` (per-instance `parts` signal; the PoC module-level store becomes factory-local), `constants.ts` (`MISSING_PART_ID` = `'MISSING_PART'`, `MISSING_PART`, `PRE_ROLL_PART_ID` = `'PRE_ROLL'`, and metro-only `DEFAULT_PART_ID` = `'metro'`), `types.ts`, and `index.ts` exporting the factory and a `songPartsService` singleton. `getPart(id)` falls back to `MISSING_PART`. Drop the PoC's unused `@/data/patterns` import from its constants file.
- Add `$APP/src/app/audio/services/Song/` ported from the PoC: `createSongService.ts` with factory dependency `{ songPartsService }`; per-instance signals for `title`, `arrangement`, and `loop`; `setData({ title, parts, arrangement, loop })` writing parts through the dependency and storing `loop` (accessor `loop()` — the PoC `setData` dropped it); `title` accessor; `createArrangementTrack` memo via `private/makeArrangementTrackEvent.ts` with the PoC carry-forward (`part.signature || previousEvent.signature || DEFAULT_SIGNATURE`), `measures = repeat × (part.measures || 1)`, `beats` via `getBeatsFromSignature`; and one new metro API, `updatePartSignature(partId, signature)`, implemented through `songPartsService.setParts` (used by Settings in the final iteration). Remove PoC `console.info` calls. `index.ts` exports the factory and a `songService` singleton seeded with the default song: one part `{ id: DEFAULT_PART_ID, name: 'metro', signature: { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV } }`, arrangement `[{ part: DEFAULT_PART_ID, repeat: 1 }]`, and loop `{ on: true, start: { measure: 0, beat: 0, frame: 0 }, end: { measure: 1, beat: 0, frame: 0 } }`. Repeat 1 plus the Tone loop (next iteration) is the unbounded groove; `loop.end` is stored but the loop window itself is computed from measures (see Findings).
- Extend the Signature service (`createSignatureService.ts`) with an optional factory dependency `{ songService }` — optional so existing no-argument test constructions keep working. When provided, `createSignatureTrack` is a memo deriving events from `songService.createArrangementTrack()` with exact PoC semantics: parts without a signature are skipped in the track (carry-forward happens in Song/`makeArrangementMeasures`, not here), and the result falls back to `DEFAULT_SIGNATURE_EVENTS` when no events were derived. When the dependency is absent, `createSignatureTrack` returns the default events. `constants.ts` gains `DEFAULT_SIGNATURE` (`{ num: 4, div: 4 }` from the existing defaults) and a shape-fixed `DEFAULT_SIGNATURE_EVENTS` = `[{ measure: 0, signature: DEFAULT_SIGNATURE, measures: 1, beats: 4 }]` satisfying `SignatureTrackEvent` (the PoC literal lacked `measures`/`beats` and carried a stray `repeat`; it also referenced `TRANSPORT_START` from the not-yet-ported Transport constants, hence the literal 0 here). Keep the existing metro validation (`SUPPORTED_SIG_NUMS`/`SUPPORTED_SIG_DIVS`, validated `setNum`/`setDiv`/`setSignature`) and the store's role as the "currently sounding signature" that Transport pushes at barlines from the next iteration. `Signature/index.ts` passes the `songService` singleton. Remove PoC `console.info` logging.
- Add `$APP/src/app/audio/services/Transport/constants.ts` now (the folder and thin service already exist; only this file is added this iteration): `TRANSPORT_BEAT_OFFSET` 100, `TRANSPORT_START` `{ measure: 0, beat: 0, frame: 0 }`, `TRANSPORT_MAX_TONE_TIME` `'99999:0:0'`, ported from the PoC so Timeline can import the offset.
- Add `$APP/src/app/audio/services/Timeline/`: `createTimelineService.ts` factory with dependencies `{ songService, signatureService }` and a `createTimelineTrack` memo composing, in PoC order, `makePreRollMeasures` (4 measures from `TIMELINE_NUM_PRE_ROLL_MEASURES` in `constants.ts`, indexes −4..−1, `startBeat` = 100 − beats × 4, part `PRE_ROLL_PART_ID`, signature = first signature event), `makeArrangementMeasures` (PoC carry-forward `signature || previousMeasure.signature || DEFAULT_SIGNATURE`; cumulative `startBeat` starting at `TRANSPORT_BEAT_OFFSET`), `makeFallbackMeasures` (only when measures do not exceed the pre-roll count: one `DEFAULT_SIGNATURE` measure at index 0, part `MISSING_PART_ID`), and `makePostRollMeasures` (one end measure, `end: true`, part `''`). Port `private/makeMeasures.ts`, `makePreRollMeasures.ts`, `makeArrangementMeasures.ts`, `makeFallbackMeasures.ts`, `makePostRollMeasures.ts` with the PoC logic minus `console` logging. `TimelineTrack.offset` is the pre-roll count (4). `Timeline/index.ts` exports the factory, a `timelineService` singleton, the loop-window helper below, and re-exports the pure `findMeasure`/`findFirstMeasure`/`findMeasureByToneBeat` helpers landed in the previous iteration (they stay in this folder; no move).
- Add the loop-window helper `services/Timeline/private/getLoopWindow.ts`, exported from `Timeline/index.ts`: `getLoopWindow(timeline)` returns `{ startBeat, endBeat }` in Tone quarters — start = `startBeat` of the first measure with `index >= 0` and not `end` (100 with pre-roll headroom; the fallback measure qualifies when the arrangement is empty), end = that last qualifying measure's `startBeat + beats`. Pre-roll and post-roll measures are excluded. This replaces the PoC Transport effect's hardcoded `100:0:0`–`104:0:0` window.
- Wire no playback consumer yet: Metronome, Transport service, and screens are untouched. New singletons (`songPartsService`, `songService`, `timelineService`) are created in their `index.ts` files; note `Signature/index.ts` now transitively imports `Song/index.ts`, so the default-song seed runs whenever the Signature singleton is imported — harmless signal writes, covered by existing tests still passing.
- Add unit tests, colocated:
  - `SongParts/createSongPartsService.test.ts`: `getPart` hit and `MISSING_PART` fallback; per-instance isolation.
  - `Song/createSongService.test.ts`: `setData` arrangement events across parts (measure/beats accumulation, signature carry-forward when a part omits one, `repeat × measures`); `updatePartSignature` rebuilding the arrangement memo; seeded default singleton shape.
  - `Signature/createSignatureService.test.ts` (extend): track derivation with a song dependency (signature-less parts skipped), default-event fallback with empty arrangement and with no dependency; existing validation cases unchanged.
  - `Timeline/createTimelineService.test.ts` (real Song/Signature factories): single-part cumulative `startBeat`s for 4/4 and 4/8; multi-part accumulation across different `div`s (4/4 then 4/8 counts 4 then 2 quarters); pre-roll indexes −4..−1 with `startBeat` below 100 and `offset` 4; empty arrangement fallback measure at index 0 / `startBeat` 100; post-roll end measure present; `getLoopWindow` for one 4/8 bar = `{ startBeat: 100, endBeat: 102 }` and excludes pre/post-roll.

**Dependencies:**

- Iteration: Port Music-Time Foundation `port-music-time-foundation`.

#### Commits:

| ID                       | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| ------------------------ | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `port-timeline-services` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `3ca2659f27154c01ecb41e6078a4917b2b787226` | `COMMITTED` |

##### Commit: `port-timeline-services`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(timeline): Port Timeline and Song services from Studio PoC.

- Add SongParts, Song, Signature-track, and Timeline factories with explicit DI.
- Compute loop window from measures; seed the default one-part groove song.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, tests).
- Timeline measures, pre-roll offset, fallback/post-roll, and loop window are covered by tests for single-part and multi-part arrangements; playback paths unchanged.

### Iteration: Port Transport Scheduler

**Id:** `port-transport-scheduler`

**Status:** `DONE`

**Purpose:** Replace the thin Transport wrapper with the PoC scheduler — signal store, quarter-note event tick, 32nd-note UI time refresh, schedule registry, timeline-computed looping, live tempo sync — and adapt the Metronome minimally to the new `schedule()` API in the same iteration so playback keeps clicking signature beats.

**Description:** Port `Transport.ts`, its store, `shouldTrigger`, and `createTransportSchedule`, converting every deprecated `Transport` singleton reference to the `getTransport()` instance (metro already migrated in `fd8e596`), setting `timeSignature = 1` so Tone's first position component reads as cumulative quarters, and computing the loop window from the Timeline instead of the PoC hardcoded `100:0:0`–`104:0:0`. The old `scheduleBeat`/`unscheduleBeat`/`setBpm` wrapper API is retired here with no compatibility shims; the Metronome's interim per-beat BPM sync is removed because the Transport tempo effect supersedes it.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/port-transport-scheduler.md`

**Changes:**

- Rewrite `$APP/src/app/audio/services/Transport/types.ts`: `TransportFunction = (currentTime: number, time: FooTime) => void`, `TransportSchedule { id, fn, interval, next }`, and `TransportService { isPlaying, time, loopCount, isLooping, start, stop, rewind, goTo, setLoopOn, schedule, unschedule, onSkip }`. Delete `BeatCallback`, `scheduleBeat`, `unscheduleBeat`, and `setBpm`. (The PoC `toggle` maps onto metro's existing `start`/`stop` pair; no `toggle` is added.)
- Rewrite `createTransportService.ts` as a factory with dependencies `{ timelineService, signatureService, tempoService }`, obtaining the Tone transport via `getTransport()` inside the factory (existing metro test-mocking pattern via `vi.mock('tone')`). Per-instance state replaces PoC module-level singletons: `isPlaying`, `time`, `loop` signals, `loopCount` signal, schedules array with local counter, and skip listeners as a plain `Set` (`onSkip` returns an unsubscribe function; do not add the `@solid-primitives/event-bus` dependency the PoC uses). Hold a per-instance sounding `TimelineTrack` snapshot refreshed in `jumpToTime`, in `start()` when not already playing, and in the `loopStart` handler; `processTimeline`, `tick`, `resetSchedules`, and `schedule` use the snapshot so a timeline rebuild cannot change beat mapping or signatures mid-loop.
- Keep the two-repeat structure exactly, registered in factory-scope effects with cleanup (`Transport.clear(id)` on dispose; tests that assert cleanup wrap creation in `createRoot`):
  - `scheduleRepeat(tick, '4n', 0)` — musical events only: `processTimeline()`, push the barline signature, fire due schedules via `shouldTrigger`, advance each `next` with `addInterval`.
  - `scheduleRepeat(processTimeline, '32n', 0)` — refreshes the `time` signal and barline signature for the UI; never fires schedules. Do not move events to a `32n` tick.
  - Tempo effect: `transport.bpm.value = tempoService.bpm()` inside a tracked effect, so live tempo changes apply without restart and the initial bpm is applied on creation (pure Tempo store stays Tone-free).
  - Loop effect: depends on `loop().on` and `loopCount()` (not on every timeline memo change, so a mid-cycle edit cannot move `loopEnd` mid-cycle — final-iteration semantics). Read the latest timeline inside `untrack(() => timelineService.createTimelineTrack())`. When loop is on, set `transport.loop = true` and `loopStart`/`loopEnd` from `getLoopWindow(timeline)` as `` `${startBeat}:0:0` `` / `` `${endBeat}:0:0` `` (quarters, valid under `timeSignature = 1`); when off, `loopEnd = TRANSPORT_MAX_TONE_TIME`.
- Implement lifecycle with explicit position semantics:
  - `start()`: Tone `start()` + `setIsPlaying(true)`; position preserved.
  - `stop()`: Tone `pause()` + `jumpToTime(TRANSPORT_START)` + `setIsPlaying(false)`. Never Tone `stop()`, which resets ticks to 0 — invalid at the 100-quarter offset. This preserves the UI reset-to-beat-1 behaviour.
  - Internal `jumpToTime(time)`: `transport.position = toToneTime(timeline, time)`, `setTime`, push measure signature, `resetSchedules(time)`. `rewind()` = `jumpToTime(TRANSPORT_START)`; creation calls `rewind()` once (PoC parity). `goTo(time, interrupt?)` keeps PoC semantics (jump only when stopped or interrupted).
  - `tick` end-of-timeline case: when there is no measure or the end measure has `beat > 0`, pause (Tone `pause()` + `isPlaying` false, no rewind) and fire nothing — the PoC `toggle()`-pause behaviour for finite non-looping playback. Unreachable while the metro loop is on, since Tone jumps at `loopEnd`.
  - `loopStart` handler registered once via `transport.on('loopStart', handler)` (unregister on dispose if the Tone emitter exposes `off`; verify in 14.9 typings). Handler: `time = fromToneTime(...)`, `resetSchedules(time)` (`nextDivision` per schedule), push first loop measure's signature, increment `loopCount`, emit skip listeners with the loop-start `FooTime`.
  - `schedule(fn, interval)`: id from the local counter, `next = nextDivision(timeline, fromToneTime(...), interval)`, push, return id. `unschedule(id)`: remove by id, no-op when absent. `setLoopOn(on)`: update the loop signal preserving start/end.
  - `processTimeline()`: read `fromToneTime`, `findMeasure`; when found, `setTime` and, only at `beat === 0 && frame === 0`, push `measure.signature` into the Signature store. Returns `{ timeline, time, measure }` for `tick`.
- Port `private/shouldTrigger.ts` verbatim. Add `createTransportSchedule.ts`: `createTransportSchedule(transportService, fn, interval, shouldSchedule?)` — a Solid effect that schedules while `transportService.isPlaying()` and the predicate holds, unscheduling on cleanup (the PoC `inject(Transport)` becomes the explicit first parameter). `index.ts` exports the factory, types, constants, `createTransportSchedule`, and a `transportService` singleton built from the timeline/signature/tempo singletons, followed by `transportService.setLoopOn(songService.loop().on)` so the seeded default song loops.
- Tone service: in `createToneService.ts` `start()`, after `context.resume()` succeeds, set `getTransport().timeSignature = 1` through the same dynamic `tone` import (PoC `Tone.ts` parity — this is what makes position's first component cumulative quarters). Update `createToneService.test.ts`'s `tone` mock to include `getTransport` returning the transport double (or a `{ timeSignature }` stub) and assert it becomes 1.
- Minimal Metronome adapter (the consumer rewire is the next iteration): in `createMetronomeService.ts`, replace `scheduleBeat`/`handleBeat`/per-beat `setBpm` with registration inside `start()` — after `transportService.start()`, `scheduledId = transportService.schedule((currentTime, time) => { samplerService.playSample(time.beat + 1, currentTime); setCurrentBeat(time.beat + 1); }, 'beat')` — and `unschedule(scheduledId)` in `stop()`. Delete both `setBpm` call sites and stop destructuring `tempoService` (the dependency stays in the deps type and construction this iteration; the next iteration reads `bpm()` again for offset math). Keep `toneService.start()` await and the playback-generation guard, `isPlaying`/`currentBeat` signals, and `stop()` resetting the visible beat to 1. `Metronome/index.ts` passes the exported `transportService` singleton (avoiding a second Transport instance and duplicate repeats) and keeps its two sampler slot loading lines unchanged this iteration.
- Test doubles under `$APP/src/test/helpers/transport/` (note the `src/` prefix): extend `transportMock.ts` into a Tone Transport double — `bpm` (existing `transportBpmMock`), mutable `position` starting at `'100:0:0'`, `loop`, `loopStart`, `loopEnd`, `timeSignature`, `start`/`pause`/`stop` mocks, `on(event, callback)` capturing handlers into an exported `transportHandlers` record, `scheduleRepeat` capturing into a renamed `scheduledRepeats.ts` (`scheduledRepeats: { callback, interval }[]`, ids are index + 1), and `clear`. Delete `scheduledBeats.ts`/`ScheduledBeat` and update imports in the Transport, Metronome, and VisualizationScreen tests in this iteration. Keep the existing `as unknown as typeof Transport` cast pattern (adjust only if lint/type-check rejects it).
- Tests:
  - Rewrite `createTransportService.test.ts`: creation registers `4n` + `32n` repeats and rewinds position to `'100:0:0'`; tempo signal changes reach `transportBpmMock.value` with no restart; schedules fire at beat/eighth `FooTime` divisions (set mock `position`, invoke the `4n` callback); firing the captured `loopStart` handler resets schedules, pushes the first-measure signature, increments `loopCount`, and emits skip listeners; loop window strings come from the timeline (one `4/8` bar is `'100:0:0'`–`'102:0:0'`); `stop()` pauses and rewinds to loop start; signature store changes only at barlines; `unschedule` stops firing; loop-off end measure pauses without firing. Use a stub `timelineService` returning a fixture `TimelineTrack` (structural cast, as with existing doubles) for scheduler units, and the real Timeline factory for the loop-window case. Wrap creation in `createRoot` where disposal is asserted.
  - Update `createMetronomeService.test.ts`: drive beats by setting mock `position` and invoking the `4n` tick; assert slot samples advance by signature beat and wrap (e.g. 8/8 signature with div 8 walking eighth-note positions to beats 1–8 over a fixture whose measure `beats` spans those eight FooTime beats) — this already proves div-aware clicking end-to-end. Remove the old `scheduleBeat` id/`clear` assertions.
  - Update `VisualizationScreen.test.tsx` mechanically: import `scheduledRepeats`, select the `4n` callback, set mock `position` before invoking; do not clear `scheduledRepeats` or `transportHandlers` in `beforeEach` because the app transport singleton registers them at module import; beat-text, flash-state, and sampler-slot assertions keep their intent unchanged this iteration.

**Dependencies:**

- Iteration: Port Timeline and Song Services `port-timeline-services` (Transport consumes the Timeline and Signature services).

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| -------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `port-transport-scheduler` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `f42ede0b9857d85e6f80ecaa618f04a79d6fa16c` | `COMMITTED` |

##### Commit: `port-transport-scheduler`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(transport): Port timeline scheduler and looping from Studio PoC.

- Schedule musical events at 4n and refresh UI time at 32n.
- Compute loop window from Timeline; sync tempo and barline signatures live.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, tests).
- No deprecated `Transport` singleton imports remain in ported code (only `getTransport()`); scheduler, loop reset, tempo sync, and barline signature tests pass against the updated doubles; Metronome clicks signature beats via `schedule()`.

### Iteration: Rewire Metronome Consumer

**Id:** `rewire-metronome-consumer`

**Status:** `DONE`

**Purpose:** Make the Metronome a timeline consumer: scheduled per beat through `createTransportSchedule`, generating accent-pattern notes with div-aware subdivisions, ending the counter-wrap implementation.

**Description:** Port `getMetronomeNotes` (accent table, velocities) with metro frame semantics and arithmetic audio-time offsets, generalize the PoC subdivision rule (only `div` 8) to `div` 16, construct the Metronome's own `C1`/`C2` sampler via the PoC sampler factory, and retire the slot sampler API once its last production consumer (the Metronome) has moved.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/rewire-metronome-consumer.md`

**Changes:**

- Port `getMetronomeNotes` into `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts`, keeping the PoC `steps` accent table (indexes 3–16) and velocity rules verbatim: first beat (`beat === 0 && frame === 0`) → note `C1`, velocity 1; subdivision frame → velocity 0.2; accented beat → velocity 1; ordinary beat → velocity 0.5. The table's accent lists are 0-based beat indexes in the PoC (`accents.includes(beat)` with 0-based `beat`) — keep them exactly, do not renumber. Signature: `getMetronomeNotes(num, div, time, bpm)` returning only the current beat's notes as `{ note, velocity, offsetSeconds }[]`, where `offsetSeconds = frame × (4 / div) × (60 / bpm)` computed arithmetically in quarter units (no Tone `Time` conversion, no deep `tone/build/esm` imports; arithmetic is the planned path — verify the installed 14.9 typings during implementation before considering any `Time` API use). Subdivisions generalized from the PoC `div === 8` rule, expressed in metro beat-frame fractions (the PoC's frame-`2` sixteenths encoding is not copied): `div` 8 adds frame 0.5; `div` 16 adds frames 0.25, 0.5, 0.75; `div` 2 and `div` 4 add none.
- Extend the Sampler service (`createSamplerService.ts`) with the PoC factory `createSampler({ map }) → { isReady, sampler }`, built on the existing injected `Sampler` implementation (`{ Sampler }` factory dependency) with `.toDestination()` and an `onload` readiness signal. In the same iteration, retire the slot API — `loadSample`, `isSampleReady`, `playSample`, `SampleSlot`/`SampleSource` types, and the slot/note/duration constants — from the Sampler service files and `index.ts` exports. Planning verified the only production consumers are the Metronome factory and its `index.ts` loading lines, both rewritten below; if implementation grep finds another production consumer, keep the slot API, say so in the report, and do not force this removal.
- Rewire `createMetronomeService.ts`:
  - Dependencies `{ toneService, tempoService, signatureService, samplerService, transportService }`; `tempoService` is read again this iteration, for `bpm()` only (offset math) — never written to the transport here.
  - Own sampler instance: `const { isReady, sampler } = samplerService.createSampler({ map: { C1: '/audio/metronome/click.wav', C2: '/audio/metronome/wood.mp3' } })` (metro `public/audio/metronome/` assets, verified present; the PoC's bundled sample imports are not ported). Expose `isReady` on the returned service (PoC parity).
  - Tick: `const tick = (currentTime, time) => { const div = signatureService.div(); for (const { note, velocity, offsetSeconds } of getMetronomeNotes(signatureService.num(), div, time, tempoService.bpm())) sampler.triggerAttackRelease(note, \`${div}n\`, currentTime + offsetSeconds, velocity); }`, reading `num()`/`div()` from the Signature service at trigger time (the sounding signature Transport pushed).
  - Registration: internal `isOn` signal + `createTransportSchedule(transportService, tick, 'beat', () => isOn())` at factory scope. `start()` keeps `toneService.start()` await + playback-generation guard, then `transportService.start()` and `setIsOn(true)` / `setIsPlaying(true)`; `stop()` sets both false and calls `transportService.stop()` (effect cleanup unschedules). Delete the manual schedule id handling from the previous iteration's adapter and all counter state (`nextBeat`, `scheduledBeatId`).
  - Public API: keep `{ isPlaying, currentBeat, start, stop }` and add `isReady`. `currentBeat` becomes a derivation of transport time — `() => { const t = transportService.time(); return t.measure < 0 ? 1 : t.beat + 1; }` — replacing the signal (final screen wiring still lands next iteration).
  - `Metronome/index.ts`: delete the two global `samplerService.loadSample(...)` lines and construct with the exported `transportService` singleton (no inline `createTransportService()`).
- Extend `$APP/src/test/helpers/sampler/ToneSamplerDouble.ts`: record the fourth `triggerAttackRelease` argument (`velocity`) alongside note/duration/scheduledTime.
- Tests:
  - `Metronome/private/getMetronomeNotes.test.ts`: accent velocities for numerators 5, 7, 12; first beat is `C1` at velocity 1; ordinary beats 0.5; `div` 8 yields the halfway subdivision at velocity 0.2 with offset 0.5 × (4/8) × 60/bpm; `div` 16 yields quarter subdivisions with scaled offsets; `div` 4 and `div` 2 yield none; offsets scale inversely with the `bpm` argument.
  - Rewrite `Sampler/createSamplerService.test.ts` around `createSampler`: map supplied to the double, readiness flips on `onload`, per-instance isolation (replacing the slot tests).
  - Rewrite the playback cases in `createMetronomeService.test.ts`: start unlocks Tone and starts transport; ticking across positions triggers `C1` only on beat 0 (including after a fired `loopStart` reset) and `C2` otherwise, with `${div}n` durations and accent velocities forwarded; changing `div` while playing changes subdivision density from the next beat/barline push; stop unschedules (further ticks record no sampler calls) and resets the visible beat to 1; the stops-during-startup generation-guard case is retained.
  - Update `VisualizationScreen.test.tsx` sampler assertions (suite must stay green this iteration): one sampler instance with map `{ C1: '/audio/metronome/click.wav', C2: '/audio/metronome/wood.mp3' }`, durations `'4n'` at the default signature, velocity recorded; flash/beat assertions unchanged in intent.

**Dependencies:**

- Iteration: Port Transport Scheduler `port-transport-scheduler` (`createTransportSchedule` and the sampler factory surface).

#### Commits:

| ID                          | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| --------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `rewire-metronome-consumer` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `0c277c212c778bec33193f26ccde4da4036c1c2b` | `COMMITTED` |

##### Commit: `rewire-metronome-consumer`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metronome): Rewire Metronome as a transport-schedule consumer.

- Add accent patterns and div-aware subdivisions incl. div 16.
- Give Metronome its own C1/C2 sampler; retire slot sampler API.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, tests).
- Accent patterns, div subdivisions, and loop-wrap sample selection are covered by tests; no counter-wrap state and no slot sampler API remain (unless the grep escape hatch above fired, which must be reported).

### Iteration: Wire Flash and Settings to Transport Time

**Id:** `wire-flash-settings-loop`

**Status:** `DONE`

**Purpose:** Point the UI at the new time source: Flash beats and bar position derive from `Transport.time` via the CurrentMeasure selector, and settings signature edits apply at the next loop while tempo stays live.

**Description:** Port the `CurrentMeasure` selector pattern, drive `VisualizationScreen`/`BeatSpaces` inputs from transport `FooTime` instead of service-local counters, and make Settings signature edits write the configured song part signature (rebuilding the Timeline) while the sounding signature — and therefore Flash — only changes when the loop wraps.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/wire-flash-settings-loop.md`

**Changes:**

- Add `$APP/src/app/audio/services/CurrentMeasure/` ported from the PoC: `createCurrentMeasureService.ts` factory with dependencies `{ timelineService, transportService }` (no `inject()`), exposing `currentMeasure()`, `currentMeasureIndex()` (−1 when undefined), `isPreRoll()` (`time().measure < 0`), `preRollCount()` (timeline `offset`), `loopCount()` (delegates to `transportService.loopCount()`), and `isPostRoll()` implemented as `currentMeasure()?.end === true` — the PoC formula `time.measure >= measures.length + offset` double-counts the pre-roll offset, so it is corrected here and pinned by test. `index.ts` exports the factory and a `currentMeasureService` singleton.
- Rewire `screens/VisualizationScreen.tsx` derivations (handlers, labels, disabled states unchanged): import `currentMeasureService`, `transportService`, and keep `signatureService` for the sounding signature and fallback. `beatsPerMeasure = () => transportService.isPlaying() ? signatureService.num() : (currentMeasureService.currentMeasure()?.signature.num ?? signatureService.num())` (the sounding signature while playing so a queued edit is not shown until `loopStart`; the configured current-measure signature while stopped or when no measure is found); `currentBeat = () => { const t = transportService.time(); return t.measure < 0 ? 1 : Math.min(t.beat + 1, beatsPerMeasure()); }`. Feed both to `BeatSpaces` (the component itself is unchanged — props-only, its test untouched) and to the `Beat X of Y` text, replacing the `signatureService.num()` / `metronomeService.currentBeat()` derivations. Start/Stop still go through `metronomeService`.
- Make Settings signature edits write the configured signature (`settings/SettingsForm.tsx`): the form's displayed num/div come from the configured part — `songPartsService.parts().find(part => part.id === DEFAULT_PART_ID)?.signature ?? { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV }` — and the num/div handlers merge the changed, validated field (existing `SUPPORTED_SIG_NUMS`/`SUPPORTED_SIG_DIVS` checks kept) and call `songService.updatePartSignature(DEFAULT_PART_ID, next)`. The sounding `signatureService` is no longer written by the UI at all (Transport pushes it at barlines/`loopStart`); the form may therefore legitimately show a queued signature that differs from Flash while playing. Tempo handlers/field are unchanged and stay live through the Transport tempo effect. When stopped, an edit applies on next start because `stop()` rewinds to the loop start and the first `processTimeline` pushes the rebuilt first measure's signature.
- Transport loop-window timing guard: confirm (and, if the effect tracked the timeline memo directly, adjust) that the loop effect reapplies `loopStart`/`loopEnd` only when the loop toggles or at `loopStart` via `loopCount` — never on a bare timeline rebuild — so a mid-cycle signature edit cannot move `loopEnd` mid-cycle or jump the position. Schedules likewise re-arm from the rebuilt timeline only at `loopStart`/`jumpToTime` resets, per `resetSchedules`.
- Verify Start/Stop UX against pause-plus-rewind semantics: Stop returns Flash to beat 1 of the (still sounding) signature; Start resumes from the loop start; existing labels, error alert, and disabled states are preserved. No count-in screen behaviour is added (pre-roll stays structural).
- Tests:
  - `CurrentMeasure/createCurrentMeasureService.test.ts` with the real Timeline factory (seeded default song) and a signal-backed minimal transport double (`time()` / `loopCount()` accessors): current measure/index track transport time, pre-roll detection for negative measures, `preRollCount` 4, post-roll only on the end measure, `loopCount` delegation.
  - `VisualizationScreen.test.tsx`: drive UI refresh by setting mock `position` and invoking the `32n` callback (and the `4n` tick for audio/signature pushes); assert beat spaces and `Beat X of Y` follow transport time; a signature edit queued while playing (through the Settings controls or `updatePartSignature`) keeps the old beat count until the captured `loopStart` handler fires, then Flash resets to beat 1 with the new count; Stop resets to beat 1 keeping the spaces rendered.
  - `SettingsForm.test.tsx`: num/div edits update the configured part signature in `songPartsService` and do not immediately change sounding `signatureService.num()`/`div()`; tempo edits remain immediate; "renders the current signature" seeds the configured part instead of the sounding store; `afterEach` resets both the configured signature (via `songService.updatePartSignature(DEFAULT_PART_ID, default)`) and the sounding store (existing `signatureService.setSignature` reset kept).
  - `BeatSpaces.test.tsx` unchanged; run it to prove the props-only boundary held.

**Dependencies:**

- Iteration: Rewire Metronome Consumer `rewire-metronome-consumer`.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash                                       | Status      |
| -------------------------- | ---------------------------------- | -------- | ------------------------------------------ | ----------- |
| `wire-flash-settings-loop` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `257835dd6ecb0dc0f08aaf4abc48606a6005a315` | `COMMITTED` |

##### Commit: `wire-flash-settings-loop`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(flash): Drive Flash from transport time and next-loop signatures.

- Derive beats from CurrentMeasure and transport time.
- Apply signature edits at next loop; keep tempo live.
```

**Green-state commit blueprint:**

- `$APP` `npm run ci` passes (lint including type-check, build, tests).
- Flash beat spaces follow transport time across loop wraps; a playing signature edit changes the beat count only at the next loop; no deprecated `Transport` singleton imports anywhere in ported code.

## Work

### Next

All five iterations are `DONE`: `port-music-time-foundation` → `port-timeline-services` → `port-transport-scheduler` → `rewire-metronome-consumer` → `wire-flash-settings-loop`.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **DAW event playback** — PoC `Part.events`, lanes, tracks, instruments, and humanization types have no metronome consumer and are not ported.
- **Service-locator wiring** — the PoC `inject()` (`solid-services`) and module-level store singletons are replaced by metro's explicit factory dependencies; no new dependency is added for `@solid-primitives/event-bus`.
- **Renaming ported concepts** — `Song`, `SongPart`, `Arrangement`, `Timeline`, and `Foo*` names are preserved for later library extraction; metro components may alias them locally only.
- **Count-in UX** — pre-roll measures are ported as timeline structure, but no count-in screen behaviour is added in this plan.
- **Compatibility shims** — the retired `scheduleBeat`/`unscheduleBeat`/`setBpm` wrapper API and the slot sampler API are removed in their iterations with all consumers rewired in the same commit; no interim shims are kept.

### Evidence

- At the same BPM, beat unit 8 clicks twice as fast as unit 4 and unit 2 half as fast (conversion and scheduler tests).
- Tempo changes apply during playback without restart; signature changes apply at the next loop, never mid-bar.
- The one-bar groove loops seamlessly: after many loop wraps the beat phase and sample selection do not drift (mocked-tick tests).
- Accent patterns differentiate beats for compound numerators (5, 7, 12) and subdivisions follow the beat unit.
- Package lint, type-check, tests, and build pass for `$APP` with no deprecated `Transport` singleton imports in ported code.

### Findings

- **Current metro divergence** — the adapted playback layer kept PoC boundaries (Tempo/Signature/Tone/Sampler services) but dropped its scheduler: `MetronomeService` wraps a `nextBeat` counter over Tone `scheduleRepeat('4n')` in `Transport/scheduleBeat`, so `signatureService.div()` is never read during playback (the `ui-review` beat-unit defect) and BPM reaches the transport only in `start()`.
- **Tick model (re-investigated)** — Tone invokes `scheduleRepeat` callbacks ahead of their audio time (`Context.lookAhead` defaults to 0.1s). The PoC `tick` at `4n` therefore fires once per quarter: it reads position at invocation, and triggered notes are placed sample-accurately at the callback time plus offsets (`getMetronomeNotes` returns in-beat offsets). A consequence the requester identified: events already triggered cannot be retracted by later UI edits (for example deleting a note), with an edit horizon of up to one quarter note — musically reasonable. The `32n` repeat only refreshes UI time and barline signature. Moving events to a `32n` tick would multiply callbacks roughly eight-fold for no audible benefit; the PoC ran heavy canvas visualisations smoothly under the `4n`/`32n` split.
- **Looping difference** — the PoC timeline is finite (arrangement measures plus a post-roll end measure that stops playback), with optional Tone looping whose window the Transport effect hardcoded to `100:0:0`–`104:0:0` (exactly the Metro demo song's single 4/4 measure at the 100-quarter offset; `FooSong.loop.end` was ignored). Metro One's groove is instead an infinitely repeating one-bar cycle, currently achieved with no Tone loop at all (unbounded transport, counter wrap). The port therefore treats the arrangement as one loop cycle: loop start/end are computed from timeline `startBeat`s, Tone's tick-accurate jump (`setTicksAtTime` on reaching `loopEnd`, emitting `loopStart`) resets schedules, and the signature store re-syncs to the first loop measure.
- **Offset 100** — `TRANSPORT_BEAT_OFFSET` keeps arrangement start at Tone quarter 100 so pre-roll measures can carry negative indexes (Tone ticks cannot be negative). Kept verbatim.
- **Conversion defect** — PoC `toToneTime` adds `beat` unscaled and `fromToneTime` returns quarter positions as beat indexes, both only correct for `div` 4 (the frame term's bpm factors cancel). Fixed by scaling `(beat + frame) × (4 / div)` in both directions with round-trip tests.
- **Deprecated Tone singleton** — the PoC imports `{ Transport }` from `tone` in Tempo, Transport, Tone, and both conversion helpers; installed Tone 14.9.17 marks that export `@deprecated` in favour of `getTransport()` (metro migrated in `fd8e596`). The PoC service's own `time` signal is unrelated and ports unchanged. Deep `tone/build/esm` imports are replaced with public exports or arithmetic.
- **Tempo coupling** — PoC `Tempo.setBpm` writes `Transport.bpm.value` directly (live). Metro's pure Tempo store is better for tests, so the port keeps the store pure and syncs to the transport inside the Transport service; the interim per-beat BPM sync in `Metronome.handleBeat` is removed when the scheduler lands.

### Decisions

- **Port, don't rename** — `Song`/`SongPart`/`Arrangement`/`Timeline`/`Foo*` semantics and names are preserved so the layer can be extracted into libraries later without a second rename; metro UI aliasing ("groove") is local to components if needed.
- **Keep the offset and pre-roll** — `TRANSPORT_BEAT_OFFSET` 100 and 4 pre-roll measures are ported as structure, even though the MVP loop starts at arrangement measure 0.
- **Keep the 4n/32n tick split** — musical events tick per quarter; UI time refreshes per 32nd. No event tick-rate change.
- **Signature changes apply next loop** — settings edits rebuild the timeline but only take effect at the loop wrap (immediately when stopped); tempo remains live.
- **Explicit factories over inject** — PoC `inject()` service location and module-level stores become metro-style factory dependencies with per-instance signals, matching existing Metronome/Transport construction and test doubles.
- **Loop from the timeline** — the hardcoded PoC `100:0:0`–`104:0:0` window becomes a computed window (first arrangement measure `startBeat` plus summed beats); the finite timeline describes one loop cycle, which is what makes multi-groove routines (switching every X measures) and roadmap Pattern/Song modes expressible later.

### Knowledge to Update

- `$PROJECT/knowledge/design/overview.md` / `components.md` (to be created by Plan: Update Flash Knowledge) — record the ported service layer and its PoC provenance when the scheduler iteration lands (coordinate with Plan: Consolidate Application Architecture).
- `$PROJECT/knowledge/adr/` (to be created) — consider a Tone-integration ADR update for `getTransport()`, the `timeSignature = 1` position trick, and the timeline loop model once proven in the app.

### Follow Ups

- **Library extraction** — after the port proves the layers in Metro One, extract `music-time`, `timeline`, and `transport-scheduler` packages from the ported code (not from the pre-port thin wrappers).
- **Count-in** — surface pre-roll measures as an optional count-in once the loop model is stable.
- **Finite routines** — a practice routine that ends (post-roll end measure) instead of looping forever.
- **Pre-extraction seams (architect review)** — inject the Tone transport instead of `getTransport()` inside the factory and drop import-time seeding in index singletons; invert the signature push (transport emits measure/loop events, the app owns the sounding store); move Timeline lookups and `getBeatsFromSignature` into the music-time core to break the `time` ↔ `services/Timeline`/`Signature` folder cycle; expose Transport's sounding snapshot for `CurrentMeasure` instead of the live timeline memo; honour stored loop start/end for Pattern Mode subranges and a true pause API (`stop()` is pause+rewind) for the pause/bar-counter roadmap; replace hard-coded subdivisions-by-`div` with a user setting and the hard-coded `DEFAULT_PART_ID` in Settings.

### Feedback

- An earlier estimate framed this port as days-to-weeks of work; the requester corrected that agent execution of a mechanical port is minutes-to-hours per iteration, with regressions certain and handled by per-iteration tests and commits.
