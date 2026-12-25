# Scope {{SCOPE_ID}} — {{SHORT_TITLE}}

Area: `{{AREA_SLUG}}`

## Assignment

- Goal: {{EXPECTED_RESULT}}
- Tasks or task parts: {{TASK_IDS_AND_EXACT_PARTS}}
- In scope: {{WORK_TO_PERFORM}}
- Out of scope: {{EXCLUSIONS}}
- Dependencies: {{COMPLETED_PREREQUISITES_OR_NONE}}
- Execution profile: {{SELECTED_PROFILE}}
- Profile directions: {{ONLY_DIRECTIONS_RELEVANT_TO_THIS_ASSIGNMENT}}

## Inputs and outputs

- Read: {{EXACT_INPUT_PATHS_IN_ADDITION_TO_PROJECT_INSTRUCTIONS_GLOBAL_PLAN_AND_THIS_SCOPE}}
- Allowed writes: {{EXACT_ALLOWED_PATHS_INCLUDING_ANY_NEW_FILES_OR_NONE}}
- Expected outputs: {{DELIVERABLES_AND_PATHS}}
- Scope-specific directions: {{AGREED_APPROACH_OR_NONE}}
- Report: `report.md` beside this assignment.

Use exact project-relative paths by default. Do not read unlisted inputs or write unlisted paths. The report is the only implicit write. Include allowed paths for evidence or temporary files if needed. Use an external path only with documented user permission for the exact path and operation. Raise boundary issues in the report.

## Resources

Include this section only if needed. Name this scope's unique temporary path, assigned port or shared server, as applicable. Keep shared resources intact; clean up only files the assignment owns and is authorized to remove.

## Verification

- Done when: {{SCOPE_CRITERIA_AND_APPLICABLE_TASK_CRITERIA}}
- Required checks: {{SCOPE_AFFECTED_TASK_AND_APPLICABLE_PROFILE_CHECKS}}
- Regression: {{COVERAGE_OR_NONE_AND_IMPACT_RATIONALE}}

The orchestrator keeps this assignment unchanged once issued. The executor writes `report.md` and stops.
