# Plan: Complete MVP Cleanup

**ID:** `complete-mvp-cleanup`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prepare the MVP repository for the next milestone.

**Description:** Complete cleanup of configuration, dependencies, documentation links, and temporary implementation details.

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

Sweep the delivered MVP for leftover prototype assumptions and repository hygiene: unused dependencies and files, unnormalized scripts/preview commands, broken or stale documentation links, and temporary implementation details that should not ship into the next milestone. Behaviour must not change.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the MVP cleanup.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Remove unused dependencies and files.
- Normalize scripts and local preview commands.
- Confirm no prototype-only assumptions remain.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plans: Refactor MVP Structure (DONE), Consolidate MVP Test Coverage (DONE).

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Refactor MVP Structure (DONE) — `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`
- Plan: Consolidate MVP Test Coverage (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`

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

- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md`
- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`

## Items:

No iterations drafted yet.

## Work

### Next

Refine: audit dependencies, files, scripts, documentation links, and prototype-only assumptions against the current repository, then draft iterations.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP` and at `$METRO` root as applicable).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — cleanup preserves behaviour and test outcomes.
- **New features** — later roadmap milestones own additions.
- **Upstream fixes** — sanctioned temporary workarounds pending upstream releases (for example `deferDetachedDialogShow`) stay unless the fixed release is installed by this plan's audit evidence.

### Evidence

- Unused dependencies and files identified by the audit are removed (lockfile regenerated if dependencies change).
- Scripts and local preview commands are normalized with no duplicated or dead entries.
- Documentation links resolve; no prototype-only assumptions remain (or each remaining one is explicitly sanctioned in the debt document).
- Package lint, type-check, tests, and build pass for `$APP` and root CI passes.

### Findings

- Previous plans deferred specific leftovers here: unused API surface was removed by Refactor MVP Structure, but dependency/file/script hygiene and documentation-link verification have not been audited since the port. The refinement audit must re-verify each candidate against current imports and manifests before proposing removal.

### Decisions

- None recorded yet — refinement proposes cleanup scope from audit evidence.

### Knowledge to Update

- `$APP/knowledge/design/workarounds-and-technical-debt.md` — retire or amend items this plan resolves.

### Follow Ups

- **Update MVP Knowledge** — final post-cleanup knowledge pass.

### Feedback

- None.
