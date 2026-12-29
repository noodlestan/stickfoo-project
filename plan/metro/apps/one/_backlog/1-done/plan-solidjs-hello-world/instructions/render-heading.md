# Instructions: `render-heading`

**Plan:** `solidjs-hello-world`

**Iteration Id:** `render-heading`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If a dependency is not `DONE`, if you are instructed to **REPORT A BLOCKER**, or if you encounter a commit with `policy` set to `MANUAL`, execute the reporting section and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather evidence of changes and verification results, or exact blocker details.
3. Render the report with `$WORKSPACE/.agents/domains/plans/templates/instructions-report.tart` to `$PROJECT/_backlog/3-now/plan-solidjs-hello-world/instructions/render-heading__report.md`.
4. Send the delegator a terse summary.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                                                    |
| ------------ | ----------------------------------------------------------- | ---------------------------------------------------------- |
| `$WORKSPACE` | Current workspace root                                      | Workspace containing project and implementation checkouts. |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.                                 |
| `$APP`       | `$METRO/apps/one`                                           | Metro One application.                                     |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Planning scope and durable report location.                |

## Working Agreements

1. **This instructions file is self-contained.** Everything needed is here plus mandatory reading.
2. **Your report is mandatory.** The rendered report carries the full trail; keep chat terse.
3. **User interaction is minimal.** Report a blocker instead of asking for guidance during execution.

## Goals

Render the first SolidJS heading described by the `solidjs-hello-world` plan and prove the existing Metro One browser mount and test loop work without changing scaffold or convention ownership.

## Mandatory Reading

- `$METRO/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/package.json`
- `$APP/package.json`
- `$PROJECT/knowledge/design/ux-mvp.md`
- `$PROJECT/_backlog/1-done/plan-scaffold-metro-one/plan.md`
- `$PROJECT/_backlog/1-done/plan-install-metro-one-conventions/plan.md`
- `$WORKSPACE/.agents/domains/plans/templates/instructions-report.tart`

Follow any `## Mandatory Reading` links in these files. If a listed file or linked mandatory file cannot be read, REPORT A BLOCKER.

## Operating Instructions

- Set up and verify from `$METRO` according to `$METRO/_guide.md`.
- Complete the repository verification command from `$METRO` according to `$METRO/_guide.md`.

## Changes

- Inspect the scaffold-owned root component and existing browser mount path under `$APP`.
- Implement the smallest root component that renders exactly one semantic `<h1>` with stable text.
- Add or update one focused test using the existing Solid rendering/test toolchain; use Solid server rendering only if no DOM helper exists.
- Preserve package metadata, ESM mode, pinned versions, mount/configuration files, scripts, and test bootstrap.
- Do not add broad testing infrastructure unless the existing toolchain demonstrably cannot test the root; record the reason if unavoidable.

## Steps

### Step 1 / 4 — Confirm dependency and scaffold boundaries

Read the mandatory files. Confirm both dependency plans are `DONE` and their owned scaffold, configuration, convention, and test setup are present. Otherwise REPORT A BLOCKER and stop. Work only in `$METRO`, with application changes under `$APP`.

### Step 2 / 4 — Render the heading

Inspect the existing root component/module rendered by the browser mount. Keep the mount path and configuration intact. Implement one stable semantic `<h1>` using the existing TypeScript/Solid JSX conventions, without introducing an abstraction for a single heading.

### Step 3 / 4 — Add the focused render test

Add or update one test beside the existing test entry. Exercise the same root render path and assert the resulting markup contains exactly one `h1` with the stable text. Keep the assertion limited to the heading.

### Step 4 / 4 — Verify the application

From `$METRO`, run:

```bash
npm run test:unit --workspace @stickfoo/metro-one -- --run
npm run build --workspace @stickfoo/metro-one
npm run ci
```

Start `npm run dev --workspace @stickfoo/metro-one` long enough to confirm the served page mounts the heading, then stop it cleanly. Confirm the focused test fails if the heading or text is removed. Do not alter unrelated failures; report exact output for failures owned by scaffold or conventions.

#### Commit: `solidjs-hello-world`

**Policy:** `AUTONOMOUS`

**Message:**

```text
build(metro-one): Render SolidJS hello world.
```

## Final Verification

- Verify the root component renders exactly one stable semantic `<h1>` through the existing browser mount.
- Verify the focused render test passes and is specific to the heading.
- Verify the build, focused unit test, dev-server smoke check, and `$METRO` CI command pass.
- Verify no scaffold, convention, product UI, styling, route, provider, audio, metronome, or unrelated dependency changes were introduced.
- Verify the commit follows the `AUTONOMOUS` policy and uses the exact blueprint message.
- Report according to “How to Report Back to the Delegator”.
