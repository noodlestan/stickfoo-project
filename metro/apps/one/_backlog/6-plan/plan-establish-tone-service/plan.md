# Plan: Establish Tone Service

**ID:** `establish-tone-service`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Own the Tone.js context and audio unlock boundary for Metro One.

**Description:** Extract a reusable Tone service from the hello-world proof, following the sandbox boundary without implementing metronome playback.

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

- Add a local Tone service module with explicit start/unlock API.
- Consume the service from the application boundary.
- Add focused unit coverage through existing conventions.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Tone.js Audio Hello World — `$PROJECT/_backlog/6-plan/plan-tonejs-audio-hello-world/plan.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Tone.js sandbox — `$STUDIO`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`

## Items

| Iteration / Instructions       | Status  |
| ------------------------------ | ------- |
| Iteration: Create Tone service | `DRAFT` |

### Iteration: Create Tone service

**Id:** `create-tone-service`

**Status:** `DRAFT`

**Purpose:** Provide one owned Tone.js context boundary.

**Description:** Replace the hello-world proof with a reusable service while preserving the browser unlock proof.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox service boundary.
- Add the local service module and tests.
- Verify build, tests, and CI.

**Dependencies:**

- Tone.js Audio Hello World must be `DONE`.

#### Commits

| ID                       | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| ------------------------ | ---------------------------------- | -------- | ----- | ------------- |
| `establish-tone-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
