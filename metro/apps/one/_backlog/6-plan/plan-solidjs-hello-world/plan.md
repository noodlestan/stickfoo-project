# Plan: SolidJS Hello World

**ID:** `solidjs-hello-world`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that the SolidJS application renders.

**Description:** Render a single `<h1>` from the Metro One application entry.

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

Render the first SolidJS heading and verify the local application loop.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — First rendered application surface.

**Changes:**

- Render an `<h1>` and test the application entry.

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

| Iteration / Instructions  | Status  |
| ------------------------- | ------- |
| Iteration: Render heading | `DRAFT` |

### Iteration: Render heading

**Id:** `render-heading`

**Status:** `DRAFT`

**Purpose:** Confirm the SolidJS application can render.

**Description:** Render an `<h1>` from the application entry and cover it with a basic test.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the minimal SolidJS entry.
- Render an `<h1>` in the browser.
- Add the first render test.

**Dependencies:**

- Plan: Install Metro One Conventions.

## Work

### Next

Refine the heading iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
