# Instructions: `beat-spaces`

**Plan:** `render-beat-state`

**Iteration Id:** `beat-spaces`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-render-beat-state/instructions/beat-spaces__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `beat-spaces`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `beat-spaces`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Render the Flash beat spaces: one numbered space per beat in the configured measure, driven by the signature numerator and mounted in the beat-space region established by Render Flash Screen. State colouring and playback binding are out of scope.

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

- Step 1 / 4 — Add the `BeatSpaces` component and SCSS module.
- Step 2 / 4 — Mount `BeatSpaces` in the Flash beat-space region.
- Step 3 / 4 — Add focused component and screen tests.
- Step 4 / 4 — Commit `beat-spaces`.

## Steps

### Step `1 / 4` — Add the `BeatSpaces` component and SCSS module

Create `$APP/src/app/flash/BeatSpaces.tsx`:

```tsx
import { For, type Component } from 'solid-js';

import styles from './BeatSpaces.module.scss';

export type BeatSpacesProps = {
  beatsPerMeasure: number;
};

export const BeatSpaces: Component<BeatSpacesProps> = props => {
  const beatNumbers = () => Array.from({ length: props.beatsPerMeasure }, (_, index) => index + 1);

  return (
    <ol class={styles.BeatSpaces} aria-label="Beats">
      <For each={beatNumbers()}>{beat => <li class={styles['-Space']}>{beat}</li>}</For>
    </ol>
  );
};
```

Create `$APP/src/app/flash/BeatSpaces.module.scss`:

```scss
@layer app {
  .BeatSpaces {
    display: grid;
    grid-auto-flow: column;
    grid-auto-columns: minmax(0, 1fr);
    block-size: 100%;
    inline-size: 100%;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .-Space {
    display: grid;
    min-inline-size: 0;
    place-items: center;
  }
}
```

Update `$APP/src/app/flash/index.ts` to also export `BeatSpaces` and its props type.

Rules:

- The list MUST render exactly one item per `beatsPerMeasure`, numbered from 1.
- Do not access `metronomeService`, `signatureService`, or any other service from `BeatSpaces`; it is a presentational component.
- Do not add state colours yet.
- Follow the SCSS conventions: `BeatSpaces` root class, `-Space` element class, `@layer app` wrapping.

### Step `2 / 4` — Mount `BeatSpaces` in the Flash beat-space region

Edit `$APP/src/app/screens/VisualizationScreen.tsx`:

- Replace the temporary beat progress paragraph passed as `beatSpaces` with `<BeatSpaces beatsPerMeasure={signatureService.num()} />`.
- Move the existing `Beat {metronomeService.currentBeat()} of {signatureService.num()}` paragraph into the controls region so the textual current-beat feedback remains available until state styling lands.
- Keep all other controls, handlers, and service access unchanged.

### Step `3 / 4` — Add focused component and screen tests

Create `$APP/src/app/flash/BeatSpaces.test.tsx` with `// @vitest-environment jsdom`:

- Render `BeatSpaces` with `beatsPerMeasure={4}` and assert 4 list items with text `1`, `2`, `3`, `4`.
- Render with `beatsPerMeasure={3}` and assert 3 items.
- Render with `beatsPerMeasure={12}` and assert 12 items.
- Dispose each render and clear the document between cases.

Update `$APP/src/app.test.tsx`:

- In the default-route test, assert the Visualization screen renders 4 beat spaces inside `[data-flash-beat-spaces]`.

Run from `$APP`:

```bash
npm run test
```

Expected outcome: all existing and new tests pass.

### Step `4 / 4` — Commit `beat-spaces`

---

#### Commit: `beat-spaces`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(beat-state): Render beat spaces from the time signature.

- Show the beat number in each space.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify one space renders per beat in the configured measure, each with its beat number, and that changing the numerator changes the count.
- Verify no current/previous/upcoming styling and no playback service access were introduced.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
