# Plan: Complete MVP Cleanup

**ID:** `complete-mvp-cleanup`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prepare the MVP repository for the next milestone.

**Description:** Complete cleanup of configuration, dependencies, documentation links, and temporary implementation details.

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

Sweep the delivered MVP for leftover prototype assumptions and repository hygiene: unused dependencies and files, unnormalized scripts/preview commands, broken or stale documentation links, and temporary implementation details that should not ship into the next milestone. Behaviour must not change.

The refinement audit (read-only, evidence in Findings) traced every manifest dependency to imports, config, scripts, or guide references; walked the source import graph from the entry and tests; resolved every relative documentation link; and re-verified the sanctioned workarounds against the installed releases. It found three removable manifest dependencies and one dev-tools UI dependency shipping in production, a duplicated app `start` script, one broken conventions path in the root guide, a planning-repo README copied into the app package, and a verification block naming a script that does not exist. Everything else is used, hoisted monorepo tooling, or a sanctioned seam kept with rationale.

## Scope

### (Scope) Application: Metro One

**Record:** `$APP/package.json`

**Role:** Owns the MVP cleanup.

**Partial:**

- `package` — `@stickfoo/metro-one`
- `path` — `$APP/`

**Changes:**

- Remove unused dependencies and files.
- Normalize scripts and local preview commands.
- Confirm no prototype-only assumptions remain.
- Remove `vite-plugin-solid-svg`, `@noodlestan/tsconfig`, and `@noodlestan/conventions-unit-tests`; stop shipping `@no-comply/solid-dev-tools` `DebugStyles` in the UI root (Iteration: Remove Unused Dependencies).
- Compose app `start` from `build` + `preview`, align app engines with the root, and replace dead Prettier-ignore entries (Iteration: Normalize Scripts and Configs).
- Fix the missing conventions guide path, the copied planning README, the nonexistent `test:unit` verification commands, and the stale W8 version references; sanctioned workarounds stay (Iteration: Sweep Documentation Links and Assumptions).

**Operations:**

- Install dependencies and run package checks according to `$METRO` guidance.

**Dependencies:**

- Plans: Refactor MVP Structure (DONE), Consolidate MVP Test Coverage (DONE).

## Execution Context

Planning is maintained under `$PROJECT`; implementation and verification are performed in `$METRO` under `$APP`.

## Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`
- Plan: Refactor MVP Structure (DONE) — `$PROJECT/_backlog/1-done/plan-refactor-mvp-structure/plan.md`
- Plan: Consolidate MVP Test Coverage (DONE) — `$PROJECT/_backlog/1-done/plan-consolidate-mvp-test-coverage/plan.md`

## Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`
- `render-template` — `$WORKSPACE/.agents/skills/render-template/SKILL.md` (only if rendering from the project template during later refinement)

## Domains

- Plans — `$DOMAINS/plans/index.md`
- Work — `$DOMAINS/work/index.md`

## Resource Kinds in Scope

- Application — `$DOMAINS/applications/index.md`

## Workflows

- Planning Work — `$DOMAINS/work/workflows/planning-work/workflow.art`
- Delegating Work — `$DOMAINS/work/workflows/delegating-work/workflow.art`
- Executing Work — `$DOMAINS/work/workflows/executing-work/workflow.art`

## Workflow Operations

- Planning Work — Contextualizing Work Item, Drafting Work Item, Planning Work Item, Writing Commit Message, Validating Work Item.
- Delegating Work — Validating Delegation, Delegating Instructions, Verifying Delegation Result, Integrating Delegation.
- Executing Work — Preparing Execution, Setting Up, Executing Work Step, Verifying Step, Verifying Completion, Finalizing Execution, Reporting Execution.

## Knowledge

- Design: Workarounds and Technical Debt — `$APP/knowledge/design/workarounds-and-technical-debt.md`
- Design: Testing and Mocking — `$APP/knowledge/design/testing-and-mocking.md`
- Design: Application Overview — `$APP/knowledge/design/overview.md` (stale `test:unit` verification block)
- Design: Musical Service Layer — `$APP/knowledge/design/musical-service-layer.md` (`CurrentMeasure` no-production-consumer sanction)
- Guide: Stickfoo Metro — `$METRO/_guide.md`
- Guide: Metro One — `$APP/_guide.md`

## Items:

| Iteration                                            | Status  |
| ---------------------------------------------------- | ------- |
| Iteration: Remove Unused Dependencies                | `READY` |
| Iteration: Normalize Scripts and Configs             | `READY` |
| Iteration: Sweep Documentation Links and Assumptions | `READY` |

### Iteration: Remove Unused Dependencies

**Id:** `remove-unused-dependencies`

**Status:** `READY`

**Purpose:** Remove every dependency with no import, config, script, or guide consumer, and stop shipping the dev-tools UI in the production root, without changing behaviour.

**Description:** Three manifest dependencies have zero consumers anywhere in `$METRO` (outside `node_modules`): `vite-plugin-solid-svg` (no `.svg` file exists; the Vite config registers only `solid()`), `@noodlestan/tsconfig` (no `tsconfig.json` extends it), and `@noodlestan/conventions-unit-tests` (duplicates `conventions-typescript-testing` and is referenced by neither guide). Separately, `@no-comply/solid-dev-tools` is imported only to render the no-op `DebugStyles` component in the UI root; its stylesheet scopes to `[data-debug]` surfaces, which the app never renders. Remove the manifest entries, the `DebugStyles` usage, and its Vite/layer traces; regenerate the single root lockfile. Each commit is independently green (`npm run ci` in `$APP` and at `$METRO`, plus `npm run peer:check`).

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/remove-unused-dependencies.md`

**Changes:**

- Before editing, re-run the evidence greps in Findings (`vite-plugin-solid-svg`, `@noodlestan/tsconfig`, `conventions-unit-tests`, `DebugStyles`, `solid-dev-tools`, `data-debug`, `.svg`, `extends` in tsconfigs). If any hit appears outside the files listed here, stop and report a blocker instead of removing.
- `$METRO/apps/one/package.json` — remove the `vite-plugin-solid-svg` devDependency.
- `$METRO/package.json` — remove the `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` devDependencies.
- `$METRO/package-lock.json` — regenerate with `npm install` at `$METRO`; the diff must contain only removals of the three packages above (all three are direct-only in `npm ls`, none is transitive).
- `$APP/src/providers/UIRoot/UIRootProvider.tsx` — remove the `DebugStyles` import and its render; keep `ThemeStandard` and all providers unchanged.
- `$APP/vite.config.ts` — remove `@no-comply/solid-dev-tools` from `optimizeDeps.exclude`.
- `$APP/package.json` — remove the `@no-comply/solid-dev-tools` dependency, then regenerate `$METRO/package-lock.json` again (same command; removals only).
- `$APP/src/styles/layers.css` — remove the `dev-tools` token from the `@layer` declaration; the relative order of the remaining layers is unchanged and no app rule lives in the removed layer.

**Dependencies:**

- None.

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `remove-unused-manifest-deps`   | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |
| `remove-dev-tools-debug-styles` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `remove-unused-manifest-deps`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
configs(metro-one): Remove unused dependencies from app and root manifests.

- Remove `vite-plugin-solid-svg` from `@stickfoo/metro-one`.
- Remove `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests`.
- Regenerate `package-lock.json` with removals only.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` and `npm run ci` at `$METRO` pass, and `npm run peer:check` at `$METRO` passes; behaviour unchanged.
- Grep of `$METRO` manifests, sources, and configs (excluding `node_modules` and the lockfile) for the three package names returns no hits.

##### Commit: `remove-dev-tools-debug-styles`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
refactor(metro-one): Stop shipping dev-tools `DebugStyles` in the UI root.

- Remove `DebugStyles` import and render from `UIRootProvider`.
- Remove `@no-comply/solid-dev-tools` from the app manifest and Vite config.
- Remove the `dev-tools` layer token; regenerate `package-lock.json`.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` and `npm run ci` at `$METRO` pass, and `npm run peer:check` at `$METRO` passes; rendered UI unchanged (no `data-debug` surface exists in `$APP/src`).
- Grep of `$APP/src`, `$APP/vite.config.ts`, and `$APP/package.json` for `DebugStyles` and `solid-dev-tools` returns no hits.

### Iteration: Normalize Scripts and Configs

**Id:** `normalize-scripts-and-configs`

**Status:** `READY`

**Purpose:** Give `start`/`preview` one composition path and align the app engine and Prettier-ignore config with the monorepo root, without renaming any turbo- or lefthook-referenced script.

**Description:** The app `start` script duplicates the `build` body inline (`vite build && vite preview`) instead of composing the named `build` and `preview` scripts, so the three preview entries can drift. The app declares Node `>=22` while the root pins `^24.0.0` (`.nvmrc`, `packageManager`, `devEngines`), and the root `.prettierignore` lists two paths that do not exist (`.coverage/`, `env.d.ts`) while missing the real `coverage/` output. Normalize those three points and correct the root README script descriptions. No script is renamed or removed: root `turbo`/`dev`/`clean`/`lint`/`lint:fix`/`ci:root`/`ci`/`peer:check` and app `dev`/`preview`/`build`/`build:clean`/`test`/`test:ci`/`test:watch`/`lint`/`lint:fix`/`ci` are all referenced by `turbo.json`, `lefthook.yml`, the CI chains, or convention, and turbo task names must match package script names.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/normalize-scripts-and-configs.md`

**Changes:**

- `$APP/package.json` — change `start` from `vite build && vite preview` to `npm run build && npm run preview`.
- `$APP/package.json` — change `engines.node` from `>=22` to `^24.0.0`, matching `$METRO/package.json` and `$METRO/.nvmrc`.
- `$METRO/.prettierignore` — replace the `.coverage/` and `env.d.ts` lines with `coverage/`; keep `dist/`. `$APP/.prettierignore` already lists `dist/` and `coverage/` and is unchanged.
- `$METRO/README.md` — correct the Scripts list: root `lint` is the root Prettier check only, `npm run turbo lint` runs each package lint (app: Prettier + ESLint + type-check), and app `dev`/`start`/`preview` run from `apps/one` (`start` builds first, then previews).
- `$METRO/package-lock.json` — regenerate only if `npm install` at `$METRO` records the engines change; no dependency is added or removed in this iteration. Do not add a `test:unit` alias script — the stale reference is fixed in documentation instead (next iteration).

**Dependencies:**

- Iteration: Remove Unused Dependencies `remove-unused-dependencies`

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| ------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `normalize-scripts-and-configs` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `normalize-scripts-and-configs`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
configs(metro-one): Normalize app `start` script, engines, and Prettier ignores.

- Compose `start` from `build` and `preview`; align engines with the root.
- Replace dead `.prettierignore` entries with `coverage/`; keep `dist/`.
- Correct root README script descriptions for the normalized entries.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` and `npm run ci` at `$METRO` pass, and `npm run peer:check` at `$METRO` passes (the engines change included); behaviour unchanged.
- Root `npm run lint` (Prettier check) passes with the normalized ignore file, and `npm run build` in `$APP` passes as the first half of the composed `start` script.

### Iteration: Sweep Documentation Links and Assumptions

**Id:** `sweep-documentation-links-and-assumptions`

**Status:** `READY`

**Purpose:** Make every guide path, README claim, and knowledge reference resolve to the current paths, scripts, and symbols, and record the sanctioned workarounds against the installed releases — documentation and comment only.

**Description:** The audit resolved all 53 relative links in `$APP/knowledge/**` (none broken), but backticked guide paths, READMEs, and verification prose have rotted: the root guide lists a conventions package that is not installed, the app README describes the planning repository's folders, the overview verification block runs a `test:unit` script that does not exist, and W8 still cites `@no-comply/standard-ui@0.0.11` while 0.0.13 is installed. Fix those references in place, refresh the W8 version wording (the workaround itself stays — see Decisions), and re-verify the testing count claim against CI output. Broader prose polish (Phase 1 labels beyond the verification heading, completing the `$APP/_guide.md` sections) is deferred to Plan: Update MVP Knowledge.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/sweep-documentation-links-and-assumptions.md`

**Changes:**

- `$METRO/_guide.md` — remove the `conventions-npm-manifest` line from the conventions list; the other eight listed paths resolve after `npm ci` (the `conventions-knowledge` line resolves transitively via `conventions-package` and stays).
- `$APP/README.md` — rewrite the Contents/intro for the app package: `src/` application source, `knowledge/` design and decisions, `public/audio/` samples, and the `dev`/`build`/`preview`/`start`/`ci` commands run from `apps/one`; state that planning artefacts live in the planning repository (`artDependencies` in `$APP/package.json`), not under `_roadmap/`/`_backlog/` here. Keep the license section.
- `$APP/knowledge/design/overview.md` — in the verification block, replace both `test:unit` commands with the real workspace commands (`npm run test --workspace @stickfoo/metro-one` and `npm run test:ci --workspace @stickfoo/metro-one`), rename the `Phase 1 Verification` heading to `Verification`, and replace the closing Phase 1 atomic-commit sentence with a neutral note that verification is `npm run ci` in `$APP` and at `$METRO`. No other overview rewrite.
- `$APP/knowledge/design/testing-and-mocking.md` — verify the `191 runtime tests across 17 files` claim against the `npm run ci` output of this iteration; correct the count or file number only if CI reports different values.
- `$APP/knowledge/design/workarounds-and-technical-debt.md` — W8: replace the `@no-comply/standard-ui@0.0.11` reference with the installed `0.0.13` (pending upstream fix wording); W1–W7, W9, and D1–D5 text is otherwise unchanged.
- `$APP/src/app/settings/deferDetachedDialogShow.ts` — refresh the line-3 TODO version reference to match W8; comment only, no code change.
- Verify only, no edit expected: every relative markdown link in `$APP/knowledge/**` and both `_guide.md` files resolves; backticked source paths in knowledge exist; `--__beats` references (`BeatSpaces.tsx`, `BeatSpaces.module.scss`, focused test, `ux-mvp.md`) are already correct and stay.

**Dependencies:**

- Iteration: Normalize Scripts and Configs `normalize-scripts-and-configs`

#### Commits:

| ID                               | Repository / Checkout / Branch     | Policy   | Hash    | Status     |
| -------------------------------- | ---------------------------------- | -------- | ------- | ---------- |
| `sweep-stale-doc-links-and-refs` | Stickfoo Metro / `$METRO` / `main` | `NOPUSH` | `(TBD)` | `AUTHORED` |

##### Commit: `sweep-stale-doc-links-and-refs`

**Repository:** Stickfoo Metro — `$METRO`

**Message:**

```text
docs(metro-one): Fix stale guide paths, app README, and verification commands.

- Remove missing `conventions-npm-manifest` path from the root guide.
- Rewrite app README; fix `test:unit` verification commands in overview.
- Refresh W8 version references; sanctioned workarounds stay.
```

**Green-state commit blueprint:**

- `npm run ci` in `$APP` and `npm run ci` at `$METRO` pass, and `npm run peer:check` at `$METRO` passes; documentation/comment only, behaviour unchanged.
- Link check: every relative markdown link in `$APP/knowledge/**` and both guides resolves; grep sweep returns no hits for `conventions-npm-manifest`, `test:unit`, `AudioProof`, and the exact `--beats` property, and no `_roadmap/`/`_backlog/` paths remain in `$APP/README.md`.

## Work

### Next

Delegate the three `READY` iterations in dependency order: `remove-unused-dependencies`, then `normalize-scripts-and-configs`, then `sweep-documentation-links-and-assumptions`.

### Blockers

- None.

---

## Operating Instructions

- **Setting Up:** Follow the Metro repository and package setup instructions before running checks.
- **Verifying Completion:** Run the Metro One package lint, type-check, unit tests, and build (`npm run ci` in `$APP` and at `$METRO` root as applicable).
- **Writing Commit Message:** Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Coordination

### Not In Scope

- **Behaviour changes** — cleanup preserves behaviour and test outcomes.
- **New features** — later roadmap milestones own additions.
- **Upstream fixes** — sanctioned temporary workarounds pending upstream releases (for example `deferDetachedDialogShow`) stay unless the fixed release is installed by this plan's audit evidence.

### Evidence

- Unused dependencies and files identified by the audit are removed (lockfile regenerated if dependencies change).
- Scripts and local preview commands are normalized with no duplicated or dead entries.
- Documentation links resolve; no prototype-only assumptions remain (or each remaining one is explicitly sanctioned in the debt document).
- Package lint, type-check, tests, and build pass for `$APP` and root CI passes.
- Manifest grep after iteration 1: `vite-plugin-solid-svg`, `@noodlestan/tsconfig`, `@noodlestan/conventions-unit-tests`, `DebugStyles`, and `solid-dev-tools` have no consumers in `$METRO` manifests, sources, or configs; `package-lock.json` diffs contain removals only.
- Doc sweep after iteration 3: all relative links in `$APP/knowledge/**` and both guides resolve, and grep finds no `conventions-npm-manifest`, `test:unit`, `AudioProof`, or exact `--beats` references.

### Findings

- Previous plans deferred specific leftovers here: unused API surface was removed by Refactor MVP Structure, but dependency/file/script hygiene and documentation-link verification have not been audited since the port. The refinement audit must re-verify each candidate against current imports and manifests before proposing removal.
- Audit (app dependencies): every `$APP` dependency is imported except `@no-comply/solid-dev-tools` (one import, below) — `@no-comply/solid-contexts` (7 files, e.g. `src/app.tsx:1`), `@no-comply/standard-ui` (7 files, e.g. `src/app/screens/AboutScreen.tsx:1`), `@solidjs/router` (6 files, `src/app.tsx:2`), `solid-js` (45 files), `tone` (12 files, e.g. `createSamplerService.ts:2`). App devDependencies: `vite-plugin-solid` (`vite.config.ts:1`), `vitest` (20 files), `jsdom` (the `@vitest-environment jsdom` pragma in 5 test files), `@noodlestan/conventions-application` (guide reference `$APP/_guide.md:17`), and `sass-embedded` (no textual reference, but required by Vite for `BeatSpaces.module.scss`/`Flash.module.scss` and the `scss.additionalData` in `vite.config.ts`) are all used. `vite-plugin-solid-svg` (`$APP/package.json:60`) is the exception: zero imports, absent from `vite.config.ts` plugins, and no `.svg` file exists under `$APP/src`.
- Audit (root dependencies): `eslint` is required by `$APP/.eslintrc` chain (`.eslintrc.cjs:1` requires `@noodlestan/eslint-config`) and the app `lint` script; `prettier`, `typescript`, `vite`, `vitest`, `turbo`, `lefthook` (`lefthook.yml`), and `@vitest/coverage-v8` (the app `test:ci --coverage` provider) are the hoisted monorepo tools the app scripts invoke without declaring them; `@types/node` is deduped by `vite` and `vitest` themselves (`npm ls @types/node`); the `@noodlestan/conventions-*` packages are consumed as knowledge via `$METRO/_guide.md:37-45`; `@noodle-commons/peer` provides the `commons-peer-cli` binary used by `peer:check` and `lefthook.yml:10`; `@noodlestan/prettier-config` is the root `prettier` field (`$METRO/package.json:41`). `npm run peer:check` passes today. Two root entries have no consumer: `@noodlestan/tsconfig` (`$METRO/package.json:64`; the only tsconfig, `$APP/tsconfig.json`, extends nothing) and `@noodlestan/conventions-unit-tests` (zero references; its index near-duplicates `conventions-typescript-testing`, which the guide does list). `npm ls` shows all four removal candidates are direct-only, never transitive.
- Audit (dev-tools shipping): `@no-comply/solid-dev-tools` is imported only at `$APP/src/providers/UIRoot/UIRootProvider.tsx:13` and rendered at `:39`; `DebugStyles` returns an empty fragment and its stylesheet (`solid-dev-tools/src/styles/global.scss`) only styles `[data-debug]` surfaces, and grep finds no `data-debug` anywhere in `$APP/src`. The `dev-tools` layer token in `$APP/src/styles/layers.css:1` and the `optimizeDeps.exclude` entry in `$APP/vite.config.ts:11` exist only for it.
- Audit (files): resolving every relative import from `$APP/src/index.tsx`, `$APP/vite.config.ts`, and all 17 test files reaches every source file with no unresolved imports, except `$APP/src/app/audio/services/CurrentMeasure/index.ts` (the singleton barrel is imported by nothing; its factory is imported only by its test). Public assets are used (`createMetronomeService.ts:16-17` maps `/audio/metronome/click.wav` and `wood.mp3`); both stylesheets are imported by `src/index.tsx:1-2`; every test-helper module is used by at least one suite. `CurrentMeasure` is sanctioned consumer-less by design (Decisions), so no source file is removed.
- Audit (scripts): app `start` (`$APP/package.json:37`) repeats the `build` body instead of composing `build` + `preview`; app `engines.node` is `>=22` (`$APP/package.json:30`) against root `^24.0.0`, `.nvmrc` `24`, and root `packageManager`/`devEngines`; `$METRO/.prettierignore` lists `.coverage/` and `env.d.ts`, neither of which exists (the emitted directory is `coverage/`, `$APP/.prettierignore` already lists it, and root `npm run lint` passes today). Root `turbo` is a documented passthrough (`$METRO/README.md:19-21`), root `lint` is Prettier-only despite the README turbo-lint description, and no other script is dead — turbo task names, `lefthook.yml` (`clean`, `peer:check`, `ci`), and both `ci` chains reference the rest.
- Audit (documentation links): all 53 relative markdown links in `$APP/knowledge/**` resolve (script-checked); both guides contain no markdown links, only backticked paths. Of those, exactly one is missing: `$METRO/_guide.md:38` lists `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md`, but that package is in neither manifest nor `node_modules` (`conventions-knowledge` at `:40` resolves transitively via `conventions-package`). Backticked knowledge paths resolve, except glob patterns in `testing-and-mocking.md:24`, which are patterns, not paths. `setSelectValue` cited in `testing-and-mocking.md:9` is exported from `src/test/helpers/browser/setInputValue.ts:6`, so that reference is accurate.
- Audit (stale references): `$APP/README.md` describes a planning repository (`knowledge/`, `_roadmap/`, `_backlog/` at lines 9-11) that does not exist under `apps/one` — planning lives in `stickfoo-project` per `artDependencies` (`$APP/package.json:18-28`). `$APP/knowledge/design/overview.md:50-51` runs `npm run test:unit`, which is not an app script (scripts are `test`, `test:ci`, `test:watch`). No `AudioProof` or exact `--beats` reference remains anywhere (`--__beats` at `BeatSpaces.tsx:26`, `BeatSpaces.module.scss:18`, test `:137,144`, and `ux-mvp.md:38` is correct). The `191 tests / 17 files` claim in `testing-and-mocking.md:10` matches the 17 test files on disk and is plausible via `it.each` expansions (`createSignatureService.test.ts:22,30,57,80`); iteration 3 verifies it against CI output rather than asserting it stale.
- Audit (prototype assumptions / sanctioned workarounds): W8 `deferDetachedDialogShow` stays — installed `@no-comply/standard-ui` is 0.0.13 and `@no-comply/solid-contexts` 0.0.12, neither CHANGELOG (0.0.12/0.0.13) mentions a detached-dialog fix, and the installed modal context still calls `el.showModal()` unguarded on mount (`solid-contexts/src/modals/contexts/Modal/createModalContext.ts`, `onMount`); only its stale `0.0.11` version references (`deferDetachedDialogShow.ts:3`, workarounds doc `:39`) are refreshed. W9 stays — the Metronome singleton is composed at import (`Metronome/index.ts`) and creates its Tone sampler in the factory, so deferring creation would change the accepted lifecycle. W1–W7 are contract pins, D1–D5 are sanctioned debt, and the `DEFAULT_BPM`/signature/`DEFAULT_PART_ID` constants (`Tempo/constants.ts:1`, `Signature/constants.ts`, `SongParts/constants.ts:19`) are documented MVP defaults — all stay. The `$APP/_guide.md` lacks Setup/Verification sections (milestone follow-up); completing guide prose belongs to Plan: Update MVP Knowledge, not this sweep.

### Decisions

- **Remove three unused manifest dependencies** — `vite-plugin-solid-svg` (app), `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` (root) are removed in iteration `remove-unused-dependencies`. Each was re-verified by grep/import/config tracing and `npm ls` (direct-only, no transitive dependents). Adopting `@noodlestan/tsconfig` instead of removing it was rejected: the base preset adds stricter options (`noUncheckedIndexedAccess`, `declaration`) the current app tsconfig does not declare, so adoption is a build behaviour change and a separate decision, not cleanup.
- **Stop shipping `solid-dev-tools`** — the `DebugStyles` import/render, the dependency, the Vite `optimizeDeps` entry, and the `dev-tools` layer token are removed in the same iteration. The component renders nothing, its styles apply only under `[data-debug]`, and the app renders no such surface, so the rendered UI is unchanged; the executor re-greps before editing and stops if evidence has changed.
- **Keep every other dependency** — app runtime/dev dependencies are imported or tooling-consumed per Findings (`sass-embedded` via Vite SCSS processing, `jsdom` via test-environment pragmas); root tools are the hoisted monorepo set the app scripts invoke, conventions packages are knowledge consumed through the guides and gated by `peer:check`, and `@noodle-commons/peer` provides the `commons-peer-cli` binary. In particular `@types/node` and `@vitest/coverage-v8` stay at the root (deduped by vite/vitest; coverage provider for the app `test:ci`), and no dependency is moved between manifests in this plan.
- **Sanction `CurrentMeasure`** — the service, including its unimported singleton barrel, stays consumer-less by design (a correct-by-construction selector for future measure-level display, per `musical-service-layer.md:36`, `components.md:151`, and the prior Refactor MVP Structure decision). No file is removed for it; a future consumer adopts the barrel as composed.
- **Normalize scripts by composition, not renaming** — app `start` composes `build` + `preview`; no script is added, renamed, or removed, because turbo task names, `lefthook.yml`, and both CI chains bind the current names. No `test:unit` alias is added; the stale doc reference is corrected instead. App engines align to the root `^24.0.0`.
- **Fix the guide by removing the dead path, not adding the package** — the `conventions-npm-manifest` line is deleted from `$METRO/_guide.md` rather than installing a new dependency: `peer:check` passes without it today, and adding a dep contradicts the cleanup direction. If a later conventions decision installs it, the guide line can return with the manifest change.
- **Keep sanctioned workarounds and MVP defaults** — W8 stays because the installed 0.0.13/0.0.12 releases show no detached-dialog fix (Findings); only its version references are refreshed. W9, W1–W7, D1–D5, and the BPM/signature/part defaults are unchanged product or contract decisions, not prototype leftovers to remove without their owning upstream/roadmap work.
- **Boundaries** — three iterations, each independently green and reviewable by concern: dependencies cannot be reviewed mixed with script semantics, and documentation must describe the final script/dependency surface, so the doc sweep runs last. Lockfile regeneration happens inside the dependency iteration (and only if recorded in the script iteration); the final knowledge pass and `$APP/_guide.md` completion stay with Plan: Update MVP Knowledge.

### Knowledge to Update

- `$APP/knowledge/design/workarounds-and-technical-debt.md` — retire or amend items this plan resolves; this plan amends only the W8 version references (W8/W9/D1–D5 otherwise stay).
- `$METRO/_guide.md` — remove the missing `conventions-npm-manifest` path.
- `$APP/README.md` — rewrite for the app package (planning artefacts live in the planning repository).
- `$APP/knowledge/design/overview.md` — verification commands use the real `test`/`test:ci` scripts; heading is no longer Phase 1 verification.
- `$APP/knowledge/design/testing-and-mocking.md` — correct the test-count claim only if CI output differs.
- `$APP/src/app/settings/deferDetachedDialogShow.ts` — comment-only W8 version refresh.

### Follow Ups

- **Update MVP Knowledge** — final post-cleanup knowledge pass; it also owns completing the `$APP/_guide.md` Recommended Reading/Setup/Verification sections and broader Phase 1 label polish deferred from iteration `sweep-documentation-links-and-assumptions`.
- **Upstream modal fix adoption** — when a `@no-comply` release fixes detached `showModal`, remove `deferDetachedDialogShow` (W8) and the `onDiscard` reliance together, per the workarounds document; the 0.0.13 audit found no such fix yet.
- **`@noodlestan/tsconfig` adoption (separate decision)** — extend `$APP/tsconfig.json` from the vite Solid preset only as its own assessed change; this plan removes the unused package instead of adopting its stricter options mid-cleanup.
- **`CurrentMeasure` consumer adoption** — when measure-level display lands, consume the sanctioned selector instead of re-deriving measure state in a screen.

### Feedback

- None.
