# Final Stage — Review and Assemble the Future Project Package

## Goal

Turn the confirmed stage results into a compact, coherent package that a person and an unfamiliar model can use.

## Questions

Confirm with the user any remaining inconsistency, unresolved item, or proposed area-by-area change to the task-file layout (one `tasks.md` or separate cards). Confirm that the package name and destination are acceptable; if the output destination is unavailable or the target folder already exists, stop and ask for another location or name before creating anything.

## What to record

Record the final package contents assembled from the confirmed stage results, the chosen area-by-area task-file layout, the copied base skills, and the final package path.

## Assembly

1. Read confirmed stage-result files and project settings, not the whole dialogue.
2. Populate the relevant files from `templates/project/`. Keep the root README short and state the same canonical English project name used by the folder.
3. Build a navigation-focused `AGENTS.md` that is also the future project's persistent operating instruction: tell the implementation agent what to do, how to work, and what to read for each kind of task.
4. Create only useful areas and detail files. Keep global dependencies in `plan/plan.md` and task status in that file only. Do not duplicate full task-card content in the global plan.
5. Include an empty repository field if no repository exists. The planning assistant does not create one. The future project's implementation agent may offer to create one through MCP if connected; otherwise ask the user to create it and provide the address.
6. Copy every skill directory from `base-skills/` into `skills/` in the final package. Do not copy the assistant's own `skills/planning-assistant/` adapter. Verify each copied directory has a `SKILL.md`.
7. Copy the `planning/` folder into the final package only if this project's `keep_planning_folder` is true.

## Final check

Check consistency with confirmed decisions, links and folder references, task IDs and dependencies, required task fields, completion criteria and checks, open assumptions/risks, English file content, the navigation route, and that the base skills were copied and listed in the handoff. Present any area-by-area choice to keep tasks in one file or split them. If the output destination is unavailable, stop and ask for another. If the target already exists, do not overwrite; offer another English name or location.

## Completion criteria

The user can open the package and understand the project's purpose, what the implementation agent should do, how to begin, and where to find relevant detail. Give a concise handoff stating what is ready, where to start, and unresolved items. End planning; do not move into implementation.

## Save to

Save the confirmed stage result to `planning/07-assemble-package.md` in the working folder. Record the final output path and `done` status in `planning/progress.md`.
