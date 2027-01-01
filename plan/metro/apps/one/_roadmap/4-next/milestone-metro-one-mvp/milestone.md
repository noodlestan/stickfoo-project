# Milestone: Metro One MVP

**ID:** `milestone-metro-one-mvp`

**Status:** `WORKING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Has Context File:** `FALSE`

**Skill:** `write-milestone`

**Purpose:** Deliver the smallest useful Metro One metronome for practising musical timing.

**Description:** Coordinate the implementation of the configurable metronome, its audio playback, and the Flash MVP experience.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable                 | Resolved Path                                    | Purpose                           |
| ------------------------ | ------------------------------------------------ | --------------------------------- |
| `$WORKSPACE`             | Workspace root                                   | Workspace containing all repos.   |
| `$PROJECT`               | `checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.         |
| `$METRO`                 | `checkouts/stickfoo-metro`                       | Metro One implementation repo.    |
| `$STUDIO_SANDBOX`        | `checkouts/studio/apps/sandbox`                  | Tone.js example application.      |
| `$NO_COMPLY_STANDARD_UI` | `checkouts/no-comply/apps/standard-ui-demo`      | No Comply UI example application. |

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

| Index | Name                 | Status  |
| ----- | -------------------- | ------- |
| #1    | Prototype baseline   | `DONE`  |
| #2    | Metronome playback   | `DONE`  |
| #3    | Flash MVP experience | `DONE`  |
| #4    | MVP consolidation    | `DRAFT` |

### Phase: 1 — Prototype baseline

**Goal:** Establish the application shell, conventions, screens, and UI integration.

**Description:** Build the smallest navigable SolidJS application from the root scaffold through a default Visualization screen, settings overlay, and About screen.

**Status:** `DONE`

**Dependencies:**

- Native wrapper selection remains TBD.

### Phase: 2 — Metronome playback

**Goal:** Establish reliable Tone.js audio, tempo, signature, sampling, and scheduling services.

**Description:** Adapt the proven Studio sandbox service boundaries for Metro One instead of designing a new timing system.

**Status:** `DONE`

**Dependencies:**

- **Tone.js integration example** — `$STUDIO_SANDBOX`.

### Phase: 3 — Flash MVP experience

**Goal:** Deliver the default Flash visualisation and its editing and navigation surfaces.

**Description:** Analyze the existing audio/UI proofs, deliver an audible and visible playback slice, then connect the playback services to the Flash visualisation, settings overlay, and About screen.

**Status:** `DONE`

**Dependencies:**

- **Metronome playback services** — Phase 2.

### Phase: 4 — MVP consolidation

**Goal:** Consolidate the complete MVP into a maintainable, tested, and documented application.

**Description:** Resolve remaining product details, refactor the prototype structure, consolidate coverage, clean up, and update the application knowledge.

**Status:** `DRAFT`

**Dependencies:**

- **Beat-one sample behaviour** — the measure-start sample replaces the ordinary beat sample on beat 1.

## Items:

| Phase | Resource / Record                                                                                                              | Status  |
| ----- | ------------------------------------------------------------------------------------------------------------------------------ | ------- |
| 1     | Plan: Scaffold Metro One `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md`                                            | `DONE`  |
| 1     | Plan: Install Metro One Conventions `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md`                      | `DONE`  |
| 1     | Plan: SolidJS Hello World `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/plan.md`                                          | `DONE`  |
| 1     | Plan: No Comply UI Hello World `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md`                                | `DONE`  |
| 1     | Plan: Establish Screen Shell `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`                                    | `DONE`  |
| 1     | Plan: Add Settings Overlay Shell `$PROJECT/_backlog/1-done/plan-add-settings-overlay-shell/plan.md`                            | `DONE`  |
| 1     | Plan: Add About Screen `$PROJECT/_backlog/1-done/plan-add-about-screen/plan.md`                                                | `DONE`  |
| 1     | Plan: Consolidate Prototype Tests `$PROJECT/_backlog/1-done/plan-consolidate-prototype-tests/plan.md`                          | `DONE`  |
| 1     | Plan: Update Prototype Knowledge `$PROJECT/_backlog/1-done/plan-update-prototype-knowledge/plan.md`                            | `DONE`  |
| 2     | Plan: Tone.js Audio Hello World `$PROJECT/_backlog/1-done/plan-tonejs-audio-hello-world/plan.md`                               | `DONE`  |
| 2     | Plan: Establish Tone Service `$PROJECT/_backlog/1-done/plan-establish-tone-service/plan.md`                                    | `DONE`  |
| 2     | Plan: Establish Tempo Service `$PROJECT/_backlog/1-done/plan-establish-tempo-service/plan.md`                                  | `DONE`  |
| 2     | Plan: Establish Signature Service `$PROJECT/_backlog/1-done/plan-establish-signature-service/plan.md`                          | `DONE`  |
| 2     | Plan: Establish Sampler Service `$PROJECT/_backlog/1-done/plan-establish-sampler-service/plan.md`                              | `DONE`  |
| 2     | Plan: Establish Transport Scheduling `$PROJECT/_backlog/1-done/plan-establish-transport-scheduling/plan.md`                    | `DONE`  |
| 2     | Plan: Implement Metronome Service `$PROJECT/_backlog/1-done/plan-implement-metronome-service/plan.md`                          | `DONE`  |
| 2     | Plan: Consolidate Playback Tests `$PROJECT/_backlog/1-done/plan-consolidate-playback-tests/plan.md`                            | `DONE`  |
| 2     | Plan: Update Playback Knowledge `$PROJECT/_backlog/1-done/plan-update-playback-knowledge/plan.md`                              | `DONE`  |
| 3     | Plan: Analyze Stackfoo Studio Audio POC `$PROJECT/_backlog/1-done/plan-analyze-stackfoo-studio-audio-poc/plan.md`              | `DONE`  |
| 3     | Plan: Analyze Studio Sandbox Playback and Visualization POC `$PROJECT/_backlog/1-done/plan-analyze-studio-sandbox-poc/plan.md` | `DONE`  |
| 3     | Plan: Wire Playback Services for Audible Proof `$PROJECT/_backlog/1-done/plan-wire-playback-audible-proof/plan.md`             | `DONE`  |
| 3     | Plan: Render Flash Screen `$PROJECT/_backlog/1-done/plan-render-flash-screen/plan.md`                                          | `DONE`  |
| 3     | Plan: Render Beat State `$PROJECT/_backlog/1-done/plan-render-beat-state/plan.md`                                              | `DONE`  |
| 3     | Plan: Connect Flash to Playback `$PROJECT/_backlog/1-done/plan-connect-flash-to-playback/plan.md`                              | `DONE`  |
| 3     | Plan: Implement Metronome Settings Overlay `$PROJECT/_backlog/1-done/plan-implement-metronome-settings-overlay/plan.md`        | `DONE`  |
| 3     | Plan: Implement Start and Stop Controls `$PROJECT/_backlog/6-plan/plan-implement-start-and-stop-controls/plan.md`              | `DONE`  |
| 3     | Plan: Implement Visualization About Button `$PROJECT/_backlog/6-plan/plan-implement-visualization-about-button/plan.md`        | `DONE`  |
| 3     | Plan: Consolidate Flash Tests `$PROJECT/_backlog/1-done/plan-consolidate-flash-tests/plan.md`                                  | `DONE`  |
| 3     | Plan: Update Flash Knowledge `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`                                    | `DONE`  |
| 4     | Plan: Port Studio Service Layer `$PROJECT/_backlog/1-done/plan-port-studio-service-layer/plan.md`                              | `DONE`  |
| 4     | Plan: Record MVP Decisions `$PROJECT/_backlog/1-done/plan-record-mvp-decisions/plan.md`                                        | `DONE`  |
| 4     | Plan: Consolidate Application Architecture `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`        | `DONE`  |
| 4     | Plan: Refactor MVP Structure `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`                                    | `DONE`  |
| 4     | Plan: Consolidate MVP Test Coverage `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`                      | `DONE`  |
| 4     | Plan: Complete MVP Cleanup `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`                                        | `DONE`  |
| 4     | Plan: Update MVP Knowledge `$PROJECT/_backlog/3-now/plan-update-mvp-knowledge/plan.md`                                         | `READY` |

Phase 1 and Phase 2 plan records, and the completed POC analysis plans, are captured under `$PROJECT/_backlog/`. The remaining Phase 3 and Phase 4 items are milestone outlines; the audible-proof plan is drafted separately.

### Plan: Scaffold Metro One

**Status:** `DRAFT`

**Purpose:** Establish the runnable Metro One application package.

**Description:** Turn the existing workspace package scaffold into a runnable SolidJS/Vite application.

**Changes:**

- Establish the app package entry points, Vite entry, HTML root, and TypeScript configuration.
- Keep the implementation under `apps/one`.

**Dependencies:**

- Native wrapper selection is not required for the web prototype.

### Plan: Install Metro One Conventions

**Status:** `DRAFT`

**Purpose:** Make the repository’s TypeScript and unit-testing conventions executable.

**Description:** Install and configure the Noodlestan TypeScript and unit-testing convention packages before feature work begins.

**Changes:**

- Install `@noodlestan/conventions-typescript`.
- Install `@noodlestan/conventions-typescript-testing`.
- Wire the convention indexes and test commands into the package.

**Dependencies:**

- Plan: Scaffold Metro One.

### Plan: SolidJS Hello World

**Status:** `DRAFT`

**Purpose:** Prove that the SolidJS application renders.

**Description:** Render a single `<h1>` from the Metro One application entry.

**Changes:**

- Create the minimal SolidJS application entry.
- Render an `<h1>` in the browser.
- Add the first render test.

**Dependencies:**

- Plan: Install Metro One Conventions.

### Plan: No Comply UI Hello World

**Status:** `DRAFT`

**Purpose:** Prove that Metro One can render a No Comply standard-ui component.

**Description:** Establish the provider setup used by the Standard UI demo and render a standard-ui `<Button>`.

**Changes:**

- Add the No Comply UI dependency set.
- Establish the required root provider setup.
- Render a `<Button>` from `@no-comply/standard-ui`.
- Add a render test for the button.

**Dependencies:**

- Plan: SolidJS Hello World.
- Example App: No Comply Standard UI Demo — `$NO_COMPLY_STANDARD_UI`.

### Plan: Establish Screen Shell

**Status:** `DRAFT`

**Purpose:** Establish the application’s screen structure before feature implementation.

**Description:** Create the default Visualization screen and the route/screen composition around it.

**Changes:**

- Create the default Visualization screen.
- Establish the application screen and navigation boundary.
- Keep Visualization as the default and only visualisation mode.

**Dependencies:**

- Plan: No Comply UI Hello World.

### Plan: Add Settings Overlay Shell

**Status:** `DRAFT`

**Purpose:** Establish the editing surface for metronome settings.

**Description:** Add an overlay opened from the Visualization screen without implementing the final settings behaviour yet.

**Changes:**

- Create the settings overlay boundary.
- Render the overlay using No Comply UI primitives.
- Define the open/close interaction.

**Dependencies:**

- Plan: Establish Screen Shell.

### Plan: Add About Screen

**Status:** `DRAFT`

**Purpose:** Complete the initial application screen structure.

**Description:** Add an About screen and an About button on the Visualization screen.

**Changes:**

- Create the About screen.
- Add the Visualization screen About button.
- Add navigation from Visualization to About and back.

**Dependencies:**

- Plan: Establish Screen Shell.

### Plan: Consolidate Prototype Tests

**Status:** `DRAFT`

**Purpose:** Consolidate baseline application and screen coverage.

**Description:** Test rendering, screen navigation, overlay opening, and the About flow.

**Changes:**

- Consolidate SolidJS render tests.
- Test the default Visualization screen.
- Test settings overlay and About navigation.

**Dependencies:**

- Plans: Establish Screen Shell, Add Settings Overlay Shell, Add About Screen.

### Plan: Update Prototype Knowledge

**Status:** `DRAFT`

**Purpose:** Capture the prototype application structure.

**Description:** Update architecture and component knowledge after the screen shell is proven.

**Changes:**

- Create or refine `knowledge/design/overview.md`.
- Create or refine `knowledge/design/components.md`.
- Capture the screen, overlay, and navigation boundaries.

**Dependencies:**

- Plan: Consolidate Prototype Tests.

### Plan: Tone.js Audio Hello World

**Status:** `DONE`

**Purpose:** Prove that Metro One can produce audio through Tone.js.

**Description:** Implement the smallest user-triggered Tone.js sound.

**Changes:**

- Add Tone.js to the application package.
- Resume the audio context from a user action.
- Play one sound and expose readiness.

**Dependencies:**

- Plan: Install Metro One Conventions.
- Example App: Studio Sandbox — `$STUDIO_SANDBOX`.

### Plan: Establish Tone Service

**Status:** `DRAFT`

**Purpose:** Own Tone.js context startup and readiness.

**Description:** Adapt the Studio sandbox Tone service boundary so the application can start audio deliberately.

**Changes:**

- Create a Tone service with an `isReady` state.
- Resume the Tone context from an explicit user interaction.
- Keep direct Tone context access behind the service.

**Dependencies:**

- Plan: Tone.js Audio Hello World.

### Plan: Establish Tempo Service

**Status:** `DRAFT`

**Purpose:** Control BPM through the Tone.js transport.

**Description:** Adapt the sandbox Tempo service’s clamped state and `Transport.bpm.value` update.

**Changes:**

- Define the MVP BPM range.
- Store the current BPM as reactive state.
- Update Tone.js transport BPM when the value changes.

**Dependencies:**

- Plan: Establish Tone Service.

### Plan: Establish Signature Service

**Status:** `DRAFT`

**Purpose:** Represent the configured time signature.

**Description:** Adapt the sandbox Signature service’s numerator/denominator state for the MVP.

**Changes:**

- Store top and bottom time-signature values.
- Validate the MVP ranges.
- Expose the current beats-per-measure information.

**Dependencies:**

- Plan: Establish Tone Service.

### Plan: Establish Sampler Service

**Status:** `DRAFT`

**Purpose:** Load and expose the measure-start and beat samples.

**Description:** Adapt the sandbox Sampler service’s readiness state and Tone Sampler mapping.

**Changes:**

- Map the measure-start and beat samples.
- Expose sample readiness.
- Route samples to the audio destination.

**Dependencies:**

- Plan: Establish Tone Service.

### Plan: Establish Transport Scheduling

**Status:** `DRAFT`

**Purpose:** Reuse the sandbox’s proven scheduling model.

**Description:** Adapt the sandbox Transport service and `createTransportSchedule` pattern instead of creating ad hoc timers.

**Changes:**

- Establish Tone.js transport start/pause/reset boundaries.
- Schedule callbacks against transport time.
- Maintain current beat and measure timing.
- Support schedule registration and cleanup.

**Dependencies:**

- Plans: Establish Tempo Service, Establish Signature Service.
- Example App: Studio Sandbox — `$STUDIO_SANDBOX`.

### Plan: Implement Metronome Service

**Status:** `DONE`

**Purpose:** Combine signature, sampler, and transport services into metronome playback.

**Description:** Adapt the sandbox Metronome service’s scheduled note triggering for the Metro One MVP.

**Changes:**

- Trigger the measure-start and beat samples at scheduled audio times.
- Expose playback state and current beat.
- Implement Start and Stop service operations.
- Reset playback to beat 1 on Stop.

**Dependencies:**

- Plans: Establish Sampler Service, Establish Transport Scheduling.

### Plan: Consolidate Playback Tests

**Status:** `DONE`

**Purpose:** Consolidate coverage for the playback service layer.

**Description:** Test audio readiness, tempo, signature, scheduling, sampling, and reset behaviour.

**Changes:**

- Test reactive tempo and signature state.
- Test schedule registration and cleanup.
- Test metronome state transitions.
- Test sample-trigger decisions without requiring uncontrolled audio playback.

**Dependencies:**

- Plan: Implement Metronome Service.

### Plan: Update Playback Knowledge

**Status:** `DONE`

**Purpose:** Capture the proven Metro One playback architecture.

**Description:** Record the adapted Tone.js service boundaries and scheduling model.

**Changes:**

- Create `knowledge/adr/tonejs.md`.
- Update `knowledge/design/components.md`.
- Update `knowledge/design/overview.md`.
- Record the Studio sandbox as the reference implementation.

**Dependencies:**

- Plan: Consolidate Playback Tests.

### Plan: Render Flash Screen

**Status:** `DONE`

**Purpose:** Implement the default and only Metro One visualisation screen.

**Description:** Render a full-screen Flash screen with a stable application shell.

**Changes:**

- Render the Flash screen as the default screen.
- Reserve the screen regions for beat spaces and controls.
- Keep the visualisation mode non-switchable.

**Dependencies:**

- Plan: Establish Screen Shell.

### Plan: Render Beat State

**Status:** `DONE`

**Purpose:** Render the current, previous, and upcoming beat states.

**Description:** Turn playback beat state into the Flash visual layout.

**Changes:**

- Render one space per beat in the measure.
- Display the beat number in each space.
- Apply current, previous, and upcoming states.
- Apply the specified colours and typography.

**Dependencies:**

- Plans: Render Flash Screen, Implement Metronome Service.

### Plan: Connect Flash to Playback

**Status:** `DONE`

**Purpose:** Synchronise the Flash visualisation with metronome playback.

**Description:** Connect the current beat emitted by playback services to the Flash state.

**Changes:**

- Update Flash on scheduled beat events.
- Reset Flash to beat 1 on Stop.
- Preserve the visual state when playback is stopped.

**Dependencies:**

- Plans: Render Beat State, Implement Metronome Service.

### Plan: Implement Metronome Settings Overlay

**Status:** `DONE`

**Purpose:** Make the metronome settings editable from the Visualization screen.

**Description:** Implement the overlay inputs for BPM and time signature using No Comply standard-ui controls.

**Changes:**

- Add BPM input.
- Add time-signature top-number input.
- Add time-signature bottom-number input.
- Validate the MVP ranges.
- Apply changes to the reactive playback services.

**Dependencies:**

- Plans: Add Settings Overlay Shell, Establish Tempo Service, Establish Signature Service.
- Example App: No Comply Standard UI Demo — `$NO_COMPLY_STANDARD_UI`.

### Plan: Implement Start and Stop Controls

**Status:** `DONE`

**Purpose:** Expose playback control in the Visualization screen.

**Description:** Add Start and Stop controls and connect them to the metronome service. Superseded: delivered by `wire-playback-audible-proof`.

**Changes:**

- Render Start and Stop controls.
- Start the configured metronome.
- Stop and reset playback to beat 1.

**Dependencies:**

- Plans: Connect Flash to Playback, Implement Metronome Service.

### Plan: Implement Visualization About Button

**Status:** `DONE`

**Purpose:** Complete the Visualization screen navigation surface.

**Description:** Add the About button to the default Visualization screen and connect it to the About screen. Superseded: delivered in Phase 1.

**Changes:**

- Render the About button using No Comply standard-ui.
- Navigate to the About screen.
- Preserve a path back to Visualization.

**Dependencies:**

- Plan: Add About Screen.

### Plan: Consolidate Flash Tests

**Status:** `DONE`

**Purpose:** Consolidate coverage for the complete MVP interaction surface.

**Description:** Test Flash rendering, playback synchronisation, settings editing, controls, and About navigation.

**Changes:**

- Test beat-state rendering.
- Test settings overlay input and application.
- Test Start/Stop and Flash reset.
- Test Visualization/About navigation.

**Dependencies:**

- Plans: Implement Metronome Settings Overlay, Implement Start and Stop Controls, Implement Visualization About Button.

### Plan: Update Flash Knowledge

**Status:** `DONE`

**Purpose:** Capture the complete MVP screen and interaction model.

**Description:** Update the design knowledge after the Flash experience is integrated.

**Changes:**

- Update `knowledge/design/overview.md`.
- Update `knowledge/design/components.md`.
- Refine `knowledge/design/ux-mvp.md`.
- Record stable application decisions in `knowledge/adr/application.md`.

**Dependencies:**

- Plan: Consolidate Flash Tests.

### Plan: Record MVP Decisions

**Status:** `DONE`

**Purpose:** Record the accepted MVP behaviour decisions.

**Description:** Capture the accepted beat-one sample behaviour for implementation and verification.

**Changes:**

- Record that the measure-start sample replaces the ordinary beat sample on beat 1.
- Update the relevant UX or ADR knowledge when the implementation is consolidated.

**Dependencies:**

- None.

### Plan: Consolidate Application Architecture

**Status:** `DONE`

**Purpose:** Stabilise the application architecture after the MVP surfaces exist.

**Description:** Ensure screens, overlays, services, and components have clear ownership and dependencies.

**Changes:**

- Define screen, overlay, and service boundaries.
- Remove accidental cross-layer dependencies.
- Create or refine `knowledge/design/overview.md`.
- Create or refine `knowledge/design/components.md`.
- Create `knowledge/adr/application.md`.

**Dependencies:**

- All Phase 1–3 capability plans.

### Plan: Refactor MVP Structure

**Status:** `DONE`

**Purpose:** Remove prototype structure that should not remain in the MVP.

**Description:** Refactor naming, module boundaries, state ownership, and dependency wiring without changing behaviour.

**Changes:**

- Remove dead prototype code.
- Consolidate duplicated state transitions.
- Normalize exports and package boundaries.
- Preserve the proven Tone.js scheduling model.

**Dependencies:**

- Plan: Consolidate Application Architecture `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` .

### Plan: Consolidate MVP Test Coverage

**Status:** `DONE`

**Purpose:** Produce one reliable MVP test and coverage surface.

**Description:** Consolidate all phase coverage into the repository’s standard unit and integration test commands.

**Changes:**

- Remove duplicate or exploratory tests.
- Add missing cross-layer tests.
- Confirm coverage reporting.
- Confirm the repository CI command exercises the MVP.

**Dependencies:**

- Plan: Refactor MVP Structure.

### Plan: Complete MVP Cleanup

**Status:** `DONE`

**Purpose:** Prepare the MVP repository for the next milestone.

**Description:** Complete cleanup of configuration, dependencies, documentation links, and temporary implementation details.

**Changes:**

- Remove unused dependencies and files.
- Normalize scripts and local preview commands.
- Confirm no prototype-only assumptions remain.

**Dependencies:**

- Plans: Refactor MVP Structure, Consolidate MVP Test Coverage.

### Plan: Update MVP Knowledge

**Status:** `DRAFT`

**Purpose:** Make the knowledge base reflect the completed MVP.

**Description:** Consolidate the final application, component, UX, dependency, and Tone.js knowledge.

**Changes:**

- Complete `knowledge/design/overview.md`.
- Complete `knowledge/design/components.md`.
- Complete `knowledge/adr/application.md`.
- Complete `knowledge/adr/tonejs.md`.
- Capture any remaining stable decisions in focused ADRs.
- Update the knowledge index.

**Dependencies:**

- Plan: Complete MVP Cleanup.

---

## Work

### Next

Settings `ui-review` is complete and Plan: Implement Metronome Settings Overlay is `DONE`. Plan: Port Studio Service Layer is `DONE`, implemented, bug-fixed after listening tests, and documented in the stickfoo-metro knowledge base (design documents and ADR). Plan: Consolidate Flash Tests is `DONE`. Plan: Update Flash Knowledge is `DONE` — Phase 3 is complete. Plan: Record MVP Decisions is `DONE`. Plan: Consolidate Application Architecture is `DONE`. Plan: Refactor MVP Structure is `DONE`. Plan: Consolidate MVP Test Coverage is `DONE`. Plan: Complete MVP Cleanup is `DONE`. Plan: Update MVP Knowledge is `READY` in `3-now` — the final plan; its completion closes the milestone.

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
- **The POCs are distinct references** — Stackfoo Studio is the Preact/Zustand/Tone audio POC; Studio Sandbox is a separate SolidJS service/UI example.
- **Metro One's integration gap is confirmed** — the visible start control is not wired to the metronome service, Tempo is not applied to Tone Transport, and existing scheduling is a quarter-note cycle suited to the current 4/4 default; denominator-aware timing is not established.
- **Sample provenance remains unknown** — Stackfoo Studio's `click.wav`, `wood.mp3`, and `clave.wav` are present and described in research, but source, licensing, and permission are not established by inclusion.

### Decisions

- **TypeScript base** — TypeScript is the implementation language.
- **SolidJS and Vite** — provide the initial application framework and local build loop.
- **Tone.js** — provides metronome audio.
- **No library extraction** — defer extraction until the MVP is complete.
- **Flash** — is the MVP visualisation mode.
- **Audible-slice boundary** — preserve current 100 BPM / 4/4 defaults, use only an identified and approved ordinary/measure-start sample source, show minimal beat progress, and retain Start/Stop/reset behavior.
- **Human listening gate** — do not proceed to detailed Flash or settings work until audible playback has been heard and accepted.

### Knowledge to Update

- **Architecture overview** — create `$PROJECT/knowledge/design/overview.md`.
- **Architecture components** — create `$PROJECT/knowledge/design/components.md`.
- **Application architecture ADR** — create `$PROJECT/knowledge/adr/application.md`.
- **Tone.js integration ADR** — create `$PROJECT/knowledge/adr/tonejs.md`.
- **Further ADRs** — capture additional stable architecture decisions as they emerge.
- **Stack research** — record native-wrapper findings when researched.

### Follow Ups

- **Beat-space SCSS property** — rename the internal `--beats` custom property to the `@noodlestan/conventions-scss`-required `--__` prefix; needs an iteration instruction and commit blueprint.
- **Test environment** — suppress No Comply CSS-module class warnings in Vitest with a global CSS-module mock or configured CSS-module processing; current warnings are test-environment noise, not runtime defects.
- Create the separate prototype milestone.
- Resolve the native wrapper framework.
- Create the later roadmap milestones.
- Hoist shared Stickfoo knowledge to the planning-repository root.
- **Manual evidence** — capture listening evidence for the Tone.js audio proof; headless checks did not verify audible output.
- **Sample provenance** — research found no source/license documentation for the Stackfoo POC audio; requester authorization permits project use, but preserve the unknowns and do not claim a particular license.
- **Upstream Standard UI** — remove or replace `deferDetachedDialogShow` when the fixed modal release is installed; cancel the detached-dialog `requestAnimationFrame` retry if the dialog is discarded before connection; keep exported prop types non-public unless consumed outside `types.ts`.
- **Conventions** — install `@noodlestan/conventions-commits@0.2.0` separately when needed; align `$APP/.prettierignore` with root ignore patterns; complete the `$APP/_guide.md` package sections — Recommended Reading, Resource Layout, Workflow, Setup, and Verification; validate exact commit messages before the first push.
- **Build and test polish** — extend the package TypeScript config from `@noodlestan/tsconfig/vite/tsconfig-solid.json`; revisit `src/` module entry/barrel shape; derive the SSR test plugin options from the package Vite config or document `configFile: false`; add explicit component typing around `ssrLoadModule`; assert heading count and text separately; assert the default `/` location separately from the Visualization label; use semantic role/name queries instead of raw `aria-label` or tag/text filtering; split combined render assertions into separate cases; assert `oscillatorConstructorMock` is called once; import `AudioProof` through the audio barrel in its focused test.
- **Reporting polish** — report module-barrel files in complete changed-file lists; state smoke-check limitations explicitly when DOM tests prove browser-only behaviour; record exact smoke-check commands/scripts and console output; include explicit `NONE` lines in reports.
- **Navigation polish** — move focus to the destination landmark after SPA route transitions and assert `document.activeElement`; assert the Visualization landmark is absent at `/about`.
- **Service boundary** — rename `AudioProof.onPress` to `handlePlayTestTonePress`; remove or replace the audio proof when `establish-tone-service` lands.
- **Transport naming** — use `eventId` instead of `id` for the cancellation argument in the Transport service.

### Feedback

- None.
