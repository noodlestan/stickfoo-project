# Plan: Render Flash Screen

**ID:** `render-flash-screen`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Implement the default and only Metro One visualisation screen.

**Description:** Render a full-screen Flash screen with a stable application shell and reserved regions for beat spaces and controls, without switching visualisation modes.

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

Render the default Flash visualisation inside the existing Metro One screen shell, reserving the layout regions for beat spaces and playback controls that the next Phase 3 plans fill in. The screen is full-screen and the visualisation mode is not switchable. No playback wiring, beat-state styling, settings, or About navigation is included.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the Flash screen layout and its integration with the existing shell.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Render the Flash screen as the default Visualization surface.
- Reserve the beat-space and controls regions in the Flash layout.
- Keep the visualisation mode non-switchable.

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- None. The screen shell and routing are DONE in the milestone.

## Execution Context

Planning is maintained under `$PROJECT`; implementation and package verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Screen Shell (DONE) — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`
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
- Design: Metro One Application Structure — `$PROJECT/knowledge/design/overview.md`
- Design: Metro One Components — `$PROJECT/knowledge/design/components.md`

## Items:

| Iteration / Instructions                                               | Status |
| ---------------------------------------------------------------------- | ------ |
| Iteration: Flash Screen Layout `./instructions/flash-screen-layout.md` | `DONE` |

### Iteration: Flash Screen Layout

**Id:** `flash-screen-layout`

**Status:** `DONE`

**Purpose:** Establish the full-screen Flash layout with reserved beat-space and controls regions.

**Description:** Replace the ad-hoc Visualization content with a Flash layout component that fills the viewport, reserves a beat-space region for Render Beat State, and hosts the existing playback, navigation, and settings controls in a controls region.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/flash-screen-layout.md`

**Changes:**

- Add `$APP/src/app/flash/Flash.tsx`, exporting a `Flash` component that renders the Visualization `Surface` as a full-height stage with two labelled regions: a beat-space region (`data-flash-beat-spaces`) and a controls region (`data-flash-controls`). The component accepts `beatSpaces` and `controls` `JSX.Element` props so later plans can fill the regions without changing the layout.
- Add `$APP/src/app/flash/Flash.module.scss` with the full-screen grid layout: the stage fills the viewport height, the beat-space region takes the remaining space above the controls, and the controls region sizes to its content. Follow the installed SCSS conventions (`Flash` root class, `@layer` wrapping).
- Add `$APP/src/app/flash/index.ts` re-exporting `Flash` and its props type.
- Render `Flash` from `$APP/src/app/screens/VisualizationScreen.tsx`, passing the existing beat progress line as temporary beat-space content and moving the existing `Display`, playback status, Start/Stop, About, and Settings controls into the controls region. Keep the `SettingsDialog` mounted in the screen.
- Replace the `data-visualization-content` placeholder with the beat-space region, update the existing `$APP/src/app.test.tsx` assertion that references it, and add the region assertions to `$APP/src/app/screens/VisualizationScreen.test.tsx`.
- Add focused assertions that the default route renders exactly one Visualization landmark with both regions and no visualisation-mode selector.
- Do not render beat spaces, beat-state colours, or bind anything to playback; Render Beat State and Connect Flash to Playback own those changes.

**Dependencies:**

- None.

#### Commits:

| ID                    | Repository / Checkout / Branch     | Policy   | Commit message                                       | Hash      | Status |
| --------------------- | ---------------------------------- | -------- | ---------------------------------------------------- | --------- | ------ |
| `flash-screen-layout` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `build(flash): Render the full-screen Flash layout.` | `f89123f` | `DONE` |

##### Commit: `flash-screen-layout`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(flash): Render the full-screen Flash layout.

- Reserve beat-space and controls regions.
```

**Green-state commit blueprint:**

- `$APP` lint, type-check, unit tests, and build pass.
- The default route renders exactly one `main[aria-label="Visualization"]` containing one beat-space region and one controls region.
- Start/Stop, beat progress, About navigation, and Settings open/close behavior remain green in the existing tests.
- No visualisation mode selector or alternate visualisation route exists.
- The worker creates exactly this one commit in `$METRO`, does not push, and reports the hash and evidence.

## Work

### Next

Capture human visual evidence for the full-screen Flash layout; then continue with `render-beat-state`.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build.
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Beat-state rendering** — beat spaces, colours, and typography are delivered by **Render Beat State**.
- **Playback synchronisation** — binding Flash to beat events is delivered by **Connect Flash to Playback**.
- **Settings overlay** and **About navigation** — separate Phase 3 plans.
- **Visualisation mode switching** — Flash is the only mode in the MVP.

### Evidence

- Flash screen renders full-screen as the default Visualization surface with beat-space and control regions reserved.
- The existing screen shell, routing, and audible playback proof remain intact.
- Package lint, type-check, tests, and build pass for `$APP`.

### Findings

- The screen shell, routing, and the audible playback proof are DONE; the proof currently renders a minimal beat label on the Visualization screen.
- Flash is the default and only visualisation mode for the MVP.
- `VisualizationScreen` currently renders its controls directly inside the `Surface` stage, next to a `data-visualization-content` placeholder; there is no dedicated Flash layout yet.
- The Metro One package has no SCSS module yet, but the repository conventions require `{Component}.module.scss` co-location for component styles.

### Decisions

- **Non-switchable mode** — do not add a visualisation mode selector.
- **Region reservation** — reserve layout regions now; beat content and playback binding arrive in the next plans.
- **Layout ownership** — `Flash` owns only the screen layout and regions; `VisualizationScreen` keeps owning control behavior, dialogs, and service access.
- **Region contract** — regions are labelled sections with stable `data-flash-*` attributes so later plans and tests can target them without depending on class names.

### Knowledge to Update

- Update `$PROJECT/knowledge/design/components.md` with the Flash screen regions once implemented.

### Follow Ups

- **Render Beat State** and **Connect Flash to Playback** fill the reserved regions.
- (NITPICK, deferred) Visualization "no mode selector" test only checks for `select`/`[data-visualization-mode]`; tighten if a non-select selector is ever introduced.

### Feedback

- None.
