# Instructions: `remove-unused-dependencies`

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `remove-unused-dependencies`

**Plan file:** `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/remove-unused-dependencies__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `remove-unused-dependencies`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence for both commits, both commit hashes and messages, confirmation that each `package-lock.json` diff contained removals only, and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `remove-unused-dependencies`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Remove every dependency with no import, config, script, or guide consumer, and stop shipping the dev-tools UI in the production root, without changing behaviour, in two commits executed in this order: first the three unused manifest dependencies (`vite-plugin-solid-svg`, `@noodlestan/tsconfig`, `@noodlestan/conventions-unit-tests`), then the `@no-comply/solid-dev-tools` `DebugStyles` removal. Each commit is independently green.

This is iteration 1 of the 3-iteration plan **Complete MVP Cleanup**. Behaviour must not change: `DebugStyles` renders an empty fragment and its stylesheet only styles `[data-debug]` surfaces, which the app never renders, so removing it leaves the rendered UI unchanged. No other dependency is removed, moved between manifests, or added.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md` — the plan being executed; read the Summary, iteration `remove-unused-dependencies`, its two commit blueprints, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-typescript-testing/art/index.md`

Files this iteration changes or reads:

- `$METRO/package.json`
- `$APP/package.json`
- `$METRO/package-lock.json` — read-only except for regeneration via `npm install`; inspect its diff after each regeneration.
- `$APP/src/providers/UIRoot/UIRootProvider.tsx`
- `$APP/vite.config.ts`
- `$APP/src/styles/layers.css`
- `$APP/tsconfig.json` — read-only: confirms no tsconfig `extends` the `@noodlestan/tsconfig` preset being removed.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root.

### Verifying Completion

From `$APP`:

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

From `$METRO`:

```bash
npm run ci # root prettier check, then turbo run ci over the workspaces.
npm run peer:check # enforces Noodlestan Commons conventions.
```

Formatting before verification (from `$METRO`), run before each commit step over the files that commit changes:

```bash
npx prettier --write package.json apps/one/package.json
npx prettier --write apps/one/package.json apps/one/vite.config.ts apps/one/src/providers/UIRoot/UIRootProvider.tsx apps/one/src/styles/layers.css
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint messages in the commit steps below.

## Changes

This iteration removes unused dependencies in two commits: manifest dependencies first, dev-tools UI second. Behaviour is unchanged. No test file is edited: no test references `DebugStyles` or `solid-dev-tools` (verified in Step 1), and app-render tests exercise `UIRootProvider` indirectly and must pass unchanged.

- Step 1 / 7 — Confirm setup, baseline, and re-run the evidence greps
- Step 2 / 7 — Remove the three unused manifest dependencies and regenerate the lockfile
- Step 3 / 7 — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, and greps (first-commit green state)
- Step 4 / 7 — Commit `remove-unused-manifest-deps`
- Step 5 / 7 — Remove `DebugStyles` usage, the Vite exclude entry, the app dependency, and the `dev-tools` layer token; regenerate the lockfile
- Step 6 / 7 — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, and greps (second-commit green state)
- Step 7 / 7 — Commit `remove-dev-tools-debug-styles`

RULE: Execute the commits in the plan's order — `remove-unused-manifest-deps` first, `remove-dev-tools-debug-styles` second. Do not remove `DebugStyles` or the `@no-comply/solid-dev-tools` dependency before the first commit exists and is green.

## Steps

### Step `1 / 7` — Confirm setup, baseline, and re-run the evidence greps

Read every file under `## Mandatory Reading`.

From `$METRO`, run `npm ci`. Work on branch `main` in `$METRO`. Do not modify anything outside the files listed under `## Changes` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Confirm the baseline before you start: from `$APP`, run `npm run ci`. If the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Re-run the audit evidence greps read-only. Expected hits before any edit:

- From `$METRO`: `grep -rn "vite-plugin-solid-svg" --exclude-dir=node_modules --exclude=package-lock.json .` — only `apps/one/package.json:60` (`"vite-plugin-solid-svg": "0.8.1"` in devDependencies).
- From `$METRO`: `grep -rn "@noodlestan/tsconfig" --exclude-dir=node_modules --exclude=package-lock.json .` — only `package.json:64` (`"@noodlestan/tsconfig": "0.2.1"`).
- From `$METRO`: `grep -rn "conventions-unit-tests" --exclude-dir=node_modules --exclude=package-lock.json .` — only `package.json:61` (`"@noodlestan/conventions-unit-tests": "0.1.0"`).
- From `$APP`: `grep -rn "DebugStyles\|solid-dev-tools" src vite.config.ts package.json` — only the import at `src/providers/UIRoot/UIRootProvider.tsx:13`, the render at `:39`, the `optimizeDeps.exclude` entry at `vite.config.ts:11`, and the dependency at `package.json:49`. No test file matches.
- From `$APP`: `grep -rn "data-debug" src` — no matches.
- From `$APP`: `find src -name "*.svg"` — no files.
- From `$METRO`: `grep -n "extends" apps/one/tsconfig.json` — no `extends` entry; the tsconfig extends nothing.

If any hit appears outside the files listed above, the evidence has changed — stop and REPORT A BLOCKER instead of removing anything. Do not improvise replacements.

### Step `2 / 7` — Remove the three unused manifest dependencies and regenerate the lockfile

- `$APP/package.json` — from devDependencies, delete the whole line `"vite-plugin-solid-svg": "0.8.1",`. Keep every other devDependency unchanged and in order.
- `$METRO/package.json` — from devDependencies, delete the whole lines `"@noodlestan/conventions-unit-tests": "0.1.0",` and `"@noodlestan/tsconfig": "0.2.1",`. Keep every other devDependency unchanged and in order.
- Regenerate the single root lockfile: from `$METRO`, run `npm install`. Then inspect `git diff package-lock.json` from `$METRO`: the diff must contain only removals of the three packages above (their manifest mirror entries and their `node_modules/...` lock entries; all three are direct-only, none transitive). No version bumps, no additions. If the lockfile diff contains anything else, stop and REPORT A BLOCKER — do not commit a churned lockfile.

### Step `3 / 7` — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, and greps (first-commit green state)

From `$METRO`:

1. Run the first Prettier command from `## Operating Instructions` over `package.json` and `apps/one/package.json`. Do not format `package-lock.json`.
2. From `$APP`, run `npm run ci`. It MUST pass; behaviour is unchanged.
3. From `$METRO`, run `npm run ci` and `npm run peer:check`. Both MUST pass.
4. Greps (from `$METRO`, excluding `node_modules` and the lockfile): `vite-plugin-solid-svg`, `@noodlestan/tsconfig`, and `conventions-unit-tests` return no hits in manifests, sources, or configs.
5. `DebugStyles` and `solid-dev-tools` still appear only in `UIRootProvider.tsx`, `vite.config.ts`, and `$APP/package.json` — the second commit has not happened yet.
6. Inspect `git status` and `git diff --name-only` from `$METRO` to confirm only three files changed: `package.json`, `apps/one/package.json`, and `package-lock.json`.

### Step `4 / 7` — Commit `remove-unused-manifest-deps`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `remove-unused-manifest-deps`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
configs(metro-one): Remove unused dependencies from app and root manifests.

- Remove `vite-plugin-solid-svg` from `@stickfoo/metro-one`.
- Remove `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests`.
- Regenerate `package-lock.json` with removals only.
```

Execute from `$METRO`:

1. Stage only the files of the first commit:
   ```bash
   git add package.json apps/one/package.json package-lock.json
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   configs(metro-one): Remove unused dependencies from app and root manifests.

   - Remove `vite-plugin-solid-svg` from `@stickfoo/metro-one`.
   - Remove `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests`.
   - Regenerate `package-lock.json` with removals only.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report, then continue with Step 5. Do not report back yet.

### Step `5 / 7` — Remove `DebugStyles` usage, the Vite exclude entry, the app dependency, and the `dev-tools` layer token; regenerate the lockfile

- `$APP/src/providers/UIRoot/UIRootProvider.tsx` — delete exactly two lines: the import `import { DebugStyles } from '@no-comply/solid-dev-tools';` (line 13) and the render `<DebugStyles />` (line 39). Keep `ThemeStandard` (import and `<ThemeStandard />` render) and every provider (`ContextRootProvider`, `ModeContextProvider`, `ThemeContextProvider`, `SurfaceContextProvider`, `ContextEffects`) unchanged and in order. No test edits: no test references `DebugStyles`; if a test failure names `DebugStyles`, REPORT A BLOCKER instead of editing test expectations.
- `$APP/vite.config.ts` — from `optimizeDeps.exclude`, delete the entry `'@no-comply/solid-dev-tools',` (line 11). Keep the other five entries unchanged and in order, and keep `plugins: [solid()]` and the rest of the config unchanged.
- `$APP/package.json` — from dependencies, delete the whole line `"@no-comply/solid-dev-tools": "0.0.13",`. Keep every other dependency unchanged and in order.
- `$APP/src/styles/layers.css` — change line 1 from `@layer reset, composables, theme, lib, app, dev-tools;` to `@layer reset, composables, theme, lib, app;`. Keep the rest of the file unchanged; the relative order of the remaining layers is unchanged and no app rule lives in the removed layer.
- Regenerate the lockfile again: from `$METRO`, run `npm install`. Inspect `git diff package-lock.json` from `$METRO`: since the first commit, the diff must contain only removals of `@no-comply/solid-dev-tools`. If it contains anything else, stop and REPORT A BLOCKER.

### Step `6 / 7` — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, and greps (second-commit green state)

From `$METRO`:

1. Run the second Prettier command from `## Operating Instructions` over `apps/one/package.json`, `apps/one/vite.config.ts`, `apps/one/src/providers/UIRoot/UIRootProvider.tsx`, and `apps/one/src/styles/layers.css`. Do not format `package-lock.json`.
2. From `$APP`, run `npm run ci`. It MUST pass; the rendered UI is unchanged.
3. From `$METRO`, run `npm run ci` and `npm run peer:check`. Both MUST pass.
4. Greps (from `$APP`): `grep -rn "DebugStyles\|solid-dev-tools" src vite.config.ts package.json` — no matches. `grep -rn "dev-tools" src` — no matches (covers the removed layer token). `grep -rn "data-debug" src` — still no matches.
5. Inspect `git status` and `git diff --name-only` from `$METRO` to confirm only the second-commit files changed since the first commit: `apps/one/package.json`, `apps/one/vite.config.ts`, `apps/one/src/providers/UIRoot/UIRootProvider.tsx`, `apps/one/src/styles/layers.css`, and `package-lock.json`.

### Step `7 / 7` — Commit `remove-dev-tools-debug-styles`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `remove-dev-tools-debug-styles`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
refactor(metro-one): Stop shipping dev-tools `DebugStyles` in the UI root.

- Remove `DebugStyles` import and render from `UIRootProvider`.
- Remove `@no-comply/solid-dev-tools` from the app manifest and Vite config.
- Remove the `dev-tools` layer token; regenerate `package-lock.json`.
```

Execute from `$METRO`:

1. Stage only the files of the second commit:
   ```bash
   git add apps/one/package.json apps/one/vite.config.ts apps/one/src/providers/UIRoot/UIRootProvider.tsx apps/one/src/styles/layers.css package-lock.json
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   refactor(metro-one): Stop shipping dev-tools `DebugStyles` in the UI root.

   - Remove `DebugStyles` import and render from `UIRootProvider`.
   - Remove `@no-comply/solid-dev-tools` from the app manifest and Vite config.
   - Remove the `dev-tools` layer token; regenerate `package-lock.json`.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly two local commits were created on `$METRO` branch `main`, in the plan's order (`remove-unused-manifest-deps`, then `remove-dev-tools-debug-styles`), with the exact commit messages, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci`, `$METRO` `npm run ci`, and `$METRO` `npm run peer:check` pass after each commit, with the exact commands and outcomes recorded in the report.
- Verify the greps: no `vite-plugin-solid-svg`, `@noodlestan/tsconfig`, `conventions-unit-tests`, `DebugStyles`, `solid-dev-tools`, or `data-debug` hits in `$METRO` manifests, sources, or configs (excluding `node_modules` and the lockfile); no `dev-tools` hit in `$APP/src`.
- Verify each `package-lock.json` diff contained removals only (the three manifest packages in the first commit; `@no-comply/solid-dev-tools` in the second).
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/remove-unused-dependencies__report.md` with changed files, test evidence, both commit hashes, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
