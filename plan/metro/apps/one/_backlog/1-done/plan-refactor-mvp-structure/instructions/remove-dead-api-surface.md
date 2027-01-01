# Instructions: `remove-dead-api-surface`

**Plan:** `refactor-mvp-structure`

**Iteration Id:** `remove-dead-api-surface`

**Plan file:** `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/remove-dead-api-surface__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `remove-dead-api-surface`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence, both commit hashes and messages, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `remove-dead-api-surface`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Remove the proven-dead Transport and Timeline API surface deferred from the architecture consolidation, without changing playback behaviour, in two commits executed in this order: first the Transport surface (`shouldTrigger`, `goTo`, `isLooping`, `onSkip`, plus the test-only `skipListeners` plumbing), then the unused `TIMELINE_NUM_TRAILING_MEASURES` constant.

This is iteration 1 of the 3-iteration plan **Refactor MVP Structure**. The proven Tone scheduling model is preserved exactly: the scheduler keeps firing by quarter-window comparison in `tick()` (it never calls `shouldTrigger`), the private `jumpToTime` helper stays for its `rewind`/`stop` callers, and the internal `loop` signal stays for `setLoopOn`, `applyLoopWindow`, the loop guards, and the `loopCount` effect. `CurrentMeasure` is sanctioned consumer-less and is not touched. No other scheduling, loop-window, tempo, or signature-sync logic changes.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md` — the plan being executed; read the Summary, iteration `remove-dead-api-surface`, its two commit blueprints, Findings, and Decisions.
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

Code this iteration changes or reads:

- `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts`
- `$APP/src/app/audio/services/Transport/index.ts`
- `$APP/src/app/audio/services/Transport/types.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.test.ts`
- `$APP/src/app/audio/services/Timeline/constants.ts`
- `$APP/src/app/audio/services/Timeline/index.ts`
- `$APP/src/app/audio/services/Timeline/private/makePreRollMeasures.ts` — read-only: confirms `TIMELINE_NUM_PRE_ROLL_MEASURES` stays used via this leaf import.
- `$APP/src/app/audio/services/Timeline/private/makePostRollMeasures.ts` — read-only: confirms post-roll is one hardcoded end measure (`makeMeasures(..., 1, 1, true)`), not driven by the removed constant.
- `$APP/src/app/audio/services/Timeline/createTimelineService.test.ts` — run unchanged; no edits expected.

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
npm run test -- src/app/audio/services/Transport/createTransportService.test.ts src/app/audio/services/Timeline/createTimelineService.test.ts
```

Formatting before verification (from `$APP`), run before each commit step over the files that commit changes:

```bash
npx prettier --write src/app/audio/services/Transport/index.ts src/app/audio/services/Transport/types.ts src/app/audio/services/Transport/createTransportService.ts src/app/audio/services/Transport/createTransportService.test.ts
npx prettier --write src/app/audio/services/Timeline/constants.ts src/app/audio/services/Timeline/index.ts
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint messages in the commit steps below.

## Changes

This iteration deletes dead API surface in two commits: Transport first, Timeline second. Playback behaviour is unchanged.

- Step 1 / 8 — Confirm setup, baseline, and dead-surface inventory
- Step 2 / 8 — Delete `shouldTrigger` and its barrel export
- Step 3 / 8 — Remove `goTo`, `isLooping`, and `onSkip` from the Transport type and factory
- Step 4 / 8 — Apply the minimal `onSkip` test edits
- Step 5 / 8 — Format, run focused tests, run `$APP` `npm run ci`, and run greps (first-commit green state)
- Step 6 / 8 — Commit `remove-dead-transport-api`
- Step 7 / 8 — Remove `TIMELINE_NUM_TRAILING_MEASURES`; format, run `$APP` `npm run ci`, and run greps (second-commit green state)
- Step 8 / 8 — Commit `remove-unused-timeline-constant`

RULE: Execute the commits in the plan's order — `remove-dead-transport-api` first, `remove-unused-timeline-constant` second. Do not remove the Timeline constant before the first commit exists.

## Steps

### Step `1 / 8` — Confirm setup, baseline, and dead-surface inventory

Read every file under `## Mandatory Reading`.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Verify the dead-surface inventory read-only (from `$APP`). Expected hits before any edit:

- `grep -rn "shouldTrigger" src` — only the definition in `src/app/audio/services/Transport/private/shouldTrigger.ts` and the barrel export in `src/app/audio/services/Transport/index.ts`.
- `grep -rn "goTo\|isLooping\|onSkip" src` — only `types.ts`, `createTransportService.ts`, and the two `onSkip` registrations in `createTransportService.test.ts`. No production consumer (`.goTo(`, `.isLooping(`, `.onSkip(`) outside the factory itself.
- `grep -rn "TIMELINE_NUM_TRAILING_MEASURES" src` — only `Timeline/constants.ts` and the `Timeline/index.ts` barrel.
- `grep -rn "skipListeners" src` — only `createTransportService.ts`.

If any production consumer of a symbol being removed appears, REPORT A BLOCKER instead of proceeding — do not improvise a replacement consumer.

Behaviour-preservation constraint for the whole iteration: Tone scheduling, loop-window application, tempo sync, signature sync, and schedule reset behaviour must be identical before and after. `jumpToTime`, `rewind`, `stop`, `start`, the `loop` signal, `setLoopOn`, and `handleLoopStart` (minus the skip notification) stay otherwise unchanged.

### Step `2 / 8` — Delete `shouldTrigger` and its barrel export

- Delete the file `$APP/src/app/audio/services/Transport/private/shouldTrigger.ts` (for example `rm src/app/audio/services/Transport/private/shouldTrigger.ts` from `$APP`). The `private/` directory contains only this file; remove the empty directory too if your tooling leaves one. The scheduler in `createTransportService.ts` never called it — do not add any replacement firing check.
- `$APP/src/app/audio/services/Transport/index.ts` — remove the barrel line `export { shouldTrigger } from './private/shouldTrigger';`. Keep every other export and the `transportService` singleton composition unchanged.

### Step `3 / 8` — Remove `goTo`, `isLooping`, and `onSkip` from the Transport type and factory

In `$APP/src/app/audio/services/Transport/types.ts`, remove exactly three members from `TransportService`:

- `isLooping: Accessor<boolean>;`
- `goTo: (time: FooTime, interrupt?: boolean) => void;`
- `onSkip: (fn: (time: FooTime) => void) => VoidFunction;`

Keep `isPlaying`, `time`, `loopCount`, `syncSoundingSignature`, `soundingTimeline`, `start`, `stop`, `rewind`, `setLoopOn`, `schedule`, and `unschedule` unchanged and in order.

In `$APP/src/app/audio/services/Transport/createTransportService.ts`:

- Delete the `const skipListeners = new Set<(time: FooTime) => void>();` declaration.
- Delete the entire `goTo` function (`function goTo(target: FooTime, interrupt?: boolean): void { ... }`, the wrapper that called `jumpToTime`).
- Delete the entire `onSkip` function (`function onSkip(fn: (time: FooTime) => void): VoidFunction { ... }`).
- In `handleLoopStart`, delete only the skip notification block:

  ```ts
  skipListeners.forEach(listener => {
    listener(loopStartTime);
  });
  ```

  Keep everything else in `handleLoopStart` unchanged, including `setLoopCount(count => count + 1);` immediately before it.

- In the returned service object, remove exactly three entries: `isLooping: () => loop().on,`, `goTo,`, and `onSkip,`. Keep all other entries unchanged and in order.

Do not touch: `jumpToTime` (still called by `rewind` and `stop`), the `loop` signal and `setLoopOn`, `applyLoopWindow`, `tick` quarter-window firing, `processTimeline`, `resetSchedules`, `syncSignature`/`syncSoundingSignature`, or any Tone transport/Draw call. No import should become orphaned by these deletions (`FooTime` stays used); if lint/`tsc` flags an orphaned import, remove only that import and record it in the report.

### Step `4 / 8` — Apply the minimal `onSkip` test edits

In `$APP/src/app/audio/services/Transport/createTransportService.test.ts`, make only the edits required by the `onSkip` removal. Two loop-start cases register `onSkip`; edit both:

Case 1 — `WHEN the loopStart handler fires it resets schedules, pushes the first signature, increments loopCount, and emits skip listeners`:

- Drop `and emits skip listeners` from the title so it ends `...increments loopCount`.
- Delete `const skippedTimes: FooTime[] = [];`.
- Delete the `transportService.onSkip(time => { skippedTimes.push(time); });` registration.
- Delete `expect(skippedTimes).toEqual([{ measure: 0, beat: 0, frame: 0 }]);`.

Case 2 — `WHEN the loop wraps it derives the loop-start time from the first loopStart argument, not the pre-wrap position`:

- Delete `const skippedTimes: FooTime[] = [];`.
- Delete the `transportService.onSkip(time => { skippedTimes.push(time); });` registration.
- Delete `expect(skippedTimes).toEqual([{ measure: 0, beat: 0, frame: 0 }]);`.

Keep unchanged in both cases: the `calls` schedule assertions, the loop-count assertion (`loopCount()` is 1 in case 1), the sounding-signature assertions (`num()`/`div()` are 4/4 in case 1), and the schedule-reset call sequences. No other test changes in this iteration — test consolidation is owned by Plan: Consolidate MVP Test Coverage.

### Step `5 / 8` — Format, run focused tests, run `$APP` `npm run ci`, and run greps (first-commit green state)

From `$APP`:

1. Run the first Prettier command from `## Operating Instructions` over the files changed for the first commit.
2. Run the focused tests from `## Operating Instructions`. They MUST pass.
3. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass; behaviour is unchanged.
4. Production greps (from `$APP`):
   - `grep -rn "shouldTrigger" src` — no matches.
   - `grep -rn "goTo\|isLooping\|onSkip" src` — no matches.
   - `grep -rn "skipListeners" src` — no matches.
   - `grep -rn "TIMELINE_NUM_TRAILING_MEASURES" src` — still matches only `Timeline/constants.ts` and `Timeline/index.ts` (the second commit has not happened yet).
5. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the first-commit files changed: `apps/one/src/app/audio/services/Transport/index.ts`, `types.ts`, `createTransportService.ts`, `createTransportService.test.ts`, and the deleted `apps/one/src/app/audio/services/Transport/private/shouldTrigger.ts`.

### Step `6 / 8` — Commit `remove-dead-transport-api`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `remove-dead-transport-api`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(transport): Remove dead Transport API surface.

- Remove `shouldTrigger` file and barrel export.
- Remove `goTo`, `isLooping`, and test-only `onSkip`.
- Drop `skipListeners` plumbing from loop-start handling.
```

Execute from `$METRO`:

1. Stage only the files created/modified/deleted by the first commit, for example:
   ```bash
   git add apps/one/src/app/audio/services/Transport/index.ts apps/one/src/app/audio/services/Transport/types.ts apps/one/src/app/audio/services/Transport/createTransportService.ts apps/one/src/app/audio/services/Transport/createTransportService.test.ts apps/one/src/app/audio/services/Transport/private/shouldTrigger.ts
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(transport): Remove dead Transport API surface.

   - Remove `shouldTrigger` file and barrel export.
   - Remove `goTo`, `isLooping`, and test-only `onSkip`.
   - Drop `skipListeners` plumbing from loop-start handling.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report, then continue with Step 7. Do not report back yet.

### Step `7 / 8` — Remove `TIMELINE_NUM_TRAILING_MEASURES`; format, run `$APP` `npm run ci`, and run greps (second-commit green state)

- `$APP/src/app/audio/services/Timeline/constants.ts` — remove `export const TIMELINE_NUM_TRAILING_MEASURES = 10;`. Keep `export const TIMELINE_NUM_PRE_ROLL_MEASURES = 4;` unchanged and don't reorder anything else.
- `$APP/src/app/audio/services/Timeline/index.ts` — change the barrel export to `export { TIMELINE_NUM_PRE_ROLL_MEASURES } from './constants';` (remove only `TIMELINE_NUM_TRAILING_MEASURES` from the existing export list).

Do not touch `makePreRollMeasures.ts` (still imports `TIMELINE_NUM_PRE_ROLL_MEASURES` from `../constants`) or `makePostRollMeasures.ts` (post-roll stays the single hardcoded end measure).

From `$APP`:

1. Run the second Prettier command from `## Operating Instructions` over `Timeline/constants.ts` and `Timeline/index.ts`.
2. Run the focused tests from `## Operating Instructions`. They MUST pass.
3. Run the full package verification: `npm run ci`. It MUST pass; behaviour is unchanged.
4. Production greps (from `$APP`):
   - `grep -rn "TIMELINE_NUM_TRAILING_MEASURES" src` — no matches.
   - `grep -rn "TIMELINE_NUM_PRE_ROLL_MEASURES" src` — still matches `Timeline/constants.ts`, `Timeline/index.ts`, and `Timeline/private/makePreRollMeasures.ts`.
   - `grep -rn "shouldTrigger\|goTo\|isLooping\|onSkip" src` — still no matches.
5. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the two Timeline files changed since the first commit.

### Step `8 / 8` — Commit `remove-unused-timeline-constant`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `remove-unused-timeline-constant`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(timeline): Remove unused `TIMELINE_NUM_TRAILING_MEASURES`.

- Keep `TIMELINE_NUM_PRE_ROLL_MEASURES`; post-roll stays one end measure.
```

Execute from `$METRO`:

1. Stage only the files created/modified by the second commit, for example:
   ```bash
   git add apps/one/src/app/audio/services/Timeline/constants.ts apps/one/src/app/audio/services/Timeline/index.ts
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(timeline): Remove unused `TIMELINE_NUM_TRAILING_MEASURES`.

   - Keep `TIMELINE_NUM_PRE_ROLL_MEASURES`; post-roll stays one end measure.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly two local commits were created on `$METRO` branch `main`, in the plan's order (`remove-dead-transport-api`, then `remove-unused-timeline-constant`), with the exact commit messages, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes after each commit, with the exact commands and counts recorded in the report.
- Verify the production greps: no `shouldTrigger`, `goTo`, `isLooping`, `onSkip`, `skipListeners`, or `TIMELINE_NUM_TRAILING_MEASURES` hits in `$APP/src`; `TIMELINE_NUM_PRE_ROLL_MEASURES` still present in the constant, barrel, and `makePreRollMeasures.ts`.
- Verify the two edited loop-start test cases pass with their loop-count, sounding-signature, and schedule-reset assertions unchanged.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/remove-dead-api-surface__report.md` with changed files, test evidence, both commit hashes, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
