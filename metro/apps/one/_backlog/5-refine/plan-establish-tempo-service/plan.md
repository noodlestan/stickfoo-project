# Plan: Establish Tempo Service

**ID:** `establish-tempo-service`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Provide Metro One with an owned, independently testable source of tempo state and BPM validation.

**Description:** Add a focused tempo service under the app boundary, using the sandbox's supported BPM rules and existing application conventions. Keep tempo state independent of Tone transport, scheduling, playback, and user settings.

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

- Add a local tempo service under `$APP` with an update API and BPM validation matching `$STUDIO`.
- Add focused tests for accepted/rejected values and state updates using existing test conventions.
- Keep the service independent from playback and settings UI.
- Verify through the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- An app-local tempo service with sandbox-aligned BPM constraints and update behavior.
- Focused automated coverage and green CI evidence.
- No playback or UI integration.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tone Service — `$PROJECT/_backlog/5-refine/plan-establish-tone-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Tempo sandbox — `$STUDIO`

## Anti-Scope

- Do not connect tempo state to Tone transport, scheduling, audio playback, or a metronome.
- Do not add settings UI, persistence, subscriptions, or cross-application state unless a later plan requires them.
- Do not invent BPM limits; use the supported range and validation behavior established by `$STUDIO`.

## Items

| Iteration / Instructions        | Status     |
| ------------------------------- | ---------- |
| Iteration: Create tempo service | `PLANNING` |

### Iteration: Create tempo service

**Id:** `create-tempo-service`

**Status:** `PLANNING`

**Purpose:** Establish one testable owner for Metro One's valid BPM value and updates.

**Description:** Mirror the tempo boundary and BPM validation in `$STUDIO` without binding the service to Tone.js or product-facing controls.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read the upstream Tone service plan and inspect the tempo boundary in `$STUDIO`; confirm the supported BPM rules rather than assuming a range.
- Add the local tempo service under `$APP` and focused tests for validation and update behavior.
- Run `npm run ci` from `$METRO`.

**Expected Deliverables:**

- A local tempo API and validation matching the reference boundary.
- Focused automated tests and green `npm run ci` evidence.
- A concise report of changed paths, verification results, and any blocker.

**High-Level Delegation Outline:**

1. Read `$METRO/_guide.md`, the completed Tone service plan, and the relevant tempo reference in `$STUDIO`.
2. Implement only the app-local tempo service and tests described above under `$APP`.
3. Run `npm run ci` from `$METRO`; report changed paths, results, and blockers.
4. Create the single planned commit only after the CI check is green.

**Dependencies:**

- Establish Tone Service — `$PROJECT/_backlog/5-refine/plan-establish-tone-service/plan.md` — must be `DONE` before execution.

#### Commits

| ID                        | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| ------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `establish-tempo-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `establish-tempo-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(tempo-service): Establish validated BPM state.`

- Add the sandbox-aligned tempo API and focused validation tests.
- Commit only after `npm run ci` passes.

## Work

### Next

After the Tone service plan is `DONE`, derive execution-ready instructions from this outline in a later planning step; keep this plan and iteration `PLANNING` for now.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
