# Plan: Install Metro One Conventions

**ID:** `install-metro-one-conventions`

**Status:** `PLANNING`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the TypeScript and unit-testing conventions executable.

**Description:** Install and configure the Noodlestan TypeScript and unit-testing convention packages before feature work begins, then make their checks executable from the repository root.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                               | Purpose                     |
| ------------ | ------------------------------------------- | --------------------------- |
| `$WORKSPACE` | Workspace root                              | Workspace containing repos. |
| `$METRO`     | `checkouts/stickfoo-metro`                  | Implementation repository.  |
| `$APP`       | `$METRO/apps/one`                           | Metro One application.      |
| `$PROJECT`   | `checkouts/stickfoo-project/metro/apps/one` | Metro One planning scope.   |

## Summary

Install the TypeScript and unit-testing convention packages and connect their checks to Metro One.

## Scope

### (Scope) Repository: Stickfoo Metro

**Record:** `$METRO/_records/repository.art`

**Role:** — Repository tooling and conventions.

**Changes:**

- Install and configure TypeScript and unit-testing conventions.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Guide: Stickfoo Project — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
- Dependency Set: Root TS — `$WORKSPACE/checkouts/registry/_records/dependency-sets/root-ts.art`

## Items:

| Iteration / Instructions       | Status     |
| ------------------------------ | ---------- |
| Iteration: Install conventions | `PLANNING` |

### Iteration: Install conventions

**Id:** `install-conventions`

**Status:** `PLANNING`

**Purpose:** Add the required convention packages and checks before application features are implemented.

**Description:** Install the pinned convention packages, expose their guidance, and connect repository verification commands to the conventions.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Add the exact `@noodlestan/conventions-typescript` dependency set.
- Add the exact `@noodlestan/conventions-unit-tests` dependency set.
- Wire the convention indexes into the app guide.
- Add the minimum unit-test entry and ensure lint, type-check, unit-test, and CI commands invoke the configured conventions.
- Verify installation and the root verification command.

**Dependencies:**

- Plan: Scaffold Metro One.

#### Commits:

| ID                              | Repository / Checkout / Branch     | Policy       | Hash  | Status        |
| ------------------------------- | ---------------------------------- | ------------ | ----- | ------------- |
| `install-metro-one-conventions` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | (TBD) | `PLACEHOLDER` |

##### Commit: `install-metro-one-conventions`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

configs(metro-one): Install TypeScript and unit-testing conventions.

## Work

### Next

Refine the conventions iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
