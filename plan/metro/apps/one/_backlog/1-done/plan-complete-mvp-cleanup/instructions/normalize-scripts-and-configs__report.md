# Sub-Agent REPORT (#producer)

**Plan:** `complete-mvp-cleanup`

**Iteration Id:** `normalize-scripts-and-configs`

**Outcome:** `COMPLETED`

## Evidence

### Changes

The app `start` script now composes the named `build` and `preview` scripts instead of duplicating the `build` body inline, the app declares Node `^24.0.0` like the root, the root `.prettierignore` lists the real `coverage/` output instead of two nonexistent paths, and the root README describes the normalized entries correctly. No script was added, renamed, or removed.

#### Files changed

| File                       | Change                                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `$APP/package.json`        | `start` changed to `npm run build && npm run preview`; `engines.node` changed to `^24.0.0`                              |
| `$METRO/.prettierignore`   | Replaced `.coverage/` and `env.d.ts` with `coverage/`; kept `dist/`                                                     |
| `$METRO/README.md`         | Corrected Scripts list: `turbo lint` description, added root `lint`, added app `dev`/`build`/`preview`/`start` commands |
| `$METRO/package-lock.json` | Engines-only diff for the `@stickfoo/metro-one` workspace entry (`>=22` → `^24.0.0`) recorded by `npm install`          |

`package-lock.json` changed: yes. Reason: `npm install` at `$METRO` recorded only the `engines.node` change for the `@stickfoo/metro-one` workspace entry (1 insertion, 1 deletion); no dependency was added or removed, so the regenerated lockfile was kept for the commit per Step 5.1.

### Verification

Baseline (before edits) and post-change verification, exact commands and outcomes:

| Command (working directory)                                       | Outcome                                                                                                                                                     |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `npm ci` (`$METRO`, baseline setup)                               | PASS — `added 678 packages, and audited 680 packages`                                                                                                       |
| `npm run ci` (`$APP`, baseline)                                   | PASS — Prettier, ESLint, `tsc --noEmit`, Vite build, `191 passed` tests in 17 files                                                                         |
| `npm install` (`$METRO`, Step 5.1)                                | PASS — lockfile diff is engines-only (see table above)                                                                                                      |
| `npx prettier --write apps/one/package.json README.md` (`$METRO`) | PASS — both files unchanged by Prettier                                                                                                                     |
| `npm run ci` (`$APP`)                                             | PASS — exit 0; Prettier, ESLint, `tsc --noEmit`, Vite build, `191 passed` tests in 17 files with coverage                                                   |
| `npm run ci` (`$METRO`)                                           | PASS — exit 0; root Prettier check, then turbo `ci` over the workspaces (1 successful task)                                                                 |
| `npm run peer:check` (`$METRO`)                                   | PASS — exit 0; `passed with no findings`                                                                                                                    |
| `npm run lint` (`$METRO`)                                         | PASS — exit 0; root Prettier check with the normalized ignore file                                                                                          |
| `npm run build` (`$APP`)                                          | PASS — exit 0; Vite build (first half of the composed `start` script)                                                                                       |
| `grep -n '"start"\|"node"' apps/one/package.json` (`$METRO`)      | PASS — `"node": "^24.0.0"`, `"start": "npm run build && npm run preview"`                                                                                   |
| `cat .prettierignore` (`$METRO`)                                  | PASS — exactly `coverage/` then `dist/`                                                                                                                     |
| App script names check (`$METRO`)                                 | PASS — `dev`, `preview`, `start`, `lint`, `lint:fix`, `build`, `build:clean`, `test`, `test:ci`, `test:watch`, `ci` unchanged; no `test:unit` script exists |
| `git status` / `git diff --name-only` (`$METRO`, pre-commit)      | PASS — only `apps/one/package.json`, `.prettierignore`, `README.md`, `package-lock.json` changed                                                            |
| Pre-commit hook (`lefthook`: clean, peer:check, ci)               | PASS — all three hooks passed during `git commit`                                                                                                           |

Prior iteration confirmed present in `$METRO` before starting: `remove-unused-dependencies` commits `31f8e44` (`configs(metro-one): Remove unused dependencies from app and root manifests.`) and `9ead53c` (`refactor(metro-one): Stop shipping dev-tools DebugStyles in the UI root.`). Branch `$METRO` was `main`, clean before edits.

`npm run start` and `npm run dev` were not run (long-running servers); the composed `start` was verified by its `build` half only, per instructions.

### Commit

- Hash: `b2a3f273a7e9f6f6118c4a5d1c016e52019bf2dd`
- Message:

```text
configs(metro-one): Normalize app `start` script, engines, and Prettier ignores.

- Compose `start` from `build` and `preview`; align engines with the root.
- Replace dead `.prettierignore` entries with `coverage/`; keep `dist/`.
- Correct root README script descriptions for the normalized entries.
```

- Policy: `NOPUSH` — commit created locally on `main` in `$METRO`; nothing was pushed (`main...origin/main [ahead 3]`, the two prior `NOPUSH` commits plus this one).

## Blockers (if any)

NONE
