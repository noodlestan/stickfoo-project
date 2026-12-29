# Plan: Add About Screen

**ID:** `add-about-screen`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Add the About screen and the Visualization-to-About navigation flow without
reimplementing the application shell or settings overlay.

**Description:** Extend the completed Metro One screen/navigation boundary with a minimal
About destination, an accessible About button on Visualization, and a return path to
Visualization.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                 |
| ------------ | ----------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                           | Metro One implementation package.       |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.               |

## Summary

Complete the initial screen structure with About navigation from the default Visualization
screen.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** About screen and navigation feature.

**Changes:**

- Add a minimal `AboutScreen` using the existing screen/component conventions.
- Add an accessible About button to the existing `VisualizationScreen`.
- Add the `/about` route and navigation from Visualization to About.
- Add a return control from About to the existing Visualization route (`/`).
- Preserve the existing default route, provider order, and screen-shell boundary.

## Execution Context

Execute implementation work from `$METRO/`; planning artefacts remain under `$PROJECT`.
The implementation checkout may contain files created by prerequisite plans; inspect and
extend those files rather than assuming a fixed source layout.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render a report when the delegation workflow requires one.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Metro One planning guide — `$PROJECT/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Screen-shell instructions and established route/provider boundary —
  `$PROJECT/_backlog/1-done/plan-establish-screen-shell/instructions/create-screen-shell.md`
- Commit convention — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

## Items

| Iteration / Instructions                        | Status |
| ----------------------------------------------- | ------ |
| Iteration: Add About navigation (inlined below) | `DONE` |

### Iteration: Add About navigation

**Id:** `add-about-navigation`

**Status:** `DONE`

**Purpose:** Provide a complete, accessible About flow from the default Visualization screen.

**Description:** Add only the About destination, its route, the Visualization entry control,
the return control, focused tests, and verification.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Dependencies:**

- Plan: Establish Screen Shell — `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md`
  must be `DONE`; its route/provider boundary and `VisualizationScreen` must exist before
  delegation.
- The worker must confirm the implementation checkout contains the scaffold, SolidJS,
  Standard UI, and screen-shell outputs. If the screen-shell plan is not `DONE`, stop and
  report a blocker before changing files.
- The Settings Overlay Shell is not a dependency for this iteration. Do not wait for it
  or implement it; the About button must use the existing Visualization UI boundary.

**Changes:**

- Inspect the generated application entry, route declarations, screen exports, and focused
  screen tests in `$APP`; use their actual paths and naming conventions.
- Add `AboutScreen` in the same screen ownership/export pattern as `VisualizationScreen`.
- Render a stable, accessible About heading and minimal informational content. Do not invent
  version, licensing, author, or product claims not supplied by existing project knowledge.
- Add an accessible Standard UI About button to `VisualizationScreen`, preserving all
  existing Visualization content and controls.
- Add `/about` to the existing route composition and make the button navigate through the
  established router/navigation mechanism, not a second router or ad hoc global state.
- Add an accessible back/return control on About that navigates to `/` and returns to the
  existing Visualization screen.
- Extend focused route/screen tests for default `/`, Visualization → `/about`, About
  rendering, and About → `/`. Keep unrelated baseline assertions intact.
- Run focused tests, the package build, a dev-server smoke check for `/` and `/about`, and
  the repository CI command.

**Green-state commit blueprint:**

| ID                 | Repository / Checkout / Branch            | Policy   | Hash      | Status      |
| ------------------ | ----------------------------------------- | -------- | --------- | ----------- |
| `add-about-screen` | Stickfoo Metro / `$METRO` / worker branch | `NOPUSH` | `4a5ee3a` | `COMMITTED` |

#### Commit: `add-about-screen`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metro-one): Add About screen navigation.
```

**Commit only when:**

- The existing screen shell, provider order, default `/` route, and Visualization behaviour
  remain intact.
- `/about` renders exactly the new About screen, with an accessible heading and return
  control; `/` still renders Visualization.
- The Visualization About button is present, accessible, and uses the established UI and
  router boundaries.
- Focused tests, package build, dev-server smoke check, and `$METRO` `npm run ci` are green.
- The worker creates exactly this one commit and does not push it.

## Delegated Instructions

The worker must execute the following steps in order. All implementation and verification
changes belong to the single commit above.

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode before changing files.

If the screen-shell dependency is not `DONE`, setup fails: **REPORT A BLOCKER** and stop
without changing implementation files. The **MANUAL** policy applies to any unresolved
design or scope question: do not invent a decision or request interactive guidance; report
the blocker instead.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                 |
| ------------ | ----------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                           | Metro One implementation package.       |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope and report location.     |

## Working Agreements

1. These inline instructions are self-contained; use them and their mandatory reading only.
2. The worker report is mandatory and must contain the requested evidence.
3. Keep interaction minimal: report completion or a blocker rather than requesting design
   decisions.

## Goals

Establish one accessible About destination and a complete `/` → `/about` → `/` flow from
the completed screen shell, preserving Visualization, provider order, Standard UI, and
existing tests. Deliver one atomic local `NOPUSH` commit.

## Mandatory Reading

- `$METRO/_guide.md` — repository setup and verification.
- `$PROJECT/_guide.md` — planning layout.
- `$PROJECT/knowledge/design/ux-mvp.md` — MVP experience boundary.
- `$PROJECT/_backlog/1-done/plan-establish-screen-shell/plan.md` — dependency status and shell contract.
- `$PROJECT/_backlog/1-done/plan-establish-screen-shell/instructions/create-screen-shell.md` — established route/provider boundary.
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit message convention.

Follow any `## Mandatory Reading` directives in these files. If a listed file cannot be read,
**REPORT A BLOCKER**.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
- Commit message convention — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

## Changes

- Inspect the generated application entry, route declarations, screen exports, and focused
  screen tests in `$APP`; use their actual paths and naming conventions.
- Add `AboutScreen` in the same screen ownership/export pattern as `VisualizationScreen`.
- Render a stable, accessible About heading and minimal informational content supported by
  existing knowledge.
- Add an accessible Standard UI About button to `VisualizationScreen`, preserving existing
  Visualization content and controls.
- Add `/about` to the existing route composition and navigate through the established router.
- Add a return control on About that navigates to `/` and returns to Visualization.
- Extend focused route/screen tests for `/`, Visualization → `/about`, About rendering, and
  About → `/`, preserving unrelated baseline assertions.
- Run focused tests, package build, dev-server smoke checks for `/` and `/about`, and the
  repository CI command.
- Commit the complete scoped change once green with policy `NOPUSH` and message
  `build(metro-one): Add About screen navigation.`

## Steps

### Step 1 / 7 — Confirm dependency gate and inspect the existing boundary

Read the listed mandatory context, inspect the actual files under `$APP`, and confirm the
screen-shell plan is `DONE`. Identify the existing application root, route declarations,
screen exports, `VisualizationScreen`, Standard UI button pattern, and focused tests.
Do not create replacement files merely because an anticipated path does not exist.

**Expected outcome:** The worker can name the existing route/provider boundary and the
smallest files to extend. If the shell is absent or the dependency is not `DONE`, report a
blocker and stop without changing implementation files.

### Step 2 / 7 — Add the About screen

Create `AboutScreen` beside the existing screen implementation, following its exports,
semantic root, styling, and component conventions. Render an accessible heading identifying
the screen and only minimal content supported by existing knowledge. Add the return control
in the screen itself, leaving route ownership in the existing navigation composition.

**Expected outcome:** About is a distinct screen component that can render at `/about` and
has a deterministic accessible name plus a reachable return action.

### Step 3 / 7 — Add the Visualization About button

Extend the existing `VisualizationScreen` at its established UI boundary. Render one
accessible button labelled `About` (or the repository's established equivalent), using the
existing Standard UI primitive and navigation callback/context. Do not move or rewrite
Visualization layout, playback placeholders, settings controls, or provider wiring.

**Expected outcome:** The default screen exposes one clear About entry point without
duplicating the screen shell or settings overlay.

### Step 4 / 7 — Register the route and navigation

Add the `/about` route and `AboutScreen` export to the existing route/screen composition.
Use the established router API and preserve `/` as the default Visualization route. Ensure
the About return control resolves to `/` rather than reloading the application or creating a
second navigation state.

**Expected outcome:** The two-way flow is `/` → `/about` → `/`, with the existing provider
chain mounted once.

### Step 5 / 7 — Add focused tests

Extend the existing focused screen/navigation test location and conventions. Cover:

- `/` renders Visualization by default;
- the Visualization About control is accessible and navigates to `/about`;
- `/about` renders the About heading/content and return control;
- the return control navigates to `/` and restores Visualization.

Avoid snapshot-only assertions where a semantic role, accessible name, or route assertion
is available. Preserve prior shell, Standard UI, and hello-world tests.

### Step 6 / 7 — Verify the green state

From `$METRO`, install dependencies only if the checkout is not already prepared. Run the
focused test command used by the package, `npm run build`, and a dev-server smoke check that
loads `/` and `/about` without provider, router, or runtime errors. Run `npm run ci` from
the repository root and record exact commands and outcomes. If any check fails, diagnose
and fix only About navigation scope; otherwise report a blocker with evidence.

### Step 7 / 7 — Commit and report

Review the changed-file list and ensure no settings-overlay, screen-shell replacement,
metronome, or unrelated files are included. Create exactly one local commit using:

**Policy:** `NOPUSH` — create the commit and do not push.

```text
build(metro-one): Add About screen navigation.
```

Do not push. Report the commit hash, complete changed-file list, routes and accessible
controls verified, all verification commands/results, dependency or lockfile changes, and
`NONE` for blockers when clear. If a blocker remains, do not commit; report it instead.

## Anti-Scope

- **Screen shell ownership** — do not recreate or replace the root/provider composition,
  router setup, default route, `VisualizationScreen` shell, or existing screen exports.
- **Settings ownership** — do not create or modify a settings overlay, settings button,
  modal/drawer behaviour, settings inputs, or settings state.
- **Visualization feature ownership** — do not implement Flash beat rendering, playback,
  Start/Stop controls, tempo/signature inputs, audio, or metronome services.
- **Navigation expansion** — do not add alternate visualisation modes, extra routes,
  history/persistence, deep-link infrastructure, or a new router.
- **About content expansion** — do not add external links, legal/version metadata, release
  information, analytics, or copy not supported by existing project knowledge.
- **Repository scope** — do not change planning files, shared libraries, unrelated packages,
  generated artefacts, or dependency versions unless the existing implementation requires a
  justified lockfile update.

## How to Report Back to the Delegator

The worker report must include:

- completion or `BLOCKER` status;
- local commit hash, or explicit confirmation that no commit was made;
- complete changed-file list;
- confirmation that `/` remains Visualization and `/about` is the About destination;
- evidence for both navigation directions and accessible button/heading/return controls;
- focused test, build, smoke-check, and CI commands with pass/fail results;
- any dependency or lockfile change and its justification;
- explicit confirmation that screen-shell and settings-overlay implementation was not
  duplicated;
- blockers and follow-ups, using `NONE` when clear.

Use `render-template` with
`.agents/domains/plans/templates/instructions-report.tart` when a delegation report is
required, save it under
`$PROJECT/_backlog/3-now/plan-add-about-screen/instructions/add-about-navigation__report.md`,
and respond tersely with the report path, outcome, and commit hash when successful.

## Final Verification

- Verify the screen-shell plan was `DONE` before implementation; otherwise report a blocker
  and confirm no implementation files changed.
- Verify `/` remains Visualization and `/about` is the only new route and About destination.
- Verify the About heading, Visualization About button, and About return control are
  accessible, and both navigation directions work through the existing router.
- Verify focused tests, package build, dev-server smoke checks for `/` and `/about`, and
  `$METRO` `npm run ci` pass.
- Verify the diff contains no screen-shell replacement, settings overlay, metronome,
  unrelated files, or unjustified dependency changes.
- Verify exactly one local `NOPUSH` commit uses the stated message and nothing was pushed.
- Report all evidence and blockers according to “How to Report Back to the Delegator”.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

## Evidence

- The screen-shell plan defines `/` as the sole default Visualization route and explicitly
  leaves About for this downstream plan.
- The milestone defines the About deliverables as a screen, Visualization button, and
  navigation back to Visualization.
- UX knowledge defines the MVP visualisation boundary but does not authorize additional
  About metadata; this plan therefore keeps About content minimal.

## Decisions

- Keep one iteration and one commit so the About screen, route, entry control, return path,
  tests, and verification are atomic.
- Use the existing router and Standard UI boundaries rather than introducing abstractions.
- Make `/about` the only new route and preserve `/` as the default Visualization route.
- Keep Settings Overlay Shell independent; About navigation must not duplicate it.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
- Commit message convention — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

## Follow-ups

- Consolidate the complete prototype navigation coverage in the downstream prototype-tests
  plan.
- Update application/design knowledge after the screen and interaction boundaries stabilize.
- [NICE_TO_HAVE] Move focus to the destination landmark after SPA route transitions and assert
  `document.activeElement`.
- [NICE_TO_HAVE] Assert the Visualization landmark is absent after navigating to `/about`.

## Feedback

- Route-transition checks should specify focus semantics when navigation moves between
  independent screen components.
