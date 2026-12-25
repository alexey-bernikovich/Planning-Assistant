# Assessing Project Complexity

Project complexity is a qualitative estimate of the work needed to implement the agreed project. Integration work, dependencies, and coordination matter because they can increase that work. Choose a level and explain the main reasons in a few sentences. Do not score individual features or convert the level into hours.

| Level | Qualitative guide |
| --- | --- |
| `low` | A small, well-bounded result with few moving parts, little integration, and straightforward checks. |
| `medium` | Several related parts or a meaningful integration, with dependencies and coordination that can be handled within a few clear boundaries. |
| `high` | Substantial work across several areas, with important integrations, dependencies, or operational requirements that need deliberate coordination and verification. |
| `very high` | Extensive work whose areas, external dependencies, or integrations are tightly coupled or difficult to coordinate and verify across the whole project. |

## When to estimate

1. At the idea stage, estimate from the apparent boundary and describe uncertainty. Save the preliminary level and rationale in `planning/01-idea.md`.
2. During task planning, refine the estimate using the stack, technologies, and interactions now understood. If a choice is deferred, state the assumptions. Save the confirmed level, rationale, and date in the task-planning result; carry them into `Project complexity` in `plan/plan.md` during final assembly.

Use the estimate to guide scope size and coordination. Simpler work can stay in larger, related scopes with fewer handoffs; more complex work tends to benefit from smaller assignments with clearer boundaries. The actual tasks, dependencies, results, and file or contract conflicts determine the scopes, not a fixed number of scopes or executors per level.

## Choosing an execution profile

At stage 6, consider the complexity estimate together with the cost of a mistake: who would be affected, how far failure could spread, and how hard it would be to detect or reverse. Use a short qualitative rationale rather than a score or a mapping from complexity levels to profiles.

- For straightforward, low-consequence work, consider `Ultra Compact` when the user is comfortable with direct implementation and no independent review. Consider `Compact` when delegation or optional independent review is useful but parallel work is not. Explain both if both fit and let the user choose.
- For work needing coordinated delegation, integration checks, or focused independent review, consider `Standard`.
- For high-consequence or hard-to-verify work with broad risks or tight interactions, consider `Strict` and explain where its extra verification and reviews pay off.
- If a costly failure is confined to one area, strengthen the checks and review for that area. One local risk does not automatically require `Strict` for the entire project.

The user confirms the profile. Reassessing complexity can prompt a recommendation, but never changes the previously selected profile without the user's agreement.

## When to reassess during implementation

The orchestrator reassesses after discussion with the user when the agreed scale changes: added functionality or work, a new area, a major integration, a stack change, or a substantial reduction in scope. If it is unclear whether a change affects the scale, clarify it with the user before deciding whether to reassess. Update the current estimate in `Project complexity` in `plan/plan.md` and record each reassessment with its resulting level, reason, and date, even if the level stays the same. Executors may flag a mismatch in a scope report; the orchestrator owns the estimate. Routine changes do not require reassessment.
