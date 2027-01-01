# Plan: Consolidate Application Architecture

**ID:** `consolidate-application-architecture`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Stabilise the application architecture after the MVP surfaces exist.

**Description:** Ensure screens, overlays, services, and components have clear ownership and dependencies after the Flash MVP, settings, and the ported musical service layer landed.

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

Audit the delivered application (screens, settings overlay, Flash, and the ported musical services) for boundary clarity and accidental cross-layer dependencies, remove or explicitly sanction the accidental ones, and align the design knowledge with the resulting ownership model. Behaviour must not change.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated application architecture.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Define screen, overlay, and service boundaries explicitly.
- Remove accidental cross-layer dependencies found by the audit (for example the `time/` ↔ `services/Timeline` lookup cycle and `makeMeasures` importing from the Signature service; SettingsForm writing the sounding store directly).
- Verify and align `knowledge/design/overview.md` and `knowledge/design/components.md` with the resulting boundaries.
- Verify `knowledge/adr/application.md` against the final ownership model.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- All Phase 1–3 capability plans (DONE), including Plan: Port Studio Service Layer and Plan: Update Flash Knowledge.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Port Studio Service Layer (DONE) — `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`
- Plan: Update Flash Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Delegating Work — `$DOMAINS/work/workflows/delegating-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (debt items D1, D2, D6, D8 are audit starting points)
- Design: Metro One Application Structure — `$APP/knowledge/design/overview.md`
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- ADR: Metro One Musical Service Layer — `$APP/knowledge/adr/musical-service-layer.md`
- ADR: Metro One Application — `$APP/knowledge/adr/application.md`

## Items:

No iterations drafted yet.

## Work

### Next

Refine: audit current boundaries and cross-layer dependencies from the code, then draft iterations (boundary fixes, then knowledge alignment).

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — boundary work must preserve current behaviour and test outcomes.
- **Structure refactoring** — naming/module-boundary/dead-code cleanup is owned by Plan: Refactor MVP Structure.
- **Test consolidation** — owned by Plan: Consolidate MVP Test Coverage.

### Evidence

- Screen, overlay, and service boundaries are documented and match the code.
- Accidental cross-layer dependencies identified by the audit are removed or explicitly sanctioned in the design documents.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- The ported layer introduced known seams (see workarounds-and-technical-debt D1/D2/D6/D8): split sounding-signature ownership, import-time seeding, `CurrentMeasure` live-memo divergence, and the `time/` ↔ Timeline/Signature folder cycle. The refinement audit must confirm which are accidental in the current code and scope their removal accordingly.
- `overview.md`, `components.md`, and `adr/application.md` now exist (updated during the port and Flash knowledge plans); this plan verifies and aligns them rather than creating them.

### Decisions

- None recorded yet — refinement proposes boundary decisions from audit evidence.

### Knowledge to Update

- `$APP/knowledge/design/overview.md` and `$APP/knowledge/design/components.md` — align with final boundaries.
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — retire debt items this plan resolves.

### Follow Ups

- **Refactor MVP Structure** — executes the structural cleanup this plan bounds.

### Feedback

- None.
