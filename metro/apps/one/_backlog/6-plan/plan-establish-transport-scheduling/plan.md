# Plan: Establish Transport Scheduling

**ID:** `establish-transport-scheduling`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own Tone.js transport lifecycle and beat scheduling for Metro One.

**Description:** Introduce the scheduling service adapted from the sandbox, exposing beat callbacks without implementing the metronome service or Flash state.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Transport reference sandbox.   |

## Summary

Create the service that schedules beats through Tone Transport.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Beat scheduling service.

**Changes:**

- Add a local transport service with start/stop, schedule, and beat callback APIs.
- Add focused unit coverage with mocked Tone Transport.
- Keep tempo, signature, and sampler integration to the metronome plan.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Sampler Service — `$PROJECT/_backlog/6-plan/plan-establish-sampler-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Transport sandbox — `$STUDIO`

## Items

| Iteration / Instructions              | Status  |
| ------------------------------------- | ------- |
| Iteration: Create transport scheduler | `DRAFT` |

### Iteration: Create transport scheduler

**Id:** `create-transport-scheduler`

**Status:** `DRAFT`

**Purpose:** Provide owned beat scheduling.

**Description:** Establish the transport API without composing tempo, signature, or sample behaviour into metronome playback.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox transport service.
- Add the local service and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Establish Sampler Service must be `DONE`.

#### Commits

| ID                               | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| -------------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `establish-transport-scheduling` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
