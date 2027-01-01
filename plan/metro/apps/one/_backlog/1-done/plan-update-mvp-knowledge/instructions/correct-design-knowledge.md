# Instructions: `correct-design-knowledge`

**Plan:** `update-mvp-knowledge`

**Iteration Id:** `correct-design-knowledge`

**Plan file:** `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

RULE: Docs only. Do not edit code, manifests, or configs in `$METRO`, and do not edit the plan, the milestone, or any document not listed in `## Changes`. If re-verification contradicts the plan's audit, REPORT A BLOCKER instead of broadening scope.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/instructions/correct-design-knowledge__report.md`. No separate delegation record is created. The report file lives in the planning repository and is NOT part of the `$METRO` commit.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `correct-design-knowledge`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table, the exact verification commands and results (including the re-grep evidence from Step 1 and Step 6), the commit hash and message, confirmation the commit was not pushed, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `correct-design-knowledge`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Correct every design-document claim that drifted after the port and cleanup, without rewriting descriptions the plan's audit verified as accurate. This is the first iteration of plan **Update MVP Knowledge** ("Make the knowledge base reflect the completed MVP"); it has no iteration dependencies. The audit evidence is recorded in the plan's Findings — read the audit bullets for `design/overview.md`, `design/components.md`, `design/musical-service-layer.md`, and `design/testing-and-mocking.md` before editing.

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md` — Summary, iteration `correct-design-knowledge` (Changes and commit blueprint), Findings, Decisions.
- `$APP/knowledge/design/overview.md`, `$APP/knowledge/design/components.md`, `$APP/knowledge/design/musical-service-layer.md`, `$APP/knowledge/design/testing-and-mocking.md` — the documents being corrected.
- `$APP/knowledge/design/ux-mvp.md` and `$APP/knowledge/design/workarounds-and-technical-debt.md` — verify-only in this iteration (Step 6); read them so you can re-grep their claims.
- `$APP/src/providers/UIRoot/UIRootProvider.tsx` and `$APP/src/styles/layers.css` — provider composition evidence (no dev-tools UI ships).
- `$APP/src/app/screens/VisualizationScreen.tsx` — `Display` `Metro One` heading and `Failed to start metronome.` alert evidence.
- `$APP/src/test/helpers/transport/transportMock.ts` — `drawMock` is the only Draw double helper.
- `$APP/src/app/audio/services/Sampler/types.ts` and `$APP/src/app/audio/services/Sampler/index.ts` — Sampler exposes only the `createSampler({ map })` factory.
- `$APP/src/app/audio/services/Transport/createTransportService.ts` and `$APP/src/app/audio/services/Transport/types.ts` — `handleLoopStart` sequence; no skip listeners, no `onSkip`.
- `$APP/package.json` — `preview`/`start` scripts and runtime dependencies.
- `$APP/vite.config.ts` — coverage include/exclude lists, `optimizeDeps.exclude`.
- `$METRO/lefthook.yml` and `$METRO/package.json` — lefthook sequence and root `ci` composition.
- `$WORKSPACE/.agents/skills/agent-worker/SKILL.md` — worker mode contract.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit message conventions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

Follow the Metro repository setup before running checks: from `$METRO`, run `npm ci` only if dependencies are not installed (see `$METRO/_guide.md`, Setting Up). Do not install anything else.

### Verifying Completion

Prettier-check every touched doc; verify every relative link and cited backticked source path in `$APP/knowledge/**` resolves; `npm run ci` in `$APP` and at `$METRO` must pass unaffected (docs only), and `npm run peer:check` at `$METRO` must pass.

### Writing Commit Message

Use the blueprint message in the commit step exactly, and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only, in `$APP/knowledge/design/`: correct `overview.md`, `components.md`, `musical-service-layer.md`, and `testing-and-mocking.md` in place; verify-only (no edit expected) `ux-mvp.md` and `workarounds-and-technical-debt.md`.

- Step 1 / 8 — Re-verify the audit evidence in code and manifests
- Step 2 / 8 — Correct `design/overview.md`
- Step 3 / 8 — Correct `design/components.md`
- Step 4 / 8 — Correct `design/musical-service-layer.md`
- Step 5 / 8 — Correct `design/testing-and-mocking.md`
- Step 6 / 8 — Verify-only: `design/ux-mvp.md` and `design/workarounds-and-technical-debt.md`
- Step 7 / 8 — Format, link/path resolution, and verification greps
- Step 8 / 8 — Commit `correct-design-knowledge` (`NOPUSH`, from `$METRO`)

## Steps

### Step `{1 / 8}` — Re-verify the audit evidence in code and manifests

Goal: confirm every stale claim below still exists in the docs and every correction is backed by current code/manifests, before editing anything.

Run these checks from `$METRO` and keep the output for your report; if any check contradicts the expected result, REPORT A BLOCKER instead of editing:

- `grep -rn "Phase 1" apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md` — expect one purpose hit in each file.
- `grep -rn "getDrawMock" apps/one/src` — expect no matches; `grep -n "drawMock" apps/one/src/test/helpers/transport/transportMock.ts` — expect the `drawMock` export (line 19).
- `grep -rn "skip listeners\|Slot sampler" apps/one/knowledge/design/musical-service-layer.md` — expect both stale phrases; `grep -rn "onSkip\|skip" apps/one/src/app/audio/services/Transport/types.ts apps/one/src/app/audio/services/Transport/createTransportService.ts` — expect no skip-listener surface.
- `grep -n "Metro One\|Failed to start metronome" apps/one/src/app/screens/VisualizationScreen.tsx` — expect the `Display` `Metro One` heading and the alert.
- `grep -rn "DebugStyles\|solid-dev-tools" apps/one/src apps/one/package.json apps/one/vite.config.ts` — expect no matches.
- Confirm in `$APP/package.json`: scripts `preview` and `start` (`npm run build && npm run preview`) exist; in `$APP/vite.config.ts`: coverage include/exclude lists; in `$METRO/lefthook.yml`: pre-commit runs `clean` → `peer:check` → `ci`.

### Step `{2 / 8}` — Correct `design/overview.md`

Edit `$APP/knowledge/design/overview.md` only, as follows:

1. **Purpose** — replace `Describe the implemented Phase 1 application structure and the playback service scheduling lifecycle.` with `Describe the completed MVP application structure and the playback service scheduling lifecycle.`
2. **Provider paragraph** (Application Entry section, paragraph starting "The router must remain outside `AppServicesProvider`") — append the sentence: "`UIRootProvider` renders `ThemeStandard` and the system/settings contexts only — no `@no-comply/solid-dev-tools` `DebugStyles` ships in the UI root." Evidence: `$APP/src/providers/UIRoot/UIRootProvider.tsx`, `$APP/src/styles/layers.css`, `$APP/vite.config.ts` `optimizeDeps.exclude`, `$APP/package.json`.
3. **Routes and Screens** — in the controls summary paragraph for `VisualizationScreen`, add: "Visualization also renders the `Display` `Metro One` heading and shows a `Failed to start metronome.` alert when `metronomeService.start()` rejects." Evidence: `$APP/src/app/screens/VisualizationScreen.tsx`.
4. **Verification** — add to the command block, in the existing `--workspace @stickfoo/metro-one` style: `npm run preview --workspace @stickfoo/metro-one` and `npm run start --workspace @stickfoo/metro-one`, and note after the block that `start` composes `build` then `preview` (`$APP/package.json`) and that the `$METRO` lefthook pre-commit sequence is `clean` → `peer:check` → `ci` (`$METRO/lefthook.yml`). Keep the existing `test`, `test:ci`, `build`, `dev`, and root `ci` commands.
5. **Coverage sentence** — replace `Coverage includes application and provider source, excludes tests and test helpers, and declares no numeric threshold.` with: "Coverage includes `src/app.tsx`, `src/app/**/*.ts`, `src/app/**/*.tsx`, `src/providers/**/*.ts`, and `src/providers/**/*.tsx`; it excludes test files, `src/test/**`, and `src/**/types.ts`, and `src/index.tsx` sits outside `include`. No numeric threshold is declared." Evidence: `$APP/vite.config.ts` coverage lists.

### Step `{3 / 8}` — Correct `design/components.md`

Edit `$APP/knowledge/design/components.md` only, as follows:

1. **Purpose** — replace `Identify ownership and boundaries of the implemented Phase 1 application components and playback services.` with `Identify ownership and boundaries of the completed MVP application components and playback services.`
2. **Test Helpers** — replace the phrase ``the immediate-executing Draw double `drawMock`/`getDrawMock` `` with ``the immediate-executing Draw double `drawMock` ``. No `getDrawMock` helper exists in `$APP/src`.
3. Make no other changes. The Transport inventory already matches `$APP/src/app/audio/services/Transport/types.ts` (no `goTo`, `isLooping`, `onSkip`, or `shouldTrigger`), the Timeline section already matches the post-roll single end measure, and `--__beats` already matches `$APP/src/app/flash/BeatSpaces.tsx` / `BeatSpaces.module.scss` — verify by grep, do not rewrite.

### Step `{4 / 8}` — Correct `design/musical-service-layer.md`

Edit `$APP/knowledge/design/musical-service-layer.md` only, as follows:

1. **Services table, `Sampler` row** — delete `Slot sampler compatibility plus ` so the cell reads only: "The `createSampler({ map })` factory returning per-consumer `{ isReady, sampler }` instances." Evidence: `$APP/src/app/audio/services/Sampler/types.ts`, `index.ts` (exports only `createSamplerService`/`samplerService`).
2. **Loop Model** — delete `, and notifies skip listeners` from the `loopStart` handler sequence, so the sentence ends "...increments `loopCount` (which reapplies the window)." Evidence: `createTransportService.ts` `handleLoopStart` has no skip listeners; the Transport type exports no `onSkip`.

### Step `{5 / 8}` — Correct `design/testing-and-mocking.md`

Edit `$APP/knowledge/design/testing-and-mocking.md` only, in the Verification bullet of **Test Shape**:

1. Replace `The suite currently runs **191 runtime tests across 17 files**.` with `The suite spans 17 test files.` — no exact test count is recorded (the count rots on the next test change; the 17-file shape stays).
2. Replace `and the lefthook pre-commit hook runs that same root command.` with `and the lefthook pre-commit hook runs \`npm run clean\`, then \`npm run peer:check\`, then root \`npm run ci\` (\`$METRO/lefthook.yml\`).`
3. Keep the root-`ci` description (root Prettier plus `turbo run ci` over the sole `@stickfoo/metro-one` workspace, verified against `$METRO/package.json`) and keep the **Coverage facts** section unchanged — it already matches `$APP/vite.config.ts`, including the `src/**/types.ts` exclusion, no thresholds, and `deferDetachedDialogShow.ts` staying included.

### Step `{6 / 8}` — Verify-only: `design/ux-mvp.md` and `design/workarounds-and-technical-debt.md`

Make **no edits** to these files unless re-verification contradicts the audit — in that case REPORT A BLOCKER instead of broadening scope.

Re-grep and confirm each pinned claim still matches current code:

- `$APP/knowledge/design/ux-mvp.md`: tempo 30–260 / default 100 / clamp-and-round; numerator 1–12; beat unit 2/4/8/16 spacing; live tempo vs stopped-immediate/next-loop signature timing; disabled Start/Stop with the failure alert; beat-1 `click.wav` replacement with accent velocities and no readiness gate; Flash colours with `var(--__beats, 4)`.
- `$APP/knowledge/design/workarounds-and-technical-debt.md`: W1–W7 contract pins; W8 citing `@no-comply/standard-ui@0.0.13` (the installed version in `$APP/package.json`, matching the TODO in `$APP/src/app/settings/deferDetachedDialogShow.ts`); W9 import-time sampler creation; D1–D6, including D6 peer-mandated root dependencies.

Record the re-grep commands and results in your report.

### Step `{7 / 8}` — Format, link/path resolution, and verification greps

From `$METRO`, format only the four corrected files, then verify:

```bash
npx prettier --write apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md apps/one/knowledge/design/musical-service-layer.md apps/one/knowledge/design/testing-and-mocking.md
```

- Resolve every relative markdown link in `$APP/knowledge/**` against the file containing it, and confirm every backticked source path cited in the six design documents exists on disk or is a glob pattern; list any failure in your report (expect none).
- `grep -rn "Phase 1\|getDrawMock\|skip listeners\|Slot sampler" apps/one/knowledge/design/` — expect no matches in the six design documents.
- Confirm no exact `--beats` (non-`__`) property is introduced by your edits: `grep -rn -- "--beats" apps/one/knowledge/design/` must only ever match `--__beats`.
- Run `npm run ci` in `$APP` and `npm run ci` at `$METRO`, plus `npm run peer:check` at `$METRO`; all must pass unaffected (docs only). Confirm `git -C $METRO status --porcelain` lists only the four corrected design documents.

### Step `{8 / 8}` — Commit `correct-design-knowledge`

---

#### Commit: `correct-design-knowledge`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Correct design knowledge for the completed MVP.

- Retire Phase 1 framing; fix `getDrawMock` and skip-listener claims.
- Record normalized scripts, coverage excludes, and lefthook sequence.
```

Commit from `$METRO`, staging only the four corrected design documents. Let the lefthook pre-commit hook run in full — never use `--no-verify`. Do not push. Do not commit the report file or any `$PROJECT` file in this commit.

## Final Verification

- Verify the commit `correct-design-knowledge` has been created in `$METRO` with the exact blueprint message and has NOT been pushed (`NOPUSH`): `git -C $METRO log -1 --format=%s` shows the subject and `git -C $METRO status -sb` shows the branch ahead of its remote.
- Verify only `overview.md`, `components.md`, `musical-service-layer.md`, and `testing-and-mocking.md` changed in `$METRO` (`git -C $METRO show --stat HEAD`); `ux-mvp.md` and `workarounds-and-technical-debt.md` are unchanged.
- Verify Prettier check is clean on every touched doc, every relative link in `$APP/knowledge/**` and every cited backticked source path resolves, and the Step 7 greps return no `Phase 1` purpose framing, no `getDrawMock`, no `skip listeners`, and no `Slot sampler` claim.
- Verify `npm run ci` in `$APP` and at `$METRO` pass, and `npm run peer:check` at `$METRO` passes, unaffected by this docs-only change.
- Execute the **Verifying Completion** operating instruction as defined above.
- Report according to the "How to Report Back to the Delegator" instructions.
