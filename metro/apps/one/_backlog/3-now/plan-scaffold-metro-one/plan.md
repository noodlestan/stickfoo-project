# Plan: Scaffold Metro One

**ID:** `scaffold-metro-one`

**Status:** `WORKING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the runnable Metro One application package.

**Description:** Turn the existing workspace package scaffold into a runnable SolidJS and Vite application with a browser entry point, test entry point, and local development loop.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                          | Purpose                                 |
| ------------ | ------------------------------------------------------ | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                         | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                      | Metro One application package.          |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.               |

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

| Iteration / Instructions                                                                                       | Status    |
| -------------------------------------------------------------------------------------------------------------- | --------- |
| Iteration: Scaffold package `$PROJECT/_backlog/3-now/plan-scaffold-metro-one/instructions/scaffold-package.md` | `WORKING` |

### Iteration: Scaffold package

**Id:** `scaffold-package`

**Status:** `WORKING`

**Purpose:** Create the first runnable Metro One application surface and development loop.

**Description:** Establish the application HTML, SolidJS entry, Vite configuration, TypeScript configuration, and package scripts required to run and test the app without implementing product UI.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/3-now/plan-scaffold-metro-one/instructions/scaffold-package.md`

**Changes:**

- Create the application HTML root and a minimal SolidJS application entry.
- Configure Vite and TypeScript for Solid JSX and browser development.
- Make the existing development, build, and test scripts execute against the new app surface.
- Add only the minimal test/configuration entry needed to prove the scaffold is loadable; defer render assertions and convention wiring to dependent plans.
- Verify the app starts locally, builds, and runs its test command.

**Dependencies:**

- None.

#### Commits:

| ID                       | Repository / Checkout / Branch     | Policy       | Hash  | Status     |
| ------------------------ | ---------------------------------- | ------------ | ----- | ---------- |
| `scaffold-metro-one-app` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `AUTHORED` |

##### Commit: `scaffold-metro-one-app`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

scaffold(metro-one): Create SolidJS and Vite application shell.

## Work

### Next

Delegate the `scaffold-package` instructions.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
