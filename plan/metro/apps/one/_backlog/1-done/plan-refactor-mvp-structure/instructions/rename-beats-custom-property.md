# Instructions: `rename-beats-custom-property`

**Plan:** `refactor-mvp-structure`

**Iteration Id:** `rename-beats-custom-property`

**Plan file:** `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/rename-beats-custom-property__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `rename-beats-custom-property`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `rename-beats-custom-property`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Align the internal BeatSpaces custom property with the SCSS conventions-required `--__` prefix, per the milestone follow-up: rename `--beats` to `--__beats` in the producer, the stylesheet consumer, and the focused test assertion together, so the rendered beat-number sizing is unchanged.

This is iteration 2 of the 3-iteration plan **Refactor MVP Structure**. It has no dependencies. The rename is purely nominal: the same beat count flows from `BeatSpaces` (`beatsPerMeasure`) into the same `clamp(1rem, calc(70vmin / var(...)), 10rem)` sizing, only under the `--__beats` name. Knowledge references to `--beats` are owned by iteration `align-knowledge-with-refactored-surface`, not this one.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md` — the plan being executed; read the Summary, iteration `rename-beats-custom-property`, its commit blueprint, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-scss/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-solidjs/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

Code this iteration changes:

- `$APP/src/app/flash/BeatSpaces.tsx`
- `$APP/src/app/flash/BeatSpaces.module.scss`
- `$APP/src/app/flash/BeatSpaces.test.tsx`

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

Focused test for this iteration (from `$APP`):

```bash
npm run test -- src/app/flash/BeatSpaces.test.tsx
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/flash/BeatSpaces.tsx src/app/flash/BeatSpaces.module.scss src/app/flash/BeatSpaces.test.tsx
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration renames one CSS custom property in its producer, stylesheet consumer, and focused test. Rendered sizing is unchanged.

- Step 1 / 6 — Confirm setup, baseline, and `--beats` inventory
- Step 2 / 6 — Rename the custom property in the `BeatSpaces` producer
- Step 3 / 6 — Rename the custom property in the stylesheet consumer
- Step 4 / 6 — Update the focused test title and assertion
- Step 5 / 6 — Format, run the focused test, run `$APP` `npm run ci`, and run greps
- Step 6 / 6 — Commit `rename-beats-custom-property`

## Steps

### Step `1 / 6` — Confirm setup, baseline, and `--beats` inventory

Read every file under `## Mandatory Reading`.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Verify the inventory read-only (from `$APP`). Expected hits for the exact `--beats` property before any edit — `grep -rn -- '--beats' src` returns exactly four hits, all in the Flash surface:

- `src/app/flash/BeatSpaces.tsx` — the `style` object key `'--beats'`.
- `src/app/flash/BeatSpaces.module.scss` — `var(--beats, 4)` in the `-Space` font-size.
- `src/app/flash/BeatSpaces.test.tsx` — the case title (`...as a --beats custom property`) and `getPropertyValue('--beats')`.

If any other `$APP/src` hit for the exact `--beats` property appears, REPORT A BLOCKER instead of proceeding — do not rename unlisted consumers. Knowledge hits under `$APP/knowledge` are expected and owned by iteration `align-knowledge-with-refactored-surface`; do not edit knowledge files in this iteration.

Behaviour-preservation constraint for the whole iteration: the beat count passed to the custom property (`props.beatsPerMeasure`) and the `4` fallback / `clamp(...)` sizing formula stay identical; only the property name changes.

### Step `2 / 6` — Rename the custom property in the `BeatSpaces` producer

In `$APP/src/app/flash/BeatSpaces.tsx`, in the rendered list's `style` object, change the key `'--beats'` to `'--__beats'`:

```tsx
<ol class={styles.BeatSpaces} aria-label="Beats" style={{ '--__beats': props.beatsPerMeasure }}>
```

Keep the same style-object shape, the same value (`props.beatsPerMeasure`), and the component structure (`BeatSpacesProps`, `getBeatState`, `beatNumbers`, `For` rendering) unchanged. Do not rename any other identifier.

### Step `3 / 6` — Rename the custom property in the stylesheet consumer

In `$APP/src/app/flash/BeatSpaces.module.scss`, in the `.-Space` rule, change `var(--beats, 4)` to `var(--__beats, 4)`:

```scss
font-size: clamp(1rem, calc(70vmin / var(--__beats, 4)), 10rem);
```

Keep the fallback (`4`), the `clamp(...)` formula, and every other declaration unchanged.

### Step `4 / 6` — Update the focused test title and assertion

In `$APP/src/app/flash/BeatSpaces.test.tsx`, update only the custom-property case:

- Title: `WHEN beats are rendered the list exposes the beat count as a --beats custom property` becomes `WHEN beats are rendered the list exposes the beat count as a --__beats custom property`.
- Assertion: `expect(list?.style.getPropertyValue('--beats')).toBe('12');` becomes `expect(list?.style.getPropertyValue('--__beats')).toBe('12');`.

Expectations otherwise unchanged: the case still renders 12 beats and still asserts `aria-label="Beats"` and the `'12'` value. No other test case changes.

### Step `5 / 6` — Format, run the focused test, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over the three changed files.
2. Run the focused test from `## Operating Instructions`. It MUST pass, including the renamed custom-property case.
3. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass; behaviour is unchanged.
4. Production greps (from `$APP`):
   - `grep -rn -- '--beats' src` — no matches. (The `--` separator stops grep treating the pattern as an option; `--__beats` does not match the exact `--beats` pattern.)
   - `grep -rn -- '--__beats' src` — matches only `src/app/flash/BeatSpaces.tsx`, `src/app/flash/BeatSpaces.module.scss`, and `src/app/flash/BeatSpaces.test.tsx` (two hits in the test: title and assertion).
5. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the three Flash files changed in `$METRO`.

### Step `6 / 6` — Commit `rename-beats-custom-property`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `rename-beats-custom-property`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
rename(flash): Rename `--beats` custom property to `--__beats`.

- Set `--__beats` in `BeatSpaces` and consume it in `BeatSpaces.module.scss`.
- Update the beat-count custom-property assertion in `BeatSpaces.test.tsx`.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/src/app/flash/BeatSpaces.tsx apps/one/src/app/flash/BeatSpaces.module.scss apps/one/src/app/flash/BeatSpaces.test.tsx
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   rename(flash): Rename `--beats` custom property to `--__beats`.

   - Set `--__beats` in `BeatSpaces` and consume it in `BeatSpaces.module.scss`.
   - Update the beat-count custom-property assertion in `BeatSpaces.test.tsx`.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, with the exact commands and counts recorded in the report.
- Verify the production greps: no exact `--beats` hits in `$APP/src`; `--__beats` occurs only in `BeatSpaces.tsx`, `BeatSpaces.module.scss`, and `BeatSpaces.test.tsx`.
- Verify `BeatSpaces.test.tsx` passes unchanged apart from the renamed title/assertion — expectations (`'12'`, beat states, numbering) identical.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/rename-beats-custom-property__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
