# Plan: Implement Metronome Settings Overlay

**ID:** `implement-metronome-settings-overlay`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the metronome settings editable from the Visualization screen.

**Description:** Implement the overlay inputs for BPM and time signature using No Comply standard-ui controls.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                               | Purpose                                    |
| ------------ | ------------------------------------------- | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                              | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                  | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                           | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                | Domain resources directory.                |

## Summary

Make the existing Settings overlay editable by adding BPM and time-signature controls that update the reactive Tempo and Signature services. The overlay shell and the playback services already exist; this plan adds the MVP inputs, validates the allowed ranges, and applies changes through the existing service accessors without introducing a parallel state path.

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

No iterations drafted yet.

## Work

### Next

Draft iterations for the BPM and time-signature inputs, then validate the plan for delegation.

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
- **Flash visualisation and Start/Stop control rebuild** — owned by the Flash plans and the delivered audible proof.
- **Persisted settings** — no storage beyond the current reactive service state.

### Evidence

- BPM and time-signature inputs render in the Settings overlay using No Comply standard-ui controls.
- BPM accepts the MVP range and invalid values are rejected or constrained according to service rules.
- Time-signature top number accepts integers `1–12`; bottom number accepts `2`, `4`, `8`, or `16`.
- Applied changes update the reactive Tempo and Signature services used by playback.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- The Settings overlay shell exists as a modal owned by `VisualizationScreen` (`SettingsTrigger` and `SettingsDialog`); it currently contains placeholder content.
- `TempoService` defaults to 100 BPM and clamps updates to 30–260 BPM rounded to two decimal places.
- `SignatureService` defaults to 4/4, supports numerators 1–12 and denominators 2, 4, 8, or 16, and rejects unsupported updates.
- The audible proof applies `tempoService.bpm()` to Tone.Transport before playback starts and uses `signatureService.num()` for beat wrapping; denominator-sensitive scheduling is not established beyond the default quarter-note schedule.

### Decisions

- **Single source of truth** — use the existing Tempo and Signature service accessors/setters; do not add a parallel settings state.
- **MVP validation** — enforce the UX MVP ranges at the input boundary and rely on service validation for defensive consistency.
- **Minimal scope** — limit this plan to editable metronome settings; defer any broader transport-timing or persistence work.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/components.md` with the settings input components and their service connections once implemented.

### Follow Ups

- **Consolidate Flash Tests** covers settings input and application behaviour.
- **Update Flash Knowledge** records the integrated screen and interaction model.

### Feedback

- None.
