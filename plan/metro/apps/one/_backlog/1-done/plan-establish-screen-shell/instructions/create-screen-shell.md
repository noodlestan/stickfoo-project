# Instructions: `create-screen-shell`

**Plan:** `establish-screen-shell`

**Iteration Id:** `create-screen-shell`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These instructions are self-contained. Actual implementation files in `$METRO` are authoritative.

RULE: If a dependency gate is not `DONE`, setup fails, or any verification cannot be fixed within scope, **REPORT A BLOCKER** and stop. Do not commit a partial implementation.

## How to Report Back to the Delegator

1. Summarise whether this is a completion report or a BLOCKER.
2. Gather the changed-file list, route/provider/screen evidence, verification results, dependency or lockfile changes, and anti-scope confirmation.
3. Use the `render-template` skill with `.agents/domains/plans/templates/instructions-report.tart` to write the report to `$PROJECT/_backlog/3-now/plan-establish-screen-shell/instructions/create-screen-shell__report.md`.
4. Respond tersely with the report path, outcome, and commit hash when successful.

## Path Variables

| Variable                 | Resolved Path                                               | Purpose                                 |
| ------------------------ | ----------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE`             | Workspace root                                              | Workspace containing managed checkouts. |
| `$METRO`                 | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.              |
| `$APP`                   | `$METRO/apps/one`                                           | Metro One application package.          |
| `$PROJECT`               | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope and report location.     |
| `$NO_COMPLY_STANDARD_UI` | `$WORKSPACE/checkouts/no-comply/apps/standard-ui-demo`      | Provider and routed-screen reference.   |

## Working Agreements

1. **This instructions file is self-contained.** Use this file and its mandatory reading only.
2. **Your report is mandatory.** Record the full evidence in the rendered report.
3. **User interaction is minimal.** Report completion or a blocker; do not request design decisions within this scope.

## Goals

Establish the routed provider boundary so Metro One renders exactly one default Visualization screen at `/`, while preserving the scaffold, hello-world, and Standard UI proof. Create one atomic, non-pushed commit containing only the shell adaptation and its tests.

## Mandatory Reading

- `$METRO/_guide.md` — repository setup and verification.
- `$PROJECT/_guide.md` — planning layout.
- `$PROJECT/knowledge/design/ux-mvp.md` — MVP screen expectations.
- `$PROJECT/knowledge/adr/dependencies.md` — dependency policy.
- `$NO_COMPLY_STANDARD_UI/src/app/App.tsx` — reference root composition.
- `$NO_COMPLY_STANDARD_UI/src/app/navigation/Routes.tsx` — reference route composition.
- `$NO_COMPLY_STANDARD_UI/src/app/screens/index.ts` — reference screen exports.
- `$NO_COMPLY_STANDARD_UI/src/app/templates/screens` — reference screen structure.
- `$NO_COMPLY_STANDARD_UI/src/providers/AppServices/AppServicesProvider.tsx` — service provider.
- `$NO_COMPLY_STANDARD_UI/src/providers/Meta/MetaProvider.tsx` — metadata provider.
- `$NO_COMPLY_STANDARD_UI/src/providers/Rendering/RenderingProvider.tsx` — rendering provider.
- `$NO_COMPLY_STANDARD_UI/src/providers/UIRoot/UIRootProvider.tsx` — UI provider.
- `$NO_COMPLY_STANDARD_UI/src/providers/index.ts` — provider exports.
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit convention.

Follow any `## Mandatory Reading` directives in these files. If a listed file cannot be read, REPORT A BLOCKER.

## Operating Instructions

- Setting Up: from `$METRO`, run `npm ci`.
- Verifying Completion: from `$METRO`, run `npm run ci`.
- Use the repository’s existing focused test and dev-server scripts; stop the dev server cleanly.

## Changes

- Inspect the scaffold, browser entry, test bootstrap, package scripts, existing Standard UI provider boundary, and exports; extend them rather than recreating them.
- Confirm these dependency plans are `DONE` before implementation: `scaffold-metro-one`, `install-metro-one-conventions`, `solidjs-hello-world`, and `no-comply-ui-hello-world`.
- Preserve the router-before-service-provider relationship and the existing provider order/cleanup semantics.
- Add/export `VisualizationScreen`, map `/` to it, and expose the application route/root consumed by the existing entry.
- Give the screen a stable semantic root with an accessible `Visualization` name and a child/content boundary for later Flash beat work.
- Keep Visualization the only mode; do not add a mode enum, selector, toggle, alternate visualization route, settings/About controls, metronome state/audio, or copied demo systems.
- Extend focused tests to prove one default Visualization screen mounts through the router/provider boundary while retaining existing heading and Button assertions.
- Update generated lockfiles only through the supported package-manager command and only when justified by an existing dependency plan.

## Steps

### Step 1 / 6 — Prepare and inspect

From `$METRO`, run `npm ci`. Verify all four dependency plans are `DONE`; otherwise REPORT A BLOCKER. Read the mandatory references and inspect the actual Metro One source, tests, scripts, and exports.

### Step 2 / 6 — Implement the shell

Adapt the existing root/provider composition. Use the reference layering `Router` → `AppServicesProvider` → `MetaProvider` → `RenderingProvider` → `UIRootProvider` where applicable, keeping router context outside the service provider. Add the route, root export, `VisualizationScreen`, semantic accessible root, and future content boundary without implementing later features.

### Step 3 / 6 — Extend focused tests

Use the existing test setup. Assert that `/` renders exactly one accessible `Visualization` screen through the provider/router boundary. Preserve prior hello-world and Standard UI Button assertions without duplication.

### Step 4 / 6 — Verify

Run the focused Metro One test command defined by the convention setup, the package build, `$METRO` `npm run ci`, and the existing dev-server script. Load the default URL and confirm no provider, router, hydration, or runtime errors. Stop the server cleanly.

### Step 5 / 6 — Review scope

Review the final diff. It may contain only root/provider adaptation, route/screen/export/test files, and justified generated lockfile changes. Confirm settings, About, alternate modes, metronome behavior, and copied demo systems are absent.

### Step 6 / 6 — Commit

After all verification is green, create exactly one commit:

#### Commit: `establish-screen-shell`

**Policy:** `NOPUSH` — create the commit and do not push.

**Message:**

```text
build(metro-one): Establish routed visualization screen shell.
```

## Final Verification

- Verify all four dependency plans were `DONE` before implementation.
- Verify `/` renders exactly one `VisualizationScreen` with its stable accessible name and no alternate mode.
- Verify router/provider context mounts without errors and existing heading/Button assertions remain green.
- Verify the focused test, package build, dev-server smoke check, and `$METRO` `npm run ci` pass.
- Verify the diff contains no settings/About, mode selector, metronome behavior, or copied demo systems.
- Verify exactly one commit was created with policy `NOPUSH` and nothing was pushed.
- Report according to “How to Report Back to the Delegator”.
