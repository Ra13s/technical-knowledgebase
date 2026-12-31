# Build a private coding-agent benchmark from historical merged PRs

## What it is / use when

When choosing a coding model, reasoning effort or harness for a real repository, reconstruct historical issues as private, executable tasks. This is different from open-ended defect discovery: the agent receives a goal but not the solution. Uber's December 16, 2026 engineering report describes UberBench, built from 1,075 reviewed merged PRs across Go (363), Java (416) and Python (296).

## Build the corpus

1. Select changes with reviewed intent and reproducible behavior. Record the pre-change base SHA and known-good merged patch; exclude ambiguous requirements, external-service dependencies and flaky tasks.
2. Rewrite the issue as an outcome, not a description of the merged implementation. If acceptance requires an externally visible API, state the necessary contract without leaking the solution. Preserve all relevant product constraints.
3. In a separate private evaluator store, extract or author fail-to-pass tests, restore existing regression tests, and pin the build/toolchain, dependencies, fixtures, and test commands. Run the hidden tests at base (must fail for the intended reason) and with the gold patch (must pass); reject invalid tasks.
4. Materialize a clean base snapshot without Git history, remotes, cached future artifacts or access to gold patches and hidden tests. Give the implementer only the goal, permitted tools and explicit budget. Run untrusted builds in a disposable sandbox without production credentials.
5. Freeze the candidate diff and SHA; evaluate in a separate clean environment using trusted tests and scripts. Keep the original suite intact. Separate fixture/infra failures from model failures, and report both.
6. Only after correctness gates pass, score maintainability, scope, error handling and test quality. Allow alternative correct implementations, not text similarity to the historical patch. Blind reviewers to model identity where possible.

Illustrative protected task record (not Uber's API):

~~~yaml
task_id: payments-017
base_sha: "<base>"
goal: "Reject duplicate payment requests without changing the existing API."
environment:
  image_digest: "sha256:<pinned-image>"
  dependency_lock_digest: "<hash>"
hidden:
  reference_patch: "oracle/payments-017.patch"
  fail_to_pass: "DuplicatePaymentContractTest"
  regression_command: "./mvnw -B verify"
gates:
  - build_and_lint
  - hidden_contract
  - no_existing_test_regression
  - protected_files_unchanged
  - reviewed_scope
budget: {wall_minutes: 30, api_usd: 10}
~~~

Do not put the hidden section into the agent prompt or its checkout. For Java, use a protected CI runner with Maven/Gradle and JaCoCo if changed-line coverage is useful. Pin the evaluator separately; ensure no privileged runner executes untrusted candidate scripts.

## Scoring and model routing

Uber combines binary correctness gates with quality scores. A transferable metric is:

~~~text
P = passing tasks / eligible tasks
Q = mean quality of passing tasks
S = P * Q
~~~

When no tasks pass, S = 0 and Q is undefined. Publish P, Q, S separately, plus costs including failures, wall time, repair burden, infrastructure errors and confidence intervals. Quality can use a calibrated rubric with multiple blind votes; record model-family bias and disagreements. Do not let a subjective reviewer overrule mandatory correctness checks.

Uber gates also limit changes to historical file/line scope and require 80% changed Go-line coverage. Treat exact historical scope as a benchmark-specific choice: for our corpus prefer protected-path restrictions and reviewed scope budgets; a legitimate alternative may need different files. Report the sensitivity of ranks to scope/coverage rules.

Compare models and effort settings on the same stratified tasks with repeated seeds and paired task bootstrap intervals. Keep a separate untouched holdout and use it only after selecting configurations. Choose a cost/quality Pareto frontier by task family, not a universal model winner.

## Evidence and limits

Uber reports that moving from developer worktrees to ephemeral Kubernetes jobs reduced a complete model run from roughly three days to under two hours, with at least 95% gate parity and under 2% infrastructure errors. Its Go composite confidence interval is about ±0.035; close leaderboard values should not drive expensive changes. In one effort sweep Opus 5.5 medium-to-max added 0.037 score at 6.8x cost. These are first-party measurements, not causal or portable guarantees. Historical PR selection, gold-test completeness, strict scope and judge preference can bias results. Private tasks reduce public leakage but do not prove absence from training data.

## Experiment

Build 24 historical tasks (8 backend, 8 frontend, 8 maintenance) and a separate 6-task holdout. Validate every base/gold pair, then run two model/effort settings three times each. Record passing-task cost including failed runs, review minutes and hidden-gate failures. Keep a cheaper tier only if it meets predefined quality and risk limits on the holdout. Do not publish historical private code or fixtures externally.

## Sources

- Uber Engineering, *Uber SWE Benchmark: Scoring Coding Agents on Our Own Merged Pull Requests*, 2026-12-16: https://www.uber.com/au/en/blog/uber-swe-benchmark/

## Related

- [Open-ended bug discovery evaluation](open-ended-bug-discovery-eval.md)
- [Protected goal-level acceptance contracts](protected-goal-acceptance-contracts.md)
- [Harness ablation](../ai/ablate-agent-harness-scaffolding.md)
- [Agent fleet economics](../ai/agent-fleet-unit-economics.md)
