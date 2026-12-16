# Review: add-overlay-shell

**Plan:** `add-settings-overlay-shell`

**Iteration:** `add-overlay-shell`

**Attempt:** 3

**Reviewer scope:** Read-only review of `$METRO` at `c16df40`; plan, instructions, worker report, prior review, actual diff (`db1a688..c16df40` and `123667d..c16df40`), reflog, and working tree.

## Verdict Suggestion

**INTEGRATE**

## Grade Counts

| MUST | SHOULD | NITPICK | EXTREME_NITPICK |
| ---- | ------ | ------- | --------------- |
| 0    | 0      | 1       | 0               |

## Findings

| ID  | Grade                  | Rule or requirement                                                                    | Evidence                                                                                                                                                                                                                                                                                                   | Required change                                                                                                           |
| --- | ---------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| F1  | NICE_TO_HAVE / NITPICK | Minimal temporary workaround should not leave unbounded background work when possible. | `deferDetachedDialogShow.ts` retries `requestAnimationFrame(showWhenConnected)` until `dialog.isConnected`, with no cancellation if the detached dialog is discarded before ever connecting. In normal Standard UI composition the dialog connects within the same render cycle, so impact is theoretical. | Optionally cancel the retry if the dialog is disposed/never connects; non-blocking for the accepted temporary workaround. |

## Confirmations

### Temporary Workaround

- `$APP/src/app/settings/deferDetachedDialogShow.ts` patches only `HTMLDialogElement.prototype.showModal`; no other prototype member or global is modified.
- Connected dialogs delegate synchronously to the native `showModal`; only detached dialogs are deferred (microtask, then animation-frame retry until connected).
- Idempotent via module-level `isInstalled`; guards absent APIs (`typeof HTMLDialogElement === 'undefined'`, `typeof showModal !== 'function'`), and wraps patching in `try/catch` leaving the native method untouched on failure.
- Carries the explicit temporary TODO: `// TODO: Temporary workaround for @no-comply/standard-ui@0.0.11; remove after an upstream fix.`
- `SettingsDialog.handleDiscard` calls `void context.close()` without awaiting and immediately invokes `props.onClose()`, which sets the local visibility signal to `false` in `VisualizationScreen.tsx`; underlying `<main aria-label="Visualization">` remains mounted.
- Existence of the workaround is treated as the accepted temporary upstream follow-up, not a blocker.

### Prior Review Fixes

- **Complete report file list:** Report lists all eight files and matches `git show --numstat c16df40` exactly (`app.test.tsx`, `VisualizationScreen.tsx`, five `settings/*` files including the new defer helper, and `installDialogMethodsStub.ts`).
- **Real browser smoke evidence:** Report records two full headless Chromium open/close cycles with `aria-expanded` transitions, dialog removal, focus return to trigger, no browser exceptions, and clean server/Chromium shutdown; corroborated by the passing focused test.
- **Dialog-open and focus-return assertions:** `app.test.tsx` asserts `dialog[aria-labelledby]` count 0 initially, 1 with `open === true` after activation, and 0 after Close; asserts `aria-expanded` false→true→false and `document.activeElement` returns to the Settings trigger.
- **Trigger ARIA state:** `SettingsTrigger.tsx` sets `aria-haspopup="dialog"` and `aria-expanded={props.isExpanded}`; asserted in test.

### Scope And Anti-Scope

- Commit contains only the eight Metro One source/test files; `git diff b4d3cd6 c16df40` outside the listed paths is empty.
- No No Comply source, `node_modules`, dependency manifest, or lockfile changes; Standard UI remains at the installed `0.0.11`.
- No second provider tree, router reorder, or route redesign; `app.tsx` and `AppRoot.tsx` untouched.
- No BPM, time-signature, playback, persistence, About, settings apply/save/reset, or alternate visualization behavior; only local visibility state and placeholder copy.

### Verification

- Reviewer reran `npm run test:unit -- --run src/app.test.tsx` from `$APP`: PASS (1 file, 1 test), working tree remained clean.
- Report claims `npm run build` PASS with non-fatal LightningCSS `@function` warnings and root `npm run ci` PASS (hook reran CI); consistent with the reviewed diff and test result, not rerun in full by reviewer.

### Commit Policy

- `c16df40` is exactly one local commit on `main`, parent `17a8300`; reflog shows it amended `123667d` (which amended `db1a688`).
- Message is exactly `build(metro-one): Add settings overlay shell.`
- Branch is 3 commits ahead of `origin/main` (`b4d3cd6`); nothing pushed; `NOPUSH` satisfied.
- Working tree clean; no planning files in the implementation commit.
