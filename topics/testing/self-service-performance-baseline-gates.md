# Self-service performance tests with versioned baselines and guarded analysis

## What it is / use when

Make performance comparison an ordinary CI capability, not a specialist's manual report. Use for service releases, Kubernetes upgrades, dependency/config changes and agent-generated performance improvements. Establish comparable workloads and repeatable environments before delegating analysis to AI.

A December 31, 2026 first-person engineering account by Raisa Lipatova describes a messaging backend team's transition from roughly five manual runs per quarter to over 200 automated runs. Their tools included Gatling, VictoriaMetrics, infrastructure automation and a separately evaluated report analyzer.

## Implementation

~~~text
approved run specification
  -> deploy pinned candidate and compatible baseline
  -> readiness, dataset and dependency checks
  -> seed users outside measured interval
  -> warm up and execute fixed production-like arrival profile
  -> validate load actually achieved and environment health
  -> persist metrics + immutable report with run identity
  -> deterministic comparison and optional AI explanation
  -> PASS / REGRESSION / INCONCLUSIVE -> human escalation as needed
~~~

Use a separate load generator, not the service JVM. Keep the endpoint distribution, login/reconnect rates and concurrency derived from aggregated production traffic. Do not include an artificial login storm in a steady-state scenario; measure login separately if it is part of the target workload. Compare the measured arrival mix with the profile. For nonlinear systems, calibrate the reduced test environment empirically rather than assuming a linear production scale factor.

Example proposed run contract:

~~~yaml
run_id: "<uuid>"
candidate: {image: "sha256:<digest>", git_sha: "<sha>"}
baseline: {run_id: "<approved-id>", image: "sha256:<digest>"}
environment: {topology_hash: "<hash>", dataset_hash: "<hash>"}
workload: {profile_hash: "<hash>", generator_version: "<version>"}
interval: {warmup_seconds: 300, measure_seconds: 900}
gates:
  min_completed_requests: 10000
  max_arrival_rate_deviation_pct: 5
  max_p95_regression_pct: 10
  max_error_rate_pct: 0.5
~~~

Numbers are illustrative; derive them from SLOs, baseline variance and a power/precision analysis. Reject comparisons with a mismatched environment/profile, inadequate observations, saturated load generator, unstable mocks, failed warmup or unexpected infra changes. Repeat borderline cases. Aggregate ephemeral pod metrics by stable service/deployment and retain per-pod distributions for diagnosis. Collect network/DNS, connection tracking, load balancer, dependency and resource signals, not only app latency.

Store the raw metrics, aggregation version and report under immutable run IDs. Baseline promotion is a reviewed separate operation, never an implementer action. CI accepts only a comparison for the exact artifact and approved baseline. A basic implementation can use Gatling or k6, Prometheus/VictoriaMetrics, and a small CI-owned comparison script; no AI necessary.

## Add an AI analyst only after data is trustworthy

Provide structured deltas, time windows, architecture/service map, known test confounders and links to raw evidence. The analyst has read-only access and returns structured findings, uncertainty and evidence IDs. It cannot change thresholds, baseline or deployment state. Deterministic SLO/validity failures remain failures.

Shadow human review on previously reviewed and new reports; record confusion matrix for regressions vs normal vs inconclusive, false negatives on high-impact changes, latency and review time saved. Reserve ambiguous and unfamiliar cases for humans. Replay a frozen regression set on every model, prompt or aggregation change.

## Evidence and limits

Lipatova reports initial AI/manual agreement above 80% and several months of parallel review before limited automatic use. A prior incident involved DNS latency and a node connection-tracking configuration; test instability had signaled the issue but was not yet trusted. This is a practitioner case study, not a controlled experiment; agreement alone does not establish recall on rare regressions. Reduced environments cannot reproduce all production scale failures. AI is an explanation layer, not a sole release gate.

## Experiment

On one Spring Boot API, run baseline five times, then inject a known latency regression and a load-generator bottleneck. Require correct separation of service regression from invalid test. Record a 20-report review dataset and compare manual vs analyst conclusions; retain the analyst only if it reduces review effort without increasing missed seeded regressions.

## Sources

- Raisa Lipatova, *Building a Self-Service Performance Testing Platform*, InfoQ, 2026-12-31: https://www.infoq.com/articles/performance-testing-platform-self-service/

## Related

- [JVM external latency driver](jvm-tail-latency-external-driver.md)
- [Protected goal-level acceptance contracts](protected-goal-acceptance-contracts.md)
- [Agent application feedback loop](../ai/agent-addressable-application-feedback-loop.md)
