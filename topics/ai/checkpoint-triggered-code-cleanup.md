# Trigger coding-agent cleanup at meaningful checkpoints

## What it is / use when

For multi-step changes, detect when a coherent implementation slice has settled and give a separate cleanup worker a bounded opportunity to simplify it before the next slice builds on it. Measure artifact quality independently of functional success. Do not automatically rewrite small localized fixes or impose a fixed refactoring interval on every agent.

## Implementation shape (proposed adaptation)

The outer harness records an immutable snapshot of the candidate tree, protected acceptance inputs, test outputs, recent failures, remaining cost and a digest of the diff. At each successful tool/check boundary it can ask a monitor whether a meaningful slice has finished. The monitor has read-only access. The cleanup worker gets task intent, base/candidate diff, changed code, protected contracts and current check results, not a long implementation transcript. It can write only candidate source in a disposable branch/worktree, not tests, build config, policy or main.

~~~python
# Pseudocode: actions belong to trusted runner, not monitor.
def maybe_cleanup(state):
    if state.diff_digest == state.last_cleanup_digest:
        return
    if state.recent_execution_errors or state.budget_remaining < reserve:
        return
    if not monitor.is_settled_slice(state.goal, state.recent_events, state.diff):
        return
    before = checkpoint(state.candidate)
    alternative = cleanup_worker.propose(before, allowed_paths=state.source_paths)
    if not scope_ok(alternative, before):
        return discard(alternative)
    if not protected_checks_preserved(before, alternative):
        return discard(alternative)
    if not justified_simplification(before, alternative):
        return discard(alternative)
    promote_with_compare_and_swap(before, alternative)
~~~

Run the cleanup only for actual changed source, at most e.g. 3 times per task, with an explicit token/time reserve and cancellation. Never replace a candidate if the implementer advanced the head. If verification fails or cannot finish, keep the original checkpoint and return evidence. The monitor decides timing, not acceptance. Use structured receipts rather than relying on model statements about tests.

Cleanup prompt: remove duplicated logic, unnecessary wrappers, dead paths and excessive nesting only within this slice; prefer existing helpers; preserve API, side effects, error semantics and acceptance criteria; explain every deletion. If no justified simplification exists, return no change.

## Measurement

For Java or other SonarQube-supported projects, use identical pinned analyzer/rule configuration on base, candidate and cleaned candidate, and track:

- ncloc (non-comment lines of code);
- cognitive_complexity;
- software_quality_maintainability_remediation_effort (multi-quality mode; legacy mode uses a different metric);
- protected test results, regressions, escaped defects and blinded human maintainability review.

Example API query for an already analyzed project, using a scoped read credential (analyzer edition/branch support varies):

~~~sh
curl -fsS -H "Authorization: Bearer $SONAR_TOKEN"   "$SONAR_URL/api/measures/component?component=$PROJECT&metricKeys=ncloc,cognitive_complexity,software_quality_maintainability_remediation_effort"
~~~

Store each measurement against its analyzed tree SHA rather than querying an overwritten branch analysis later. Compare both whole-tree delta and changed-area findings; generated files/exclusions and analyzer version must match. Do not optimize LOC alone: new necessary behavior adds code; deletion can hide requirements. Report strict all-tests success separately from fractional progress.

## Evidence

Gandhi et al., 2026-12-01 preprint: 2,268 runs across 42 Python SWE-EVO tasks, three models, three seeds, six schedules. Adaptive cleanup used settled-subtask detection and skipped unchanged diffs or recent errors. The monitor schedule cost $0.91 vs $1.21 per instance for cleanup every 10 steps; mean fractional test utility across schedules was 70.7–75.5%, but strict resolution ranged 9.3–16.1% (monitor 13.5%, periodic-10 16.1%). Stronger-model benefit was weak. This does not establish equivalence or production maintainability, and these are long Python evolution tasks, not Java or small PRs.

## Experiment

Freeze 30 local multi-file tasks with human-reviewed acceptance fixtures and compare no cleanup, final-only, fixed-cadence and checkpoint-triggered cleanup across model versions. Match total budget in one trial and measure actual cost in another; use repeated seeds. Record accepted tasks, post-cleanup regressions, complexity/debt deltas, unnecessary edits, reviewer minutes and cost per accepted result. Retain the adaptive layer only in task/model strata where it pays for itself without reducing acceptance. Include a task whose correct solution must add significant code.

## Sources

- https://arxiv.org/abs/2612.01914
- https://arxiv.org/html/2612.01914v1 (methods, sections 4–5 and appendix D)

## Related

- [Harness ablation](ablate-agent-harness-scaffolding.md)
- [Goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
