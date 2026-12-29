# Plan: Update Prototype Knowledge

**ID:** `update-prototype-knowledge`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Capture the proven prototype application structure.

**Description:** Record the Phase 1 screen, overlay, navigation, and component boundaries in Metro One planning knowledge after the prototype tests pass.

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

## Summary

Make the proven Phase 1 architecture and screen boundaries discoverable to later planners and workers, without documenting speculative playback architecture.

## Scope

### (Scope) Knowledge: Metro One

**Record:** `$PROJECT/knowledge/`

**Role:** Prototype architecture and component knowledge.

**Changes:**

- Create or refine `$PROJECT/knowledge/design/overview.md` and `$PROJECT/knowledge/design/components.md`.
- Update `$PROJECT/knowledge/index.md` so both documents are reachable.
- Record only structure proven by the completed Phase 1 implementation and tests.

## Execution Context

Execute from `$WORKSPACE/`; knowledge changes are limited to `$PROJECT/knowledge/`. Do not change implementation code in `$METRO`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render the worker report when required by the delegation workflow.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Metro One planning guide — `$PROJECT/_guide.md`
- Stickfoo Project guide — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Stack ADR — `$PROJECT/knowledge/adr/stack.md`
- Dependencies ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Implemented application source and tests under `$APP`

## Items

| Iteration / Instructions                | Status |
| --------------------------------------- | ------ |
| Iteration: Document prototype structure | `DONE` |

### Iteration: Document prototype structure

**Id:** `document-prototype-structure`

**Status:** `DONE`

**Purpose:** Make the prototype architecture and screen capabilities discoverable.

**Description:** Capture the stable structure produced by Phase 1 without documenting speculative playback architecture.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Inspect the final Phase 1 implementation, routes, providers, screens, settings shell, About screen, tests, and coverage configuration under `$APP`.
- Create or refine `knowledge/design/overview.md` with the application entry, router/provider order, default route, component boundaries, and Phase 1 verification commands.
- Create or refine `knowledge/design/components.md` with `App`, `AppRoot`, `VisualizationScreen`, `SettingsTrigger`, `SettingsDialog`, `AboutScreen`, and test-helper ownership.
- Update `knowledge/index.md` so both documents are linked.
- Record only decisions that are stable after the prototype tests pass; leave playback/audio architecture for later plans.

**Dependencies:**

- Plans: Scaffold Metro One, Install Metro One Conventions, SolidJS Hello World, No Comply UI Hello World, Establish Screen Shell, Add Settings Overlay Shell, Add About Screen, Consolidate Prototype Tests — all must be `DONE`.

#### Self-contained delegation instructions

1. Switch to `agent-worker` before changing files. Read the Metro guide, Metro One planning guide, project guide, UX MVP, both ADRs, and all eight prerequisite plan records.
2. Work only in `$PROJECT/knowledge/`; do not change `$METRO`, package manifests, source, tests, or planning artefacts outside `knowledge/`.
3. Inspect the actual Phase 1 implementation under `$APP`; treat source and tests as authoritative. Do not infer structure from outlines.
4. Document the proven boundaries: browser mount and root composition; `Router` outside `AppServicesProvider`; `UIRootProvider`; `/` as the sole default Visualization screen; Settings overlay closed/open/closed using local visibility state; `/about` and return to `/`; one `NOPUSH` implementation commit per Phase 1 plan; unit-test and coverage commands.
5. Describe components by ownership and file location. Note that browser test doubles are externalised under `src/test/helpers/{domain}/`, and that the temporary `deferDetachedDialogShow` helper is pending an upstream Standard UI fix.
6. Do not document Tone.js, audio context, sampler, tempo, signature, scheduling, Start/Stop, beat state, Flash playback, native wrapper decisions, or library extraction as implemented facts.
7. Verify that every path in the new documents resolves, that `knowledge/index.md` links both documents, that the project repository formatting check passes, and that no implementation files changed.
8. Render the worker report with `$DOMAINS/plans/templates/instructions-report.tart` and write it to `$PROJECT/_backlog/3-now/plan-update-prototype-knowledge/instructions/document-prototype-structure__report.md`.
9. When all checks are green, create exactly one local commit in the planning repository using the blueprint below, then report the commit hash, changed files, verification results, and blockers (`NONE` when clear).

#### Commits

| ID                           | Repository / Checkout / Branch                                      | Policy       | Hash      | Status      |
| ---------------------------- | ------------------------------------------------------------------- | ------------ | --------- | ----------- |
| `update-prototype-knowledge` | Stickfoo Project / `$WORKSPACE/checkouts/stickfoo-project` / `main` | `AUTONOMOUS` | `7bd1fa4` | `COMMITTED` |

##### Commit: `update-prototype-knowledge`

**Repository:** Stickfoo Project `$WORKSPACE/checkouts/stickfoo-project`

**Message:**

```text
docs(metro-one): Document prototype application structure.
```

**Green-state commit blueprint:**

- One commit contains only `$PROJECT/knowledge/` changes.
- `overview.md`, `components.md`, and `knowledge/index.md` are present, linked, and internally consistent with the implemented Phase 1 source.
- All referenced paths resolve and the planning repository formatting check passes.
- No speculative playback/audio architecture or implementation changes are present.
- The worker reports the complete changed-file list, verification commands/results, commit hash, and explicit blockers (`NONE` when clear).

## Work

### Next

None. Phase 1 is complete.

### Blockers

None.

## Coordination

### Not In Scope

- **Implementation** — no changes in `$METRO`, application source, tests, manifests, or lockfiles.
- **Playback architecture** — Tone.js, audio, tempo, signature, scheduling, beat state, Flash, and native wrapper decisions remain with later plans.
- **Product behaviour** — this iteration documents proven structure only.

### Evidence

- The overview and components documents describe the implemented Phase 1 routes, providers, screens, overlay, tests, and verification commands.
- `knowledge/index.md` links both documents.
- Planning repository formatting and path checks pass.

### Findings

- Phase 1 establishes UI structure and navigation only; it does not implement metronome playback.
- The Settings overlay uses a temporary local workaround pending an upstream Standard UI release.

### Decisions

- Keep knowledge documentation in the planning repository under `$PROJECT/knowledge/`.
- Record only implemented, tested structure; defer speculative architecture.
- Keep one iteration and one commit so the knowledge update is atomic.

### Knowledge to Update

- `$PROJECT/knowledge/index.md` — link the new overview and components documents.

### Follow Ups

- Extend the architecture knowledge when Phase 2 introduces audio and scheduling services.

### Feedback

- Do not encode push-policy summaries in knowledge documents; commit policies belong only in each plan's Commit table.

## Operating Instructions

- Setting Up — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`.
- Writing Commit Message — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
- Reporting — use `$DOMAINS/plans/templates/instructions-report.tart` when a rendered delegation report is required.
