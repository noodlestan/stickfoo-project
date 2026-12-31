# Plan: Implement Metronome Settings Overlay

**ID:** `implement-metronome-settings-overlay`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the metronome settings editable from the Visualization screen.

**Description:** Implement the overlay inputs for BPM and time signature using No Comply standard-ui controls.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Summary

Make the existing Settings overlay editable by adding BPM and time-signature controls that update the reactive Tempo and Signature services. The overlay shell and the playback services already exist; this plan adds the MVP inputs, validates the allowed ranges, and applies changes through the existing service accessors without introducing a parallel state path. A final pairing iteration reviews the presented controls with the user and records the presentation decisions.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the Settings overlay inputs and their connection to reactive playback services.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Add BPM input.
- Add time-signature top-number input.
- Add time-signature bottom-number input.
- Validate the MVP ranges.
- Apply changes to the reactive playback services.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Add Settings Overlay Shell (DONE). The modal shell and trigger already exist.
- Plan: Establish Tempo Service (DONE). Provides reactive BPM state and clamped updates.
- Plan: Establish Signature Service (DONE). Provides reactive signature state and validated updates.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Add Settings Overlay Shell (DONE) — `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/plan.md`
- Plan: Establish Tempo Service (DONE) — `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md`
- Plan: Establish Signature Service (DONE) — `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`
- ADR: Metro One Application Dependencies — `$PROJECT/knowledge/adr/dependencies.md`

## Items:

| Iteration / Instructions                                         | Status |
| ---------------------------------------------------------------- | ------ |
| Iteration: Tempo Input `./instructions/tempo-input.md`           | `DONE` |
| Iteration: Signature Inputs `./instructions/signature-inputs.md` | `DONE` |
| Iteration: UI Review (inlined instructions)                      | `DONE` |

### Iteration: Tempo Input

**Id:** `tempo-input`

**Status:** `DONE`

**Purpose:** Make BPM editable from the Settings overlay.

**Description:** Add a labelled BPM number input backed by the reactive Tempo service and render it inside the existing Settings dialog.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/tempo-input.md`

**Changes:**

- Add `$APP/src/app/settings/SettingsForm.tsx` with a `Field` labelled `Tempo (BPM)` wrapping a `NumberInput` bound to `tempoService.bpm()`, with `min={MIN_BPM}`, `max={MAX_BPM}`, and `step={1}`; on change, parse the value, ignore empty or non-finite input, and apply it with `tempoService.setBpm`.
- Export `SettingsForm` from `$APP/src/app/settings/index.ts`.
- Render `SettingsForm` inside `SettingsDialog`, replacing the placeholder paragraph and keeping the Close action.
- Add `$APP/src/app/settings/SettingsForm.test.tsx` covering the rendered value, applying a valid BPM, and clamping below/above the MVP range.
- Update the Settings assertions in `$APP/src/app.test.tsx` to expect the Tempo field instead of the placeholder text.
- Do not add time-signature inputs; Signature Inputs owns them.

**Dependencies:**

- None.

#### Commits:

| ID            | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------- | ---------------------------------- | -------- | --------- | ----------- |
| `tempo-input` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `1114392` | `COMMITTED` |

##### Commit: `tempo-input`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(settings): Add the tempo input to the Settings overlay.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- The Settings dialog renders a labelled Tempo (BPM) input reflecting `tempoService.bpm()`.
- Entering a valid BPM updates the Tempo service; out-of-range values are clamped by the service.
- No time-signature input is introduced.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: Signature Inputs

**Id:** `signature-inputs`

**Status:** `DONE`

**Purpose:** Make the time signature editable from the Settings overlay.

**Description:** Add a beats-per-measure number input and a beat-unit select backed by the reactive Signature service.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/signature-inputs.md`

**Changes:**

- Extend `SettingsForm` with a `Field` labelled `Beats per measure` wrapping a `NumberInput` (min 1, max 12, step 1) and a `Field` labelled `Beat unit` wrapping a `Select` with options 2, 4, 8, and 16.
- Apply valid values with `signatureService.setNum` and `signatureService.setDiv`, validating against the exported `SUPPORTED_SIG_NUMS` and `SUPPORTED_SIG_DIVS`; ignore invalid input.
- Extend `$APP/src/app/settings/SettingsForm.test.tsx` covering valid and invalid numerator input, denominator selection, and resetting the service defaults between tests.
- Extend the Settings assertions in `$APP/src/app.test.tsx` to expect all three fields.

**Dependencies:**

- Iteration: Tempo Input `tempo-input` (extends the same `SettingsForm` and test files).

#### Commits:

| ID                 | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ------------------ | ---------------------------------- | -------- | --------- | ----------- |
| `signature-inputs` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `1c7a54d` | `COMMITTED` |

##### Commit: `signature-inputs`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(settings): Add time-signature inputs to the Settings overlay.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- The Settings dialog renders Beats per measure and Beat unit controls reflecting `signatureService.num()` and `signatureService.div()`.
- Valid changes update the Signature service; unsupported values are ignored.
- The Tempo input delivered by `tempo-input` remains green.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: UI Review

**Id:** `ui-review`

**Status:** `DONE`

**Purpose:** Review the Settings overlay inputs with the user in a pair-programming session and capture the presentation decisions before the plan closes.

**Description:** Runs the app, reviews the BPM and time-signature controls one at a time, applies only the presentation adjustments agreed with the user, records the decisions in this plan, and commits any agreed changes locally.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Run the Metro One app and open the Settings overlay with the user.
- Review the Tempo (BPM), Beats per measure, and Beat unit controls, switching between `agent-pair-navigator` and `agent-pair-driver` according to who drives.
- Apply only the presentation adjustments agreed with the user.
- Capture the accepted changes, rejected ideas, and follow ups in this plan.
- Commit any agreed changes as `ui-review`; do not push.

**Instructions:**

This iteration is executed in pair programming with the user. Do not delegate it to a worker.

Before starting:

- Read `$WORKSPACE/.agents/skills/pair-programmer/SKILL.md` and the skill for the role in play: `agent-pair-navigator` when the user drives the edits, `agent-pair-driver` when you drive.
- Read `$PROJECT/knowledge/design/ux-mvp.md` and `$PROJECT/knowledge/design/components.md` for the expected settings UX and the component inventory.
- Ask the user which role they want; default to navigator while they edit.
- Confirm iterations `tempo-input` and `signature-inputs` are `DONE`; if either is not, stop and report a blocker.
- From `$METRO`, start the app with `npm run dev --workspace @stickfoo/metro-one` (or `npm run dev` from `$APP`) and open the printed URL; reuse an already running dev server when one exists.

Review loop:

1. Open Settings from the Visualization screen.
2. Review one control at a time, in this order: Tempo (BPM), Beats per measure, Beat unit.
3. For each control, check the label text, control type, current value, min/max/step, keyboard interaction, empty and invalid input behaviour, layout at the default and a narrow viewport, and that an applied value is reflected by the owning service and by playback.
4. State the finding and the proposed adjustment, then STOP and request the user's decision. Never apply a change or move to the next control before the user replies.
5. Apply only the agreed adjustments, in small batches. Before editing, state the next step and the files you intend to touch.
6. After each batch, run `npm run test` and `npm run type-check` from `$APP`, report the result, and stop for feedback again.

Capture decisions:

- Keep a running list of accepted changes, rejected ideas, and follow ups.
- At the end of the session, integrate the durable items into this plan: append agreed decisions to `### Decisions` under `## Coordination`, append deferred items to `### Follow Ups` under `## Coordination`, and synchronize the `## Items:` table and this iteration's status. Do not commit the planning repository.
- When the user accepts the current UI as is, record that no-change decision explicitly.

Finishing:

- Run `npm run ci` from `$APP` when any file changed.
- If changes were agreed, present the diff and the commit message `build(settings): Polish the Settings overlay inputs.` and wait for the user's approval before executing commit `ui-review`. Do not push.
- If nothing changed, do not commit; record the no-change decision and mark the commit blueprint `BLOCKED` with that reason.

**Dependencies:**

- Iteration: Tempo Input `tempo-input` (the BPM control must exist before review).
- Iteration: Signature Inputs `signature-inputs` (the time-signature controls must exist before review).
- User availability: the review is a pair-programming session and cannot run without the user.

#### Commits:

| ID          | Repository / Checkout / Branch     | Policy   | Hash                            | Status      |
| ----------- | ---------------------------------- | -------- | ------------------------------- | ----------- |
| `ui-review` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `2ae5f31`, `b40bb35`, `c049e32` | `COMMITTED` |

##### Commit: `ui-review`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(settings): Polish the Settings overlay inputs.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass after the agreed adjustments.
- The user approved the reviewed presentation of the Tempo, Beats per measure, and Beat unit controls.
- Service behaviour is unchanged unless the user explicitly agrees to a behaviour change; presentation changes stay within the Settings overlay.
- The pairing agent creates at most this one commit in `$METRO` after the user approves the diff and message, does not push, and reports the hash and evidence.

## Work

### Next

The `ui-review` pair session is complete and the plan is `DONE`. Beat-unit behaviour discovered during the review is tracked by Plan: Port Studio Service Layer; next downstream work is Plan: Consolidate Flash Tests.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Settings overlay shell** — the modal, trigger, and close behaviour are delivered by **Add Settings Overlay Shell**.
- **Playback engine or sample changes** — reuse the existing Tempo, Signature, Transport, Sampler, Tone, and Metronome services.
- **Flash visualisation and Start/Stop control rebuild** — owned by the Flash plans and the delivered audible proof; the Start/Stop and About-button outlines are superseded.
- **Persisted settings** — no storage beyond the current reactive service state.

### Evidence

- BPM and time-signature inputs render in the Settings overlay using No Comply standard-ui controls.
- BPM accepts the MVP range and invalid values are rejected or constrained according to service rules.
- Time-signature top number accepts integers `1–12`; bottom number accepts `2`, `4`, `8`, or `16`.
- Applied changes update the reactive Tempo and Signature services used by playback.
- The user reviewed the Settings overlay in a pairing session and accepted or adjusted each control; the decisions are recorded in this plan.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- The Settings overlay shell exists as a modal owned by `VisualizationScreen` (`SettingsTrigger` and `SettingsDialog`); at planning time it contained placeholder content, since replaced by `SettingsForm` (`tempo-input`).
- `TempoService` defaults to 100 BPM and clamps updates to 30–260 BPM rounded to two decimal places.
- `SignatureService` defaults to 4/4, supports numerators 1–12 and denominators 2, 4, 8, or 16, and rejects unsupported updates.
- The audible proof applies `tempoService.bpm()` to Tone.Transport before playback starts and uses `signatureService.num()` for beat wrapping; denominator-sensitive scheduling is not established beyond the default quarter-note schedule.
- The Standard UI input set includes `NumberInput`, `Select`, and the `Field` wrapper, so the MVP controls need no new dependency.
- The Flash screen plan also edits `VisualizationScreen.tsx`; execute the plans sequentially to avoid overlapping edits.
- `signature-inputs` extends the same `SettingsForm` and test files as `tempo-input`; execute the two iterations sequentially.

### Decisions

- **Single source of truth** — use the existing Tempo and Signature service accessors/setters; do not add a parallel settings state.
- **MVP validation** — enforce the UX MVP ranges at the input boundary and rely on service validation for defensive consistency.
- **Live application** — apply valid input changes immediately to the reactive services; no separate Apply step.
- **Sequential inputs** — execute `signature-inputs` after `tempo-input` because both edit `SettingsForm` and its tests.
- **UI review gate** — review the Settings overlay presentation with the user in a pair-programming session before the plan closes; user availability gates the session, and no presentation decisions are assumed in advance.
- **Minimal scope** — limit this plan to editable metronome settings; defer any broader transport-timing or persistence work.
- **Dialog layout (ui-review)** — dialog content is wrapped in `Flex` with `padding="m"`, `direction="column"`, `gap="l"`; fields stack with `gap="m"` and each field separates label/input with `gap="s"` (commit `2ae5f31`).
- **Reopen after ESC/backdrop (ui-review)** — ESC and backdrop dismissal bypassed `onDiscard`, leaving the parent `show` state set so reopening was a no-op; the dialog now wires the native `onClose` callback to parent state. Upstream `@no-comply` `onDiscard` was found declared but never invoked in the installed packages (commit `b40bb35`).
- **Live tempo (ui-review)** — BPM changes apply from the next beat during playback instead of requiring stop/start (commit `c049e32` interim per-beat sync; the port plan replaces it with Transport-owned sync).
- **Beat unit (ui-review)** — changing the beat unit has no effect because playback schedules quarter notes only; the correct fix is the Studio service-layer port (Plan: Port Studio Service Layer), where `div` scales measure length in quarters (unit 8 clicks twice as fast at the same BPM) and signature changes apply at the next loop. Presentation of the three controls was otherwise accepted; no further polish was agreed in the session.

### Knowledge to Update

- `$PROJECT/knowledge/design/components.md` gains the settings input components and their service connections; the **Update Flash Knowledge** follow-up owns the final write once the UI review is integrated.

### Follow Ups

- **Consolidate Flash Tests** covers settings input and application behaviour.
- **Port Studio Service Layer** (`$PROJECT/_backlog/6-plan/plan-port-studio-service-layer/plan.md`) — resolves the beat-unit no-op and supersedes the interim live-tempo sync by porting the Studio Sandbox timeline/scheduler into Metro One.
- **Upstream `onDiscard`** — remove reliance on `onDiscard` (and revisit `deferDetachedDialogShow`) when the fixed `@no-comply/standard-ui` release lands; `onClose` wiring remains the reliable dismissal sync.
- **Update Flash Knowledge** records the integrated screen and interaction model.
- Revisit any presentation findings the user defers during the UI review.
- **Settings input clamping UX** (nitpick, deferred to `ui-review`): per-keystroke clamping fights multi-digit entry (from an empty field, typing `150` can land on `260`), and unsupported typed values stay visible until the next reactive update; consider applying the value on blur/commit or keeping raw input state while editing.
- **Signature UI bounds** (nitpick): `min=1`/`max=12` literals in `SettingsForm` duplicate `SUPPORTED_SIG_NUMS`; derive the bounds from the exported list to avoid drift.
- **Settings form test precision** (nitpick): the unsupported-numerator case starts from the default, so it cannot distinguish "ignored" from "reset to default"; change the service value before typing an invalid value.
- **Settings form test typing** (nitpick): `findControl<T>` uses an unchecked cast; a wrong generic silently yields the wrong type.
- **Settings form live update test** (nitpick): no test covers service→control updates after render; the current-signature test only sets values before rendering.

### Feedback

- Worker delegation report listed changed files as bullets instead of the table anchored on `## Goals` required by the instructions-report template.
