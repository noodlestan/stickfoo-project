# Plan: Add Settings Overlay Shell

**ID:** `add-settings-overlay-shell`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the editing surface for metronome settings.

**Description:** Add an overlay opened from the Visualization screen without implementing final settings behaviour, preserving a dedicated editing surface for future controls.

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

Create the settings overlay boundary and its open/close interaction.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — Settings editing surface.

**Changes:**

- Add the overlay shell using No Comply UI primitives.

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

| Iteration / Instructions     | Status     |
| ---------------------------- | ---------- |
| Iteration: Add overlay shell | `PLANNING` |

### Iteration: Add overlay shell

**Id:** `add-overlay-shell`

**Status:** `PLANNING`

**Purpose:** Establish the settings overlay interaction and editing boundary.

**Description:** Render and open/close an overlay without yet connecting final metronome state.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create the settings overlay boundary.
- Render the overlay using No Comply UI primitives.
- Define the open/close interaction from the Visualization screen.
- Leave final BPM and time-signature behaviour to the playback/UI plans.

**Dependencies:**

- Plan: Establish Screen Shell.

#### Commits:

| ID                           | Repository / Checkout / Branch     | Policy       | Hash  | Status        |
| ---------------------------- | ---------------------------------- | ------------ | ----- | ------------- |
| `add-settings-overlay-shell` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `PLACEHOLDER` |

##### Commit: `add-settings-overlay-shell`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

build(metro-one): Add metronome settings overlay shell.

## Work

### Next

Refine the overlay-shell iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
