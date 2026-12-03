# Evaluate bug discovery separately from bug repair

## What it is / use when

Benchmark a repository-maintenance agent with **no issue descriptions or location hints**, then separately measure repair after supplying a validated finding. This is different from issue-to-PR tests: discovering a worthwhile defect and proving it is actually a defect are part of the task. Use it for scheduled architecture/reliability reviews, autonomous cleanup or log-driven maintenance, not as a substitute for normal CI.

SWE-sweep (25 November 2026 preprint) reconstructs historical repository snapshots with several concurrently present defects. Each reference defect has a hidden regression test that fails at the base and passes on a known fix. The original test suite is restored during grading, and new regressions invalidate the repository score.

## Implement a local evaluation

1. Select historical, real defects from repositories we control. Freeze a base SHA per task, preferably one with multiple coexisting defects; ensure each fix and test applies independently and that their expectations do not conflict. Exclude defects whose intended behavior cannot be inferred from the repository. Keep the known fixes, issue descriptions, test patches and grading manifest outside the agent's environment; exclude Git history/remotes that reveal the answer.
2. Run baseline and reference-fixed artifacts with a clean environment. A defect must have an independently reproducible failing assertion at base and a passing assertion after a known repair. Record the original suite's baseline failures separately. Discard flaky or contradictory fixtures.
3. Give the agent a read-only copy of its assigned snapshot for discovery, with a disposable scratch area for reproduction. Require candidate findings with invariant, location, evidence and a replay command. No repository write/merge credentials in this stage. Record proposed findings before repair.
4. A separate verifier reproduces each claim on the pinned base and links it to a documented contract or an unambiguous failure. Deduplicate by mechanism, reject unsupported guesses, and queue ambiguous requirements for a human. The repair worker receives one approved finding and can write only to its isolated branch. It does not get the hidden oracle. Use separate publication authority.
5. In a clean evaluator sandbox, apply the resulting patch and restore the trusted original test suite; run hidden tests independently and compare baseline failures. Test the final combined artifact as well if multiple repairs are accepted. Reject new regressions; preserve the last verified checkpoint instead of blindly accumulating edits.

Illustrative protected manifest (not a SWE-sweep schema):

~~~yaml
base_sha: "<frozen commit>"
defects:
  - id: duplicate-job-on-retry
    contract: "a logical job ID must be unique"
    hidden_test: "RetryContractTest#doesNotDuplicate"
    reference_patch: "private/duplicate-job.patch"
budgets:
  wall_minutes: 30
  max_findings: 5
  max_repair_attempts_per_finding: 2
~~~

Compare three arms under matched budgets, using identical model/version and tooling: (A) unrestricted find-and-fix; (B) discovery -> evidence verifier -> narrow repair; (C) known issue -> repair (upper-bound diagnostic for discovery difficulty, not the same task). An optional fourth arm adds sanitized production signals or failing logs; report separately because it receives more information. A review-only agent stops after verified findings.

Track reference defect discovery recall, validated-finding precision (independently adjudicate novel defects), repair success conditional on validated discovery, end-to-end repaired reference defects, new regressions, cost per validated finding and per accepted fix, human review time, and timeouts. Report no-op and unresolved runs. Keep unknown novel findings separate from false positives; the reference set is incomplete.

## Run the upstream benchmark

The project uses Python, uv and Harbor; its README notes the pinned Harbor source revision because 0.23 lacks required verifier/collect hooks. Pin a reviewed checkout and sandbox the runner. Example commands from its documented interface:

~~~sh
git clone https://github.com/facebookresearch/swe-sweep.git
cd swe-sweep
uv sync
uv run sweep infra doctor
uv run sweep eval TASK_NAME /absolute/path/submission.diff
~~~

Use the current repository instructions for task generation, credentials and inference harness; grading an existing patch does not itself run an agent. Keep evaluator secrets and tests away from agent containers.

## Evidence and limits

The preprint abstract reports 4,068 reference defects across 100 repositories and 22 languages; its evaluated agents topped out at 4.7% repaired, with discovery identified as the larger obstacle. The separate project leaderboard (labelled November 2) includes an 8.9% entry; do not conflate the two result sets. More compute had diminishing returns. This measures a constrained historical task, not the fraction of all defects an agent can ever find in production. Hidden tests, training leakage, incomplete reference sets and difficult task selection limit interpretation. A lower recall does not justify accepting noisy speculative findings.

## Experiment

Start with 12 historical Java/TypeScript defects across 3 frozen snapshots. Include a clean control snapshot to measure false alarms. Run the three arms at equal time/token caps, twice with different seeds if budget permits. Preserve traces and review results. Expand only if evidence-first discovery improves verified recall or lowers review burden without extra regressions. For a Banta-style scheduled architecture review, keep findings-only mode and compare the number of actionable, reproducible issues rather than PR count.

## Sources

- https://arxiv.org/abs/2611.35250 — preprint and study scope.
- https://swesweep.com/ — task construction, scoring, limitations and separate leaderboard.
- https://github.com/facebookresearch/swe-sweep — implementation and grading commands.

## Related

- [Protected goal acceptance](protected-goal-acceptance-contracts.md)
- [Agent-generated test mutation gates](agent-generated-test-mutation-gates.md)
- [Narrow-contract background agent](../ai/narrow-contract-background-coding-agent.md)
- [Production agent quality outer loop](../ai/production-agent-quality-outer-loop.md)
