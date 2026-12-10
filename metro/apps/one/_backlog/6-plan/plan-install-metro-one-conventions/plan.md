# Plan: Install Metro One Conventions

**ID:** `install-metro-one-conventions`

**Status:** `DRAFT`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Make the TypeScript and unit-testing conventions executable.

**Description:** Install and configure the Noodlestan convention packages before feature work begins.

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

| Iteration / Instructions       | Status  |
| ------------------------------ | ------- |
| Iteration: Install conventions | `DRAFT` |

### Iteration: Install conventions

**Id:** `install-conventions`

**Status:** `DRAFT`

**Purpose:** Add the required convention packages and checks.

**Description:** Make TypeScript and unit-testing guidance available to the repository.

**Instructions Mode:** `INSTRUCTIONS_INLINED_IN_ITERATION`

**Changes:**

- Install `@noodlestan/conventions-typescript`.
- Install `@noodlestan/conventions-unit-tests`.
- Wire their indexes into repository guidance and verification.

**Dependencies:**

- Plan: Scaffold Metro One.

## Work

### Next

Refine the conventions iteration.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$WORKSPACE/checkouts/stickfoo-project/_guide.md`
