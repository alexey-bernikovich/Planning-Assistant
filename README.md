# Planning Assistant

Version 0.3.1 · Created by Alexey Bernikovich

A portable assistant that helps a developer turn an early project idea into a clear, reviewable planning package for a future project.

## What it does

The assistant interviews you about an idea, records decisions in a working folder, and assembles a self-contained package for an implementation agent. It supports design, user references, optional project knowledge, and planning changes to projects it created.

```text
Idea -> [value review] -> outcomes -> scenarios -> design -> architecture -> stack -> tasks -> package
```

The optional business-value review follows the idea stage. Applicable stages are confirmed with the user; skipped stages carry a reason.

## Quick start

1. Open this folder in your assistant client.
2. Ask it to read `AGENTS.md` and start or resume a project.
3. Review the defaults from `config.yaml` and confirm the project name.
4. Answer questions as each stage is reached, including the execution profile you want for implementation. Review the final package at the configured destination.

The package includes `context/`, `architecture/`, `areas/`, `plan/`, `solution/`, and reusable `skills/`. Design, references and knowledge are included when applicable. The plan records the confirmed execution profile, task dependencies, and next action. Its execution settings and quick-changes queue stay available whether or not `planning/` is copied.

## Example result

```text
project/
  AGENTS.md
  context/
  architecture/
  areas/
  plan/plan.md
  plan/execution-profiles.md
  plan/execution-settings.yaml
  plan/quick-changes.md
  solution/
  skills/
```

An applicable design, retained references, and enabled knowledge add their respective folders.

## Start here

Read [`AGENTS.md`](./AGENTS.md) first. It is the assistant's persistent operating instruction: it defines the role, boundaries, planning route, user interaction, workspace rules, and how to assemble the future project package.

The package also includes:

- [`config.yaml`](./config.yaml) — shared defaults and the user-supplied output destination.
- [`GLOSSARY.md`](./GLOSSARY.md) — canonical process terms.
- [`glossary.ru.md`](./glossary.ru.md) — Russian dialogue term mappings.
- [Compatibility review](./references/compatibility-review.md), [change planning](./references/change-planning.md), and [knowledge](./references/knowledge.md) — existing-project workflows.
- [`steps/`](./steps/) — the detailed planning stages, loaded as needed.
- [`references/project-complexity.md`](./references/project-complexity.md) — a qualitative guide to estimating implementation work and sizing scopes.
- [`templates/`](./templates/) — working-state and future-project file templates.
- [Execution profiles](./templates/project/execution-profiles.md) — delegation, verification, and independent review options for implementation.
- [`base-skills/`](./base-skills/) — reusable skills copied into every future project package.
- [`skills/`](./skills/) — the assistant's Agent Skills adapter (`skills/planning-assistant/`).
- [`Planning/`](./Planning/) — per-project working folders; do not place shared assistant files here.
- [`VERSION`](./VERSION) and [`CHANGELOG.md`](./CHANGELOG.md) — current version and release history.
- [`VERSIONING.md`](./VERSIONING.md) — how package versions are numbered and released.

Package instructions and templates are written in English, with Russian dialogue terms in `glossary.ru.md`. The assistant replies in the language used by the person it is helping.
