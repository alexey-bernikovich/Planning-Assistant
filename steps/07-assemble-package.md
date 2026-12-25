# Final Stage — Review and Assemble the Future Project Package

## Goal

Turn the confirmed stage results into a compact, coherent package that a person and an unfamiliar model can use.

## Questions

Use the interview protocol in [Grill with Docs](../base-skills/grill-with-docs/SKILL.md) within this stage's boundaries.

Confirm with the user any remaining inconsistency, unresolved item, or proposed area-by-area change to the task-file layout (one `tasks.md` or separate cards). Confirm that the package name and destination are acceptable; if the output destination is unavailable or the target folder already exists, stop and ask for another location or name before creating anything.

## What to record

Record the final package contents assembled from the confirmed stage results, the chosen area-by-area task-file layout, the copied base skills, and the final package path. Confirm that the current complexity estimate, profile and rationale, and verification strategy are ready to transfer to `plan/plan.md`. If an older unfinished project lacks any of these, complete and confirm the missing part of the corresponding stage result before assembly; revisit later results only if they are affected.

## Assembly

Carry the explicit version metadata into `plan/plan.md`. Transfer agreed design to `design/design.md` when applicable. Always transfer retained user references and their index to `references/project/`. When enabled, create `knowledge/index.md` and transfer agreed knowledge materials. These folders are independent of the optional copy of `planning/`. Preserve a short compatibility review result when one exists, even if detailed planning materials are omitted.

1. Read confirmed stage-result files and project settings, not the whole dialogue. Check the preliminary and current assessments against the [project complexity guide](../references/project-complexity.md); carry forward the current assessment without replacing the preliminary one in `planning/01-idea.md`.
2. Populate the relevant files from `templates/project/`. Keep the root README short and state the same canonical English project name used by the folder.
3. Build `AGENTS.md` from the project template. Preserve its operating rules for orchestrators and executors and tailor its navigation to the files that exist.
4. Create the agreed areas and task files. In `plan/plan.md`, link the task cards and record dependencies and statuses, the confirmed current complexity level/rationale/date, the confirmed execution profile and rationale, and the verification strategy. Initialize `Continuation point` with the starting state and first ready work or any obstacle to starting. Leave active assignment notes empty until dispatch. Copy `templates/project/execution-profiles.md` and `templates/project/quick-changes.md` to `plan/`. Populate `plan/execution-settings.yaml` from its project template with the effective execution defaults or overrides and project model policy from `planning/settings.yaml`. Include all three files regardless of `keep_planning_folder` and keep their links in the plan and project instructions.
5. Copy `templates/project/scope.md` and `templates/project/report.md` as reusable templates to `templates/scope.md` and `templates/report.md` in the final package. The orchestrator creates `areas/<area>/scopes/<NNN>-<slug>/` folders when preparing real assignments; do not create placeholder assignments or reports. Copy `references/project-complexity.md` to the same relative path in the package so the orchestrator can use it independently.
6. Create `solution/` as the working project root. Do not initialize a Git repository and keep the plan, areas, scopes, and reports outside it. Leave the repository field empty or mark it as not created if no address was supplied. Any project-specific build/run instructions belong inside `solution/` when needed.
7. Copy every skill directory from `base-skills/` into `skills/` in the final package. Do not copy the assistant's own `skills/planning-assistant/` adapter. Verify each copied directory has a `SKILL.md`.
8. Copy the `planning/` folder into the final package only if this project's `keep_planning_folder` is true.

## Final check

- Check consistency with confirmed decisions, links and folder references, task IDs and dependencies, required task fields, completion criteria and checks, open assumptions and risks, English file content, and the navigation route.
- Check that the plan contains current complexity, verification recommendations, and a useful continuation point; task statuses appear only in the global table and no task card has an `Executor` field.
- Check that the confirmed profile matches the planning settings and that the task plan, scope sizing and concurrency guidance, verification, reviews, and applicable UI/end-to-end strategy are proportionate to that profile and project risks. Verify that the execution settings, profile descriptions and initially empty quick-changes queue are present and linked even when `planning/` is omitted. The final package check does not replace acceptance of the implemented product.
- Check that the parallel maximum and visual checkpoint are positive integers, the quick-changes switch is a boolean, and any configured model assignment is approved for its category. Resolve invalid or missing choices with the user rather than guessing an override.
- Verify that the scope and report templates and complexity guide are present, `solution/` has no Git repository or planning files, and the base skills were copied and listed in the handoff. Check that `planning/` was copied only if requested by the project settings.
- Present any area-by-area choice to keep tasks in one file or split them. If the output destination is unavailable, stop and ask for another. If the target already exists, do not overwrite; offer another English name or location.

## Completion criteria

The user can open the package and understand the project's purpose, what the implementation agent should do, how to begin, and where to find relevant detail. Give a concise handoff stating what is ready, where to start, and unresolved items. End planning; do not move into implementation.

## Save to

Save the confirmed stage result to `planning/07-assemble-package.md` in the working folder. Record the final output path and `done` status in `planning/progress.md`.
