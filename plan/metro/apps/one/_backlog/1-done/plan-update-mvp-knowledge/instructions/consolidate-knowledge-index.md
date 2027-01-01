# Instructions: `consolidate-knowledge-index`

**Plan:** `update-mvp-knowledge`

**Iteration Id:** `consolidate-knowledge-index`

**Plan file:** `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md`

## Before you Start

::switch `agent-worker` — switch to the agent-worker agent mode to execute these instructions. Your mode must be `worker` before you start changing files.

These are your instructions.

RULE: If at any point you are instructed to **REPORT A BLOCKER** or you encounter a commit with `policy` set to `MANUAL` execute the instruction in the "## How to Report Back to the Delegator" section below and STOP processing any other instructions.

RULE: If a file listed under `## Mandatory Reading` cannot be read, execute the "## How to Report Back to the Delegator" section reporting a BLOCKER and STOP.

RULE: Docs only. Do not edit code, manifests, or configs in `$METRO`, and do not edit the plan, the milestone, or any document not listed in `## Changes`. The root `$METRO/_guide.md` is out of scope. No script, path, or command may be invented beyond the evidences cited in the steps.

## How to Report Back to the Delegator

1. Summarise the current context, asking: are you reporting completion or a BLOCKER?
2. Gather the evidence of changes made and outcomes achieved, or the blocker error details.
3. Use the `render-template` skill (`$WORKSPACE/.agents/skills/render-template/SKILL.md`) with the `$DOMAINS/plans/templates/instructions-report.tart` template to render your report and write it to `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/instructions/consolidate-knowledge-index__report.md`. No separate delegation record is created. The report file lives in the planning repository and is NOT part of the `$METRO` commit.
4. If your prompt included a `DIRECTIVE FEEDBACK:` include the feedback sections in the rendered report.
5. Generate the response and send it back to the delegator.
6. Keep the response terse per the Working Agreements: happy face + up to 3 bullet points (done `consolidate-knowledge-index`, created `{artefacts}`, thumbs up). The full trail lives in the report file; never repeat it in chat.

The rendered report MUST include: the outcome (`COMPLETED` or `BLOCKER`), a **Files changed** table, the exact verification commands and results (including the closing link/path/index-completeness pass from Step 5), the commit hash and message, confirmation the commit was not pushed, and a **Blockers** section (write `NONE` when there are none).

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
3. **User interaction is minimal.** The user relays this instructions file to the delegator and expects a light confirmation: a happy face and up to 3 bullet points — done `consolidate-knowledge-index`, created `{artefacts}`, thumbs up. If something goes horribly wrong, report the blocker instead of a summary.

## Goals

Make the knowledge landing pages a complete, accurate entry to the final MVP knowledge base, and close the inherited app-guide follow-up. This is the final iteration of plan **Update MVP Knowledge**. It depends on iterations `correct-design-knowledge` and `complete-decision-records`: the documents the index and landing pages describe must already be final on disk in `$APP/knowledge/`. If either predecessor's changes are absent, REPORT A BLOCKER before editing.

## Mandatory Reading

- `$PROJECT/_backlog/1-done/plan-update-mvp-knowledge/plan.md` — Summary, iteration `consolidate-knowledge-index` (Changes and commit blueprint), Findings (audit bullets for the landing pages and `$APP/_guide.md`), Decisions (inherited `$APP/_guide.md` completion).
- `$APP/knowledge/index.md` and `$APP/knowledge/overview.md` — the landing pages being consolidated.
- `$APP/knowledge/design/overview.md` and `$APP/knowledge/design/components.md` — corrected purpose strings the index must repeat.
- `$APP/_guide.md` — the package guide being completed (keep its **Conventions** and **Planning** sections and `../../` paths unchanged).
- `$APP/package.json` — `artDependencies[].directory` (`plan/metro/apps/one`) evidence for the planning path.
- `$METRO/_guide.md` — Setting Up / Verifying Completion operating instructions for the app guide's new sections (read-only; do not edit this file).
- `$METRO/lefthook.yml` and `$METRO/package.json` — lefthook sequence and root scripts for the Verification section.
- `$APP/public/audio/metronome/click.wav` and `$APP/public/audio/metronome/wood.mp3` — samples named in the extended resource layout.
- `$WORKSPACE/.agents/skills/agent-worker/SKILL.md` — worker mode contract.
- `$WORKSPACE/.agents/skills/render-template/SKILL.md` and `$DOMAINS/plans/templates/instructions-report.tart` — report rendering.
- `$WORKSPACE/knowledge/conventions/writing-commit-message.art` — commit message conventions.

- RULE: You MUST follow any links under `## Mandatory Reading` sections found in the listed files.
- RULE: If you are unable to read a file linked under `## Mandatory Reading` you must stop and REPORT A BLOCKER.

## Operating Instructions

### Setting Up

Follow the Metro repository setup before running checks: from `$METRO`, run `npm ci` only if dependencies are not installed (see `$METRO/_guide.md`, Setting Up). Do not install anything else. The `../../node_modules/...` convention path in `$APP/_guide.md` resolves only after this install.

### Verifying Completion

Prettier-check `$APP/knowledge/**` touched docs and `$APP/_guide.md`; verify every relative link and cited path resolves and the index lists all 13 knowledge documents exactly once; `npm run ci` in `$APP` and at `$METRO` must pass unaffected (docs only), and `npm run peer:check` at `$METRO` must pass.

### Writing Commit Message

Use the blueprint message in the commit step exactly, and follow `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.

## Changes

Docs only: `$APP/knowledge/overview.md` (correct planning path and ADR homes), `$APP/knowledge/index.md` (index every document; replace Phase 1 purpose strings), and `$APP/_guide.md` (complete the inherited Recommended Reading, resource layout, Workflow, Setup, and Verification sections). Closing verification pass over all knowledge links and paths.

- Step 1 / 7 — Verify predecessor iterations landed and re-check landing-page evidence
- Step 2 / 7 — Correct `knowledge/overview.md`
- Step 3 / 7 — Consolidate `knowledge/index.md`
- Step 4 / 7 — Complete `$APP/_guide.md`
- Step 5 / 7 — Closing verification pass: links, cited paths, index completeness
- Step 6 / 7 — Format and run `ci` / `peer:check` / grep sweep
- Step 7 / 7 — Commit `consolidate-knowledge-index` (`NOPUSH`, from `$METRO`)

## Steps

### Step `{1 / 7}` — Verify predecessor iterations landed and re-check landing-page evidence

Goal: confirm the final-state documents this iteration describes, before editing the landing pages.

From `$METRO`, run and keep output for your report; if any result contradicts the expectation, REPORT A BLOCKER:

- `grep -rn "Phase 1\|getDrawMock\|skip listeners\|Slot sampler" apps/one/knowledge/design/ apps/one/knowledge/adr/` — expect no matches (iterations `correct-design-knowledge` and `complete-decision-records` have landed); `grep -rn "signature-push inversion" apps/one/knowledge/` — expect no matches.
- `grep -n "Purpose" apps/one/knowledge/design/overview.md apps/one/knowledge/design/components.md` — expect the completed-MVP purpose lines produced by iteration `correct-design-knowledge`.
- `grep -n "artDependencies" -A5 apps/one/package.json` — expect `directory: "plan/metro/apps/one"` in the stickfoo-project repository.
- `find apps/one/knowledge -name "*.md" | sort` — expect exactly 13 files: `index.md`, `overview.md`, 6 under `design/`, 5 under `adr/`.
- Confirm `$APP/_guide.md` currently has only **Package Layout**, **Conventions**, and **Planning** sections, and `$METRO/lefthook.yml` runs `clean` → `peer:check` → `ci`.

### Step `{2 / 7}` — Correct `knowledge/overview.md`

Edit `$APP/knowledge/overview.md` only:

1. Keep the purpose/description header unchanged.
2. Replace **Knowledge Homes** with exactly these homes (no new claims beyond correct homes and paths):
   - `` `design/` — Implementation structure, components, UX, musical service layer, workarounds and technical debt, and testing. ``
   - `` `adr/` — Stack, dependency, Tone.js, musical service layer, and application decisions. ``
3. Fix the planning path sentence: replace `Planning artefacts for this application are maintained in the stickfoo-project repository at metro/apps/one/.` with `Planning artefacts for this application are maintained in the stickfoo-project repository at \`plan/metro/apps/one/\`.`Evidence:`$APP/package.json` `artDependencies[].directory`.

### Step `{3 / 7}` — Consolidate `knowledge/index.md`

Edit `$APP/knowledge/index.md` only:

1. Add a landing-pages entry for `overview.md`: `[overview.md](overview.md)` with purpose `Knowledge landing page: purpose, knowledge homes, and planning-repository pointer`. Add it under a new `## Landing Pages` section above **Design Documents**, together with an `[index.md](index.md)` entry (purpose: index of the Metro One knowledge documents), so all 13 knowledge documents are listed exactly once.
2. Replace the `design/overview.md` row purpose `Implemented Phase 1 structure and playback scheduling lifecycle` with `Completed MVP application structure and playback scheduling lifecycle` (matching the corrected purpose in `design/overview.md`).
3. Replace the `design/components.md` row purpose `Phase 1 and playback service ownership, locations, and relationships` with `Completed MVP application components and playback service ownership, locations, and relationships` (matching the corrected purpose in `design/components.md`).
4. Keep all links relative. After editing, verify every `$APP/knowledge/**/*.md` file is listed exactly once: 6 design documents, 5 ADRs, `index.md` itself, and `overview.md`.

### Step `{4 / 7}` — Complete `$APP/_guide.md`

Edit `$APP/_guide.md` only. Keep the existing **Conventions** and **Planning** sections and their resolving `../../` paths byte-for-byte unchanged, and add/extend as follows:

1. **Recommended Reading** (new section, after the title): list `knowledge/index.md` (Metro One design documents and decision records) and the repository guide via the existing relative path `../../_guide.md` (Stickfoo Metro repository layout, conventions, setup, and verification).
2. **Package Layout** — extend the existing block into a resource layout, keeping the three existing entries and adding the samples: `public/` — public assets, including the `public/audio/metronome/click.wav` and `public/audio/metronome/wood.mp3` samples; `knowledge/` and `src/` lines unchanged in meaning.
3. **Workflow** (new section): Planning Work — planning artefacts for this package are maintained in the stickfoo-project repository at `plan/metro/apps/one/`, the repository declared by `artDependencies` in `package.json`; Executing Work — implement and verify in this package. Phrase it in the guide's existing plain style; invent no new path.
4. **Setup** (new section): run `npm ci` at the `$METRO` root (per `$METRO/_guide.md` Setting Up).
5. **Verification** (new section): `npm run ci` in this package and at the `$METRO` root; `npm run peer:check` at the `$METRO` root; and the lefthook pre-commit sequence `clean` → `peer:check` → `ci` (per `$METRO/lefthook.yml` and `$METRO/package.json` scripts).

No script, path, or command may be invented beyond these evidences. Do not edit `$METRO/_guide.md`.

### Step `{5 / 7}` — Closing verification pass: links, cited paths, index completeness

No edit expected unless this pass fails; if it fails on a pre-existing defect outside `## Changes`, REPORT A BLOCKER rather than broadening scope.

- Resolve every relative markdown link in `$APP/knowledge/**` and `$APP/_guide.md` against the file containing it (the `../../node_modules/...` convention path in `$APP/_guide.md` resolves after `npm ci` at `$METRO`); expect zero failures.
- Confirm every backticked source path cited in `$APP/knowledge/**` and `$APP/_guide.md` exists on disk or is a glob pattern.
- Confirm `$APP/knowledge/index.md` lists each of the 13 knowledge documents exactly once (6 design, 5 ADR, `index.md`, `overview.md`) and all its links stay relative.
- Record the pass results (commands and counts) in your report.

### Step `{6 / 7}` — Format and run `ci` / `peer:check` / grep sweep

From `$METRO`, format only the touched files, then verify:

```bash
npx prettier --write apps/one/knowledge/index.md apps/one/knowledge/overview.md apps/one/_guide.md
```

- `grep -rn "Phase 1\|test:unit\|getDrawMock\|skip listeners\|Slot sampler" apps/one/knowledge apps/one/_guide.md` — expect no matches.
- `grep -rn -- "--beats" apps/one/knowledge` — expect only `--__beats` matches; no exact `--beats` property anywhere.
- Run `npm run ci` in `$APP` and `npm run ci` at `$METRO`, plus `npm run peer:check` at `$METRO`; all must pass unaffected (docs only). Confirm `git -C $METRO status --porcelain` lists only `knowledge/index.md`, `knowledge/overview.md`, and `_guide.md` under `$APP`.

### Step `{7 / 7}` — Commit `consolidate-knowledge-index`

---

#### Commit: `consolidate-knowledge-index`

**Policy:** `NOPUSH` — Agent MUST create the commit and proceed to the next step but MUST NOT push to the remote repository.

**Message:**

```text
docs(metro-one): Consolidate knowledge index and app guide.

- Index `overview.md`; fix planning path and ADR homes in landing page.
- Complete `$APP/_guide.md` reading, workflow, setup, and verification.
```

Commit from `$METRO`, staging only `$APP/knowledge/index.md`, `$APP/knowledge/overview.md`, and `$APP/_guide.md`. Let the lefthook pre-commit hook run in full — never use `--no-verify`. Do not push. Do not commit the report file or any `$PROJECT` file in this commit.

## Final Verification

- Verify the commit `consolidate-knowledge-index` has been created in `$METRO` with the exact blueprint message and has NOT been pushed (`NOPUSH`): `git -C $METRO log -1 --format=%s` shows the subject and `git -C $METRO status -sb` shows the branch ahead of its remote.
- Verify only `knowledge/index.md`, `knowledge/overview.md`, and `$APP/_guide.md` changed in `$METRO` (`git -C $METRO show --stat HEAD`).
- Verify Prettier check is clean on `$APP/knowledge/**` touched docs and `$APP/_guide.md`; every relative link and cited path resolves; the index lists all 13 knowledge documents exactly once.
- Verify the grep sweep over `$APP/knowledge/**` and `$APP/_guide.md` returns no `Phase 1` purpose framing, no `test:unit`, no `getDrawMock`, no `skip listeners`, no `Slot sampler`, and no exact `--beats` property.
- Verify `npm run ci` in `$APP` and at `$METRO` pass, and `npm run peer:check` at `$METRO` passes, unaffected by this docs-only change.
- Execute the **Verifying Completion** operating instruction as defined above.
- Report according to the "How to Report Back to the Delegator" instructions.
