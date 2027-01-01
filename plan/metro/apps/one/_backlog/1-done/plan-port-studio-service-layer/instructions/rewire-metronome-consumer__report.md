# Sub-Agent REPORT (#producer)

**Plan:** `port-studio-service-layer`

**Iteration Id:** `rewire-metronome-consumer`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Rewired the Metronome as a timeline consumer: added `getMetronomeNotes` with the PoC accent table and velocities, Metro frame subdivisions (div 8 frame 0.5; div 16 frames 0.25/0.5/0.75) and arithmetic offsets `frame * (4 / div) * (60 / bpm)` with no Tone import; replaced the slot sampler with the PoC `createSampler({ map })` factory and retired the slot API and its constants; gave the Metronome its own `C1`/`C2` sampler (`/audio/metronome/click.wav`, `/audio/metronome/wood.mp3`), registered its tick once via `createTransportSchedule(transportService, tick, 'beat', () => isOn())` reading signature/tempo at trigger time, exposed `isReady`, derived `currentBeat` from transport time, and deleted all counter-wrap state (`nextBeat`/`scheduledBeatId`). The accent table keeps indexes 3–16 verbatim; indexes 0–2 are written as explicit `undefined` entries because Metro ESLint `no-sparse-arrays` rejects the PoC holes, with identical `steps[num]?.accents || []` lookup semantics.

#### Files changed

| Path                                                                      | Change                                                                                                                                                                                                   |
| ------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts`      | Created: `MetronomeNote` type and `getMetronomeNotes(num, div, time, bpm)` returning only the current beat's notes with accent velocities and arithmetic offsets.                                        |
| `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts` | Created: accents for 5/7/12, first-beat `C1`, ordinary `C2` 0.5, div 8/16/4/2 subdivisions, inverse-bpm offsets, beat-0 subdivision rule.                                                                |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`         | Rewired: own `C1`/`C2` sampler, `isOn`/`isPlaying` signals, generation guard, `createTransportSchedule` registration, transport-derived `currentBeat`, `isReady`; removed manual schedule/counter state. |
| `$APP/src/app/audio/services/Metronome/types.ts`                          | Added `isReady` to `MetronomeService`; dependencies keep all five services.                                                                                                                              |
| `$APP/src/app/audio/services/Metronome/index.ts`                          | Deleted global `loadSample` lines and slot imports; constructs with the exported `transportService` singleton.                                                                                           |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`    | Rewrote playback cases on a real transport with a 4/4 fixture: start/BPM, accent velocities and `C1`/`C2` at `${div}n`, loop wrap, div-change subdivisions, stop unschedule, startup generation guard.   |
| `$APP/src/app/audio/services/Sampler/types.ts`                            | Replaced `SampleSlot`/`SampleSource` and the slot API with `SamplesMap`, `SamplerOptions`, `SamplerInstance`, and `createSampler` service type.                                                          |
| `$APP/src/app/audio/services/Sampler/createSamplerService.ts`             | Rewrote around injected `Sampler`: per-instance `isReady` signal, `new SamplerImpl(map, { onload }).toDestination()`; removed all slot state.                                                            |
| `$APP/src/app/audio/services/Sampler/index.ts`                            | Exports factory, new types, and `samplerService` singleton only.                                                                                                                                         |
| `$APP/src/app/audio/services/Sampler/constants.ts`                        | Deleted: all slot/note/duration constants retired.                                                                                                                                                       |
| `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`        | Rewrote around `createSampler`: map/onload/`toDestination` construction, readiness flip, per-instance and per-service isolation.                                                                         |
| `$APP/src/app/screens/VisualizationScreen.test.tsx`                       | Single sampler found by map value with one `onload`; expected `C1`/`C2` calls at `4n` with velocities 1/0.5 recorded.                                                                                    |
| `$APP/src/test/helpers/sampler/ToneSamplerDouble.ts`                      | Records the fourth `triggerAttackRelease` argument (`velocity`) on every call.                                                                                                                           |

### Verification

- Dependency gate: confirmed `Transport/index.ts` exports `transportService`, `createTransportService`, `createTransportSchedule`, and constants; `createTransportSchedule.ts`, `private/shouldTrigger.ts`, and `src/test/helpers/transport/scheduledRepeats.ts` exist; `Metronome/index.ts` used the exported `transportService` singleton; `port-transport-scheduler` commit `f42ede0` is in `$METRO` history on branch `main`.
- Setup, from `$METRO`: `npm ci` — PASS (697 packages installed).
- Baseline, from `$APP` before changes: `npm run ci` — PASS (15 test files, 142 tests passed).
- Slot-API escape hatch: did NOT fire. Pre-change grep found only the Sampler service itself and the Metronome factory/`index.ts` as production consumers; post-change grep from `$METRO` (`grep -rn "loadSample\|isSampleReady\|playSample\|ORDINARY_SAMPLE_SLOT\|MEASURE_START_SAMPLE_SLOT\|SAMPLE_NOTE\|SAMPLE_DURATION\|SampleSlot\|SampleSource" apps/one/src`) returned no matches (exit 1).
- Sampler assets, from `$METRO`: `ls apps/one/public/audio/metronome` — `click.wav` and `wood.mp3` exist; `createSampler` grep confirms the Metronome maps `C1` to click and `C2` to wood.
- Formatting, from `$APP`: `npx prettier --write` on every created/modified file — PASS (all files unchanged after write in the final run).
- Focused tests, from `$APP`: `npm run test -- src/app/audio/services/Metronome/private/getMetronomeNotes.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts src/app/screens/VisualizationScreen.test.tsx` — PASS (4 test files, 28 tests passed).
- Full verification, from `$APP`: `npm run ci` — PASS (`prettier . -c && eslint . && tsc --noEmit`, `vite build`, `vitest run --coverage`; 16 test files, 149 tests passed).
- Scope check, from `$METRO`: `git status` / `git diff --name-only` before committing showed only the 13 in-scope files listed above; no changes under Transport, Timeline, Song, SongParts, Signature, Tempo, Tone, `audio/time/`, `audio/types.ts`, flash, or settings.
- Commit pre-commit hook, from `$METRO`: `peer:check` passed with no findings and root + app CI passed during `git commit` (16 test files, 149 tests passed in the hook run).

### Commit

- Repository: `$METRO` (`stickfoo-metro`), branch `main`, policy `NOPUSH` (committed locally, not pushed; no `git push` run).
- Hash: `0c277c212c778bec33193f26ccde4da4036c1c2b`
- Message:

  ```text
  build(metronome): Rewire Metronome as a transport-schedule consumer.

  - Add accent patterns and div-aware subdivisions incl. div 16.
  - Give Metronome its own C1/C2 sampler; retire slot sampler API.
  ```

## Blockers

NONE
