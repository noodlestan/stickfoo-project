# Sub-Agent REPORT (#producer)

**Plan:** `consolidate-mvp-test-coverage`

**Iteration Id:** `extract-shared-test-helpers`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                           | Evidence                                                                                                                                                                                                                                                   |
| -------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Replace duplicated transport-driving setup with shared helpers | Added `resetTransportMock`, `getRepeatCallback`/`getLoopStartHandler`/`tickAt`/`refreshAt`, timeline fixtures, and recording-sampler factory under `$APP/src/test/helpers/`; Transport and Metronome suites migrated with first-match selection preserved. |
| Replace duplicated DOM/render setup with shared helpers        | Added `flushAsync`, `findLabelledControl`, `findButtonByAccessibleName`/`findButtonsByAccessibleName`, `setInputValue`/`setSelectValue`, and `renderApplication` under `$APP/src/test/helpers/browser/`; app, screen, and Settings suites migrated.        |
| Preserve screen-suite semantics                                | Screen `beforeEach` calls `resetTransportMock({ clearScheduledRepeats: false })` with no BPM reset; every screen `tickAt`/`refreshAt` call passes `'last'`.                                                                                                |
| Remove only the proven subset case and the unused export       | Deleted SettingsForm `renders the current signature` (191 → 190 runtime tests) and the unused `getDrawMock` export. No other test title or assertion changed; no production file changed.                                                                  |

#### Files changed

| File                                                                   | Change                                                                                                                             |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/test/helpers/transport/resetTransportMock.ts`                | Created — shared transport reset with optional clearing and BPM reset.                                                             |
| `$APP/src/test/helpers/transport/getRepeatCallback.ts`                 | Created — first/last repeat lookup, loop-start handler, `tickAt`, and `refreshAt` drivers.                                         |
| `$APP/src/test/helpers/transport/transportMock.ts`                     | Modified — removed unused `getDrawMock` export; all other exports unchanged.                                                       |
| `$APP/src/test/helpers/timeline/makeTimelineFixture.ts`                | Created — shared `makeMeasureFixture`, `makeTimelineFixture`, and `makeDefaultTimelineFixture`.                                    |
| `$APP/src/test/helpers/sampler/createRecordingSamplerDoubleClass.ts`   | Created — factory returning a registering `ToneSamplerDouble` subclass.                                                            |
| `$APP/src/test/helpers/browser/flushAsync.ts`                          | Created — shared double-timeout flush.                                                                                             |
| `$APP/src/test/helpers/browser/findLabelledControl.ts`                 | Created — root/document-scoped labelled-control lookup.                                                                            |
| `$APP/src/test/helpers/browser/findButtonByAccessibleName.ts`          | Created — singular throwing and plural button-by-accessible-name lookups.                                                          |
| `$APP/src/test/helpers/browser/setInputValue.ts`                       | Created — shared input and select setters.                                                                                         |
| `$APP/src/test/helpers/browser/renderApplication.tsx`                  | Created — shared render harness with installs, `/` replaceState, optional flush, and dispose.                                      |
| `$APP/src/app.test.tsx`                                                | Migrated — deleted local `renderApp`, plural button lookup, and flush; cases use `renderApplication({ flush: false })`.            |
| `$APP/src/app/screens/VisualizationScreen.test.tsx`                    | Migrated — in-factory recording class via shared factory, non-clearing/non-BPM reset, `'last'` drivers, shared render/DOM helpers. |
| `$APP/src/app/settings/SettingsForm.test.tsx`                          | Migrated — shared labelled-control/input/select helpers; deleted subset case `renders the current signature`.                      |
| `$APP/src/app/audio/services/Transport/createTransportService.test.ts` | Migrated — deleted local fixtures/repeat/loop-start drivers; `beforeEach` uses `resetTransportMock({ resetBpm: true })`.           |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` | Migrated — shared recording class, timeline fixture, tick/loop-start drivers, reset, and `32n` lookup via `getRepeatCallback`.     |
| `$APP/src/app/audio/services/Sampler/createSamplerService.test.ts`     | Migrated — subclass now extends shared recording base class; `toDestination` counting override unchanged.                          |

Notes on lint-driven adjustments required for a green `$APP` `npm run ci`: ESLint `import/order`/`sort-imports`
auto-fixes were applied (import/member ordering in the new and migrated files), and the screen suite's
`vi.mock('tone')` factory no longer destructures/imports the now-unused `ToneSamplerDouble` module
(it previously fed only the deleted in-factory class); the factory still returns the shared recording
class registered into the hoisted `samplerRegistry`.

### Verification

| Command or check                                                                                                                                                                                                                                                                                                                                      | Result                                                                                                                                                                                               |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Baseline (before edits): `npm ci` from `$METRO`, then `npm run ci` from `$APP`                                                                                                                                                                                                                                                                        | PASS — `Test Files 17 passed (17)`, `Tests 191 passed (191)` (Prettier, ESLint, `tsc --noEmit`, build, coverage run).                                                                                |
| Inventory greps (before edits): `grep -rn "getDrawMock" src`; local helper definitions; `grep -rn "renders the current signature" src/app/settings/SettingsForm.test.tsx`                                                                                                                                                                             | Matched the instruction inventory — one `getDrawMock` definition with zero consumers; local copies as listed; subset case at `:141-148` only.                                                        |
| Focused (after edits): `npm run test -- src/app.test.tsx src/app/screens/VisualizationScreen.test.tsx src/app/settings/SettingsForm.test.tsx src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/audio/services/Sampler/createSamplerService.test.ts` from `$APP` | PASS — `Test Files 6 passed (6)`, `Tests 67 passed (67)` (SettingsForm now 13 cases).                                                                                                                |
| Final: `npm run ci` from `$APP`                                                                                                                                                                                                                                                                                                                       | PASS — Prettier check, ESLint, `tsc --noEmit`, build, and `test:ci` coverage run all green.                                                                                                          |
| Count check: `npm run test` from `$APP`                                                                                                                                                                                                                                                                                                               | PASS — `Test Files 17 passed (17)`, `Tests 190 passed (190)` (191 before, 190 after).                                                                                                                |
| Grep `grep -rn "getDrawMock" src` from `$APP` (after)                                                                                                                                                                                                                                                                                                 | No matches.                                                                                                                                                                                          |
| Grep for local `function makeMeasureFixture\|tickAt\|flushAsync\|getRepeatCallback\|getLoopStartHandler\|renderApp\|renderVisualizationApp\|findLabelledControl\|findControl\|setValue` in the six migrated suites                                                                                                                                    | No matches. `class RecordingSamplerDouble` has no match in the Metronome/screen suites; the Sampler suite's `class RecordingSamplerDouble extends BaseRecordingSamplerDouble` intentionally remains. |
| Grep `resetTransportMock(\|getRepeatCallback(\|tickAt(\|refreshAt(` in `VisualizationScreen.test.tsx`                                                                                                                                                                                                                                                 | `beforeEach` passes `clearScheduledRepeats: false` and no `resetBpm`; every screen `tickAt`/`refreshAt` passes `'last'`.                                                                             |
| Grep `makeMeasureFixture` in `src/app/audio/time/utils.test.ts`                                                                                                                                                                                                                                                                                       | Still matches (definition at `:16`) — file unchanged.                                                                                                                                                |
| `git status --porcelain` and `git diff --name-only` from `$METRO` (before commit)                                                                                                                                                                                                                                                                     | Exactly the 16 files in the table above (9 created helpers, `transportMock.ts`, 6 migrated suites); nothing outside test files and `$APP/src/test/helpers/`.                                         |
| Pre-commit hook on commit (lefthook `0-clean`, `1-peer`, `2-ci` from `$METRO`)                                                                                                                                                                                                                                                                        | PASS — root `npm run ci` green, `17 passed`, `190 passed`.                                                                                                                                           |

### Commit and scope

- Repository / branch: `$METRO` (`checkouts/stickfoo-metro`) / `main`.
- Commit: `2115b9a3cc41c2bdbbe085c9c95f2a84f6444191`
- Policy: `NOPUSH` — exactly one local commit created; nothing was pushed (`main...origin/main [ahead 1]`).
- Message:

  ```text
  refactor(metro-one): Extract shared transport and DOM test helpers.

  - Add reset, repeat, loop-start, and timeline-fixture helpers under `src/test/helpers`.
  - Share flush, render, labelled-control, button, and input/set-value helpers across screen suites.
  - Remove subset `renders the current signature` case and unused `getDrawMock` export.
  ```

## Blockers (if any)

NONE
