# Planning Assistant Process Glossary

Canonical terms for the planning assistant's process and its two packages. Russian dialogue correspondences are in [`glossary.ru.md`](./glossary.ru.md).

## Roles

### Implementation agent
An agent that receives the **future project package**, develops the project, updates task statuses, and reports where results are located.

**Not to be confused with:** Planning assistant, Subagent.

### Model
An AI model. The term alone does not indicate a specific role or place of use.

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

### Planning stage
A step in the planning assistant's interview route. It ends when its in-scope result is agreed with the user.

### Reopen
Return a done task or planning stage to active work because its agreed result no longer holds. Reopening does not create a new task or stage.

### Task
A unit of work in a future project package that belongs to one area and has a task status, dependencies, completion criteria, and checks.

### Task status
The state of a task: `not started`, `in progress`, `blocked`, `done`, or `deferred`.

**Not to be confused with:** Planning stage status: `not started`, `in progress`, `blocked`, `done`, or `skipped`.
