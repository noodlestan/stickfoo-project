# Plan: Update Prototype Knowledge

**ID:** `update-prototype-knowledge`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the prototype application structure.

**Description:** Update architecture and component knowledge after the screen shell, settings overlay, and About screen are proven.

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

| Iteration / Instructions                | Status     |
| --------------------------------------- | ---------- |
| Iteration: Document prototype structure | `PLANNING` |

### Iteration: Document prototype structure

**Id:** `document-prototype-structure`

**Status:** `PLANNING`

**Purpose:** Make the prototype architecture and screen capabilities discoverable.

**Description:** Capture the stable structure produced by Phase 1 without documenting speculative playback architecture.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create or refine `knowledge/design/overview.md`.
- Create or refine `knowledge/design/components.md`.
- Record screen, overlay, navigation, and UI boundaries.
- Record only decisions that are stable after the prototype tests pass.

**Dependencies:**

- Plan: Consolidate Prototype Tests.

#### Commits:

| ID                           | Repository / Checkout / Branch                                      | Policy       | Hash  | Status        |
| ---------------------------- | ------------------------------------------------------------------- | ------------ | ----- | ------------- |
| `update-prototype-knowledge` | Stickfoo Project / `$WORKSPACE/checkouts/stickfoo-project` / `main` | `AUTONOMOUS` | (TBD) | `PLACEHOLDER` |

##### Commit: `update-prototype-knowledge`

**Repository:** Stickfoo Project `$WORKSPACE/checkouts/stickfoo-project`

**Message:**

docs(metro-one): Document prototype application structure.

## Work

### Next

Refine the prototype knowledge iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
