# Sub-Agent REPORT (#producer)

**Plan:** `update-mvp-knowledge`

**Iteration Id:** `correct-design-knowledge`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Correct every design-document claim that drifted after the port and cleanup, without rewriting descriptions verified as accurate. Docs only, in `$APP/knowledge/design/`.

#### Files changed

| File                                                      | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$APP/knowledge/design/overview.md`                       | Purpose: `Phase 1` → completed MVP. Provider paragraph: `UIRootProvider` renders `ThemeStandard` and system/settings contexts only — no `@no-comply/solid-dev-tools` `DebugStyles` ships. Routes and Screens: added `Display` `Metro One` heading and `Failed to start metronome.` alert. Verification: added `preview`/`start` workspace commands, `start` composes `build` then `preview` (`$APP/package.json`), lefthook `clean` → `peer:check` → `ci` (`$METRO/lefthook.yml`). Coverage: exact `vite.config.ts` include/exclude lists, `src/index.tsx` outside `include`, no numeric threshold. |
| `$APP/knowledge/design/components.md`                     | Purpose: `Phase 1` → completed MVP. Test Helpers: `drawMock`/`getDrawMock` → `drawMock` only. No other change (Transport inventory, Timeline post-roll, `--__beats` verified by grep).                                                                                                                                                                                                                                                                                                                                                                                                              |
| `$APP/knowledge/design/musical-service-layer.md`          | Services table `Sampler` row: deleted `Slot sampler compatibility plus`, leaving the `createSampler({ map })` factory only. Loop Model: deleted `, and notifies skip listeners` from the `loopStart` sequence. Prettier reflowed the table.                                                                                                                                                                                                                                                                                                                                                         |
| `$APP/knowledge/design/testing-and-mocking.md`            | Test Shape verification bullet: `191 runtime tests across 17 files` → `The suite spans 17 test files.` Lefthook: now `npm run clean`, then `npm run peer:check`, then root `npm run ci` (`$METRO/lefthook.yml`). Root-`ci` description and Coverage facts unchanged.                                                                                                                                                                                                                                                                                                                                |
| `$APP/knowledge/design/ux-mvp.md`                         | Verify-only — no edit (Step 6 re-grep matched the audit). Unchanged in the commit.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `$APP/knowledge/design/workarounds-and-technical-debt.md` | Verify-only — no edit (Step 6 re-grep matched the audit). Unchanged in the commit.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |

### Verification

Setup: dependencies already present in `$METRO` (`node_modules` present), so no `npm ci` was run. Working tree clean on `main...origin/main` before edits.

Step 1 — re-verification of the audit evidence (run from `$METRO`, before editing; all matched expectations, no blocker):

```bash
grep -rn "Phase 1" apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md
# apps/one/knowledge/design/overview.md:3:**Purpose:** Describe the implemented Phase 1 application structure ...
# apps/one/knowledge/design/components.md:3:**Purpose:** Identify ownership and boundaries of the implemented Phase 1 application components ...
# exit 0 — one purpose hit in each file, as expected

grep -rn "getDrawMock" apps/one/src
# (no matches) exit 1 — as expected
grep -n "drawMock" apps/one/src/test/helpers/transport/transportMock.ts
# 19:export const drawMock = { — as expected

grep -rn "skip listeners\|Slot sampler" apps/one/knowledge/design/musical-service-layer.md
# line 34: Slot sampler compatibility plus the `createSampler({ map })` factory ...
# line 62: ... increments `loopCount` (which reapplies the window), and notifies skip listeners. ...
# exit 0 — both stale phrases present, as expected
grep -rn "onSkip\|skip" apps/one/src/app/audio/services/Transport/types.ts apps/one/src/app/audio/services/Transport/createTransportService.ts
# (no matches) exit 1 — no skip-listener surface, as expected

grep -n "Metro One\|Failed to start metronome" apps/one/src/app/screens/VisualizationScreen.tsx
# 56:<Display level={1}>Metro One</Display>
# 62:<p role="alert">Failed to start metronome.</p> — as expected

grep -rn "DebugStyles\|solid-dev-tools" apps/one/src apps/one/package.json apps/one/vite.config.ts
# (no matches) exit 1 — as expected
grep -n '"preview"\|"start"' apps/one/package.json
# 36:"preview": "vite preview"
# 37:"start": "npm run build && npm run preview" — as expected
# $APP/vite.config.ts coverage include: src/app.tsx, src/app/**/*.ts, src/app/**/*.tsx,
#   src/providers/**/*.ts, src/providers/**/*.tsx; exclude: src/**/*.test.ts,
#   src/**/*.test.tsx, src/test/**, src/**/types.ts — as expected
cat lefthook.yml
# pre-commit: '0-clean' npm run clean → '1-peer' npm run peer:check → '2-ci' npm run ci — as expected
```

Step 6 — verify-only re-grep (`design/ux-mvp.md` and `design/workarounds-and-technical-debt.md`; all matched the audit, no edits, no blocker):

```bash
# ux-mvp — tempo 30–260 / default 100 / clamp-and-round
grep -rn "MIN_BPM\|MAX_BPM\|DEFAULT_BPM" apps/one/src/app/audio/services/Tempo/constants.ts
# DEFAULT_BPM = 100; MIN_BPM = 30; MAX_BPM = 260
grep -n "clampedBpm\|roundedBpm" apps/one/src/app/audio/services/Tempo/createTempoService.ts
# clamp to [MIN_BPM, MAX_BPM], Math.round(100 * clampedBpm) / 100
grep -n "min={MIN_BPM}\|max={MAX_BPM}\|min={1}\|max={12}" apps/one/src/app/settings/SettingsForm.tsx
# tempo min/max wired; numerator min 1 / max 12
grep -n "SUPPORTED_SIG_NUMS\|SUPPORTED_SIG_DIVS" apps/one/src/app/audio/services/Signature/constants.ts
# nums [1..12]; divs [2, 4, 8, 16]
grep -n "transport.bpm.value" apps/one/src/app/audio/services/Transport/createTransportService.ts
# 319: live tempo sync effect
grep -n "syncSoundingSignature" apps/one/src/app/settings/SettingsForm.tsx apps/one/src/app/audio/services/Transport/createTransportService.ts
# SettingsForm calls it (guarded stopped-edit sync; no-op while playing → next-loop while playing)
grep -n "disabled\|Failed to start" apps/one/src/app/screens/VisualizationScreen.tsx
# Start disabled while playing, Stop disabled while stopped, role="alert" Failed to start metronome.
cat apps/one/src/app/audio/services/Metronome/private/getMetronomeNotes.ts
# beat 0 frame 0 → { note: 'C1', velocity: 1 }; otherwise C2 velocity 1 (accent) / 0.5
grep -n "click.wav\|wood.mp3\|isReady" apps/one/src/app/audio/services/Metronome/createMetronomeService.ts
# C1: /audio/metronome/click.wav; C2: /audio/metronome/wood.mp3; isReady re-exported, never gated in tick/start
grep -rn -- "--__beats" apps/one/src/app/flash/BeatSpaces.tsx apps/one/src/app/flash/BeatSpaces.module.scss
# BeatSpaces.tsx:26 '--__beats': props.beatsPerMeasure; BeatSpaces.module.scss:18 var(--__beats, 4)
# components verify-only (Step 3.3): grep for goTo|isLooping|onSkip|shouldTrigger in Transport
#   types.ts + createTransportService.ts → no matches; Timeline post-roll via
#   makePostRollMeasures in createTimelineService.ts; --__beats as above

# workarounds-and-technical-debt — W1–W9, D1–D6
grep -n "timeSignature = 1" apps/one/src/app/audio/services/Transport/createTransportService.ts
# 36: first statement of the factory (W1)
grep -n "getTicksAtTime" apps/one/src/app/audio/services/Transport/createTransportService.ts
# callback-time derivation in processTimeline + handleLoopStart (W2/W3)
grep -n "loopStart =\|loopEnd =\|transport.loop = " apps/one/src/app/audio/services/Transport/createTransportService.ts
# loopStart/loopEnd set before loop = true (W4)
grep -n "getDraw().schedule" apps/one/src/app/audio/services/Transport/createTransportService.ts
# UI time deferred through Draw (W5)
grep -rn "createRoot" apps/one/src/app/audio/services/*/index.ts
# Song, Signature, Timeline, Transport, Metronome singletons wrapped (W6)
grep -n "standard-ui" apps/one/package.json
# "@no-comply/standard-ui": "0.0.13"
cat apps/one/src/app/settings/deferDetachedDialogShow.ts
# TODO: Temporary workaround for @no-comply/standard-ui@0.0.13; remove after an upstream fix. (W8)
grep -n "deferDetachedDialogShow" apps/one/src/app/settings/SettingsDialog.tsx
# installed by SettingsDialog (W8)
grep -n "createSampler" apps/one/src/app/audio/services/Metronome/createMetronomeService.ts
# sampler created in the factory composed at import via Metronome/index.ts (W9)
grep -n "setLoopOn" apps/one/src/app/audio/services/Transport/index.ts
# 28: transportService.setLoopOn(songService.loop().on) at import (D1)
cat apps/one/src/app/audio/time/getLoopWindow.ts
# getLoopWindow(timeline: TimelineTrack) only — ignores stored loop subrange (D5)
grep -n "tsconfig\|conventions-unit-tests" package.json
# "@noodlestan/conventions-unit-tests": "0.1.0", "@noodlestan/tsconfig": "0.2.1" in root manifest (D6);
# zero references in $APP (apps/one/tsconfig.json extends nothing); peer:check passes (below)
```

Step 7 — format, link/path resolution, greps, CI (from `$METRO`):

```bash
npx prettier --write apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md apps/one/knowledge/design/musical-service-layer.md apps/one/knowledge/design/testing-and-mocking.md
# overview/components/testing unchanged; musical-service-layer reflowed (table). exit 0
npx prettier --check apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md apps/one/knowledge/design/musical-service-layer.md apps/one/knowledge/design/testing-and-mocking.md apps/one/knowledge/design/ux-mvp.md apps/one/knowledge/design/workarounds-and-technical-debt.md
# All matched files use Prettier code style! exit 0

# Link/path script over $APP/knowledge/** (relative links resolved against containing file;
# backticked path-like tokens in the six design docs resolved under $METRO/$APP, globs matched,
# scoped package names and route literals excluded as non-paths):
# RELATIVE_LINKS checked=53 failures=0
# BACKTICK_PATHS checked=101 failures=0
# Note: `$STUDIO_SANDBOX` resolves to the Studio Sandbox PoC in the workspace
# (checkouts/studio/apps/sandbox/src/audio exists); service-relative fragments such as
# `services/Timeline/` and `Transport/index.ts` resolve under $APP/src/app/audio/services/.

grep -rn "Phase 1\|getDrawMock\|skip listeners\|Slot sampler" apps/one/knowledge/design/
# (no matches) exit 1 — no stale claims remain in the six design documents
grep -rn -- "--beats" apps/one/knowledge/design/
# (no matches) exit 1 — no exact --beats (non-`__`) property; the --__beats uses remain:
grep -rn -- "--__beats" apps/one/knowledge/design/
# components.md:47 and ux-mvp.md:38 (2 matches)

git status --porcelain   # before commit: only the four corrected design documents
# M apps/one/knowledge/design/components.md
# M apps/one/knowledge/design/musical-service-layer.md
# M apps/one/knowledge/design/overview.md
# M apps/one/knowledge/design/testing-and-mocking.md

npm run ci        # in $APP — PASS (exit 0): lint + build + test:ci; Test Files 17 passed (17), Tests 191 passed (191)
npm run peer:check  # at $METRO — PASS (exit 0): passed with no findings
npm run ci        # at $METRO — PASS (exit 0): root Prettier + turbo run ci, 1 successful task
```

### Commit

- Hash: `3dda67696e6bda6c50dcfa01ad9c1bf64801de06` (short `3dda676`)
- Message:

```text
docs(metro-one): Correct design knowledge for the completed MVP.

- Retire Phase 1 framing; fix `getDrawMock` and skip-listener claims.
- Record normalized scripts, coverage excludes, and lefthook sequence.
```

- Policy `NOPUSH` honoured: commit created from `$METRO`, staging only the four corrected design documents; NOT pushed. `git status -sb` shows `## main...origin/main [ahead 1]`; `git show --stat HEAD` lists only `overview.md`, `components.md`, `musical-service-layer.md`, `testing-and-mocking.md` (verify-only `ux-mvp.md` and `workarounds-and-technical-debt.md` unchanged). This report file is not part of the `$METRO` commit.
- Lefthook pre-commit ran in full during the commit (never `--no-verify`): `0-clean` ✔, `1-peer` ✔, `2-ci` ✔.

## Blockers (if any)

NONE
