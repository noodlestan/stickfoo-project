# Plan: SolidJS Hello World

**ID:** `solidjs-hello-world`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that the SolidJS application renders.

**Description:** Render a single `<h1>` from the Metro One application entry and establish the first browser render test.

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

| Iteration / Instructions  | Status     |
| ------------------------- | ---------- |
| Iteration: Render heading | `PLANNING` |

### Iteration: Render heading

**Id:** `render-heading`

**Status:** `PLANNING`

**Purpose:** Confirm the SolidJS application can render a real screen surface.

**Description:** Render an `<h1>` from the application entry, verify it in the browser, and cover the entry with a basic unit/render test.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the minimal SolidJS application entry.
- Render an `<h1>` in the browser.
- Add a render test that identifies the heading.
- Verify the development and test commands.

**Dependencies:**

- Plan: Install Metro One Conventions.

#### Commits:

| ID                    | Repository / Checkout / Branch     | Policy       | Hash  | Status        |
| --------------------- | ---------------------------------- | ------------ | ----- | ------------- |
| `solidjs-hello-world` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `PLACEHOLDER` |

##### Commit: `solidjs-hello-world`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

build(metro-one): Render SolidJS hello world.

## Work

### Next

Refine the heading iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
