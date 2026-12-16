# Plan: Establish Tone Service

**ID:** `establish-tone-service`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Give Metro One one reusable owner for Tone.js context lifecycle and browser audio unlocking.

**Description:** Replace the temporary hello-world proof with a focused Tone service that exposes a clear start/unlock boundary and preserves the verified browser gesture requirement. Reuse the established dependency and sandbox boundary without adding playback features.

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
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`             | Tone.js reference sandbox.     |

## Summary

Create the service that owns Tone.js context lifecycle and browser audio unlock.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Tone.js context service.

**Changes:**

- Add a local Tone service module under `$APP` with a small, explicit start/unlock API and clear ownership of context lifecycle.
- Move the hello-world proof onto the service at the application boundary, preserving user-gesture unlocking.
- Add focused tests for the service's public behavior and lifecycle using existing conventions.
- Verify through the repository's standard CI command before the single planned commit.

**Expected Deliverables:**

- A reusable Tone service and application-level use of its public API.
- Focused automated coverage for the service boundary and browser-unlock behavior that can be tested without audio hardware.
- No second Tone.js dependency; retain the dependency established by the upstream proof.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Tone.js Audio Hello World — `$PROJECT/_backlog/5-refine/plan-tonejs-audio-hello-world/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Tone.js sandbox — `$STUDIO`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`

## Anti-Scope

- Do not add tempo or time-signature state, metronome behavior, transport/scheduling, samples, looping, or settings UI.
- Do not expose Tone.js internals as a general application-wide audio framework.
- Do not change the dependency established by the hello-world plan unless repository evidence makes that necessary; report such a conflict instead.

## Items

| Iteration / Instructions       | Status     |
| ------------------------------ | ---------- |
| Iteration: Create Tone service | `PLANNING` |

### Iteration: Create Tone service

**Id:** `create-tone-service`

**Status:** `PLANNING`

**Purpose:** Centralize Tone.js startup and context ownership behind one app-local boundary.

**Description:** Extract the proven hello-world behavior into a reusable service, preserve browser user-gesture unlocking, and make lifecycle behavior testable without expanding into playback.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Compare the hello-world implementation and `$STUDIO` service boundary; follow `$METRO` conventions.
- Add the local service under `$APP` and route the existing proof through its explicit public API.
- Add focused tests for the public contract and lifecycle behavior; avoid tests that require physical audio output.
- Run `npm run ci` from `$METRO`.

**Expected Deliverables:**

- One Tone service owning context startup/unlock lifecycle, used by the app's proof boundary.
- Focused tests and green `npm run ci` evidence.
- A concise report of changed paths, verification results, and any blocker.

**High-Level Delegation Outline:**

1. Read `$METRO/_guide.md`, the completed hello-world plan, the existing proof, and the relevant service pattern in `$STUDIO`.
2. Implement only the service boundary and tests described above under `$APP`.
3. Run `npm run ci` from `$METRO`; report changed paths, results, and blockers.
4. Create the single planned commit only after the CI check is green.

**Dependencies:**

- Tone.js Audio Hello World — `$PROJECT/_backlog/5-refine/plan-tonejs-audio-hello-world/plan.md` — must be `DONE` before execution.

#### Commits

| ID                       | Repository / Checkout / Branch     | Policy   | Hash  | Status     |
| ------------------------ | ---------------------------------- | -------- | ----- | ---------- |
| `establish-tone-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `establish-tone-service`

**Repository:** Stickfoo Metro — `$METRO`

**Message:** `build(tone-service): Establish owned Tone.js context lifecycle.`

- Extract the proven startup boundary into a tested app-local service.
- Commit only after `npm run ci` passes.

## Work

### Next

After the hello-world plan is `DONE`, derive execution-ready instructions from this outline in a later planning step; keep this plan and iteration `PLANNING` for now.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
