# Milestone: Metro One MVP

**ID:** `milestone-metro-one-mvp`

**Status:** `PLANNING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Deliver the smallest useful Metro One metronome for practising musical timing.

**Description:** Coordinate the implementation of the configurable metronome, its audio playback, and the Flash MVP experience.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable                 | Resolved Path                               | Purpose                           |
| ------------------------ | ------------------------------------------- | --------------------------------- |
| `$WORKSPACE`             | Workspace root                              | Workspace containing all repos.   |
| `$PROJECT`               | `checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.         |
| `$METRO`                 | `checkouts/stickfoo-metro`                  | Metro One implementation repo.    |
| `$STUDIO_SANDBOX`        | `checkouts/studio/apps/sandbox`             | Tone.js example application.      |
| `$NO_COMPLY_STANDARD_UI` | `checkouts/no-comply/apps/standard-ui-demo` | No Comply UI example application. |

## Summary

Deliver the Metro One MVP from the `@stickfoo/metro-one` package so users can configure a time signature and BPM, hear the metronome, and follow the current beat in Flash.

The scope covers the Metro One planning package, its implementation package, and the repository tooling required to build and verify the MVP.

The milestone is constrained by the Metro One stack, dependency, and UX knowledge.

## Scope

### (Scope) Package: Metro One

**Record:** `$METRO/apps/one/package.json`

**Role:** — Implementation package for the MVP.

**Partial:**

- `canonicalName` — `@stickfoo/metro-one`
- `path` — `$METRO/apps/one/`

**Changes:**

- Implement the MVP metronome experience.

**Operations:**

- Set up.
- Verify completion.

**Dependencies:**

- Native wrapper selection remains TBD.

### (Scope) Repository: Stickfoo Metro

**Record:** `$METRO/_records/repository.art`

**Role:** — Hosts the Metro One implementation package.

**Partial:**

- `canonicalName` — `noodlestan/stickfoo-metro`
- `path` — `$METRO/`

**Changes:**

- Build and verify the Metro One workspace.

**Operations:**

- Set up.
- Verify completion.

**Dependencies:**

- None.

### (Scope) Repository: Stickfoo Project

**Record:** `$WORKSPACE/checkouts/stickfoo-project/_records/repository.art`

**Role:** — Hosts the Metro One planning artefacts.

**Partial:**

- `canonicalName` — `noodlestan/stickfoo-project`
- `path` — `$PROJECT/`

**Changes:**

- Track this milestone and its downstream implementation plans.

**Operations:**

- Plan work.

**Dependencies:**

- None.

## Execution Context

Execution occurs from `$WORKSPACE/`; planning work is maintained in `$PROJECT/`, and implementation work is performed in `$METRO/` under `apps/one/`.

## Context

### Upstream Work

- Planning Briefing: Metro One — `$PROJECT/knowledge/planning/briefing.md`

### Required Skills

- `write-milestone` — `$WORKSPACE/.agents/skills/write-milestone/SKILL.md`
- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md`

### Domains

- Work — `$DOMAINS/work/index.md`
- Milestones — `$DOMAINS/milestones/index.md`
- Plans — `$DOMAINS/plans/index.md`

### Resource Kinds in Scope

- Package — `$DOMAINS/packages/structures/package.art`
- Repository — `$DOMAINS/repositories/structures/repository.art`

### Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`
- Roadmapping — `$DOMAINS/roadmaps/workflows/roadmapping/workflow.art`

### Knowledge

- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- ADR: Stack — `$PROJECT/knowledge/adr/stack.md`
- ADR: Dependencies — `$PROJECT/knowledge/adr/dependencies.md`
- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Example App: Studio Sandbox — `$STUDIO_SANDBOX`
- Example App: No Comply Standard UI Demo — `$NO_COMPLY_STANDARD_UI`

## Phases

| Index | Name                 | Status     |
| ----- | -------------------- | ---------- |
| #1    | Prototype baseline   | `PLANNING` |
| #2    | Metronome playback   | `PLANNING` |
| #3    | Flash MVP experience | `PLANNING` |
| #4    | MVP verification     | `PLANNING` |

### Phase: 1 — Prototype baseline

**Goal:** Establish a runnable TypeScript, SolidJS, and Vite application baseline.

**Description:** Create the first executable Metro One application surface and local development loop.

**Status:** `PLANNING`

**Dependencies:**

- Native wrapper selection remains TBD.

### Phase: 2 — Metronome playback

**Goal:** Configure tempo and time signature and play the measure-start and beat samples.

**Description:** Implement input handling, timing, start/stop behaviour, and Tone.js audio playback.

**Status:** `PLANNING`

**Dependencies:**

- **MVP input design** — `$PROJECT/knowledge/design/ux-mvp.md`.

### Phase: 3 — Flash MVP experience

**Goal:** Show the current beat clearly in the full-screen Flash visualisation.

**Description:** Implement current, previous, and upcoming beat states with the specified beat numbering and colours.

**Status:** `PLANNING`

**Dependencies:**

- **MVP UX design** — `$PROJECT/knowledge/design/ux-mvp.md`.

### Phase: 4 — MVP verification

**Goal:** Verify the complete MVP locally and prepare it for the next release decision.

**Description:** Validate the configured inputs, audio behaviour, Stop reset, Flash states, and accessibility concerns.

**Status:** `PLANNING`

**Dependencies:**

- **Beat-one sample behaviour** remains open in the MVP design.

## Items:

| Phase | Resource / Record | Status |
| ----- | ----------------- | ------ |

The following items are not yet captured in work item documents.

### Plan: Scaffold Metro One MVP

**Status:** `DRAFT`

**Purpose:** Establish the runnable Metro One application baseline.

**Description:** Scaffold the TypeScript, SolidJS, and Vite application package.

**Changes:**

- Create the initial application surface and local development loop.

**Dependencies:**

- Native wrapper selection is not required for the initial prototype.

### Plan: Implement Metro One Playback

**Status:** `DRAFT`

**Purpose:** Provide configurable metronome playback.

**Description:** Implement inputs, timing, Tone.js audio, and Start/Stop behaviour.

**Changes:**

- Implement BPM and time-signature input.
- Play measure-start and beat samples.
- Reset playback to beat 1 on Stop.

**Dependencies:**

- None.

### Plan: Implement Flash UX

**Status:** `DRAFT`

**Purpose:** Provide the MVP beat visualisation.

**Description:** Implement the full-screen Flash visualisation and its beat states.

**Changes:**

- Display current, previous, and upcoming beats.
- Display the beat number with the specified styling.

**Dependencies:**

- None.

### Plan: Verify Metro One MVP

**Status:** `DRAFT`

**Purpose:** Verify the complete MVP experience.

**Description:** Check functional behaviour, visual states, audio timing, and accessibility.

**Changes:**

- Verify valid and invalid input handling.
- Verify Stop reset and Flash transitions.
- Resolve beat-one sample behaviour.

**Dependencies:**

- **Beat-one sample behaviour** must be decided before final MVP acceptance.

---

## Work

### Next

Draft the four implementation plans and resolve the beat-one sample behaviour.

### Blockers

- **Beat-one sample behaviour** is not yet decided.

---

## Operating Instructions

| Operation              | Source                 | Origin | Overrides | Workflow       | Purpose                                      |
| ---------------------- | ---------------------- | ------ | --------- | -------------- | -------------------------------------------- |
| Setting Up             | `$PROJECT/_guide.md`   |        |           | Executing Work | Prepare the planning repository environment. |
| Verifying Completion   | `$PROJECT/_guide.md`   |        |           | Executing Work | Confirm the milestone work is complete.      |
| Writing Commit Message | `$WORKSPACE/_guide.md` |        |           | Planning Work  | Write a compliant commit message.            |

---

## Coordination

### Not In Scope

- **Native wrapper selection** — remains TBD and is addressed by later stack research.
- **Later roadmap features** — saved setups, enhanced tempo controls, pause and elapsed/bar counters, subdivisions, tempo changes, muting, additional visualisation modes, sample management/recording, pattern mode, and song mode remain in `knowledge/planning/roadmap.md`.
- **App-store publication** — is not part of this implementation milestone.

### Evidence

- **MVP runs locally** with valid BPM and time-signature inputs.
- **Audio playback works** with distinct measure-start and beat samples.
- **Flash updates correctly** across current, previous, and upcoming beats.
- **Stop resets playback** to beat 1.

### Findings

- **The MVP is intentionally small** and keeps later controls, patterns, songs, and sample management out of scope.

### Decisions

- **TypeScript base** — TypeScript is the implementation language.
- **SolidJS and Vite** — provide the initial application framework and local build loop.
- **Tone.js** — provides metronome audio.
- **No library extraction** — defer extraction until the MVP is complete.
- **Flash** — is the MVP visualisation mode.

### Knowledge to Update

- **Architecture overview** — create `$PROJECT/knowledge/design/overview.md`.
- **Architecture components** — create `$PROJECT/knowledge/design/components.md`.
- **Application architecture ADR** — create `$PROJECT/knowledge/adr/application.md`.
- **Tone.js integration ADR** — create `$PROJECT/knowledge/adr/tonejs.md`.
- **Further ADRs** — capture additional stable architecture decisions as they emerge.
- **Stack research** — record native-wrapper findings when researched.

### Follow Ups

- Create the separate prototype milestone.
- Resolve the native wrapper framework.
- Create the later roadmap milestones.
- Hoist shared Stickfoo knowledge to the planning-repository root.

### Feedback

- None.
