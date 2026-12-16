# Plan: Tone.js Audio Hello World

**ID:** `tonejs-audio-hello-world`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that Metro One can schedule a Tone.js audio event.

**Description:** Add the minimal Tone.js dependency, browser audio unlock, and one focused test or smoke check that a oscillator starts without product metronome behaviour.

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

Establish the smallest safe Tone.js integration point before building audio services.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Audio integration proof.

**Changes:**

- Add the exact Tone.js dependency required by the reference sandbox.
- Add a minimal browser unlock and sound proof.
- Verify through the repository's standard checks.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan`

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Tone.js sandbox — `$STUDIO`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`

## Items

| Iteration / Instructions               | Status  |
| -------------------------------------- | ------- |
| Iteration: Prove Tone.js audio startup | `DRAFT` |

### Iteration: Prove Tone.js audio startup

**Id:** `prove-tonejs-audio-startup`

**Status:** `DRAFT`

**Purpose:** Confirm the browser can unlock and run Tone.js from Metro One.

**Description:** Add a one-shot audio proof without implementing tempo, signature, sampling, scheduling, transport, or metronome behaviour.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the Tone.js sandbox dependency and browser unlock pattern.
- Add the exact direct dependency and minimal unlock proof.
- Verify build, test, and a browser smoke check.

**Dependencies:**

- Phase 1 prototype baseline must be `DONE`.

#### Commits

| ID                         | Repository / Checkout / Branch     | Policy   | Hash  | Status        |
| -------------------------- | ---------------------------------- | -------- | ----- | ------------- |
| `tonejs-audio-hello-world` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | (TBD) | `PLACEHOLDER` |

## Work

### Next

Plan this iteration.

### Blockers

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`.
- Verifying Completion — `$METRO/_guide.md`.
