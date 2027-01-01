# Sub-Agent REPORT (#producer)

**Plan:** `port-studio-service-layer`

**Iteration Id:** `port-transport-scheduler`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Replaced Metro One's thin Transport wrapper with the Studio PoC scheduler: per-instance signal store, quarter-note (`4n`) musical-event tick, 32nd-note (`32n`) UI time refresh, schedule registry with `shouldTrigger`, timeline-computed looping, live tempo sync, barline signature pushes, sounding-timeline snapshot, and `loopStart` handling (schedule reset, first-measure signature, `loopCount` increment, skip listeners) — all through `getTransport()`, with `timeSignature = 1` set by the Tone service and the hardcoded PoC loop window replaced by `getLoopWindow`. Retired `scheduleBeat`/`unscheduleBeat`/`setBpm` with no shims and adapted the Metronome minimally to register via `schedule(..., 'beat')` in `start()` and unschedule in `stop()`.

#### Files changed

| Path                                                                   | Change                                                                                                                                                                                                                                                                   |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `$APP/src/app/audio/services/Transport/types.ts`                       | Rewrote with `TransportFunction`, `TransportSchedule`, `TransportServiceDependencies`, and the new `TransportService` API; deleted the old beat/BPM API.                                                                                                                 |
| `$APP/src/app/audio/services/Transport/createTransportService.ts`      | Rewrote as explicit-DI factory on `getTransport()`: per-instance state/schedules, sounding Timeline snapshot, tempo and loop effects, `4n`/`32n` repeats with cleanup, `loopStart` handler, pause-plus-rewind `stop()`, end-measure pause.                               |
| `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts`       | Added PoC `shouldTrigger` verbatim.                                                                                                                                                                                                                                      |
| `$APP/src/app/audio/services/Transport/createTransportSchedule.ts`     | Added `createTransportSchedule(transportService, fn, interval, shouldSchedule?)` effect unscheduling on cleanup.                                                                                                                                                         |
| `$APP/src/app/audio/services/Transport/index.ts`                       | Exported factory, schedule helper, constants, `shouldTrigger`, and types; added `transportService` singleton seeded from `songService.loop().on`.                                                                                                                        |
| `$APP/src/app/audio/services/Transport/createTransportService.test.ts` | Rewrote: creation repeats/rewind/handler, live and custom tempo, beat/eighth divisions, `loopStart` reset/signature/count/skip, loop windows (4/4 and 4/8) and loop-off max, stop pause/rewind, barline-only signatures, unschedule, end-measure pause, disposal.        |
| `$APP/src/app/audio/services/Tone/createToneService.ts`                | Set `getTransport().timeSignature = 1` after successful `context.resume()`.                                                                                                                                                                                              |
| `$APP/src/app/audio/services/Tone/createToneService.test.ts`           | Extended Tone mock with the transport double; asserts `timeSignature` becomes 1 and rejected resume stays unready.                                                                                                                                                       |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`      | Removed counter-wrap and per-beat BPM sync; registers `schedule(..., 'beat')` after `transportService.start()` and unschedules on `stop()`; `tempoService` no longer destructured (stays in deps type/construction).                                                     |
| `$APP/src/app/audio/services/Metronome/index.ts`                       | Uses the exported `transportService` singleton; kept both `loadSample` lines.                                                                                                                                                                                            |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` | Rewrote around stub-Timeline transport: inert creation, start/BPM, generation guard, 8/8 beat walk 1–8 with slot selection, loop wrap, stop unschedule.                                                                                                                  |
| `$APP/src/app/screens/VisualizationScreen.test.tsx`                    | Mechanical update to `scheduledRepeats` with interval-selected `4n` callback and position-set ticks; did not reset the BPM mock (singleton tempo effect applies 100 at import, so resetting to 120 left nothing to re-apply it — evidenced by `expected 120 to be 100`). |
| `$APP/src/test/helpers/transport/scheduledRepeats.ts`                  | Added `ScheduledRepeat`/`scheduledRepeats` replacing the beats double.                                                                                                                                                                                                   |
| `$APP/src/test/helpers/transport/scheduledBeats.ts`                    | Deleted with `ScheduledBeat`.                                                                                                                                                                                                                                            |
| `$APP/src/test/helpers/transport/transportMock.ts`                     | Extended into a Tone Transport double: `position`, `loop`, `loopStart`, `loopEnd`, `timeSignature`, `start`/`pause`/`stop`, `on`/`off` with `transportHandlers`, `scheduleRepeat` into `scheduledRepeats`, `clear`.                                                      |
| `$APP/src/app/audio/time/utils.ts`                                     | Widened `fromToneTime` transport parameter to `{ position: unknown }` with `String(position)` parsing (Tone `Time` includes `TimeObject`, so `string`/`string \| number` failed `tsc` against the `getTransport()` instance).                                            |

### Verification

- Dependency gate: confirmed `Song/index.ts`, `SongParts/index.ts`, `Timeline/index.ts` (exports `timelineService`, `getLoopWindow`, `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`), `Signature/index.ts` (`{ songService }`, `signatureService`, `DEFAULT_SIGNATURE`, `DEFAULT_SIGNATURE_EVENTS`), `Transport/constants.ts`, and `Timeline/private/getLoopWindow.ts` exist; `port-timeline-services` commit `3ca2659` is in `$METRO` history on branch `main`.
- Setup, from `$METRO`: `npm ci` — PASS (697 packages installed).
- Baseline, from `$APP` before changes: `npm run ci` — PASS (15 test files, 134 tests passed).
- Deprecated-import check, from `$METRO`: `grep -rn "from 'tone'" apps/one/src` — only `getTransport`, `context`/`Sampler` usages and the pre-existing `import type { Transport }` cast in the test double; no deprecated `{ Transport }` singleton import remains.
- Formatting, from `$APP`: `npx prettier --write` on every created/modified file — PASS. Import-order/dot-notation lint errors from the first full CI run were auto-fixed with `npx eslint --fix` on the affected files and re-formatted with Prettier.
- Focused tests, from `$APP`: `npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Tone/createToneService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.test.tsx` — PASS (4 test files, 28 tests passed).
- Full verification, from `$APP`: `npm run ci` — PASS (`prettier . -c && eslint . && tsc --noEmit`, `vite build`, `vitest run --coverage`; 15 test files, 142 tests passed).
- Scope check, from `$METRO`: `git status` / `git diff --name-only` before committing showed only the 16 in-scope files listed above; `Timeline/types.ts` already exported `TimelineService`, so it was not modified.
- Commit pre-commit hook, from `$METRO`: `peer:check` passed with no findings and root + app CI passed during `git commit` (15 test files, 142 tests passed in the hook run).

### Commit

- Repository: `$METRO` (`stickfoo-metro`), branch `main`, policy `NOPUSH` (committed locally, not pushed; no `git push` run).
- Hash: `f42ede0b9857d85e6f80ecaa618f04a79d6fa16c`
- Message:

  ```text
  build(transport): Port timeline scheduler and looping from Studio PoC.

  - Schedule musical events at 4n and refresh UI time at 32n.
  - Compute loop window from Timeline; sync tempo and barline signatures live.
  ```

## Blockers

NONE
