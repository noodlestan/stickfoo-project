# Sub-Agent REPORT

**Plan:** `refactor-mvp-structure`

**Iteration Id:** `remove-dead-api-surface`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Removed the proven-dead Transport and Timeline API surface in the two blueprint commits, in order, with no playback-behaviour change (`jumpToTime`, the `loop` signal, quarter-window firing in `tick()`, loop-window, tempo and signature sync untouched; `CurrentMeasure` untouched).

#### Files changed

| File                                                              | Change                                                                                                                                                                                                              |
| ----------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/app/audio/services/Transport/private/shouldTrigger.ts`       | Deleted file (and its now-empty `private/` directory)                                                                                                                                                               |
| `src/app/audio/services/Transport/index.ts`                       | Removed `shouldTrigger` barrel export                                                                                                                                                                               |
| `src/app/audio/services/Transport/types.ts`                       | Removed `isLooping`, `goTo`, `onSkip` from `TransportService`                                                                                                                                                       |
| `src/app/audio/services/Transport/createTransportService.ts`      | Removed `goTo`, `onSkip`, `skipListeners` set + loop-start notification, and the three service-object entries                                                                                                       |
| `src/app/audio/services/Transport/createTransportService.test.ts` | Dropped `onSkip`/`skippedTimes` registrations and assertions from the two loop-start cases; dropped "and emits skip listeners" from first case title; loop-count, signature and schedule-reset assertions unchanged |
| `src/app/audio/services/Timeline/constants.ts`                    | Removed `TIMELINE_NUM_TRAILING_MEASURES = 10`; kept `TIMELINE_NUM_PRE_ROLL_MEASURES = 4`                                                                                                                            |
| `src/app/audio/services/Timeline/index.ts`                        | Barrel now exports only `TIMELINE_NUM_PRE_ROLL_MEASURES`                                                                                                                                                            |

### Verification

- Setup: `npm ci` from `$METRO` root; baseline `npm run ci` in `$APP` passed before edits (17 test files, 191 tests).
- Inventory before edits matched the instructions exactly: `shouldTrigger` only in its definition + barrel; `goTo`/`isLooping`/`onSkip` only in `types.ts`, `createTransportService.ts` and the two test registrations (no production `.goTo(`/`.isLooping(`/`.onSkip(` consumer); `TIMELINE_NUM_TRAILING_MEASURES` only in `constants.ts` + barrel; `skipListeners` only in `createTransportService.ts`.
- Step 5 (first-commit green state): Prettier `--write` over the four Transport files (unchanged); focused tests `npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts` — **2 files, 31 tests passed**; full `npm run ci` in `$APP` — **17 files, 191 tests passed** (prettier check, eslint, `tsc --noEmit`, vite build, coverage). Greps from `$APP`: `shouldTrigger` NONE, `goTo|isLooping|onSkip` NONE, `skipListeners` NONE, `TIMELINE_NUM_TRAILING_MEASURES` still only in `Timeline/constants.ts` + `Timeline/index.ts`.
- Step 7 (second-commit green state): Prettier `--write` over the two Timeline files (unchanged); focused tests — **2 files, 31 tests passed**; full `npm run ci` in `$APP` — **17 files, 191 tests passed**. Greps from `$APP`: `TIMELINE_NUM_TRAILING_MEASURES` NONE; `TIMELINE_NUM_PRE_ROLL_MEASURES` present in `Timeline/constants.ts`, `Timeline/index.ts` and `Timeline/private/makePreRollMeasures.ts`; `shouldTrigger|goTo|isLooping|onSkip` NONE.
- Scope check: `git diff --stat HEAD~2..HEAD` — exactly the 7 files above (50 deletions, 2 insertions); nothing outside `$APP` changed in `$METRO`.

### Commits (both `NOPUSH`, not pushed; branch `main` is `ahead 2` of `origin/main`)

1. `f5c2ced52a2c462c94d2d72ec3108408554dfc10` — `remove-dead-transport-api`:

   ```text
   refactor(transport): Remove dead Transport API surface.

   - Remove `shouldTrigger` file and barrel export.
   - Remove `goTo`, `isLooping`, and test-only `onSkip`.
   - Drop `skipListeners` plumbing from loop-start handling.
   ```

2. `01aca1295c07111d1add3678c2e32c38a15474f6` — `remove-unused-timeline-constant`:

   ```text
   refactor(timeline): Remove unused `TIMELINE_NUM_TRAILING_MEASURES`.

   - Keep `TIMELINE_NUM_PRE_ROLL_MEASURES`; post-roll stays one end measure.
   ```

Pre-commit lefthook (`build:clean`, peer check, full `ci`) passed on both commits without `--no-verify`.

## Blockers (if any)

NONE
