# Plan: Establish Screen Shell

**ID:** `establish-screen-shell`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the application’s screen structure before feature implementation.

**Description:** Create the default Visualization screen and the route/screen composition around it.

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

Create the default Visualization screen and establish the application navigation boundary.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — Application screen shell.

**Changes:**

- Add the default Visualization screen and screen composition.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`
- Example App: No Comply Standard UI Demo — `checkouts/no-comply/apps/standard-ui-demo`

## Items:

| Iteration / Instructions       | Status  |
| ------------------------------ | ------- |
| Iteration: Create screen shell | `DRAFT` |

### Iteration: Create screen shell

**Id:** `create-screen-shell`

**Status:** `DRAFT`

**Purpose:** Establish the default Visualization screen.

**Description:** Create the screen and navigation boundary while keeping Visualization as the default and only visualisation mode.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the Visualization screen.
- Establish the application screen and navigation boundary.
- Keep the visualisation mode non-switchable.

**Dependencies:**

- Plan: No Comply UI Hello World.

## Work

### Next

Refine the screen-shell iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
