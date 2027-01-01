# Sub-Agent REPORT (#producer)

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `sweep-documentation-links-and-assumptions`

**Outcome:** `COMPLETED`

## Evidence

### Changes

Documentation and one comment change only; behaviour unchanged. Sanctioned workarounds (W8's `deferDetachedDialogShow`, W9, W1–W7, D1–D5) stay; only the W8 version wording was refreshed.

#### Files changed

| File                                                      | Change                                                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `$METRO/_guide.md`                                        | Removed the missing `conventions-npm-manifest` conventions line; other eight listed paths unchanged and in order.                                                                                                                                                                                          |
| `$APP/README.md`                                          | Rewrote lines 1–11 as an app package README (`src/`, `knowledge/`, `public/audio/`, `dev`/`build`/`preview`/`start`/`ci` commands from `apps/one`, planning artefacts in the `artDependencies` repository); License section kept byte-for-byte.                                                            |
| `$APP/knowledge/design/overview.md`                       | Heading `Phase 1 Verification` → `Verification`; both `test:unit` commands replaced with `npm run test --workspace @stickfoo/metro-one` and `npm run test:ci --workspace @stickfoo/metro-one`; closing Phase 1 sentence replaced with `Verification is npm run ci in apps/one and at the repository root.` |
| `$APP/knowledge/design/workarounds-and-technical-debt.md` | W8: `@no-comply/standard-ui@0.0.11` → `@no-comply/standard-ui@0.0.13` (pending-upstream-fix wording kept). Added D6 sanctioned-mandated-dependencies note (see below).                                                                                                                                     |
| `$APP/src/app/settings/deferDetachedDialogShow.ts`        | Line-3 TODO comment only: `@no-comply/standard-ui@0.0.11` → `@no-comply/standard-ui@0.0.13`; no code line changed.                                                                                                                                                                                         |

`$APP/knowledge/design/testing-and-mocking.md` was not changed (see test-count verdict).

### Setup and baseline (Step 1)

- Confirmed iteration `normalize-scripts-and-configs` complete first: commit `b2a3f27` (`configs(metro-one): Normalize app start script, engines, and Prettier ignores.`) was `$METRO` HEAD on branch `main` before this iteration; working tree clean.
- Ran `npm ci` from `$METRO` — passed (678 packages added).
- Baseline `npm run ci` from `$APP` — passed, exit 0; Vitest summary: `Test Files 17 passed (17)`, `Tests 191 passed (191)`.
- Stale-reference inventory matched expectations exactly before any edit: `conventions-npm-manifest` only at `$METRO/_guide.md:38`; `test:unit` only at `overview.md:50-51`; `AudioProof` no matches; `standard-ui@0.0.11` only at `workarounds-and-technical-debt.md:39` and `deferDetachedDialogShow.ts:3` (`$APP/package.json` declares `@no-comply/standard-ui` `0.0.13`); `_roadmap/`/`_backlog/` only at `README.md:10-11`; exact `--beats` no matches, `--__beats` at the five expected locations (following Step 2 locations plus `components.md:47`) unchanged.
- After `npm ci`, verified with `test -e` that all eight remaining conventions paths resolve (`conventions-repository`, `conventions-package`, `conventions-knowledge` transitively via `conventions-package`, `conventions-typescript`, `conventions-typescript-testing`, `conventions-solidjs`, `conventions-jsx`, `conventions-scss`: all OK); `conventions-npm-manifest` confirmed missing.

### Mandated-dependency note (coordinator addition)

The sweep touches the workaround record `$APP/knowledge/design/workarounds-and-technical-debt.md` (Step 5), so per the coordinator's conditional the mandate is recorded there: added **D6. Sanctioned-mandated dependencies** stating that `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` stay in the root `package.json` despite having no references in this repository because the peer registry Dependency Set `Root TS` mandates them and `peer:check` fails if either is removed (finding from iteration `remove-unused-dependencies`, where both were kept as sanctioned-mandated deps). W1–W7, W9, and D1–D5 text is otherwise unchanged. No dependency record beyond this touched file was edited.

### Test-count claim verdict (Step 6)

- Claim at `testing-and-mocking.md:10`: `The suite currently runs **191 runtime tests across 17 files**.`
- `npm run ci` from `$APP` (baseline and final) reported: `Test Files 17 passed (17)`, `Tests 191 passed (191)`.
- Verdict: claim **matches** CI output (191 tests across 17 files). No edit made to `testing-and-mocking.md`; it was not formatted or staged.

### Test commands and outcomes

| Command (working directory)                                                                                                                                                                                           | Outcome                                                                                                                                     |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm ci` (`$METRO`)                                                                                                                                                                                                   | Passed.                                                                                                                                     |
| `npm run ci` (`$APP`, baseline)                                                                                                                                                                                       | Passed, exit 0 — `Test Files 17 passed (17)`, `Tests 191 passed (191)`.                                                                     |
| `npx prettier --write _guide.md apps/one/README.md apps/one/knowledge/design/overview.md apps/one/knowledge/design/workarounds-and-technical-debt.md apps/one/src/app/settings/deferDetachedDialogShow.ts` (`$METRO`) | Passed; all five files unchanged by formatter.                                                                                              |
| `npm run ci` (`$APP`, final)                                                                                                                                                                                          | Passed, exit 0 — Prettier check, ESLint, `tsc --noEmit`, Vite build, Vitest `17 passed (17)` files, `191 passed (191)` tests with coverage. |
| `npm run ci` (`$METRO`, final)                                                                                                                                                                                        | Passed, exit 0 — root Prettier check + turbo `ci` (1 successful task).                                                                      |
| `npm run peer:check` (`$METRO`, final)                                                                                                                                                                                | Passed, exit 0 — `passed with no findings`.                                                                                                 |
| Link check python3 script (from `$METRO`, exactly as instructed)                                                                                                                                                      | Passed — no output (see below).                                                                                                             |
| Pre-commit hook (`lefthook`: `0-clean` → `1-peer` → `2-ci`) during commit                                                                                                                                             | Passed.                                                                                                                                     |

### Link-check output

The instructed script over `apps/one/knowledge/**`, `_guide.md`, and `apps/one/_guide.md` printed nothing (exit 0): every relative markdown link resolves. Backticked `--__beats` source paths (`BeatSpaces.tsx`, `BeatSpaces.module.scss`, focused test, `ux-mvp.md`) verified present and unchanged.

Final greps (from `$METRO`, excluding `node_modules` and `package-lock.json`): `conventions-npm-manifest` — no hits; `test:unit` — no hits in knowledge, READMEs, or guides; `AudioProof` — no hits; exact `--beats` — no hits, while `--__beats` remains in the five locations from Step 1; `_roadmap/`/`_backlog/` in `$APP/README.md` — no hits; `standard-ui@0.0.11` — no hits; `standard-ui@0.0.13` — present in both W8 locations.

`git diff` before commit confirmed only the five listed files changed, and `deferDetachedDialogShow.ts` shows only the line-3 comment change.

### Commit

| Hash                                       | Message (exact)                                                                                        | Pushed        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------- |
| `a89fe9510a98ecc57276e68cadde8ad006e49f84` | `docs(metro-one): Fix stale guide paths, app README, and verification commands.` + blueprinted bullets | No (`NOPUSH`) |

Exactly one commit created on `$METRO` branch `main` with the exact blueprint message:

```text
docs(metro-one): Fix stale guide paths, app README, and verification commands.

- Remove missing `conventions-npm-manifest` path from the root guide.
- Rewrite app README; fix `test:unit` verification commands in overview.
- Refresh W8 version references; sanctioned workarounds stay.
```

Nothing was pushed: `$METRO` is `main...origin/main [ahead 4]` (the three prior plan iterations plus this commit), working tree clean.

## Blockers

NONE
