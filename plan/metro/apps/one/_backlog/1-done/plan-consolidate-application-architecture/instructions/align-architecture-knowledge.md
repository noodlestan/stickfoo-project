# Instructions: `align-architecture-knowledge`

**Plan:** `consolidate-application-architecture`

**Iteration Id:** `align-architecture-knowledge`

**Plan file:** `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/align-architecture-knowledge__report.md`.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `align-architecture-knowledge`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table with one row per changed file (path and terse change), the exact test commands and their pass/fail evidence, the commit hash and message, the debt renumbering mapping (Step 5), and a **Blockers** section (write `NONE` when there are none).

## Path Variables

| Variable     | Resolved Path                                    | Purpose                                    |
| ------------ | ------------------------------------------------ | ------------------------------------------ |
| `$WORKSPACE` | Workspace root                                   | Shared workspace and verification context. |
| `$PROJECT`   | `checkouts/stickfoo-project/plan/metro/apps/one` | Planning artefacts and product knowledge.  |
| `$METRO`     | `checkouts/stickfoo-metro`                       | Metro implementation repository.           |
| `$APP`       | `$METRO/apps/one`                                | Metro One application package.             |
| `$DOMAINS`   | `$WORKSPACE/.agents/domains`                     | Domain resources directory.                |

## Working Agreements

The plan workflow (see the entry point guide → Planning Workflow → Working Together) runs on three working agreements:

1. **This instructions file is self-contained.** Everything you need is in this file plus its mandatory reading — never rely on session memory, chat context, or details relayed by the user.
2. **Your report is mandatory.** The rendered report file carries the full trail: evidence, changes, verification results, blockers, feedback. Your chat response is only a pointer to it.
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `align-architecture-knowledge`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the design knowledge state the consolidated ownership model exactly — removed seams retired, sanctioned composition documented as-is — so the next structure plan and library extraction start from true boundaries.

This is iteration 4 of the 4-iteration plan **Consolidate Application Architecture**, and it depends on `unify-sounding-signature-ownership`, `move-pure-time-helpers-to-time-core`, and `remove-false-metronome-dependencies` (all already committed): the knowledge must describe the final state. Update the application structure, components inventory, musical service layer design, and application ADR to the final boundaries, and retire debt items D1, D6, and D8 in `workarounds-and-technical-debt.md` while amending D2 as sanctioned MVP composition with its remedy deferred to Plan: Refactor MVP Structure. Documentation only; no code or behaviour changes.

## Mandatory Reading

Plan and process:

- `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/plan.md` — the plan being executed; read the Summary, iteration `align-architecture-knowledge`, Findings, and Decisions.
- `$WORKSPACE/_guide.md`
- `$PROJECT/_guide.md`
- `$METRO/_guide.md`
- `$APP/_guide.md`
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art`
- `$WORKSPACE/.agents/skills/render-template/SKILL.md`
- `$DOMAINS/plans/templates/instructions-report.tart`
- `$DOMAINS/commits/types/commit-policy.art`
- `$METRO/node_modules/@noodlestan/conventions-typescript/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-application/art/index.md`
- `$METRO/node_modules/@noodlestan/conventions-knowledge/art/index.md`

Knowledge files this iteration changes:

- `$APP/knowledge/design/overview.md`
- `$APP/knowledge/design/components.md`
- `$APP/knowledge/design/musical-service-layer.md`
- `$APP/knowledge/design/workarounds-and-technical-debt.md`
- `$APP/knowledge/adr/application.md`

Code and knowledge to verify the final state against (read-only):

- `$APP/knowledge/adr/musical-service-layer.md`
- `$APP/src/app/audio/services/Transport/types.ts`
- `$APP/src/app/audio/services/Transport/createTransportService.ts`
- `$APP/src/app/audio/services/CurrentMeasure/createCurrentMeasureService.ts`
- `$APP/src/app/audio/services/Song/types.ts`
- `$APP/src/app/audio/services/SongParts/types.ts`
- `$APP/src/app/audio/services/Metronome/createMetronomeService.ts`
- `$APP/src/app/screens/VisualizationScreen.tsx`
- `$APP/src/app/settings/SettingsForm.tsx`
- `$APP/src/app/audio/time/utils.ts`

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

From `$METRO`:

```bash
npm ci # to install dependencies.
```

`$APP` has no lockfile of its own; install from the `$METRO` root.

### Verifying Completion

From `$APP`:

```bash
npm run ci # prettier check, eslint, tsc --noEmit, vite build, vitest run --coverage.
```

Formatting before verification (from `$APP`):

```bash
npx prettier --write knowledge/design/overview.md knowledge/design/components.md knowledge/design/musical-service-layer.md knowledge/design/workarounds-and-technical-debt.md knowledge/adr/application.md
```

### Writing Commit Message

Follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art` and use the exact commit blueprint message in the commit step below.

## Changes

This iteration is documentation only: five knowledge files aligned to the consolidated boundaries; no code files change.

- Step 1 / 8 — Confirm setup, dependency gate, and baseline
- Step 2 / 8 — Align `knowledge/design/overview.md`
- Step 3 / 8 — Align `knowledge/design/components.md`
- Step 4 / 8 — Align `knowledge/design/musical-service-layer.md`
- Step 5 / 8 — Retire D1/D6/D8 and amend D2 in `knowledge/design/workarounds-and-technical-debt.md`
- Step 6 / 8 — Verify and amend `knowledge/adr/application.md`
- Step 7 / 8 — Format, run `$APP` `npm run ci`, and run greps
- Step 8 / 8 — Commit `align-architecture-knowledge`

## Steps

### Step `1 / 8` — Confirm setup, dependency gate, and baseline

Read every file under `## Mandatory Reading`. Dependency gate: iterations `unify-sounding-signature-ownership`, `move-pure-time-helpers-to-time-core`, and `remove-false-metronome-dependencies` must already be committed in `$METRO`. Verify the final code state before documenting it (from `$APP`):

- `grep -rn "signatureService.setSignature" src/app --include="*.ts" --include="*.tsx" | grep -v ".test."` occurs only in `createTransportService.ts`.
- No file under `src/app/audio/time/` imports from `services/`; `Metronome` declares no `tempoService`; `VisualizationScreen.tsx` imports no `Transport` service.

If any of that state is absent, REPORT A BLOCKER instead of documenting a model the code does not have.

From `$METRO`, run `npm ci`. Confirm `$APP` passes before you start (`cd $APP && npm run ci`); if the baseline is already red, record the exact output and do not fix unrelated failures — REPORT A BLOCKER if the baseline prevents verifying this iteration.

Work on branch `main` in `$METRO`. In this iteration modify ONLY the five knowledge files listed under `## Mandatory Reading` (plus the report file under `$PROJECT` afterwards, per "How to Report Back"). No code, test, milestone, or other-plan edits.

### Step `2 / 8` — Align `knowledge/design/overview.md`

Edit `$APP/knowledge/design/overview.md` with exactly these changes:

- In the `VisualizationScreen` paragraph (Routes and Screens), replace “the current beat from `transportService.time()`” with “the current beat from `metronomeService.currentBeat()`”. The beat count still comes from the sounding signature (`signatureService.num()`); do not change that clause.
- In the Playback Services section, state the two sanctioned composition roots: providers wire UI/system contexts only (`SystemContextProvider`, `AppServicesProvider`, `UIRootProvider`); audio singletons are composed in the service `index.ts` files outside the providers, in the documented seed order `SongParts` → `Song` → `Signature` → `Timeline` → `Transport` → `Metronome`/`CurrentMeasure`. Screens/settings import those singletons directly.
- In the Playback Services section, note the music-time core: `$APP/src/app/audio/time/` holds the pure helpers over musical-time data (the `findMeasure*` lookups, `TimelineError`, `getLoopWindow`, `getBeatsFromSignature`, plus `constants.ts`/`utils.ts` conversions), so `services/Timeline/` is the memo service only.

Leave the entry/provider-order, routing, settings-overlay, and lifecycle prose otherwise unchanged (the “signature changes apply at the next loop while playing (immediately when stopped)” sentence remains true via the Transport stopped-sync).

### Step `3 / 8` — Align `knowledge/design/components.md`

Edit `$APP/knowledge/design/components.md` section by section, following the existing `Responsibility` / `Location` / `Relationships` format:

- **VisualizationScreen** — replace “the current beat from `transportService.time()` (beat 1 in pre-roll, otherwise `time.beat + 1` capped at the beat count)” with “the current beat from `metronomeService.currentBeat()` (no `Transport` import in the screen)”. Beat count from the sounding signature stays.
- **SettingsForm** — replace “also push the sounding store (`signatureService.setSignature`) immediately when the transport is not playing” with the final mechanism: the configured signature is read via `Song` `getPartSignature` and written via `Song` `updatePartSignature`; stopped sounding sync happens via `Transport.syncSoundingSignature()`; there is no direct sounding-store write and no `SongParts` read in the form.
- **SignatureService** — add to Relationships: `Transport` is the only production writer of the sounding store (its `setSignature` pushes at sync boundaries); `SettingsForm` no longer writes it.
- **TransportService** — in Responsibility and/or Relationships, add `syncSoundingSignature` (guarded stopped-edit sync: refreshes the sounding snapshot and pushes the current measure’s signature; a no-op while playing) and the `soundingTimeline` read-only snapshot accessor over the private sounding timeline.
- **MetronomeService** — state there is no `tempoService` dependency (`Transport` remains the sole tempo-to-Tone sync owner; the existing “composed in `index.ts` from the Tone, Signature, Sampler, and Transport services” list stays correct) and replace the `currentBeat` derivation sentence (“beat 1 in pre-roll, otherwise `beat + 1`”) with the capped derivation (`Math.min(beat + 1, signatureService.num())` outside pre-roll) consumed by `VisualizationScreen`.
- **Add the four missing inventory sections** with their final boundaries (insert `SongPartsService` and `SongService` before `SignatureService`, `TimelineService` after `TransportService`, and `CurrentMeasureService` after `TimelineService`, matching seed order):
  - `SongPartsService` (`$APP/src/app/audio/services/SongParts/`) — song part records: `parts` signal, `setParts`, and `getPart` with the `MISSING_PART` fallback; no dependencies.
  - `SongService` (`$APP/src/app/audio/services/Song/`) — title/arrangement/loop signals, the arrangement-track memo, validated `updatePartSignature`, the `getPartSignature` configured read (with the `DEFAULT_SIGNATURE` fallback), and seeding of the default one-part song in its `index.ts`.
  - `TimelineService` (`$APP/src/app/audio/services/Timeline/`) — the memo composing pre-roll measures, arrangement measures (signature carried forward when a part omits one), an empty-arrangement fallback, and a post-roll end measure, exposed as `createTimelineTrack`; the pure lookups now live in the music-time core, not here.
  - `CurrentMeasureService` (`$APP/src/app/audio/services/CurrentMeasure/`) — selector over transport time and `Transport`’s sounding snapshot (`soundingTimeline`), including the sounding pre-roll offset; it reads no `TimelineService` and currently has no production consumer by design.

Do not change any other section’s claims; in particular the Flash/BeatSpaces props-only boundary and tempo-live claims stay as written.

### Step `4 / 8` — Align `knowledge/design/musical-service-layer.md`

Edit `$APP/knowledge/design/musical-service-layer.md` with exactly these changes:

- **Provenance** — correct the explicit-DI claim. Replace “Adaptations are limited to explicit dependency injection (no service locator)” with wording that factories take explicit dependencies (no service locator for factory dependencies), except sanctioned Tone platform access: `getTransport()`/`getDraw()` confined to the `Transport` factory and the `Tone` service.
- **Services table**:
  - `Signature` row — remove `getBeatsFromSignature` from its “Owns” list.
  - `Timeline` row — remove “Also `getLoopWindow`.”; state it is the memo service only (pre-roll/arrangement/fallback/post-roll composition).
  - `Transport` row — add the stopped-edit `syncSoundingSignature` operation and the `soundingTimeline` snapshot accessor to its “Owns” list.
  - `Metronome` row — state it has no tempo dependency and expose its capped `currentBeat` consumed by the screen.
  - `CurrentMeasure` row — replace “Selector over transport time and the live Timeline. Currently has no production consumer (see debt in the workarounds document)” with “Selector over transport time and `Transport`’s sounding snapshot. Currently has no production consumer by design.”
- **Pure time math paragraph** — list the moved helpers under the time core: `findMeasure`, `findFirstMeasure`, `findMeasureByToneBeat`, `TimelineError`, `getLoopWindow` (with `LoopWindow`), and `getBeatsFromSignature` now live in `$APP/src/app/audio/time/` alongside `constants.ts`/`utils.ts` and the Tone conversions; `services/Timeline/` is the memo service only.
- **Configured-vs-sounding section** — remove the claim that Settings pushes the sounding store. Replace “While stopped, Settings also pushes the sounding store immediately, so the stopped display updates at once…” with the `Transport.syncSoundingSignature()` boundary: while stopped, Settings calls that operation (guarded, a no-op while playing), which refreshes the sounding snapshot and pushes the current measure’s signature, so the stopped display updates at once; while playing the edit still applies at the next loop wrap, never mid-measure.
- **`VisualizationScreen` derivation sentence** — replace “its current beat from `Transport.time()`” with “its current beat from `metronomeService.currentBeat()`”. The beat-count clause (`signatureService.num()`) stays.

### Step `5 / 8` — Retire D1/D6/D8 and amend D2 in `knowledge/design/workarounds-and-technical-debt.md`

Edit `$APP/knowledge/design/workarounds-and-technical-debt.md`:

- **W1** — keep the `timeSignature = 1` note but name `Transport` as the owner: `createTransportService` sets it as its first statement, before `rewind()`/loop assignments, and the `Tone` service assignment is retained as a harmless redundancy.
- **Delete** the D1 (split sounding ownership), D6 (`CurrentMeasure` live memo), and D8 (folder cycle) debt bullets entirely.
- **Renumber** the remaining items sequentially. The mapping is: old D2 → new D1, old D3 → new D2, old D4 → new D3, old D5 → new D4, old D7 → new D5. Record this mapping in the iteration report (Step 7 report requirement). Retained bullets keep their text unchanged except the `D<n>.` label.
- **Amend old D2 (new D1, import-time seeding)** to the sanctioned MVP composition contract: app-lifetime `index.ts` singletons composed outside the providers in the seed order `SongParts` → `Song` → `Signature` → `Timeline` → `Transport` → `Metronome`/`CurrentMeasure`; `Song` seeding the default song at import; `Transport/index.ts` calling `setLoopOn(songService.loop().on)` at import; and the sanctioned Tone access points (`getTransport()` in the `Transport` factory, `getDraw()` there, and the `Tone` service). State its remedy — explicit entry-point graph construction and Tone transport injection into `createTransportService` — is deferred to Plan: Refactor MVP Structure / library extraction, not an open defect of this plan.

No other workaround (W2–W9) text changes.

### Step `6 / 8` — Verify and amend `knowledge/adr/application.md`

Edit `$APP/knowledge/adr/application.md` (mechanism wording only; no decision outcomes change, `Status: Accepted` stays):

- In the **Settings application semantics** bullet, amend the mechanism sentence so it names the `Transport` stopped-sync operation: signature edits update the configured signature on the default song part; when stopped, `Transport.syncSoundingSignature()` syncs the sounding signature immediately, and while playing it follows at the next loop. User-visible timing is unchanged.
- In the **Seeded default one-part song** bullet and/or the Consequences, note that app-lifetime singletons and import-time seeding are the sanctioned MVP composition, cross-referencing the amended debt item in [workarounds and technical debt](../design/workarounds-and-technical-debt.md).

Do not change any other decision bullet or consequence.

### Step `7 / 8` — Format, run `$APP` `npm run ci`, and run greps

From `$APP`:

1. Run the Prettier command from `## Operating Instructions` over the five knowledge files.
2. Run the full package verification: `npm run ci` (prettier check including `knowledge/`, eslint, `tsc --noEmit`, build, full test suite with coverage). It MUST pass.
3. Greps (from `$APP`):
   - `grep -rn "pushes the sounding store\|transportService.time()" knowledge/` — no stale claims remain (the screen’s current beat is `metronomeService.currentBeat()`; `Settings` no longer pushes the sounding store).
   - `grep -rn "live Timeline\|live memo" knowledge/ --include="*.md"` — no claim that `CurrentMeasure` reads the live memo remains.
   - `grep -n "getBeatsFromSignature" knowledge/design/musical-service-layer.md knowledge/design/components.md knowledge/design/overview.md` — any mention places it in the `audio/time/` core, never under the `Signature` service.
   - `grep -n "^- \*\*D[0-9]" knowledge/design/workarounds-and-technical-debt.md` — exactly five bullets labelled D1–D5 sequentially; the retired D1/D6/D8 subjects are gone.
4. From `$METRO`, inspect `git status` and `git diff --name-only` to confirm only the five knowledge files changed in `$METRO`.

### Step `8 / 8` — Commit `align-architecture-knowledge`

After all verification is green, create exactly one commit in `$METRO` on branch `main` with the exact message from the blueprint. Do NOT push.

#### Commit: `align-architecture-knowledge`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Align architecture knowledge with consolidated boundaries.

- Document sounding ownership, sanctioned composition, and the music-time core.
- Add Song, SongParts, Timeline, and CurrentMeasure component entries.
- Retire D1, D6, and D8; amend D2 as sanctioned MVP composition.
```

Execute from `$METRO`:

1. Stage only the five knowledge files changed by this iteration:
   ```bash
   git add apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md apps/one/knowledge/design/musical-service-layer.md apps/one/knowledge/design/workarounds-and-technical-debt.md apps/one/knowledge/adr/application.md
   ```
2. Commit with the exact message preserving line breaks:
   ```bash
   git commit -F - <<'EOF'
   docs(metro-one): Align architecture knowledge with consolidated boundaries.

   - Document sounding ownership, sanctioned composition, and the music-time core.
   - Add Song, SongParts, Timeline, and CurrentMeasure component entries.
   - Retire D1, D6, and D8; amend D2 as sanctioned MVP composition.
   EOF
   ```
3. Do NOT run `git push`.
4. Record the resulting commit hash and the debt renumbering mapping (old D2→new D1, D3→D2, D4→D3, D5→D4, D7→D5; D1/D6/D8 retired) in the report.

## Final Verification

- Verify that exactly one local commit was created on `$METRO` branch `main`, with the exact commit message, and that nothing was pushed (`NOPUSH`).
- Verify `$APP` `npm run ci` passes (lint including Prettier over `knowledge/`, build, full test suite), with the exact commands recorded in the report.
- Verify by grep: no knowledge file still claims `SettingsForm` writes the sounding store, `CurrentMeasure` reads the live memo, or the pure lookups live under the `Timeline` service; D1/D6/D8 bullets are gone and remaining debt items are renumbered D1–D5.
- Verify no code files changed in this iteration (`git diff --name-only` in `$METRO` lists only the five knowledge files plus the staged commit contents).
- Verify the report was written to `$PROJECT/_backlog/1-done/plan-consolidate-application-architecture/instructions/align-architecture-knowledge__report.md` with changed files, the renumbering mapping, test evidence, commit hash, and blockers (`NONE` if none).
- Report according to the "How to Report Back to the Delegator" instructions.
