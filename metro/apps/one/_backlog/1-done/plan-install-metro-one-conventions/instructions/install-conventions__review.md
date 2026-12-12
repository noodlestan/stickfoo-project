# Critical Review: `install-conventions`

**Plan:** `install-metro-one-conventions`

**Iteration:** `install-conventions`

**Attempt:** 1

**Worker commit:** `568172ecec570eff9df44dc980ca8bea0992f2bf` (`$METRO`, `main`)

## Verdict Suggestion

**INTEGRATE**

## Grade Counts

| MUST | SHOULD | NICE_TO_HAVE | EXTREME_NITPICK |
| ---- | ------ | ------------ | --------------- |
| 0    | 0      | 3            | 1               |

## Findings

| id  | grade           | rule or requirement                                                                                                  | evidence                                                                                                                                                                                                                                                                                | required change                                                                                                 |
| --- | --------------- | -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| F1  | NICE_TO_HAVE    | App `lint` must remain green as the package grows (`.prettierignore` parity, not a stated iteration rule).           | `apps/one/.prettierignore` contains only `dist/`; root `.prettierignore` also ignores `.coverage/` and `env.d.ts`. Prettier does not cascade parent ignore files, so app-local `prettier . -c` would fail once coverage output or a Vite `env.d.ts` appears.                            | Align the app ignore patterns with the root file, or point the app check at the root ignore path. Not blocking. |
| F2  | NICE_TO_HAVE    | Package / Guide conventions expect Recommended Reading, Resource Layout, Workflow, Setup, and Verification sections. | `apps/one/_guide.md` is 9 lines and contains only `## Conventions`. The guide was created exactly as Step 2 prescribed; the missing sections are inherited scaffold debt (no `_records/package.art`, README, or knowledge core in `$APP`).                                              | Complete the package guide in a later scaffold/guide iteration; do not expand this iteration. Not blocking.     |
| F3  | NICE_TO_HAVE    | Commit hygiene: keep the first pushed commit authoritative and avoid rewriting published history.                    | `git reflog` shows `600855d` (pushed form) amended into `568172e` because the first body had a stray blank line between bullets; `git diff 600855d 568172e` is empty and both share tree `b8d45a7`. Report discloses the lease-guarded correction, and `origin/main` matches `568172e`. | Validate the exact commit message before the first push. No tree change was introduced, so not blocking.        |
| F4  | EXTREME_NITPICK | Manifest key order is governed; dependency-value ordering is not.                                                    | Root `devDependencies` list places `conventions-jsx` after `conventions-repository` instead of alphabetically. No stated rule requires value sorting.                                                                                                                                   | None. Discard.                                                                                                  |

## Confirmations

### Deliverables

- **Exact root convention set** — `package.json` declares all ten packages at exact `0.2.0`: project-repository, repository, npm-manifest, package, knowledge, typescript, typescript-testing, solidjs, jsx, scss.
- **Application convention** — `apps/one/package.json` declares only `@noodlestan/conventions-application: 0.2.0`; no root convention packages duplicated there.
- **`conventions-commits` absent** — no reference in either manifest, guide, or lockfile; plan Follow Ups correctly defer it.
- **Root guide** — `_guide.md` lists each of the ten installed entry points exactly once; the retired `conventions-unit-tests` link is gone.
- **App guide** — `apps/one/_guide.md` contains `This package follows strict conventions.`, `::READ \`../../_guide.md\``, and only the `../../node_modules/.../conventions-application/art/index.md`delta; no root list duplication. Both relative targets resolve from`$APP`.
- **Package checks** — `lint` (`prettier . -c`), `type-check` (`tsc --noEmit`), `test:unit` (`vitest`), `test` alias, and ordered `ci` are present; `dev`/`build` preserved.
- **Minimum test** — the scaffold file `apps/one/src/app.test.tsx` was retained unchanged; description starts with `WHEN`, it asserts only a module-shape fact, and adds no render-library or product assertion.

### Anti-scope

- No changes to `index.html`, `src/app.tsx`, `src/index.tsx`, `vite.config.ts`, `tsconfig.json`, or the test file.
- No screens, providers, render assertions, No Comply UI, audio, or metronome behaviour.
- No generated output or dependency directories committed; `git status` is clean and `.prettierignore` only excludes `dist/`.
- The only file beyond the instruction's explicit list is `apps/one/.prettierignore`, disclosed in the report and required to keep the mandated app `lint` green. It masks no source and excludes only generated build output.

### Conventions

- Exact pins (no caret ranges) for all `dependencies`/`devDependencies`; both manifests remain private where required.
- No new or edited TypeScript, JSX, SolidJS, or SCSS, so the strict-code, types, constants, barrel, and `@layer` rules are not engaged.
- Unit-test naming (`WHEN ...`) satisfies TypeScript Testing style; no local mocks or fixtures introduced.
- Guide changes reference installed indexes and defer detail rather than copying rules; app guide deduplicates through the root guide.
- F2 records the remaining package-guide gap; it predates and is not caused by this iteration.

### Verification

Independently rerun from `$METRO`:

- `npm ci --dry-run` — up to date; manifest and lockfile agree.
- `npm ls ... --depth=0` — all ten root packages and `@noodlestan/conventions-application` resolve at `0.2.0`.
- `npm run lint` — passed.
- `npm run lint --workspace @stickfoo/metro-one` — passed.
- `npm run type-check --workspace @stickfoo/metro-one` — passed.
- `npm run test:unit --workspace @stickfoo/metro-one -- --run` — passed, 1 test.
- `npm run ci` — passed; Turbo delivered `@stickfoo/metro-one:ci` including `vite build`.
- Lockfile diff touches only convention packages; no unrelated dependency upgrade.
- Worker report claims match observed state, including the amend disclosure and clean tree.

### Commit Policy

- Plan and instruction specify `AUTONOMOUS`; one commit exists after the scaffold (`94d574c..HEAD` = 1).
- Message is byte-exact:
  `configs(metro-one): Install Noodlestan conventions.` plus the two prescribed bullets.
- Changed files are exactly the six reported (four tracked edits, two new config/guide files); no planning files.
- Push is explicitly authorized by the instruction; `HEAD` equals `origin/main` at `568172e`.
- No blocker conditions from the instruction were triggered.
