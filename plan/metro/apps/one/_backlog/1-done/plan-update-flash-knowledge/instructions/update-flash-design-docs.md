# Instructions: `update-flash-design-docs`

**Plan:** `update-flash-knowledge`

**Iteration Id:** `update-flash-design-docs`

**Plan file:** `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/instructions/update-flash-design-docs__report.md`.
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

Update `$APP/knowledge/design/overview.md`, `components.md`, and `ux-mvp.md` so they describe the delivered Flash/settings/service surface exactly as implemented. This is iteration 1 of plan **Update Flash Knowledge** (iteration 2 creates the application ADR).

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-update-flash-knowledge/plan.md` — Summary, iteration `update-flash-design-docs`, Findings, Decisions.
- `$APP/knowledge/design/overview.md`, `$APP/knowledge/design/components.md`, `$APP/knowledge/design/ux-mvp.md` — the documents being updated.
- `$APP/knowledge/design/musical-service-layer.md` and `$APP/knowledge/adr/musical-service-layer.md` — current audio-layer truth to link, not duplicate.
- `$APP/src/app/screens/VisualizationScreen.tsx`, `$APP/src/app/flash/Flash.tsx`, `$APP/src/app/flash/BeatSpaces.tsx` (+ `.module.scss`), `$APP/src/app/settings/SettingsDialog.tsx`, `SettingsForm.tsx`, `SettingsTrigger.tsx` — screen/settings/Flash behaviour to record.
- `$APP/src/app/audio/services/Transport/index.ts`, `Metronome/createMetronomeService.ts`, `Sampler/createSamplerService.ts`, `Tempo/createTempoService.ts`, `Signature/createSignatureService.ts` — service relationships to record.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.

## Operating Instructions

- **Setting Up:** From `$METRO`, run `npm ci` if dependencies are not installed.
- **Verifying Completion:** Prettier-check the touched docs; verify every cited path resolves; no code verification needed beyond the commit hook.
- **Writing Commit Message:** Use the blueprint in Steps and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only, in `$APP/knowledge/design/`: `overview.md`, `components.md`, `ux-mvp.md`.

## Steps

1. Read all mandatory reading. Note every claim in the three documents that the current source contradicts (expected areas: SettingsDialog "placeholder content", Tempo/Signature/Transport/Sampler/Metronome relationships, missing Flash/BeatSpaces entries, AudioProof's current rendering status, Test Helpers inventory).
2. Update `overview.md`: Routes/Screens and Settings paragraphs to delivered behaviour (Flash default screen with beat spaces and `Beat X of Y` text, Playing/Stopped live region, Start/Stop disabled states, Settings dialog hosting the live form); keep/extend the playback pointer to the musical service layer design. Remove stale claims instead of layering over them.
3. Update `components.md`: correct the stale entries listed in Step 1 (verify each against its cited source file, including whether an `AudioProof` entry still belongs); add `Flash` and `BeatSpaces` entries with real locations/responsibilities; update service entries (Tempo synced by Transport effect; Signature is the sounding store with track derivation and denominator-driven scheduling; Transport owns timeline/scheduler/loop; Sampler exposes `createSampler` and the Metronome owns its C1/C2 instance; Metronome is a timeline consumer with derived `isPlaying`/`currentBeat`); update Test Helpers for the transport doubles (`scheduledRepeats`, handler capture, draw double) under `$APP/src/test/helpers/`.
4. Update `ux-mvp.md`: implemented input ranges and effects (tempo 30–260 applied live during playback; numerator 1–12; denominator 2/4/8/16 changing beat spacing and loop duration), start/stop behaviour and disabled states, Flash beat-state colours/classes exactly as implemented in `Flash`/`BeatSpaces` styles, beat text, and settings application timing (signature immediate when stopped, next loop while playing; tempo live).
5. Verify: `npx prettier --write` the three files from `$METRO`; grep-verify every `$APP/...` path cited in your edits exists; re-read your diffs for claims the code contradicts.
6. Commit from `$METRO` (the repo pre-commit hook runs full CI — let it):

```text
docs(metro-one): Update Flash design knowledge for delivered MVP surface.

- Record screen, settings, and Flash interaction model as delivered.
- Refresh component ownership for the ported musical services.
```

Exactly this one commit; do not push. Then render the report to the path above (report files stay uncommitted in `$PROJECT`).

## Final Verification

- `git -C $METRO show --stat HEAD` lists only the three design documents.
- Prettier check passes on the committed files.
- Report includes the commit hash and a list of superseded claims you removed.
