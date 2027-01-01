# Instructions: `align-knowledge-with-refactored-surface`

**Plan:** `refactor-mvp-structure`

**Iteration Id:** `align-knowledge-with-refactored-surface`

**Plan file:** `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/align-knowledge-with-refactored-surface__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `align-knowledge-with-refactored-surface`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `align-knowledge-with-refactored-surface`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the `$APP` knowledge describe the post-refactor surface and record the sanctioned/deferred seams accurately: rename the `--beats` references to `--__beats`, remove the stale `AudioProof` references (no such component exists in `src`), update the D1 deferral destination now that this plan does not take the wiring remedy, and correct the D4 loop-window call-site description to match the code.

This is iteration 3 of the 3-iteration plan **Refactor MVP Structure**, and it depends on `remove-dead-api-surface` and `rename-beats-custom-property` (both already committed). Documentation only — no code changes. No debt item is retired by this plan: D1 and D4 remain open by decision, with their descriptions corrected. Final knowledge consolidation is owned by Plan: Update MVP Knowledge; do not rewrite beyond the changes listed here.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md` — the plan being executed; read the Summary, iteration `align-knowledge-with-refactored-surface`, its commit blueprint, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-knowledge/art/index.md`

Knowledge this iteration changes or verifies:

- `$APP/knowledge/design/components.md`
- `$APP/knowledge/design/ux-mvp.md`
- `$APP/knowledge/adr/tonejs.md`
- `$APP/knowledge/design/workarounds-and-technical-debt.md`
- `$APP/knowledge/design/musical-service-layer.md` — verify-only (Step 6); no edit expected.
- `$APP/knowledge/design/overview.md` — verify-only (Step 6); no edit expected.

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

Formatting before verification (from `$APP`):

```bash
npx prettier --write knowledge/design/components.md knowledge/design/ux-mvp.md knowledge/adr/tonejs.md knowledge/design/workarounds-and-technical-debt.md
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration aligns four knowledge files with the refactored surface and verifies two more need no edit. No code changes.

- Step 1 / 8 — Confirm setup, dependency gate, and baseline
- Step 2 / 8 — Rename `--beats` in the BeatSpaces component entry
- Step 3 / 8 — Rename `--beats` in the Flash sizing line
- Step 4 / 8 — Remove the stale `AudioProof` references from the Tone.js ADR
- Step 5 / 8 — Correct the D1 deferral destination and the D4 loop-window call sites
- Step 6 / 8 — Verify `musical-service-layer.md` and `overview.md` need no edit
- Step 7 / 8 — Format, run `$APP` `npm run ci`, and run greps
- Step 8 / 8 — Commit `align-knowledge-with-refactored-surface`

## Steps

### Step `1 / 8` — Confirm setup, dependency gate, and baseline

Read every file under `## Mandatory Reading`.

Dependency gate: iterations `remove-dead-api-surface` and `rename-beats-custom-property` must already be committed in `$METRO`. Verify read-only (from `$APP`):

- `grep -rn "shouldTrigger\|goTo\|isLooping\|onSkip\|TIMELINE_NUM_TRAILING_MEASURES" src` — no matches.
- `grep -rn -- '--beats' src` — no matches; `grep -rn -- '--__beats' src` matches only the Flash producer, stylesheet, and focused test.

If that state is absent, REPORT A BLOCKER instead of proceeding.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. Do not modify anything outside `$APP/knowledge` in the `$METRO` repository for this iteration, and do not modify any code (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Behaviour-preservation constraint for the whole iteration: this is documentation only. `npm run ci` must stay green with unchanged test outcomes, and no file under `$APP/src` may change.

### Step `2 / 8` — Rename `--beats` in the BeatSpaces component entry

In `$APP/knowledge/design/components.md`, in the **BeatSpaces** entry's **Relationships** paragraph, change `` `--beats` `` to `` `--__beats` ``:

- Before: `and the `--beats` custom property used to size the numbers.`
- After: `and the `--__beats` custom property used to size the numbers.`

Make no other change to this file in this step; all other prose stays as-is.

### Step `3 / 8` — Rename `--beats` in the Flash sizing line

In `$APP/knowledge/design/ux-mvp.md`, in the Flash Visualisation sizing bullet, change `` `var(--beats, 4)` `` to `` `var(--__beats, 4)` ``:

- Before: `` sized with `clamp(1rem, calc(70vmin / var(--beats, 4)), 10rem)` ``
- After: `` sized with `clamp(1rem, calc(70vmin / var(--__beats, 4)), 10rem)` ``

Make no other change to this file.

### Step `4 / 8` — Remove the stale `AudioProof` references from the Tone.js ADR

In `$APP/knowledge/adr/tonejs.md` (there is no `AudioProof` component in `$APP/src` — zero hits; both references are stale):

- **Context** paragraph: remove the sentence "The application also contains an `AudioProof` control, but that control is separate from `metronomeService`." — i.e. replace:

  > Metro One has a Tone.js-based playback service layer with deterministic tests for audio readiness, service state, scheduling, sample selection, and metronome lifecycle. The application also contains an `AudioProof` control, but that control is separate from `metronomeService`.

  with:

  > Metro One has a Tone.js-based playback service layer with deterministic tests for audio readiness, service state, scheduling, sample selection, and metronome lifecycle.

- **Consequences** list: delete the entire bullet ``- `AudioProof` starts Tone and a short oscillator as a separate audio proof; it does not invoke `metronomeService`.``.

Make no other ADR change: do not rewrite the Decision, the superseded-status note, or the closing links. Final ADR completion is owned by Plan: Update MVP Knowledge.

### Step `5 / 8` — Correct the D1 deferral destination and the D4 loop-window call sites

In `$APP/knowledge/design/workarounds-and-technical-debt.md`, make exactly two replacements. Leave every workaround (W1–W9) and debt items D2, D3, and D5 unchanged; D1 and D4 stay open items.

D1 (import-time seeding bullet) — replace the deferral clause:

- Before: `Its remedy — explicit entry-point graph construction and Tone transport injection into \`createTransportService\` — is deferred to Plan: Refactor MVP Structure / library extraction, not an open defect of this plan.`
- After: `Its remedy — explicit entry-point graph construction and Tone transport injection into \`createTransportService\` — remains deferred to library extraction / post-MVP entry-point construction, not an open defect of this plan.`

Keep the rest of the D1 bullet unchanged (the sanctioned MVP composition, seed order, and sanctioned Tone access points). This records that Plan: Refactor MVP Structure does **not** take the wiring remedy, by decision.

D4 (loop-window bullet) — replace the call-site description:

- Before: `The window is applied at \`start()\`, at \`jumpToTime\` refreshes, and by an effect keyed on \`loopCount\`.`
- After: `The window is applied at \`start()\` and by an effect keyed on \`loopCount\` (\`jumpToTime\` refreshes the sounding snapshot without applying the window).`

Keep the remainder of the D4 bullet (`Correct today, but the coupling is indirect; a single explicit \`applyLoopWindow\` call site at each sync boundary would be clearer.`) unchanged. This matches the code: `applyLoopWindow`is called only from`start()`and the`loopCount`effect, while`jumpToTime` refreshes the sounding snapshot and signature without applying the window.

### Step `6 / 8` — Verify `musical-service-layer.md` and `overview.md` need no edit

Read-only verification (from `$APP`):

```bash
grep -n "shouldTrigger\|goTo\|isLooping\|onSkip\|TIMELINE_NUM_TRAILING_MEASURES\|AudioProof" knowledge/design/musical-service-layer.md knowledge/design/overview.md
grep -n -- '--beats' knowledge/design/musical-service-layer.md knowledge/design/overview.md
```

Expected: no matches in either file (the sanctioned `CurrentMeasure` entries stay as-is). If either grep returns a hit, REPORT A BLOCKER with the hit rather than editing these files — editing them is outside this iteration's planned changes.

### Step `7 / 8` — Format, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over the four changed knowledge files.
2. Run the full package verification: `npm run ci` (prettier check, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass; behaviour is unchanged (documentation only).
3. Knowledge greps (from `$APP`):
   - `grep -rn "AudioProof" knowledge` — no matches.
   - `grep -rn -- '--beats' knowledge` — no matches. (The `--` separator stops grep treating the pattern as an option; `--__beats` does not match the exact `--beats` pattern.)
   - `grep -rn -- '--__beats' knowledge` — matches only `knowledge/design/components.md` and `knowledge/design/ux-mvp.md`.
   - `grep -n "Refactor MVP Structure" knowledge/design/workarounds-and-technical-debt.md` — no matches (the D1 bullet no longer claims the remedy is deferred to this plan).
   - `grep -n "jumpToTime" knowledge/design/workarounds-and-technical-debt.md` — the D4 bullet states it refreshes the sounding snapshot without applying the window.
   - `grep -rn "shouldTrigger\|goTo\|isLooping\|onSkip\|TIMELINE_NUM_TRAILING_MEASURES" knowledge` — no matches in the aligned files.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the four knowledge files changed: `apps/one/knowledge/design/components.md`, `apps/one/knowledge/design/ux-mvp.md`, `apps/one/knowledge/adr/tonejs.md`, and `apps/one/knowledge/design/workarounds-and-technical-debt.md`. No `$APP/src` file may appear.

### Step `8 / 8` — Commit `align-knowledge-with-refactored-surface`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `align-knowledge-with-refactored-surface`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Align knowledge with refactored MVP surface.

- Rename `--beats` references to `--__beats` in component and UX design.
- Remove stale `AudioProof` references from Tone.js ADR.
- Point D1 remedy deferral beyond this plan; correct D4 call sites.
```

Execute from `$METRO`:

1. Stage only the files created/modified by this iteration, for example:
   ```bash
   git add apps/one/knowledge/design/components.md apps/one/knowledge/design/ux-mvp.md apps/one/knowledge/adr/tonejs.md apps/one/knowledge/design/workarounds-and-technical-debt.md
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   docs(metro-one): Align knowledge with refactored MVP surface.

   - Rename `--beats` references to `--__beats` in component and UX design.
   - Remove stale `AudioProof` references from Tone.js ADR.
   - Point D1 remedy deferral beyond this plan; correct D4 call sites.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, with the exact commands and counts recorded in the report.
- Verify the knowledge greps: no `AudioProof` or exact-`--beats` hits in `$APP/knowledge`; `--__beats` only in `components.md` and `ux-mvp.md`; the D1 bullet no longer mentions Plan: Refactor MVP Structure; the D4 bullet names only `start()` and the `loopCount` effect as window call sites.
- Verify only the four planned knowledge files changed in `$METRO` and no code under `$APP/src` changed.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/instructions/align-knowledge-with-refactored-surface__report.md` with changed files, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
