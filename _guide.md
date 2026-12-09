# Guide: Stickfoo Project

> Host and manage the Stickfoo project planning artefacts.

Planning repository containing the Stickfoo project roadmap and the planning artefacts for its implementation repositories.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file: system overview, layout, setup, verification.
- `_records/project.art` — the project record.
- `_records/repository.art` — the repository record.
- `_records/namespace.art` — the namespace record.

## Repository Layout

```
_guide.md           — this file
_backlog/           — project-level plans, instructions, and reports
_records/           — project, repository, namespace, and license records
_roadmap/           — project roadmap and architect briefing
metro/apps/one/     — Metro One planning artefacts
metro/apps/one/knowledge/ — Metro One knowledge, planning, research, and decisions
```

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
- **Namespace:** `_records/namespace.art`
- **License:** `_records/license.art`

## Conventions

This repository follows strict conventions.

Read the convention indexes listed below and follow them when planning and executing work.

The following conventions apply to all planning artefacts in this repository:

- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions.
- `./node_modules/@noodlestan/conventions-unit-tests/art/index.md` — Unit Test conventions.

## Workflows

Projects in this repository use the following workflows:

| Workflow / Path                                                            | Purpose                                                                                           |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Planning Work** `$DOMAINS/work/workflows/planning-work/workflow.art`     | Create and manage work item lifecycles, collecting operational instructions according to context. |
| **Delegating Work** `$DOMAINS/work/workflows/delegating-work/workflow.art` | Organize work delegation to sub-agents with validation, execution, and verification.              |
| **Executing Work** `$DOMAINS/work/workflows/executing-work/workflow.art`   | Organize work execution in order to produce completed, verified outcomes and feedback.            |
| **Roadmapping** `$DOMAINS/roadmaps/workflows/roadmapping/workflow.art`     | Organize roadmap creation and maintenance.                                                        |

### Roadmapping

This repository maintains one project-level roadmap:

- The roadmap lives at `_roadmap/` with subdirectories such as `/3-now` and `/4-next/`.
- The short-term roadmapping focus is captured in `_roadmap/_parking-lot.md`.

### Planning Work

This repository maintains planning artefacts under one directory per implementation package:

- Metro One planning lives at `metro/apps/one/`.
- Its backlog will live at `metro/apps/one/_backlog/`.
- Its roadmap will live at `metro/apps/one/_roadmap/`.
- The project-wide backlog lives at `_backlog/`.

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Verifying Completion

**Instructions:**

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci # lint planning artefacts
```
