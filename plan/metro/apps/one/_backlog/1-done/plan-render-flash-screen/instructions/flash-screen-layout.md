# Instructions: `flash-screen-layout`

**Plan:** `render-flash-screen`

**Iteration Id:** `flash-screen-layout`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-render-flash-screen/instructions/flash-screen-layout__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `flash-screen-layout`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `flash-screen-layout`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Turn the Metro One Visualization route into the full-screen Flash screen: a stable stage layout with a reserved beat-space region and a controls region, while preserving the existing playback, beat progress, navigation, and settings behaviour and keeping Flash the only visualisation mode.

## Mandatory Reading

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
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

- Step 1 / 4 — Add the `Flash` layout component and SCSS module.
- Step 2 / 4 — Compose the Visualization screen through `Flash`.
- Step 3 / 4 — Update the focused tests for the new regions.
- Step 4 / 4 — Commit `flash-screen-layout`.

## Steps

### Step `1 / 4` — Add the `Flash` layout component and SCSS module

Create the folder `$APP/src/app/flash/` with three files.

`$APP/src/app/flash/Flash.tsx`:

```tsx
import { Surface } from '@no-comply/standard-ui';
import { type Component, type JSX } from 'solid-js';

import styles from './Flash.module.scss';

export type FlashProps = {
  beatSpaces?: JSX.Element;
  controls?: JSX.Element;
};

export const Flash: Component<FlashProps> = props => {
  return (
    <Surface
      tag="main"
      aria-label="Visualization"
      variant="stage"
      stretch="height"
      class={styles.Flash}
    >
      <section class={styles['-BeatSpaces']} aria-label="Beat spaces" data-flash-beat-spaces>
        {props.beatSpaces}
      </section>
      <section class={styles['-Controls']} aria-label="Controls" data-flash-controls>
        {props.controls}
      </section>
    </Surface>
  );
};
```

`$APP/src/app/flash/Flash.module.scss`:

```scss
@layer app {
  .Flash {
    display: grid;
    grid-template-rows: minmax(0, 1fr) auto;
    block-size: 100%;
    overflow: hidden;
  }

  .-BeatSpaces {
    display: grid;
    min-block-size: 0;
    place-items: center;
  }

  .-Controls {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: center;
    gap: 0.5rem;
    padding-block: 0.75rem;
  }
}
```

`$APP/src/app/flash/index.ts`:

```ts
export * from './Flash';
```

Rules:

- The root class MUST be `Flash` and element classes MUST use the hyphen prefix (`-BeatSpaces`, `-Controls`), per the SCSS conventions.
- Keep the region markers `data-flash-beat-spaces` and `data-flash-controls` exactly as written; later plans and tests target them.
- Do not add beat content, state colours, or playback logic to `Flash`; it is a layout component only.

### Step `2 / 4` — Compose the Visualization screen through `Flash`

Edit `$APP/src/app/screens/VisualizationScreen.tsx`:

- Import `Flash` from `../flash` and remove the direct `Surface` import (keep the other Standard UI imports used by the controls).
- Return `<Flash beatSpaces={...} controls={...} />` as the screen root.
- Pass the existing beat progress paragraph (`Beat {metronomeService.currentBeat()} of {signatureService.num()}`) as `beatSpaces`; it is temporary content that Render Beat State replaces.
- Pass the remaining existing content as `controls`: the `Display level={1}` title, the `aria-live` playing/stopped line, the Start error alert, the Start/Stop/About buttons, `SettingsTrigger`, and `SettingsDialog`.
- Keep every existing handler, signal, and service access unchanged. Do not change the route table.
- Do not add a visualisation mode selector or an alternate mode route.

`$APP/src/app/screens/VisualizationScreen.tsx` should keep exactly one `main` landmark, now rendered by `Flash`.

### Step `3 / 4` — Update the focused tests for the new regions

Update `$APP/src/app.test.tsx`:

- Replace the assertion on `[data-visualization-content]` with an assertion that the Visualization screen contains `[data-flash-beat-spaces]` and `[data-flash-controls]`.
- Keep the existing heading, button-name, Settings, and About assertions intact.

Update `$APP/src/app/screens/VisualizationScreen.test.tsx`:

- Keep the existing Start/Stop/sample/failure tests unchanged in behaviour.
- Add one test asserting the default `/` route renders exactly one `main[aria-label="Visualization"]` with exactly one beat-space region and one controls region, and that no visualisation-mode selector is rendered.

Run from `$APP`:

```bash
npm run test
```

Expected outcome: all existing and new tests pass.

### Step `4 / 4` — Commit `flash-screen-layout`

---

#### Commit: `flash-screen-layout`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(flash): Render the full-screen Flash layout.

- Reserve beat-space and controls regions.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify the default route renders one Visualization landmark with one beat-space region and one controls region, and that no visualisation mode selector exists.
- Verify the beat progress, Start/Stop, About navigation, and Settings open/close behaviour still pass their tests.
- Verify `Flash` is a layout-only component: no beat-state styling and no playback binding were added.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
