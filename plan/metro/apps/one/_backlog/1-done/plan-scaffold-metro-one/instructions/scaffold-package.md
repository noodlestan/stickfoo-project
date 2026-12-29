# Instructions: `scaffold-package`

**Plan:** `scaffold-metro-one`

**Iteration Id:** `scaffold-package`

## Before you Start

::switch `agent-worker`

These instructions are self-contained. Work only in `$METRO`, with application changes under `$APP`.

If a required file or dependency is unavailable, or if the existing package scripts cannot be made green without work belonging to a dependent plan, REPORT A BLOCKER and stop rather than broadening scope.

If the commit policy is `MANUAL`, REPORT A BLOCKER instead of committing, and stop processing the remaining instructions.

## How to Report Back to the Delegator

1. Summarise the current context and state whether you are reporting completion or a BLOCKER.
2. Gather the changed files, verification commands/results, and blocker evidence when applicable.
3. Use the `render-template` skill with `$WORKSPACE/.agents/domains/plans/templates/instructions-report.tart` to write the durable report to `$PROJECT/_backlog/3-now/plan-scaffold-metro-one/instructions/scaffold-package__report.md`.
4. Send a terse chat response with a happy face and up to three bullets pointing to the report; the report is the durable evidence.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                   |
| ------------ | ----------------------------------------------------------- | ----------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Shared workspace and guides.              |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                |
| `$APP`       | `$METRO/apps/one`                                           | Metro One package to scaffold.            |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning repository and upstream context. |

## Working Agreements

- Read this instruction file and all mandatory-reading links before editing.
- Preserve the package’s existing metadata and pinned dependency versions unless a change is required for the scaffold to run.
- Do not implement No Comply UI, application screens, audio, metronome services, or convention installation; those belong to later plans.
- Keep the implementation compatible with Node `>=22`, the repository’s ESM setting, and the existing npm workspace.
- Do not add generated output, dependency directories, or unrelated formatting changes.

## Goals

Create the smallest browser-runnable SolidJS/Vite application surface for `@stickfoo/metro-one`. The result must have a browser HTML root, a SolidJS mount entry, TypeScript/Vite configuration, and executable package development/build/test commands.

## Mandatory Reading

- `$METRO/_guide.md` — repository layout, conventions, setup, and verification.
- `$PROJECT/_guide.md` — planning repository operating instructions.
- `$WORKSPACE/checkouts/stickfoo-project/_guide.md` — project-level setup and CI verification.
- `$METRO/package.json` — workspace scripts, pinned tool versions, and package manager.
- `$APP/package.json` — current package metadata, dependencies, and scripts.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` — applicable TypeScript structure and strictness conventions.
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — applicable test naming and structure conventions.

## Operating Instructions

### Setting Up

From `$METRO`, run:

```bash
npm ci
```

Do not modify the lockfile unless dependency metadata genuinely changes.

### Verifying Completion

Run the narrow package checks from `$METRO`:

```bash
npm run build --workspace @stickfoo/metro-one
npm run test --workspace @stickfoo/metro-one -- --run
```

Start the local loop long enough to confirm Vite accepts the configuration and serves the HTML entry, then stop it cleanly:

```bash
npm run dev --workspace @stickfoo/metro-one
```

Before reporting completion, run the repository gate:

```bash
npm run ci
```

If the repository gate fails solely because a later plan’s convention wiring or test setup is absent, capture the exact failure and REPORT A BLOCKER instead of changing that later scope.

## Changes

- Step 1 / 5 — Inspect the current workspace/package scripts and confirm the existing dependency set is sufficient for a minimal SolidJS/Vite shell.
- Step 2 / 5 — Add the HTML root, SolidJS application component/mount entry, Vite Solid plugin configuration, and strict browser TypeScript configuration. Use a simple placeholder heading or equivalent non-product content only to prove mounting.
- Step 3 / 5 — Add the smallest executable test/configuration entry compatible with the installed Vitest/Vite toolchain. Do not add render-library dependencies or product assertions; those belong to `solidjs-hello-world`.
- Step 4 / 5 — Run package build, test, and dev-loop checks, then run repository CI; correct only scaffold-owned failures.
- Step 5 / 5 — Commit the complete scaffold.

## Detailed Execution

### Step 1 / 5 — Inspect the current workspace/package scripts

Confirm the package remains private, ESM, and named `@stickfoo/metro-one`. Check the root workspace and Turbo definitions before choosing script names. Preserve existing `dev`, `build`, and `test` intent; make the test command non-interactive when required for CI, while retaining a separate watch form only if needed for local development.

### Step 2 / 5 — Add the runnable application shell

Create only the files needed for the shell, following the repository’s existing formatting:

- `$APP/index.html` with a `#root` mount element and the module script for the browser entry.
- `$APP/src/app.tsx` (or an equivalent clearly named component module) exporting the minimal root component.
- `$APP/src/index.tsx` mounting the root component with SolidJS after checking that `#root` exists.
- `$APP/vite.config.ts` using the installed `vite-plugin-solid`.
- `$APP/tsconfig.json` with strict, no-emit, bundler-compatible TypeScript settings, DOM libraries, and Solid’s JSX transform; include the application and Vite configuration files.

The placeholder UI is scaffolding only. Do not establish screens, routes, providers, controls, or visual design.

### Step 3 / 5 — Add an executable test entry

Use the already installed Vitest/Vite toolchain. Add the minimum configuration or smoke test needed for `npm run test -- --run` to execute successfully without requiring a browser-only environment or new testing dependencies. Keep the test focused on scaffold loadability/configuration; do not duplicate the render-heading acceptance test assigned to `solidjs-hello-world`.

If the toolchain cannot run a meaningful smoke test without adding dependencies or convention setup, REPORT A BLOCKER with the command output and leave the implementation unchanged rather than inventing a dependency.

### Step 4 / 5 — Verify the shell

Run the setup and verification commands in the Operating Instructions. Confirm:

- Vite builds the app into ignored output.
- Vitest completes in run mode.
- Vite starts from the package and serves `index.html` with the module entry.
- Repository CI remains green.

### Step 5 / 5 — Commit `scaffold-metro-one-app`

Stage only the scaffold files and any package metadata required by the implementation. Use this exact commit message:

```text
scaffold(metro-one): Create SolidJS and Vite application shell.
```

Do not include planning files in the implementation-repository commit.

## Final Verification

- Verify the HTML root, SolidJS mount entry, Vite config, TypeScript config, and smoke-test/configuration entry are present.
- Verify the package build and test commands complete successfully.
- Verify the local Vite development loop starts and serves the app entry.
- Execute the repository `npm run ci` gate.
- Verify the `AUTONOMOUS` commit policy is followed by committing and pushing the implementation commit.
- Verify the commit uses `scaffold(metro-one): Create SolidJS and Vite application shell.`.
- Report according to “How to Report Back to the Delegator”.
