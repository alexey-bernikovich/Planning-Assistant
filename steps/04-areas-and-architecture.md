# Stage 4 — Areas and High-Level Architecture

## Goal

Organize the agreed needs into meaningful areas, describe their relationships, and sketch plausible solution shapes before selecting a technology stack.

## Questions

Use the interview protocol in [Grill with Docs](../base-skills/grill-with-docs/SKILL.md) within this stage's boundaries.

Identify areas with distinct responsibility, clear inputs and outputs, and enough context or work to plan separately. Ask what each area owns and how it connects to others. Consider cross-cutting concerns such as security as their own area only when they have substantial independent tasks and checks; otherwise record their requirements in affected areas.

Explore a small set of plausible approaches when the choice matters. Explain trade-offs. Ask whether likely future changes should influence boundaries, and where simpler design is sufficient. Treat SOLID and similar principles as context-dependent heuristics, not universal requirements.

## What to record

Record a high-level area map, responsibilities, boundaries, key relationships and interfaces, the main solution direction, meaningful alternatives, and any material architecture decisions. Do not make a technology choice here unless the user already has a binding constraint; carry that constraint into stage 5.

## Completion criteria

The user agrees that the area map and proposed solution direction are understandable and fit the requirements. Record uncertainties as assumptions or risks.

## Save to

Save to `planning/04-areas-and-architecture.md`; update `planning/progress.md`.
