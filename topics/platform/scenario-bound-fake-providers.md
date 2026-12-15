# Scenario-bound fake providers for full-path integration and load tests

## Use when

A multi-step external dependency (payment, shipping, identity verification) is expensive or irreversible, and vendor sandboxes only provide all-success/all-failure outcomes. Test the actual internal workflow including retries, ledger persistence and queues by substituting the external provider adapter rather than short-circuiting the entire workflow.

## Implementation shape

Lyft's November 10, 2026 case study uses its existing payment-provider interface, restricts the fake to simulated accounts, carries the scenario in a token, reads follow-up behavior from the parent authorization, and obtains attempt numbers from persisted charge state. Its fake emits internal normalized results, not vendor-specific wire responses. A scenario can be selected in staging or used with simulated riders in production.

A proposed Java/Spring adaptation:

~~~java
enum Operation { AUTHORIZE, CAPTURE, REFUND, VOID }
record Outcome(boolean success, String error, long delayMs) {}
record Rule(Operation operation, int attempt, Outcome outcome) {}
record Scenario(String id, int version, List<Rule> rules) {}
// Provider interface is the existing application's domain adapter.
// Resolve the trusted actor, transaction and attempt in the service;
// never accept test eligibility or attempt numbers from caller headers.
~~~

~~~yaml
id: capture-retry
version: 1
rules:
  AUTHORIZE:
    1: {success: true, delayMs: 20}
  CAPTURE:
    1: {success: false, error: transient, delayMs: 40}
    2: {success: true, delayMs: 20}
  REFUND:
    1: {success: true, delayMs: 20}
~~~

Illustrative scenario format, not Lyft's API. Validate supported actions and bounded delays; reject missing rules unless an explicit default is configured. Version scenarios immutably. For repeatability use fixed outcomes or record a seeded stochastic outcome per logical attempt. Store fake transaction identifiers and outcome receipts durably when simulating timeout-after-success; real external effects must never occur.

~~~text
trusted synthetic principal + server-issued test instrument
    -> normal router: fake eligible ONLY for synthetic principal
    -> normal orchestration / persistence / queues / retries
    -> provider adapter verifies synthetic principal + instrument + parent
    -> lookup immutable scenario/version and persisted attempt
    -> normalized outcome, synthetic transaction ID and tagged trace
    -> normal downstream processing within isolated synthetic data scope
~~~

Follow-up capture/refund/void uses the parent transaction's frozen scenario, not a mutable request flag. A production-safe design should require independent guards at routing, provider invocation and asynchronous workers, and reject real/synthetic mismatches (including mixed parent/child IDs). Use server-issued opaque identifiers or authenticated references; never route based on a magic amount or untrusted header. Do not permit fallback from a fake transaction into a real provider. If production isolation cannot be guaranteed, stay in dedicated staging.

### Evidence and operational gates

- Isolate synthetic ledger, settlement/export, notifications and analytics; deny external processor egress from the fake path. Test that real users cannot select a fake instrument and fake accounts cannot invoke real payment effects. Keep synthetic actors away from real customer records. Require explicit security/finance approval before any production pilot.
- Seed and lease reusable synthetic accounts; health-check and reset them between runs. Keep failure-scenario pools separate from default-success pools.
- Test authorization success with capture failure then retry success; permanent decline; delayed success beyond caller timeout; duplicate retry; refund failure; and restarting the worker mid-flow. Assert final domain state, no double effects, retry budget and trace lineage.
- Bound synthetic workload with rate/volume caps, separate tags, monitoring and kill switch; do not let synthetic load overwhelm real customer traffic.
- Keep provider-specific sandbox/contract tests for serialization, signing, actual vendor errors, webhooks and reconciliation. The fake cannot certify real provider semantics.

## Agent workflow

Expose a reviewed scenario schema and a small CLI to list/select scenarios in a synthetic environment. Let a coding agent propose a new scenario fixture and protected assertions in a PR, not enable production tests or issue actual charges. A trusted runner validates the schema, exercises the full public entry point and reports state/trace evidence for the candidate SHA. Reuse an existing fixture before creating a new one.

## Evidence and experiment

Lyft reports using simulated rides for production load testing and a skill to generate scenario changes subject to human review. They report their tested Aurora and DynamoDB layers handled the exercised load; there is no controlled comparison or general capacity guarantee. The fake was a distributed library at publication, with standalone service/record-replay/webhook simulation described as future work.

Pilot on one local/staging provider interface with six scenarios. Compare vendor sandbox, short-circuited mock and fake adapter for reachable code paths, bugs caught, flakiness, duplicate-effect checks and setup time. First pass the isolation negative tests. Do not move to production on the basis of test coverage alone.

## Sources

- Lyft Engineering, Beyond Test Cards, 2026-11-10: https://eng.lyft.com/beyond-test-cards-a-fake-payment-provider-for-testing-at-scale-c69dddadb115
- Linked simulated-rides infrastructure: https://eng.lyft.com/simulatedrides-how-lyft-uses-load-testing-to-ensure-reliable-service-during-peak-events-644dcb654454
- InfoQ coverage, 2026-12-14: https://www.infoq.com/news/2026/12/lyft-fake-payment-provider/

## Related

- [Microcks Testcontainers contract tests](../testing/microcks-testcontainers-contract-tests.md)
- [Idempotent agent tool side effects](../ai/idempotent-agent-tool-side-effects.md)
- [Protected goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
