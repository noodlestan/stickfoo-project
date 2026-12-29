# Instructions: `style-beat-states`

**Plan:** `render-beat-state`

**Iteration Id:** `style-beat-states`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-render-beat-state/instructions/style-beat-states__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `style-beat-states`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                   |
| ------------ | ------------------------------------------------ | ----------------------------------------- |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and conventions context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge. |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.          |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package to change.  |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `style-beat-states`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Apply the MVP beat states to the Flash beat spaces: the current beat is white, previous beats are gray, upcoming beats are black, and every beat number is centred, bold, red, and as large as practical. The component stays presentational; the live beat is supplied through props.

## Mandatory Reading

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`
- Conventions: SCSS — `$METRO/node_modules/@noodlestan/conventions-scss/art/index.md`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- **Writing Commit Message:** Use the commit message blueprint in the Steps section and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

---

## Changes

- Step 1 / 4 — Derive and expose the beat state from `currentBeat`.
- Step 2 / 4 — Style the current, previous, and upcoming states.
- Step 3 / 4 — Add focused state-mapping tests.
- Step 4 / 4 — Commit `style-beat-states`.

## Steps

### Step `1 / 4` — Derive and expose the beat state from `currentBeat`

Edit `$APP/src/app/flash/BeatSpaces.tsx`:

```tsx
export type BeatState = 'is-current' | 'is-previous' | 'is-upcoming';

export type BeatSpacesProps = {
  beatsPerMeasure: number;
  currentBeat?: number;
};

export function getBeatState(beat: number, currentBeat: number): BeatState {
  if (beat === currentBeat) {
    return 'is-current';
  }
  if (beat < currentBeat) {
    return 'is-previous';
  }
  return 'is-upcoming';
}
```

- Render each item with `data-state={getBeatState(beat, props.currentBeat ?? 1)}`.
- Keep the component free of service imports: it must not read `metronomeService` or `signatureService`.
- Export `BeatState` from the flash barrel.

### Step `2 / 4` — Style the current, previous, and upcoming states

Edit `$APP/src/app/flash/BeatSpaces.module.scss`:

- Give the list a `--beats` custom property source: in `BeatSpaces.tsx` set `style={{ '--beats': props.beatsPerMeasure }}` on the `<ol>`.
- Style the space with a centred, bold, red number and a fluid font size, for example:

```scss
.-Space {
  display: grid;
  min-inline-size: 0;
  place-items: center;
  color: red;
  font-size: clamp(1rem, calc(70vmin / var(--beats, 4)), 10rem);
  font-weight: 700;
  line-height: 1;

  &[data-state='is-current'] {
    background-color: white;
  }

  &[data-state='is-previous'] {
    background-color: gray;
  }

  &[data-state='is-upcoming'] {
    background-color: black;
  }
}
```

- Keep the `@layer app` wrapper and the naming conventions.
- Do not change the layout structure established by `beat-spaces`.

### Step `3 / 4` — Add focused state-mapping tests

Extend `$APP/src/app/flash/BeatSpaces.test.tsx`:

- With `currentBeat={1}` assert the states are `is-current`, `is-upcoming`, `is-upcoming`, `is-upcoming`.
- With `currentBeat={3}` assert `is-previous`, `is-previous`, `is-current`, `is-upcoming`.
- With `currentBeat={4}` assert `is-previous`, `is-previous`, `is-previous`, `is-current`.
- Without `currentBeat`, assert beat 1 is `is-current`.
- Assert the `<ol>` carries the `--beats` style for the rendered count.
- Dispose each render and clear the document between cases.

Run from `$APP`:

```bash
npm run test
```

Expected outcome: all existing and new tests pass.

### Step `4 / 4` — Commit `style-beat-states`

---

#### Commit: `style-beat-states`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(beat-state): Style current, previous, and upcoming beats.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify the current beat is white, previous beats are gray, upcoming beats are black, and the beat number is centred, bold, and red.
- Verify `BeatSpaces` does not read from any playback service.
- Optionally open `npm run dev` and confirm that 4 and 12 beat spaces fit without the numbers overflowing their spaces.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
