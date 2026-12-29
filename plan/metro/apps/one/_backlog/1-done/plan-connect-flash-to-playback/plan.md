# Plan: Connect Flash to Playback

**ID:** `connect-flash-to-playback`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Synchronise the Flash visualisation with metronome playback.

**Description:** Connect the current beat emitted by playback services to the Flash state, updating on scheduled beat events, resetting on Stop, and preserving visual state while stopped.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Summary

Bind the rendered Flash beat spaces to the metronome's beat events: update on each scheduled beat, reset to beat 1 on Stop, and preserve the visual state while playback is stopped. Start/Stop controls and metronome orchestration were already delivered by the audible proof; this plan connects visual state only and does not duplicate the playback wiring.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the Flash-to-playback binding and visual state transitions.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Update Flash on scheduled beat events.
- Reset Flash to beat 1 on Stop.
- Preserve the visual state when playback is stopped.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Render Beat State. There must be beat spaces and states to synchronise.
- Plan: Wire Playback Services for Audible Proof (DONE) provides Start/Stop/reset and the metronome reactive beat.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Render Beat State (DONE) — `$PROJECT/_backlog/1-done/plan-render-beat-state/plan.md`
- Plan: Wire Playback Services for Audible Proof (DONE) — `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$WORKSPACE/.agents/domains/plans/index.md`
- Work — `$WORKSPACE/.agents/domains/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$WORKSPACE/.agents/domains/work/workflows/planning-work/workflow.art`
- Delegating Work — `$WORKSPACE/.agents/domains/work/workflows/delegating-work/workflow.art`
- Executing Work — `$WORKSPACE/.agents/domains/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`

## Items:

| Iteration / Instructions                                       | Status |
| -------------------------------------------------------------- | ------ |
| Iteration: Bind Flash to Metronome Beat (inlined in iteration) | `DONE` |

### Iteration: Bind Flash to Metronome Beat

**Id:** `bind-flash-to-metronome`

**Status:** `DONE`

**Purpose:** Drive the Flash beat spaces from the metronome's reactive beat.

**Description:** Pass the metronome current beat into `BeatSpaces`, keep the spaces mounted while stopped, and cover advancement and Stop reset with integration tests.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- In `$APP/src/app/screens/VisualizationScreen.tsx`, pass `currentBeat={metronomeService.currentBeat()}` to `BeatSpaces`; keep `beatsPerMeasure={signatureService.num()}`.
- Do not change the metronome, transport, or signature services: the metronome already updates its reactive beat on scheduled callbacks and resets to beat 1 on Stop.
- Keep the beat spaces rendered while playback is stopped so the stopped visual state remains visible.
- Extend `$APP/src/app/screens/VisualizationScreen.test.tsx` to cover beat advancement from scheduled callbacks, Stop reset to beat 1 with spaces still rendered, and restart after Stop.

**Instructions:**

Execute the Changes listed above in `$APP` (inside `$METRO`); do not move this plan or edit the milestone/index.

Read first:

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`
- ADR: Metro One Tone.js Playback Services — `$PROJECT/knowledge/adr/tonejs.md`
- Guides: `$METRO/_guide.md` and `$APP/_guide.md`.

Before starting:

- Confirm `BeatSpaces` accepts `currentBeat` and that `metronomeService.currentBeat()` is the only beat source.
- From `$METRO`, run `npm ci` if dependencies are not installed.

After executing:

- From `$APP`, run `npm run ci` (lint, type-check, unit tests, build).
- Verify the scheduled-callback test advances the current space, Stop resets to beat 1 and keeps the spaces rendered, and restarting schedules a single new beat.
- Commit `bind-flash-to-metronome` with the message `build(flash): Bind beat spaces to metronome playback.` and the `NOPUSH` policy; do not push.

**Dependencies:**

- Plan: Render Beat State `$PROJECT/_backlog/1-done/plan-render-beat-state/plan.md` (DONE) — beat spaces and state mapping delivered.

#### Commits:

| ID                        | Repository / Checkout / Branch     | Policy   | Commit message                                          | Hash      | Status      |
| ------------------------- | ---------------------------------- | -------- | ------------------------------------------------------- | --------- | ----------- |
| `bind-flash-to-metronome` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `build(flash): Bind beat spaces to metronome playback.` | `10d6471` | `COMMITTED` |

##### Commit: `bind-flash-to-metronome`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(flash): Bind beat spaces to metronome playback.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Starting the metronome and firing scheduled callbacks advances the current beat space.
- Stop resets the current state to beat 1 and keeps the spaces rendered.
- No new timing path or service change is introduced.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

## Work

### Next

None.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Start/Stop controls** — already delivered by the audible proof; do not rebuild them.
- **Beat-space layout and styling** — owned by **Render Beat State**.
- **Settings overlay**, **About navigation**, and **mode switching** — separate plans or excluded.

### Evidence

- Flash updates on each scheduled beat event during playback.
- Flash resets to beat 1 on Stop.
- Visual state is preserved while playback is stopped.
- Package lint, type-check, tests, and build pass for `$APP`.
- Verified in `$APP`: `npm run ci` passes (lint, type-check, unit tests, build). Browser/visual and audible checks remain human gates.

### Findings

- The audible proof already wired Start/Stop/reset to `metronomeService`, and the metronome service emits reactive beat updates on scheduled callbacks.
- The remaining integration is visual: map beat events onto the Flash states without duplicating playback orchestration.
- `BeatSpaces` is presentational and receives the beat count and current beat as props.

### Decisions

- **Single source of truth** — consume the existing metronome reactive beat; do not add a parallel timing path.
- **Stop semantics** — reset the displayed beat to beat 1 and keep the stopped visual state.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/components.md` with the Flash-to-playback binding once implemented.

### Follow Ups

- Update `$PROJECT/knowledge/design/components.md` with the Flash-to-playback binding (deferred from the `bind-flash-to-metronome` review).
- Split the beat-integration test in `$APP/src/app/screens/VisualizationScreen.test.tsx` into per-behaviour tests for advancement, Stop reset, and restart (deferred from the `bind-flash-to-metronome` review).

### Feedback

- Knowledge-to-update items were not owned by any iteration; assign an owner when planning so the knowledge update ships with the work.
