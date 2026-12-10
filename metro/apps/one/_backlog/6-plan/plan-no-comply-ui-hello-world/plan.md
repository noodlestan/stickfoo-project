# Plan: No Comply UI Hello World

**ID:** `no-comply-ui-hello-world`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that Metro One can render a No Comply standard-ui component.

**Description:** Establish the provider setup used by the Standard UI demo and render a standard-ui `<Button>` through the Metro One application entry.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable                 | Resolved Path                               | Purpose                     |
| ------------------------ | ------------------------------------------- | --------------------------- |
| `$WORKSPACE`             | Workspace root                              | Workspace containing repos. |
| `$METRO`                 | `checkouts/stickfoo-metro`                  | Implementation repository.  |
| `$APP`                   | `$METRO/apps/one`                           | Metro One application.      |
| `$NO_COMPLY_STANDARD_UI` | `checkouts/no-comply/apps/standard-ui-demo` | Reference application.      |
| `$PROJECT`               | `checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.   |

## Summary

Add the No Comply standard UI integration and render a working Button from the app root.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — UI integration package.

**Changes:**

- Add the No Comply UI dependency set and provider boundary.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Example App: No Comply Standard UI Demo — `$NO_COMPLY_STANDARD_UI`
- ADR: Dependencies — `$APP/knowledge/adr/dependencies.md`

## Items:

| Iteration / Instructions          | Status     |
| --------------------------------- | ---------- |
| Iteration: Render standard Button | `PLANNING` |

### Iteration: Render standard Button

**Id:** `render-standard-button`

**Status:** `PLANNING`

**Purpose:** Establish the No Comply standard-ui root integration as the application UI baseline.

**Description:** Add the required dependency set and provider boundary, render a standard-ui Button, and verify the component through the app’s test surface.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add the pinned No Comply UI dependency set.
- Establish the required root provider and context setup used by the reference app.
- Render a `<Button>` from `@no-comply/standard-ui`.
- Add a render test for the Button.
- Verify the app remains runnable through the standard UI provider.

**Dependencies:**

- Plan: SolidJS Hello World.

#### Commits:

| ID                         | Repository / Checkout / Branch     | Policy       | Hash  | Status        |
| -------------------------- | ---------------------------------- | ------------ | ----- | ------------- |
| `no-comply-ui-hello-world` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `PLACEHOLDER` |

##### Commit: `no-comply-ui-hello-world`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

build(metro-one): Render No Comply standard UI hello world.

## Work

### Next

Refine the standard Button iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
