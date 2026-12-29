# Plan: Add Settings Overlay Shell

**ID:** `add-settings-overlay-shell`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the settings editing surface and its open/close interaction for Metro One.

**Description:** Add a No Comply Standard UI modal overlay reachable from the existing Visualization screen. The overlay is a shell only: it has a stable accessible name, a placeholder editing boundary, and deterministic open/close behavior, but no BPM or time-signature behavior.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable                 | Resolved Path                                               | Purpose                                      |
| ------------------------ | ----------------------------------------------------------- | -------------------------------------------- |
| `$WORKSPACE`             | Workspace root                                              | Workspace containing managed checkouts.      |
| `$METRO`                 | `$WORKSPACE/checkouts/stickfoo-metro`                       | Metro implementation repository.             |
| `$APP`                   | `$METRO/apps/one`                                           | Metro One application package.               |
| `$PROJECT`               | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.                    |
| `$NO_COMPLY_STANDARD_UI` | `$WORKSPACE/checkouts/no-comply/apps/standard-ui-demo`      | No Comply Standard UI reference application. |

## Summary

Create one settings overlay boundary on the existing Visualization screen, including its Standard UI trigger, modal/provider composition, close interaction, focused render coverage, and green-state verification.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Existing Metro One routed screen/provider composition and focused UI tests.

**Changes:**

- Extend the existing Visualization screen rather than replacing the established screen shell.
- Add one settings trigger and one modal settings shell using the existing No Comply Standard UI/provider integration.
- Add only the placeholder content and close affordance needed to prove the editing boundary.
- Extend focused tests for closed, opened, and closed-again states.

## Execution Context

Execute implementation and verification from `$METRO/`. The planning checkout contains the plan and report records only; actual source paths in `$METRO` are authoritative.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md`

### Required Skills

- `agent-worker` — execute the self-contained implementation instructions.
- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — render the required delegation report.

### Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Repository guide — `$METRO/_guide.md`
- Project guide — `$PROJECT/_guide.md`
- No Comply Standard UI app root — `$NO_COMPLY_STANDARD_UI/src/app/App.tsx`
- No Comply Standard UI routes — `$NO_COMPLY_STANDARD_UI/src/app/navigation/Routes.tsx`
- No Comply Standard UI close-dialog example — `$NO_COMPLY_STANDARD_UI/src/app/dialogs/QuitApp/QuitAppDialog.tsx`
- No Comply Standard UI modal primitive — `$WORKSPACE/checkouts/no-comply/libs/standard-ui/src/dialog/components/ModalDialog/ModalDialog.tsx`
- No Comply Standard UI modal export — `$WORKSPACE/checkouts/no-comply/libs/standard-ui/src/dialog/components/ModalDialog/index.ts`
- Commit conventions — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

## Items

| Iteration / Instructions                                                                                                  | Status |
| ------------------------------------------------------------------------------------------------------------------------- | ------ |
| Iteration: Add overlay shell `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/instructions/add-overlay-shell.md` | `DONE` |

### Iteration: Add overlay shell

**Id:** `add-overlay-shell`

**Status:** `DONE`

**Purpose:** Establish a usable, accessible settings overlay boundary without implementing settings behavior.

**Description:** Adapt the existing routed/provider screen shell to render a settings trigger and a No Comply `ModalDialog`-style shell. Verify that the shell opens from Visualization, closes through its explicit close/discard path, and leaves the underlying screen available.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/instructions/add-overlay-shell.md`

**Changes:**

- Preserve the existing Router and provider order and consume the established Standard UI integration without creating a second provider tree.
- Add one accessible Settings trigger and one Standard UI modal/dialog shell with placeholder content and an explicit close/cancel affordance.
- Use local visibility state only and keep the underlying Visualization screen available when the overlay is closed.
- Extend focused tests for the closed, opened, and closed-again states while preserving earlier proof assertions.
- Verify the focused tests, package build, dev-server smoke check, and repository CI, then create the single NOPUSH commit.

**Dependencies:**

- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md` — must be `DONE`; this supplies the routed Visualization screen and provider boundary.
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md` — must be `DONE`; this supplies the direct Standard UI dependency and provider proof.
- Existing `$APP` package/test scripts and the actual generated source files must be available in `$METRO`.

#### Commits

| ID                           | Repository / Checkout / Branch            | Policy   | Hash      | Status      |
| ---------------------------- | ----------------------------------------- | -------- | --------- | ----------- |
| `add-settings-overlay-shell` | Stickfoo Metro / `$METRO` / worker branch | `NOPUSH` | `c16df40` | `COMMITTED` |

##### Commit: `add-settings-overlay-shell`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metro-one): Add settings overlay shell.
```

**Green-state commit blueprint:**

- The existing scaffold, hello-world proof, Standard UI provider proof, route, and Visualization screen remain intact.
- The existing router/provider order mounts without missing-context errors.
- Visualization exposes exactly one accessible `Settings` trigger.
- The overlay is closed initially, opens from that trigger, exposes exactly one accessible `Settings` dialog, and has a stable placeholder editing boundary.
- The explicit close/discard path closes the overlay and returns focus/visibility to the underlying Visualization screen.
- Focused interaction tests, package build, dev-server smoke check, and `$METRO` `npm run ci` are green.
- No new dependency is added unless the installed Standard UI export requires it and the lockfile change is justified.
- The worker creates exactly one commit under `NOPUSH`, pushes nothing, and reports the hash plus evidence.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md` and `$WORKSPACE/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Reporting — write the rendered report to `$PROJECT/_backlog/3-now/plan-add-settings-overlay-shell/instructions/add-overlay-shell__report.md`.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

### Anti-scope

- **BPM behavior** — no BPM input, range validation, state, persistence, service, or display.
- **Time-signature behavior** — no top/bottom number inputs, validation, state, persistence, service, or display.
- **Playback behavior** — no audio, Tone.js scheduling, start/stop/pause controls, tempo/signature services, or Flash beat logic.
- **Settings ownership** — no applying, saving, resetting, or propagating settings; only the overlay visibility interaction is owned here.
- **Visualization ownership** — do not redesign the screen, add modes, alter routing, or implement visualization behavior.
- **About ownership** — no About screen, About navigation, or unrelated navigation controls.
- **Reference migration** — do not copy demo navigation, metadata, rendering/code-link systems, styles, assets, screens, or unrelated dependencies.
- **Provider duplication** — do not recreate or reorder the established router/provider boundary.
- **Scaffold ownership** — do not replace HTML, browser mount, Vite/TypeScript configuration, test bootstrap, or package scripts.
- **Shared-library extraction** — keep the overlay shell in Metro One; do not create a shared package or modify No Comply.

### Findings

- The Standard UI demo composes `Router` outside the provider root; its `ModalDialog` receives a render prop containing dialog labeling and context.
- The reference closes modal content through `context.close()` before invoking the owner callback and uses `onDiscard` for cancellation. The worker must confirm the installed API and adapt only the minimal equivalent.
- The existing screen-shell plan explicitly reserves settings for a downstream boundary, so this iteration should extend—not replace—the Visualization screen.

### Decisions

- Keep one iteration and one commit so trigger, modal/provider usage, close behavior, tests, and verification are atomic.
- Use the Standard UI modal/dialog primitive as the UI boundary; do not hand-roll a dialog or migrate the full demo.
- Use local visibility state only. Future BPM/time-signature plans own all settings data and behavior.
- Keep instructions inlined so the plan is self-contained for delegation.

### Evidence

- Focused test proves closed → open → closed interaction and accessible names.
- Existing screen-shell, hello-world, and Standard UI assertions remain green.
- Dev-server smoke check opens and closes the overlay without provider, router, focus, or runtime errors.
- Package build and `$METRO` `npm run ci` pass.

### Reporting

The worker report must include:

- completion or `BLOCKER` outcome;
- commit hash and explicit confirmation that nothing was pushed;
- complete changed-file list;
- dependency/lockfile changes and justification;
- provider/modal primitive and trigger/dialog/close interaction evidence;
- focused test, build, dev-server smoke-check, and CI commands with pass/fail results;
- explicit confirmation that BPM, time-signature, playback, About, and alternate visualization behavior were not implemented;
- blockers or follow-ups, using `NONE` when clear.

### Follow Ups

- Remove `deferDetachedDialogShow` once the upstream Standard UI modal release is installed and verified.
- [NICE_TO_HAVE] Cancel the detached-dialog `requestAnimationFrame` retry when the dialog is discarded before connection.
- [NICE_TO_HAVE] Keep exported prop types non-public unless consumed outside `types.ts`.

### Feedback

- Modal smoke checks must assert state transitions and repeated open/close cycles, not only initial route load and HTTP status.
