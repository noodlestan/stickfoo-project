# Plan: Consolidate Playback Tests

**ID:** `consolidate-playback-tests`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Consolidate coverage for the playback service layer.

**Description:** Test audio readiness, tempo, signature, scheduling, sampling, and reset behaviour.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                              |
| ------------ | ------------------------------------------------ | ------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Workspace containing project repos.  |
| `$PROJECT`   | Metro One planning scope provided with this task | Planning artefacts for Metro One.    |
| `$METRO`     | Implementation checkout defined by the milestone | Metro One implementation repository. |

## Summary

Consolidate playback-service tests in the Metro One implementation package, following the Metro One MVP milestone.

## Upstream Work

- Milestone: Metro One MVP – `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

## Required Skills

- `write-plan` – `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` – `$WORKSPACE/.agents/skills/render-template/SKILL.md`

## Domains

- Work – `$DOMAINS/work/index.md`
- Milestones – `$DOMAINS/milestones/index.md`
- Plans – `$DOMAINS/plans/index.md`

## Resource Kinds in Scope

- Package – `$DOMAINS/packages/structures/package.art`

## Workflows

- Planning Work – `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work – `$DOMAINS/work/workflows/executing-work/workflow.art`

## Knowledge

- Guide: Stickfoo Project – `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Guide: Workspace – `$WORKSPACE/_guide.md`

## Attachments

None.

## Scope

Test the playback services in the Metro One implementation package without requiring uncontrolled audio playback.

### (Scope) Package: Metro One

**Record:** `$METRO/apps/one/package.json`

**Role:** — Implementation package for playback-service test coverage.

**Partial:**

- `canonicalName` — `@stickfoo/metro-one`
- `path` — `$METRO/apps/one/`

**Changes:**

- Test reactive tempo and signature state.
- Test schedule registration and cleanup.
- Test metronome state transitions.
- Test sample-trigger decisions without requiring uncontrolled audio playback.

**Operations:**

- Set up.
- Verify completion.

**Dependencies:**

None.

## Execution Context

Execution occurs from `$WORKSPACE/`; planning work is maintained in `$PROJECT/`, and playback-service test work is performed in `$METRO/apps/one/`.

## Items

None.

### Iteration: Consolidate Playback Tests

**Id:** `consolidate-playback-tests`

**Status:** `DRAFT`

**Purpose:** Consolidate deterministic coverage for the playback service layer.

**Description:** Test reactive tempo and signature state, schedule registration and cleanup, metronome state transitions, and sample-trigger decisions without uncontrolled audio playback.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Test reactive tempo and signature state.
- Test schedule registration and cleanup.
- Test metronome state transitions.
- Test sample-trigger decisions without requiring uncontrolled audio playback.

**Dependencies:**

- Plan: Implement Metronome Service – `$PROJECT/_backlog/5-refine/plan-implement-metronome-service/plan.md` (`PLANNING`).

#### Commits:

| ID                           | Repository / Checkout / Branch      | Policy   | Hash  | Status        |
| ---------------------------- | ----------------------------------- | -------- | ----- | ------------- |
| `consolidate-playback-tests` | Stickfoo Metro / `$METRO` / `(TBD)` | `MANUAL` | (TBD) | `PLACEHOLDER` |

##### Commit: consolidate-playback-tests

**Repository:** Stickfoo Metro

**Checkout:** `$METRO`

**Branch:** `(TBD)`

**Policy:** `MANUAL`

**Status:** `PLACEHOLDER`

**Hash:** `(TBD)`

**Message:**

TBD: consolidate playback test coverage

**Body:**

- Test reactive tempo and signature state.
- Test schedule registration and cleanup.
- Test metronome state transitions.
- Test sample-trigger decisions without uncontrolled audio playback.

## Work

### Next

Plan the `consolidate-playback-tests` iteration.

## Operating Instructions

| Operation              | Source                 | Origin | Overrides | Workflow       | Purpose                                      |
| ---------------------- | ---------------------- | ------ | --------- | -------------- | -------------------------------------------- |
| Setting Up             | `$PROJECT/_guide.md`   |        |           | Executing Work | Prepare the planning repository environment. |
| Verifying Completion   | `$PROJECT/_guide.md`   |        |           | Executing Work | Confirm the milestone work is complete.      |
| Writing Commit Message | `$WORKSPACE/_guide.md` |        |           | Planning Work  | Write a compliant commit message.            |

## Coordination

### Not In Scope

- **Flash UI and screen tests** — addressed by the Phase 3 plan to consolidate Flash tests.

### Evidence

- **Playback behaviour is covered** for tempo, signature, scheduling, metronome state, and sample-trigger decisions.
- **Tests avoid uncontrolled audio playback** when verifying sample-trigger decisions.

### Findings

- None.

### Decisions

- **Controlled audio tests** — verify sample-trigger decisions without requiring uncontrolled audio playback.

### Knowledge to Update

- None.

### Follow Ups

- None.

### Feedback

- None.
