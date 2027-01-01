# Instructions: `pin-settings-playback-seam`

**Plan:** `consolidate-mvp-test-coverage`

**Iteration Id:** `pin-settings-playback-seam`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/pin-settings-playback-seam__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `pin-settings-playback-seam`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table (expect exactly one file), the exact test commands and their pass/fail evidence including the runtime test count (190 before this iteration, 191 after), the commit hash and exact message, and a **Blockers** section (write `NONE` when there are none). If a new assertion exposes a production defect, the outcome is `BLOCKER` with the failing assertion and output as evidence — do not fix production code.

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `pin-settings-playback-seam`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Pin, at the real Settings UI seam, the behaviours currently covered only separately at service level or via manual service calls in `VisualizationScreen.test.tsx`:

1. A stopped dialog signature edit (Beats per measure `3`) surviving Start with no flash-back and the new loop window (`loopStart '100:0:0'`, `loopEnd '103:0:0'`).
2. A stopped dialog beat-unit edit (`8`) through Start keeping four beat spaces and applying the two-quarter loop window (`loopEnd '102:0:0'`) — one new case.
3. A playing dialog signature edit queued until the transport `loopStart` wrap (old `loopEnd '104:0:0'` before the wrap, `'103:0:0'` after).
4. A dialog tempo edit (`140`) reaching the transport BPM double (`transportBpmMock.value`), pinning dialog → `tempoService` → transport effect.

This is iteration 2 of 3 in **Consolidate MVP Test Coverage**; it depends on iteration 1 (`extract-shared-test-helpers`) having landed, because the edits below build on the shared `src/test/helpers/browser/` and transport drivers. No production changes. If an assertion fails, that is a production defect to REPORT AS A BLOCKER, not to fix here. The iteration lands as exactly one `NOPUSH` commit from `$METRO`, touching only `$APP/src/app/screens/VisualizationScreen.test.tsx`.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md` — read the Summary, iteration `pin-settings-playback-seam`, its commit blueprint and green-state conditions, Findings, and Decisions.
- `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/extract-shared-test-helpers.md` — the shared-helper signatures this iteration imports (in particular `setSelectValue`, `tickAt`/`refreshAt` with `'last'`, and the non-clearing screen `beforeEach`).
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

Code this iteration changes or reads (under `$APP/src/` unless stated):

- `app/screens/VisualizationScreen.test.tsx` — the ONLY file changed. Current cases: stopped signature mirror (`:411-446` pre-iteration-1 numbering — locate by title), playing queued case (locate by title `WHEN a signature edit is queued while playing...`), stopped dialog case (`WHEN Settings is opened while stopped...`), plus the dialog drivers it already uses (`findSettingsTrigger`, `findSettingsDialog`, `startMetronome`, `loadMetronomeSamples`, `beatStates`) and its existing `flushAsync` usage. Line numbers shift after iteration 1; locate everything by the exact titles quoted in the Steps.
- `app/settings/SettingsForm.tsx` — read-only: `updateConfiguredSignature` calls `transportService.syncSoundingSignature()` (`:20-23`); beat-unit handler (`:32-37`) is the Select path case 2 pins.
- `app/audio/services/Transport/createTransportService.ts` — read-only: tempo effect `transport.bpm.value = tempoService.bpm()` (`:318-320`) is the chain case 4 pins.
- `app/audio/services/Transport/createTransportService.test.ts` — read-only service-level pins that stay unchanged (loop window on Start `:626-665`, div→`'102:0:0'` `:667-704`, div while playing `:706-758`).
- `app/settings/SettingsForm.test.tsx` — read-only; its stopped/playing configured-vs-sounding cases stay unchanged.
- `test/helpers/transport/transportMock.ts`, `test/helpers/transport/transportBpmMock.ts`, `test/helpers/transport/getRepeatCallback.ts`, `test/helpers/browser/setInputValue.ts` (`setInputValue`/`setSelectValue`), `test/helpers/browser/findLabelledControl.ts`, `test/helpers/browser/findButtonByAccessibleName.ts`, `test/helpers/browser/flushAsync.ts`, `test/helpers/browser/renderApplication.tsx` — the shared doubles/drivers imported by the screen suite after iteration 1.
- `knowledge/design/testing-and-mocking.md` — read-only here (iteration 3 aligns it).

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

Focused test for this iteration (from `$APP`, MUST pass standalone):

```bash
npm run test -- src/app/screens/VisualizationScreen.test.tsx
```

Runtime count evidence (from `$APP`): `npm run test` prints the file/test totals; record them in the report.

Formatting before verification (from `$APP`):

```bash
npx prettier --write src/app/screens/VisualizationScreen.test.tsx
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

All edits are inside `$APP/src/app/screens/VisualizationScreen.test.tsx`, building on iteration 1's shared helpers. No production file, no other test file.

- Step 1 / 6 — Confirm iteration 1 is in place, baseline green at 190 tests, and locate the three cases by title
- Step 2 / 6 — Stopped numerator: replace the manual service mirror with a real dialog edit through Start; add `loopStart`/`loopEnd` assertions
- Step 3 / 6 — Add the stopped beat-unit case through the real dialog Select
- Step 4 / 6 — Playing numerator: replace the direct `songService` edit with a real dialog edit; pin `loopEnd` before/after the wrap
- Step 5 / 6 — Stopped dialog tempo case: assert the edit reaches `transportBpmMock`
- Step 6 / 6 — Format, run focused + full verification and greps, then commit `pin-settings-playback-seam` (`NOPUSH`, from `$METRO`)

## Steps

### Step `1 / 6` — Confirm iteration 1 is in place, baseline green at 190 tests, and locate the three cases by title

Read every file under `## Mandatory Reading`.

Preconditions (from `$APP`): the shared helpers exist — `ls src/test/helpers/transport/resetTransportMock.ts src/test/helpers/transport/getRepeatCallback.ts src/test/helpers/browser/renderApplication.tsx src/test/helpers/browser/setInputValue.ts` succeeds, and `grep -n "setSelectValue" src/test/helpers/browser/setInputValue.ts` hits. The screen suite imports `tickAt`/`refreshAt` from the shared transport helper and passes `'last'`. If iteration 1 is not in place, REPORT A BLOCKER (do not recreate its helpers here).

From `$METRO`, run `npm ci`. Work on branch `main` in `$METRO`. Confirm the baseline from `$APP` with `npm run ci`: green, **190 runtime tests in 17 files**. If red, record the exact output and REPORT A BLOCKER if it prevents verifying this iteration.

Locate the three existing cases by exact title (do not rely on pre-iteration-1 line numbers):

- `WHEN a signature edit is applied while stopped THEN the display shows the new beat count and pressing Start keeps it`
- `WHEN a signature edit is queued while playing THEN Flash keeps the old beat count until loopStart fires`
- `WHEN Settings is opened while stopped THEN editing beats per measure and tempo reaches the services and the Flash beat spaces`

Mechanics available in this file (post-iteration-1 names — confirm by reading the file before editing): `findSettingsTrigger(container)`, `findSettingsDialog(container)`, `findLabelledControl<T>(dialog, label)`, `findButtonByAccessibleName(dialog, 'Close')`, `setInputValue(input, value)`, `setSelectValue(select, value)` (shared export; add it to the file's import from `../../test/helpers/browser/setInputValue` in Step 3), `flushAsync()`, `startMetronome()`, `loadMetronomeSamples()`, `beatStates(container)`, `tickAt(position, time, 'last')`, `refreshAt(position, 'last')`, plus the already-imported `transportMock`, `transportHandlers`, `transportBpmMock`, and `signatureService`. Dialog open/close always pairs a `.click()` with `await flushAsync()` (the dialog stub dispatches `animationend` on a microtask; the existing stopped-dialog case is the working example of the pattern).

### Step `2 / 6` — Stopped numerator: replace the manual service mirror with a real dialog edit through Start

In case `WHEN a signature edit is applied while stopped THEN the display shows the new beat count and pressing Start keeps it`:

- Delete the manual-mirror comment and the two direct service calls (pre-iteration-1 `:420-423`):

  ```ts
  // Mirrors the stopped branch of SettingsForm: configure the part and
  // push the sounding store immediately.
  songService.updatePartSignature(DEFAULT_PART_ID, { num: 3, div: 4 });
  signatureService.setSignature({ num: 3, div: 4 });
  ```

- Replace them with a real dialog edit while stopped, in exactly this shape (adapt only if iteration 1 left a helper name spelled differently — if so, note it in the report; the sequence must not change):

  ```ts
  findSettingsTrigger(container).click();
  await flushAsync();

  const dialog = findSettingsDialog(container);

  setInputValue(findLabelledControl<HTMLInputElement>(dialog, 'Beats per measure'), '3');
  await flushAsync();

  findButtonByAccessibleName(dialog, 'Close').click();
  await flushAsync();

  expect(container.querySelector('dialog[aria-labelledby]')).toBeNull();
  ```

  This drives `SettingsForm`'s `updateConfiguredSignature` → `transportService.syncSoundingSignature()` (`SettingsForm.tsx:20-23`) — the code under test replaces the mirror.

- Keep the pre-Start assertions that follow (the `await flushAsync();` already after the deleted calls, then `Beat 1 of 3` and the three beat spaces) exactly as they are.
- Keep `await startMetronome();` and its existing assertions (`Playing`, `Beat 1 of 3`, three beat spaces). Immediately after them, add the loop-window assertions (use `vi.waitFor` — the transport applies the window from an effect):

  ```ts
  await vi.waitFor(() => {
    expect(transportMock.loopStart).toBe('100:0:0');
    expect(transportMock.loopEnd).toBe('103:0:0');
  });
  ```

  `vi` is already imported in this file. These pin "no flash-back + new loop window": the display still shows `Beat 1 of 3` after Start, now because the real dialog path reapplied the window.

- Keep the existing `tickAt('100:0:0', 1.25, 'last')` / `tickAt('101:0:0', 1.5, 'last')` advancement assertions (`Beat 1 of 3` → `Beat 2 of 3` with beat states) unchanged.

If the dialog edit does not produce `Beat 1 of 3` before Start, or the loop window differs after Start, STOP and REPORT A BLOCKER with the failing assertion output. Do not add back service calls and do not touch production code.

### Step `3 / 6` — Add the stopped beat-unit case through the real dialog Select

Add one new case immediately after the stopped-numerator case from Step 2, with exactly this title:

`WHEN beat unit is edited while stopped THEN Start keeps four beat spaces and applies the two-quarter loop window`

Add `setSelectValue` to the file's existing import from `'../../test/helpers/browser/setInputValue'` (it is a shared export from iteration 1; the screen suite does not import it yet).

The case body, in this exact sequence:

```ts
it('WHEN beat unit is edited while stopped THEN Start keeps four beat spaces and applies the two-quarter loop window', async () => {
  loadMetronomeSamples();

  const { container, dispose } = await renderApplication();

  try {
    expect(document.body.textContent).toContain('Beat 1 of 4');
    expect(document.body.textContent).toContain('Stopped');

    findSettingsTrigger(container).click();
    await flushAsync();

    const dialog = findSettingsDialog(container);

    setSelectValue(findLabelledControl<HTMLSelectElement>(dialog, 'Beat unit'), '8');
    await flushAsync();

    findButtonByAccessibleName(dialog, 'Close').click();
    await flushAsync();

    expect(signatureService.div()).toBe(8);
    expect(container.querySelectorAll('[data-flash-beat-spaces] li')).toHaveLength(4);

    await startMetronome();

    await vi.waitFor(() => {
      expect(transportMock.loopStart).toBe('100:0:0');
      expect(transportMock.loopEnd).toBe('102:0:0');
    });
    expect(document.body.textContent).toContain('Playing');
    expect(document.body.textContent).toContain('Beat 1 of 4');
    expect(beatStates(container)).toEqual([
      'is-current',
      'is-upcoming',
      'is-upcoming',
      'is-upcoming',
    ]);
  } finally {
    dispose();
  }
});
```

Notes: `renderApplication()` is the iteration-1 shared harness (default flush). `setSelectValue` sets the `<select>` value and dispatches a bubbling `change` event — the same mechanics `SettingsForm.test.tsx` uses for its beat-unit cases, now driven through the real dialog Select (`SettingsForm.tsx:32-37`). Four eighth beats span two quarters, hence `loopEnd '102:0:0'`; the numerator is unchanged, hence still four beat spaces. The suite's existing `afterEach` resets the part/sounding signature to `4/4`. If any imported name in this sketch differs from the file's post-iteration-1 reality, adapt the name only and record it in the report.

### Step `4 / 6` — Playing numerator: replace the direct `songService` edit with a real dialog edit

In case `WHEN a signature edit is queued while playing THEN Flash keeps the old beat count until loopStart fires`:

- Keep everything up to and including the `refreshAt('101:0:0', 'last')` assertions (`Beat 2 of 4`, four beat states) exactly as they are.
- Replace the direct edit line `songService.updatePartSignature(DEFAULT_PART_ID, { num: 3, div: 4 });` with a real dialog edit while playing, in exactly this shape:

  ```ts
  findSettingsTrigger(container).click();
  await flushAsync();

  const playingDialog = findSettingsDialog(container);

  setInputValue(findLabelledControl<HTMLInputElement>(playingDialog, 'Beats per measure'), '3');
  await flushAsync();

  findButtonByAccessibleName(playingDialog, 'Close').click();
  await flushAsync();
  ```

- Keep the existing pre-wrap `refreshAt('102:0:0', 'last')` block (`Beat 3 of 4`, its beat states) unchanged. Immediately after the dialog close (before that refresh is also fine — but at least once before the wrap) add:

  ```ts
  expect(transportMock.loopEnd).toBe('104:0:0');
  ```

  This pins "queued": the configured edit has not reapplied the loop window yet. Place it once, right after the Close click/flush, and do not duplicate it later.

- Keep the existing Tone-style wrap firing exactly as it is — set `transportMock.position = '100:0:0'`, invoke every registered `loopStart` handler as `handler(1, 60)` (first arg = boundary context seconds, second = elapsed transport seconds; the first argument drives derivation), then `refreshAt('100:0:0', 'last')` and `await flushAsync()`. Do not change the handler arguments to realtime values.
- After the existing post-wrap assertions (`Beat 1 of 3`, three beat states), add:

  ```ts
  await vi.waitFor(() => {
    expect(transportMock.loopEnd).toBe('103:0:0');
  });
  ```

`songService`/`DEFAULT_PART_ID` imports stay (still used by this file's `afterEach` and cleanups) — removing the direct call must not orphan any import; let lint confirm.

### Step `5 / 6` — Stopped dialog tempo case: assert the edit reaches `transportBpmMock`

In case `WHEN Settings is opened while stopped THEN editing beats per measure and tempo reaches the services and the Flash beat spaces`:

- Keep the case unchanged up to and including the tempo edit (`setInputValue(tempoInput, '140'); await flushAsync();`) and the existing `expect(tempoService.bpm()).toBe(140);`.
- Immediately after that line, add:

  ```ts
  expect(transportBpmMock.value).toBe(140);
  ```

  `transportBpmMock` is already imported in this file (`:11` pre-iteration-1). This pins the dialog → `tempoService` → transport-effect chain (`createTransportService.ts:318-320`); if the effect has not flushed by the assertion, use `await vi.waitFor(() => expect(transportBpmMock.value).toBe(140));` instead and note the substitution in the report.

- Keep the remainder of the case (Close click, dialog-gone and landmark assertions) and the `finally` cleanup (`tempoService.setBpm(DEFAULT_BPM)` plus the signature resets) exactly as they are.

No other case in this file changes. `SettingsForm.test.tsx`, `createTransportService.test.ts`, and every production file stay untouched.

### Step `6 / 6` — Format, run focused + full verification and greps, then commit

From `$APP`:

1. Run the Prettier command from `## Operating Instructions`.
2. Run the focused test: `npm run test -- src/app/screens/VisualizationScreen.test.tsx`. It MUST pass standalone (all cases, including the new beat-unit case).
3. Run the full verification: `npm run ci`. It MUST pass.
4. Count check: `npm run test` reports **17 files, 191 tests passed** (190 after iteration 1, plus the new stopped beat-unit case). Record the exact totals.
5. Greps (from `$APP`):
   - `grep -n "Mirrors the stopped branch" src/app/screens/VisualizationScreen.test.tsx` — no matches.
   - In the stopped-numerator case, there are no direct `songService.updatePartSignature` / `signatureService.setSignature` calls between the `loadMetronomeSamples()` setup and the Start assertions (the `finally`/`afterEach` cleanups elsewhere in the file legitimately keep those calls — scope your grep to the case body and record the result).
   - `grep -n "loopEnd" src/app/screens/VisualizationScreen.test.tsx` — hits for `'103:0:0'` (stopped numerator after Start, and playing case after wrap), `'104:0:0'` (playing case before wrap), and `'102:0:0'` (new beat-unit case), and no other `loopEnd` literals.
   - `grep -n "transportBpmMock.value).toBe(140" src/app/screens/VisualizationScreen.test.tsx` — exactly the one new assertion.
6. From `$METRO`, `git status --porcelain` and `git diff --name-only`: confirm the ONLY changed file is `apps/one/src/app/screens/VisualizationScreen.test.tsx`.

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `pin-settings-playback-seam`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
test(settings): Pin Settings edits through playback to Flash and loop window.

- Drive stopped dialog edits through Start; assert no flash-back and new `loopEnd`.
- Drive a playing dialog edit to the wrap; assert old window until `loopStart`, then `103:0:0`.
- Assert the dialog tempo edit reaches `transportBpmMock`.
```

Execute from `$METRO`:

1. Stage only the one changed file:

   ```bash
   git add apps/one/src/app/screens/VisualizationScreen.test.tsx
   ```

2. Commit with the exact message preserving line breaks:

   ```bash
   git commit -F - <<'EOF'
   test(settings): Pin Settings edits through playback to Flash and loop window.

   - Drive stopped dialog edits through Start; assert no flash-back and new `loopEnd`.
   - Drive a playing dialog edit to the wrap; assert old window until `loopStart`, then `103:0:0`.
   - Assert the dialog tempo edit reaches `transportBpmMock`.
   EOF
   ```

3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created in `$METRO` on branch `main` with the exact blueprint message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes, `npm run test -- src/app/screens/VisualizationScreen.test.tsx` passes standalone, and the runtime total is 191 tests in 17 files.
- Verify the manual-mirror comment and the direct stopped-branch service calls are gone from the stopped case; both signature cases now edit through the rendered dialog; the commit diff touches only `VisualizationScreen.test.tsx`.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/instructions/pin-settings-playback-seam__report.md` with changed files, test evidence and counts, the commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
