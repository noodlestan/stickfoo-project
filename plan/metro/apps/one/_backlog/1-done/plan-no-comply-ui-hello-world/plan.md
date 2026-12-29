# Plan: No Comply UI Hello World

**ID:** `no-comply-ui-hello-world`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that Metro One can render a No Comply Standard UI component.

**Description:** Consume the already-created SolidJS/Vite application surface, add the minimal direct dependencies and provider boundary required by Standard UI, and render and test one `@no-comply/standard-ui` `Button`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

| Variable                 | Resolved Path                                               | Purpose                                        |
| ------------------------ | ----------------------------------------------------------- | ---------------------------------------------- |
| `$WORKSPACE`             | Workspace root                                              | Workspace containing the managed checkouts.    |
| `$METRO`                 | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                     |
| `$APP`                   | `$METRO/apps/one`                                           | Metro One implementation package.              |
| `$PROJECT`               | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope.                                |
| `$NO_COMPLY`             | `$WORKSPACE/checkouts/no-comply`                            | Inspected No Comply source checkout.           |
| `$NO_COMPLY_STANDARD_UI` | `$WORKSPACE/checkouts/no-comply/apps/standard-ui-demo`      | Provider and dependency reference application. |

## Summary

Add the minimal Standard UI integration to Metro One and render one accessible Button from the existing application root.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** Standard UI integration surface.

**Changes:**

- Add only the direct No Comply and router dependencies required by the copied provider boundary and `Button`.
- Extend the existing root component and existing test surface; do not replace scaffold-owned configuration or entry points.

## Execution Context

Execute from `$METRO/`. Package files and source are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `agent-worker` — execute the delegated implementation instructions.
- `render-template` — render the required delegation report if the instructions are moved to a file.

### Knowledge

- Metro repository guide — `$METRO/_guide.md`
- Metro One planning guide — `$PROJECT/_guide.md`
- Dependency ADR — `$PROJECT/knowledge/adr/dependencies.md`
- Reference package manifest — `$NO_COMPLY_STANDARD_UI/package.json`
- Reference root composition — `$NO_COMPLY_STANDARD_UI/src/app/App.tsx`
- Reference service provider — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/AppServicesProvider.tsx`
- Reference UI provider — `$NO_COMPLY_STANDARD_UI/src/providers/UIRoot/UIRootProvider.tsx`
- Reference provider exports — `$NO_COMPLY_STANDARD_UI/src/providers/index.ts`
- Reference AppServices types — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/types.ts`
- Reference AppServices hook — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/useAppServices.tsx`
- Reference AppServices context — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/private/AppServicesContext.tsx`
- Reference AppServices factory — `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/private/createAppServices.ts`
- Reference Button implementation — `$NO_COMPLY/libs/standard-ui/src/action/components/Button/Button.tsx`
- Reference solid-contexts manifest — `$NO_COMPLY/libs/solid-contexts/package.json`
- Reference solid-dev-tools manifest — `$NO_COMPLY/libs/solid-dev-tools/package.json`
- Reference standard-ui manifest — `$NO_COMPLY/libs/standard-ui/package.json`
- TypeScript conventions — `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- TypeScript Testing conventions — `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

## Items

| Iteration / Instructions             | Status |
| ------------------------------------ | ------ |
| Iteration: Render Standard UI Button | `DONE` |

### Iteration: Render Standard UI Button

**Id:** `render-standard-button`

**Status:** `DONE`

**Purpose:** Establish the smallest working Standard UI provider boundary and prove that a real Standard UI Button renders in Metro One.

**Description:** Add the direct dependencies used by the provider boundary, adapt the reference provider composition to the existing Metro One root, render one stable Button, and verify it through the existing test, build, and repository CI gates.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Reuse the scaffold-owned HTML, browser mount, Vite configuration, TypeScript configuration, test bootstrap, and package scripts.
- Add exactly these direct runtime dependency specifications: `@no-comply/solid-contexts: "*"`, `@no-comply/solid-dev-tools: "*"`, `@no-comply/standard-ui: "*"`, and `@solidjs/router: "0.16.1"`. The three No Comply packages are currently version `0.0.11`; `*` is the exact specification used by the inspected reference manifest. Retain the existing `solid-js`, `vite-plugin-solid`, and scaffold/dev-tool versions. Do not copy the reference app's unrelated demo dependencies.
- Adapt the reference `Router` → `AppServicesProvider` → `UIRootProvider` composition, including the `AppServicesContext`/`createAppServices` support files required by `AppServicesProvider` and the `Router` wrapper required by `useLocation`; preserve the provider order and context assumptions that Standard UI requires.
- Import `Button` from `@no-comply/standard-ui` and render one stable, accessible Button label from the existing root component.
- Update the existing focused render test (or add one only if the scaffold has no test subject) to assert exactly one Button and its stable accessible name. Do not recreate the SolidJS heading acceptance test.
- Update the lockfile using the repository's package manager and verify dependency resolution, type-checking, build output, the focused test, and repository CI.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md` — must be `DONE`; consume its files and do not recreate them.
- Plan: Install Metro One Conventions — `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md` — must be `DONE`; use its scripts and test conventions.
- Plan: SolidJS Hello World — `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/plan.md` — must be `DONE`; preserve its root render and test, extending rather than duplicating them.

**Instructions:**

### Before starting

1. ::switch `agent-worker` before changing implementation files; the worker mode must be active before any implementation edit.
2. From `$METRO`, run `npm ci`. If any dependency gate is not `DONE`, or setup cannot complete, report a blocker and stop.
3. Read the mandatory knowledge above, then inspect the scaffold-owned root and test files. Treat their actual paths and exports as authoritative; do not assume the reference app's larger layout exists in Metro One.
4. Compare imports and provider order with the reference files. Copy/adapt only the provider logic needed for `Button`; do not copy the reference app's navigation, metadata catalogue, rendering/code-link system, screens, styles, or demo content.

### Implementation

5. In `$APP/package.json`, add exactly these direct runtime dependencies, matching the reference manifest:
   - `"@no-comply/solid-contexts": "*"`
   - `"@no-comply/solid-dev-tools": "*"`
   - `"@no-comply/standard-ui": "*"`
   - `"@solidjs/router": "0.16.1"`
     Keep `solid-js`, `vite-plugin-solid`, and existing scaffold scripts unchanged unless a compile error proves a convention-owned adjustment is required. Do not add `@no-comply/meta`, `@no-comply/solid-accessibility`, `@no-comply/solid-composables`, or reference-demo-only packages unless an inspected Metro import directly requires one.
6. Update the repository lockfile with the supported package-manager command. Do not hand-edit generated lockfile entries.
7. In the existing root component, add the provider boundary equivalent to the reference's `Router` → `AppServicesProvider` → `UIRootProvider` composition. Preserve the reference's `AppServicesProvider` service lifecycle and `UIRootProvider` context/theme/surface setup, but keep the implementation local to Metro One and minimal. The root must remain a valid child of the scaffold-owned browser mount.
8. Render a single stable `@no-comply/standard-ui` `Button`, for example `<Button>Start metronome</Button>`, through that boundary. Keep the deliverable to one Button: no routes, screens, styling system, icons, audio, metronome behavior, or additional Standard UI components.
9. Extend the existing render test to assert the Button's role and stable accessible name after the provider boundary mounts. Keep the prior SolidJS hello-world assertion where it already exists; do not add another heading or replace the scaffold/test bootstrap.

### Verification and reporting

10. Run the focused Metro One test command defined by the convention plan, then run the package build and the repository-level `npm run ci` from `$METRO`.
11. Perform a dev-server smoke check using the existing package script: confirm the app loads without provider/context errors and the Button is present, then stop the server cleanly.
12. Confirm the final diff contains only the dependency manifest/lockfile and the existing root/test files needed for this Button integration. Check that no scaffold files, duplicate hello-world component/test, demo-only provider systems, or unrelated dependencies were added.
13. If implementation, tests, dependency installation, or CI fails and cannot be fixed within this scope, REPORT A BLOCKER with the command, error, affected file, and whether the working tree changed; stop.
14. On success, create exactly one commit using the blueprint below, do not push or create a second commit, then report the changed files, dependency set, provider and Button evidence, every verification command/result, and the commit hash to the delegator.

#### Commits

| ID                         | Repository / Checkout / Branch     | Policy   | Hash      | Status      |
| -------------------------- | ---------------------------------- | -------- | --------- | ----------- |
| `no-comply-ui-hello-world` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `c90a946` | `COMMITTED` |

##### Commit: `no-comply-ui-hello-world`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
build(metro-one): Render No Comply Standard UI Button.
```

**Green-state commit blueprint:**

- `$APP/package.json` and the repository lockfile contain only the direct dependencies required by the minimal provider boundary and Button.
- Existing scaffold and SolidJS hello-world surfaces remain intact; no scaffold/config duplication is introduced.
- The root provider boundary mounts without missing-context errors.
- One `@no-comply/standard-ui` Button renders with the stable accessible name.
- The focused test, package build, dev-server smoke check, and `$METRO` `npm run ci` are green.
- The worker commits the complete implementation once under `NOPUSH`, reports the hash and evidence, and does not push.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

### Anti-scope

- **SolidJS hello world** — the existing root heading and acceptance test belong to `solidjs-hello-world`; extend them only where necessary and do not duplicate them.
- **Application scaffold** — HTML root, browser mount, Vite/TypeScript configuration, test bootstrap, and base scripts belong to `scaffold-metro-one`; do not recreate or replace them.
- **Convention installation** — package scripts, convention packages, and repository CI wiring belong to `install-metro-one-conventions`; consume those gates.
- **Reference demo migration** — do not copy the demo's metadata catalogue, rendering/code links, routes, navigation, screens, styles, assets, or demo-only dependencies.
- **Product behaviour** — no metronome state, audio, settings, screens, routing features, or additional UI beyond one proof Button.
- **Library extraction** — keep the provider adaptation in the application; do not create a new shared library.

### Findings

- The planning checkout contains no implementation source; the worker must consume the files produced by the scaffold and hello-world plans.
- The reference demo's full manifest is broader than this proof. Its provider chain directly demonstrates `solid-contexts`, `solid-dev-tools`, `standard-ui`, and router usage; dependency additions must be justified by actual Metro imports.
- `UIRootProvider` depends on system/settings/context services supplied by the service provider, and the reference service provider uses router location state; provider order is therefore part of the acceptance surface.

### Decisions

- Keep this as one iteration and one commit so dependency setup, provider wiring, Button rendering, and verification are atomic.
- Use the reference provider order as the compatibility source, while implementing only the smallest local surface needed to render one Button.
- Preserve earlier hello-world evidence and test it alongside the new Button rather than replacing it.

### Evidence

- The rendered Button is found by role and stable accessible name in the focused test.
- The app loads through the existing dev entry without missing-provider errors.
- The package build and repository `npm run ci` pass after lockfile resolution.

### Follow Ups

- [NICE_TO_HAVE] Stop exporting `AppNavigationAPI` and `AppStatusAPI` unless they become a real public contract outside `types.ts`.
- [NICE_TO_HAVE] Report module-barrel files in the worker’s complete changed-file list.
- [NICE_TO_HAVE] State dev-server smoke-check limitations explicitly when Button presence is proven only by the focused DOM test.

### Feedback

- Browser test doubles belong in `test/helpers/{domain}/` from the start; the plan should state the helper location when a DOM shim is foreseeable.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
