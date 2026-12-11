# Plan: Install Metro One Conventions

**ID:** `install-metro-one-conventions`

**Status:** `WORKING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the TypeScript and unit-testing conventions executable.

**Description:** Install and configure the Noodlestan TypeScript and unit-testing convention packages before feature work begins, then make their checks executable from the repository root.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                          | Purpose                                 |
| ------------ | ------------------------------------------------------ | --------------------------------------- |
| `$WORKSPACE` | Workspace root                                         | Workspace containing managed checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                  | Implementation repository.              |
| `$APP`       | `$METRO/apps/one`                                      | Metro One application package.          |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.               |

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

| Iteration / Instructions                                                                                                        | Status    |
| ------------------------------------------------------------------------------------------------------------------------------- | --------- |
| Iteration: Install conventions `$PROJECT/_backlog/3-now/plan-install-metro-one-conventions/instructions/install-conventions.md` | `WORKING` |

### Iteration: Install conventions

**Id:** `install-conventions`

**Status:** `WORKING`

**Purpose:** Add the required convention packages and checks before application features are implemented.

**Description:** Install the pinned convention packages, expose their guidance, and connect repository verification commands to the conventions.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/3-now/plan-install-metro-one-conventions/instructions/install-conventions.md`

**Changes:**

- Reconcile the exact Root TS dependency set, including `@noodlestan/conventions-typescript@0.1.0` and `@noodlestan/conventions-unit-tests@0.1.0`, plus the plan-pinned `@noodlestan/conventions-solidjs@0.0.1` and `@noodlestan/conventions-scss@0.0.1`, without duplicate package-local copies.
- Preserve or add the repository guide links to all four convention indexes.
- Configure Metro One lint, type-check, unit-test, build, and CI scripts so the root `npm run ci` reaches them through Turbo.
- Add only the minimum convention-compliant unit-test entry needed to prove the configured command runs; do not add product or render assertions.
- Verify installation and the root verification command.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/4-next/plan-scaffold-metro-one/plan.md`.

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy       | Hash  | Status     |
| ------------------------------- | ---------------------------------- | ------------ | ----- | ---------- |
| `install-metro-one-conventions` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `AUTHORED` |

##### Commit: `install-metro-one-conventions`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

configs(metro-one): Install TypeScript, unit-test, SolidJS, and SCSS conventions.

- Configure package checks and root CI delegation.
- Preserve the exact pinned convention dependency set.

## Work

### Next

After `scaffold-metro-one` is complete, delegate the `install-conventions` instructions.

### Blockers

- **Scaffold Metro One** — the application shell and test entry owned by `scaffold-metro-one` must exist before this plan can be delegated.

## Coordination

### Not In Scope

- **Application shell** — owned by `scaffold-metro-one`; do not recreate or replace its HTML, SolidJS entry, Vite configuration, TypeScript configuration, or basic test entry.
- **Product behaviour** — screens, providers, render assertions, No Comply UI, audio, and metronome behaviour belong to later feature plans.

### Evidence

- **Pinned dependencies** — the root manifest and lockfile contain the Root TS dependency set with TypeScript and unit-test conventions at `0.1.0` and SolidJS and SCSS conventions at `0.0.1`.
- **Executable checks** — Metro One package checks pass individually and through `npm run ci` from `$METRO`.

### Findings

- **Root tooling** — the repository already owns the convention packages and shared verification gate; Metro One must consume them from the workspace root.
- **Additional conventions** — SolidJS and SCSS convention versions are pinned by this plan because the Root TS dependency set covers only TypeScript tooling and unit tests.

### Decisions

- **Root dependencies** — keep the exact Root TS dependency set at the repository root and do not duplicate convention packages in `$APP/package.json`.
- **Scaffold boundary** — configure checks around the existing scaffold and add no product or render assertions.

### Knowledge to Update

- None.

### Follow Ups

- **Feature work** — implement product and render behaviour in the dependent Metro One plans.

### Feedback

None.

## Operating Instructions

- Setting Up — `$METRO/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
