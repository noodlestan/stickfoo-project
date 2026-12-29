# Plan: Implement Metronome Service

**ID:** `implement-metronome-service`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Compose the audio services into one metronome playback API.

**Description:** Connect tone, tempo, signature, sampler, and transport services into the MVP metronome behaviour: start, stop, beat one sample override, and reset to beat one on stop.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                        |
| ------------ | ----------------------------------------------------------- | ------------------------------ |
| `$WORKSPACE` | Workspace root                                              | Shared workspace resources.    |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.     |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application package. |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.      |
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Metronome reference sandbox.   |

## Summary

Implement the configured metronome playback service behind a small, testable API.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Metronome playback service.

**Changes:**

- Compose the established audio services behind one API.
- Extend `SamplerService.playSample` with an optional scheduled-time argument and forward it to the Tone sampler; preserve existing synchronous callers.
- Implement start/stop, beat-one sample override, and stop reset to beat one.
- Expose playback state and current beat for the application.
- Add focused unit coverage for service state, sample selection, and transport calls using mocks.
- Keep Flash and UI controls out of scope.

## Execution Context

Execute from `$METRO/`; application changes are under `$APP/`.

## Upstream Work

- Milestone: Metro One MVP – `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Transport Scheduling – `$PROJECT/_backlog/1-done/plan-establish-transport-scheduling/plan.md`

## Required Skills

- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

## Domains

- Plans – `$WORKSPACE/.agents/domains/plans/index.md`

## Resource Kinds in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Planning Work – `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Executing Work – `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`
- Delegating Work – `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`

## Knowledge

- Metro repository guide – `$METRO/_guide.md`
- UX MVP – `$PROJECT/knowledge/design/ux-mvp.md`
- Metronome sandbox – `$STUDIO`
- Prototype overview – `$PROJECT/knowledge/design/overview.md`

## Items:

| Resource / Instructions                | Status |
| -------------------------------------- | ------ |
| Iteration: Implement metronome service | `DONE` |

### Iteration: Implement metronome service

**Id:** `implement-metronome-service`

**Status:** `DONE`

**Purpose:** Compose the established playback services into the Metro One metronome API, with deterministic start, beat, and stop behaviour.

**Description:** Adapt the Studio sandbox metronome composition to the existing Metro One tone, tempo, signature, sampler, and transport services; expose playback state and beat updates, use the measure-start sample on beat one, and reset to beat one on stop.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the sandbox metronome composition and the established Metro One playback service contracts.
- Implement the Metro One metronome service using the established transport scheduling API; expose playing state and current beat.
- Trigger the measure-start sample instead of the ordinary beat sample on beat one, and trigger the ordinary beat sample on subsequent beats.
- Implement start and stop; stop playback and reset the exposed beat to beat one.
- Add focused unit tests with service/transport mocks for start, beat sample selection, state updates, stop, and reset.
- Run the package tests, build, and the repository CI verification.

**Dependencies:**

- None. The prerequisite plans for the sampler and transport scheduling are complete.

**Instructions:**

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section is mandatory.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Because these instructions are inlined in the plan, report in chat instead of creating a separate report file.
4. Generate the response and send it back to the delegator.
5. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `implement-metronome-service`, created artefacts, thumbs up). Report a blocker instead of a completion summary if blocked.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                          |
| ------------ | ----------------------------------------------------------- | ------------------------------------------------ |
| `$WORKSPACE` | Workspace root                                              | Shared workspace resources.                      |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                       |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application package.                   |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning context and application knowledge.      |
| `$STUDIO`    | `$WORKSPACE/checkouts/studio/apps/sandbox`                  | Reference sandbox for the metronome composition. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions block is self-contained.** Everything needed is in this block plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** Because these instructions are inlined, report directly in chat; no separate report file is created.
3. **User interaction is minimal.** The user expects a light confirmation: a happy face and up to 3 bullet points. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Deliver the Metro One metronome playback API by composing the established playback services, selecting the correct sample for each beat, exposing playback state, and resetting to beat one on stop.

## Mandatory Reading

- Metro repository guide — `$METRO/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Prototype overview — `$PROJECT/knowledge/design/overview.md`
- Metronome sandbox — inspect the metronome composition under `$STUDIO`
- Required skill — `$WORKSPACE/.agents/skills/agent-worker/SKILL.md`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

- Setting Up — follow `$METRO/_guide.md`.
- Verifying Completion — follow `$METRO/_guide.md`.

## Changes

Implement the metronome service and focused tests within `$APP`, adapting the existing sandbox composition and Metro One service contracts without adding UI or Flash work.

- Step 1 / 2 — Implement and test the metronome service.
- Step 2 / 2 — Commit `implement-metronome-service`.

## Steps

### Step 1 / 2 — Implement and test the metronome service

1. Inspect the metronome composition in `$STUDIO` and the established tone, tempo, signature, sampler, and transport services in `$APP`. Reuse their public contracts and lifecycle; do not introduce a parallel timer or transport.
2. Make the minimal sampler contract change needed for scheduled playback: add an optional scheduled-time parameter to `SamplerService.playSample` and pass it through to the Tone sampler's `triggerAttackRelease` call; keep existing callers working when the parameter is omitted.
3. Implement the metronome service in the existing service/module conventions under `$APP`. It must:
   - expose whether playback is active and the current beat;
   - start playback through the established transport/scheduling service;
   - trigger the measure-start sample on beat one and the ordinary beat sample on later beats at the scheduled audio time;
   - stop playback and reset the current beat to one.
4. Add focused unit tests with mocks. Cover start and playback state, beat-one versus subsequent-beat sample selection, scheduled-time forwarding, beat updates, stop, and reset to beat one. Ensure tests assert the established service interactions rather than implementation details.
5. Run the package test and build commands, then the repository CI command described by `$METRO/_guide.md`. Report exact commands and results; do not claim audible output was verified by headless tests.

#### Commit: `implement-metronome-service`

**Policy:** NOPUSH — create the commit, do not push.

**Message:**

`build(one): Implement metronome playback service.`

## Final Verification

**Instructions:**

- Verify playback state and beat-one sample selection are covered by focused tests.
- Verify stop halts the established transport and resets the exposed beat to one.
- Verify package tests, build, and repository CI pass; report exact commands and any limitations.
- Verify the commit follows the NOPUSH policy.
- Report according to the "How to Report Back to the Delegator" instructions.

#### Commits

| ID                            | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| ----------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `implement-metronome-service` | Stickfoo Metro / `$METRO` / branch | `NOPUSH` | `d8ceb0d` | `COMMITTED` |

##### Commit: implement-metronome-service

**Repository:** Stickfoo Metro

**Message:**

`build(one): Implement metronome playback service.`

## Work

### Next

No further iterations; the metronome playback service is implemented and verified.

### Blockers

None.

## Operating Instructions

| Operation            | Source             | Origin | Overrides | Workflow       | Purpose                                                                            |
| -------------------- | ------------------ | ------ | --------- | -------------- | ---------------------------------------------------------------------------------- |
| Setting Up           | `$METRO/_guide.md` |        |           | Executing Work | Prepare the execution environment.                                                 |
| Verifying Completion | `$METRO/_guide.md` |        |           | Executing Work | Confirms that the work item has been completed and satisfies its intended outcome. |

## Coordination

### Not In Scope

- **Flash overlay / UI controls** — Out of scope for this service plan; handled by separate Metro One MVP work.
- **Sampler/transport feature expansion** — Only the minimal sampler scheduled-time parameter is permitted; no new transport, sample loading, scheduling model, or UI work.

### Evidence

- **Focused service tests** — Cover start, playback state, beat-one sample selection, scheduled-time forwarding, stop during pending startup, and reset-to-one behaviour.
- **Package verification** — Package tests, build, and repository CI pass.
- **Review evidence** — The delayed-start regression test verifies stop invalidates pending startup; final review passed with no remaining findings.

### Findings

- **Sandbox is reference-only** — `$STUDIO` metronome composition informs structure, but Metro One must use its own established service contracts.

### Decisions

- **Compose existing services** — Reuse established tone, tempo, signature, sampler, and transport services; no parallel timer/transport.
- **Scheduled sampler playback** — Extend the sampler contract minimally with optional scheduled time; beat callbacks retain `scheduledTime`.
- **Beat one reset on stop** — Stop halts playback and resets exposed beat to one.

### Knowledge to Update

- None.

### Follow Ups

- **UI/Flash integration** — Wire metronome service into Metro One UI and Flash overlay in downstream work.

### Feedback

- Confirm that composed service contracts support scheduled-time playback before delegating work that requires it.
