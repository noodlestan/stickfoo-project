# Review: add-overlay-shell

**Plan:** `add-settings-overlay-shell`

**Iteration:** `add-overlay-shell`

**Attempt:** 1

**Reviewer scope:** Read-only review of `$METRO` at `db1a688`; worker report and instruction file compared against the actual diff and working tree.

## Verdict Suggestion

**INTEGRATE**

## Grade Counts

| MUST | SHOULD | NITPICK | EXTREME_NITPICK |
| ---- | ------ | ------- | --------------- |
| 0    | 2      | 2       | 0               |

## Findings

| ID  | Grade                  | Rule or requirement                                                                                                                                                                    | Evidence                                                                                                                                                                                                                                                                                                     | Required change                                                                                                                         |
| --- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| F1  | RECOMMENDED / SHOULD   | Plan Reporting requires a complete changed-file list.                                                                                                                                  | `git show --stat db1a688` lists 7 files, including `apps/one/src/app/settings/index.ts`. The report says "seven implementation/test files only" but lists only 6 and omits that barrel.                                                                                                                      | Add `$APP/src/app/settings/index.ts` (barrel export) to the report's Files changed list.                                                |
| F2  | RECOMMENDED / SHOULD   | Instructions Step 6 and plan Evidence require loading the default route, opening and closing Settings, and confirming no provider/router/runtime errors in the dev-server smoke check. | Report smoke evidence is only: "`/` and `/src/app.tsx` returned HTTP 200; server started without provider/router errors and was stopped." It does not record a browser render or the required open/close interaction; the prior iteration used a headless-browser smoke check.                               | Run and record the interactive/headless dev-server smoke check, or explicitly state the limitation and rely on the focused render test. |
| F3  | NICE_TO_HAVE / NITPICK | Plan Evidence: the test proves the opened state and focus/visibility after close.                                                                                                      | `apps/one/src/app.test.tsx` asserts a `dialog[aria-labelledby]` exists after the trigger click, but does not assert `dialog.open`/`[open]`. After Close it asserts zero dialogs plus one `main`, but not focus return to the trigger. The helper stubs `showModal` to set `open`, so the assertion is cheap. | Optionally assert the dialog is open on activation and that focus returns to the trigger after close.                                   |
| F4  | NICE_TO_HAVE / NITPICK | Accessible Settings trigger.                                                                                                                                                           | `SettingsTrigger.tsx` renders `<Button onPress={props.onOpen}>Settings</Button>` with no `aria-haspopup`/`aria-expanded`. The Button already has an accessible name, so this is polish.                                                                                                                      | Optionally add `aria-haspopup="dialog"` and `aria-expanded` to the trigger.                                                             |

## Confirmations

### Acceptance Deliverables

- **Exactly one Settings trigger:** `VisualizationScreen.tsx` renders one `SettingsTrigger`; the test filters `Settings` buttons and asserts exactly one.
- **Exactly one accessible Settings modal:** `SettingsDialog.tsx` uses `ModalDialog labelled` and a `Display` heading bound to `dialog.$label`; the test asserts one `dialog[aria-labelledby]`, label text `Settings`, a matching `aria-labelledby` value, and the placeholder.
- **Placeholder:** `Metronome settings will be available here.` is present in the dialog.
- **Explicit close:** The `Close` button calls `handleDiscard(childrenProps.dialog.context)`, which awaits `context.close()` and then calls `props.onClose()`; `onDiscard` also handles Escape.
- **Closed → open → closed:** The focused test asserts zero dialogs initially, one dialog after the trigger click, and zero dialogs after Close, with the Visualization main still present.
- **Underlying Visualization preserved:** `main[aria-label="Visualization"]`, the `Metro One` heading, the `Start metronome` Button, and `[data-visualization-content]` remain; `app.tsx` and `AppRoot.tsx` are untouched.
- **No BPM/time-signature/persistence/playback:** Grep of the commit diff for `bpm`, `tempo`, `signature`, `playback`, `persist`, `localStorage`, `tone`, `audio`, `save`, `apply`, and `reset` found no matches. Only local visibility state and placeholder content were added.
- **No second provider tree or route redesign:** The diff touches only `VisualizationScreen.tsx`, the new `settings/*` module, `app.test.tsx`, and one test helper. Router and provider composition are unchanged.
- **Trigger and dialog in separate component modules with types in `types.ts`:** `SettingsTrigger.tsx` and `SettingsDialog.tsx` are separate component files within the `settings` module; public props are in `types.ts`, exported through `index.ts`.
- **Browser test doubles externalised:** The new dialog-method stub is at `apps/one/src/test/helpers/browser/installDialogMethodsStub.ts`; no local mock/fixture factory remains in `app.test.tsx`.
- **No dependency, lockfile, or No Comply source changes:** `git show --numstat db1a688` contains only the seven Metro One source/test files. No package manifest, lockfile, or `no-comply` file is changed.

### Conventions

- Directory-module structure with a barrel, one component per file, public types in `types.ts`, `<Show>` for conditional rendering, no `any` or non-null assertions, helper header comment, WHEN-prefixed test description, and no local test fixtures.
- No new SCSS module is needed because the new components compose Standard UI components and add no custom styles; no SCSS convention is breached.
- The new test helper follows the existing `installMatchMediaStub` placement and restore pattern.

### Verification

- `npm run test:unit -- --run src/app.test.tsx` from `apps/one` — PASS (1 test).
- `npm run type-check` from `apps/one` — PASS.
- `npm run lint` from `apps/one` — PASS.
- `npm run build` from `apps/one` — PASS, with the reported non-fatal LightningCSS `@function` warnings.
- The full root `npm run ci` was not rerun by the reviewer; the report claims PASS and the package-level lint, type-check, test, and build checks corroborate it.
- The dev-server smoke evidence is weaker than required; see F2.

### Commit Policy

- `db1a688` is exactly one local commit on `main`, parent `17a8300`.
- Message is exactly `build(metro-one): Add settings overlay shell.`
- `origin/main` is at `b4d3cd6`; the branch is 3 commits ahead and nothing was pushed.
- Working tree is clean; the implementation commit contains no planning files.
- `NOPUSH` policy is satisfied.

**Suggested verdict: INTEGRATE.** There are no MUST findings. The two SHOULD items are reporting/verification follow-ups, not code blockers; the implementation meets the functional, structural, anti-scope, convention, and commit-policy requirements.
