# Plan: Update Prototype Knowledge

**ID:** `update-prototype-knowledge`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the prototype application structure.

**Description:** Update architecture and component knowledge after the screen shell is proven.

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

Record the initial screen, overlay, navigation, and component boundaries.

## Scope

### (Scope) Knowledge: Metro One

**Record:** `$PROJECT/knowledge/`

**Role:** — Prototype architecture and component knowledge.

**Changes:**

- Create or refine `overview.md` and `components.md`.
- Capture the screen, overlay, and navigation boundaries.

## Execution Context

Execute from `$WORKSPACE/`; knowledge is maintained in the planning repository.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Design: UX MVP — `$APP/knowledge/design/ux-mvp.md`

## Items:

| Iteration / Instructions                | Status  |
| --------------------------------------- | ------- |
| Iteration: Document prototype structure | `DRAFT` |

### Iteration: Document prototype structure

**Id:** `document-prototype-structure`

**Status:** `DRAFT`

**Purpose:** Make the prototype architecture discoverable.

**Description:** Capture the stable structure produced by Phase 1.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create or refine `knowledge/design/overview.md`.
- Create or refine `knowledge/design/components.md`.
- Record screen, overlay, navigation, and UI boundaries.

**Dependencies:**

- Plan: Consolidate Prototype Tests.

## Work

### Next

Refine the prototype knowledge iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
