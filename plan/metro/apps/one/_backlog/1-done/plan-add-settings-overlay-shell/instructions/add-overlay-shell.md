# Instructions: add-overlay-shell

**Plan:** `add-settings-overlay-shell`

**Iteration Id:** `add-overlay-shell`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode before changing implementation files.

Work from `$METRO`. If instructed to **REPORT A BLOCKER**, or if setup fails, a dependency gate is not `DONE`, or a commit has `MANUAL` policy, report and stop without implementing or committing.

## How to Report Back to the Delegator

1. Summarise whether this is a completion or `BLOCKER` report.
2. Gather the changed-file, dependency, provider/modal, test, build, smoke-check, CI, commit, and scope evidence.
3. Use `render-template` with `$DOMAINS/plans/templates/instructions-report.tart` and write the report to `$PROJECT/_backlog/3-now/plan-add-settings-overlay-shell/instructions/add-overlay-shell__report.md`.
4. Include `NONE` for blockers or follow-ups when clear, then send a terse pointer to the delegator.

## Path Variables

| Variable                 | Resolved Path                                               | Purpose                                       |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------------- |
| `$WORKSPACE`             | Workspace root                                              | Shared workspace and conventions.             |
| `$METRO`                 | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository; run commands here. |
| `$APP`                   | `$METRO/apps/one`                                           | Metro One source and package.                 |
| `$PROJECT`               | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope and report location.           |
| `$NO_COMPLY_STANDARD_UI` | `$WORKSPACE/checkouts/no-comply/apps/standard-ui-demo`      | Reference provider and modal usage.           |

## Working Agreements

1. **This instructions file is self-contained.** Use it plus its mandatory reading; do not rely on chat context.
2. **Your report is mandatory.** The rendered report contains the full evidence trail.
3. **User interaction is minimal.** Report completion tersely; report blockers instead of partial work.

## Goals

Establish one accessible, overlay-only Settings boundary on Metro One’s existing Visualization screen using the installed No Comply Standard UI modal/provider integration. Keep the shell open/close interaction deterministic and leave all BPM, time-signature, playback, persistence, and settings ownership to later work.

## Mandatory Reading

- `$METRO/_guide.md`
- `$PROJECT/_guide.md`
- `$PROJECT/knowledge/design/ux-mvp.md`
- `$NO_COMPLY_STANDARD_UI/src/app/App.tsx`
- `$NO_COMPLY_STANDARD_UI/src/app/navigation/Routes.tsx`
- `$NO_COMPLY_STANDARD_UI/src/app/dialogs/QuitApp/QuitAppDialog.tsx`
- `$WORKSPACE/checkouts/no-comply/libs/standard-ui/src/dialog/components/ModalDialog/ModalDialog.tsx`
- `$WORKSPACE/checkouts/no-comply/libs/standard-ui/src/dialog/components/ModalDialog/index.ts`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

Follow any `## Mandatory Reading` links in those files. If a required file cannot be read, REPORT A BLOCKER.

## Operating Instructions

- Setup: follow `$METRO/_guide.md`; run its setup command from `$METRO`.
- Verification: run the focused Metro One test, package build, dev-server smoke check, and `$METRO` `npm run ci`.
- Commit/report: follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and the reporting section above.

## Changes

- Preserve the existing Router and provider order and consume the established Standard UI integration; do not create a second provider tree.
- Add one accessible `Settings` trigger and one Standard UI modal/dialog shell labelled `Settings` to `VisualizationScreen` or its established local child.
- Add only a short future-metronome-settings placeholder and one explicit `Close` or `Cancel` affordance wired through the primitive’s modal context/discard path.
- Use local visibility state only; retain the underlying Visualization screen when the overlay is closed.
- Extend focused tests for closed, opened, and closed-again states, preserving screen-shell, hello-world, and Standard UI proof assertions.
- Change only required source/test exports and justified generated lockfiles; do not add a dependency if the installed Standard UI export already provides the primitive.

## Steps

### Step 1 / 7 — Confirm gates and inspect implementation

Switch to `agent-worker`. From `$METRO`, run setup. Confirm both dependency plans are `DONE`:

- `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`
- `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md`

If either is not `DONE`, or the routed/provider screen shell is absent, REPORT A BLOCKER and do not edit or commit. Inspect the actual `$APP` root, route/screen exports, test bootstrap, scripts, and provider composition; adapt reference patterns without assuming their directory layout.

### Step 2 / 7 — Implement the overlay boundary

Extend the existing Visualization surface with exactly one stable `Settings` trigger, a Standard UI modal/dialog with accessible name `Settings`, a short future-settings placeholder, and one explicit `Close` or `Cancel` affordance. Use local signal/state for visibility only. Preserve Router/provider order and underlying Visualization availability. Do not modify No Comply sources.

### Step 3 / 7 — Add focused interaction coverage

Using the existing test structure, prove initial closed state with exactly one Settings trigger, opened state with exactly one accessible Settings dialog and placeholder, and closed-again state after the explicit close affordance with Visualization restored. Preserve existing screen-shell, hello-world, and Standard UI assertions.

### Step 4 / 7 — Verify source scope

Review the diff. It may contain only the existing Visualization/settings shell components, exports, focused tests, and justified generated lockfile changes. Confirm no duplicate provider, route redesign, new shared package, or unrelated dependency exists.

### Step 5 / 7 — Run automated verification

Run the focused Metro One test command, package build, and `$METRO` `npm run ci`. Fix only in-scope failures; otherwise REPORT A BLOCKER with command, error, affected files, and working-tree state.

### Step 6 / 7 — Run the smoke check

Run the existing dev-server smoke check from `$METRO`, load the default route, open and close Settings, confirm no provider/router/runtime errors, and stop the server cleanly.

### Step 7 / 7 — Commit

After all verification is green, create exactly one commit under `NOPUSH`, do not push:

#### Commit: `add-settings-overlay-shell`

**Policy:** `NOPUSH`

**Message:**

```text
build(metro-one): Add settings overlay shell.
```

## Final Verification

- Verify both dependency gates were `DONE` before implementation.
- Verify exactly one accessible Settings trigger, initially no visible dialog, one accessible Settings dialog after activation, stable placeholder content, and explicit close/discard behavior.
- Verify Router/provider order and the underlying Visualization screen remain intact.
- Verify focused tests, package build, dev-server smoke check, and `$METRO` `npm run ci` are green.
- Verify the final diff is limited to the overlay shell, tests/exports, and justified lockfile changes.
- Verify exactly one `NOPUSH` commit was created and nothing was pushed.
- Verify no BPM, time-signature, playback, About, alternate visualization, persistence, or settings ownership behavior was implemented.
- Report according to “How to Report Back to the Delegator”.
