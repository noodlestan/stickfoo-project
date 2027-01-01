# Instructions: `unify-sounding-signature-ownership`

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `unify-sounding-signature-ownership`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/unify-sounding-signature-ownership__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `unify-sounding-signature-ownership`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `unify-sounding-signature-ownership`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make `Transport` the only production writer of the sounding signature and the only timeline `CurrentMeasure` reads, resolving D1 and D6 without changing stopped/playing edit behaviour.

This is iteration 1 of the 4-iteration plan **Consolidate Application Architecture**. It adds a guarded sounding-sync operation and a read-only sounding-timeline accessor to `Transport`, routes stopped `SettingsForm` edits through that operation instead of writing `signatureService` directly, gives `Song` a configured-signature read accessor so `SettingsForm` no longer reads `SongParts` directly, and switches `CurrentMeasure` from the live Timeline memo to the sounding snapshot. Sounding signature and snapshot then refresh only at `Transport` boundaries (stopped sync, `start()`, `jumpToTime`, measure entry, `loopStart`), never mid-measure during playback. Behaviour must not change: behaviour parity is scoped to the seeded single-part MVP song, where the current-measure signature `Transport` pushes equals the edited signature `SettingsForm` pushes today.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` — the plan being executed; read the Summary, iteration `unify-sounding-signature-ownership`, Findings, and Decisions.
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
- `$METRO/node_modules/@noodlestan/conventions-application/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-solidjs/art/index.md`

Code and knowledge this iteration changes or reads:

- `$APP/src/app/audio/services/Transport/types.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts`
- `$APP/src/app/audio/services/CurrentMeasure/types.ts`
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts`
- `$APP/src/app/audio/services/CurrentMeasure/index.ts`
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts`
- `$APP/src/app/audio/services/Song/types.ts`
- `$APP/src/app/audio/services/Song/createSongService.ts`
- `$APP/src/app/audio/services/Song/createSongService.test.ts`
- `$APP/src/app/audio/services/SongParts/types.ts`
- `$APP/src/app/audio/services/SongParts/createSongPartsService.ts`
- `$APP/src/app/audio/services/SongParts/constants.ts`
- `$APP/src/app/audio/services/Signature/constants.ts`
- `$APP/src/app/audio/types.ts`
- `$APP/src/app/settings/SettingsForm.tsx`
- `$APP/src/app/settings/SettingsForm.test.tsx`
- `$APP/knowledge/design/musical-service-layer.md`
- `$APP/knowledge/design/workarounds-and-technical-debt.md`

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
npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts src/app/audio/services/Song/createSongService.test.ts src/app/settings/SettingsForm.test.tsx src/app/screens/VisualizationScreen.test.tsx
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/audio/services/Transport/types.ts src/app/audio/services/Transport/createTransportService.ts src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/CurrentMeasure/types.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts src/app/audio/services/CurrentMeasure/index.ts src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts src/app/audio/services/Song/types.ts src/app/audio/services/Song/createSongService.ts src/app/audio/services/Song/createSongService.test.ts src/app/settings/SettingsForm.tsx
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration unifies sounding-signature ownership in `Transport` and switches `CurrentMeasure` to the sounding snapshot; stopped/playing edit behaviour is unchanged.

- Step 1 / 8 — Confirm setup and baseline
- Step 2 / 8 — Add `syncSoundingSignature` and `soundingTimeline` to Transport
- Step 3 / 8 — Rewire `CurrentMeasure` to the sounding snapshot
- Step 4 / 8 — Add Song `getPartSignature`
- Step 5 / 8 — Route `SettingsForm` through Song and Transport
- Step 6 / 8 — Update and add unit tests
- Step 7 / 8 — Format, run focused tests, run `$APP` `npm run ci`, and run greps
- Step 8 / 8 — Commit `unify-sounding-signature-ownership`

## Steps

### Step `1 / 8` — Confirm setup and baseline

Read every file under `## Mandatory Reading`. This iteration has no iteration dependencies.

From `$METRO`, run `npm ci`. Confirm `$APP` type-checks and tests pass before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Behaviour-preservation constraint for the whole iteration: no behaviour change. Stopped edits update the sounding signature immediately; edits while playing change only the configured signature and sound at the next loop boundary — exactly as the existing `SettingsForm`, `Transport`, and `VisualizationScreen` cases pin today. The full suite must stay green at this iteration.

### Step `2 / 8` — Add `syncSoundingSignature` and `soundingTimeline` to Transport

In `$APP/src/app/audio/services/Transport/types.ts`:

- Add `TimelineTrack` to the existing type import from `../../types` (it currently imports `FooInterval, FooTime`).
- Add to `TransportService`:
  - `syncSoundingSignature: () => void;`
  - `soundingTimeline: Accessor<TimelineTrack>;`

In `$APP/src/app/audio/services/Transport/createTransportService.ts`, next to the existing private `syncSignature` helper (which is the only place `signatureService.setSignature` for measure entry lives, alongside `jumpToTime` and `handleLoopStart`), implement:

```ts
function syncSoundingSignature(): void {
  if (isPlaying()) {
    return;
  }

  soundingTimeline = timelineService.createTimelineTrack();
  const measure = findMeasure(soundingTimeline, time().measure);

  if (measure) {
    lastSyncedMeasureIndex = undefined;
    syncSignature(measure);
  }
}
```

This reuses the `start()` boundary sequence named in the plan — refresh the private sounding snapshot from `timelineService.createTimelineTrack()`, reset `lastSyncedMeasureIndex`, push the measure at the current `time()` through `syncSignature` — guarded to a no-op while `isPlaying()`. Explicitly do **not** copy the rest of `start()`: no `transport.start()`, no `applyLoopWindow(...)`, no `setTime(...)`, no `resetSchedules(...)`, and no Tone position/loop/scheduling changes.

In the returned service object, add `syncSoundingSignature` and expose the read accessor over the private snapshot variable (also named `soundingTimeline`):

```ts
soundingTimeline: () => soundingTimeline,
```

That arrow reads the private `let soundingTimeline` variable; the same-name object property is valid and intentional.

Do not change `start`, `stop`, `jumpToTime`, `rewind`, `handleLoopStart`, `tick`, `processTimeline`, or any effect in this step.

### Step `3 / 8` — Rewire `CurrentMeasure` to the sounding snapshot

In `$APP/src/app/audio/services/CurrentMeasure/types.ts`, replace the whole dependency shape. Remove the `TimelineService` import and the `timelineService` field; the result is:

```ts
import type { FooMeasure } from '../../types';
import type { TransportService } from '../Transport/types';

export type CurrentMeasureServiceDependencies = {
  transportService: Pick<TransportService, 'time' | 'loopCount' | 'soundingTimeline'>;
};
```

In `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts`:

- Remove the `timelineService` destructuring; only `transportService` remains.
- In `currentMeasure()`, read `transportService.soundingTimeline()` instead of `timelineService.createTimelineTrack()`.
- In `preRollCount()`, return `transportService.soundingTimeline().offset`.
- Keep every other function (`currentMeasureIndex`, `isPreRoll`, `loopCount`, `isPostRoll`) and the `findMeasure` import from `../Timeline` unchanged in this iteration; the `move-pure-time-helpers-to-time-core` iteration moves that import.

In `$APP/src/app/audio/services/CurrentMeasure/index.ts`: remove the `timelineService` import from `../Timeline` and compose the singleton from `transportService` only. Keep the existing non-`createRoot` composition shape otherwise.

### Step `4 / 8` — Add Song `getPartSignature`

In `$APP/src/app/audio/services/Song/types.ts`, add to `SongService`:

```ts
getPartSignature: (partId: string) => FooSignature;
```

(`FooSignature` is already imported in that file.)

In `$APP/src/app/audio/services/Song/createSongService.ts`:

- Add `DEFAULT_SIGNATURE` to the existing import from `../Signature/constants` (which currently imports `SUPPORTED_SIG_DIVS, SUPPORTED_SIG_NUMS`).
- Implement, using the injected `songPartsService.getPart(partId)`:

```ts
function getPartSignature(partId: string): FooSignature {
  return songPartsService.getPart(partId).signature ?? DEFAULT_SIGNATURE;
}
```

`getPart` returns the `MISSING_PART` record (no `signature`) for an unknown id, so the fallback covers both the missing-part and the unsigned-part cases and returns exactly the configured signature `SettingsForm` derives today, including the 4/4 fallback (`DEFAULT_SIGNATURE` is `{ num: 4, div: 4 }`).

- Return `getPartSignature` in the service object. Do not change `updatePartSignature` validation or any other behaviour.

### Step `5 / 8` — Route `SettingsForm` through Song and Transport

In `$APP/src/app/settings/SettingsForm.tsx`:

- `configuredSignature()` delegates to the new Song accessor:

```ts
function configuredSignature(): FooSignature {
  return songService.getPartSignature(DEFAULT_PART_ID);
}
```

- `updateConfiguredSignature` calls the configured write, then the guarded Transport sync, and nothing else:

```ts
function updateConfiguredSignature(nextSignature: FooSignature): void {
  songService.updatePartSignature(DEFAULT_PART_ID, nextSignature);
  transportService.syncSoundingSignature();
}
```

- Remove: the `signatureService.setSignature` write, the `transportService.isPlaying()` read, the `signatureService` import, the `DEFAULT_SIG_DIV`/`DEFAULT_SIG_NUM` imports (their fallback role moves to Song), and the `songPartsService` import.
- Keep `DEFAULT_PART_ID`, importing it from the leaf constants file `../audio/services/SongParts/constants` (that file exports it today; the barrel `../audio/services/SongParts` also re-exports it, but the leaf import avoids importing the `SongParts` service barrel for a constant). Keep the supported-signature constants `SUPPORTED_SIG_NUMS`/`SUPPORTED_SIG_DIVS` (used for validation and the beat-unit options), the `songService` import, and the `transportService` import.
- Keep all JSX, tempo handling, parsing, and validation handlers unchanged.

### Step `6 / 8` — Update and add unit tests

Follow the existing test styles in each file (titles starting `WHEN`/`GIVEN`/`FOR`; setup/invocation/assertion separation). Update harnesses only where dependency shapes change, and add exactly these cases:

`$APP/src/app/audio/services/Transport/createTransportService.test.ts` — reuse the existing `makeSongTransportService(initialSignature)` helper (real Song/Timeline wiring, returned standalone `signatureService` is the sounding store `Transport` writes) and `getLoopStartHandler()`:

- Stopped sync case: with `makeSongTransportService({ num: 4, div: 4 })`, call `songService.updatePartSignature('metro', { num: 3, div: 4 })`, then `transportService.syncSoundingSignature()`; assert `signatureService.num()` is `3` and the sounding timeline's first arrangement measure (`measures.find(m => m.index === 0 && !m.end)`) has signature `{ num: 3, div: 4 }`.
- Playing no-op case: with the same harness, `transportService.start()`, then the same edit and `syncSoundingSignature()`; assert the sounding signature and snapshot first-measure signature are still `{ num: 4, div: 4 }`. Then set `transportMock.position = '100:0:0'` and fire `getLoopStartHandler()(1, 60)` (the invocation pattern used by the existing loopStart case); assert the sounding signature is now `3` and the snapshot first-measure signature is `{ num: 3, div: 4 }`.

`$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts` — rework `makeCurrentMeasureService()` around a transport double exposing `time`, `loopCount`, and `soundingTimeline` (no `timelineService` dependency passed to the factory): keep building the real Song/Signature/Timeline services to obtain a timeline, store that timeline in a `soundingTimeline` signal (`createSignal<TimelineTrack>(...)`) so the D6 pin below can hold the snapshot fixed while the live memo changes, and pass `{ time, loopCount, soundingTimeline }` as the `transportService` double. All existing cases keep their expectations. Add the D6 pin: at time `{ measure: 0, beat: 0, frame: 0 }`, edit the configured signature (`songService.updatePartSignature('metro', { num: 3, div: 4 })`) without updating the sounding signal; assert the live timeline now differs (its arrangement measure signature is `{ num: 3, div: 4 }`) while `service.currentMeasure()?.signature` still equals `{ num: 4, div: 4 }` and `service.preRollCount()` still returns the sounding snapshot offset (`4`).

`$APP/src/app/audio/services/Song/createSongService.test.ts` — add `getPartSignature` cases using the existing `makeSongService()` helper and part fixtures: a signed part (`partA`) returns its own signature; an unsigned part (`partB`, no `signature`) returns the default `{ num: 4, div: 4 }`; an unknown part id returns the default `{ num: 4, div: 4 }`. Seed via `setData` with parts `[partA, partB]` as the existing cases do.

`$APP/src/app/settings/SettingsForm.test.tsx` — no expectation changes and no harness changes required: the stopped cases (sounding follows immediately) and playing cases (configured only, sounding unchanged until the loop) must pass unchanged against the new write path. Test-only store resets (`signatureService.setSignature`, `songPartsService.parts()` in the test helper) are sanctioned test code and stay.

### Step `7 / 8` — Format, run focused tests, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over all created/modified files.
2. Run the focused tests from `## Operating Instructions`. They MUST pass.
3. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass.
4. Production greps (from `$APP`):
   - `grep -rn "signatureService.setSignature" src/app --include="*.ts" --include="*.tsx" | grep -v ".test."` — occurrences ONLY in `src/app/audio/services/Transport/createTransportService.ts`.
   - `grep -n "signatureService\|songPartsService\|isPlaying" src/app/settings/SettingsForm.tsx` — no matches.
   - `grep -rn "soundingTimeline" src/app/audio/services/CurrentMeasure/` — the snapshot is read there, and no `timelineService` remains in `CurrentMeasure/types.ts`, `createCurrentMeasureService.ts`, or `index.ts`.
5. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the files listed in this iteration changed in `$METRO`.

### Step `8 / 8` — Commit `unify-sounding-signature-ownership`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `unify-sounding-signature-ownership`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(metro-one): Unify sounding-signature ownership in Transport.

- Add Transport `syncSoundingSignature` and `soundingTimeline` snapshot access.
- Route stopped Settings edits and `CurrentMeasure` through the sounding snapshot.
- Add Song `getPartSignature`; Settings no longer writes the sounding store directly.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/src/app/audio/services/Transport/types.ts apps/one/src/app/audio/services/Transport/createTransportService.ts apps/one/src/app/audio/services/Transport/createTransportService.test.ts apps/one/src/app/audio/services/CurrentMeasure/types.ts apps/one/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts apps/one/src/app/audio/services/CurrentMeasure/index.ts apps/one/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.test.ts apps/one/src/app/audio/services/Song/types.ts apps/one/src/app/audio/services/Song/createSongService.ts apps/one/src/app/audio/services/Song/createSongService.test.ts apps/one/src/app/settings/SettingsForm.tsx
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(metro-one): Unify sounding-signature ownership in Transport.

   - Add Transport `syncSoundingSignature` and `soundingTimeline` snapshot access.
   - Route stopped Settings edits and `CurrentMeasure` through the sounding snapshot.
   - Add Song `getPartSignature`; Settings no longer writes the sounding store directly.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, with the exact commands and counts recorded in the report.
- Verify the production grep: `signatureService.setSignature` occurs only in `createTransportService.ts` (test files excluded); `SettingsForm.tsx` imports neither the sounding-store writer nor `songPartsService` and contains no `isPlaying()` read.
- Verify stopped-edit and queued-edit-while-playing outcomes are unchanged (existing `SettingsForm`, `Transport`, and `VisualizationScreen` cases pass), and the new `syncSoundingSignature`, D6 sounding-snapshot, and `getPartSignature` cases pass.
- Verify `syncSoundingSignature` is a no-op while playing and that it performs no Tone transport, loop-window, or scheduling change.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/unify-sounding-signature-ownership__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
