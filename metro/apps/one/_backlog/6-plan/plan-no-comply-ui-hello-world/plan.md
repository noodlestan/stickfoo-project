# Plan: No Comply UI Hello World

**ID:** `no-comply-ui-hello-world`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that Metro One can render a No Comply standard-ui component.

**Description:** Establish the provider setup used by the Standard UI demo and render a standard-ui `<Button>`.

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

| Iteration / Instructions          | Status  |
| --------------------------------- | ------- |
| Iteration: Render standard Button | `DRAFT` |

### Iteration: Render standard Button

**Id:** `render-standard-button`

**Status:** `DRAFT`

**Purpose:** Establish the No Comply standard-ui root integration.

**Description:** Add the provider setup and render a standard-ui Button.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add the No Comply UI dependency set.
- Establish the required root provider setup.
- Render a `<Button>` from `@no-comply/standard-ui`.
- Add a render test for the Button.

**Dependencies:**

- Plan: SolidJS Hello World.

## Work

### Next

Refine the standard Button iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
