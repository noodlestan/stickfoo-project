# Instructions: `install-conventions`

**Plan:** `install-metro-one-conventions`

**Iteration Id:** `install-conventions`

## Before you Start

::switch `agent-worker`

Work only in `$METRO`; application changes are limited to `$APP`. This instruction deliberately does not recreate the application shell owned by `scaffold-metro-one`.

If the scaffold is absent, the dependency set cannot be reconciled exactly, a convention index cannot be read, or a check cannot be made green without implementing a later feature plan, REPORT A BLOCKER and stop. If any commit has `MANUAL` policy, REPORT A BLOCKER instead of committing.

## How to Report Back to the Delegator

1. Summarise the context and state whether this is completion or a BLOCKER.
2. Record changed files, exact verification commands/results, and any dependency or scope issue.
3. Write the durable report to `$PROJECT/_backlog/3-now/plan-install-metro-one-conventions/instructions/install-conventions__report.md` using the plans instructions-report template.
4. Send a terse response pointing to the report.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                             |
| ------------ | ----------------------------------------------------------- | ----------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Shared guides and plan resources.   |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.          |
| `$APP`       | `$METRO/apps/one`                                           | Metro One package.                  |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope and report location. |

## Working Agreements

- Read all mandatory-reading links before editing.
- Run commands from `$METRO` unless a command explicitly uses a workspace.
- Preserve existing metadata, ESM mode, package names, and pinned versions.
- Do not add SolidJS screens, providers, render assertions, No Comply UI, audio, or product behaviour.
- Do not add generated output or dependency directories.

## Goals

Make the Noodlestan convention set executable for Metro One and reachable through the repository verification gate. The completed repository must declare the exact `0.2.0` packages listed in Step 1, advertise them in the repository and application guides, and expose a minimal test command that runs without product assertions.

## Mandatory Reading

Read the source copies in the conventions checkout; these resolve before installation. After installation, the guide files must link to the installed copies under `node_modules`.

- `$METRO/_guide.md` — repository conventions, setup, and root verification.
- `$PROJECT/_guide.md` — planning scope.
- `$WORKSPACE/checkouts/stickfoo-project/_guide.md` — project workflow.
- `$METRO/package.json` — root scripts and pinned dev dependencies.
- `$APP/package.json` — application scripts and dependencies.
- `$METRO/turbo.json` — task propagation into workspaces.
- `$WORKSPACE/checkouts/registry/_records/dependency-sets/root-ts.art` — exact TypeScript tooling versions.
- `$WORKSPACE/checkouts/conventions/packages/typescript/art/index.md` — TypeScript conventions.
- `$WORKSPACE/checkouts/conventions/packages/typescript-testing/art/index.md` — TypeScript Testing conventions.
- `$WORKSPACE/checkouts/conventions/packages/solidjs/art/index.md` — SolidJS conventions.
- `$WORKSPACE/checkouts/conventions/packages/jsx/art/index.md` — JSX conventions.
- `$WORKSPACE/checkouts/conventions/packages/scss/art/index.md` — SCSS conventions.
- `$WORKSPACE/checkouts/conventions/packages/application/art/index.md` — Application conventions.
- `$WORKSPACE/checkouts/conventions/packages/project-repository/art/index.md` — Project Repository conventions.
- `$WORKSPACE/checkouts/conventions/packages/repository/art/index.md` — Repository conventions.
- `$WORKSPACE/checkouts/conventions/packages/npm-manifest/art/index.md` — NPM Manifest conventions.
- `$WORKSPACE/checkouts/conventions/packages/package/art/index.md` — Package conventions.
- `$WORKSPACE/checkouts/conventions/packages/knowledge/art/index.md` — Knowledge conventions.
- `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md` — scaffold boundary.
- `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/instructions/scaffold-package.md` — files and checks already owned by the scaffold.

Follow every link under a listed `## Mandatory Reading` section. If a link is unavailable, REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`, run:

```bash
npm ci
```

Use `npm install --package-lock-only` or an equivalent lockfile update only when manifest reconciliation changes dependency metadata.

### Verifying Completion

From `$METRO`, run:

```bash
npm ls @noodlestan/conventions-project-repository @noodlestan/conventions-repository @noodlestan/conventions-npm-manifest @noodlestan/conventions-package @noodlestan/conventions-knowledge @noodlestan/conventions-typescript @noodlestan/conventions-typescript-testing @noodlestan/conventions-solidjs @noodlestan/conventions-jsx @noodlestan/conventions-scss @noodlestan/conventions-application --depth=0
npm run lint
npm run lint --workspace @stickfoo/metro-one
npm run type-check --workspace @stickfoo/metro-one
npm run test:unit --workspace @stickfoo/metro-one -- --run
npm run build --workspace @stickfoo/metro-one
npm run ci
```

## Changes

- Step 1 / 6 — Confirm the scaffold boundary, current scripts, Turbo tasks, and exact convention dependency set.
- Step 2 / 6 — Reconcile root and application manifests, lockfile, repository guide, and application guide.
- Step 3 / 6 — Configure Metro One lint, type-check, unit-test, build, and CI scripts without recreating scaffold files.
- Step 4 / 6 — Add or retain one minimal unit-test entry that exercises the configured Vitest command without product assertions.
- Step 5 / 6 — Run package and repository verification gates.
- Step 6 / 6 — Commit the complete convention configuration.

## Steps

### Step 1 / 6 — Confirm scope and baseline

Read the scaffold instruction and inspect `$METRO/package.json`, `$APP/package.json`, `$METRO/turbo.json`, and the existing scaffold files. Confirm that the browser shell, Vite configuration, TypeScript configuration, and basic test entry are scaffold-owned. Do not replace them.

Compare `$METRO/package.json` with this exact root convention set:

- `@noodlestan/conventions-project-repository`: `0.2.0`
- `@noodlestan/conventions-repository`: `0.2.0`
- `@noodlestan/conventions-npm-manifest`: `0.2.0`
- `@noodlestan/conventions-package`: `0.2.0`
- `@noodlestan/conventions-knowledge`: `0.2.0`
- `@noodlestan/conventions-typescript`: `0.2.0`
- `@noodlestan/conventions-typescript-testing`: `0.2.0`
- `@noodlestan/conventions-solidjs`: `0.2.0`
- `@noodlestan/conventions-jsx`: `0.2.0`
- `@noodlestan/conventions-scss`: `0.2.0`

The non-convention Root TS tooling entries remain as declared by the registry record: `typescript@5.9.3`, `@noodlestan/tsconfig@0.2.1`, `eslint@8.57.1`, `@noodlestan/eslint-config@0.0.9`, and `@types/node@24.13.0`.

`$APP/package.json` must declare only this application convention dependency:

- `@noodlestan/conventions-application`: `0.2.0`

Do not silently upgrade, downgrade, rename, or duplicate these packages. The workspace root supplies the hoisted installation; the application manifest declares only its own package-level convention.

### Step 2 / 6 — Reconcile dependencies and guidance

Ensure the root manifest and lockfile contain the exact root set above, and the application manifest contains `@noodlestan/conventions-application@0.2.0`. Do not duplicate the root convention packages in `$APP/package.json`.

Update `$METRO/_guide.md` so its `## Conventions` section lists the installed root entry points:

- `./node_modules/@noodlestan/conventions-project-repository/art/index.md` — Project Repository conventions.
- `./node_modules/@noodlestan/conventions-repository/art/index.md` — Repository conventions.
- `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md` — NPM Manifest conventions.
- `./node_modules/@noodlestan/conventions-package/art/index.md` — Package conventions.
- `./node_modules/@noodlestan/conventions-knowledge/art/index.md` — Knowledge conventions.
- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions.
- `./node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — TypeScript Testing conventions.
- `./node_modules/@noodlestan/conventions-solidjs/art/index.md` — SolidJS conventions.
- `./node_modules/@noodlestan/conventions-jsx/art/index.md` — JSX conventions.
- `./node_modules/@noodlestan/conventions-scss/art/index.md` — SCSS conventions.

Preserve the existing setup and verification instructions; change only the convention list and its explanatory sentence.

Create or update `$APP/_guide.md` with a deduplicated application conventions section that begins:

```md
This package follows strict conventions.

::READ `../../_guide.md` for repository-wide conventions.
```

Then list only the application delta:

- `../../node_modules/@noodlestan/conventions-application/art/index.md` — Application conventions.

Use `../../node_modules/...` because workspace dependencies are hoisted to `$METRO/node_modules`. Do not repeat the root convention list in the application guide, and do not create a second copy of the guide at the repository root.

### Step 3 / 6 — Configure executable checks

Update `$APP/package.json` scripts, preserving the existing `dev` and `build` commands, so the package exposes these stable checks:

- `lint` — `prettier . -c`, matching the repository’s configured formatter check.
- `type-check` — `tsc --noEmit`, using the scaffold TypeScript configuration.
- `test:unit` — `vitest`, with the command-line `--run` flag used for non-watch verification.
- `test` — a compatible alias to `test:unit` for existing callers.
- `ci` — run `lint`, `type-check`, `test:unit -- --run`, and `build` in that deterministic order.

Use the existing `$METRO/turbo.json` task names so `npm run ci` at the repository root reaches the package `ci` script. Do not invent a root TypeScript project or change unrelated root tasks merely to duplicate package checks.

If the scaffold’s test configuration uses a different explicit entry, keep it and make `test:unit` invoke that configuration. Ensure CI uses a non-watch flag and does not depend on a browser.

### Step 4 / 6 — Provide the minimum unit-test entry

Keep the scaffold smoke/configuration test if it already satisfies the unit-test command. Otherwise add exactly one small test under the scaffold’s existing test location. It may assert only a stable configuration or pure, non-product fact needed to prove Vitest is wired.

Follow the TypeScript Testing conventions: descriptions begin with `WHEN`, `FOR`, or `GIVEN`; separate setup, invocation, and assertion blocks; do not add render-library dependencies; do not assert the placeholder heading or any future screen.

Apply the TypeScript convention index to any new or edited TypeScript. In particular, do not introduce `any`, non-null assertions, interfaces, or unneeded exported types.

### Step 5 / 6 — Verify the green state

From `$METRO`, run `npm ci` and then all commands under **Verifying Completion**. Confirm that:

- every root convention package and the application convention package resolve at `0.2.0`;
- the repository guide lists the ten root entry points once, and `$APP/_guide.md` inherits them with `::READ ../../_guide.md` rather than duplicating them;
- the package lint, type-check, unit-test, and build checks pass;
- `npm run ci` from the repository root invokes the package checks through Turbo;
- no scaffold-owned product or render assertions were added.

If a failure belongs to the scaffold or a later feature plan, capture the command and output and REPORT A BLOCKER rather than broadening this iteration.

### Step 6 / 6 — Commit `install-metro-one-conventions`

Stage only implementation-repository changes and commit with:

```text
configs(metro-one): Install Noodlestan conventions.

- Configure package checks and root CI delegation.
- Preserve the exact pinned 0.2.0 convention set.
```

The commit policy is `AUTONOMOUS`; the worker may commit and push after the final verification is green. Do not include planning files in the implementation-repository commit.

## Final Verification

- Verify the exact root and application convention versions and lockfile resolution.
- Verify all root convention index links are present once in `$METRO/_guide.md`.
- Verify `$APP/_guide.md` reads `../../_guide.md` and lists only the application convention delta.
- Verify `$APP` exposes lint, type-check, unit-test, build, and CI checks.
- Verify one minimal non-product unit-test entry runs in non-watch mode.
- Run `npm run ci` from `$METRO`.
- Verify the `AUTONOMOUS` commit policy and exact commit message.
- Report according to “How to Report Back to the Delegator”.
