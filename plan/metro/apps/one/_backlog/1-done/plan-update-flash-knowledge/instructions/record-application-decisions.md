# Instructions: `record-application-decisions`

**Plan:** `update-flash-knowledge`

**Iteration Id:** `record-application-decisions`

**Plan file:** `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/instructions/record-application-decisions__report.md`.
4. Generate the response and send it back to the delegator.
5. Keep the response terse: done line, artefacts created/changed, commit hash. The full trail lives in the report file.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table, the exact verification commands and results, the commit hash and message, and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                                            |
| ------------ | ------------------------------------------------ | ------------------------------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context.                         |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.                          |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.                                   |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package (docs live here under `knowledge/`). |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                                        |

## Working Agreements

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading.
2. **Your report is mandatory**, rendered to the report path above.
3. **Docs only.** Do not change any source or test file. If documentation claims and code disagree, fix the documentation (code is truth) and note it in your report.

## Goals

Create `$APP/knowledge/adr/application.md` recording stable application-level decisions, and index it. This is iteration 2 of plan **Update Flash Knowledge**; iteration `update-flash-design-docs` completed first — do not redo its design-document updates.

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md` — Summary, iteration `record-application-decisions`, Findings, Decisions.
- `$APP/knowledge/adr/musical-service-layer.md` — ADR format and the audio-layer decisions to link (not duplicate).
- `$APP/knowledge/adr/tonejs.md` and `$APP/knowledge/adr/dependencies.md` — existing ADR format and stack decisions to reference.
- `$APP/knowledge/design/overview.md` and `$APP/knowledge/design/ux-mvp.md` — as updated by iteration 1; stay consistent with them.
- `$APP/src/app/screens/VisualizationScreen.tsx`, `$APP/src/app/settings/SettingsForm.tsx`, `$APP/src/app/settings/SettingsDialog.tsx` — behaviour to evidence.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** Prettier-check the touched docs; verify every link resolves.
- **Writing Commit Message:** Use the blueprint in Steps and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only, in `$APP/knowledge/`: new `adr/application.md`; one added row in `index.md`.

## Steps

1. Read all mandatory reading. Confirm iteration 1's design updates are committed in `$METRO` (`git log --oneline -3` shows the docs commit); if not, STOP and report BLOCKER.
2. Create `adr/application.md` following the existing ADR format (title, Status, Source Roots table, Context, Decision, Consequences, See also). Record only decisions evidenced by the current implementation:
   - Solid/Vite app structure and router ownership of screens (link to `adr/stack.md` for stack detail; do not restate it).
   - `VisualizationScreen` owns settings visibility and dialog lifecycle, including dismissal sync via the dialog `onClose` (ESC/backdrop included).
   - Settings application semantics: tempo applies live; signature is configured-vs-sounding (immediate when stopped, next loop while playing) — link to the musical service layer ADR/design for mechanism.
   - The seeded default one-part song whose arrangement times Tone loop forms the MVP groove (link the musical design).
   - Beat-one measure-start sample behaviour: index it as owned by Plan: Record MVP Decisions (planning repo) — name the decision and where it will be recorded; do NOT duplicate its detail or pre-empt that plan.
3. Add the ADR to `knowledge/index.md` Decision Records table.
4. Verify: `npx prettier --write` the two files from `$METRO`; check every relative link resolves on disk.
5. Commit from `$METRO` (pre-commit hook runs full CI — let it):

```text
docs(metro-one): Record Metro One application decisions in ADR.

- Capture stable screen and settings decisions evidenced by implementation.
- Index the beat-one sample decision owned by record-mvp-decisions plan.
```

Exactly this one commit; do not push. Then render the report to the path above.

## Final Verification

- `git -C $METRO show --stat HEAD` lists only `adr/application.md` and `knowledge/index.md`.
- ADR links resolve; no claim contradicts the updated design documents.
- Report includes the commit hash.
