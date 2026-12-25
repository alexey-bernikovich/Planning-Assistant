# Scope Report — {{SCOPE_ID}}

- Scope status: {{READY_PARTIAL_OR_BLOCKED}}
- Executor and date: {{EXECUTOR_AND_DATE}}

Use `ready` when the assigned work meets its criteria, `partial` when it is incomplete without a blocker, and `blocked` when an obstacle prevents continuing the assignment. These values describe the scope, not the tasks in the global plan.

## Result

- Work completed: {{TASK_IDS_AND_COMPLETED_PARTS}}
- Changes: {{LINKS_TO_FILES_OR_COMMIT_IF_APPLICABLE}}
- Remaining work: {{UNFINISHED_PARTS_OR_NONE}}

## Checks

- Scope and affected task checks: {{CHECKS_RUN_AND_RESULTS}}
- Regression: {{CHECKS_RUN_AND_RESULTS_OR_NOT_REQUESTED}}
- Gaps: {{CHECKS_NOT_RUN_AND_REASON_OR_NONE}}

Match the detail to the profile directions in `scope.md`; there is no line limit. Store detailed logs and screenshots in authorized paths under `evidence/` beside this report and link them here.

## Notes for the orchestrator

- Remarks: {{IMPACT_DEVIATIONS_AND_REASON_OR_COMPLEXITY_MISMATCH}}
- Blockers and questions: {{OBSTACLE_OR_DECISION_NEEDED_OR_NONE}}
- Proposed next step: {{RECOMMENDATION_AND_OPTIONAL_TASK_STATUS}}

### Boundary request

Include this block only when work requires access outside the assignment's boundaries. Do not perform the operation while awaiting a decision.

- Exact path(s): {{PATHS}}
- Operation: {{READ_WRITE_OR_LIST}}
- Reason: {{WHY_ACCESS_IS_NEEDED}}
- Affected criterion: {{SCOPE_OR_TASK_CRITERION}}
- Safer alternative: {{IN_BOUNDS_OPTION_OR_NONE}}

Leave permissions, follow-up, and task status to the orchestrator.
