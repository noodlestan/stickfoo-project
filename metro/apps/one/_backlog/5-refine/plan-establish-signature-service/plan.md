# Plan: Establish Signature Service

**ID:** `establish-signature-service`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Provide Metro One with an owned, independently testable source of supported time-signature state and validation.

**Description:** Add a focused signature service under the app boundary, supporting the established numerator and denominator values. Keep it independent of tempo scheduling, audio playback, and user settings.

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

- Add a local signature service under `$APP` supporting numerators `1–12` and denominators `2`, `4`, `8`, and `16`.
- Add focused tests for supported values, rejected values, and state updates using existing test conventions.
- Keep the service independent from playback and settings UI.
- Verify through the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- An app-local signature service with the stated supported-value contract and update behavior.
- Focused automated coverage and green CI evidence.
- No playback or UI integration.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Tempo Service — `$PROJECT/_backlog/5-refine/plan-establish-tempo-service/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Signature sandbox — `$STUDIO`

## Anti-Scope

- Do not connect signature state to tempo, Tone transport, scheduling, playback, or a metronome.
- Do not add settings UI, persistence, or application-wide state integration.
- Do not broaden the supported numerator/denominator values without an upstream requirement.

## Items

| Iteration / Instructions            | Status     |
| ----------------------------------- | ---------- |
| Iteration: Create signature service | `PLANNING` |

### Iteration: Create signature service

**Id:** `create-signature-service`

**Status:** `PLANNING`

**Purpose:** Establish one testable owner for Metro One's supported time-signature value and updates.

**Description:** Establish the supported signature API and validation as an independent state service, using the values already specified for Metro One.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Read the upstream tempo service plan and inspect the signature boundary in `$STUDIO`; confirm that the reference remains consistent with the supported values.
- Add the local signature service under `$APP` and focused tests for supported/rejected values and updates.
- Run `npm run ci` from `$METRO`.

**Expected Deliverables:**

- A local signature API supporting numerators `1–12` and denominators `2`, `4`, `8`, and `16`.
- Focused automated tests and green `npm run ci` evidence.
- A concise report of changed paths, verification results, and any blocker.

**High-Level Delegation Outline:**

1. Read `$METRO/_guide.md`, the completed tempo service plan, and the relevant signature reference in `$STUDIO`.
2. Implement only the app-local signature service and tests described above under `$APP`.
3. Run `npm run ci` from `$METRO`; report changed paths, results, and blockers.
4. Create the single planned commit only after the CI check is green.

**Dependencies:**

- Establish Tempo Service — `$PROJECT/_backlog/5-refine/plan-establish-tempo-service/plan.md` — must be `DONE` before execution.

#### Commits

| ID                            | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| ----------------------------- | ---------------------------------- | -------- | ----- | ---------- |
| `establish-signature-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `establish-signature-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(signature-service): Establish validated time-signature state.`

- Add the supported signature API and focused validation tests.
- Commit only after `npm run ci` passes.

## Work

### Next

After the tempo service plan is `DONE`, derive execution-ready instructions from this outline in a later planning step; keep this plan and iteration `PLANNING` for now.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
