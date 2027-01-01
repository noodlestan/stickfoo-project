# Sub-Agent REPORT (#producer)

**Plan:** `port-studio-service-layer`

**Iteration Id:** `port-timeline-services`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Ported the PoC Timeline data layer into Metro One with explicit factory dependencies and per-instance stores, wired no playback consumer: SongParts with `MISSING_PART` fallback, Song with arrangement-track carry-forward, `repeat × measures`, stored `loop`, `updatePartSignature`, and the seeded default one-part groove song; Signature track derivation skipping signature-less parts with default-event fallback; Transport constants at the 100-quarter offset; Timeline composition of pre-roll, arrangement, fallback, and post-roll measures in PoC order with `offset: 4`; and the computed `getLoopWindow` helper.

#### Files changed

| Path                                                                      | Change                                                                                                                                         |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/app/audio/services/SongParts/constants.ts`                      | Added missing/pre-roll part constants and metro-only `DEFAULT_PART_ID = 'metro'`.                                                              |
| `$APP/src/app/audio/services/SongParts/types.ts`                          | Added `SongPartsService` type.                                                                                                                 |
| `$APP/src/app/audio/services/SongParts/createSongPartsService.ts`         | Added per-instance parts signal factory with `MISSING_PART` fallback in `getPart`.                                                             |
| `$APP/src/app/audio/services/SongParts/index.ts`                          | Exported factory, constants, and types; added `songPartsService` singleton.                                                                    |
| `$APP/src/app/audio/services/SongParts/createSongPartsService.test.ts`    | Added getPart hit/fallback and per-instance isolation tests.                                                                                   |
| `$APP/src/app/audio/services/Song/types.ts`                               | Added `SongServiceDependencies` and `SongService` including `loop` accessor and `updatePartSignature`.                                         |
| `$APP/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts`   | Ported PoC arrangement event logic verbatim with concrete Signature imports to avoid cycles.                                                   |
| `$APP/src/app/audio/services/Song/createSongService.ts`                   | Added factory with title/arrangement/loop signals, `setData`, arrangement memo, and `updatePartSignature` via `setParts`.                      |
| `$APP/src/app/audio/services/Song/index.ts`                               | Exported factory, types, and `DEFAULT_SONG`; added seeded `songService` singleton.                                                             |
| `$APP/src/app/audio/services/Song/createSongService.test.ts`              | Added accumulation/carry-forward, `updatePartSignature` rebuild, unknown-part no-op, and seeded-default tests.                                 |
| `$APP/src/app/audio/services/Signature/types.ts`                          | Added optional `SignatureServiceDependencies` and `createSignatureTrack` to `SignatureService`.                                                |
| `$APP/src/app/audio/services/Signature/constants.ts`                      | Added `DEFAULT_SIGNATURE` and shape-fixed `DEFAULT_SIGNATURE_EVENTS` (literal measure 0).                                                      |
| `$APP/src/app/audio/services/Signature/createSignatureService.ts`         | Kept validated num/div behaviour; added signature-track memo skipping signature-less parts with default fallback.                              |
| `$APP/src/app/audio/services/Signature/index.ts`                          | Exported new constants/types; constructed `signatureService` with the `songService` singleton.                                                 |
| `$APP/src/app/audio/services/Signature/createSignatureService.test.ts`    | Extended with no-dependency fallback, empty-arrangement fallback, and signature-less-skipped track tests; existing validation tests unchanged. |
| `$APP/src/app/audio/services/Transport/constants.ts`                      | Added `TRANSPORT_BEAT_OFFSET = 100`, `TRANSPORT_START`, and `TRANSPORT_MAX_TONE_TIME`.                                                         |
| `$APP/src/app/audio/services/Timeline/constants.ts`                       | Added `TIMELINE_NUM_TRAILING_MEASURES = 10` and `TIMELINE_NUM_PRE_ROLL_MEASURES = 4`.                                                          |
| `$APP/src/app/audio/services/Timeline/types.ts`                           | Added `TimelineServiceDependencies` and `TimelineService` types.                                                                               |
| `$APP/src/app/audio/services/Timeline/private/makeMeasures.ts`            | Ported PoC measure generation with beat, partIndex, arrangementIndex, repeat, and end fields.                                                  |
| `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts`     | Ported PoC pre-roll generation at the 100-quarter offset with negative indexes.                                                                |
| `$APP/src/app/audio/services/Timeline/private/makeArrangementMeasures.ts` | Ported PoC arrangement generation with signature carry-forward and cumulative start beats.                                                     |
| `$APP/src/app/audio/services/Timeline/private/makeFallbackMeasures.ts`    | Ported PoC fallback measure for empty arrangements.                                                                                            |
| `$APP/src/app/audio/services/Timeline/private/makePostRollMeasures.ts`    | Ported PoC post-roll end measure.                                                                                                              |
| `$APP/src/app/audio/services/Timeline/private/getLoopWindow.ts`           | Added loop-window helper excluding pre-roll and post-roll measures.                                                                            |
| `$APP/src/app/audio/services/Timeline/createTimelineService.ts`           | Added factory composing pre-roll, arrangement, fallback, and post-roll in PoC order; returns `offset: 4`.                                      |
| `$APP/src/app/audio/services/Timeline/index.ts`                           | Exported factory, types, constants, `getLoopWindow`, lookup helpers, and `timelineService` singleton.                                          |
| `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts`      | Added 4/4 and 4/8 pre-roll, multi-part accumulation, empty-arrangement fallback/post-roll, and loop-window tests.                              |

### Verification

- Baseline, from `$METRO`: `npm ci` — PASS (697 packages installed).
- Baseline, from `$APP` before changes: `npm run ci` — PASS (12 test files, 118 tests passed).
- Dependency gate: confirmed `$APP/src/app/audio/types.ts`, `$APP/src/app/audio/time/constants.ts`, `$APP/src/app/audio/time/utils.ts`, `Timeline/findMeasure.ts`, `Timeline/findFirstMeasure.ts`, `Timeline/findMeasureByToneBeat.ts`, `Timeline/TimeLineError.ts`, and `Signature/getBeatsFromSignature.ts` exist; `port-music-time-foundation` commit `6a15178` is in `$METRO` history on branch `main`.
- Formatting, from `$APP`: `npx prettier --write src/app/audio/services/SongParts src/app/audio/services/Song src/app/audio/services/Signature src/app/audio/services/Timeline src/app/audio/services/Transport/constants.ts` — PASS. Import-order/sort-imports lint errors from the first full CI run were auto-fixed with `npx eslint --fix` on the same paths and re-formatted with Prettier.
- Focused tests, from `$APP`: `npm run test -- src/app/audio/services/SongParts/createSongPartsService.test.ts src/app/audio/services/Song/createSongService.test.ts src/app/audio/services/Signature/createSignatureService.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts` — PASS (4 test files, 43 tests passed).
- Full verification, from `$APP`: `npm run ci` — PASS (`prettier . -c && eslint . && tsc --noEmit`, `vite build`, `vitest run --coverage`; 15 test files, 134 tests passed).
- Scope check, from `$METRO`: `git status` / `git diff --name-only` before committing showed only the 27 in-scope files listed above; no Transport service, Metronome, Sampler, Tempo, Tone, screens, settings, flash, `audio/time`, or `audio/types.ts` files changed; no `console.*` or `inject()` in ported files; no new dependency.
- Commit pre-commit hook, from `$METRO`: `peer:check` passed with no findings and root + app CI passed during `git commit` (15 test files, 134 tests passed in the hook run).

### Commit

- Repository: `$METRO` (`stickfoo-metro`), branch `main`, policy `NOPUSH` (committed locally, not pushed; no `git push` run).
- Hash: `3ca2659f27154c01ecb41e6078a4917b2b787226`
- Message:

  ```text
  build(timeline): Port Timeline and Song services from Studio PoC.

  - Add SongParts, Song, Signature-track, and Timeline factories with explicit DI.
  - Compute loop window from measures; seed the default one-part groove song.
  ```

## Blockers

NONE
