# Planning Assistant Process Glossary

Canonical terms for the planning assistant's process and its two packages. Russian dialogue correspondences are in [`glossary.ru.md`](./glossary.ru.md).

## Roles

### Executor
An implementation role, usually a subagent or an agent in a separate chat, that performs one assigned **scope**, runs its checks, writes the **scope report**, and stops. The executor raises questions through the **orchestrator** and does not change task statuses.

### Implementation agent
An agent that implements a **future project package**. The **execution profile** determines which work the **orchestrator** handles directly and which work **executors** perform.

**Not to be confused with:** Planning assistant, Subagent.

### Model
An AI model. The term alone does not indicate a specific role or place of use.

### Orchestrator
The implementation role that owns the plan, coordinates work according to the **execution profile**, and reviews results. Only the orchestrator dispatches **executors**, changes task statuses during implementation, and asks the user questions.

### Planning assistant
The assistant that discusses a project idea with the user, runs the planning stages, creates the **future project package**, and finishes once that package is ready.

**Not to be confused with:** Implementation agent.

### Subagent
Any agent to which another agent delegates a distinct part of work. It is not tied to the implementation agent.

## Packages

### Future project package
A folder with context, decisions, and a plan that the planning assistant creates for later work by an implementation agent.

**Not to be confused with:** Planning assistant package.

### Planning assistant package
The planning assistant's instructions, settings, rules, and skills.

**Not to be confused with:** Future project package.

## Planning and work

### Area
A part of a project with its own responsibility, clear inputs and outputs, and enough context to be planned or delegated separately. An area groups related tasks.

**Avoid:** Module, when a more precise area name is available.

### Execution profile
A user-confirmed approach to delegation, scope sizing, verification, and independent review for a **future project package**.

### Planning stage
A step in the planning assistant's interview route. It ends when its in-scope result is agreed with the user.

### Project complexity
A qualitative estimate of implementation work (`low`, `medium`, `high`, or `very high`) with a short rationale. The preliminary estimate is recorded in `planning/01-idea.md`; the current estimate is kept in `plan/plan.md` and guides scope size and coordination.

### Quick changes
A persistent queue of small changes awaiting promotion into regular **tasks** and **scopes**.

### Reopen
Return a done task or planning stage to active work because its agreed result no longer holds. Reopening does not create a new task or stage.

### Scope
A bounded assignment within a single **area**, covering related **tasks** or a defined part of a large task. It is handled by one **executor** or directly by the **orchestrator** when the **execution profile** allows it.

### Scope assignment
The `scope.md` file written by the **orchestrator** with the work boundary, context, outputs, and checks. It remains unchanged once issued.

### Scope report
The record of the **scope** outcome (`ready`, `partial`, or `blocked`), completed work, verification, and a recommended next step, written by the agent who performed the work. A scope status is distinct from a **task status**.

### Solution
The `solution/` folder in the **future project package**, holding the complete project working tree for future publication: project files, sources, tests, settings, build outputs, and product or development documentation. No Git repository is created at this stage. Planning materials, scope assignments, and reports live outside it.

### Task
A unit of work in a future project package that belongs to one area and has a task status, dependencies, completion criteria, and checks.

### Task status
The state of a task: `not started`, `in progress`, `blocked`, `done`, or `deferred`. Task statuses live only in `plan/plan.md`; during implementation the **orchestrator** owns them.

**Not to be confused with:** Planning stage status: `not started`, `in progress`, `blocked`, `done`, or `skipped`.


## Compatibility and project material

### Created with version
The explicit Planning Assistant version that created a project. The value is immutable; use `unknown` if no explicit version exists.

### Last compatible version
The highest Planning Assistant version with a successfully reviewed compatible project contract. Never lower the value.

### Compatibility review
A review of project materials against the running assistant's contract. It may be resumed from `planning/compatibility/<version>/progress.md`.

### Design stage
The stage between scenarios and architecture that describes applicable interaction flows, interfaces, states, style and accessibility.

### Project references
User-supplied files and links retained in `references/project/` with an index describing their origin and purpose.

### Project knowledge
Optional, curated project material with source, version, date and applicability recorded in `knowledge/index.md`.

### Change planning
The process of agreeing changes to a project created by Planning Assistant, using `planning/changes/<change-id>/` and transferring the confirmed plan to the orchestrator.
