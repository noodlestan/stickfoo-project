# Plan: Consolidate Playback Tests

**ID:** `consolidate-playback-tests`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Verify the playback service layer with deterministic tests.

**Description:** Consolidate deterministic tests for audio readiness, tempo, signature, scheduling, sample selection, playback state, and reset behaviour.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                              |
| ------------ | ----------------------------------------------------------- | ------------------------------------ |
| `$WORKSPACE` | Workspace root                                              | Workspace containing project repos.  |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts for Metro One.    |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Metro One implementation repository. |
| `$APP`       | `$METRO/apps/one`                                           | Metro One implementation package.    |

## Summary

Consolidate deterministic playback-service tests in the Metro One implementation package, following the Metro One MVP milestone.

## Upstream Work

- Milestone: Metro One MVP – `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

## Required Skills

- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` – `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `agent-worker` – `$WORKSPACE/.agents/skills/agent-worker/SKILL.md`

## Domains

- Work – `$DOMAINS/work/index.md`
- Milestones – `$DOMAINS/milestones/index.md`
- Plans – `$DOMAINS/plans/index.md`

## Resource Types in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Planning Work – `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work – `$DOMAINS/work/workflows/executing-work/workflow.art`

## Operations

| Operation              | Workflow       | Purpose                                      |
| ---------------------- | -------------- | -------------------------------------------- |
| Setting Up             | Executing Work | Prepare the Metro implementation repository. |
| Verifying Completion   | Executing Work | Verify the package and repository changes.   |
| Writing Commit Message | Planning Work  | Write a compliant commit message.            |

## Knowledge

- Guide: Stickfoo Project – `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Guide: Workspace – `$WORKSPACE/_guide.md`
- Guide: Stickfoo Metro – `$WORKSPACE/checkouts/stickfoo-metro/_guide.md`
- Guide: Metro One – `$WORKSPACE/checkouts/stickfoo-metro/apps/one/_guide.md`
- Conventions: TypeScript Testing – `$WORKSPACE/checkouts/stickfoo-metro/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Attachments

None.

## Scope

Test the playback services in the Metro One implementation package without requiring uncontrolled audio playback or changing production service behaviour.

### (Scope) Package: Metro One

**Record:** `$METRO/apps/one/package.json`

**Role:** — Implementation package for playback-service test coverage.

**Partial:**

- `canonicalName` — `@stickfoo/metro-one`
- `path` — `$METRO/apps/one/`

**Changes:**

- Test audio readiness and reactive tempo and signature state.
- Test schedule registration, scheduled callbacks, and cleanup.
- Test metronome playback state, beat updates, and reset behaviour.
- Test sample-trigger decisions without requiring uncontrolled audio playback.

**Operations:**

- Set up.
- Verify completion.

**Dependencies:**

None.

## Execution Context

Execution occurs from `$WORKSPACE/`; planning work is maintained in `$PROJECT/`, and playback-service test work is performed in `$METRO/apps/one/`.

## Items:

| Resource / Instructions               | Status |
| ------------------------------------- | ------ |
| Iteration: Consolidate Playback Tests | `DONE` |

### Iteration: Consolidate Playback Tests

**Id:** `consolidate-playback-tests`

**Status:** `DONE`

**Purpose:** Consolidate deterministic coverage for the existing Metro One playback service contracts.

**Description:** Verify audio readiness, tempo and signature state, transport scheduling lifecycle, metronome state and reset behaviour, and beat-one sample selection using isolated tests and controlled mocks.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Test audio readiness and reactive tempo and signature state through their public service contracts.
- Test schedule registration, callback behaviour, cancellation, and cleanup through the existing scheduling API.
- Test metronome start/stop state, beat updates, and reset to beat one.
- Test the measure-start sample decision on beat one and ordinary beat decisions on later beats.
- Keep all tests deterministic; mock Tone.js/audio boundaries and do not start uncontrolled audio playback.
- Consolidate duplicate or exploratory playback tests only where doing so preserves existing coverage and assertions.

**Instructions:**

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL`, execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

## How to Report Back to the Delegator

This section is mandatory.

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Because these instructions are inlined in the plan, report in chat instead of creating a separate report file.
4. Generate the response and send it back to the delegator.
5. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `consolidate-playback-tests`, created artefacts, thumbs up). Report a blocker instead of a completion summary if blocked.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                         |
| ------------ | ----------------------------------------------------------- | ----------------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Shared workspace resources.                     |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning context and milestone.                 |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                      |
| `$APP`       | `$METRO/apps/one`                                           | Metro One package whose tests are consolidated. |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions block is self-contained.** Everything needed is in this block plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** Because these instructions are inlined, report directly in chat; no separate report file is created.
3. **User interaction is minimal.** The user expects a light confirmation: a happy face and up to 3 bullet points. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Consolidate deterministic tests for the existing Metro One playback services, covering readiness, tempo, signature, scheduling, sample selection, playback state, and reset behaviour without uncontrolled audio playback.

## Mandatory Reading

- Metro One package guide — `$APP/_guide.md`
- Metro repository guide — `$METRO/_guide.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`
- Required skill — `$WORKSPACE/.agents/skills/agent-worker/SKILL.md`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Operating Instructions: Setting Up

Run from the Metro repository root:

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Verifying Completion

Run from the Metro repository root:

```bash
npm run ci # lint, test and build
```

## Changes

Consolidate focused tests in `$APP` for the established playback service contracts. Keep production-service changes and UI work out of scope.

- Step 1 / 2 — Consolidate deterministic playback-service tests.
- Step 2 / 2 — Commit `consolidate-playback-tests`.

## Steps

### Step 1 / 2 — Consolidate deterministic playback-service tests

1. Review the existing playback service modules and tests in `$APP`, and confirm their current public contracts. Follow the repository's existing test framework and helper layout.
2. Consolidate or add focused tests to cover:
   - audio readiness through the public readiness state;
   - reactive tempo and signature state;
   - schedule registration, callback behaviour, cancellation, and cleanup;
   - metronome start/stop state, beat updates, and reset to beat one;
   - measure-start sample selection on beat one and ordinary sample selection on later beats.
3. Keep service and Tone.js/audio boundaries controlled with the existing mock patterns. Place reusable doubles in the established test helpers and group them by source module. Do not start uncontrolled audio playback, add UI/Flash tests, or change production service behaviour. If the current service contract prevents the planned cases from being tested, report a blocker rather than broadening the implementation scope.
4. Remove duplicate or exploratory playback tests only when their coverage is retained by the consolidated tests. Keep assertions focused on observable service behaviour and established service interactions.
5. Run the repository CI command from `$METRO` and record its exact result. Do not claim that audible output was verified by headless tests.

#### Commit: `consolidate-playback-tests`

**Policy:** NOPUSH — create the commit, do not push.

**Message:**

`test(one): Consolidate playback service tests.`

## Final Verification

**Instructions:**

- Verify deterministic tests cover readiness, tempo, signature, scheduling lifecycle, metronome state/reset, and sample selection.
- Verify tests do not require uncontrolled audio playback and production service behaviour was not changed.
- Run `npm run ci` from `$METRO` and report the exact command and result.
- Verify the commit follows the NOPUSH policy.
- Report according to the "How to Report Back to the Delegator" instructions.

**Dependencies:**

- Plan: Implement Metronome Service – `$PROJECT/_backlog/1-done/plan-implement-metronome-service/plan.md` (`DONE`).

#### Commits:

| ID                           | Repository / Checkout / Branch      | Policy   | Hash      | Status      |
| ---------------------------- | ----------------------------------- | -------- | --------- | ----------- |
| `consolidate-playback-tests` | Stickfoo Metro / `$METRO` / `(TBD)` | `NOPUSH` | `93e4347` | `COMMITTED` |

##### Commit: consolidate-playback-tests

**Repository:** Stickfoo Metro

**Checkout:** `$METRO`

**Branch:** `(TBD)`

**Policy:** `NOPUSH`

**Status:** `AUTHORED`

**Hash:** `(TBD)`

**Message:**

`test(one): Consolidate playback service tests.`

**Body:**

- Test readiness, reactive service state, scheduling lifecycle, and beat/sample decisions.
- Consolidate deterministic tests without changing production service behaviour.

## Work

### Next

No further iterations; deterministic playback-service tests are consolidated and verified.

## Operating Instructions

| Operation              | Source                 | Origin | Overrides | Workflow       | Purpose                                |
| ---------------------- | ---------------------- | ------ | --------- | -------------- | -------------------------------------- |
| Setting Up             | `$METRO/_guide.md`     |        |           | Executing Work | Prepare the implementation repository. |
| Verifying Completion   | `$METRO/_guide.md`     |        |           | Executing Work | Verify package and repository changes. |
| Writing Commit Message | `$WORKSPACE/_guide.md` |        |           | Planning Work  | Write a compliant commit message.      |

## Coordination

### Not In Scope

- **Flash UI and screen tests** — addressed by the Phase 3 plan to consolidate Flash tests.
- **Production playback service changes** — owned by the prerequisite playback-service plans; this plan changes test coverage only.
- **Uncontrolled or audible audio verification** — tests isolate the audio boundary and do not claim to verify audible output.

### Evidence

- **Playback behaviour is covered** for readiness, tempo, signature, scheduling, metronome state/reset, and sample-trigger decisions.
- **Tests avoid uncontrolled audio playback** and use controlled mocks for audio boundaries.
- **Review evidence** — Intermediate beat assertions verify the sequence `1 → 2 → 1`; final review passed with no remaining findings.

### Findings

- None.

### Decisions

- **Deterministic service tests** — verify observable playback-service behaviour through existing contracts and controlled mocks, not uncontrolled audio.

### Knowledge to Update

- None.

### Follow Ups

- None.

### Feedback

- Preserve existing controlled playback coverage and add focused assertions for missing intermediate state transitions rather than duplicating tests.
