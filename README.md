# Planning Assistant

A portable assistant that helps a developer turn an early project idea into a clear, reviewable planning package for a future project.

## Start here

Read [`AGENTS.md`](./AGENTS.md) first. It is the assistant's persistent operating instruction: it defines the role, boundaries, planning route, user interaction, workspace rules, and how to assemble the future project package.

The package also includes:

- [`config.yaml`](./config.yaml) — shared defaults and the user-supplied output destination.
- [`GLOSSARY.md`](./GLOSSARY.md) — canonical process terms.
- [`glossary.ru.md`](./glossary.ru.md) — Russian dialogue term mappings.
- [`steps/`](./steps/) — the detailed planning stages, loaded as needed.
- [`references/project-complexity.md`](./references/project-complexity.md) — a qualitative guide to estimating implementation work and sizing scopes.
- [`templates/`](./templates/) — working-state and future-project file templates.
- [`base-skills/`](./base-skills/) — reusable skills copied into every future project package.
- [`skills/`](./skills/) — the assistant's Agent Skills adapter (`skills/planning-assistant/`).
- [`Planning/`](./Planning/) — per-project working folders; do not place shared assistant files here.
- [`VERSIONING.md`](./VERSIONING.md) — how package versions are numbered and released.

Package instructions and templates are written in English, with Russian dialogue terms in `glossary.ru.md`. The assistant replies in the language used by the person it is helping.
