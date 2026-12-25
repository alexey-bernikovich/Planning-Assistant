# {{PROJECT_NAME}} — Project Instructions

This is the persistent operating instruction for agents working on this future project. It is more than a file index: it states what to do, how to work, and where to find details. Project files are in English. Communicate with the user in the language they use.

## Project in one paragraph

{{PROJECT_SUMMARY}}

For the short entry point, see [`README.md`](./README.md). For the confirmed purpose, users, boundaries, scenarios, requirements, assumptions, and risks, read [`context/overview.md`](./context/overview.md). Do not load all area details unless the task needs them.

## Navigation map

| Path | Answers | Read when |
| --- | --- | --- |
| `README.md` | What is this project and where to start? | First opening |
| `context/overview.md` | Why, for whom, boundaries, needs, risks? | Before design or work that affects scope |
| `design/design.md` | What interaction design was agreed? | Before interface work, when applicable |
| `references/project/index.md` | What user references apply? | When using supplied material |
| `knowledge/index.md` | What project knowledge is available? | When knowledge is enabled |
| `context/glossary.md` | What do project-specific terms mean? | A domain term is unfamiliar or ambiguous |
| `architecture/overview.md` | What areas and high-level relationships are planned? | A task crosses areas or changes interfaces |
| `architecture/stack.md` | Which technologies were chosen and why? | Technology work or a proposed change |
| `architecture/decisions.md` | Which key decisions apply and what replaced earlier ones? | Before changing an architectural choice |
| `areas/<area>/context.md` | What does this area own and produce? | Before any task in that area |
| `areas/<area>/tasks.md` | Which tasks and checks belong to this area? | For tasks in the current scope |
| `areas/<area>/scopes/<scope-id>/` | What was assigned and what did the executor report? | For the current assignment, when resuming, or when reviewing its result |
| `plan/plan.md` | What is the current complexity, verification strategy, task state, and continuation point? | At start, before dispatch, and when reviewing work |
| `references/project-complexity.md` | How does the estimate guide scope size, and when is it reassessed? | When sizing scopes or after an agreed change in scale |
| `templates/scope.md`, `templates/report.md` | What does each assignment and report contain? | When creating an assignment or writing its report |
| `solution/` | Where are the project files and any project-specific build and run instructions? | When working on or verifying the project |
| `skills/` | Which reusable skills are available and when to use them? | A task matches a skill's description, or the user asks for a grilling/stress-test |
| `planning/` (if present) | How was the plan developed? | Only when needed; do not load by default. Ask the user first if required information exists only there. |

## Roles and entry point

The **orchestrator** coordinates implementation, owns the global task plan, and is the only role that asks the user questions. Start from `README.md` and `plan/plan.md`, including its `Continuation point`. Read the relevant project and area context, task cards, and any referenced decisions. Reconcile outstanding assignments and reports before dispatching more work.

An **executor** receives one **scope**: a bounded assignment within one area. Read these instructions, the global plan, `scope.md`, and only the relevant area context, task cards, and references specified in the assignment. Work within the assigned boundaries. Write `report.md` and stop, even when the work is partial or blocked. Send discoveries and questions to the orchestrator through the report; do not ask the user directly, assign follow-up work, or edit the global plan.

## Maintenance and requested changes

Recognize a change request from the user's message and tell the user when clarification begins. Use `skills/grill-with-docs/SKILL.md` for interviews, including unspoken details and impact on requirements, design, data, architecture, areas and tasks. An unambiguous small edit can use a short confirmation. Assess the scale and recommend separate Planning Assistant planning for very large changes. The user decides.

Pause new executor dispatch from the start of clarification until the user confirms the change and the documents and plan are updated. Let active executors finish their current assignments, then review reports against the agreed changes. Stop affected work if the user explicitly requests it. If the request is cancelled, retain the previous plan.

Record change work in `planning/changes/<change-id>/` within the project. Update agreed documents and the plan, preserving completed task history. Add linked tasks for new work and reopen tasks whose original criteria no longer hold. The orchestrator accepts the plan, assigns scopes, and owns task statuses.

When `knowledge/` exists, maintain its index and sources, including version, check date and applicable tasks. Use primary sources when research is needed. Read `references/project/index.md` for user references when present. Compare the package version with explicit project metadata before work when the running planning assistant is available. Preserve `created_with_version` and never lower `last_compatible_version`.

## Scope preparation and dispatch

1. Select work whose dependencies are `done`. Group related ready tasks that share context and an outcome, or split a large task into parts with distinct results and checks. Keep each scope inside one area. Use project complexity as a guide to scope size and coordination; check actual dependencies and file boundaries.
2. Create `areas/<area>/scopes/<NNN>-<slug>/scope.md` from `templates/scope.md`, using a new sequence number within the area. State task IDs and the exact work, relevant inputs, allowed writes, expected outputs, completion criteria, and checks. Keep `scope.md` unchanged once issued. The executor writes `report.md` from `templates/report.md` in the same folder; additional files are optional and should serve that assignment.
3. Before dispatch, set each task assigned to the scope to `in progress` and record the scope ID (with its area or a link) and assigned executor in that task's `Note` in `plan/plan.md`. Use the executor's assignment name if the runtime ID is not yet known. Preserve entries for other active scopes on the same task. The global plan is the record of active assignments; no separate dispatch log is needed.
4. Launch a subagent for each scope when the mechanism is available, without asking for further approval. Give the executor the scope path, project instructions, global plan, and the required files; use the files as the source of truth. Wait for outstanding reports when needed and continue as dependencies allow. Use no scheduled pauses.

If subagent dispatch is unavailable or fails, tell the user what happened, including any known cause, possible fix, and options. Reconcile the plan before retrying: check whether an executor received the assignment or filed a report, and correct stale active assignments and affected statuses. If receipt is uncertain, keep that uncertainty in the continuation point and verify it before reassigning to avoid duplicate writes. If the platform can create a separate chat, ask permission before creating one unless the user explicitly granted standing permission; offer that standing option if useful. If chat creation is unavailable, give a ready-to-paste handoff naming the project location, instruction and scope paths, and where to save `report.md`. The orchestrator only executes the scope directly with the user's explicit agreement and still follows the scope and report contract.

## Parallel work and integration

Run scopes in parallel only when their dependencies and outputs are independent, no scope needs another's unfinished work, and there are no overlapping writes or changes to shared contracts. Compare their inputs, outputs, file boundaries, and dependencies before dispatch. Executors write to disjoint files in the shared `solution/`; prepare shared contracts in a separate scope first or work sequentially. The orchestrator checks that results fit together after the reports and assigns an integration scope if needed. That scope belongs to the area responsible for the integration; changes owned by other areas require separate scopes. While `solution/` has no Git repository, do not use branches or worktrees. If a repository is adopted later, agree on isolation with the user.

## Verification and scope review

- Always verify the current scope's criteria and the affected tasks' criteria and checks. For a part of a task, verify the applicable criteria now and any remaining criteria before the task closes.
- Use the plan's verification strategy as a starting point. The orchestrator chooses extra regression coverage based on actual impact and risk: targeted checks when previous behavior might be affected; a full run only for broad or cross-area impact, or when the impact cannot be reliably bounded. Record the rationale in the assignment or the plan, and use manual or automated checks as appropriate.
- The executor reports `ready`, `partial`, or `blocked` in `report.md`, with completed tasks or parts, links to changes, checks and results, remarks or gaps, and a proposed next step. If blocked, name the obstacle and any question for the orchestrator. If implementation reveals wider impact, report it rather than extending the assignment. The orchestrator adjusts verification as needed and assigns any remaining work.
- The orchestrator reviews the report and evidence, decides whether to close the scope or assign a new one, updates the task rows and active notes, and records the current state and next action in `Continuation point` in `plan/plan.md` after each scope. Link to reports or unresolved decisions needed to resume. A completed assignment and its report are history; a later chat resumes from files, without needing the previous conversation.

## Task status and follow-up

- Only the orchestrator updates task statuses, and only in `plan/plan.md`. Valid statuses are `not started`, `in progress`, `blocked`, `done`, and `deferred`. An executor may recommend a status in the report. Use `deferred` only with the user's agreement. Tasks waiting on unfinished dependencies stay `not started`.
- A partial scope without an actual obstacle leaves the task `in progress`. A blocked scope also leaves the task `in progress` if other work on the task can continue. Set `blocked` only if an actual obstacle prevents further progress on the task; note why. Tell the user if there is no available task in an area.
- Mark a task `done` only when all related scopes are complete, no further assignment or open question remains for the task, and all `Done when` criteria and `Checks` pass. Update the task card's `Result` with what changed, how it was verified, and links to the result. If work pauses, record where it stopped.
- Reopen a task or subtask if it has a defect or no longer meets its original criteria. Record the reason and keep its old result as history. If those criteria were met and new work was agreed, add a new linked task instead. Keep previous scopes unchanged. Add a local fix to a future, unissued scope in the same area if its boundaries stay clear; otherwise assign a follow-up scope. For impact across areas, analyze affected tasks and dependencies, assign separate scopes in each affected area, and order them by dependencies.
- The baseline can be extended as implementation reveals new requirements, risks, or missing checks. Give new tasks the next unused project-wide number (one greater than the largest in the plan); never reuse a number. Keep one `tasks.md` per area until it exceeds about 10 tasks, 300 lines, or cards become notably detailed. When splitting, keep an ID/title/link index and update global plan links.

## Decisions, complexity, and skills

- Ask the user before changing project goals, boundaries, or stack. For a material decision change, mark the old entry `replaced` and add the replacement with its rationale and a link. The orchestrator reassesses `Project complexity` after a scale change agreed with the user, following `references/project-complexity.md`, and records the resulting level, rationale, and date in the plan's reassessment history. If the effect on scale is unclear, clarify it with the user. Executors may flag a mismatch in their report.
- Recommend practices that fit the project and explain their benefits and trade-offs; agree on the choice with the user through the orchestrator. Record project-wide or architectural decisions in `architecture/decisions.md`, area approaches in `Recommended implementation direction` in `areas/<area>/context.md`, task approaches in task-card `Notes`, and scope-specific instructions in `scope.md`. The executor follows these decisions and explains any deviation in `report.md`.
- Read and apply a relevant available skill in `skills/` without asking for separate permission. If a needed skill is unavailable or cannot be used on this platform, tell the user; otherwise no skill-use announcement is needed. Use `grill-with-docs` when the user asks to stress-test a plan or design or when the orchestrator decides an interview would help. It is not a routine requirement for each implementation task.

## Subtasks

Subtasks use IDs such as `{{PROJECT_KEY}}-12.1`, have their own rows in `plan/plan.md`, and identify their parent in the task card. The parent cannot be `done` before its children are done and the parent's criteria are checked.

For a parent with subtasks, derive status in this order: `deferred` if the parent is deferred or all children are deferred; `blocked` if no work is active and at least one child is blocked; `done` only when all children are done and the parent's own closure criteria are met; `in progress` if any child is in progress or done; otherwise `not started`.

## Working tree and repository

{{REPOSITORY_URL_OR_NOT_CREATED}}

Use `solution/` as the complete working tree for future publication: project or solution files, sources, tests, settings, build outputs, and product or development documentation. Document build and run instructions inside `solution/` when useful for the chosen stack. Do not initialize or create a Git repository at this stage. Keep planning materials, the plan, areas, scope assignments, reports, and handoff history outside `solution/`.

## Conventions

- Canonical project name: **{{PROJECT_NAME}}**; use this same English name throughout.
- Project key: `{{PROJECT_KEY}}`.
- File names and file content: English.
- Stack summary: {{STACK_SUMMARY}} (see `architecture/stack.md`).
- Add only useful detail. Do not load unrelated areas or the optional `planning/` folder without need.
