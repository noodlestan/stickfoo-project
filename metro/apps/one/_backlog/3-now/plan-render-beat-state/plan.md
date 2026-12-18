# Plan: Render Beat State

**ID:** `render-beat-state`

**Status:** `WORKING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Render the current, previous, and upcoming beat states.

**Description:** Turn playback beat state into the Flash visual layout, one space per beat in the measure, with the specified colours and typography.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable     | Resolved Path                               | Purpose                                    |
| ------------ | ------------------------------------------- | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                              | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                  | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                           | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                | Domain resources directory.                |

## Summary

Render the Flash beat spaces from beat state: one space per beat in the measure, each showing its beat number, with current, previous, and upcoming states styled with the specified colours and typography. This plan assumes the Flash screen regions from **Render Flash Screen** exist and does not bind them to playback yet.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the Flash beat-state rendering and its visual states.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Render one space per beat in the measure.
- Display the beat number in each space.
- Apply current, previous, and upcoming states.
- Apply the specified colours and typography.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plan: Render Flash Screen (DONE). The reserved regions exist, so beat spaces can be rendered.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Render Flash Screen (DONE) — `$PROJECT/_backlog/1-done/plan-render-flash-screen/plan.md`
- Plan: Implement Metronome Service (DONE) — `$PROJECT/_backlog/1-done/plan-implement-metronome-service/plan.md`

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
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`

## Items:

| Iteration / Instructions                                           | Status |
| ------------------------------------------------------------------ | ------ |
| Iteration: Beat Spaces `./instructions/beat-spaces.md`             | `DONE` |
| Iteration: Style Beat States `./instructions/style-beat-states.md` | `DONE` |

### Iteration: Beat Spaces

**Id:** `beat-spaces`

**Status:** `DONE`

**Purpose:** Render one beat space per beat in the measure, each showing its beat number.

**Description:** Add a `BeatSpaces` component driven by the signature numerator, integrate it into the Flash beat-space region, and cover the space count and numbering with focused tests. No state colours are applied yet.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/beat-spaces.md`

**Report:** `./instructions/beat-spaces__report.md`

**Changes:**

- Add `$APP/src/app/flash/BeatSpaces.tsx` (with `BeatSpaces.module.scss` and barrel export) rendering an ordered list of beat spaces from a `beatsPerMeasure` prop; each space shows its 1-based beat number.
- Render `BeatSpaces` in the Flash beat-space region from `$APP/src/app/screens/VisualizationScreen.tsx`, passing `signatureService.num()`; keep the existing beat progress text as control status so current-beat feedback is not lost before state styling exists.
- Add focused component tests for 4/4, an odd numerator (3), and the 12-beat maximum, asserting one space per beat and the beat numbers.
- Add a screen assertion that the default route renders 4 beat spaces.
- Do not add current/previous/upcoming styling or bind to playback; Style Beat States and Connect Flash to Playback own those changes.

**Dependencies:**

- None.

#### Commits:

| ID            | Repository / Checkout / Branch     | Policy   | Commit message                                                   | Hash      | Status      |
| ------------- | ---------------------------------- | -------- | ---------------------------------------------------------------- | --------- | ----------- |
| `beat-spaces` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `build(beat-state): Render beat spaces from the time signature.` | `234e7f5` | `COMMITTED` |

##### Commit: `beat-spaces`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(beat-state): Render beat spaces from the time signature.

- Show the beat number in each space.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- The Flash beat-space region renders exactly one space per signature numerator, numbered from 1.
- Changing the signature numerator changes the number of spaces.
- No state colours or playback binding are introduced.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

### Iteration: Style Beat States

**Id:** `style-beat-states`

**Status:** `DONE`

**Purpose:** Apply the current, previous, and upcoming states to the beat spaces.

**Description:** Derive each space's state from a `currentBeat` prop and style the three states with the MVP colours and typography.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/style-beat-states.md`

**Report:** `./instructions/style-beat-states__report.md`

**Changes:**

- Extend `BeatSpaces` with a `currentBeat` prop (default 1) and set `data-state` to `is-current`, `is-previous`, or `is-upcoming` for each space.
- Style the states in `BeatSpaces.module.scss`: current white, previous gray, upcoming black; beat number centred, bold, red, and sized fluidly with the largest practical font.
- Add focused tests for the state mapping at the first, a middle, and the last beat.
- Do not read from `metronomeService`; Connect Flash to Playback supplies the live beat.

**Dependencies:**

- None.

#### Commits:

| ID                  | Repository / Checkout / Branch     | Policy   | Commit message                                                    | Hash      | Status      |
| ------------------- | ---------------------------------- | -------- | ----------------------------------------------------------------- | --------- | ----------- |
| `style-beat-states` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `build(beat-state): Style current, previous, and upcoming beats.` | `7561efc` | `COMMITTED` |

##### Commit: `style-beat-states`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(beat-state): Style current, previous, and upcoming beats.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- Beat spaces expose `is-current`, `is-previous`, and `is-upcoming` states that map to white, gray, and black respectively.
- Beat numbers are centred, bold, red, and large.
- No playback service is read by `BeatSpaces`.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

## Work

### Next

Both iterations `DONE` and reviewed `PASS`; awaiting architect close-out, the `--beats` convention decision, human visual evidence, and the knowledge update.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Playback binding** — reacting to scheduled beat events is delivered by **Connect Flash to Playback**.
- **Screen region layout** — owned by **Render Flash Screen**.
- **Settings overlay**, **About navigation**, and **mode switching** — separate plans or excluded.

### Evidence

- One space renders per beat in the configured measure, each with its beat number.
- Current, previous, and upcoming states apply the specified colours and typography.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- The metronome service already exposes reactive beat state (current beat, wraps by signature numerator, resets on stop).
- The audible proof renders only a minimal beat label; the full Flash beat layout is not implemented.
- The Flash layout and its beat-space region are established by Render Flash Screen.
- The UX MVP specifies current white, previous gray, upcoming black, and a centred bold red beat number.

### Decisions

- **State input** — `BeatSpaces` receives the beat count and current beat through props; the screen supplies `signatureService.num()` now, and Connect Flash to Playback supplies `metronomeService.currentBeat()`. No beat computation is duplicated.
- **Visual scope** — apply only the specified MVP colours and typography.
- **Staged delivery** — structure and numbering land first; state styling lands as a second commit so each change is independently reviewable.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/components.md` with the beat-space component and its states.

### Follow Ups

- **Connect Flash to Playback** binds these beat spaces to scheduled playback events.
- (NITPICK, deferred) `BeatSpaces` tests query `document.body` for list items instead of scoping to the rendered list; correctness depends on per-case cleanup.
- (SHOULD, deferred; instruction-owned) The internal SCSS custom property is `--beats`; `@noodlestan/conventions-scss` requires the `--__` internal prefix (`--__beats`). Originates in `style-beat-states.md`, which prescribed the name; architect owns the instruction decision.
- (NITPICK, deferred; design) The optional `currentBeat` default is inlined (`props.currentBeat ?? 1`) instead of the SolidJS `defaultProps`/`PickRequired` pattern; no app precedent exists and `PickRequired` is not an app dependency.
- (NITPICK, deferred; design) The red beat number on the gray previous-beat background has near-zero contrast; the UX MVP specifies both colours.

### Feedback

- None.
