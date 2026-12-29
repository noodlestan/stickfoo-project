# Plan: SolidJS Hello World

**ID:** `solidjs-hello-world`

**Status:** `DONE`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Prove that the SolidJS application renders.

**Description:** Render a single `<h1>` from the Metro One application entry and establish the first browser render test.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the plan structure and nested types.

---

## Path Variables

| Variable     | Resolved Path                                               | Purpose                     |
| ------------ | ----------------------------------------------------------- | --------------------------- |
| `$WORKSPACE` | Current workspace root                                      | Workspace containing repos. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.  |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application.      |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.   |

## Summary

Render the first SolidJS heading and verify the local application loop.

## Scope

### (Scope) Package: Metro One

**Record:** `$APP/package.json`

**Role:** — First rendered application surface.

**Changes:**

- Render an `<h1>` and test the application entry.

## Execution Context

Execute from `$METRO/`.

## Context

### Upstream Work

- Milestone: Metro One MVP — `$PROJECT/_roadmap/4-next/milestone-metro-one-mvp/milestone.md`

### Required Skills

- `write-plan` — `$WORKSPACE/.agents/skills/write-plan/SKILL.md`

### Knowledge

- Design: UX MVP — `$PROJECT/knowledge/design/ux-mvp.md`

## Items:

| Iteration / Instructions                                                                                     | Status |
| ------------------------------------------------------------------------------------------------------------ | ------ |
| Iteration: Render heading `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/instructions/render-heading.md` | `DONE` |

### Iteration: Render heading

**Id:** `render-heading`

**Status:** `DONE`

**Purpose:** Confirm the SolidJS application can render a real screen surface.

**Description:** Render one stable `<h1>` from the existing application root, verify the built/dev browser surface, and cover the rendered markup with a focused test.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `$PROJECT/_backlog/1-done/plan-solidjs-hello-world/instructions/render-heading.md`

**Changes:**

- Inspect and consume the scaffold-owned Solid root and browser mount without changing their configuration.
- Render one stable semantic `<h1>` from the root component.
- Add one focused render test for exactly one `h1` and its stable text.
- Verify the focused test, package build, dev-server smoke check, and repository CI.

**Dependencies:**

- Plan: Scaffold Metro One — `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md` — must be `DONE`.
- Plan: Install Metro One Conventions — `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md` — must be `DONE`.

#### Commits:

| ID                    | Repository / Checkout / Branch     | Policy       | Hash      | Status      |
| --------------------- | ---------------------------------- | ------------ | --------- | ----------- |
| `solidjs-hello-world` | Stickfoo Metro / `$METRO` / `main` | `AUTONOMOUS` | `b4d3cd6` | `COMMITTED` |

##### Commit: `solidjs-hello-world`

**Repository:** Stickfoo Metro `$METRO`

**Message:**

build(metro-one): Render SolidJS hello world.

**Expected changes / deliverables:**

- A minimal Solid root component renders one stable semantic `<h1>`.
- The existing browser entry mounts that root without scaffold changes.
- One focused render test asserts the `h1` and its stable text.
- No new product UI, styling, routes, or unrelated dependencies.
- Package build, focused test, dev server smoke check, and repository CI are green.

## Work

### Next

None. Downstream Phase 1 plans proceed in milestone order.

### Blockers

None.

### Anti-scope

- **Scaffold work** — HTML root, mount entry, Vite/TypeScript configuration, and test bootstrap belong to `scaffold-metro-one`.
- **Convention work** — dependency installation, package scripts, and repository checks belong to `install-metro-one-conventions`.
- **Product UI** — screens, No Comply components, styling, audio, and metronome behaviour are later work.

### Findings

- The implementation package currently supplies SolidJS and Vite/Solid tooling but no product source files; this iteration must consume the scaffolded entry rather than assume paths before inspection.
- Solid’s server-rendering API is available from the existing `solid-js` dependency and is the fallback for a focused markup assertion when no DOM environment is installed.

### Decisions

- Keep the iteration to one root heading and one acceptance test.
- Reuse the scaffold’s component and test locations; do not duplicate its configuration.
- Use a stable heading string so the browser smoke check and test have an unambiguous acceptance target.

### Evidence

- `npm run test:unit --workspace @stickfoo/metro-one -- --run` passes and identifies the heading.
- `npm run build --workspace @stickfoo/metro-one` passes.
- The dev server serves the application and mounts the heading.
- `npm run ci` passes from `$METRO`.

## Coordination

### Follow Ups

- [NICE_TO_HAVE] Derive the focused test's SSR plugin options from the package Vite config, or document why `configFile: false` and inline SSR options are required.
- [NICE_TO_HAVE] Add an explicit component type assertion around the module loaded by `ssrLoadModule` instead of leaving it implicitly untyped.
- [NICE_TO_HAVE] Assert heading count and text separately so future accessible/styling attributes do not break the test.

### Feedback

- The plan's SSR fallback note was sufficient to resolve the missing DOM-test environment without expanding scope.

## Operating Instructions

- Setting Up — `$PROJECT/_guide.md`
- Verifying Completion — `$METRO/_guide.md`
