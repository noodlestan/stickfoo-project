# Instructions: `tempo-input`

**Plan:** `implement-metronome-settings-overlay`

**Iteration Id:** `tempo-input`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-implement-metronome-settings-overlay/instructions/tempo-input__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `tempo-input`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `tempo-input`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the tempo editable from the Settings overlay: a labelled BPM number input that reflects the reactive Tempo service and applies valid values through its existing setter, without adding parallel state.

## Mandatory Reading

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`
- ADR: Metro One Application Dependencies — `$PROJECT/knowledge/adr/dependencies.md`
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- **Writing Commit Message:** Use the commit message blueprint in the Steps section and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

---

## Changes

- Step 1 / 5 — Add the `SettingsForm` component with the Tempo input.
- Step 2 / 5 — Export the form and render it in `SettingsDialog`.
- Step 3 / 5 — Add focused form tests.
- Step 4 / 5 — Update the Settings screen assertions.
- Step 5 / 5 — Commit `tempo-input`.

## Steps

### Step `1 / 5` — Add the `SettingsForm` component with the Tempo input

Create `$APP/src/app/settings/SettingsForm.tsx`:

```tsx
import { Field, NumberInput } from '@no-comply/standard-ui';
import { type Component } from 'solid-js';

import { MAX_BPM, MIN_BPM, tempoService } from '../audio/services/Tempo';

function parseNumber(value: string): number | undefined {
  const parsed = Number(value);
  return value.trim() === '' || !Number.isFinite(parsed) ? undefined : parsed;
}

export const SettingsForm: Component = () => {
  function handleBpmChange(value: string): void {
    const bpm = parseNumber(value);
    if (bpm !== undefined) {
      tempoService.setBpm(bpm);
    }
  }

  return (
    <Field label="Tempo (BPM)">
      {({ field }) => (
        <NumberInput
          {...field.$input}
          value={String(tempoService.bpm())}
          min={MIN_BPM}
          max={MAX_BPM}
          step={1}
          onValueChange={handleBpmChange}
        />
      )}
    </Field>
  );
};
```

Rules:

- Read the current value from `tempoService.bpm()` so the input is controlled by the service.
- Apply values with `tempoService.setBpm`; do not keep a local BPM signal or duplicate clamping.
- Ignore empty and non-finite input so clearing the field does not jump the tempo.
- Use the exported `MIN_BPM` and `MAX_BPM` constants instead of literals.
- Do not add time-signature inputs; the next iteration owns them.

### Step `2 / 5` — Export the form and render it in `SettingsDialog`

- Add `export * from './SettingsForm';` to `$APP/src/app/settings/index.ts`.
- In `$APP/src/app/settings/SettingsDialog.tsx`, render `<SettingsForm />` in place of the `<p>Metronome settings will be available here.</p>` placeholder, keeping the `Display` title and the Close button.
- Keep the dialog's `show`/`onClose` behaviour unchanged.

### Step `3 / 5` — Add focused form tests

Create `$APP/src/app/settings/SettingsForm.test.tsx` with `// @vitest-environment jsdom`:

```tsx
// @vitest-environment jsdom
import { render } from 'solid-js/web';
import { afterEach, expect, it } from 'vitest';

import { DEFAULT_BPM, MAX_BPM, MIN_BPM, tempoService } from '../audio/services/Tempo';
import { SettingsForm } from './SettingsForm';

let dispose: (() => void) | undefined;

afterEach(() => {
  dispose?.();
  dispose = undefined;
  document.body.innerHTML = '';
  tempoService.setBpm(DEFAULT_BPM);
});

function renderForm(): HTMLInputElement {
  dispose = render(() => <SettingsForm />, document.body);
  const label = Array.from(document.querySelectorAll('label')).find(
    candidate => candidate.textContent?.trim() === 'Tempo (BPM)',
  );
  const input = label?.htmlFor === undefined ? null : document.getElementById(label.htmlFor);
  if (!(input instanceof HTMLInputElement)) {
    throw new Error('Expected the Tempo (BPM) input to be rendered.');
  }
  return input;
}

function setValue(input: HTMLInputElement, value: string): void {
  input.value = value;
  input.dispatchEvent(new Event('input', { bubbles: true }));
}

it('renders the current tempo', () => {
  tempoService.setBpm(140);
  const input = renderForm();
  expect(input.value).toBe('140');
});

it('applies a valid tempo', () => {
  const input = renderForm();
  setValue(input, '140');
  expect(tempoService.bpm()).toBe(140);
});

it('clamps tempos below and above the MVP range', () => {
  const input = renderForm();
  setValue(input, '10');
  expect(tempoService.bpm()).toBe(MIN_BPM);
  setValue(input, '999');
  expect(tempoService.bpm()).toBe(MAX_BPM);
});

it('ignores an empty value', () => {
  tempoService.setBpm(120);
  const input = renderForm();
  setValue(input, '');
  expect(tempoService.bpm()).toBe(120);
});
```

Adjust only if the actual Standard UI input events differ; keep equivalent coverage.

### Step `4 / 5` — Update the Settings screen assertions

In `$APP/src/app.test.tsx`, inside the Settings open/close test:

- Replace `expect(settingsDialogs[0]?.textContent).toContain('Metronome settings will be available here.');` with an assertion that the dialog contains a `Tempo (BPM)` label and its input.
- Keep the dialog, trigger, focus, and close assertions unchanged.

Run from `$APP`:

```bash
npm run test
```

Expected outcome: all existing and new tests pass.

### Step `5 / 5` — Commit `tempo-input`

---

#### Commit: `tempo-input`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(settings): Add the tempo input to the Settings overlay.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify the Settings dialog renders a labelled Tempo (BPM) input reflecting the Tempo service.
- Verify valid input updates the Tempo service and out-of-range input is clamped.
- Verify no time-signature input was added.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
