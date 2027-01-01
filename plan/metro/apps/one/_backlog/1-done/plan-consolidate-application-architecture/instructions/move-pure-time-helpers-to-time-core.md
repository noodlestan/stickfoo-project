# Instructions: `move-pure-time-helpers-to-time-core`

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `move-pure-time-helpers-to-time-core`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/move-pure-time-helpers-to-time-core__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `move-pure-time-helpers-to-time-core`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence, the commit hash and message, and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `move-pure-time-helpers-to-time-core`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Break the `time/` ↔ `Timeline`/`Signature` folder cycle (D8) by moving every pure function over musical-time data into `$APP/src/app/audio/time/`, so `time/` imports only musical-time types and its own modules.

This is iteration 2 of the 4-iteration plan **Consolidate Application Architecture**, and it depends on `unify-sounding-signature-ownership` (already committed): it touches the same `Transport` and `CurrentMeasure` files and removes the temporary `Timeline` barrel `findMeasure` import that iteration kept. Relocate `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`, `TimelineError`, `getLoopWindow` (with its `LoopWindow` type), and `getBeatsFromSignature` from the `Timeline` and `Signature` service folders into `audio/time/`, repoint all production and test importers, and remove the moved helpers from the `Timeline` and `Signature` barrel exports. `services/Timeline/` then contains only the reactive memo service and its private measure builders. Pure-helper relocation only: no formula, signature, or behaviour changes.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` — the plan being executed; read the Summary, iteration `move-pure-time-helpers-to-time-core`, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

Files to move:

- `$APP/src/app/audio/services/Timeline/findMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findFirstMeasure.ts`
- `$APP/src/app/audio/services/Timeline/findMeasureByToneBeat.ts`
- `$APP/src/app/audio/services/Timeline/TimeLineError.ts`
- `$APP/src/app/audio/services/Timeline/private/getLoopWindow.ts`
- `$APP/src/app/audio/services/Signature/getBeatsFromSignature.ts`
- `$APP/src/app/audio/services/Signature/getBeatsFromSignature.test.ts`

Production importers and barrels to update:

- `$APP/src/app/audio/time/utils.ts`
- `$APP/src/app/audio/time/utils.test.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.ts`
- `$APP/src/app/audio/services/Transport/createTransportSchedule.ts`
- `$APP/src/app/audio/services/Transport/index.ts`
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts`
- `$APP/src/app/audio/services/Timeline/index.ts`
- `$APP/src/app/audio/services/Timeline/private/makeMeasures.ts`
- `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts`
- `$APP/src/app/audio/services/Timeline/private/makeArrangementMeasures.ts`
- `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts`
- `$APP/src/app/audio/services/Signature/index.ts`
- `$APP/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`
- `$APP/src/app/audio/types.ts`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root.

### Verifying Completion

From `$APP`:

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

Focused tests for this iteration (from `$APP`):

```bash
npm run test -- src/app/audio/time/utils.test.ts src/app/audio/time/getBeatsFromSignature.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/audio/time/findMeasure.ts src/app/audio/time/findFirstMeasure.ts src/app/audio/time/findMeasureByToneBeat.ts src/app/audio/time/TimeLineError.ts src/app/audio/time/getLoopWindow.ts src/app/audio/time/getBeatsFromSignature.ts src/app/audio/time/getBeatsFromSignature.test.ts src/app/audio/time/utils.ts src/app/audio/time/utils.test.ts src/app/audio/services/Transport/createTransportService.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts src/app/audio/services/Timeline/private/makeMeasures.ts src/app/audio/services/Timeline/private/makePreRollMeasures.ts src/app/audio/services/Song/private/makeArrangementTrackEvent.ts src/app/audio/services/Metronome/createMetronomeService.ts src/app/audio/services/Timeline/index.ts src/app/audio/services/Timeline/createTimelineService.test.ts src/app/audio/services/Signature/index.ts
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration relocates six pure helpers into the music-time core and repoints every importer; no formulas or behaviour change.

- Step 1 / 7 — Confirm setup, dependency gate, and baseline
- Step 2 / 7 — Move the six pure-helper files into `audio/time/`
- Step 3 / 7 — Repoint production importers
- Step 4 / 7 — Remove moved-helper barrel re-exports
- Step 5 / 7 — Move and repoint tests
- Step 6 / 7 — Format, run focused tests, run `$APP` `npm run ci`, and run greps
- Step 7 / 7 — Commit `move-pure-time-helpers-to-time-core`

## Steps

### Step `1 / 7` — Confirm setup, dependency gate, and baseline

Read every file under `## Mandatory Reading`. Dependency gate: iteration `unify-sounding-signature-ownership` must already be committed in `$METRO` — verify that `CurrentMeasure` reads `transportService.soundingTimeline()`, `Transport` exposes `syncSoundingSignature`/`soundingTimeline`, and `SettingsForm` no longer writes `signatureService` directly. If that state is absent, REPORT A BLOCKER instead of proceeding.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Behaviour-preservation constraint for the whole iteration: file contents move unchanged except import paths relative to the new folder. Do not rename exports, keep the `TimeLineError.ts` filename spelling exactly (renaming is successor cleanup), and do not change any formula.

### Step `2 / 7` — Move the six pure-helper files into `audio/time/`

From `$METRO`, move each file with `git mv` so history follows:

```bash
git mv apps/one/src/app/audio/services/Timeline/findMeasure.ts apps/one/src/app/audio/time/findMeasure.ts
git mv apps/one/src/app/audio/services/Timeline/findFirstMeasure.ts apps/one/src/app/audio/time/findFirstMeasure.ts
git mv apps/one/src/app/audio/services/Timeline/findMeasureByToneBeat.ts apps/one/src/app/audio/time/findMeasureByToneBeat.ts
git mv apps/one/src/app/audio/services/Timeline/TimeLineError.ts apps/one/src/app/audio/time/TimeLineError.ts
git mv apps/one/src/app/audio/services/Timeline/private/getLoopWindow.ts apps/one/src/app/audio/time/getLoopWindow.ts
git mv apps/one/src/app/audio/services/Signature/getBeatsFromSignature.ts apps/one/src/app/audio/time/getBeatsFromSignature.ts
```

In each moved file, change ONLY the musical-time types import to the new relative path (`../types`) and keep everything else byte-identical:

| Moved file (new location under `$APP/src/app/audio/time/`) | Types import change                                                              |
| ---------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `findMeasure.ts`                                           | `../../types` → `../types`                                                       |
| `findFirstMeasure.ts`                                      | `../../types` → `../types` (sibling `./findMeasure` import unchanged)            |
| `findMeasureByToneBeat.ts`                                 | `../../types` → `../types`                                                       |
| `TimeLineError.ts`                                         | `../../types` → `../types`                                                       |
| `getLoopWindow.ts`                                         | `../../../types` → `../types` (keep the exported `LoopWindow` type in this file) |
| `getBeatsFromSignature.ts`                                 | `../../types` → `../types`                                                       |

No other line in any moved file changes.

### Step `3 / 7` — Repoint production importers

Apply exactly these import changes; no logic changes anywhere:

- `$APP/src/app/audio/time/utils.ts` — replace the four `../services/Timeline/...` imports with sibling imports, keeping the existing import order:
  ```ts
  import { TimelineError } from './TimeLineError';
  import { findFirstMeasure } from './findFirstMeasure';
  import { findMeasure } from './findMeasure';
  import { findMeasureByToneBeat } from './findMeasureByToneBeat';
  ```
  The `../types` type import and `./constants` import stay.
- `$APP/src/app/audio/services/Transport/createTransportService.ts` — replace `import { findFirstMeasure, findMeasure, getLoopWindow } from '../Timeline';` with leaf imports:
  ```ts
  import { findFirstMeasure } from '../../time/findFirstMeasure';
  import { findMeasure } from '../../time/findMeasure';
  import { getLoopWindow } from '../../time/getLoopWindow';
  ```
  `Transport` then has no runtime import from the `Timeline` service. The injected `TimelineService` type dependency in `$APP/src/app/audio/services/Transport/types.ts` (type-only import from `../Timeline/types`) stays unchanged.
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts` — replace `import { findMeasure } from '../Timeline';` with `import { findMeasure } from '../../time/findMeasure';`.
- `$APP/src/app/audio/services/Timeline/private/makeMeasures.ts` and `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts` — replace the `../../Signature/getBeatsFromSignature` import with `import { getBeatsFromSignature } from '../../../time/getBeatsFromSignature';`.
- `$APP/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts` — replace the `../../Signature/getBeatsFromSignature` import with `import { getBeatsFromSignature } from '../../../time/getBeatsFromSignature';`. Its `DEFAULT_SIGNATURE` import from `../../Signature/constants` is a sanctioned leaf-constant import and stays.
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` — replace `import { createTransportSchedule } from '../Transport';` with `import { createTransportSchedule } from '../Transport/createTransportSchedule';`. The `Transport` index re-export of `createTransportSchedule` stays for existing consumers.

Sanctioned leaf-constant deep imports stay as-is everywhere (do not “fix” them): `Signature/constants`, `SongParts/constants`, and `Transport/constants` (including `TRANSPORT_BEAT_OFFSET` in `makePreRollMeasures.ts` and `makeArrangementMeasures.ts`). `services/Timeline/` keeps its private measure builders (`makeMeasures`, `makePreRollMeasures`, `makeArrangementMeasures`, `makeFallbackMeasures`, `makePostRollMeasures`) — only the six pure helpers move.

### Step `4 / 7` — Remove moved-helper barrel re-exports

- `$APP/src/app/audio/services/Timeline/index.ts` — remove the re-exports of the moved helpers: `findFirstMeasure`, `findMeasure`, `findMeasureByToneBeat`, `getLoopWindow` and the `LoopWindow` type, and `TimelineError`. Keep `createTimelineService`, the `TIMELINE_NUM_PRE_ROLL_MEASURES`/`TIMELINE_NUM_TRAILING_MEASURES` constant re-exports, the `TimelineService`/`TimelineServiceDependencies` type re-exports, and the `timelineService` singleton unchanged.
- `$APP/src/app/audio/services/Signature/index.ts` — remove `export { getBeatsFromSignature } from './getBeatsFromSignature';`. Keep the constants re-exports, type re-exports, and the `signatureService` singleton unchanged.

### Step `5 / 7` — Move and repoint tests

No expectation changes anywhere; tests follow the moves:

- `$APP/src/app/audio/time/utils.test.ts` — replace `import { TimelineError } from '../services/Timeline/TimeLineError';` with `import { TimelineError } from './TimeLineError';`.
- Move `$APP/src/app/audio/services/Signature/getBeatsFromSignature.test.ts` to `$APP/src/app/audio/time/getBeatsFromSignature.test.ts` with `git mv` from `$METRO`. Its import (`from './getBeatsFromSignature'`) is already a sibling import and does not change; no test body changes.
- `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts` — remove `getLoopWindow` from the `./index` import (keep `timelineService as seededTimelineService` from `./index`) and add `import { getLoopWindow } from '../../time/getLoopWindow';`.

After repointing, sweep for stragglers: `grep -rn "findMeasure\|findFirstMeasure\|findMeasureByToneBeat\|TimelineError\|getLoopWindow\|getBeatsFromSignature" src/app --include="*.ts" --include="*.tsx"` from `$APP`. The only remaining references must be the moved definitions, the repointed importers and tests listed above, and call sites. `createTimelineService`/`timelineService` imports from the `Timeline` barrel in other tests are service-factory imports, not moved helpers, and stay.

### Step `6 / 7` — Format, run focused tests, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over all created/modified files.
2. Run the focused tests from `## Operating Instructions`. They MUST pass with unchanged expectations.
3. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass.
4. Production greps (from `$APP`):
   - `grep -rn "from '.*services/" src/app/audio/time/ --include="*.ts"` — no matches: no file under `$APP/src/app/audio/time/` imports from `services/` (the `../types` import is musical-time types and stays).
   - `grep -rn "getBeatsFromSignature" src/app --include="*.ts" --include="*.tsx" | grep -v ".test."` — no production file imports it from `Signature`; definitions/call sites only via `audio/time`.
   - `grep -n "from '../Timeline'" src/app/audio/services/Transport/createTransportService.ts` and `grep -n "from '../Transport'" src/app/audio/services/Metronome/createMetronomeService.ts` — neither factory imports a peer service barrel.
   - Confirm `$APP/src/app/audio/services/Timeline/` no longer contains `findMeasure.ts`, `findFirstMeasure.ts`, `findMeasureByToneBeat.ts`, `TimeLineError.ts`, or `private/getLoopWindow.ts`, and `$APP/src/app/audio/services/Signature/` no longer contains `getBeatsFromSignature.ts` or its test.
5. From `$METRO`, inspect `git status` and `git diff --name-only` (plus `git diff --cached --name-status` for the `git mv` renames) to confirm only the files listed in this iteration changed in `$METRO`.

### Step `7 / 7` — Commit `move-pure-time-helpers-to-time-core`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `move-pure-time-helpers-to-time-core`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(metro-one): Move pure time helpers into the music-time core.

- Move `findMeasure*` helpers, `TimelineError`, and `getLoopWindow` to `audio/time`.
- Move `getBeatsFromSignature` to `audio/time`; remove moved barrel re-exports.
- Point Transport and Metronome factories at leaf modules, not peer barrels.
```

Execute from `$METRO`:

1. Stage only the files created/modified/moved by this iteration, for example:
   ```bash
   git add -A apps/one/src/app/audio/time apps/one/src/app/audio/services/Timeline apps/one/src/app/audio/services/Signature apps/one/src/app/audio/services/Transport/createTransportService.ts apps/one/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts apps/one/src/app/audio/services/Song/private/makeArrangementTrackEvent.ts apps/one/src/app/audio/services/Metronome/createMetronomeService.ts
   ```
   Then verify with `git status` that the staged set contains only this iteration’s moves and import/barrel/test edits before committing.
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(metro-one): Move pure time helpers into the music-time core.

   - Move `findMeasure*` helpers, `TimelineError`, and `getLoopWindow` to `audio/time`.
   - Move `getBeatsFromSignature` to `audio/time`; remove moved barrel re-exports.
   - Point Transport and Metronome factories at leaf modules, not peer barrels.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, with the exact commands and counts recorded in the report.
- Verify the production greps: no file under `$APP/src/app/audio/time/` imports from `services/`; no production file imports `getBeatsFromSignature` from `Signature`; neither `createTransportService.ts` nor `createMetronomeService.ts` imports a peer service barrel.
- Verify all pre-existing time-conversion, timeline, transport, and navigation tests pass with unchanged expectations, and the moved files’ contents are unchanged except the `../types` import path.
- Verify the moved helpers are no longer re-exported from the `Timeline` and `Signature` barrels, sanctioned leaf-constant imports are untouched, and `services/Timeline/` contains only the memo service, its private builders, constants, and types.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/move-pure-time-helpers-to-time-core__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
