# Plan: Implement Metronome Service

**ID:** `implement-metronome-service`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Compose the audio services into one metronome playback API.

**Description:** Connect tone, tempo, signature, sampler, and transport services into the MVP metronome behaviour: start, stop, beat one sample override, and reset to beat one on stop.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Metronome reference sandbox.   |

## Summary

Implement the configured metronome playback surface.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Metronome playback service.

**Changes:**

- Compose the established audio services behind one API.
- Implement start/stop, beat-one sample override, and stop reset to beat one.
- Add focused unit coverage through service mocks.
- Keep Flash and UI controls out of scope.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Transport Scheduling — `$PROJECT/_backlog/6-plan/plan-establish-transport-scheduling/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Metronome sandbox — `$STUDIO`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`

## Items

| Iteration / Instructions               | Status  |
| -------------------------------------- | ------- |
| Iteration: Implement metronome service | `DRAFT` |

### Iteration: Implement metronome service

**Id:** `implement-metronome-service`

**Status:** `DRAFT`

**Purpose:** Deliver the MVP metronome playback API.

**Description:** Compose the service boundaries into working metronome playback without UI or Flash changes.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox metronome composition.
- Add the local metronome service and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Establish Transport Scheduling must be `DONE`.

#### Commits

| ID                            | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| ----------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `implement-metronome-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
