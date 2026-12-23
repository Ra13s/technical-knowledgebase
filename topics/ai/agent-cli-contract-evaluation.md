# Design and evaluate an agent-facing CLI as an engineering interface

## What it is
Offer a predictable machine interface and task-level commands on top of a complete low-level API. Evaluate with real agent tasks, not merely command-level unit tests. LangSmith's December 17, 2026 engineering report and public evaluation harness provide a concrete example.

## Use when
Agents repeatedly guess flags, rediscover schemas, make many small diagnostic calls or retry operations of uncertain outcome. Start with repeated workflows; do not build a bespoke command for every possible query.

## Contract
For a proposed internal CLI (names illustrative):
~~~text
ops incidents investigate --service banta --since 24h --format json
ops incident get --id INC-123 --format json
ops api schema getIncident
~~~
- Stable noun/verb names, uniform flags, versioned help and JSON schemas generated from the same API definition.
- JSON data on stdout, diagnostics on stderr, an empty list as an array; explicit cursor, truncation and time-window information.
- Error taxonomy with deterministic recovery: invalid input -> fix; unauthenticated -> stop/reauthenticate; not found -> resolve ID; conflict -> inspect existing resource; timeout on a write -> check authoritative state; unavailable/rate-limited -> bounded backoff.
- Return a structured recovery hint, not an executable shell string. Validate the suggested next action against the same permission policy as any other call.
- Use argv rather than a shell where possible, bounded payloads and server-side projections. Never pass credentials as model-visible arguments.
- Support retry-safe creation only with stable resource identity, scoped idempotency key and payload equivalence checks. A same-name resource with incompatible settings is a conflict, not success.
- A generic API escape hatch must preserve authorization, schema checks, scope and rate limits. A non-interactive confirmation flag is not an authorization boundary.

Example error envelope (proposed, not a LangSmith API):
~~~json
{"code":"RESOURCE_NOT_FOUND","retryable":false,"hint":{"operation":"incident.list","args":{"service":"banta"}}}
~~~

## Production example and verification
LangSmith combines generated API commands with task-oriented incident analysis and replay. Its post-deployment check reports an inconclusive outcome when traffic is too low to judge recovery. Its structured exit-code behavior was opt-in at publication, planned as default in 1.0; inspect the installed binary rather than assuming the migration is complete.

The public eval harness seeds unique per-run resources, restricts writes to that scope, checks answers against fixture facts and verifies mutation tasks by querying actual server state. It records fabricated commands, failed calls, help lookups, token usage and unsafe attempted writes. A restricted argv-only execution tool and per-attempt file directory prevent common escapes; the README explicitly excludes server-side MCP calls from its local write guard. Do not copy its credentials or run its online benchmark against production.

## Prototype experiment
Compare baseline generic API (A) against task-level CLI (B) with the same model, time budget, permissions and 10 tasks; use at least 3 independent repetitions per task. Include incident discovery, trace lookup, scoped test-resource creation with timeout, pagination and one unauthorized write. Randomize run order, seed independent fixtures and record CLI/model/schema revisions. Verify results against server state, count invalid commands, calls, latency, cost per accepted task, out-of-scope attempts and actual effects. Require zero unauthorized effects and no regression on mandatory task correctness; only keep wrappers that improve a specific task class. Run offline contracts on PRs and credentialed evals on trusted releases in a dedicated environment. Use bounded cleanup by run identity, including after interrupted runs.

## Evidence and limits
The vendor's 15-task comparison reports 30–78% token savings for diagnostic tasks, but more tokens on average for the 13 tasks both surfaces completed; one setup operation cost up to nine times as much. These are first-party results with task/model dependence, not a universal CLI advantage. The useful unit of optimization is the specific task, including failures and review cost. This proposed internal CLI and experiment have not been implemented here.

## Sources
- LangChain engineering, 2026-12-17: https://www.langchain.com/blog/building-a-cli-for-coding-agents
- Public evaluation implementation and documented launch criteria: https://github.com/langchain-ai/langsmith-cli/blob/main/evals/README.md
- CLI documentation: https://github.com/langchain-ai/docs/blob/main/src/langsmith/langsmith-cli.mdx

## Related
- [Agent-addressable application feedback](agent-addressable-application-feedback-loop.md)
- [Agent fleet unit economics](agent-fleet-unit-economics.md)
- [Idempotent tool effects](idempotent-agent-tool-side-effects.md)
- [Operation-level sandbox policy](operation-level-agent-sandbox-policy.md)
