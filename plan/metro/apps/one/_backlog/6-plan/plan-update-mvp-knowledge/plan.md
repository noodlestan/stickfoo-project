# Plan: Update MVP Knowledge

**ID:** `update-mvp-knowledge`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the knowledge base reflect the completed MVP.

**Description:** Consolidate the final application, component, UX, dependency, and Tone.js knowledge.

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

Final post-cleanup knowledge pass: verify every knowledge document against the completed MVP (application structure, components, UX, dependencies, Tone.js/musical layer, testing), complete or correct what drifted during Phases 3–4, capture any remaining stable decisions in focused ADRs, and update the knowledge index. Docs only; behaviour must not change.

## Scope

### (Scope) Knowledge: Metro One MVP

**Record:** `$APP/knowledge/index.md`

**Role:** Owns the consolidated final MVP knowledge base.

**Partial:**

- `path` — `$APP/knowledge/`

**Changes:**

- Complete `knowledge/design/overview.md`.
- Complete `knowledge/design/components.md`.
- Complete `knowledge/adr/application.md`.
- Complete `knowledge/adr/tonejs.md`.
- Capture any remaining stable decisions in focused ADRs.
- Update the knowledge index.

**Operations:**

- Review the completed MVP surface (code, tests, manifests) before recording decisions.

**Dependencies:**

- Plan: Complete MVP Cleanup (DONE) — knowledge reflects the cleaned final structure.

## Execution Context

Planning is maintained under `$PROJECT`; implementation evidence comes from `$METRO`/`$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Complete MVP Cleanup (DONE) — `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`
- Plan: Update Flash Knowledge (DONE) — `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Knowledge — design and ADR records under `$APP/knowledge/`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Delegating Work — `$DOMAINS/work/workflows/delegating-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Knowledge index — `$APP/knowledge/index.md`
- Design: Application Structure — `$APP/knowledge/design/overview.md`
- Design: Components — `$APP/knowledge/design/components.md`
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md`
- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- ADRs — `$APP/knowledge/adr/` (`stack.md`, `dependencies.md`, `tonejs.md`, `musical-service-layer.md`, `application.md`)

## Items:

No iterations drafted yet.

## Work

### Next

Refine: audit every knowledge document against the completed MVP (code, manifests, scripts, tests), then draft iterations for corrections/completions.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Prettier-check touched docs; verify every relative link and cited path resolves; run package checks only if code-adjacent verification is needed.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New behaviour or features** — this plan records the completed MVP as delivered.
- **Code cleanup** — owned by the preceding Phase 4 plans; documentation corrections only here.

### Evidence

- `knowledge/design/overview.md` and `components.md` describe the completed application, components, and dependencies without stale Phase 1 claims.
- `knowledge/adr/application.md` and `knowledge/adr/tonejs.md` are complete and consistent with the delivered system; remaining stable decisions are captured in focused ADRs.
- `knowledge/index.md` lists every document accurately; all relative links resolve.

### Findings

- Most documents were updated incrementally (port docs, Flash knowledge, architecture alignment, cleanup sweep), so drift is expected to be small and localized — the refinement audit must verify claim by claim rather than assume freshness. Known drift candidates: dependency lists in `adr/dependencies.md` after dependency removals, script/command references after normalization, and service inventories after dead-surface removal.

### Decisions

- None recorded yet — refinement proposes completion scope from audit evidence.

### Knowledge to Update

- This plan's outputs are the `$APP/knowledge/` documents themselves.

### Follow Ups

- None — this is the final Phase 4 plan; completion closes the milestone.

### Feedback

- None.
