# Plan: Port Studio Service Layer

**ID:** `port-studio-service-layer`

**Status:** `DRAFT`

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

Known PoC defects are fixed during the port rather than copied: the Tone-time conversions ignore `div` scaling on the beat term, the loop window is hardcoded, the `eigth` interval name is misspelled, and every PoC file imports the deprecated `Transport` singleton.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the ported musical-time service layer in its audio services.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Add musical-time types, frame constants, and time utilities ported from `$POC/src/audio`.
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
- PoC Transport — `$POC/src/audio/services/Transport/Transport.ts`, `createTransportSchedule.ts`
- PoC Timeline — `$POC/src/audio/services/Timeline/Timeline.ts` and `private/make*Measures.ts`
- PoC Metronome notes — `$POC/src/audio/services/Metronome/private/getMetronomeNotes.ts`
- PoC Metro demo song — `$POC/src/data/songs/Metro/index.ts` (one measure, loop on)
- Tone 14.9 API — `$APP/node_modules/tone/build/esm/core/clock/Transport.d.ts`, `Clock.js`, `Context.js` (`getTransport()`, `lookAhead` 0.1s, tick-based loop jump)
- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Roadmap — `$PROJECT/knowledge/planning/roadmap.md` (saved setups, bar counter, subdivisions, Pattern Mode, Song Mode)

## Items:

| Iteration / Instructions                                          | Status  |
| ----------------------------------------------------------------- | ------- |
| Iteration: Port Music-Time Foundation (inlined in iteration)      | `DRAFT` |
| Iteration: Port Timeline and Song Services (inlined in iteration) | `DRAFT` |
| Iteration: Port Transport Scheduler (inlined in iteration)        | `DRAFT` |
| Iteration: Rewire Metronome Consumer (inlined in iteration)       | `DRAFT` |
| Iteration: Wire Flash and Settings to Transport Time (inlined)    | `DRAFT` |

### Iteration: Port Music-Time Foundation

**Id:** `port-music-time-foundation`

**Status:** `DRAFT`

**Purpose:** Land the PoC musical-time vocabulary — types, frame constants, signature beat math, and div-correct Tone conversions — as tested pure modules with no playback behaviour change.

**Description:** Port the subset of `$POC/src/audio/types.ts` Metro One needs, `$POC/src/audio/time` utilities, and `getBeatsFromSignature`, fixing the PoC conversion defect in the copy. Nothing consumes the new modules yet.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add `$APP/src/app/audio/types.ts` with the ported subset, keeping PoC semantics and names: `FooTime`, `FooSignature`, `FooMeasure`, `TimelineTrack`, `SignatureTrack`, `SignatureTrackEvent`, `ArrangementTrack`, `ArrangementTrackEvent`, `SongPart`, `Arrangement`, `TransportLoop`, `FooSong` (minimal fields the services use). Spell the interval `eighth` instead of the PoC `eigth`; drop DAW-only types (lanes, tracks, instruments, humanization).
- Add `$APP/src/app/audio/time/constants.ts` ported from the PoC: frame sizes (`beat` 1, `eighth` 0.5, `sixteenth` 0.25, `frame` 0.125 quarter units) and `FRAME_SIZE_MINIMUM`.
- Add `$APP/src/app/audio/time/utils.ts` porting `nextMeasure`, `nextBeat`, `nextFrame`, `addBeats`, `addInterval`, and `nextDivision`, with the PoC `roundFrame`/tolerance behaviour and without `console` logging.
- Port `getBeatsFromSignature` (`num / (div / 4)`) into the Signature service folder or the time utilities, keeping the PoC location (`Signature/getBeatsFromSignature.ts`) under `$APP/src/app/audio/services/Signature/`.
- Port `toToneTime`/`fromToneTime` into the time utilities taking a Tone transport instance (obtained via `getTransport()`, never the deprecated `Transport` singleton), with the beat term scaled by `4 / div` in both directions (the PoC adds `beat` unscaled and divides only the frame term, so it is only correct for `div` 4). Verify against the installed Tone 14.9 typings how to compute the sixteenths component; fall back to arithmetic quarter-to-sixteenths conversion if no callable `Time` export exists.
- Add unit tests: `getBeatsFromSignature` for 4/4 (4), 4/8 (8), 3/8 (6), 6/8 (12), 4/2 (2); conversion round-trips `FooTime -> Tone position -> FooTime` for div 2, 4, 8, 16 including frame fractions; `nextBeat`/`nextFrame`/`addBeats` across measure boundaries in odd signatures (3/8, 5/8, 12/8).

**Dependencies:**

- None.

#### Commits:

| ID                           | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| ---------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `port-music-time-foundation` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `port-music-time-foundation`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(music-time): Port musical time types and utilities from Studio PoC.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Conversions round-trip for div 2, 4, 8, and 16; new modules have no production consumers yet.

### Iteration: Port Timeline and Song Services

**Id:** `port-timeline-services`

**Status:** `DRAFT`

**Purpose:** Produce the PoC Timeline in Metro One: Song/SongParts data services, the signature track, and measure generation including pre-roll at the 100-quarter offset.

**Description:** Port `Song`, `SongParts`, the Signature track derivation, and the Timeline service (`makeMeasures`, arrangement/pre-roll/fallback/post-roll measures, `findMeasure`, `findMeasureByToneBeat`) with explicit factory dependencies instead of the PoC `inject()` service locator, and module-private stores created per factory instance instead of module-level singletons. Preserve the `TRANSPORT_BEAT_OFFSET` of 100 quarters: Tone ticks cannot go negative, and the headroom is what allows pre-roll measures with negative indexes.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add `$APP/src/app/audio/services/SongParts/` porting the parts store and `getPart` with the `MISSING_PART` fallback, keeping PoC names (`SongPart`, `MISSING_PART_ID`).
- Add `$APP/src/app/audio/services/Song/` porting the arrangement store and `createArrangementTrack` memo (via `makeArrangementTrackEvent`), keeping PoC names (`Arrangement`, `FooSong.setData`).
- Extend the Signature service with the PoC signature-track derivation: signature events from arrangement parts (carrying the previous signature forward when a part omits one), falling back to `DEFAULT_SIGNATURE_EVENTS` (4/4) when the arrangement is empty. Keep the existing validated `setNum`/`setDiv` API and supported-value constants; the store remains the "currently sounding signature" pushed by the Transport at barlines.
- Add `$APP/src/app/audio/services/Timeline/` porting `Timeline.ts`, `makeMeasures`, `makePreRollMeasures` (4 pre-roll measures, `TIMELINE_NUM_PRE_ROLL_MEASURES`), `makeArrangementMeasures`, `makeFallbackMeasures`, `makePostRollMeasures` (end measure), `findMeasure`, and `findMeasureByToneBeat`, wired with explicit dependencies (`{ songService, signatureService }`-style factory arguments following the existing Metronome DI pattern).
- Add a timeline loop-window helper computing the loop in Tone quarters: start at the first arrangement measure's `startBeat` (100 with pre-roll headroom), end at start plus the summed `beats` of the loop measures. This replaces the PoC Transport effect's hardcoded `100:0:0`–`104:0:0` window.
- Wire a default single-part arrangement (one `SongPart` with the current default signature, `repeat` unbounded via the loop) so the Timeline produces a finite description of one loop cycle; no playback consumer yet.
- Add unit tests: single-part timeline repeats the signature with correct cumulative `startBeat`s; multi-part arrangement carries signatures forward and accumulates `startBeat` across different `div`s (for example 4/4 then 4/8 counts 4 then 8 quarters); pre-roll measures have negative indexes and `startBeat` below 100; empty arrangement falls back to the default signature; loop window for a 4/8 bar is 8 quarters.

**Dependencies:**

- Iteration: Port Music-Time Foundation `port-music-time-foundation`.

#### Commits:

| ID                       | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| ------------------------ | ---------------------------------- | -------- | ----- | ---------- |
| `port-timeline-services` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `port-timeline-services`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(timeline): Port Timeline and Song services from Studio PoC.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Timeline measures, pre-roll offset, and loop window are covered by tests for single-part and multi-part arrangements.

### Iteration: Port Transport Scheduler

**Id:** `port-transport-scheduler`

**Status:** `DRAFT`

**Purpose:** Replace the thin Transport wrapper with the PoC scheduler: signal store, quarter-note event tick, 32nd-note UI time refresh, schedule registry, and timeline-computed looping.

**Description:** Port `Transport.ts`, its store, `shouldTrigger`, and `createTransportSchedule`, converting every deprecated `Transport` singleton reference to the `getTransport()` instance (metro already migrated in `fd8e596`), setting `timeSignature = 1` so Tone's first position component reads as cumulative quarters, and computing the loop window from the Timeline instead of the PoC hardcoded `100:0:0`–`104:0:0`.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Rewrite `$APP/src/app/audio/services/Transport/` porting the PoC store (`isPlaying`, `time`, `loop` signals created per factory instance), `toggle` (Tone pause, preserving position), `rewind`, `goTo`/`jumpToTime`, `schedule`/`unschedule`, and `onSkip` listeners (plain listener set; do not add the `@solid-primitives/event-bus` dependency).
- Keep the two-repeat structure exactly: musical events fire from a `scheduleRepeat(tick, '4n')` callback that converts Tone position to `FooTime`, pushes the barline signature into the Signature store, fires due schedules, and advances each `next` with `addInterval`; a separate `scheduleRepeat(processTimeline, '32n')` only refreshes the `time` signal and barline signature for the UI. Do not move events to a `32n` tick.
- Implement the loop from the Timeline loop window: when loop is on, set Tone `loop` with computed `loopStart`/`loopEnd`; on Tone `loopStart`, reset all schedules to the loop-start `FooTime`, emit skip listeners, set the Signature store to the first loop measure, and increment a loop counter readable by the UI.
- Add `createTransportSchedule(fn, interval, shouldSchedule)` ported from the PoC: a Solid effect that schedules while playing and the predicate holds, unscheduling on cleanup — the mechanism that makes metronome/pattern/flash subscriptions live.
- Sync tempo inside the Transport: an effect writes the Tempo service `bpm()` signal to `transport.bpm.value` (the live behaviour of PoC `Tempo.setBpm`, without coupling the pure Tempo store to Tone). Stop keeps position semantics explicit: stop pauses and rewinds to the loop start so the UI reset-to-beat-1 behaviour is preserved.
- Retire the old `scheduleBeat`/`unscheduleBeat`/`setBpm` wrapper API and update the transport test doubles in `$APP/test/helpers/transport/` (`transportMock`, `scheduledBeats`, `transportBpmMock`) to the scheduler surface.
- Add unit tests: schedules fire at their `FooTime` divisions (beat, eighth) in odd signatures; `resetSchedules` on loop start re-arms every schedule; loop window jumps position back to the arrangement start; tempo signal changes reach `transport.bpm.value` without restart; signature store updates at barlines only.

**Dependencies:**

- Iteration: Port Timeline and Song Services `port-timeline-services` (Transport consumes the Timeline and Signature services).

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| -------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `port-transport-scheduler` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `port-transport-scheduler`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(transport): Port timeline scheduler and looping from Studio PoC.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- No deprecated `Transport` singleton imports remain in ported code; scheduler, loop reset, tempo sync, and barline signature tests pass against the updated doubles.

### Iteration: Rewire Metronome Consumer

**Id:** `rewire-metronome-consumer`

**Status:** `DRAFT`

**Purpose:** Make the Metronome a timeline consumer: scheduled per beat through `createTransportSchedule`, generating accent-pattern notes with div-aware subdivisions, ending the counter-wrap implementation.

**Description:** Port `getMetronomeNotes` (accent table, velocities, sample duration `` `${div}n` ``) and the PoC sampler factory (per-consumer `createSampler(map)` with `C1` measure-start and `C2` ordinary samples), and schedule the Metronome tick at `beat` intervals while on. Generalize the PoC subdivision rule (only `div` 8 adds a halfway note) to `div` 16 (quarter steps).

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Port `getMetronomeNotes` into `$APP/src/app/audio/services/Metronome/private/` keeping the accent `steps` table and velocity rules (first beat 1, accents 1, ordinary 0.5, subdivisions 0.2), reading `num()`/`div()` from the Signature service at trigger time; generalize subdivisions: `div` 8 adds the frame-0.5 note, `div` 16 adds frames 0.25/0.5/0.75.
- Port the sampler factory (`createSampler({ map })` returning `{ isReady, sampler }`) into the Sampler service and construct the Metronome's own sampler instance with the click/wood map; keep audio-time offsets computed arithmetically in quarter units × `60 / bpm` (verify the Tone 14.9 `Time` API during implementation; do not copy the PoC deep `tone/build/esm` imports).
- Rewire `createMetronomeService` to register its tick via `createTransportSchedule(tick, 'beat', isOn)`, deriving the current beat from the `FooTime` argument (no local `nextBeat` counter), and remove the interim per-beat BPM sync added to `handleBeat` (superseded by the Transport tempo sync) and the global sample-slot loading from the Metronome index.
- Keep the public Metronome API (`isPlaying`, `currentBeat`, `start`, `stop`) initially so screens compile; `currentBeat` becomes a derivation of transport time (final wiring in the next iteration). Retire `loadSample`/`playSample` slot APIs only if no other consumers remain (verify by grep before removal).
- Add unit tests: accent velocities per numerator (5, 7, 12 patterns); `div` 8 produces the halfway subdivision click, `div` 16 produces quarter subdivisions; measure-start sample only on beat 1 across loop wraps; changing `div` while playing changes subdivision density from the next beat.

**Dependencies:**

- Iteration: Port Transport Scheduler `port-transport-scheduler` (`createTransportSchedule` and the sampler factory surface).

#### Commits:

| ID                          | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| --------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `rewire-metronome-consumer` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `rewire-metronome-consumer`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metronome): Rewire Metronome as a transport-schedule consumer.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Accent patterns, div subdivisions, and loop-wrap sample selection are covered by tests; no counter-wrap state remains.

### Iteration: Wire Flash and Settings to Transport Time

**Id:** `wire-flash-settings-loop`

**Status:** `DRAFT`

**Purpose:** Point the UI at the new time source: Flash beats and bar position derive from `Transport.time`, and settings signature edits apply at the next loop.

**Description:** Port the `CurrentMeasure` selector pattern, drive `BeatSpaces`/`VisualizationScreen` from transport `FooTime` instead of service-local counters, and make Settings signature edits write the next timeline (applied when the loop wraps) while tempo stays live.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add a `CurrentMeasure` selector service (ported from the PoC) exposing the current measure, index, pre-roll state, and loop count from `Transport.time` plus the Timeline.
- Rewire `VisualizationScreen` and `BeatSpaces` inputs: `currentBeat` from `FooTime.beat + 1` within the current measure, beats-per-measure from the current measure's signature (the sounding signature), replacing the direct `signatureService.num()`/`metronomeService.currentBeat()` derivations.
- Make Settings signature edits rebuild the arrangement part signature so the Timeline memo recomputes (new measures and loop window) while the sounding signature only changes when the loop wraps: Transport applies the rebuilt timeline at `loopStart` (reset schedules, updated `loopEnd`), never mid-bar. When stopped, edits apply immediately on next start.
- Verify Start/Stop UX against pause-plus-rewind semantics (stop returns to beat 1 of the loop; start resumes from the loop start) and keep existing labels and disabled states.
- Update screen/app tests and transport doubles for `FooTime`-driven rendering, including a signature change queued while playing asserting the old beat count until the loop wraps, and a loop-wrap case asserting Flash resets to beat 1 with the new count.

**Dependencies:**

- Iteration: Rewire Metronome Consumer `rewire-metronome-consumer`.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| -------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `wire-flash-settings-loop` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `wire-flash-settings-loop`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(flash): Drive Flash from transport time and next-loop signatures.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Flash beat spaces follow transport time across loop wraps; a playing signature edit changes the beat count only at the next loop.

## Work

### Next

Refine iteration `port-music-time-foundation` to `PLANNING` with detached instructions, then delegate the foundation, timeline, and scheduler iterations in order.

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

- `$PROJECT/knowledge/design/overview.md` / `components.md` — record the ported service layer and its PoC provenance when the scheduler iteration lands (coordinate with Plan: Consolidate Application Architecture).
- `$PROJECT/knowledge/adr/` — consider a Tone-integration ADR update for `getTransport()`, the `timeSignature = 1` position trick, and the timeline loop model once proven in the app.

### Follow Ups

- **Library extraction** — after the port proves the layers in Metro One, extract `music-time`, `timeline`, and `transport-scheduler` packages from the ported code (not from the pre-port thin wrappers).
- **Count-in** — surface pre-roll measures as an optional count-in once the loop model is stable.
- **Finite routines** — a practice routine that ends (post-roll end measure) instead of looping forever.

### Feedback

- An earlier estimate framed this port as days-to-weeks of work; the requester corrected that agent execution of a mechanical port is minutes-to-hours per iteration, with regressions certain and handled by per-iteration tests and commits.
