# Compatibility Review

Read the root `VERSION` and the project's explicit version fields from `planning/progress.md` or `plan/plan.md`. Keep `created_with_version` unchanged. Use `unknown` when an explicit value is absent. Compare `last_compatible_version` with the running version at startup. If equal, continue normally. If different or unknown, inspect the relevant project materials against the current contract and `CHANGELOG.md`.

If the project records a newer version, warn clearly and recommend that version or a newer compatible one. The user may choose to continue. Never lower `last_compatible_version`. If review cannot establish compatibility, keep the existing value and record the open issues.

Technical changes that preserve meaning may be made with a report. Discuss substantive changes with the user using Grill with Docs. Do not change project code during review. Record affected stages for reopening and obtain confirmation of changed results.

For unfinished planning, review the settings, progress and affected stage results before resuming. For an assembled or implemented project, review the plan, context, design, architecture and relevant area files. Assess whether newly introduced stages apply and describe the existing design when useful. Preserve completed task history and send any agreed implementation changes to the orchestrator through change planning.

When reviewing a project without execution profiles, keep established project settings and existing assignments. In unfinished planning, fill missing execution settings from the shared defaults and return only the affected part of stage 6 for profile confirmation. In a delivered package, discuss adoption before changing how work is run; populate the profile, rationale and execution files only as agreed. Do not require the original `planning/` folder, retroactively apply new scope rules to issued assignments, or overwrite an existing queue or approved model policy.

For unfinished review, use the [review progress template](../templates/planning/compatibility-progress.md) and keep `planning/compatibility/<version>/progress.md` with source and target versions, status, reviewed materials, incompatibilities, decisions, reopened stages, and next action. Preserve unfinished review even when `keep_planning_folder` is false. On success, update the main documents and advance `last_compatible_version` only if it is newer. Always keep a short result; detailed completed review follows `keep_planning_folder`.
