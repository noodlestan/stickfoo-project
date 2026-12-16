# Plan: Establish Signature Service

**ID:** `establish-signature-service`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own time-signature state and validation for Metro One.

**Description:** Introduce a focused signature service using the supported top/bottom values, without connecting it to scheduling or settings UI.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Signature reference sandbox.   |

## Summary

Create the service that owns time-signature state.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Time-signature state service.

**Changes:**

- Add a local signature service supporting top `1–12` and bottom `2,4,8,16`.
- Add focused unit coverage.
- Keep it disconnected from playback and settings UI.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tempo Service — `$PROJECT/_backlog/6-plan/plan-establish-tempo-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Signature sandbox — `$STUDIO`

## Items

| Iteration / Instructions            | Status  |
| ----------------------------------- | ------- |
| Iteration: Create signature service | `DRAFT` |

### Iteration: Create signature service

**Id:** `create-signature-service`

**Status:** `DRAFT`

**Purpose:** Provide owned time-signature state.

**Description:** Establish the signature API and validation without playback behaviour.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox signature service.
- Add the local service and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Establish Tempo Service must be `DONE`.

#### Commits

| ID                            | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| ----------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `establish-signature-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
