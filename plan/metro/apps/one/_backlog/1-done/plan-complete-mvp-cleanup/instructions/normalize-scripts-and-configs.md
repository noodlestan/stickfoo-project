# Instructions: `normalize-scripts-and-configs`

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `normalize-scripts-and-configs`

**Plan file:** `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/normalize-scripts-and-configs__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `normalize-scripts-and-configs`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), whether `package-lock.json` changed and why, the exact test commands and their pass/fail evidence, the commit hash and message, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `normalize-scripts-and-configs`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Give `start`/`preview` one composition path and align the app engine and Prettier-ignore config with the monorepo root, without renaming any turbo- or lefthook-referenced script and without changing behaviour: the app `start` script composes the named `build` and `preview` scripts instead of duplicating the `build` body inline, the app declares Node `^24.0.0` like the root, the root `.prettierignore` lists the real `coverage/` output instead of two nonexistent paths, and the root README describes the normalized entries correctly.

This iteration depends on iteration `remove-unused-dependencies` being complete first. No script is added, renamed, or removed: root `turbo`/`dev`/`clean`/`lint`/`lint:fix`/`ci:root`/`ci`/`peer:check` and app `dev`/`preview`/`build`/`build:clean`/`test`/`test:ci`/`test:watch`/`lint`/`lint:fix`/`ci` are all referenced by `turbo.json`, `lefthook.yml`, the CI chains, or convention, and turbo task names must match package script names. Do not add a `test:unit` alias script — the stale reference is fixed in documentation in the next iteration.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md` — the plan being executed; read the Summary, iteration `normalize-scripts-and-configs`, its commit blueprint, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`

Files this iteration changes or reads:

- `$APP/package.json`
- `$METRO/package.json` — read-only: the root `engines.node`, `packageManager`, and `devEngines` values the app engines must match.
- `$METRO/.nvmrc` — read-only: pins Node `24`.
- `$METRO/.prettierignore`
- `$APP/.prettierignore` — read-only: already lists `dist/` and `coverage/`; unchanged.
- `$METRO/README.md`
- `$METRO/turbo.json` — read-only: confirms turbo task names bind the current script names (no renames).
- `$METRO/lefthook.yml` — read-only: confirms `clean`, `peer:check`, and `ci` are hook-referenced (no renames).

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
npm run build # first half of the composed `start` script.
```

From `$METRO`:

```bash
npm run ci # root prettier check, then turbo run ci over the workspaces.
npm run peer:check # enforces Noodlestan Commons conventions.
npm run lint # root Prettier check only, with the normalized ignore file.
```

Formatting before verification (from `$METRO`), run before the commit step over the files this iteration changes:

```bash
npx prettier --write apps/one/package.json README.md
```

`.prettierignore` is not a Prettier-formattable file; do not run Prettier on it.

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration normalizes scripts and configs in one commit. No script name changes; only the `start` body, the app `engines.node` value, the root `.prettierignore` entries, and the root README script descriptions change.

- Step 1 / 6 — Confirm setup, baseline, and current values
- Step 2 / 6 — Normalize the app `start` script and `engines.node`
- Step 3 / 6 — Replace the dead root `.prettierignore` entries
- Step 4 / 6 — Correct the root README Scripts list
- Step 5 / 6 — Regenerate the lockfile only if the engines change is recorded; format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, root `lint`, app `build`, and greps (green state)
- Step 6 / 6 — Commit `normalize-scripts-and-configs`

## Steps

### Step `1 / 6` — Confirm setup, baseline, and current values

Read every file under `## Mandatory Reading`. Confirm iteration `remove-unused-dependencies` is already complete (its two commits exist in `$METRO`); if it is not, REPORT A BLOCKER instead of starting.

From `$METRO`, run `npm ci`. Work on branch `main` in `$METRO`. Do not modify anything outside the files listed under `## Changes` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Confirm the baseline before you start: from `$APP`, run `npm run ci`. If the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Verify the current values read-only:

- `$APP/package.json:37` — `"start": "vite build && vite preview",`
- `$APP/package.json:30` — `"engines.node": ">=22"` under `"engines"`, while `$METRO/package.json:20` declares `"node": "^24.0.0"` and `$METRO/.nvmrc` contains `24`.
- `$METRO/.prettierignore` — exactly three lines: `.coverage/`, `env.d.ts`, `dist/`. Neither `.coverage/` nor `env.d.ts` exists on disk.
- `$APP/.prettierignore` — already lists `dist/` and `coverage/`; unchanged by this iteration.
- `$METRO/README.md:19-23` — the Scripts list describes `npm run turbo lint` as "Lint all packages (Prettier + ESLint)" and does not name the root `lint` script or the app `dev`/`start`/`preview` commands.

If any current value differs from the above, the evidence has changed — stop and REPORT A BLOCKER instead of editing. Never run `npm run start` or `npm run dev` to verify: both start long-running servers. The composed `start` is verified by its `build` half only (Step 5).

### Step `2 / 6` — Normalize the app `start` script and `engines.node`

In `$APP/package.json`, make exactly two value changes and nothing else:

- `"start": "vite build && vite preview",` → `"start": "npm run build && npm run preview",`
- `"node": ">=22"` (under `"engines"`) → `"node": "^24.0.0"`

Keep every script name, every other script body, and every dependency unchanged and in order. Do not add a `test:unit` alias.

### Step `3 / 6` — Replace the dead root `.prettierignore` entries

In `$METRO/.prettierignore`, replace the `.coverage/` line and the `env.d.ts` line with a single `coverage/` line, keeping `dist/`. The file afterwards contains exactly:

```text
coverage/
dist/
```

Do not touch `$APP/.prettierignore`.

### Step `4 / 6` — Correct the root README Scripts list

In `$METRO/README.md`, replace the five Scripts bullets (lines 19–23, from the `npm run turbo build` bullet through the `npm run peer:check` bullet) with exactly:

```md
- **$** `npm run turbo build` — Build all packages.
- **$** `npm run turbo test` — Run tests in all packages.
- **$** `npm run turbo lint` — Lint all packages (app: Prettier + ESLint + type-check).
- **$** `npm run lint` — Root Prettier check only.
- **$** `npm run ci` — Run all CI scripts in all packages.
- **$** `npm run peer:check` — Enforce Noodlestan Commons conventions.
- **$** App commands run from `apps/one`: `npm run dev`, `npm run build`, `npm run preview`, and `npm run start` (`start` builds first, then previews).
```

Keep the rest of `$METRO/README.md` (title, Packages table, License) unchanged.

### Step `5 / 6` — Regenerate the lockfile only if the engines change is recorded; format, run checks, and greps (green state)

1. From `$METRO`, run `npm install`, then inspect `git diff --stat package-lock.json` and `git diff package-lock.json`:
   - If there is no lockfile diff, keep `package-lock.json` unchanged and record that in the report.
   - If the only diff is the recorded engines change for the `@stickfoo/metro-one` workspace entry (the `engines.node` value), keep the regenerated lockfile for the commit.
   - No dependency is added or removed in this iteration. If the lockfile diff contains dependency changes or unrelated churn, restore it with `git checkout -- package-lock.json` from `$METRO`, record the churn in the report, and continue without it only if the checks below still pass; otherwise REPORT A BLOCKER.
2. From `$METRO`, run the Prettier command from `## Operating Instructions` over `apps/one/package.json` and `README.md`.
3. From `$APP`, run `npm run ci`. It MUST pass; behaviour is unchanged (the engines change included).
4. From `$METRO`, run `npm run ci` and `npm run peer:check`. Both MUST pass.
5. From `$METRO`, run `npm run lint` (root Prettier check only). It MUST pass with the normalized ignore file. From `$APP`, run `npm run build`. It MUST pass as the first half of the composed `start` script. Do not run `npm run start` or `npm run dev`.
6. Greps (from `$METRO`): `grep -n '"start"\|"node"' apps/one/package.json` shows `"start": "npm run build && npm run preview"` and `"node": "^24.0.0"`. `cat .prettierignore` shows exactly `coverage/` then `dist/`. The app script names are unchanged: `dev`, `preview`, `start`, `lint`, `lint:fix`, `build`, `build:clean`, `test`, `test:ci`, `test:watch`, `ci` — no script added, renamed, or removed, and no `test:unit` script exists in `$APP/package.json`.
7. Inspect `git status` and `git diff --name-only` from `$METRO` to confirm only these files changed: `apps/one/package.json`, `.prettierignore`, `README.md`, and `package-lock.json` only if Step 5.1 kept an engines-only lockfile diff.

### Step `6 / 6` — Commit `normalize-scripts-and-configs`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `normalize-scripts-and-configs`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
configs(metro-one): Normalize app `start` script, engines, and Prettier ignores.

- Compose `start` from `build` and `preview`; align engines with the root.
- Replace dead `.prettierignore` entries with `coverage/`; keep `dist/`.
- Correct root README script descriptions for the normalized entries.
```

Execute from `$METRO`:

1. Stage only the files of this commit (include `package-lock.json` only if Step 5.1 kept an engines-only diff):
   ```bash
   git add apps/one/package.json .prettierignore README.md
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   configs(metro-one): Normalize app `start` script, engines, and Prettier ignores.

   - Compose `start` from `build` and `preview`; align engines with the root.
   - Replace dead `.prettierignore` entries with `coverage/`; keep `dist/`.
   - Correct root README script descriptions for the normalized entries.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main` with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci`, `$METRO` `npm run ci`, `$METRO` `npm run peer:check`, `$METRO` `npm run lint`, and `$APP` `npm run build` pass, with the exact commands and outcomes recorded in the report.
- Verify `start` is `npm run build && npm run preview`, app `engines.node` is `^24.0.0`, root `.prettierignore` is exactly `coverage/` then `dist/`, and no script was added, renamed, or removed (in particular, no `test:unit` alias).
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/normalize-scripts-and-configs__report.md` with changed files, lockfile outcome, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
