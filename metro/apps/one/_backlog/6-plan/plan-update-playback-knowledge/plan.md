# Plan: Update Playback Knowledge

**ID:** `update-playback-knowledge`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the proven Metro One playback architecture.

**Description:** Record the adapted Tone.js service boundaries and scheduling model after playback tests pass.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable          | Resolved Path                                          | Purpose                        |
| ----------------- | ------------------------------------------------------ | ------------------------------ |
| `$WORKSPACE`      | Workspace root                                         | Shared workspace resources.    |
| `$PROJECT`        | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.      |
| `$METRO`          | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.     |
| `$STUDIO_SANDBOX` | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Tone.js reference application. |

## Summary

Make the proven Metro One playback architecture discoverable to later planners and workers.

## Scope

### (Scope) Knowledge: Metro One

**Record:** `$PROJECT/knowledge/`

**Role:** Playback architecture and component knowledge.

**Changes:**

- Create `$PROJECT/knowledge/adr/tonejs.md`.
- Update `$PROJECT/knowledge/design/components.md` and `$PROJECT/knowledge/design/overview.md`.
- Record `$STUDIO_SANDBOX` as the playback reference implementation.

## Execution Context

Execute from `$WORKSPACE/`; knowledge changes are limited to `$PROJECT/knowledge/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `agent-worker` — execute the implementation instructions.
- `render-template` — render the worker report when required.

### Knowledge

- Metro One planning guide — `$PROJECT/_guide.md`
- Metro One implementation guide — `$METRO/_guide.md`
- Tone.js reference application — `$STUDIO_SANDBOX`
- Playback architecture — `$PROJECT/knowledge/design/overview.md` and `$PROJECT/knowledge/design/components.md`

## Items

| Iteration / Instructions                  | Status  |
| ----------------------------------------- | ------- |
| Iteration: Document playback architecture | `DRAFT` |

### Iteration: Document playback architecture

**Id:** `document-playback-architecture`

**Status:** `DRAFT`

**Purpose:** Make the proven playback architecture discoverable.

**Description:** Capture the adapted Tone.js service boundaries and scheduling model in Metro One knowledge.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Create `knowledge/adr/tonejs.md`.
- Update `knowledge/design/components.md` and `knowledge/design/overview.md`.
- Record the Studio sandbox as the reference implementation.

**Dependencies:**

- Plan: Consolidate Playback Tests must be `DONE`.

#### Commits

| ID                          | Repository / Checkout / Branch                                      | Policy   | Hash  | Status        |
| --------------------------- | ------------------------------------------------------------------- | -------- | ----- | ------------- |
| `update-playback-knowledge` | Stickfoo Project / `$WORKSPACE/checkouts/stickfoo-project` / `main` | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Refine this iteration after Plan: Consolidate Playback Tests is `DONE`.

### Blockers

None.

## Coordination

### Not In Scope

- Playback implementation and test changes.
- Flash experience and broader MVP knowledge updates.

### Evidence

- The Tone.js ADR and design documents describe the proven playback boundaries and identify the Studio sandbox as their reference.

### Knowledge to Update

- `$PROJECT/knowledge/adr/tonejs.md`
- `$PROJECT/knowledge/design/components.md`
- `$PROJECT/knowledge/design/overview.md`

## Operating Instructions

- Setting Up — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
