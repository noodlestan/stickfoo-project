# Sub-Agent REPORT (#producer)

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `remove-false-metronome-dependencies`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Removed the false `tempoService` dependency from `Metronome` and the duplicate current-beat derivation in `VisualizationScreen`. `metronomeService.currentBeat` now carries the screen's capped derivation verbatim (beat 1 in pre-roll, otherwise `beat + 1` capped at the sounding numerator), and the screen consumes it at both render call sites. `Transport` remains the sole tempo-to-Tone writer; `Metronome` never reads tempo. No behaviour change.

#### Files changed

| File                                                                   | Change                                                                                                                                                                                                                                                                                                                                                                      |
| ---------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/src/app/audio/services/Metronome/types.ts`                       | Removed the `TempoService` import (`from '../Tempo'`) and the `tempoService` field from `MetronomeServiceDependencies`.                                                                                                                                                                                                                                                     |
| `$APP/src/app/audio/services/Metronome/index.ts`                       | Removed the `tempoService` import from `../Tempo` and the `tempoService` entry from the `createMetronomeService({...})` composition object.                                                                                                                                                                                                                                 |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`      | Capped `currentBeat` at the sounding numerator: `t.measure < 0 ? 1 : Math.min(t.beat + 1, signatureService.num())` (was uncapped `t.beat + 1`).                                                                                                                                                                                                                             |
| `$APP/src/app/screens/VisualizationScreen.tsx`                         | Deleted the local `currentBeat` derivation and the `transportService` import (`from '../audio/services/Transport'`); both render call sites (`BeatSpaces` `currentBeat` prop and `Beat X of Y` text) now use `metronomeService.currentBeat()`. `beatsPerMeasure` still derives from `signatureService.num()`.                                                               |
| `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts` | Removed the `tempoService` entry from the object passed to `createMetronomeService({...})` in `makeMetronomeService()` (local `tempoService` kept for the `Transport` deps and the `bpm` option); added the cap case: with the sounding signature `2/4` and transport position `103:0:0` driven via the `32n` UI repeat, `currentBeat()` returns `2`, not the uncapped `4`. |

`$APP/src/app/screens/VisualizationScreen.test.tsx` — no edits and no expectation changes, per instructions; run unchanged.

### Verification

Dependency gate (Step 1): confirmed iteration `move-pure-time-helpers-to-time-core` is committed in `$METRO` (`060c153`) — `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` imports `createTransportSchedule` from the leaf `../Transport/createTransportSchedule`. Verified read-only that the factory destructures only `{ toneService, signatureService, samplerService, transportService }` and never reads `tempoService`.

Setup and baseline (from `$METRO`, then `$APP`):

- `npm ci` — PASS (697 packages added).
- `npm run ci` (baseline, before changes) — PASS: prettier check, eslint, `tsc --noEmit`, vite build, `vitest run --coverage` with 17 test files / 190 tests passed.

Formatting: ran the instruction's Prettier command over all created/modified files — all unchanged after edits.

Focused tests (from `$APP`):

```bash
npm run test -- src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.test.tsx
```

- Result: PASS — 2 test files passed (2), 19 tests passed (19), including the new cap case.

Full verification (from `$APP`):

```bash
npm run ci
```

- Result: PASS — prettier check, eslint, `tsc --noEmit`, vite build, full suite 17 test files / 191 tests passed (baseline 190 + the new cap case). Coverage: 94.85% statements, 76.37% branches, 95.61% functions, 94.51% lines. The pre-commit hook re-ran the same `ci` (plus `peer:check`) during commit and also passed.

Production greps (from `$APP`):

- `grep -n "tempoService" src/app/audio/services/Metronome/types.ts src/app/audio/services/Metronome/index.ts src/app/audio/services/Metronome/createMetronomeService.ts` — no matches.
- `grep -n "transportService" src/app/screens/VisualizationScreen.tsx` — no matches.
- `grep -n "currentBeat" src/app/screens/VisualizationScreen.tsx` — only the two `metronomeService.currentBeat()` call sites (lines 51 and 59); no local `const currentBeat` derivation.
- `grep -n "Math.min" src/app/audio/services/Metronome/createMetronomeService.ts` — the capped derivation is present (line 59).
- `git status` / `git diff --name-only` (from `$METRO`) before staging confirmed only the five files listed above changed in `$METRO`.

### Commit

- Repository / branch: `$METRO` / `main`
- Policy: `NOPUSH` (commit created locally, not pushed; branch is `ahead 3` of `origin/main`, counting the two prior NOPUSH iteration commits)
- Hash: `80a7c9673b9f3e3a2e6d71680e554798c13345af`
- Message:

```text
refactor(metro-one): Remove false Metronome dependencies and duplicate beat derivation.

- Drop unused `tempoService` dependency from Metronome.
- Cap `metronomeService.currentBeat` at the sounding numerator.
- Consume it in `VisualizationScreen`; drop its Transport import.
```

Note: the first commit attempt (heredoc form from the instructions) aborted on an empty commit message in this shell harness after the pre-commit hooks passed; nothing was committed. The commit was retried with the identical message supplied via `-F` from a message file; the hooks re-ran and passed, and the single commit above was created.

## Blockers (if any)

NONE
