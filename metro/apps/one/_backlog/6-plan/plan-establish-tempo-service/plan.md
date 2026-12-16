# Plan: Establish Tempo Service

**ID:** `establish-tempo-service`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own tempo state and BPM validation for Metro One.

**Description:** Introduce a focused tempo service mirroring the sandbox boundary, without connecting it to scheduling or playback yet.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                          | Purpose                        |
| ------------ | ------------------------------------------------------ | ------------------------------ |
| `$WORKSPACE` | Workspace root                                         | Shared workspace resources.    |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.     |
| `$APP`       | `$METRO/apps/one`                                      | Metro One application package. |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.      |
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Tempo reference sandbox.       |

## Summary

Create the service that owns BPM state and validation.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Tempo state service.

**Changes:**

- Add a local tempo service with BPM range and update API.
- Add focused unit coverage.
- Keep it disconnected from playback and settings UI.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tone Service — `$PROJECT/_backlog/6-plan/plan-establish-tone-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Tempo sandbox — `$STUDIO`

## Items

| Iteration / Instructions        | Status  |
| ------------------------------- | ------- |
| Iteration: Create tempo service | `DRAFT` |

### Iteration: Create tempo service

**Id:** `create-tempo-service`

**Status:** `DRAFT`

**Purpose:** Provide owned BPM state.

**Description:** Establish the tempo API and validation without playback behaviour.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox tempo service.
- Add the local service and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Establish Tone Service must be `DONE`.

#### Commits

| ID                        | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| ------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `establish-tempo-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
