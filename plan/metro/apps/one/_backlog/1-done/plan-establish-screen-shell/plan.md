# Plan: Establish Screen Shell

**ID:** `establish-screen-shell`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Establish the application’s routed screen/provider boundary before feature implementation.

**Description:** Adapt the smallest useful part of the No Comply Standard UI demo’s `Router` → provider → routed-screen composition so Metro One opens on a Visualization screen. Visualization is the default and only visualisation mode in this iteration; settings and About remain later feature boundaries.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable                 | Resolved Path                                               | Purpose                                       |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------------- |
| `$WORKSPACE`             | Workspace root                                              | Workspace containing managed checkouts.       |
| `$METRO`                 | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                    |
| `$APP`                   | `$METRO/apps/one`                                           | Metro One implementation package.             |
| `$PROJECT`               | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.                     |
| `$NO_COMPLY`             | `$WORKSPACE/checkouts/no-comply`                            | Reference source checkout.                    |
| `$NO_COMPLY_STANDARD_UI` | `$NO_COMPLY/apps/standard-ui-demo`                          | Routed screen/provider reference application. |

## Summary

Create one routed Visualization screen and the provider/root composition needed to render it through the existing Metro One application entry.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Application screen and navigation shell.

**Changes:**

- Add the root/provider composition needed by the already-established Standard UI boundary.
- Add a `VisualizationScreen` and its route.
- Make the Visualization route the default and only visualisation mode.
- Preserve a stable extension boundary for future settings and About work without implementing either feature.

## Execution Context

Execute from `$METRO/`. Planning artefacts are maintained under `$PROJECT`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render the worker report if required by the delegation workflow.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Metro One planning guide — `$PROJECT/_guide.md`
- UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`
- Dependency ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Reference root composition — `$NO_COMPLY_STANDARD_UI/src/app/App.tsx`
- Reference route composition — `$NO_COMPLY_STANDARD_UI/src/app/navigation/Routes.tsx`
- Reference screen exports and templates — `$NO_COMPLY_STANDARD_UI/src/app/screens/index.ts`, `$NO_COMPLY_STANDARD_UI/src/app/templates/screens`
- Reference service provider — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/AppServicesProvider.tsx`
- Reference metadata provider — `$NO_COMPLY_STANDARD_UI/src/providers/Meta/MetaProvider.tsx`
- Reference rendering provider — `$NO_COMPLY_STANDARD_UI/src/providers/Rendering/RenderingProvider.tsx`
- Reference UI provider — `$NO_COMPLY_STANDARD_UI/src/providers/UIRoot/UIRootProvider.tsx`
- Reference provider exports — `$NO_COMPLY_STANDARD_UI/src/providers/index.ts`
- Commit convention — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`

## Items

| Iteration / Instructions                                                                                                  | Status |
| ------------------------------------------------------------------------------------------------------------------------- | ------ |
| Iteration: Create screen shell `$PROJECT/_backlog/1-done/plan-establish-screen-shell/instructions/create-screen-shell.md` | `DONE` |

### Iteration: Create screen shell

**Id:** `create-screen-shell`

**Status:** `DONE`

**Purpose:** Establish the default Visualization screen and application navigation boundary.

**Description:** Adapt the No Comply routed provider pattern to Metro One’s existing root. Mount one Visualization screen at the default route, with no visualisation-mode switcher and no settings/About feature implementation.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/1-done/plan-establish-screen-shell/instructions/create-screen-shell.md`

**Changes:**

- Inspect the implementation files produced by the scaffold, SolidJS hello-world, conventions, and No Comply UI plans; extend them rather than recreating them.
- Adapt the minimum provider chain required by the existing Standard UI integration, preserving the reference’s router-before-service-provider relationship and provider order.
- Add a routed `VisualizationScreen` with a stable semantic screen root and a clear placeholder/content boundary for later metronome visualisation work.
- Add route declarations and exports so `/` resolves to Visualization and there is exactly one visualisation mode.
- Extend the focused render test(s) to prove the default route renders Visualization through the provider boundary.
- Verify focused tests, package build, dev-server smoke check, and repository CI.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md` — must be `DONE`.
- Plan: Install Metro One Conventions — `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md` — must be `DONE`.
- Plan: SolidJS Hello World — `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/plan.md` — must be `DONE`.
- Plan: No Comply UI Hello World — `$PROJECT/_backlog/1-done/plan-no-comply-ui-hello-world/plan.md` — must be `DONE`.

#### Commits

| ID                       | Repository / Checkout / Branch            | Policy   | Hash      | Status      |
| ------------------------ | ----------------------------------------- | -------- | --------- | ----------- |
| `establish-screen-shell` | Stickfoo Metro / `$METRO` / worker branch | `NOPUSH` | `17a8300` | `COMMITTED` |

##### Commit: `establish-screen-shell`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metro-one): Establish routed visualization screen shell.
```

**Green-state commit blueprint:**

- The existing scaffold, browser mount, provider integration, Standard UI proof, and hello-world evidence remain intact.
- The root composition mounts without missing-provider or router-context errors.
- `/` renders exactly one `VisualizationScreen`; the default is Visualization and no mode selector or alternate visualisation route exists.
- The screen and route are exported through the application’s actual source structure and use the established package conventions.
- The focused route/screen test, package build, dev-server smoke check, and `$METRO` `npm run ci` are green.
- The worker creates exactly this one commit, does not push, and reports the hash and evidence.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

### Anti-scope

- **Scaffold ownership** — do not recreate or replace HTML, browser mount, Vite/TypeScript configuration, test bootstrap, or package scripts.
- **Hello-world ownership** — preserve the existing heading and test; do not duplicate or redesign them.
- **Standard UI proof ownership** — preserve the existing provider/Button proof and only extend its boundary as needed for routing/screens.
- **Reference demo migration** — do not copy demo navigation, metadata, rendering/code-link, styles, assets, screens, or unrelated dependencies.
- **Visualization modes** — no mode selector, alternate visualisation, or switchable mode; Visualization is the sole mode.
- **Settings and About** — no settings overlay, controls, About screen, About navigation, or feature behaviour; later plans own those features.
- **Metronome behaviour** — no tempo/signature state, audio, Tone.js scheduling, playback controls, Flash beat logic, or persistence.
- **Shared-library extraction** — keep the shell adaptation in Metro One; do not create a new shared package.

### Findings

- The No Comply demo composes `Router` outside the provider root and exposes routes separately from screen components.
- The reference `AppServicesProvider` consumes `useLocation`, so router context and provider order are acceptance-critical.
- The planning checkout contains no implementation source; the worker must consume the implementation files created by the prerequisite plans.
- The existing downstream settings and About plans depend on this shell, so this iteration must establish boundaries without pre-implementing their features.

### Decisions

- Keep one iteration and one commit so provider wiring, route composition, Visualization screen, tests, and verification remain atomic.
- Use the No Comply routed screen/provider structure as a compatibility pattern, not as a source to migrate wholesale.
- Make `/` the only route required by this iteration and make Visualization the only visualisation mode.
- Keep future settings/About work represented only by extension boundaries and downstream dependencies.

### Evidence

- Focused test finds exactly one default Visualization screen and its stable accessible name.
- Existing Standard UI provider and prior hello-world/Button assertions remain green.
- Dev-server smoke check reaches `/` without runtime context errors.
- Package build and `$METRO` `npm run ci` pass.

### Reporting

The worker report must include:

- commit hash and confirmation that nothing was pushed;
- complete changed-file list;
- route (`/`), provider order, and Visualization screen evidence;
- focused test, build, smoke-check, and CI commands with pass/fail results;
- any dependency or lockfile change and its justification;
- explicit confirmation that settings, About, alternate modes, and metronome behaviour were not implemented;
- blockers or follow-up observations, using `NONE` when clear.

### Follow Ups

- [NICE_TO_HAVE] Assert the default `/` location separately from the accessible Visualization label in the focused test.
- [NICE_TO_HAVE] Use a semantic role-based query instead of matching the raw `aria-label` string, and include explicit `NONE` lines in worker reports.

### Feedback

- Reference-provider adaptation decisions should state which providers are intentionally omitted and why, so later plans do not assume the full demo chain.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
- Commit message convention — `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
