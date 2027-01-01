# Instructions: `record-beat-one-decision`

**Plan:** `record-mvp-decisions`

**Iteration Id:** `record-beat-one-decision`

**Plan file:** `$PROJECT/_backlog/1-done/plan-record-mvp-decisions/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-record-mvp-decisions/instructions/record-beat-one-decision__report.md`.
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
3. **Docs only, code is truth.** Record the behaviour exactly as implemented today (verify in Step 1), including sample-readiness behaviour; do not record aspirational behaviour.

## Goals

Record the accepted MVP decision that the measure-start sample replaces the ordinary beat sample on beat 1, in `$APP/knowledge/design/ux-mvp.md` and `$APP/knowledge/adr/application.md`. This is the single iteration of plan **Record MVP Decisions**.

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-record-mvp-decisions/plan.md` — Summary, iteration `record-beat-one-decision`, Findings, Decisions.
- `$APP/knowledge/design/ux-mvp.md` and `$APP/knowledge/adr/application.md` — the documents being updated (note the ADR's beat-one bullet currently only indexes this decision).
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts` and `$APP/src/app/audio/services/Metronome/private/getMetronomeNotes.ts` — implemented note/sample selection to verify.
- `$APP/src/app/audio/services/Sampler/createSamplerService.ts` — sampler readiness behaviour to verify.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** Prettier-check the touched docs; verify every link resolves.
- **Writing Commit Message:** Use the blueprint in Steps and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only, in `$APP/knowledge/`: `design/ux-mvp.md`, `adr/application.md`.

## Steps

1. Verify implemented behaviour from mandatory reading: which sample plays on beat 1 vs other beats (`getMetronomeNotes` note selection + Metronome sampler map/trigger), and what happens before samples finish loading (`isReady` exposure/use). Note discrepancies between the plan's old Findings wording (slot fallback) and current code — record current truth.
2. Update `design/ux-mvp.md`: add a short Samples section stating the beat-one measure-start decision (`click.wav` on beat 1, `wood.mp3` on other beats, as implemented) and the readiness behaviour found in Step 1. Keep the existing document structure and style.
3. Update `adr/application.md`: expand the beat-one bullet from an ownership index into the recorded decision (behaviour in one or two sentences + this plan as the decision source), matching the other bullets' format.
4. Verify: `npx prettier --write` both files from `$METRO`; re-read your diffs against Step 1 evidence.
5. Commit from `$METRO` (pre-commit hook runs full CI — let it):

```text
docs(metro-one): Record beat-one sample decision for MVP.

- Record measure-start sample on beat one in UX design.
- Expand application ADR beat-one entry from index to decision.
```

Exactly this one commit; do not push. Then render the report to the path above.

## Final Verification

- `git -C $METRO show --stat HEAD` lists only `ux-mvp.md` and `application.md`.
- Decision text matches the code you verified in Step 1 (quote the deciding code lines in your report).
- Report includes the commit hash.
