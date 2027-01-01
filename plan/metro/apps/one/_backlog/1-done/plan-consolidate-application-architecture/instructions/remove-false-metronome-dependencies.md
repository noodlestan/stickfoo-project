# Instructions: `remove-false-metronome-dependencies`

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `remove-false-metronome-dependencies`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/remove-false-metronome-dependencies__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `remove-false-metronome-dependencies`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `remove-false-metronome-dependencies`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Remove two false dependency claims on the playback facade: `Metronome`'s declared-but-unused `tempoService` dependency, and `VisualizationScreen`'s duplicate current-beat derivation from `Transport.time()`.

This is iteration 3 of the 4-iteration plan **Consolidate Application Architecture**, and it depends on `move-pure-time-helpers-to-time-core` (already committed), which changed the `createMetronomeService.ts` import this iteration also edits. Drop `tempoService` from the `Metronome` dependency type and singleton composition (`Transport` remains the sole tempo-to-Tone writer; `Metronome` never reads tempo). Align `metronomeService.currentBeat` with the screen's capped derivation (beat 1 in pre-roll, otherwise `beat + 1` capped at the sounding numerator) and have `VisualizationScreen` consume it, dropping its `transportService` import and local derivation. Beat count still derives from the sounding signature in the screen. No behaviour change.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` — the plan being executed; read the Summary, iteration `remove-false-metronome-dependencies`, Findings, and Decisions.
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
- `$METRO/node_modules/@noodlestan/conventions-solidjs/art/index.md`

Code this iteration changes or reads:

- `$APP/src/app/audio/services/Metronome/types.ts`
- `$APP/src/app/audio/services/Metronome/index.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`
- `$APP/src/app/screens/VisualizationScreen.tsx`
- `$APP/src/app/screens/VisualizationScreen.test.tsx`
- `$APP/src/app/audio/services/Transport/createTransportSchedule.ts`
- `$APP/src/test/helpers/transport/transportMock.ts`
- `$APP/src/test/helpers/transport/scheduledRepeats.ts`
- `$APP/knowledge/design/components.md`
- `$APP/knowledge/design/musical-service-layer.md`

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
npm run test -- src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.test.tsx
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/audio/services/Metronome/types.ts src/app/audio/services/Metronome/index.ts src/app/audio/services/Metronome/createMetronomeService.ts src/app/audio/services/Metronome/createMetronomeService.test.ts src/app/screens/VisualizationScreen.tsx
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration removes the false `tempoService` dependency and the screen's duplicate beat derivation; displayed beats are unchanged.

- Step 1 / 7 — Confirm setup, dependency gate, and baseline
- Step 2 / 7 — Remove the unused `tempoService` dependency from Metronome
- Step 3 / 7 — Cap `currentBeat` at the sounding numerator in the Metronome factory
- Step 4 / 7 — Consume `metronomeService.currentBeat()` in `VisualizationScreen`
- Step 5 / 7 — Update the Metronome test harness and add the cap case
- Step 6 / 7 — Format, run focused tests, run `$APP` `npm run ci`, and run greps
- Step 7 / 7 — Commit `remove-false-metronome-dependencies`

## Steps

### Step `1 / 7` — Confirm setup, dependency gate, and baseline

Read every file under `## Mandatory Reading`. Dependency gate: iteration `move-pure-time-helpers-to-time-core` must already be committed in `$METRO` — verify that `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` imports `createTransportSchedule` from the leaf `../Transport/createTransportSchedule`. If that state is absent, REPORT A BLOCKER instead of proceeding.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Behaviour-preservation constraint for the whole iteration: the beat shown by the screen must be identical before and after — the service derivation becomes the screen's capped derivation, verbatim.

### Step `2 / 7` — Remove the unused `tempoService` dependency from Metronome

Verify first (read-only): `createMetronomeService.ts` destructures only `{ toneService, signatureService, samplerService, transportService }` and never reads `tempoService`. Then:

- `$APP/src/app/audio/services/Metronome/types.ts` — remove the `TempoService` import (`from '../Tempo'`) and the `tempoService` field from `MetronomeServiceDependencies`. No other field changes.
- `$APP/src/app/audio/services/Metronome/index.ts` — remove the `tempoService` import from `../Tempo` and the `tempoService` entry from the `createMetronomeService({...})` composition object.
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` — no change needed for the dependency removal itself (it already does not destructure `tempoService`); do not add a destructure.

`Transport` remains the sole tempo-to-Tone writer; do not touch the `Tempo` service or `Transport` tempo sync.

### Step `3 / 7` — Cap `currentBeat` at the sounding numerator in the Metronome factory

In `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`, change only the `currentBeat` derivation. Today it is:

```ts
const currentBeat = (): number => {
  const t = transportService.time();

  return t.measure < 0 ? 1 : t.beat + 1;
};
```

Change the non-pre-roll branch to cap at the sounding numerator (`signatureService.num()` is already available in the factory), matching the screen derivation being retired in Step 4:

```ts
const currentBeat = (): number => {
  const t = transportService.time();

  return t.measure < 0 ? 1 : Math.min(t.beat + 1, signatureService.num());
};
```

Pre-roll still returns 1. No other factory behaviour changes.

### Step `4 / 7` — Consume `metronomeService.currentBeat()` in `VisualizationScreen`

In `$APP/src/app/screens/VisualizationScreen.tsx`:

- Delete the local `currentBeat` derivation (the `const currentBeat = (): number => { const time = transportService.time(); return time.measure < 0 ? 1 : Math.min(time.beat + 1, beatsPerMeasure()); };` block) and delete the `transportService` import (`from '../audio/services/Transport'`).
- Replace both render call sites with the service accessor: `metronomeService.currentBeat()` for the `BeatSpaces` `currentBeat` prop and for the `Beat X of Y` text.
- Keep everything else unchanged: `beatsPerMeasure` still derives from `signatureService.num()` (sounding beat count), Start/Stop handlers, settings visibility, and About navigation.

### Step `5 / 7` — Update the Metronome test harness and add the cap case

In `$APP/src/app/audio/services/Metronome/createMetronomeService.test.ts`:

- In the `makeMetronomeService()` harness, remove the `tempoService` entry from the object passed to `createMetronomeService({...})`. Keep the local `tempoService` variable: it is still passed to `createTransportService({...})` and still backs the harness `bpm` option (`tempoService.setBpm(options.bpm)`). Do not remove the `createTempoService` import.
- Add a cap case proving the new derivation. Recipe against the existing harness and mocks (`signatureService` returned by `makeMetronomeService()` is the same instance passed to both `Transport` and `Metronome`; the transport `time()` signal is driven by the `32n` UI repeat, whose callback the mock executes immediately via the Draw double):

```ts
it('WHEN transport time is beyond the sounding numerator THEN currentBeat returns the numerator', () => {
  const { metronomeService, signatureService } = makeMetronomeService();

  signatureService.setSignature({ num: 2, div: 4 });

  transportMock.position = '103:0:0';
  const uiTick = scheduledRepeats.find(candidate => candidate.interval === '32n');

  if (uiTick === undefined) {
    throw new Error('Expected a 32n repeat to drive transport time.');
  }

  uiTick.callback(0);

  expect(metronomeService.currentBeat()).toBe(2);
});
```

Position `103:0:0` is measure 0, beat 3 on the harness 4/4 timeline, so the uncapped derivation would return `4`; the capped derivation returns the sounding numerator `2`. If the harness’s repeat lookup differs, adapt only the `32n` lookup to the file’s existing `getTickCallback`-style helper — do not weaken the assertion.

`$APP/src/app/screens/VisualizationScreen.test.tsx` — no expectation changes and no edits required: beat text, beat-space states, and start/stop cases prove the single derivation is behaviour-identical. Run it unchanged in Step 6.

### Step `6 / 7` — Format, run focused tests, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over all created/modified files.
2. Run the focused tests from `## Operating Instructions`. They MUST pass (including the new cap case).
3. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass.
4. Production greps (from `$APP`):
   - `grep -n "tempoService" src/app/audio/services/Metronome/types.ts src/app/audio/services/Metronome/index.ts src/app/audio/services/Metronome/createMetronomeService.ts` — no matches.
   - `grep -n "transportService" src/app/screens/VisualizationScreen.tsx` — no matches; `grep -n "currentBeat" src/app/screens/VisualizationScreen.tsx` shows only `metronomeService.currentBeat()` call sites (no local `const currentBeat` derivation).
   - `grep -n "Math.min" src/app/audio/services/Metronome/createMetronomeService.ts` — the capped derivation is present.
5. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the files listed in this iteration changed in `$METRO`.

### Step `7 / 7` — Commit `remove-false-metronome-dependencies`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `remove-false-metronome-dependencies`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(metro-one): Remove false Metronome dependencies and duplicate beat derivation.

- Drop unused `tempoService` dependency from Metronome.
- Cap `metronomeService.currentBeat` at the sounding numerator.
- Consume it in `VisualizationScreen`; drop its Transport import.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/src/app/audio/services/Metronome/types.ts apps/one/src/app/audio/services/Metronome/index.ts apps/one/src/app/audio/services/Metronome/createMetronomeService.ts apps/one/src/app/audio/services/Metronome/createMetronomeService.test.ts apps/one/src/app/screens/VisualizationScreen.tsx
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(metro-one): Remove false Metronome dependencies and duplicate beat derivation.

   - Drop unused `tempoService` dependency from Metronome.
   - Cap `metronomeService.currentBeat` at the sounding numerator.
   - Consume it in `VisualizationScreen`; drop its Transport import.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, with the exact commands and counts recorded in the report.
- Verify the production greps: `Metronome` types/index (and factory) declare no `tempoService`; `VisualizationScreen.tsx` imports no `Transport` service and contains no local current-beat derivation.
- Verify `VisualizationScreen` and `Metronome` beat assertions pass unchanged, plus the new cap case (`currentBeat()` returns the numerator, not `beat + 1`, beyond the numerator).
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/remove-false-metronome-dependencies__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
