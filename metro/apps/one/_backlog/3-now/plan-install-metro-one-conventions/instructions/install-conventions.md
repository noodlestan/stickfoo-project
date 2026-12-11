# Instructions: `install-conventions`

**Plan:** `install-metro-one-conventions`

**Iteration Id:** `install-conventions`

## Before you Start

::switch `agent-worker`

Work only in `$METRO`; application changes are limited to `$APP`. This instruction deliberately does not recreate the application shell owned by `scaffold-metro-one`.

If the scaffold is absent, the dependency set cannot be reconciled exactly, or a check cannot be made green without implementing a later feature plan, REPORT A BLOCKER and stop. If any commit has `MANUAL` policy, REPORT A BLOCKER instead of committing.

## How to Report Back to the Delegator

1. Summarise the context and state whether this is completion or a BLOCKER.
2. Record changed files, exact verification commands/results, and any dependency or scope issue.
3. Write the durable report to `$PROJECT/_backlog/3-now/plan-install-metro-one-conventions/instructions/install-conventions__report.md` using the plans instructions-report template.
4. Send a terse response pointing to the report.

## Path Variables

| Variable     | Resolved Path                                          | Purpose                             |
| ------------ | ------------------------------------------------------ | ----------------------------------- |
| `$WORKSPACE` | Workspace root                                         | Shared guides and plan resources.   |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.          |
| `$APP`       | `$METRO/apps/one`                                      | Metro One package.                  |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Planning scope and report location. |

## Working Agreements

- Read all mandatory-reading links before editing.
- Run commands from `$METRO` unless a command explicitly uses a workspace.
- Preserve existing metadata, ESM mode, package names, and pinned versions.
- Do not add SolidJS screens, providers, render assertions, No Comply UI, audio, or product behaviour.
- Do not add generated output or dependency directories.

## Goals

Make the TypeScript, unit-test, SolidJS, and SCSS conventions executable for Metro One and reachable through the repository verification gate. The completed repository must contain the exact convention packages listed in Step 1 and a minimal test command that runs without product assertions.

## Mandatory Reading

- `$METRO/_guide.md` — repository conventions, setup, and root verification.
- `$PROJECT/_guide.md` — planning scope.
- `$WORKSPACE/checkouts/stickfoo-project/_guide.md` — project workflow.
- `$METRO/package.json` — root scripts and pinned dev dependencies.
- `$APP/package.json` — application scripts and dependencies.
- `$METRO/turbo.json` — task propagation into workspaces.
- `$WORKSPACE/checkouts/registry/_records/dependency-sets/root-ts.art` — exact required versions.
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript convention index.
- `$METRO/node_modules/@noodlestan/conventions-unit-tests/art/index.md` — unit-test convention index and mandatory TypeScript dependency.
- `$PROJECT/_backlog/4-next/plan-scaffold-metro-one/plan.md` — scaffold boundary.
- `$PROJECT/_backlog/4-next/plan-scaffold-metro-one/instructions/scaffold-package.md` — files and checks already owned by the scaffold.

Follow every link under a listed `## Mandatory Reading` section. If a link is unavailable, REPORT A BLOCKER. The SolidJS and SCSS convention indexes are installed in Step 2 and linked in the repository guide; they are not mandatory reading before installation.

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
npm ls @noodlestan/conventions-typescript @noodlestan/conventions-unit-tests @noodlestan/conventions-solidjs @noodlestan/conventions-scss --depth=0
npm run lint
npm run lint --workspace @stickfoo/metro-one
npm run type-check --workspace @stickfoo/metro-one
npm run test:unit --workspace @stickfoo/metro-one -- --run
npm run build --workspace @stickfoo/metro-one
npm run ci
```

## Changes

- Step 1 / 6 — Confirm the scaffold boundary, current scripts, Turbo tasks, and exact Root TS dependency set.
- Step 2 / 6 — Reconcile root convention dependencies and the convention-index guide links.
- Step 3 / 6 — Configure Metro One lint, type-check, unit-test, build, and CI scripts without recreating scaffold files.
- Step 4 / 6 — Add or retain one minimal unit-test entry that exercises the configured Vitest command without product assertions.
- Step 5 / 6 — Run package and repository verification gates.
- Step 6 / 6 — Commit the complete convention configuration.

## Steps

### Step 1 / 6 — Confirm scope and baseline

Read the scaffold instruction and inspect `$METRO/package.json`, `$APP/package.json`, `$METRO/turbo.json`, and the existing scaffold files. Confirm that the browser shell, Vite configuration, TypeScript configuration, and basic test entry are scaffold-owned. Do not replace them.

Compare `$METRO/package.json` with the Root TS dependency set. The exact required entries are:

- `@noodlestan/conventions-typescript`: `0.1.0`
- `@noodlestan/conventions-unit-tests`: `0.1.0`
- `typescript`: `5.9.3`
- `@noodlestan/tsconfig`: `0.2.1`
- `eslint`: `8.57.1`
- `@noodlestan/eslint-config`: `0.0.9`
- `@types/node`: `24.13.0`

Metro One additionally requires these exact convention packages at the repository root:

- `@noodlestan/conventions-solidjs`: `0.0.1`
- `@noodlestan/conventions-scss`: `0.0.1`

Do not silently upgrade or relocate these packages. The registry Root TS record covers the first group; the two additional versions are pinned by this plan.

### Step 2 / 6 — Reconcile dependencies and guidance

Ensure the root manifest and lockfile contain the exact entries above, including all four convention packages. Do not add the convention packages to `$APP/package.json` when the workspace root already supplies them.

Ensure `$METRO/_guide.md` links to:

- `./node_modules/@noodlestan/conventions-typescript/art/index.md`
- `./node_modules/@noodlestan/conventions-unit-tests/art/index.md`
- `./node_modules/@noodlestan/conventions-solidjs/art/index.md`
- `./node_modules/@noodlestan/conventions-scss/art/index.md`

If those links already exist, preserve them and make no cosmetic rewrite. Do not create a second application guide or duplicate the convention text.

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

Follow the unit-test conventions: descriptions begin with `WHEN`, `FOR`, or `GIVEN`; separate setup, invocation, and assertion blocks; do not add render-library dependencies; do not assert the placeholder heading or any future screen.

Apply the TypeScript convention index to any new or edited TypeScript. In particular, do not introduce `any`, non-null assertions, interfaces, or unneeded exported types.

### Step 5 / 6 — Verify the green state

From `$METRO`, run `npm ci` and then all commands under **Verifying Completion**. Confirm that:

- TypeScript and unit-test conventions resolve at `0.1.0`, and SolidJS and SCSS conventions at `0.0.1`;
- the package lint, type-check, unit-test, and build checks pass;
- `npm run ci` from the repository root invokes the package checks through Turbo;
- no scaffold-owned product or render assertions were added.

If a failure belongs to the scaffold or a later feature plan, capture the command and output and REPORT A BLOCKER rather than broadening this iteration.

### Step 6 / 6 — Commit `install-metro-one-conventions`

Stage only implementation-repository changes and commit with:

```text
configs(metro-one): Install TypeScript, unit-test, SolidJS, and SCSS conventions.

- Configure package checks and root CI delegation.
- Preserve the exact pinned convention dependency set.
```

The commit policy is `AUTONOMOUS`; the worker may commit and push after the final verification is green. Do not include planning files in the implementation-repository commit.

## Final Verification

- Verify the exact Root TS dependency versions and lockfile resolution.
- Verify all four convention index links are present once in the repository guide.
- Verify `$APP` exposes lint, type-check, unit-test, build, and CI checks.
- Verify one minimal non-product unit-test entry runs in non-watch mode.
- Run `npm run ci` from `$METRO`.
- Verify the `AUTONOMOUS` commit policy and exact commit message.
- Report according to “How to Report Back to the Delegator”.
