# Planning Changes to an Existing Project

Support projects created by Planning Assistant. Verify the project package and its explicit version metadata first. For arbitrary projects, explain the current boundary and offer to plan a new package only if the user chooses that route.

Read the relevant context, design, architecture, plan and active scope reports within the selected project's authorized location. Use [Grill with Docs](../base-skills/grill-with-docs/SKILL.md) to clarify intent, missing details, affected requirements, design, data and areas. Assess impact and recommend separate planning for very large changes; the user decides. Obtain user permission before reading files in a delivered package's optional `planning/` folder.

Store working material in `planning/changes/<change-id>/` within the project. Record the request, decisions, affected documents, proposed tasks and next action. Update agreed documents and the plan only after confirmation. Preserve completed task history and add linked tasks for new work. Reopen a task only when its original criteria no longer hold.

The orchestrator accepts the agreed plan, assigns scopes, and owns task statuses. Pause new executor dispatch from the start of the interview until the user confirms the change and documents and plan are updated. Existing executors may finish their assignments. Review their reports against the new decisions. Stop affected work when the user explicitly requests it. If the change is cancelled, keep the previous plan.
