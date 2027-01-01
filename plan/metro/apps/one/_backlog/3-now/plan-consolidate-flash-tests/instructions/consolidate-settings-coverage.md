# Instructions: `consolidate-settings-coverage`

**Plan:** `consolidate-flash-tests`

**Iteration Id:** `consolidate-settings-coverage`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

Before starting, confirm both gates below are satisfied. If either is not, REPORT A BLOCKER and stop.

- Plan `implement-metronome-settings-overlay` is `DONE` and its iterations `tempo-input`, `signature-inputs`, and `ui-review` are `DONE`.
- Iteration `split-flash-playback-coverage` of this plan is `DONE`; it edits the same `VisualizationScreen.test.tsx` file.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill with the `.agents/domains/plans/templates/instructions-report.tart` to render your report and write it next to this instruction file: `plan-consolidate-flash-tests/instructions/consolidate-settings-coverage__report.md` — or, when the instructions are inlined in the plan, report in chat instead. No separate delegation record is created.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `consolidate-settings-coverage`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                   |
| ------------ | ------------------------------------------------ | ----------------------------------------- |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and conventions context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge. |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.          |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package to change.  |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.               |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `consolidate-settings-coverage`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Consolidate the Settings overlay coverage so edited BPM and time-signature values are proven to reach the reactive Tempo and Signature services and the Flash beat spaces, while invalid input leaves the services untouched. This iteration extends the tests delivered by `implement-metronome-settings-overlay`; it does not add product behaviour.

## Mandatory Reading

::READ `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` (Conventions) — Test naming, structure, mocking, and style rules.

- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- Design: Metro One Application Structure — `$APP/knowledge/design/overview.md`
- ADR: Metro One Tone.js Playback Services — `$APP/knowledge/adr/tonejs.md`
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`
- Plan: Implement Metronome Settings Overlay — `$PROJECT/_backlog/1-done/plan-implement-metronome-settings-overlay/plan.md`
- Delivered settings source and tests under `$APP/src/app/settings/` and `$APP/src/app/screens/VisualizationScreen.test.tsx` — inspect these before choosing cases.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

---

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- **Writing Commit Message:** Use the commit message blueprint in the Steps section and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

---

## Changes

- Step 1 / 4 — Extend `SettingsForm` coverage for application and rejection.
- Step 2 / 4 — Cover Settings open → edit → apply → close from the Visualization screen.
- Step 3 / 4 — Run the focused and full verification.
- Step 4 / 4 — Commit `consolidate-settings-coverage`.

## Steps

### Step `1 / 4` — Extend `SettingsForm` coverage for application and rejection

Inspect `$APP/src/app/settings/SettingsForm.tsx` and `$APP/src/app/settings/SettingsForm.test.tsx` as delivered. Keep the existing cases and add only the missing coverage:

- Rendering reflects the current values: `tempoService.bpm()`, and the configured signature for `DEFAULT_PART_ID` (the `songPartsService` part signature, `num`/`div`) that `SettingsForm` displays. While stopped, the sounding `signatureService.num()`/`div()` match the configured signature.
- Applying a valid BPM updates `tempoService.bpm()`; out-of-range BPM is clamped by the service; empty and non-finite input are ignored.
- Applying a valid numerator while stopped updates the configured signature and pushes the sounding signature immediately (`signatureService.num()` changes). While playing it updates only the configured signature; the sounding signature stays unchanged until the next `loopStart` (the existing playing case covers this — do not assert an immediate sounding change while playing). Unsupported numerators are rejected, leaving the configured signature unchanged.
- Selecting a supported beat unit while stopped similarly updates the configured signature and `signatureService.div()` immediately; while playing it updates only the configured signature. Unsupported values are ignored.
- Reset state in an `afterEach` hook so cases stay independent: `transportService.stop()` (if a case started it), `tempoService.setBpm(DEFAULT_BPM)`, `songService.updatePartSignature(DEFAULT_PART_ID, { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV })`, and `signatureService.setSignature({ num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV })`.

Rules:

- Reuse the file's existing render and input helpers; extract a helper rather than duplicating event boilerplate.
- Drive the controls with the same native events the existing cases use: for the NumberInput fields (`Tempo (BPM)`, `Beats per measure`) set `input.value` and dispatch `new Event('input', { bubbles: true })` (the existing `setValue` helper; the component maps this to its `onValueChange` handlers); for the `Beat unit` Select set `select.value` and dispatch `new Event('change', { bubbles: true })`.
- Preserve the file's existing `vi.mock('tone', ...)` wiring (`getDraw: () => drawMock`, `getTransport: () => mockedTransport` from `$APP/src/test/helpers/transport/transportMock.ts`); the ported services call `getDraw().schedule(...)`.
- Do not change `SettingsForm.tsx` or any other production file.

### Step `2 / 4` — Cover Settings open → edit → apply → close from the Visualization screen

Extend `$APP/src/app/screens/VisualizationScreen.test.tsx` with one focused case, following its existing render, stub, and cleanup pattern. The metronome stays stopped throughout this case (do not press Start before editing): while stopped, `SettingsForm` pushes the sounding signature immediately (`signatureService.setSignature(...)` when the transport is not playing), so the Flash beat spaces update without invoking any tick or `loopStart` callback.

1. Render `App` at `/` and wait for startup to settle.
2. Open Settings through the accessible Settings trigger and confirm the dialog with the three fields is shown.
3. Change the beats-per-measure field (`Beats per measure`) to `3` using the same native `input` event dispatch as `SettingsForm.test.tsx` (`input.value = '3'`, then `new Event('input', { bubbles: true })`), flush, and confirm `signatureService.num()` is `3` and the Flash beat-space region renders 3 list items.
4. Change the BPM field (`Tempo (BPM)`) to a valid value the same way and confirm `tempoService.bpm()` reflects it.
5. Close the dialog and confirm it is removed while the Visualization landmark remains.
6. Reset state in cleanup: `tempoService.setBpm(DEFAULT_BPM)`, `songService.updatePartSignature(DEFAULT_PART_ID, { num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV })`, and `signatureService.setSignature({ num: DEFAULT_SIG_NUM, div: DEFAULT_SIG_DIV })`.

Rules:

- Query the dialog, trigger, and fields through their labels or accessible names, not by tag/text filtering.
- Do not duplicate the form-level cases here; assert only the screen-level wiring (dialog ↔ form ↔ services ↔ beat spaces).
- Preserve the file's existing signature-application cases unchanged (they call the services directly: stopped-immediate, and playing-queued-until-`loopStart` driving `'32n'` refresh repeats from `scheduledRepeats` and invoking `transportHandlers.loopStart` handlers with `(tickTime, transportSeconds)` arguments after setting `transportMock.position`). This dialog case does not replace them and must not assert an immediate sounding change while playing.
- Preserve the file's `vi.mock('tone', ...)` wiring (`getDraw: () => drawMock`, `getTransport: () => transportMock`); the ported Transport service calls `getDraw().schedule(...)` and `transport.getTicksAtTime(...)` (whose mock ignores its argument and derives ticks from `transportMock.position` or `transportTicksMock.value`, so set position/ticks before invoking any repeat callback with scheduled-seconds arguments).
- Do not change `VisualizationScreen.tsx` or any other production file.

### Step `3 / 4` — Run the focused and full verification

From `$APP`:

```bash
npm run test -- src/app/settings/SettingsForm.test.tsx src/app/screens/VisualizationScreen.test.tsx
```

Expected outcome: all existing and new cases pass.

Then run the full package check from `$APP`:

```bash
npm run ci
```

Record the exact command and result in the report. Do not claim audible or browser-visual verification from headless tests.

### Step `4 / 4` — Commit `consolidate-settings-coverage`

---

#### Commit: `consolidate-settings-coverage`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
test(settings): Consolidate settings overlay coverage.
```

Execute the commit in `$METRO` on the current branch after the checks in Final Verification pass. Do not push.

---

## Final Verification

**Instructions:**

- Verify that the commit was executed and not pushed, according to the `NOPUSH` policy.
- Verify that BPM and time-signature edits reach the owning services and that invalid values are ignored.
- Verify that applying a signature numerator while stopped re-renders the matching beat-space count (sounding signature pushed immediately; while playing it applies only at the next `loopStart`).
- Verify that the route-level Settings open/close case in `$APP/src/app.test.tsx` still passes unchanged.
- Verify that no production source, dependency, or lockfile changed.
- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build) and confirm it passes.
- Report according to the "How to Report Back to the Delegator" instructions.
