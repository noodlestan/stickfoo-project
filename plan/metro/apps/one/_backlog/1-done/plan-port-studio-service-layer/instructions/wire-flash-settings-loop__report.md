# Sub-Agent REPORT (#producer)

**Plan:** `port-studio-service-layer`

**Iteration Id:** `wire-flash-settings-loop`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Pointed the UI at transport time: added the `CurrentMeasure` selector service (with the corrected `isPostRoll()` implemented as `currentMeasure()?.end === true`, not the PoC double-counting formula), rewired `VisualizationScreen` so `beatsPerMeasure` reads the sounding `signatureService.num()` while playing and the configured `currentMeasure().signature.num` (falling back to the sounding signature) while stopped, and `currentBeat` derives from `transportService.time()` (pre-roll → 1, clamped to the beat count), feeding both `BeatSpaces` and the `Beat X of Y` text with handlers, labels, the error alert, and disabled states unchanged. Moved Settings signature edits to the configured song part: the form displays `songPartsService`'s `DEFAULT_PART_ID` part signature (defaulting to `DEFAULT_SIG_NUM`/`DEFAULT_SIG_DIV` when absent) and its validated num/div handlers call `songService.updatePartSignature(...)`, never writing the sounding `signatureService`; tempo handlers stay live. Verified the Transport loop-window timing guard already satisfies Step 5 (loop effect tracks only `loop().on` and `loopCount()`, reads the latest timeline inside `untrack(...)`, reapplies `loopStart`/`loopEnd` only on toggle or at `loopStart`, and all schedule/`processTimeline`/`tick` paths use the sounding-timeline snapshot refreshed only at creation/`jumpToTime`/`start`-when-stopped/`loopStart`), so no Transport change was made. Verified Start/Stop semantics are preserved through the existing Metronome/Transport wiring (Stop pauses and rewinds to `TRANSPORT_START`, so Flash returns to beat 1 of the still-sounding signature with the beat spaces rendered), and `BeatSpaces.tsx` remains props-only and unchanged.

#### Files changed

| Path                                                                             | Change                                                                                                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/app/audio/services/CurrentMeasure/types.ts`                            | Created: `CurrentMeasureServiceDependencies` picking `createTimelineTrack` from Timeline and `time`/`loopCount` from Transport, and the `CurrentMeasureService` type exposing `currentMeasure`, `currentMeasureIndex`, `isPreRoll`, `preRollCount`, `loopCount`, and `isPostRoll`.                                                                                                                                      |
| `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts`      | Created: explicit-DI factory; `currentMeasure()` resolves `findMeasure` at `transportService.time().measure`, index is `-1` when undefined, `isPreRoll()` is `time().measure < 0`, `preRollCount()` is the timeline `offset`, `loopCount()` delegates to Transport, and `isPostRoll()` is `currentMeasure()?.end === true`.                                                                                             |
| `$APP/src/app/audio/services/CurrentMeasure/index.ts`                            | Created: exports the factory and types plus the `currentMeasureService` singleton built from the Timeline and Transport singletons.                                                                                                                                                                                                                                                                                     |
| `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` | Created: real Timeline factory seeded with `DEFAULT_SONG` and a signal-backed transport double; covers measure/index tracking, pre-roll detection, `preRollCount` 4, post-roll only on the end measure, `-1` index beyond the timeline, and `loopCount` delegation.                                                                                                                                                     |
| `$APP/src/app/screens/VisualizationScreen.tsx`                                   | Derives `beatsPerMeasure` (sounding signature while playing, configured current measure while stopped) and `currentBeat` (transport time, pre-roll → 1, clamped) from the new time source; feeds `BeatSpaces` and the beat text; all handlers, labels, alert, and disabled states unchanged.                                                                                                                            |
| `$APP/src/app/screens/VisualizationScreen.test.tsx`                              | Drives UI refresh via the captured `32n` repeat and audio/signature pushes via the `4n` tick; asserts transport-time beat spaces/text, that a signature edit queued while playing keeps the old count until the captured `loopStart` handler fires (then `Beat 1 of 3` with 3 spaces), and that Stop resets to beat 1 keeping the spaces rendered; `afterEach` resets both the configured part and sounding signatures. |
| `$APP/src/app/settings/SettingsForm.tsx`                                         | Displays and edits the configured `DEFAULT_PART_ID` part signature (`configuredSignature()` helper); num/div handlers keep the existing parsing and supported-value validation and write through `songService.updatePartSignature`; the sounding `signatureService` is no longer imported or written; tempo stays live.                                                                                                 |
| `$APP/src/app/settings/SettingsForm.test.tsx`                                    | `afterEach` resets both the configured signature and the sounding store; "renders the current signature" seeds the configured part (6/8); num/div validity and unsupported-input cases assert on the configured part and that the sounding signature is unchanged; tempo cases unchanged.                                                                                                                               |

### Verification

- Dependency gate: confirmed `rewire-metronome-consumer` commit `0c277c2` is in `$METRO` git history on branch `main`, and all required files/exports exist (`Metronome/private/getMetronomeNotes.ts`, `Metronome/createMetronomeService.ts` with derived `currentBeat` and `isReady`, `Sampler/createSamplerService.ts` with `createSampler`, `Transport/index.ts`, `Timeline/index.ts`, `Song/index.ts`, `SongParts/index.ts`, `Signature/index.ts`).
- Setup, from `$METRO`: `npm ci` — PASS (697 packages installed).
- Baseline, from `$APP` before changes: `npm run ci` — PASS (16 test files, 149 tests passed).
- Step 5 timing guard, inspected in `$APP/src/app/audio/services/Transport/createTransportService.ts`: loop effect tracks only `loop().on` and `loopCount()` and reads `untrack(() => timelineService.createTimelineTrack())`; `getLoopWindow` is reapplied only on toggle/`loopStart`; schedules re-arm only via `resetSchedules` at `loopStart`/`jumpToTime`; `processTimeline`, `tick`, `schedule`, and `resetSchedules` use the sounding-timeline snapshot — PASS with no Transport change required.
- Step 8 props-only boundary, from `$METRO`: `git diff -- apps/one/src/app/flash/BeatSpaces.tsx apps/one/src/app/flash/BeatSpaces.test.tsx` — PASS (empty diff; both files unchanged from `HEAD`, and the unchanged `BeatSpaces.test.tsx` suite passes in the focused run below).
- Formatting, from `$APP`: `npx prettier --write` on every created/modified file — PASS. The first full `npm run ci` run failed lint with 3 `import/order` errors (type imports in the new CurrentMeasure test and both SettingsForm files); fixed with `npx eslint --fix` on those files, re-ran Prettier (unchanged), and the full CI then passed.
- Focused tests, from `$APP`: `npm run test -- src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/flash/BeatSpaces.test.tsx` — PASS (4 test files, 28 tests passed).
- Full verification, from `$APP`: `npm run ci` — PASS (`prettier . -c && eslint . && tsc --noEmit`, `vite build`, `vitest run --coverage`; 17 test files, 156 tests passed).
- Scope check, from `$METRO`: `git status` / `git diff --name-only` before committing showed only the 8 in-scope files listed above; no Transport or `BeatSpaces` changes.
- Commit pre-commit hook, from `$METRO`: `peer:check` passed with no findings and root + app CI passed during `git commit` (17 test files, 156 tests passed in the hook run).

### Commit

- Repository: `$METRO` (`stickfoo-metro`), branch `main`, policy `NOPUSH` (committed locally, not pushed; no `git push` run).
- Hash: `257835dd6ecb0dc0f08aaf4abc48606a6005a315`
- Message:

  ```text
  build(flash): Drive Flash from transport time and next-loop signatures.

  - Derive beats from CurrentMeasure and transport time.
  - Apply signature edits at next loop; keep tempo live.
  ```

## Blockers

NONE
