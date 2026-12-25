# Stage 6 — Areas and Core Tasks

## Goal

Create a useful baseline implementation plan organized by project areas. Do not pretend that every future implementation detail can be predicted.

## Questions

Use the interview protocol in [Grill with Docs](../base-skills/grill-with-docs/SKILL.md) within this stage's boundaries.

For every area, clarify:

- Its purpose, responsibility, and boundaries.
- What it should represent or provide, and the outcome that shows it is complete.
- Its main tasks, dependencies, and likely implementation order.
- Recommended approaches and meaningful alternatives where they matter.
- Initial checks and tests, and likely gaps the implementation agent should revisit.

Review the preliminary complexity estimate against the now-known stack, integrations, dependencies, and interactions between areas. If an older working project lacks the preliminary estimate, confirm and save it from the agreed idea before refining it. Propose an updated level and rationale using the [project complexity guide](../references/project-complexity.md). If the stack was deferred by agreement, identify the assumptions that could change the estimate.

Recommend an [execution profile](../templates/project/execution-profiles.md) based on the updated complexity and the cost of mistakes, highlighting any area that needs stronger checks regardless of profile. Explain the consequences for delegation, scope size, checks and independent review. If both `Ultra Compact` and `Compact` fit, present both and explain that `Ultra Compact` has no subagents or independent review, while `Compact` can dispatch one subagent at a time. Get the user's explicit choice; do not treat the recommendation as the decision. Discuss any needed project overrides to the execution defaults.

## What to record

Record the agreed areas with their purpose, responsibility, boundaries, intended outcome, completion criteria, and core tasks. Keep the plan at the level of main work; the future project's orchestrator may add tasks and checks when implementation reveals new requirements or risks.

Record the agreed current complexity level, short rationale, and date for the `Project complexity` section of `plan/plan.md`. Leave the preliminary estimate in `planning/01-idea.md`. Use the level to inform how finely to break down work, without fixing a count of scopes or executors.

Save the confirmed `execution_profile` and any agreed execution overrides in `planning/settings.yaml`. Record the profile choice and its rationale in the stage result for `plan/plan.md`, and record changes to earlier settings in `planning/progress.md`. Leave project model selection in `inherit` mode unless the user configures it; persist any approved policy in project settings.

Record a project-specific verification strategy, including important existing behavior or interfaces that may warrant regression checks later. Every scope must verify its own criteria and the criteria of affected tasks, using appropriate automated or manual checks. The future project's orchestrator will choose any extra regression coverage based on the impact of the actual change.

Make the plan proportionate to the chosen profile: record the kinds and depth of verification, when to review independently, and how applicable final product acceptance will be verified. Create a final acceptance task when applicable; create separate review tasks only when justified by the profile or risk. Include accessibility and responsive behavior in the relevant UI task criteria and checks. Use the browser or end-to-end strategy agreed at stage 5 when applicable, reusing the harness in `solution/`. If interfaces or temporary assets would unblock parallel UI work, plan to agree on them before dispatch.

### Task key and IDs

Propose a 3–5 letter uppercase project key from the confirmed English project name and get user confirmation. Allocate project-wide sequential IDs (`MYAP-1`, `MYAP-2`), each new number one greater than the largest already allocated; never reuse a number. Subtasks use suffixes (`MYAP-12.1`). Check the working stage result and `planning/progress.md` for IDs already allocated before assigning new ones; `plan/plan.md` is created during final assembly. The confirmed key is recorded in the future package's `AGENTS.md` and in the header of `plan/plan.md`. The area is recorded in the task and plan, not encoded in the ID.

### Task fields

Each task must have a goal, dependencies, `Done when` criteria, and checks. Add an optional parent link and put agreed task-level approaches in `Notes`. Record area-level approaches under `Recommended implementation direction` in the area context and project-wide practices or architectural choices in the architecture decisions. The orchestrator assigns executors to scopes during implementation. Task status lives only in `plan/plan.md`.

### Task layout

In the final package, start with one `tasks.md` per area. Split into task-card files if the area exceeds about 10 tasks, its task file exceeds about 300 lines, or cards are notably detailed. If split, keep an ID/title/link index in `tasks.md`. `plan/plan.md` owns the single status for each task and lists IDs, titles, areas, dependencies, and brief notes without duplicating task cards.

## Completion criteria

Every major area has a clear purpose and outcome, completion criteria, and recommended core tasks. Dependencies and possible parallel work are explicit. The user confirms the baseline, current complexity estimate, execution profile and rationale, and verification strategy, understanding that the plan can be extended during implementation.

## Save to

Save to `planning/06-areas-and-tasks.md`; update `planning/progress.md`.
