# Execution Profiles

The confirmed profile is in `plan/plan.md`. The orchestrator reads only its matching section below, and includes only its name and relevant directions and checks in each `scope.md`. Every profile retains task checks and applicable final product acceptance. Verification depth follows the project's needs and risks; no profile prescribes a test count.

## Ultra Compact

The orchestrator implements and verifies the work directly, maintaining the task plan and recording scope and task results. Group straightforward work where it is easier to verify together. Run the agreed task checks, any targeted checks needed for the impact, and applicable final acceptance. There are no subagents and no independent review; make that consequence clear to the user.

## Compact

The orchestrator dispatches work and reviews the results. Run at most one active subagent at a time, including any reviewer. Different executors may work in sequence, and a separate independent reviewer may run after execution. Keep analysis and assignments focused on the agreed outcomes, main dependencies, and task checks. Add targeted regression checks where an actual change warrants them.

## Standard

Dispatch subagents within the project's parallelism setting and the actual constraints of the work. Analyze requirements, dependencies, and key risks in more detail than in the compact profiles. Use ordinary scopes for related tasks within each area. Run task checks plus relevant integration and regression checks. Plan an independent review at the end and targeted independent reviews for riskier changes. The configured quick-changes path is available.

## Strict

Dispatch subagents within the same project parallelism setting as Standard; use fewer when dependencies or risk warrant it. Trace requirements through tasks, completion criteria, and checks. Systematically examine relevant assumptions, alternatives, edge and failure cases, and interactions between areas. Prefer smaller, independently verifiable scopes without artificial splits. Run and document all applicable checks, including negative and boundary cases and, where relevant, security, performance, and accessibility. Arrange independent review after each area and a final integration review when applicable. The configured quick-changes path is available; its own low-risk conditions still apply.
