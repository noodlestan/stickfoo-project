# Plan: Consolidate Prototype Tests

**ID:** `consolidate-prototype-tests`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consolidate baseline application and screen coverage.

**Description:** Test rendering, screen navigation, overlay opening, and the About flow.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                               | Purpose                     |
| ------------ | ------------------------------------------- | --------------------------- |
| `$WORKSPACE` | Workspace root                              | Workspace containing repos. |
| `$METRO`     | `checkouts/stickfoo-metro`                  | Implementation repository.  |
| `$APP`       | `$METRO/apps/one`                           | Metro One application.      |
| `$PROJECT`   | `checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.   |

## Summary

Produce the Phase 1 test surface for the application shell and screen capabilities.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — Prototype test coverage.

**Changes:**

- Add tests for rendering, navigation, overlay, and About flows.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Dependency Set: Vitest — `$WORKSPACE/checkouts/registry/_records/dependency-sets/vitest.art`

## Items:

| Iteration / Instructions           | Status  |
| ---------------------------------- | ------- |
| Iteration: Test prototype baseline | `DRAFT` |

### Iteration: Test prototype baseline

**Id:** `test-prototype-baseline`

**Status:** `DRAFT`

**Purpose:** Verify Phase 1 capabilities.

**Description:** Consolidate the tests for the application shell and screen interactions.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Test the SolidJS render surface.
- Test the default Visualization screen.
- Test settings overlay and About navigation.
- Confirm the repository test command.

**Dependencies:**

- Plans: Establish Screen Shell, Add Settings Overlay Shell, Add About Screen.

## Work

### Next

Refine the prototype test iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
