# Implementation Plan — {{PROJECT_NAME}}

Project key: `{{PROJECT_KEY}}`

- created_with_version: `{{CREATED_WITH_VERSION}}`
- last_compatible_version: `{{LAST_COMPATIBLE_VERSION}}`

## Version compatibility

Record the review result and date when compatibility is checked. Keep a short result even when detailed planning materials are omitted. Never lower the last compatible version.

## Project complexity

- Level: {{COMPLEXITY_LEVEL}}
- Rationale: {{COMPLEXITY_RATIONALE}}
- Assessed on: {{ASSESSMENT_DATE}}

On reassessment, update these fields and add an entry under `Reassessment history` with the resulting level, reason, and date, even if the level stays the same.

### Reassessment history

{{DATED_REASSESSMENTS_OR_NONE}}

## Execution profile

- Profile: {{CONFIRMED_EXECUTION_PROFILE}}
- Rationale: {{PROFILE_RATIONALE}}

See [the profile descriptions](./execution-profiles.md), [effective execution settings](./execution-settings.yaml), and the [quick-changes queue](./quick-changes.md). At start or resume, the orchestrator reads only the selected profile's description and reconciles the queue before dispatch or final acceptance.

## Continuation point

{{CURRENT_STATE_AND_NEXT_ACTION}}

The orchestrator updates this after each scope review. Note the next action, pending decisions or assignments, and links to any reports needed to resume.

## Verification strategy

{{PROFILE_ALIGNED_TASK_SCOPE_INTEGRATION_AND_REGRESSION_CHECKS}}

{{APPLICABLE_REVIEW_ACCEPTANCE_AND_UI_E2E_STRATEGY}}

## Task status

Only the orchestrator maintains task status, and only in this table. Use: `not started`, `in progress`, `blocked`, `done`, or `deferred`. Before dispatch, list the active scope ID and executor in `Note` for every task in the scope. Keep all active assignments visible and update or clear them after review.

| ID | Title | Area | Depends on | Status | Note |
| --- | --- | --- | --- | --- | --- |
| {{PROJECT_KEY}}-1 | {{TASK_TITLE}} | {{AREA_NAME}} | none | not started | |

## Suggested order

{{OPTIONAL_INITIAL_ORDER_OR_REMOVE_SECTION}}
