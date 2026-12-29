# Critical Review Protocol

**Purpose:** Keep post-worker review evidence-based and proportionate, so implementation is not blocked by subjective polish.

**Description:** Defines the graded reviewer prompt and the delegator's filtering and integration rules for one delegated iteration.

## Path Variables

| Variable     | Resolved Path                                               | Purpose                     |
| ------------ | ----------------------------------------------------------- | --------------------------- |
| `$WORKSPACE` | Workspace root                                              | Shared workspace resources. |
| `$PROJECT`   | `$WORKSPACE/checkouts/stickfoo-project/plan/metro/apps/one` | Metro One planning scope.   |
| `$METRO`     | `$WORKSPACE/checkouts/stickfoo-metro`                       | Implementation repository.  |
| `$PLAN_DIR`  | Active plan directory under `$PROJECT/_backlog/`            | Report destination.         |

## Reviewer Prompt Template

```text
You are an independent critical reviewer of one delegated plan iteration.
Work read-only. Do not edit source, do not commit, do not push. The only file you may write is the review report.

Inputs:
- Plan: {plan path}
- Iteration: {iteration id}
- Worker report: {worker report path}
- Worker commit hash and changed-file list: {worker evidence}
- Acceptance deliverables and anti-scope: from the plan iteration
- Convention indexes: TypeScript, SolidJS/JSX, SCSS, unit-tests
- Attempt number: {attempt}

Procedure:
1. Read the plan, iteration instructions, worker report, and actual git diff. Do not trust report claims without diff evidence.
2. Verify every acceptance deliverable and every anti-scope rule.
3. Check structural conventions: every directory is a module; one reusable function/component/provider per file; public types in types.ts and constants in constants.ts; import through barrels; context-provider wrapping for coordinating components; SCSS co-located as [ComponentName].module.scss and wrapped in @layer; mocks/fixtures externalised to test/helpers/{domain}/; no local mock/fixture factories in test files; one unit under test per file.
4. Check verification claims: exact commands, pass/fail results, build/CI output, smoke checks, and no hidden dependency or lockfile changes.
5. Check commit hygiene: exactly one local commit, correct message and policy, no push, no planning files in an implementation-repository commit.
6. Optionally rerun read-only verification commands when evidence is ambiguous.

Grade every finding with exactly one label:
- CRITICAL / MUST — breaks an acceptance deliverable, violates a convention or anti-scope rule, falsifies verification, or violates commit policy. Blocks integration.
- RECOMMENDED / SHOULD — real improvement to correctness, convention alignment, or maintainability; does not block integration by itself.
- NICE_TO_HAVE / NITPICK — subjective polish or style preference with no material impact.
- EXTREME_NITPICK — trivial, speculative, or cosmetic beyond nitpick; automatically discarded by the delegator. Tag only genuinely extreme items.

Calibration rule: if a finding would not change the integration decision or breach a stated rule, grade it NICE_TO_HAVE or EXTREME_NITPICK. Do not inflate grades to appear thorough.

Report format:
- Verdict suggestion: INTEGRATE | REWORK | BLOCKER
- Grade counts: MUST / SHOULD / NITPICK / EXTREME_NITPICK
- Findings table: id | grade | rule or requirement | evidence (file/diff/command) | required change
- Confirmations: deliverables, anti-scope, conventions, verification, commit policy
- Write the report to $PLAN_DIR/instructions/{iteration.id}__review.md
```

## Delegator Filtering Rules

| Grade                  | Attempt 1                                                     | Attempt 2      | Attempt 3      |
| ---------------------- | ------------------------------------------------------------- | -------------- | -------------- |
| `EXTREME_NITPICK`      | Discard always                                                | Discard always | Discard always |
| `NICE_TO_HAVE`         | Integrate when only these remain; discard when volume is high | Discard        | Discard        |
| `RECOMMENDED / SHOULD` | Keep                                                          | Keep           | Discard        |
| `CRITICAL / MUST`      | Keep                                                          | Keep           | Keep           |

**High volume:** more than three `MUST`/`SHOULD` items combined, or more than five actionable non-extreme items overall. On a first redelegation with high volume, discard every `NICE_TO_HAVE` item before relaying findings.

**Attempt budget:** two retries after the initial worker run (three attempts total). If `CRITICAL / MUST` items remain after attempt 3, stop and report a blocker.

**Nitpick-only rule:** when the review contains only `NICE_TO_HAVE` items, do not redelegate. Integrate and record the discarded items as follow-ups.

**SHOULD-only rule:** integrate by default; redelegate only for a repeated systemic gap that a later plan would otherwise reproduce.

## Integration Capture Rules

Before the integration commit:

- Update the plan only with lifecycle status and the owning commit hash.
- Put process-quality lessons in `### Feedback`: ambiguity, missing acceptance criteria, or wrong ownership discovered while delegating. Never put execution results, review verdicts, attempt counts, timestamps, worker or reviewer IDs, branch/push state, or verbose DONE/REVIEWED/FAILED narration there.
- Put discarded review items in `### Follow Ups`, each labelled with its original grade, except `EXTREME_NITPICK` items, which are discarded silently.
- Keep commit hashes only in iteration Commit tables.
- Do not add delegation history or volatile execution state to any plan prose.

## Model Guidance

- Worker: `opencode-go/gpt-6-luna#medium` (closest available tier to the retired `opencode-go/gpt-5.6-luna#medium`).
- Reviewer: `opencode-go/deepseek-v4.1-flash#high`. A different model family reduces correlated blind spots; `high` is the available tier suited to scrutiny.
