# Plan: Consolidate MVP Test Coverage

**ID:** `consolidate-mvp-test-coverage`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Produce one reliable MVP test and coverage surface.

**Description:** Consolidate all phase coverage into the repository’s standard unit and integration test commands.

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

Audit the full MVP test surface as delivered phase by phase (service unit tests, playback tests, screen/settings/app suites, transport doubles), remove duplicate or exploratory tests, add missing cross-layer tests, and confirm that coverage reporting and the repository CI command exercise the whole MVP surface through the standard commands.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the consolidated MVP test and coverage surface.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Remove duplicate or exploratory tests.
- Add missing cross-layer tests.
- Confirm coverage reporting.
- Confirm the repository CI command exercises the MVP.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Refactor MVP Structure (DONE) — consolidation runs against the refactored structure.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Refactor MVP Structure (DONE) — `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`
- Plan: Consolidate Flash Tests (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-flash-tests/plan.md`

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

- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md`
- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md` (D2 mock-fidelity limits are audit starting points)

## Items:

No iterations drafted yet.

## Work

### Next

Refine: inventory the current test surface (files, counts, overlap, exploratory/prototype leftovers, cross-layer gaps, coverage/CI wiring), then draft iterations.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP`, including coverage via `test:ci`).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **New product behaviour** — test work must not change production behaviour; production fixes discovered during the audit are reported, not folded in silently.
- **Real-audio verification** — automated tests do not replace browser listening evidence (see testing-and-mocking knowledge).

### Evidence

- Duplicate or exploratory tests are removed without losing unique assertions (suite stays green).
- Missing cross-layer tests identified by the audit are added and pass.
- Coverage reporting is confirmed working through the standard commands.
- The repository CI command exercises the complete MVP surface (`npm run ci` at `$METRO` root green).

### Findings

- The suite currently passes 191 tests across 17 files via `npm run test` / `npm run test:ci` (coverage, no thresholds configured). The refinement audit must inventory overlap between phase suites (for example duplicated transport-driving helpers across screen/app tests) before proposing removals.

### Decisions

- None recorded yet — refinement proposes consolidation scope from audit evidence.

### Knowledge to Update

- `$APP/knowledge/design/testing-and-mocking.md` — reflect the consolidated surface and any double improvements.

### Follow Ups

- **Complete MVP Cleanup** — runs against the consolidated test surface.

### Feedback

- None.
