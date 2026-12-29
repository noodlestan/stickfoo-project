# Plan: Update Flash Knowledge

**ID:** `update-flash-knowledge`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the complete MVP screen and interaction model.

**Description:** Update the design knowledge after the Flash experience is integrated.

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

Update Metro One design knowledge after the Flash MVP interaction surface is integrated and covered by consolidated tests. This plan records the stable screen structure, component ownership, and interaction model, and captures stable application decisions in an application ADR.

## Scope

### (Scope) Knowledge: Metro One Design and Decisions

**Record:** `$PROJECT/knowledge/design/overview.md`

**Role:** Owns the integrated MVP screen/interaction knowledge and stable application decisions.

**Partial:**

- `path` — `$PROJECT/knowledge/`

**Changes:**

- Update `knowledge/design/overview.md`.
- Update `knowledge/design/components.md`.
- Refine `knowledge/design/ux-mvp.md`.
- Record stable application decisions in `knowledge/adr/application.md` (to be created).

**Operations:**

- Review the implemented Flash surface and consolidated tests before recording decisions.

**Dependencies:**

- Plan: Consolidate Flash Tests (DRAFT). Knowledge updates must reflect the tested, integrated surface.

## Execution Context

Planning is maintained under `$PROJECT`; implementation evidence comes from `$METRO`/`$APP` and the consolidated Flash tests.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Consolidate Flash Tests (DRAFT) — `$PROJECT/_backlog/6-plan/plan-consolidate-flash-tests/plan.md`
- Plan: Update Playback Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-playback-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Knowledge — design and ADR records under `$PROJECT/knowledge/`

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

Wait for **Consolidate Flash Tests** to complete, then draft knowledge-update iterations from the integrated Flash implementation and test evidence.

### Blockers

- **Flash surface not consolidated** — `consolidate-flash-tests` is `DRAFT`; knowledge must follow the tested integrated behaviour.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build when code-adjacent verification is needed; ensure updated knowledge paths resolve.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New Flash behaviour** — this plan records delivered behaviour; it does not implement UI or playback changes.
- **Playback architecture rewrite** — Tone.js service decisions remain owned by `knowledge/adr/tonejs.md` unless the integrated Flash work proves a necessary update.
- **MVP cleanup/refactor** — owned by later Phase 4 plans.

### Evidence

- `knowledge/design/overview.md` describes the integrated Flash screen and interaction flow.
- `knowledge/design/components.md` names the Flash-era components and their ownership/boundaries.
- `knowledge/design/ux-mvp.md` reflects the delivered MVP interaction model.
- `knowledge/adr/application.md` records stable application decisions evidenced by the integrated implementation.

### Findings

- Phase 1 and playback knowledge already exist (`overview.md`, `components.md`, `ux-mvp.md`, `adr/tonejs.md`); this plan extends them for the Flash MVP surface.
- `knowledge/adr/application.md` does not currently exist and will need to be created when stable application decisions are recorded.

### Decisions

- **Evidence first** — record only behaviour and decisions evidenced by the integrated implementation and consolidated tests.
- **Separate concerns** — keep playback service decisions in `adr/tonejs.md` and record application/screen decisions in `adr/application.md`.

### Knowledge to Update

- This plan's primary outputs are `$PROJECT/knowledge/design/overview.md`, `$PROJECT/knowledge/design/components.md`, `$PROJECT/knowledge/design/ux-mvp.md`, and `application.md` under `$PROJECT/knowledge/adr/` (to be created).

### Follow Ups

- **Record MVP Decisions** may supply specific accepted behaviour decisions to reflect in UX/ADR knowledge.
- **Update MVP Knowledge** (Phase 4) performs the final post-cleanup knowledge pass.

### Feedback

- None.
