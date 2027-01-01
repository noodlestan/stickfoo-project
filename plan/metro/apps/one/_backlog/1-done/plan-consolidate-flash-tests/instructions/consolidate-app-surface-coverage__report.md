# Sub-Agent REPORT (#producer)

**Plan:** `consolidate-flash-tests`

**Iteration Id:** `consolidate-app-surface-coverage`

**Outcome:** `COMPLETED`

## Evidence

### Changes

| Goal                                                                                                    | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Heading, Start control, Visualization landmark, and default beat-space count fail independently         | `$APP/src/app.test.tsx` splits the combined mount case into four separate cases, each with its own render, stub installation, and cleanup via an extracted `renderApp` helper (per-case container element appended to `document.body`, removed on cleanup; browser stubs installed and restored per case; `vi.mock('tone', ...)` wiring preserved): heading (count `1` asserted separately from text `Metro One`), Start control (one `Start metronome` button by accessible name), Visualization landmark, and default beat-space count (`4`).                                                                                                                                                                                                                                                                                                                                     |
| Route location asserted separately from landmark label; semantic role/accessible-name queries preferred | The landmark case asserts `window.location.pathname` is `/` as its own assertion, separate from the landmark count (`1`) and its `aria-label` (`Visualization`). Queries are scoped to the per-case container and use semantic helpers: buttons by accessible name (`aria-label` falling back to trimmed text content), headings by the `h1`–`h6` heading elements, landmarks by accessible name over the `main` elements, and beat spaces within the `section[aria-label="Beat spaces"]` region. Raw selectors remain only where no role/accessible-name hook exists (e.g. `dialog[aria-labelledby]`, `label` enumeration, beat-space `li` items). `document.body`-wide queries are removed from the mount cases.                                                                                                                                                                  |
| Settings open/close and About navigation remain covered as separate flows                               | The Settings case is kept as its own flow with the same assertions, re-scoped to its container and the accessible-name helpers: `Visualization` landmark with Beat spaces and Controls sections, button order `Start metronome`/`Stop metronome`/`About`/`Settings`, trigger `aria-haspopup="dialog"`/`aria-expanded` transitions, dialog title and `aria-labelledby` linkage, `Tempo (BPM)`/`Beats per measure`/`Beat unit` labels, focus return to the trigger, and landmark preservation after close. The About case keeps the `/` → `/about` → `/` flow as its own case with pathname asserted separately from each landmark label, heading count asserted separately from heading text (`About Metro One`, then `Metro One` on return), the About description text, and the `Back to Visualization` return control. No production source, dependency, or lockfile was changed. |

#### Files changed

- `$APP/src/app.test.tsx` — extracted `renderApp` (per-case container, stub install/restore, cleanup), `findButtonsByAccessibleName`, `findHeadings`, `findLandmarksByAccessibleName`, `findBeatSpaces`, and `flushAsync` helpers; split the combined mount case into heading, Start control, Visualization landmark (with separate `/` location assertion), and default beat-space count cases; re-scoped and re-queried the Settings open/close and About navigation cases. Tests only.

### Verification

- Gates confirmed before starting: plan `implement-metronome-settings-overlay` is `DONE`; `$APP/src/app.test.tsx` exists and its suite was green.
- Baseline before changes: from `$APP`, `npm run test -- src/app.test.tsx` — 1 file, 3 tests passed.
- Focused verification: from `$APP`, `npm run test -- src/app.test.tsx` — 1 file, 6 tests passed (four mount cases plus the Settings and About flows).
- Formatting: from `$APP`, `npm run lint:fix` — fixed formatting in `src/app.test.tsx` only; no other file changed.
- Full package check: from `$APP`, `npm run ci` (lint, type-check, unit tests, build) — passed; 17 test files, 184 tests passed. No audible or browser-visual verification is claimed from these headless tests.
- Commit `880bf5fdc8f12823a8aae1f7b8e17898c6cfeb3d` (`test(one): Consolidate application surface coverage.`) created in `$METRO` on `main` with exactly the one test file above (140 insertions, 70 deletions); pre-commit hooks (0-clean, 1-peer, 2-ci) passed. Not pushed per `NOPUSH` (`main` ahead of `origin/main` by 4, including the three earlier `NOPUSH` commits of this plan).

## Blockers (if any)

None.
