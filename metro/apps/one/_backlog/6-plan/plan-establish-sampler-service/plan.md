# Plan: Establish Sampler Service

**ID:** `establish-sampler-service`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own sample loading and playback for Metro One.

**Description:** Introduce a sampler service adapted from the sandbox, supporting the ordinary beat sample and measure-start sample without transport scheduling.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Sampler reference sandbox.     |

## Summary

Create the service that owns sample selection and playback.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Sample playback service.

**Changes:**

- Add a local sampler service with ordinary and measure-start sample slots.
- Add focused unit coverage through mocks.
- Keep it disconnected from transport, tempo, and signature services.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Signature Service — `$PROJECT/_backlog/6-plan/plan-establish-signature-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Sampler sandbox — `$STUDIO`

## Items

| Iteration / Instructions          | Status  |
| --------------------------------- | ------- |
| Iteration: Create sampler service | `DRAFT` |

### Iteration: Create sampler service

**Id:** `create-sampler-service`

**Status:** `DRAFT`

**Purpose:** Provide owned sample playback.

**Description:** Establish the sampler API without transport scheduling or metronome behaviour.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox sampler service.
- Add the local service and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Establish Signature Service must be `DONE`.

#### Commits

| ID                          | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| --------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `establish-sampler-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
