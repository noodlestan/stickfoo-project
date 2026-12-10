# Plan: Scaffold Metro One

**ID:** `scaffold-metro-one`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the runnable Metro One application package.

**Description:** Turn the existing workspace package scaffold into a runnable SolidJS and Vite application.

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

Create the application entry points, Vite entry, HTML root, and TypeScript configuration for `@stickfoo/metro-one`.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — Application package to scaffold.

**Changes:**

- Add the runnable SolidJS/Vite application surface.

## Execution Context

Execute from `$METRO/`; application work is under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Guide: Metro One Planning — `$PROJECT/_guide.md`
- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`

## Items:

| Iteration / Instructions    | Status  |
| --------------------------- | ------- |
| Iteration: Scaffold package | `DRAFT` |

### Iteration: Scaffold package

**Id:** `scaffold-package`

**Status:** `DRAFT`

**Purpose:** Create the first runnable Metro One application surface.

**Description:** Establish the minimum Vite and SolidJS entry points.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the application HTML and SolidJS entry.
- Configure Vite and TypeScript.
- Confirm the app starts locally.

**Dependencies:**

- None.

## Work

### Next

Refine the scaffold iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
