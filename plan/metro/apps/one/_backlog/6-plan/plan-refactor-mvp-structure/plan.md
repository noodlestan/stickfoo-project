# Plan: Refactor MVP Structure

**ID:** `refactor-mvp-structure`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Remove prototype structure that should not remain in the MVP.

**Description:** Refactor naming, module boundaries, state ownership, and dependency wiring without changing behaviour.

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

After the architecture consolidation, audit the delivered code for prototype leftovers and structural debt — dead code and unused exports, duplicated state transitions, unnormalized package boundaries, and the deferred dependency-wiring remedy — and remove or normalize them without changing behaviour. The proven Tone scheduling model (timeline, window firing, Draw UI sync) is preserved exactly.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the refactored MVP structure.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Remove dead prototype code found by the audit.
- Consolidate duplicated state transitions.
- Normalize exports and package boundaries.
- Preserve the proven Tone.js scheduling model.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Consolidate Application Architecture (DONE) — boundaries and sanctioned seams are defined there; this plan executes the structural cleanup within them.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Consolidate Application Architecture (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`
- Plan: Port Studio Service Layer (DONE) — `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`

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
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (deferred unused API surface and D2 remedy are audit starting points)
- Design: Metro One Components — `$APP/knowledge/design/components.md`
- ADR: Metro One Musical Service Layer — `$APP/knowledge/adr/musical-service-layer.md`

## Items:

No iterations drafted yet.

## Work

### Next

Refine: audit dead code, unused exports, duplicated transitions, and dependency wiring against the current code, then draft iterations.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`) after every iteration; behaviour must not change.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — refactoring preserves behaviour and test outcomes; the Tone scheduling model (timeline, window firing, loop, Draw sync) is explicitly preserved.
- **Test consolidation** — owned by Plan: Consolidate MVP Test Coverage (tests may be moved/renamed only as needed to follow moved code).
- **Cleanup polish** (scripts, docs links, temporary files) — owned by Plan: Complete MVP Cleanup.

### Evidence

- Dead prototype code and unused exports identified by the audit are removed (or explicitly sanctioned with rationale).
- Duplicated state transitions are consolidated; package boundaries are normalized.
- Package lint, type-check, tests, and build pass for `$APP` with behaviour unchanged.

### Findings

- The architecture audit deferred unused API surface to this plan: `shouldTrigger` barrel export, Transport `goTo`/`isLooping` (no production consumer) and test-only `onSkip`, unused `TIMELINE_NUM_TRAILING_MEASURES`. The refinement audit must re-verify each against current consumers before removal.
- Debt item D2's remedy (explicit entry-point graph construction, Tone transport injection) was deferred to this plan by the architecture consolidation; refinement must scope whether it belongs here or stays deferred with rationale.
- The milestone follow-up to rename the `--beats` SCSS custom property to the conventions-required `--__beats` prefix (production style + test assertion) is a candidate structural cleanup for this plan.

### Decisions

- None recorded yet — refinement proposes removal/normalization scope from audit evidence.

### Knowledge to Update

- `$APP/knowledge/design/components.md` and `workarounds-and-technical-debt.md` — reflect removed/normalized structure and retire debt items this plan resolves.

### Follow Ups

- **Consolidate MVP Test Coverage** — runs against the refactored structure.

### Feedback

- None.
