# Plan: Add About Screen

**ID:** `add-about-screen`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Complete the initial application screen structure.

**Description:** Add an About screen and an About button on the Visualization screen.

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

Complete the initial screen structure with About navigation.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — About screen and navigation.

**Changes:**

- Add the About screen and Visualization screen button.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`

## Items:

| Iteration / Instructions        | Status  |
| ------------------------------- | ------- |
| Iteration: Add About navigation | `DRAFT` |

### Iteration: Add About navigation

**Id:** `add-about-navigation`

**Status:** `DRAFT`

**Purpose:** Provide About navigation from the default Visualization screen.

**Description:** Create the About screen and a path to return to Visualization.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the About screen.
- Render the About button on Visualization.
- Navigate to About and back.

**Dependencies:**

- Plan: Establish Screen Shell.

## Work

### Next

Refine the About navigation iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
