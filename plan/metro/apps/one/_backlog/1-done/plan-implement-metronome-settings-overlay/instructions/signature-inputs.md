# Instructions: `signature-inputs`

**Plan:** `implement-metronome-settings-overlay`

**Iteration Id:** `signature-inputs`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

DEPENDENCY GATE: iteration `tempo-input` must be `DONE` before you start; if it is not, REPORT A BLOCKER and stop.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-implement-metronome-settings-overlay/instructions/signature-inputs__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `signature-inputs`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `signature-inputs`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the time signature editable from the Settings overlay: a beats-per-measure number input and a beat-unit select that reflect the reactive Signature service and apply only supported values through its existing setters.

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

- Step 1 / 4 — Add the signature controls to `SettingsForm`.
- Step 2 / 4 — Extend the form tests.
- Step 3 / 4 — Extend the Settings screen assertions.
- Step 4 / 4 — Commit `signature-inputs`.

## Steps

### Step `1 / 4` — Add the signature controls to `SettingsForm`

Edit `$APP/src/app/settings/SettingsForm.tsx`:

```tsx
import { Field, NumberInput, Select } from '@no-comply/standard-ui';
import { For, type Component } from 'solid-js';

import {
  SUPPORTED_SIG_DIVS,
  SUPPORTED_SIG_NUMS,
  signatureService,
} from '../audio/services/Signature';
import { MAX_BPM, MIN_BPM, tempoService } from '../audio/services/Tempo';

// keep parseNumber and handleBpmChange

function handleNumChange(value: string): void {
  const num = parseNumber(value);
  if (num !== undefined && Number.isInteger(num) && SUPPORTED_SIG_NUMS.includes(num)) {
    signatureService.setNum(num);
  }
}

function handleDivChange(value: string): void {
  const div = parseNumber(value);
  if (div !== undefined && SUPPORTED_SIG_DIVS.includes(div)) {
    signatureService.setDiv(div);
  }
}
```

Add these fields after the Tempo field:

```tsx
<Field label="Beats per measure">
	{({ field }) => (
		<NumberInput
			{...field.$input}
			value={String(signatureService.num())}
			min={1}
			max={12}
			step={1}
			onValueChange={handleNumChange}
		/>
	)}
</Field>
<Field label="Beat unit">
	{({ field }) => (
		<Select
			id={field.$input.id}
			value={String(signatureService.div())}
			onValueChange={handleDivChange}
		>
			<For each={SUPPORTED_SIG_DIVS}>
				{div => <option value={String(div)}>{div}</option>}
			</For>
		</Select>
	)}
</Field>
```

Rules:

- Read the current values from `signatureService.num()` and `signatureService.div()` so both controls are controlled by the service.
- Validate against the exported `SUPPORTED_SIG_NUMS` and `SUPPORTED_SIG_DIVS`; never hardcode the lists.
- Apply values with `signatureService.setNum` and `signatureService.setDiv`; no local signature state.
- Ignore empty and non-finite input, and non-integer numerators.
- Keep the Tempo field delivered by `tempo-input` unchanged.

### Step `2 / 4` — Extend the form tests

Edit `$APP/src/app/settings/SettingsForm.test.tsx`:

- Extend `afterEach` to reset the signature with `signatureService.setSignature({ num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV })`, importing the defaults from `../audio/services/Signature`.
- Refactor the render helper so `renderForm()` only renders, and add `findControl(labelText)` that resolves the control through the label's `for`/id.
- Add cases:
  - a valid numerator (`3`) updates `signatureService.num()`;
  - unsupported numerators (`13`, `0`, `2.5`) leave the service unchanged;
  - selecting beat unit `8` updates `signatureService.div()`;
  - setting the service to `6/8` before rendering shows `6` and `8` in the controls.

Use the same input event helper for the number inputs and `new Event('change', { bubbles: true })` for the select.

### Step `3 / 4` — Extend the Settings screen assertions

In `$APP/src/app.test.tsx`, inside the Settings open/close test:

- Assert the dialog contains the `Tempo (BPM)`, `Beats per measure`, and `Beat unit` labels.
- Keep the dialog, trigger, focus, and close assertions unchanged.

Run from `$APP`:

```bash
npm run test
```

Expected outcome: all existing and new tests pass.

### Step `4 / 4` — Commit `signature-inputs`

---

#### Commit: `signature-inputs`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
build(settings): Add time-signature inputs to the Settings overlay.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify the Settings dialog renders the beats-per-measure and beat-unit controls reflecting the Signature service.
- Verify supported values update the service and unsupported values are ignored.
- Verify the Tempo input still works and its tests pass.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
