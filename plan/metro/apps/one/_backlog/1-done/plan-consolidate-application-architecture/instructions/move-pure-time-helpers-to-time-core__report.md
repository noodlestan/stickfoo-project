# Sub-Agent REPORT (#producer)

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `move-pure-time-helpers-to-time-core`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Relocated the six pure helpers into the music-time core and repointed every production and test importer; removed the moved barrel re-exports. No formula, signature, export name, or behaviour changes. Moved files are byte-identical except the musical-time types import (`../types`) and, where ESLint `import/order` required it, import ordering only (see Verification note).

#### Files changed

| File                                                                        | Change                                                                                                                                                                                                                    |
| --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/app/audio/time/findMeasure.ts`                                    | Moved from `services/Timeline/` via `git mv`; types import `../../types` → `../types`.                                                                                                                                    |
| `$APP/src/app/audio/time/findFirstMeasure.ts`                               | Moved from `services/Timeline/` via `git mv`; types import → `../types` (sibling `./findMeasure` unchanged).                                                                                                              |
| `$APP/src/app/audio/time/findMeasureByToneBeat.ts`                          | Moved from `services/Timeline/` via `git mv`; types import → `../types`.                                                                                                                                                  |
| `$APP/src/app/audio/time/TimeLineError.ts`                                  | Moved from `services/Timeline/` via `git mv` (filename spelling kept); types import → `../types`.                                                                                                                         |
| `$APP/src/app/audio/time/getLoopWindow.ts`                                  | Moved from `services/Timeline/private/` via `git mv` (exported `LoopWindow` type kept in file); types import `../../../types` → `../types`.                                                                               |
| `$APP/src/app/audio/time/getBeatsFromSignature.ts`                          | Moved from `services/Signature/` via `git mv`; types import → `../types`.                                                                                                                                                 |
| `$APP/src/app/audio/time/getBeatsFromSignature.test.ts`                     | Moved from `services/Signature/` via `git mv`; sibling import unchanged, no test-body changes.                                                                                                                            |
| `$APP/src/app/audio/time/utils.ts`                                          | Four `../services/Timeline/...` imports → `./TimeLineError`, `./findFirstMeasure`, `./findMeasure`, `./findMeasureByToneBeat` siblings; import order adjusted to satisfy ESLint `import/order`.                           |
| `$APP/src/app/audio/time/utils.test.ts`                                     | `TimelineError` import → `./TimeLineError`; import grouping adjusted for `import/order`.                                                                                                                                  |
| `$APP/src/app/audio/services/Transport/createTransportService.ts`           | `../Timeline` barrel import → leaf imports from `../../time/findFirstMeasure`, `../../time/findMeasure`, `../../time/getLoopWindow`. Type-only `TimelineService` dependency in `types.ts` untouched.                      |
| `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts` | `findMeasure` import `../Timeline` → `../../time/findMeasure`.                                                                                                                                                            |
| `$APP/src/app/audio/services/Timeline/private/makeMeasures.ts`              | `getBeatsFromSignature` import → `../../../time/getBeatsFromSignature`.                                                                                                                                                   |
| `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts`       | `getBeatsFromSignature` import → `../../../time/getBeatsFromSignature`; sanctioned leaf-constant imports untouched.                                                                                                       |
| `$APP/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts`     | `getBeatsFromSignature` import → `../../../time/getBeatsFromSignature`; `DEFAULT_SIGNATURE` leaf-constant import untouched.                                                                                               |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`           | `createTransportSchedule` import `../Transport` → `../Transport/createTransportSchedule` leaf.                                                                                                                            |
| `$APP/src/app/audio/services/Timeline/index.ts`                             | Removed re-exports of `findFirstMeasure`, `findMeasure`, `findMeasureByToneBeat`, `getLoopWindow`/`LoopWindow`, `TimelineError`; kept `createTimelineService`, constants, service types, and `timelineService` singleton. |
| `$APP/src/app/audio/services/Signature/index.ts`                            | Removed `getBeatsFromSignature` re-export; kept constants, types, and `signatureService` singleton.                                                                                                                       |
| `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts`        | `getLoopWindow` now imported from `../../time/getLoopWindow`; `timelineService as seededTimelineService` still from `./index`.                                                                                            |

### Verification

Dependency gate (Step 1): confirmed iteration `unify-sounding-signature-ownership` is committed in `$METRO` (`CurrentMeasure` reads `transportService.soundingTimeline()`, `Transport` exposes `syncSoundingSignature`/`soundingTimeline`, `SettingsForm` no longer writes `signatureService` directly).

Setup and baseline (from `$METRO`, then `$APP`):

- `npm ci` — PASS (697 packages added).
- `npm run ci` (baseline, before changes) — PASS: prettier check, eslint, `tsc --noEmit`, vite build, `vitest run --coverage` with 17 test files / 190 tests passed.

Formatting: ran the instruction's Prettier command over all created/modified files — all unchanged after edits.

Focused tests (from `$APP`), run before and after the import-order fix:

```bash
npm run test -- src/app/audio/time/utils.test.ts src/app/audio/time/getBeatsFromSignature.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts
```

- Result: PASS — 5 test files passed (5), 78 tests passed (78), unchanged expectations.

Full verification (from `$APP`):

```bash
npm run ci
```

- First run after the moves: FAIL on ESLint `import/order` only (11 errors, all in files whose import paths changed; no logic, lint-rule, type, or test failures). Fixed with `npx eslint --fix` on the eight flagged files (import reordering/grouping only), then re-ran Prettier on those files.
- Second run: PASS — prettier check, eslint, `tsc --noEmit`, vite build, full suite 17 test files / 190 tests passed (identical count to baseline). The pre-commit hook re-ran the same `ci` during commit and also passed.

Production greps (from `$APP`):

- `grep -rn "from '.*services/" src/app/audio/time/ --include="*.ts"` — no matches.
- `grep -rn "getBeatsFromSignature" src/app --include="*.ts" --include="*.tsx" | grep -v ".test."` — only the definition in `audio/time/getBeatsFromSignature.ts` and call sites importing from `audio/time` (`makeMeasures`, `makePreRollMeasures`, `makeArrangementTrackEvent`); no production import from `Signature`.
- `grep -n "from '../Timeline'" src/app/audio/services/Transport/createTransportService.ts` — no match.
- `grep -n "from '../Transport'" src/app/audio/services/Metronome/createMetronomeService.ts` — no match.
- Straggler sweep `grep -rn "findMeasure|findFirstMeasure|findMeasureByToneBeat|TimelineError|getLoopWindow|getBeatsFromSignature" src/app --include="*.ts" --include="*.tsx"` — only moved definitions, repointed importers/tests listed above, and call sites.
- Directory listings confirm `services/Timeline/` no longer contains the moved helpers or `private/getLoopWindow.ts`, and `services/Signature/` no longer contains `getBeatsFromSignature.ts` or its test; `services/Timeline/` retains only the memo service, its private builders, constants, and types.
- `git status` / `git diff --name-only` / `git diff --cached --name-status` before staging confirmed only this iteration's files changed in `$METRO` (7 `git mv` renames plus import/barrel/test edits).

### Commit

- Repository / branch: `$METRO` / `main`
- Policy: `NOPUSH` (commit created, not pushed)
- Hash: `060c15389fe7723fd489589d670d72f0ba2dc56e`
- Message:

```text
refactor(metro-one): Move pure time helpers into the music-time core.

- Move `findMeasure*` helpers, `TimelineError`, and `getLoopWindow` to `audio/time`.
- Move `getBeatsFromSignature` to `audio/time`; remove moved barrel re-exports.
- Point Transport and Metronome factories at leaf modules, not peer barrels.
```

## Blockers (if any)

NONE
