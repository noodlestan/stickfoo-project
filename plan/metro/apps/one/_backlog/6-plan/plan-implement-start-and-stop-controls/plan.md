# Plan: Implement Start and Stop Controls

**ID:** `implement-start-and-stop-controls`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Expose playback control in the Visualization screen.

**Description:** Confirm and complete the Start and Stop control surface in the final Flash layout, preserving the already delivered metronome wiring.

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

The audible playback proof already delivered Start and Stop controls in `VisualizationScreen`, wired them to `metronomeService`, guarded duplicate starts, surfaced startup failure, and reset the displayed beat on stop. This draft keeps only the remaining control-surface work that may still be needed after the Flash screen layout lands: place or adjust the controls within the final Flash control region and close any presentation or edge-case gaps found during integration. It does not re-plan the delivered metronome wiring.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the Start and Stop control presentation in the final Visualization/Flash screen.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Confirm Start and Stop controls remain present and usable in the final Flash control region.
- Adjust control placement or presentation only if required by the delivered Flash layout.
- Preserve the existing start, duplicate-start guard, stop, reset, and startup-failure behaviour.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Wire Playback Services for Audible Proof (DONE). Delivered the Start/Stop wiring and reset behaviour.
- Plan: Render Flash Screen (DRAFT). Reserves the control region where the final controls must sit.
- Plan: Connect Flash to Playback (DRAFT). Milestone dependency for the complete Flash playback surface.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`
- Plan: Render Flash Screen (DRAFT) — `$PROJECT/_backlog/6-plan/plan-render-flash-screen/plan.md`
- Plan: Connect Flash to Playback (DRAFT) — `$PROJECT/_backlog/6-plan/plan-connect-flash-to-playback/plan.md`
- Plan: Implement Metronome Service (DONE) — `$PROJECT/_backlog/1-done/plan-implement-metronome-service/plan.md`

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

## Items:

No iterations drafted yet.

## Work

### Next

Superseded; no further planning. Start/Stop/reset wiring and control presentation were delivered by `wire-playback-audible-proof` (DONE, human listening accepted). Close this plan.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Start/Stop metronome wiring** — already delivered by **Wire Playback Services for Audible Proof** (`metronomeService.start()/stop()`, duplicate-start guard, startup-failure state, and beat reset).
- **Playback service architecture** — no Tone, Transport, Tempo, Signature, Sampler, or Metronome service redesign.
- **Flash beat rendering and playback binding** — owned by **Render Flash Screen**, **Render Beat State**, and **Connect Flash to Playback**.
- **Settings overlay** and **About navigation** — separate Phase 3 plans.

### Evidence

- Start and Stop controls remain visible and usable in the final Visualization/Flash screen.
- Start starts the configured metronome and Stop halts playback and resets to beat 1.
- No duplicate playback wiring is introduced beyond the existing `metronomeService` integration.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- `VisualizationScreen` already renders Start and Stop controls, disables Start while playing, disables Stop while stopped, calls `metronomeService.start()/stop()`, guards duplicate starts, and surfaces a startup-error message (`$APP/src/app/screens/VisualizationScreen.tsx`).
- The audible playback proof (`wire-playback-audible-proof`, DONE) wired Start/Stop/reset to `metronomeService` and was accepted by human listening evidence.
- The milestone outline's original changes (render controls, start configured metronome, stop/reset to beat 1) are therefore largely delivered; the remaining work, if any, is presentation/placement within the final Flash control region and small edge-case polish discovered during Flash integration.

### Decisions

- **No duplicate wiring** — preserve the existing `metronomeService` Start/Stop/reset path as the single playback control path.
- **Supersession-aware planning** — do not draft implementation iterations until the Flash layout confirms a concrete remaining control-surface gap.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/components.md` only if the final Flash layout changes the Start/Stop control ownership or structure.

### Follow Ups

- **Revise or close this outline** after Flash delivery if no concrete control-surface work remains.
- **Consolidate Flash Tests** should cover Start/Stop behaviour in the final Flash screen context.

### Feedback

- None.
