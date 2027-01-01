# Sub-Agent REPORT (#producer)

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `remove-unused-dependencies`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Revised scope landed (after the earlier BLOCKER was accepted and scope was reduced):

- Commit 1 removes only `vite-plugin-solid-svg`. `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` **stay** in `$METRO/package.json` as sanctioned-mandated dependencies (registry Dependency Set `Root TS` — see Blockers). The root manifest is unchanged in the commit; the blueprinted commit message is kept verbatim per revised instruction.
- Commit 2 removes `@no-comply/solid-dev-tools` / `DebugStyles` exactly as originally blueprinted.

#### Files changed

| File                                           | Change                                                                                                                                                              |
| ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/package.json`                            | Commit 1: removed `vite-plugin-solid-svg` devDependency. Commit 2: removed `@no-comply/solid-dev-tools` dependency.                                                 |
| `$METRO/package-lock.json`                     | Commit 1: regenerated, removals only (svg plugin + its exclusive transitive chain). Commit 2: regenerated, removals only (`@no-comply/solid-dev-tools` entry only). |
| `$APP/src/providers/UIRoot/UIRootProvider.tsx` | Commit 2: removed `DebugStyles` import and `<DebugStyles />` render; `ThemeStandard` and all providers unchanged.                                                   |
| `$APP/vite.config.ts`                          | Commit 2: removed `'@no-comply/solid-dev-tools'` from `optimizeDeps.exclude`; other entries unchanged.                                                              |
| `$APP/src/styles/layers.css`                   | Commit 2: `@layer reset, composables, theme, lib, app, dev-tools;` → `@layer reset, composables, theme, lib, app;`.                                                 |
| `$METRO/package.json`                          | Unchanged (intentionally — mandated deps stay; see Blockers). Prettier reported it unchanged.                                                                       |

### Mandate finding (superseded first attempt)

First attempt removed all three manifest dependencies, ran green app/root CI, then failed Step 3 verification at `npm run peer:check` from `$METRO` (exit 1, reproduced twice; baseline with the changes stashed passed with exit 0). Exact failing output:

```text
dependency-sets
- FAIL dependency-sets/dependency-set-member-is-present | package.json / devDependencies.@noodlestan/tsconfig | expected: @noodlestan/tsconfig@0.2.1 (from Dependency Set: Root TS) | observed: (missing) | message: missing dependency-set member
- FAIL dependency-sets/dependency-set-member-is-present | package.json / devDependencies.@noodlestan/conventions-unit-tests | expected: @noodlestan/conventions-unit-tests@0.1.0 (from Dependency Set: Root TS) | observed: (missing) | message: missing dependency-set member
```

The checker fetches the live registry Dependency Set `Root TS`, which mandates both packages even though no config or guide in `$METRO` references them. Per the accepted revised scope they are recorded here as **sanctioned-mandated deps** and remain in `$METRO/package.json` (`@noodlestan/conventions-unit-tests` at line 61, `@noodlestan/tsconfig` at line 64). The uncommitted first-attempt changes were reverted with `git checkout --` and the tree verified clean before the revised execution.

Revision history also recorded: Step 1 evidence greps matched expectations exactly before any edit; baseline `npm run ci` in `$APP` passed (191 tests / 17 files).

### Commits

| Order | Hash                                       | Message (exact)                                                                                     | Pushed        |
| ----- | ------------------------------------------ | --------------------------------------------------------------------------------------------------- | ------------- |
| 1     | `31f8e44b01c07b903b214215ffca79fe8cac0757` | `configs(metro-one): Remove unused dependencies from app and root manifests.` + blueprinted bullets | No (`NOPUSH`) |
| 2     | `9ead53cbb3b9bd1d1886c331e7f00f8f70575a94` | refactor(metro-one): Stop shipping dev-tools DebugStyles in the UI root. + blueprinted bullets      | No (`NOPUSH`) |

Both commits are local on `$METRO` branch `main` (`ahead 2` of `origin/main`); `git status` clean after commit 2. Nothing was pushed.

Commit 1 only actually removed `vite-plugin-solid-svg` (`apps/one/package.json` −1, `package-lock.json` −240); its message retains the blueprinted root-manifest bullet per revised instruction, while the root manifest itself is unchanged.

### Test commands and outcomes by commit

Commit 1 (`remove-unused-manifest-deps`) green state, before committing:

| Command (working directory)                                               | Outcome                                                                                  |
| ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `npm ci` (`$METRO`)                                                       | Passed (after revert, restored baseline tree).                                           |
| `npm install` (`$METRO`)                                                  | Passed; lockfile removals only (240 deletions, no additions).                            |
| `npx prettier --write package.json apps/one/package.json` (`$METRO`)      | Passed; both unchanged by formatter.                                                     |
| `npm run peer:check` (`$METRO`)                                           | Passed — `passed with no findings`, exit 0.                                              |
| `npm run ci` (`$APP`)                                                     | Passed, exit 0 — lint, Vite build, Vitest 191 passed / 17 files with coverage.           |
| `npm run ci` (`$METRO`)                                                   | Passed, exit 0 — root Prettier check + turbo `ci` (191 / 17).                            |
| Grep `vite-plugin-solid-svg` (excluding `node_modules`, `.git`, lockfile) | No hits. `DebugStyles`/`solid-dev-tools` still only the four expected pre-commit-2 hits. |

Pre-commit hook (`lefthook`: clean → `peer:check` → root `ci`) also passed during commit 1.

Commit 2 (`remove-dev-tools-debug-styles`) green state, before committing:

| Command (working directory)                                                                                                                                     | Outcome                                                                                  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `npx prettier --write apps/one/package.json apps/one/vite.config.ts apps/one/src/providers/UIRoot/UIRootProvider.tsx apps/one/src/styles/layers.css` (`$METRO`) | Passed; all unchanged by formatter.                                                      |
| `npm run peer:check` (`$METRO`)                                                                                                                                 | Passed — `passed with no findings`, exit 0 (no mandate on `@no-comply/solid-dev-tools`). |
| `npm run ci` (`$APP`)                                                                                                                                           | Passed, exit 0 — lint, Vite build, Vitest 191 passed / 17 files with coverage.           |
| `npm run ci` (`$METRO`)                                                                                                                                         | Passed, exit 0 — root Prettier check + turbo `ci` (191 / 17).                            |
| Grep `DebugStyles\|solid-dev-tools` in `$APP/src`, `$APP/vite.config.ts`, `$APP/package.json`                                                                   | No matches.                                                                              |
| Grep `dev-tools` in `$APP/src`; grep `data-debug` in `$APP/src`                                                                                                 | No matches (both).                                                                       |
| Grep `vite-plugin-solid-svg\|DebugStyles\|solid-dev-tools\|data-debug` in manifests/sources/configs (excluding `node_modules`, `.git`, lockfile)                | No hits.                                                                                 |

Pre-commit hook (clean → `peer:check` → root `ci`) also passed during commit 2.

### `package-lock.json` diff confirmation

- Commit 1: **removals only, confirmed** — 240 deletions, zero added lines, no version bumps. Removed entries are `vite-plugin-solid-svg` and packages reachable only through it.
- Commit 2: **removals only, confirmed** — 21 deletions, zero added lines; the sole removed lock entry is `node_modules/@no-comply/solid-dev-tools`.

## Blockers

No remaining blockers under the revised scope. The earlier blocker (registry Dependency Set `Root TS` mandating `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests`, with the exact failing `peer:check` output quoted under Evidence above) was resolved by the accepted scope reduction: both packages stay in `$METRO/package.json` as sanctioned-mandated deps, and commit 1 landed with only the `vite-plugin-solid-svg` removal. `peer:check` passes at both commit green states and in both pre-commit hooks.
