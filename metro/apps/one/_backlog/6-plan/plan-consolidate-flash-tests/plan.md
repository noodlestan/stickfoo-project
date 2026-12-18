# Plan: Consolidate Flash Tests

**ID:** `consolidate-flash-tests`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consolidate coverage for the complete MVP interaction surface.

**Description:** Test Flash rendering, playback synchronisation, settings editing, controls, and About navigation.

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

Consolidate automated coverage for the integrated Flash MVP interaction surface: beat-state rendering, playback synchronisation, settings editing, Start/Stop/reset controls, and Visualization/About navigation. This plan brings the existing and newly delivered MVP behaviours under one coherent test pass after the Flash UI and settings work are in place.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated MVP interaction-surface tests.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Test beat-state rendering.
- Test settings overlay input and application.
- Test Start/Stop and Flash reset.
- Test Visualization/About navigation.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Render Flash Screen (DRAFT). Flash regions and screen layout must exist.
- Plan: Render Beat State (DRAFT). Beat-state rendering must exist.
- Plan: Connect Flash to Playback (DRAFT). Playback-to-Flash synchronisation must exist.
- Plan: Implement Metronome Settings Overlay (DRAFT). Editable BPM/signature inputs must exist.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`
- Plan: Render Flash Screen (DONE) — `$PROJECT/_backlog/1-done/plan-render-flash-screen/plan.md`
- Plan: Render Beat State (DRAFT) — `$PROJECT/_backlog/4-next/plan-render-beat-state/plan.md`
- Plan: Connect Flash to Playback (DRAFT) — `$PROJECT/_backlog/4-next/plan-connect-flash-to-playback/plan.md`
- Plan: Implement Metronome Settings Overlay (DRAFT) — `$PROJECT/_backlog/5-refine/plan-implement-metronome-settings-overlay/plan.md`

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

Wait for the Flash rendering, playback binding, and settings overlay plans to deliver, then draft consolidated test iterations against the integrated MVP surface.

### Blockers

- **Flash surface not integrated** — `render-flash-screen`, `render-beat-state`, and `connect-flash-to-playback` are `DRAFT`.
- **Settings overlay not implemented** — `implement-metronome-settings-overlay` is `DRAFT`.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New product behaviour** — this plan consolidates coverage; it does not add new MVP features.
- **Browser audio/listening evidence** — automated tests do not replace the manual listening evidence already required by playback proof work.
- **Playback service or UI architecture rewrites** — limit changes to tests and minimal testability seams justified by the consolidated coverage.

### Evidence

- Beat-state rendering tests cover current, previous, and upcoming states.
- Settings tests cover BPM and time-signature input and application to reactive services.
- Start/Stop tests cover playback start, stop, and Flash reset to beat 1.
- Navigation tests cover Visualization/About flow and return path.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- Start/Stop controls and Visualization/About navigation already exist in the current app (delivered by the audible proof and Phase 1 screen shell); consolidated tests should cover these existing behaviours in the final Flash context rather than depending on the superseded Start/Stop/About implementation outlines.
- The audible proof added focused playback interaction tests; this plan consolidates coverage across the complete MVP surface once Flash and settings are integrated.

### Decisions

- **Consolidate after integration** — write the consolidated surface tests after the Flash and settings behaviours exist, avoiding speculative tests for undelivered UI.
- **Reality over milestone outline deps** — do not depend on the superseded Start/Stop and About implementation plans; depend on the actual remaining Flash/settings deliverables.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/overview.md` or `$PROJECT/knowledge/design/components.md` only if test consolidation reveals a stable naming/ownership clarification worth recording.

### Follow Ups

- **Update Flash Knowledge** captures the integrated screen and interaction model after tests consolidate.

### Feedback

- None.
