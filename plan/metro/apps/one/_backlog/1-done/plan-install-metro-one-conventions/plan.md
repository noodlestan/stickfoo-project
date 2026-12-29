# Plan: Install Metro One Conventions

**ID:** `install-metro-one-conventions`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the TypeScript and unit-testing conventions executable.

**Description:** Install and configure the Noodlestan TypeScript and unit-testing convention packages before feature work begins, then make their checks executable from the repository root.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                 |
| ------------ | ----------------------------------------------------------- | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                              | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application package.          |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.               |

## Summary

Install the TypeScript and unit-testing convention packages and connect their checks to Metro One.

## Scope

### (Scope) Repository: Stickfoo Metro

**Record:** `$METRO/_records/repository.art`

**Role:** — Repository tooling and conventions.

**Changes:**

- Install and configure TypeScript and unit-testing conventions.

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — Expose the convention checks for the application package without recreating its scaffold-owned browser shell.

**Changes:**

- Add package-level lint, type-check, unit-test, test-alias, and CI scripts.
- Retain the scaffold-owned application, Vite, TypeScript, and smoke-test files.

## Execution Context

Execute from `$METRO/`; package-level changes are under `$APP/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Dependency Set: Root TS — `$WORKSPACE/checkouts/registry/_records/dependency-sets/root-ts.art`

## Items:

| Iteration / Instructions                                                                                                         | Status |
| -------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Iteration: Install conventions `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/instructions/install-conventions.md` | `DONE` |

### Iteration: Install conventions

**Id:** `install-conventions`

**Status:** `DONE`

**Purpose:** Add the required convention packages and checks before application features are implemented.

**Description:** Install the pinned convention packages, expose their guidance, and connect repository verification commands to the conventions.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/instructions/install-conventions.md`

**Changes:**

- Reconcile the exact `0.2.0` root convention set, including `@noodlestan/conventions-typescript-testing` in place of the retired unit-tests package, and `@noodlestan/conventions-application@0.2.0` in the application manifest only.
- Add the repository guide entry points and a deduplicated application guide that reads `../../_guide.md` for repository-wide conventions.
- Configure Metro One lint, type-check, unit-test, build, and CI scripts so the root `npm run ci` reaches them through Turbo.
- Add only the minimum convention-compliant unit-test entry needed to prove the configured command runs; do not add product or render assertions.
- Verify installation and the root verification command.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md`.

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy       | Hash      | Status      |
| ------------------------------- | ---------------------------------- | ------------ | --------- | ----------- |
| `install-metro-one-conventions` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | `568172e` | `COMMITTED` |

##### Commit: `install-metro-one-conventions`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

configs(metro-one): Install Noodlestan conventions.

- Configure package checks and root CI delegation.
- Preserve the exact pinned 0.2.0 convention set.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

## Coordination

### Not In Scope

- **Application shell** — owned by `scaffold-metro-one`; do not recreate or replace its HTML, SolidJS entry, Vite configuration, TypeScript configuration, or basic test entry.
- **Product behaviour** — screens, providers, render assertions, No Comply UI, audio, and metronome behaviour belong to later feature plans.

### Evidence

- **Pinned dependencies** — the root manifest and lockfile contain the complete `0.2.0` convention set, and the application manifest declares `@noodlestan/conventions-application@0.2.0`.
- **Executable checks** — Metro One package checks pass individually and through `npm run ci` from `$METRO`.

### Findings

- **Root tooling** — the repository already owns the convention packages and shared verification gate; Metro One must consume them from the workspace root.
- **Renamed conformance package** — TypeScript Testing replaces the retired unit-tests package at `0.2.0`; Project Repository replaces Project Repo.
- **Hoisted guides** — application guide links use `../../node_modules/...` and inherit repository-wide conventions instead of duplicating them.

### Decisions

- **Root dependencies** — keep the exact Root TS dependency set at the repository root and do not duplicate convention packages in `$APP/package.json`.
- **Scaffold boundary** — configure checks around the existing scaffold and add no product or render assertions.

### Knowledge to Update

- None.

### Follow Ups

- [NICE_TO_HAVE] Align `$APP/.prettierignore` with root ignore patterns before coverage output or generated Vite types appear.
- [NICE_TO_HAVE] Complete the `$APP/_guide.md` package sections — Recommended Reading, Resource Layout, Workflow, Setup, and Verification — in a later scaffold/guide iteration.
- [NICE_TO_HAVE] Validate the exact commit message and body before the first push.
- **Commits conventions** — install `@noodlestan/conventions-commits` separately once `0.2.0` is published; it is not part of this iteration.
- **Feature work** — implement product and render behaviour in the dependent Metro One plans.

### Feedback

- Convention instructions must be validated against published package names, versions, installed entry paths, and hoisted guide locations before delegation.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
