# Instructions: `sweep-documentation-links-and-assumptions`

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `sweep-documentation-links-and-assumptions`

**Plan file:** `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/sweep-documentation-links-and-assumptions__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `sweep-documentation-links-and-assumptions`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the `npm run ci` Vitest summary (test files and tests counts) and the `191 runtime tests across 17 files` claim verdict, the exact test commands and their pass/fail evidence, the link-check output, the commit hash and message, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `sweep-documentation-links-and-assumptions`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make every guide path, README claim, and knowledge reference resolve to the current paths, scripts, and symbols, and record the sanctioned workarounds against the installed releases — documentation and comment only, behaviour unchanged: remove the missing conventions guide path from the root guide, rewrite the planning-repository README as an app package README, fix the nonexistent `test:unit` verification commands in the overview, refresh the stale W8 `@no-comply/standard-ui@0.0.11` version references to the installed `0.0.13`, and re-verify the testing count claim against CI output.

This iteration depends on iteration `normalize-scripts-and-configs` being complete first, because the documentation must describe the final script/dependency surface. The sanctioned workarounds themselves stay: W8's `deferDetachedDialogShow` workaround, W9, W1–W7, and D1–D5 are unchanged except for the W8 version wording. Broader prose polish (Phase 1 labels beyond the verification heading, completing the `$APP/_guide.md` sections) is deferred to Plan: Update MVP Knowledge — do not do it here.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/plan.md` — the plan being executed; read the Summary, iteration `sweep-documentation-links-and-assumptions`, its commit blueprint, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`

Files this iteration changes or reads:

- `$METRO/_guide.md`
- `$APP/README.md`
- `$APP/package.json` — read-only: `artDependencies` (the planning relationship) and the installed `@no-comply/standard-ui` version (`0.0.13`).
- `$APP/knowledge/design/overview.md`
- `$APP/knowledge/design/testing-and-mocking.md`
- `$APP/knowledge/design/workarounds-and-technical-debt.md`
- `$APP/src/app/settings/deferDetachedDialogShow.ts` — comment-only change (line 3).
- `$APP/knowledge/design/musical-service-layer.md` — read-only: the `CurrentMeasure` no-production-consumer sanction; unchanged.
- `$APP/knowledge/design/ux-mvp.md` — read-only: `--__beats` reference at line 38 is already correct; unchanged.
- `$APP/src/app/flash/BeatSpaces.tsx`, `$APP/src/app/flash/BeatSpaces.module.scss`, `$APP/src/app/flash/BeatSpaces.test.tsx` — read-only: the `--__beats` references are already correct; unchanged.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root. Step 2 verifies the eight remaining conventions paths resolve after this install.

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

Formatting before verification (from `$METRO`), run before the commit step over the files this iteration changes:

```bash
npx prettier --write _guide.md apps/one/README.md apps/one/knowledge/design/overview.md apps/one/knowledge/design/workarounds-and-technical-debt.md apps/one/src/app/settings/deferDetachedDialogShow.ts
```

Add `apps/one/knowledge/design/testing-and-mocking.md` to that command only if Step 6 corrects the test-count claim.

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration sweeps stale documentation references in one commit. Documentation and one comment change; no behaviour changes. Sanctioned workarounds stay.

- Step 1 / 8 — Confirm setup, baseline, and the stale-reference inventory
- Step 2 / 8 — Remove the missing conventions path from the root guide
- Step 3 / 8 — Rewrite the app README for the app package (license section kept)
- Step 4 / 8 — Fix the overview verification block (`test:unit` commands, heading, closing sentence)
- Step 5 / 8 — Refresh the W8 version references in the debt doc and the TODO comment
- Step 6 / 8 — Verify the test-count claim in `testing-and-mocking.md` against `npm run ci` output
- Step 7 / 8 — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, the link check, and greps (green state)
- Step 8 / 8 — Commit `sweep-stale-doc-links-and-refs`

## Steps

### Step `1 / 8` — Confirm setup, baseline, and the stale-reference inventory

Read every file under `## Mandatory Reading`. Confirm iteration `normalize-scripts-and-configs` is already complete (its commit exists in `$METRO`); if it is not, REPORT A BLOCKER instead of starting.

From `$METRO`, run `npm ci`. Work on branch `main` in `$METRO`. Do not modify anything outside the files listed under `## Changes` in the `$METRO` repository for this iteration (the report file under `$PROJECT` is written afterwards, per "How to Report Back").

Confirm the baseline before you start: from `$APP`, run `npm run ci` and record the Vitest summary line (Test Files and Tests counts). If the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Verify the stale-reference inventory read-only (from `$METRO`, excluding `node_modules` and `package-lock.json`):

- `grep -rn "conventions-npm-manifest" _guide.md apps/one` — only `$METRO/_guide.md:38`.
- `grep -rn "test:unit" apps/one/knowledge apps/one/README.md _guide.md apps/one/_guide.md` — only `apps/one/knowledge/design/overview.md:50-51` (two commands).
- `grep -rn "AudioProof" --exclude-dir=node_modules --exclude=package-lock.json .` — no matches.
- `grep -rn "standard-ui@0.0.11" apps/one/knowledge apps/one/src` — only `workarounds-and-technical-debt.md:39` (W8) and `deferDetachedDialogShow.ts:3` (TODO comment). `$APP/package.json` declares `@no-comply/standard-ui` `0.0.13`.
- `grep -n "_roadmap/\|_backlog/" apps/one/README.md` — hits at lines 10–11 in the planning-repo Contents list being rewritten in Step 3.
- `grep -rn -- "--beats" apps/one/src apps/one/knowledge` — no matches for the exact `--beats` property; `--__beats` appears at `BeatSpaces.tsx:26`, `BeatSpaces.module.scss:18`, `BeatSpaces.test.tsx:137,144`, `components.md:47`, and `ux-mvp.md:38`, and those are already correct and stay.

If any hit appears outside the files listed above, the evidence has changed — stop and REPORT A BLOCKER instead of editing. Do not expand scope to other broken references; report them.

### Step `2 / 8` — Remove the missing conventions path from the root guide

In `$METRO/_guide.md`, delete exactly one line from the conventions list (line 38):

```md
- `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md` — NPM Manifest conventions.
```

Keep the other eight listed paths unchanged and in order (`conventions-repository`, `conventions-package`, `conventions-knowledge`, `conventions-typescript`, `conventions-typescript-testing`, `conventions-solidjs`, `conventions-jsx`, `conventions-scss`). After `npm ci` (Step 1), each of the eight resolves on disk under `$METRO/node_modules/@noodlestan/` — verify with `test -e` for each `art/index.md` path and record the result; `conventions-knowledge` resolves transitively via `conventions-package` and stays. Do not install the missing package instead; removing the dead path is the decision.

### Step `3 / 8` — Rewrite the app README for the app package (license section kept)

In `$APP/README.md`, replace lines 1–11 (title through the Contents list, up to the blank line before `## License`) with exactly:

```md
# Metro One

> The first Stickfoo Metro metronome application.

Application package for the Metro One metronome (`@stickfoo/metro-one`).

## Contents

- `src/` — application source
- `knowledge/` — design and decisions
- `public/audio/` — audio samples (`public/audio/metronome/click.wav`, `public/audio/metronome/wood.mp3`)

## Commands

Run from `apps/one`:

- `npm run dev` — start the Vite dev server
- `npm run build` — build the application
- `npm run preview` — preview the production build
- `npm run start` — build first, then preview
- `npm run ci` — run lint, type-check, build, and tests

Planning artefacts live in the planning repository declared by `artDependencies` in `package.json`, not in planning folders in this package.
```

Keep the License section (`## License` through the end of the file) byte-for-byte unchanged. The replacement text must not contain a `_roadmap/` or `_backlog/` path — Step 7 greps for them. The `src/`, `knowledge/`, and `public/audio/metronome/` paths named above exist on disk; do not rename them.

### Step `4 / 8` — Fix the overview verification block (`test:unit` commands, heading, closing sentence)

In `$APP/knowledge/design/overview.md`, make exactly three edits and no other overview rewrite:

1. Heading (line 45): `## Phase 1 Verification` → `## Verification`.
2. Verification commands (lines 50–51): replace
   ```bash
   npm run test:unit --workspace @stickfoo/metro-one -- --run
   npm run test:unit --workspace @stickfoo/metro-one -- --run --coverage
   ```
   with
   ```bash
   npm run test --workspace @stickfoo/metro-one
   npm run test:ci --workspace @stickfoo/metro-one
   ```
   Keep the remaining commands in the block (`npm run build --workspace ...`, `npm run dev --workspace ...`, `npm run ci`) unchanged. The `test` and `test:ci` scripts already run Vitest with/without coverage, so no `-- --run` suffix is needed. Do not add a `test:unit` script to any manifest for this.
3. Closing sentence (line 59): replace `Each Phase 1 implementation iteration was delivered as one atomic commit. Commit policy varied by plan and is recorded in each plan's Commit table.` with:
   ```md
   Verification is `npm run ci` in `apps/one` and at the repository root.
   ```

Do not touch any other Phase 1 label in the overview (for example the Purpose line); broader Phase 1 prose polish belongs to Plan: Update MVP Knowledge.

### Step `5 / 8` — Refresh the W8 version references in the debt doc and the TODO comment

- `$APP/knowledge/design/workarounds-and-technical-debt.md` (W8, line 39) — replace `@no-comply/standard-ui@0.0.11` with `@no-comply/standard-ui@0.0.13`. Keep the rest of the W8 paragraph unchanged, including the pending-upstream-fix wording ("Remove it (and the `onDiscard` reliance; `onClose` is the reliable dismissal sync) when the upstream fix is installed."). W1–W7, W9, and D1–D5 text is otherwise unchanged.
- `$APP/src/app/settings/deferDetachedDialogShow.ts` (line 3) — replace `@no-comply/standard-ui@0.0.11` with `@no-comply/standard-ui@0.0.13` in the TODO comment, giving: `// TODO: Temporary workaround for @no-comply/standard-ui@0.0.13; remove after an upstream fix.` Comment only — no code line in this file changes, and the workaround itself stays.

### Step `6 / 8` — Verify the test-count claim in `testing-and-mocking.md` against `npm run ci` output

From `$APP`, run `npm run ci` and read the Vitest summary from its output (Test Files count and Tests count).

The claim at `$APP/knowledge/design/testing-and-mocking.md:10` reads: `The suite currently runs **191 runtime tests across 17 files**.`

- If CI reports 191 tests across 17 files, make no edit to `testing-and-mocking.md`, and record the claim and the CI values in the report.
- If CI reports different values, correct only the two numbers in that bold phrase (for example `**193 runtime tests across 17 files**` with the CI values substituted), keep the rest of the sentence and paragraph unchanged, and record both the old claim and the CI values in the report. Do not add or remove tests to make the claim true.

### Step `7 / 8` — Format, run `$APP` and `$METRO` `npm run ci`, `npm run peer:check`, the link check, and greps (green state)

From `$METRO`:

1. Run the Prettier command from `## Operating Instructions` over the changed files (plus `apps/one/knowledge/design/testing-and-mocking.md` only if Step 6 edited it).
2. From `$APP`, run `npm run ci`. It MUST pass; this is documentation/comment only, behaviour unchanged. Confirm the Vitest summary still matches the `testing-and-mocking.md` claim after any Step 6 correction.
3. From `$METRO`, run `npm run ci` and `npm run peer:check`. Both MUST pass.
4. Link check (from `$METRO`): every relative markdown link in `$APP/knowledge/**` and both `_guide.md` files resolves. Run:
   ```bash
   python3 - <<'PY'
   import re, pathlib
   roots = [pathlib.Path('apps/one/knowledge'), pathlib.Path('_guide.md'), pathlib.Path('apps/one/_guide.md')]
   for root in roots:
       files = sorted(root.rglob('*.md')) if root.is_dir() else [root]
       for f in files:
           for m in re.finditer(r'\]\(([^)]+)\)', f.read_text()):
               t = m.group(1).split('#')[0].strip()
               if t and not t.startswith(('http://', 'https://', 'mailto:')) and not (f.parent / t).exists():
                   print(f, t)
   PY
   ```
   Expected output: none. If it prints a broken link outside the files edited in Steps 2–5, do not fix it here — record it in the report and REPORT A BLOCKER instead of expanding scope. Backticked source paths in the edited knowledge files must also exist; the `--__beats` references (`BeatSpaces.tsx`, `BeatSpaces.module.scss`, the focused test, `ux-mvp.md`) are already correct and stay unchanged.
5. Greps (from `$METRO`, excluding `node_modules` and `package-lock.json`): `conventions-npm-manifest` — no hits. `test:unit` — no hits in knowledge, READMEs, or guides. `AudioProof` — no hits. Exact `--beats` property (`grep -rn -- "--beats" apps/one/src apps/one/knowledge`) — no hits, while `--__beats` remains in the five locations from Step 1. `_roadmap/` and `_backlog/` paths in `apps/one/README.md` (`grep -n "_roadmap/\|_backlog/" apps/one/README.md`) — no hits. `standard-ui@0.0.11` in `apps/one/knowledge` and `apps/one/src` — no hits; `standard-ui@0.0.13` present in both W8 locations.
6. Inspect `git status` and `git diff --name-only` from `$METRO` to confirm only these files changed: `_guide.md`, `apps/one/README.md`, `apps/one/knowledge/design/overview.md`, `apps/one/knowledge/design/workarounds-and-technical-debt.md`, `apps/one/src/app/settings/deferDetachedDialogShow.ts`, and `apps/one/knowledge/design/testing-and-mocking.md` only if Step 6 corrected the count. Confirm `git diff apps/one/src/app/settings/deferDetachedDialogShow.ts` shows only the line-3 comment change.

### Step `8 / 8` — Commit `sweep-stale-doc-links-and-refs`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `sweep-stale-doc-links-and-refs`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Fix stale guide paths, app README, and verification commands.

- Remove missing `conventions-npm-manifest` path from the root guide.
- Rewrite app README; fix `test:unit` verification commands in overview.
- Refresh W8 version references; sanctioned workarounds stay.
```

Execute from `$METRO`:

1. Stage only the files of this commit (include `apps/one/knowledge/design/testing-and-mocking.md` only if Step 6 edited it):
   ```bash
   git add _guide.md apps/one/README.md apps/one/knowledge/design/overview.md apps/one/knowledge/design/workarounds-and-technical-debt.md apps/one/src/app/settings/deferDetachedDialogShow.ts
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   docs(metro-one): Fix stale guide paths, app README, and verification commands.

   - Remove missing `conventions-npm-manifest` path from the root guide.
   - Rewrite app README; fix `test:unit` verification commands in overview.
   - Refresh W8 version references; sanctioned workarounds stay.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main` with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci`, `$METRO` `npm run ci`, and `$METRO` `npm run peer:check` pass, with the exact commands and outcomes recorded in the report; documentation/comment only, behaviour unchanged.
- Verify the link check prints nothing: every relative markdown link in `$APP/knowledge/**` and both `_guide.md` files resolves, and backticked source paths in the edited files exist.
- Verify the greps: no `conventions-npm-manifest`, `test:unit`, `AudioProof`, exact `--beats`, `standard-ui@0.0.11`, or `_roadmap/`/`_backlog/` paths in `$APP/README.md`; `--__beats` references unchanged; W8 references now read `@no-comply/standard-ui@0.0.13` in both locations.
- Verify the `testing-and-mocking.md` count verdict is recorded: CI Test Files/Tests values vs. the claim, and either no edit (values matched) or only the bold numbers corrected.
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-complete-mvp-cleanup/instructions/sweep-documentation-links-and-assumptions__report.md` with changed files, test evidence, link-check output, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
