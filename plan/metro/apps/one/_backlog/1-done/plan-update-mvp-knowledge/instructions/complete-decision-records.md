# Instructions: `complete-decision-records`

**Plan:** `update-mvp-knowledge`

**Iteration Id:** `complete-decision-records`

**Plan file:** `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

RULE: Docs only. Do not edit code, manifests, or configs in `$METRO`, and do not edit the plan, the milestone, or any document not listed in `## Changes`. Do not create a new ADR file — if execution finds a stable decision with no existing home, REPORT A BLOCKER instead of inventing a file.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/instructions/complete-decision-records__report.md`. No separate delegation record is created. The report file lives in the planning repository and is NOT part of the `$METRO` commit.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `complete-decision-records`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table, the exact verification commands and results (including the Step 1 manifest evidence), the commit hash and message, confirmation the commit was not pushed, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `complete-decision-records`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Complete the thin stack and dependency ADRs from current manifest evidence, and stop the Tone.js ADR presenting superseded scheduling as current — without creating a new ADR. This is the second iteration of plan **Update MVP Knowledge**. It depends on iteration `correct-design-knowledge`: the design documents must already be corrected on disk in `$APP/knowledge/design/` (Phase 1 framing retired, `getDrawMock`/skip-listener/`Slot sampler` claims gone). If they are not, REPORT A BLOCKER before editing.

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md` — Summary, iteration `complete-decision-records` (Changes and commit blueprint), Findings (audit bullets for the five ADRs and the manifests), Decisions (no new ADR; package-and-role completion without version pins).
- `$APP/knowledge/adr/stack.md`, `$APP/knowledge/adr/dependencies.md`, `$APP/knowledge/adr/tonejs.md`, `$APP/knowledge/adr/musical-service-layer.md`, `$APP/knowledge/adr/application.md` — the decision records being completed.
- `$APP/knowledge/design/musical-service-layer.md` and `$APP/knowledge/design/workarounds-and-technical-debt.md` — current scheduling authority; D1 remedy terms and D6 peer-mandated dependencies.
- `$APP/package.json` — runtime and app dev dependency groups; Node engine alignment.
- `$METRO/package.json` — hoisted root tooling group, `engines`/`devEngines`/`packageManager`, peer-mandated root dependencies.
- `$APP/vite.config.ts` — Solid plugin only (no SVG plugin); SCSS `additionalData`; coverage at the root via `@vitest/coverage-v8`.
- `$APP/src/providers/UIRoot/UIRootProvider.tsx` — `ThemeStandard` only; no `DebugStyles`.
- `$APP/src/app/navigation/Routes.tsx` — `@solidjs/router` owns `/` and `/about`.
- `$WORKSPACE/.agents/skills/agent-worker/SKILL.md` — worker mode contract.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit message conventions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

Follow the Metro repository setup before running checks: from `$METRO`, run `npm ci` only if dependencies are not installed (see `$METRO/_guide.md`, Setting Up). Do not install anything else.

### Verifying Completion

Prettier-check every touched doc; verify every relative link in `$APP/knowledge/**` resolves, including the `application.md` → `stack.md` pointer; `npm run ci` in `$APP` and at `$METRO` must pass unaffected (docs only), and `npm run peer:check` at `$METRO` must pass (the D6 dependencies it mandates are present).

### Writing Commit Message

Use the blueprint message in the commit step exactly, and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only, in `$APP/knowledge/adr/`: complete `stack.md` and `dependencies.md` by package and role (exact versions stay in the manifests); annotate the superseded sentences in `tonejs.md`; define the opaque phrase in `musical-service-layer.md` (Consequences only); add one consequence bullet to `application.md`. No new ADR file.

- Step 1 / 7 — Verify manifest and predecessor-iteration evidence
- Step 2 / 7 — Complete `adr/stack.md`
- Step 3 / 7 — Complete `adr/dependencies.md`
- Step 4 / 7 — Annotate superseded claims in `adr/tonejs.md`
- Step 5 / 7 — Define the D1 phrase in `adr/musical-service-layer.md`; add the dev-tools consequence to `adr/application.md`
- Step 6 / 7 — Format, link resolution, and verification greps
- Step 7 / 7 — Commit `complete-decision-records` (`NOPUSH`, from `$METRO`)

## Steps

### Step `{1 / 7}` — Verify manifest and predecessor-iteration evidence

Goal: confirm the evidence behind every addition below, before editing.

From `$METRO`, run and keep output for your report; if any result contradicts the expectation, REPORT A BLOCKER:

- `grep -rn "Phase 1\|getDrawMock\|skip listeners\|Slot sampler" apps/one/knowledge/design/` — expect no matches (iteration `correct-design-knowledge` has landed on disk).
- In `$APP/package.json` `dependencies`: expect exactly `@no-comply/solid-contexts`, `@no-comply/standard-ui`, `@solidjs/router`, `solid-js`, `tone`. In `devDependencies`: expect `@noodlestan/conventions-application`, `jsdom`, `sass-embedded`, `vite-plugin-solid`, `vitest`.
- In `$METRO/package.json`: expect `packageManager: npm@11.12.1`, `engines.node ^24.0.0`, `engines.npm ^11.12.1`, matching `devEngines`; hoisted devDependencies include `turbo`, `prettier`, `@noodlestan/prettier-config`, `eslint`, `@noodlestan/eslint-config`, `typescript`, `vite`, `vitest`, `@vitest/coverage-v8`, `lefthook`, `@noodle-commons/peer`, `@types/node`, `@noodlestan/tsconfig`, `@noodlestan/conventions-unit-tests`, and the `@noodlestan/conventions-*` packages.
- `grep -rn "vitest-environment jsdom" apps/one/src` — expect matches (jsdom pragma environments).
- `grep -rn "DebugStyles\|solid-dev-tools\|vite-plugin-solid-svg" apps/one/src apps/one/package.json apps/one/vite.config.ts package.json` — expect no matches; `$APP/vite.config.ts` registers only the Solid plugin.

### Step `{2 / 7}` — Complete `adr/stack.md`

Edit `$APP/knowledge/adr/stack.md`, keeping the existing format (`## Decision: …` / `**Status:** …` / `**Decision:** …`):

1. Keep **TypeScript Base** (`Adopted`) unchanged.
2. Add these `Adopted` decisions, each named by package and role, with exact versions left to the manifests:
   - **SolidJS and Vite application** — `solid-js`, `vite-plugin-solid`, `vite`; SCSS via `sass-embedded`, with standard-ui globals injected through `additionalData` in `vite.config.ts`.
   - **Routing** — `@solidjs/router` owns the `/` and `/about` screens.
   - **Tone.js audio** — `tone`.
   - **No Comply UI** — `@no-comply/standard-ui` with `@no-comply/solid-contexts`.
   - **Testing** — `vitest` with `@vitest/coverage-v8` at the root, `jsdom` pragma environments.
   - **Toolchain** — Node `^24.0.0` and npm `^11.12.1` from `$METRO/package.json` `engines`/`devEngines`/`packageManager`; `$APP` aligned on Node `^24.0.0`. Add one sentence recording that exact dependency versions live in `$METRO/package.json` and `$APP/package.json`, not in this ADR.
3. Keep **Native Wrapper** at `TBD` (no wrapper dependency exists in either manifest) and replace its decision sentence `The native wrapper framework remains undecided until the prototype and platform research provide enough evidence.` with `The native wrapper framework remains undecided until post-MVP platform research provides enough evidence.`

Candidate decision text (adapt only surrounding prose, not the packages or roles): "Use SolidJS with Vite (`solid-js`, `vite-plugin-solid`, `vite`) as the application framework and build tool. SCSS is compiled with `sass-embedded`."

### Step `{3 / 7}` — Complete `adr/dependencies.md`

Edit `$APP/knowledge/adr/dependencies.md`:

1. Keep the four existing `Adopted` decisions (Tone.js for Audio, SolidJS as Reactive Framework, No-Comply for UI, No Library Extractions Until MVP — the last amended in point 4 below).
2. Add an `Adopted` **Runtime Dependencies** decision naming, in `$APP/package.json` `dependencies`: `solid-js`, `tone`, `@no-comply/standard-ui`, `@solidjs/router`, and `@no-comply/solid-contexts` — the router and solid-contexts entries are the additions this ADR currently omits.
3. Add an `Adopted` **Development and Tooling Dependencies** decision recording the groups from the manifests: app (`vite-plugin-solid`, `vitest`, `jsdom`, `sass-embedded`, `@noodlestan/conventions-application`) and hoisted root (`turbo`, `prettier`/`@noodlestan/prettier-config`, `eslint`/`@noodlestan/eslint-config`, `typescript`, `vite`, `vitest`/`@vitest/coverage-v8`, `lefthook`, `@noodle-commons/peer` providing `peer:check`, `@noodlestan/conventions-*` knowledge packages, `@types/node`).
4. Add an `Adopted` decision recording the post-cleanup absences: `` `vite-plugin-solid-svg` is not a dependency (no SVG plugin is registered in `vite.config.ts`), and `@no-comply/solid-dev-tools` is not shipped (`DebugStyles` is not rendered in `UIRootProvider`). ``
5. Add an `Adopted` **Peer-Mandated Root Dependencies** decision: `@noodlestan/tsconfig` and `@noodlestan/conventions-unit-tests` stay in the root manifest as peer-mandated `Root TS` dependencies despite having no in-repo references, cross-referencing D6 in [workarounds and technical debt](../design/workarounds-and-technical-debt.md) with that exact relative link.
6. Amend **No Library Extractions Until MVP**: replace its decision sentence with: "Keep the implementation self-contained and defer library extraction until the D1 seams are done (explicit entry-point graph construction and Tone transport injection into `createTransportService`). The MVP is complete; completion alone does not trigger extraction."

Follow the file's existing decision format for every addition. Do not pin exact versions anywhere — name packages and roles only.

### Step `{4 / 7}` — Annotate superseded claims in `adr/tonejs.md`

Edit `$APP/knowledge/adr/tonejs.md`. Keep the status line, **Source Roots**, and the service-boundary rationale (separate Tone/Transport/Sampler/Metronome services, `ToneService.start()` awaited before starting, focused Tone doubles). Replace the superseded present-tense sentences in **Decision** and **Consequences** as follows:

1. Paragraph starting "Starting the metronome first awaits `ToneService.start()`" — replace the sentences about registering "a repeating quarter-note callback", "marks playback active", and each callback advancing the current beat with: "If startup has not been cancelled, the metronome subscribes to the Transport scheduler at signature-beat intervals and starts the transport; the scheduler fires due steps in its tick window at their exact audio times. The current scheduling behaviour is recorded in the [musical service layer ADR](musical-service-layer.md) and the [musical service layer design](../design/musical-service-layer.md), which supersede the scheduling account formerly given here."
2. Paragraph starting "Stopping playback invalidates pending startup" — keep the stopping and scheduled-time sentences; replace the sampler sentence (`when that sample is ready; otherwise the ordinary sample`) with: "On beat one the measure-start sample replaces the ordinary sample, with no readiness gate (see the [musical service layer ADR](musical-service-layer.md))."
3. Paragraph starting "The current Tempo service stores a bounded, rounded BPM value" — replace it with: "The Tempo service stores a bounded, rounded BPM value; Transport syncs that value to `Tone.Transport.bpm` live with an effect, so tempo changes apply during playback. The Signature denominator drives beat spacing and the `${div}n` note duration (see the [musical service layer ADR](musical-service-layer.md) and [musical service layer design](../design/musical-service-layer.md))." This removes the `does not write that value to Tone.Transport.bpm` claim and the quarter-note-repeat claim.
4. **Consequences** — replace the bullet starting "Timeline-aware scheduling … are not Metro One behavior" with: "Timeline-aware scheduling, seeking, looping, and measure-based note generation are now Metro One behaviour under the superseding [musical service layer ADR](musical-service-layer.md); this ADR's service-boundary rationale remains in force." Keep the no-audible-verification consequence and the closing cross-references unchanged.

After editing, no claim in this file may present quarter-note repeat scheduling, the readiness-gated sampler fallback, or tempo-never-written-to-Tone as current behaviour; any remaining mention must be explicitly marked superseded or former.

### Step `{5 / 7}` — Define the D1 phrase; add the dev-tools consequence

1. `$APP/knowledge/adr/musical-service-layer.md` — **Consequences only**: replace `once the signature-push inversion and transport injection are done` with `once explicit entry-point graph construction and Tone transport injection into \`createTransportService\` are done`, so the sentence reads "...the layer is shaped for later extraction once explicit entry-point graph construction and Tone transport injection into `createTransportService`are done." These are the D1 remedy terms from`../design/workarounds-and-technical-debt.md`. The Decision itself is verified accurate — do not change it.
2. `$APP/knowledge/adr/application.md` — add exactly one consequence bullet: "- The provider composition ships `ThemeStandard` only, with no dev-tools UI: `DebugStyles`/`@no-comply/solid-dev-tools` is absent from `UIRootProvider`, `vite.config.ts`, and `$APP/package.json` (see the [stack ADR](stack.md) and [dependencies ADR](dependencies.md))." The existing stack pointer in this file now resolves to a complete `stack.md`; the router, settings-visibility, settings-timing, seeded-song, and beat-one decisions are verified accurate — do not change them.

### Step `{6 / 7}` — Format, link resolution, and verification greps

From `$METRO`, format only the five touched ADR files, then verify:

```bash
npx prettier --write apps/one/knowledge/adr/stack.md apps/one/knowledge/adr/dependencies.md apps/one/knowledge/adr/tonejs.md apps/one/knowledge/adr/musical-service-layer.md apps/one/knowledge/adr/application.md
```

- Resolve every relative markdown link in `$APP/knowledge/**` against the file containing it (including the `application.md` → `stack.md` pointer and the new D6 cross-reference); list any failure in your report (expect none).
- `grep -n "quarter-note\|does not write\|when that sample is ready" apps/one/knowledge/adr/tonejs.md` — expect no unannotated present-tense claims (any hit must be explicitly marked superseded/former).
- `grep -rn "signature-push inversion" apps/one/knowledge/adr/` — expect no matches.
- Confirm no new file was created under `$APP/knowledge/adr/` and `git -C $METRO status --porcelain` lists only the five ADR files.
- Run `npm run ci` in `$APP` and `npm run ci` at `$METRO`, plus `npm run peer:check` at `$METRO`; all must pass unaffected (docs only).

### Step `{7 / 7}` — Commit `complete-decision-records`

---

#### Commit: `complete-decision-records`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
adr(metro-one): Complete stack, dependency, and Tone.js decision records.

- Expand `stack.md` and `dependencies.md` from current manifests.
- Annotate superseded `tonejs.md` claims; cross-reference D6 peer deps.
```

Commit from `$METRO`, staging only the five ADR files. Let the lefthook pre-commit hook run in full — never use `--no-verify`. Do not push. Do not commit the report file or any `$PROJECT` file in this commit.

## Final Verification

- Verify the commit `complete-decision-records` has been created in `$METRO` with the exact blueprint message and has NOT been pushed (`NOPUSH`): `git -C $METRO log -1 --format=%s` shows the subject and `git -C $METRO status -sb` shows the branch ahead of its remote.
- Verify only the five ADR files changed in `$METRO` (`git -C $METRO show --stat HEAD`) and no new ADR file exists.
- Verify Prettier check is clean on every touched doc and every relative link in `$APP/knowledge/**` resolves, including the `application.md` → `stack.md` pointer.
- Verify `grep` of `adr/tonejs.md` returns no unannotated present-tense `quarter-note` repeat, readiness fallback, or `does not write` tempo claim, and grep of the ADR set finds no `signature-push inversion` phrase.
- Verify `npm run ci` in `$APP` and at `$METRO` pass, and `npm run peer:check` at `$METRO` passes (the D6 dependencies it mandates are present).
- Execute the **Verifying Completion** operating instruction as defined above.
- Report according to the "How to Report Back to the Delegator" instructions.
