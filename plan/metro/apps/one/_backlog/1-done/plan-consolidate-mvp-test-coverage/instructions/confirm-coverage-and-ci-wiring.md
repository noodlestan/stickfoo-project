# Instructions: `confirm-coverage-and-ci-wiring`

**Plan:** `consolidate-mvp-test-coverage`

**Iteration Id:** `confirm-coverage-and-ci-wiring`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/confirm-coverage-and-ci-wiring__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `confirm-coverage-and-ci-wiring`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per commit's files, the exact verification evidence for BOTH commits (including the root `$METRO` `npm run ci` run and its Turbo package line, and the coverage-report check showing no `types.ts` rows), both commit hashes in order with exact messages, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `confirm-coverage-and-ci-wiring`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make coverage reporting honest about what it measures, verify that the repository CI command and pre-commit hook exercise the whole MVP surface, and align the testing knowledge with the consolidated suite — in exactly two `NOPUSH` commits from `$METRO`, executed in this order: first `exclude-types-from-coverage` (configs), then `document-test-coverage-surface` (docs). Do not swap them.

The wiring already works (plan Findings, audit-verified): `$APP` `ci` = lint + build + `test:ci` (Vitest v8 coverage); `$METRO` root `ci` = root Prettier + `turbo run ci` over the sole workspace package `@stickfoo/metro-one`; lefthook pre-commit runs the root `ci`. The only defect is presentational: type-only `types.ts` files are measured at `0%`, diluting the summary. This iteration excludes exactly those files, keeps every executable barrel `index.ts` and the partially covered `deferDetachedDialogShow.ts` workaround visible, adds no thresholds and no reporter change, verifies root CI and the hook by reading/running them (no wiring edits), and documents the final helper/seam/coverage surface in `$APP/knowledge/design/testing-and-mocking.md`.

This is iteration 3 of 3 in **Consolidate MVP Test Coverage**; it depends on iterations 1 and 2 having landed (the knowledge describes the final helper and seam-case surface, including the final test count).

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md` — read the Summary, iteration `confirm-coverage-and-ci-wiring`, both commit blueprints and their green-state conditions, Findings, and Decisions.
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

Code and configuration this iteration changes or verifies (under `$APP/` or `$METRO/` as prefixed):

- `$APP/vite.config.ts` — the ONLY file in commit 1; coverage config at `:23-35`.
- `$METRO/package.json` — verify-only: root `ci` (`:49`) = `ci:root` + `turbo run ci`; workspaces `apps/*`, `libs/*` (`:35-38`).
- `$METRO/turbo.json` — verify-only: Turbo `ci` task `cache: false`, `dependsOn: ["^ci"]` (`:15-18`).
- `$METRO/lefthook.yml` — verify-only: pre-commit `0-clean`, `1-peer`, `2-ci` running root `npm run ci` (`:11-12`).
- `$APP/package.json` — verify-only: `test:ci` = `vitest run --coverage` (`:43`), `ci` = lint + build + `test:ci` (`:45`).
- `$APP/knowledge/design/testing-and-mocking.md` — the ONLY file in commit 2; `## Test Shape` and `## The Transport Double` are updated, `## Contract Pins Worth Keeping` and `## Known Fidelity Limits` stay byte-identical.
- `$APP/src/app/audio/services/CurrentMeasure/index.ts` — read-only: executable barrel whose singleton composition at `:8` is legitimately uncovered and MUST stay in coverage.
- `$APP/src/app/settings/deferDetachedDialogShow.ts` — read-only: temporary upstream workaround (`:3`) that MUST stay included despite partial coverage.
- `$APP/src/index.tsx` — read-only: entry bootstrap (renders `App` at `:13`); stays outside coverage `include` by design.
- `$METRO/.gitignore` — read-only: `**/coverage` (`:51`) confirms coverage output stays gitignored.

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

From `$APP` (commit 1 and commit 2):

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

From `$METRO` root (commit 2 green state, and the wiring verification in Step 1):

```bash
npm run ci # root Prettier + turbo run ci over @stickfoo/metro-one.
```

Coverage evidence (from `$APP`, after a `test:ci` run inside `npm run ci`): inspect the generated report under `$APP/coverage/` (default output directory; gitignored). The checks in Step 2 name the exact greps.

Formatting before verification (from `$APP`), run before each commit step over the files that commit changes:

```bash
npx prettier --write vite.config.ts
npx prettier --write knowledge/design/testing-and-mocking.md
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint messages in the commit steps below.

## Changes

Two commits, in plan order — configs first, docs second. No production code, no test code, no wiring edits.

- Step 1 / 7 — Confirm iterations 1–2 are in place; baseline green; verify CI/hook wiring read-only
- Step 2 / 7 — Exclude type-only `types.ts` from coverage in `vite.config.ts`; verify `$APP` `ci` and the coverage report
- Step 3 / 7 — Commit `exclude-types-from-coverage` (`NOPUSH`, from `$METRO`)
- Step 4 / 7 — Update `testing-and-mocking.md` Test Shape and Transport Double sections
- Step 5 / 7 — Format, run `$APP` `npm run ci` and root `$METRO` `npm run ci`; verify docs match config
- Step 6 / 7 — Commit `document-test-coverage-surface` (`NOPUSH`, from `$METRO`)
- Step 7 / 7 — Final whole-iteration verification (both commits, order, nothing pushed)

RULE: Execute `exclude-types-from-coverage` BEFORE `document-test-coverage-surface`. The documentation describes the coverage config after commit 1; documenting first would describe a config that does not exist yet.

## Steps

### Step `1 / 7` — Confirm iterations 1–2 are in place; baseline green; verify CI/hook wiring read-only

Read every file under `## Mandatory Reading`.

Preconditions (from `$APP`): iteration 1 helpers exist (`ls src/test/helpers/transport/resetTransportMock.ts src/test/helpers/browser/renderApplication.tsx`) and iteration 2's seam cases exist (`grep -n "loopEnd.*103:0:0\|loopEnd.*102:0:0" src/app/screens/VisualizationScreen.test.tsx` hits). Baseline from `$APP`: `npm run ci` green with **191 runtime tests in 17 files** (191 − 1 subset + 1 new beat-unit case). If either prior iteration is missing or the baseline is red, record the exact output and REPORT A BLOCKER.

Verify the wiring read-only (no edits expected in any of these files):

- `$METRO/package.json:49` — `"ci": "npm run ci:root && turbo run ci"` with `ci:root` = root Prettier lint (`:48`); workspaces `apps/*` + `libs/*`.
- `$METRO/turbo.json:15-18` — the `ci` task: `"cache": false`, `"dependsOn": ["^ci"]`.
- `$APP/package.json:45` — `"ci": "npm run lint && npm run build && npm run test:ci"`; `:43` — `"test:ci": "vitest run --coverage"`; `:38` — lint is Prettier check + ESLint + `tsc --noEmit`.
- `$METRO/lefthook.yml:11-12` — pre-commit step `2-ci` runs `npm run ci` at the root, after `0-clean` and `1-peer`.
- `$APP/vite.config.ts:23-35` — `test.coverage.include` is `src/app.tsx`, `src/app/**/*.ts`, `src/app/**/*.tsx`, `src/providers/**/*.ts`, `src/providers/**/*.tsx`; `exclude` is test files plus `src/test/**`; no `thresholds`, no `reporter` keys.

If any of these facts differ from the plan (for example the root `ci` script no longer delegates to Turbo, or a threshold/reporter has appeared), STOP and REPORT A BLOCKER with the differing lines as evidence. Do not change wiring silently in this iteration.

### Step `2 / 7` — Exclude type-only `types.ts` from coverage in `vite.config.ts`

In `$APP/vite.config.ts`, inside `test.coverage.exclude` (currently line 33: `exclude: ['src/**/*.test.ts', 'src/**/*.test.tsx', 'src/test/**']`), add `'src/**/types.ts'` so the array reads exactly:

```ts
exclude: ['src/**/*.test.ts', 'src/**/*.test.tsx', 'src/test/**', 'src/**/types.ts'],
```

Change nothing else in the file: the `include` list stays byte-identical (`src/app.tsx` stays included; `src/index.tsx` stays outside by design), every barrel `index.ts` stays included, no `thresholds` key is added, no `reporter`/`reportsDirectory` change (coverage keeps writing the default `$APP/coverage/` directory, gitignored via `$METRO/.gitignore` `**/coverage`).

Then verify (from `$APP`):

1. `npx prettier --write vite.config.ts`.
2. `npm run ci` — MUST pass, with the same runtime test count as before this commit (191).
3. Coverage-report check (from `$APP`, after the `test:ci` run above):
   - `grep -c "types\.ts" coverage/coverage-final.json` — expect `0` (no `types.ts` rows in the machine-readable report). If your run produced no `coverage-final.json`, use the `test:ci` text table from the `npm run ci` output instead: no `types.ts` file rows at all. Record which evidence you used.
   - `grep -c "CurrentMeasure/index\.ts" coverage/coverage-final.json` — expect at least `1` (executable barrel singleton composition stays measured, even where uncovered).
   - `grep -c "deferDetachedDialogShow\.ts" coverage/coverage-final.json` — expect at least `1` (the partial workaround stays included).
   - `grep -n "thresholds" vite.config.ts` — no matches.
4. From `$METRO`: `git diff --name-only` shows ONLY `apps/one/vite.config.ts` changed.

### Step `3 / 7` — Commit `exclude-types-from-coverage`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `exclude-types-from-coverage`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
configs(metro-one): Exclude type-only files from coverage reporting.

- Add `src/**/types.ts` to the coverage excludes in `vite.config.ts`.
```

Execute from `$METRO`:

1. Stage only the one changed file: `git add apps/one/vite.config.ts`
2. Commit with the exact message preserving line breaks:

   ```bash
   git commit -F - <<'EOF'
   configs(metro-one): Exclude type-only files from coverage reporting.

   - Add `src/**/types.ts` to the coverage excludes in `vite.config.ts`.
   EOF
   ```

3. Do NOT run `git push`.
4. Record the resulting commit hash in the report, then continue with Step 4. Do not report back yet.

### Step `4 / 7` — Update `testing-and-mocking.md` Test Shape and Transport Double sections

Edit ONLY `$APP/knowledge/design/testing-and-mocking.md`, ONLY the `## Test Shape` section (lines 5–10) and the `## The Transport Double` section (lines 12–19). Keep `## Contract Pins Worth Keeping` (from line 21) and `## Known Fidelity Limits` byte-identical — do not touch them even to reword.

In `## Test Shape`:

- Keep the pure-unit and service-test bullets as they are.
- Rewrite the screen/app bullet so it states the consolidated shape: screen/app tests drive the real service graph over the transport double using the **shared drivers under `$APP/src/test/helpers/`** — transport reset/repeat/loop-start/tick/refresh drivers (`src/test/helpers/transport/`), timeline fixtures (`makeMeasureFixture`/`makeTimelineFixture`), the recording-sampler factory (`createRecordingSamplerDoubleClass`), and browser/DOM helpers (`flushAsync`, `renderApplication`, `findLabelledControl`, `findButtonByAccessibleName`, `setInputValue`/`setSelectValue` under `src/test/helpers/browser/`) — while each suite keeps its local `vi.mock('tone')` factory. State the driving semantics that must not be lost: repeat lookup is first-match in the Transport/Metronome suites and last-match in the screen suite, and the screen suite's `beforeEach` deliberately does not reset the BPM mock or the singleton's scheduled repeats. State that the screen suite pins the Settings UI seam: stopped dialog edits (Beats per measure and Beat unit) through Start (no flash-back, new `loopEnd`), a playing dialog edit queued until the `loopStart` wrap, and a dialog tempo edit reaching `transportBpmMock`.
- Rewrite the verification bullet so it states: verification is `npm run ci` from `$APP` (Prettier check, ESLint, `tsc --noEmit`, build, full Vitest suite with coverage; **no coverage thresholds configured**); the suite currently runs **191 runtime tests across 17 files** (record the count you observed in Step 1/2 — if your observed count differs, use the observed count and flag it in the report); root `npm run ci` at `$METRO` runs root Prettier plus `turbo run ci` over the sole workspace package `@stickfoo/metro-one`, and the lefthook pre-commit hook runs that same root command.

In `## The Transport Double`:

- Keep the existing description of `transportMock`/`ToneSamplerDouble` (it remains accurate) and the sentence about driving time via `transportMock.position`/`transportTicksMock` and invoking captured repeat/`loopStart` callbacks with Tone-style arguments; extend that driving description to name the shared helpers (`resetTransportMock`, `getRepeatCallback`/`tickAt`/`refreshAt`/`getLoopStartHandler`, the timeline fixtures, and the recording-sampler factory) rather than per-suite local drivers.
- Add the coverage facts, matching `vite.config.ts` after commit 1 exactly:
  - `include`: `src/app.tsx`, `src/app/**`, `src/providers/**`.
  - `exclude`: test files (`src/**/*.test.ts`, `src/**/*.test.tsx`), `src/test/**`, and **`src/**/types.ts`** (type-only files, excluded because they previously reported a meaningless `0%`).
  - Executable barrels (`index.ts`) stay **included** even where singleton-composition lines are uncovered (example: `CurrentMeasure/index.ts` line 8) — that uncovered composition is visible by design, not excluded.
  - `src/index.tsx` (entry bootstrap) stays **outside** `include` by design; `App` composition is tested via `app.test.tsx`. All test helpers under `src/test/**` are unmeasured.
  - `deferDetachedDialogShow.ts` stays **intentionally included** despite its partial coverage: it is a temporary upstream workaround whose detached-dialog retry needs real dialog-connection timing, and it leaves with the upstream fix rather than being hidden to raise the percentage.
  - **No coverage thresholds are configured** (none in `vite.config.ts`), and coverage output goes to the default `$APP/coverage/` directory (gitignored).

Do not add sections, do not rename headings, and do not mention `getDrawMock` (removed in iteration 1) anywhere in the updated text.

### Step `5 / 7` — Format, run `$APP` and root verification; verify docs match config

From `$APP`:

1. `npx prettier --write knowledge/design/testing-and-mocking.md`.
2. `npm run ci` — MUST pass (documentation-only change; same 191-test count).
3. Docs-vs-config check: `grep -n "types.ts\|thresholds\|deferDetachedDialogShow\|src/index.tsx" knowledge/design/testing-and-mocking.md vite.config.ts` — confirm every coverage statement in the doc matches the committed `vite.config.ts` (include/exclude lists, no thresholds, barrel and workaround inclusion, entry exclusion). Confirm `git diff` for this file touches only the Test Shape and Transport Double sections: `git diff --unified=0 -- apps/one/knowledge/design/testing-and-mocking.md` (from `$METRO`) shows no hunks at or after `## Contract Pins Worth Keeping`.

From `$METRO` root:

4. `npm run ci` — MUST pass. Turbo reports exactly one package in scope, `@stickfoo/metro-one`, successful, with the `ci` task non-cached (`cache: false`). Record the Turbo package/summary line and the total time as evidence. If root CI fails, STOP and REPORT A BLOCKER with the failing output — do not edit wiring to make it pass.
5. `git diff --name-only` (since commit 1) shows ONLY `apps/one/knowledge/design/testing-and-mocking.md` changed.

### Step `6 / 7` — Commit `document-test-coverage-surface`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `document-test-coverage-surface`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Document consolidated test helpers and coverage surface.

- Record helper locations, seam cases, and coverage inclusions/exclusions.
- State that no coverage thresholds are configured and root `npm run ci` exercises the MVP.
```

Execute from `$METRO`:

1. Stage only the one changed file: `git add apps/one/knowledge/design/testing-and-mocking.md`
2. Commit with the exact message preserving line breaks:

   ```bash
   git commit -F - <<'EOF'
   docs(metro-one): Document consolidated test helpers and coverage surface.

   - Record helper locations, seam cases, and coverage inclusions/exclusions.
   - State that no coverage thresholds are configured and root `npm run ci` exercises the MVP.
   EOF
   ```

3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

### Step `7 / 7` — Final whole-iteration verification

From `$METRO`:

- `git log --oneline -3` — the top two commits are `exclude-types-from-coverage` then `document-test-coverage-surface`, in that order, with the exact blueprint messages (`git log -2 --format=%B` to verify bodies).
- `git status --porcelain` — clean apart from the report file yet to be written under `$PROJECT`; nothing pushed (`git status -sb` shows the branch ahead, not pushed).
- Confirm no other file changed in either commit: `git show --stat --format= HEAD~1` shows only `apps/one/vite.config.ts`; `git show --stat --format= HEAD` shows only `apps/one/knowledge/design/testing-and-mocking.md`.

## Final Verification

- Verify that exactly two local commits were created in `$METRO` on branch `main`, in plan order (`exclude-types-from-coverage`, then `document-test-coverage-surface`), with the exact blueprint messages, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes after each commit (same 191-test count), the coverage report contains no `types.ts` rows while barrel `index.ts` (`CurrentMeasure/index.ts`) and `deferDetachedDialogShow.ts` rows remain, and no thresholds are configured.
- Verify root `$METRO` `npm run ci` passes with Turbo reporting the single `@stickfoo/metro-one` package successful, and that `$METRO/package.json`, `$METRO/turbo.json`, and `$METRO/lefthook.yml` were verified but not edited.
- Verify `$APP/knowledge/design/testing-and-mocking.md` no longer describes per-suite local drivers as the shape, its include/exclude and no-thresholds statements match `vite.config.ts` after commit 1, and its Contract Pins / Known Fidelity Limits sections are unchanged.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/confirm-coverage-and-ci-wiring__report.md` with both commits' evidence and hashes, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
