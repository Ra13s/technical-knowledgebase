# Enforce agent effects with a sandbox and cross-tool temporal policies

## What it is

A coding-agent sandbox should enforce both **where execution can reach** and **what an operation may do**, independently of the model's instructions. AWS's October 2026 developer-preview **Strands Box** is a concrete OSS implementation: macOS Seatbelt restricts direct OS access; a trusted gateway, Shell/Python interpreters and MCP broker emit normalized events; **Dogwood** `permit`/`forbid` policies decide operations using the request and earlier event history.

The reusable pattern is *OS boundary + outside-the-agent enforcement + event-history-aware policy*, not a requirement to adopt Box specifically.

## Use when

- a background agent executes shell/Python, invokes MCP servers, touches local repositories or makes network requests;
- an agent needs access to a service but only a narrow operation on it (e.g. read status, never change deployment);
- rules depend on order or frequency, such as "at most three successful notifications in ten minutes";
- credentials must be injected into permitted requests without reaching agent-visible environment variables or context.

## Implementation architecture

~~~text
untrusted model / agent process
    |               |
    |               +--> OS sandbox: direct files/processes/network
    v
trusted shell / Python / MCP broker / egress proxy
    -> normalize {actor, operation, args, previous events}
    -> authorization engine (permit + forbid + temporal history)
         -> reject with rule ID + reason
         -> allow effect; record request and actual response
    -> credential broker adds scoped credential only after policy
    -> destination API / filesystem / tool
    -> protected decision and executor telemetry
~~~

Three boundaries are distinct: OS containment prevents bypass of the environment's maximum reach; policy enforces operation-level semantics **only at instrumented interception points**; downstream IAM/API authorization still restricts the service account.

### Minimal preview example (macOS Apple silicon)

The following illustrates the structure of the public Box example. Paths and tool locations must match the host; keep secret storage outside the workspace.

`box.toml`:

~~~toml
name = "read-only-investigator"
box_dir = "/Users/me/.box/investigator"
policy = "policy.dw"

[agent]
command = ["strands", "--builtin-tools", "shell"]
workspace = "/Users/me/investigation"

[agent.filesystem]
read = ["/Users/me/investigation"]
write = ["/Users/me/investigation"]

[egress.model]
destinations = ["api.anthropic.com"]
secret.ref = "env://ANTHROPIC_API_KEY"
~~~

`policy.dw` (a minimal, deliberately narrow example):

~~~text
@id("allow_model")
permit (principal, action == Box::Action::"http:request", resource)
when {
  context.input.host == "api.anthropic.com" &&
  context.input.port == 443
};
~~~

Launch with `box run --config box.toml` after following the repository's setup guide. A real deployment needs explicit permits for every required tool/operation and verified defaults; a credential binding alone does **not** imply network permission.

For historical policy, Dogwood supports `when temporal { ... }` conditions on events from multiple tool surfaces. The published example permits Slack `POST /api/chat.postMessage` but forbids a fourth post once **three HTTP 200 response events** have occurred in the previous ten minutes. Counting successful **responses** avoids counting rejected calls; counting **attempts** would be a different policy. Preserve both request and response identities and test partial failures.

### Acceptance/fault tests

1. Attempt `rm` outside the workspace, a shell command not on the allowlist, and an HTTP POST to an otherwise permitted host; assert they are rejected at the appropriate boundary.
2. Read a sensitive file via one interpreter and then try an egress call via another; verify a history-dependent rule fires only if that file read actually passed through an instrumented boundary.
3. Exercise allowed API calls using only a placeholder credential; inspect process environment, logs and tool output for any real secret exposure.
4. Run four successful notification posts inside ten minutes, then repeat with an API 500 and a denied request. Confirm the specified success/attempt semantics.
5. Restart the box and try concurrent agents: check whether history survives and whether any desired **global** budget is actually enforced; for cross-run quotas use a central rate limiter, not only a local history.

## Contextual intent enforcement (Uber, November 2026)

Uber's production security design adds a useful layer beyond Dogwood-style deterministic action rules: **even a legitimately authorized API call can violate the user's actual goal**. At provisioning, register each agent's allowed persona, task intents, tool schemas and high-impact effects. At execution, bind any proposed side effect to an authenticated user request (with provenance/handoff chain), apply deterministic authorization **first**, and check contextual intent with a calibrated semantic classifier as an additional risk signal.

~~~text
authenticated user instruction + provenance
  -> agent registry: declared intents, tool capabilities and risk class
  -> deterministic IAM / quota / argument-policy enforcement
  -> semantic action-vs-intent check on full relevant context
       -> clearly aligned: allow within ordinary policy
       -> suspicious / contradictory: block, request clarification or escalate
  -> protected decision trace and executor result
  -> replay/shadow-mode evaluation per agent before enforcement changes
~~~

Unlike an exact method/path prohibition, a semantic detector is probabilistic. **Never let its "safe" judgement override deterministic denials, credential scoping, OS containment or required human approvals**; tune thresholds per workflow using both attacks and legitimate borderline cases. For a pilot, run the contextual checker in shadow mode for 200 scrubbed tool calls, replay role-consistent and goal-hijacking cases, and measure false blocks, missed intent violations, p95 added latency and protected-effect outcomes. Promote only specific high-confidence classes to enforce mode, with a documented fallback when the semantic checker fails.

Uber documents registry-driven lifecycle policies, runtime enforcement, prompt-provenance/evidence chaining and per-agent calibration. The November 6 article is a first-party design case study; it does not independently validate a portable false-positive rate.

Source: https://www.uber.com/gb/en/blog/securing-ai-agents/ (2026-11-06).

## Why useful / evidence

Box provides one policy language across shell, interpreted code, HTTP and MCP tool calls; it also separates credential custody from the untrusted agent and exposes refusal IDs to make recovery intelligible. Its OSS repository includes integration and native-filesystem tests, so we can experimentally verify specific claimed boundaries rather than trust a diagram.

## Failure modes / compatibility

- **Preview and platform constraint (October 2026):** Box supports **macOS 15+ on Apple silicon**, not Windows or Linux production use. Its setup example also expects specific Node and model-provider versions. On Windows/Linux, adopt the architecture with an existing container/microVM plus trusted proxy, or use a macOS test machine; do not claim Box itself runs there.
- **Coverage hole:** direct filesystem grants in `box.toml` use OS isolation but do **not** produce individual Dogwood file events. Temporal policies cannot observe actions that bypass instrumented surfaces; keep sensitive paths out of direct grants.
- **Trusted computing base:** interpreters, proxy and broker live outside the sandbox. Their correctness and host configuration are security-sensitive.
- **Local history is not global policy:** cross-session rate limits and expensive effects need centrally authoritative counters and tool-side idempotency.
- **Allowed destination != safe action:** constrain method/path/tool/schema and downstream identity, not merely hostname. A 200 status is not proof a business side effect committed.
- **No security proof:** a developer preview and illustrative examples do not establish resistance to all sandbox escapes.

## Prototype experiment

On a supported macOS host, pin the Box source revision, add one read-only GitHub investigation task and synthetic adversarial MCP server. Verify exact allow/deny decisions, external credential custody, action history, restart behavior and instrumentation gaps. Compare baseline success, overhead, block accuracy and missing-event rate. For a non-macOS runner, prototype the same enforcement contract behind a restricted egress/MCP gateway.

## Sources

- AWS (2026-10-07), Strands Box launch: https://aws.amazon.com/blogs/opensource/introducing-strands-box-ai-agent-sandboxes-powered-by-dogwood/
- Source, tests and current constraints: https://github.com/strands-agents/box
- Dogwood language and temporal rules: https://dogwood-policy.github.io/dogwood/
- Uber, contextual intent and runtime agent security: https://www.uber.com/gb/en/blog/securing-ai-agents/

## Related

- [Contain coding agents at the environment boundary first](environment-first-agent-containment.md)
- [Bind approvals to the actual side effect](enforcement-bound-agent-approvals.md)
- [Externalize authoritative agent telemetry](external-authoritative-agent-telemetry.md)
- [Make agent tool effects idempotent](idempotent-agent-tool-side-effects.md)

## Hybrid execution-time oversight with durable security context (Google DeepMind, December 2026)

The December 16 technical report (announced December 21) supplies a production example of the operation-policy layer, not a replacement for OS isolation. It cascades in-memory rules, live environment checks and narrowly scoped semantic checks. A separate state store retains data provenance, authorized user intent, modified-file lineage and denied operations outside the agent's context window. Code owns the verdict; a model cannot erase history or override an enforced deny.

A proposed broker implementation (not Google's API):
~~~text
proposed call -> normalize + bind identity/task/workspace/revision
              -> hard IAM/sandbox and deterministic policy
              -> read-only environment checks if needed
              -> restricted semantic classifier only if unresolved
              -> combine all applicable decisions: DENY > ASK > ALLOW
              -> enforce exact approved operation at executor
              -> persist observed effect, provenance and denial
~~~
Maintain a protected task/workspace ledger independent of model memory, keyed by principal and workspace identity, with source classification, artifact hashes, authorization scope, expiry and policy revision. On a new session or handoff, rehydrate relevant lineage or quarantine unverifiable artifacts; never silently treat an unknown state as trusted. Scope reads and retention, redact secret values and prevent another tenant from inheriting history. The model-side judge gets minimal structured facts, no write tools and no authority to alter hard controls. On uncertainty, timeout or stale state, deny or escalate through separately authorized confirmation; confirmation cannot override a hard forbid. Bind checks to the actual resolved execution object, and re-check if it changes.

Google reports more than 30 million deduplicated internal tool calls over seven days; 65.5% resolved without LLM use, 1.43% flagged for review, median latency below 1 ms and mean 1.20 s. In the direct red-team test, pooled normalized attack success was 19.2% vs 76.9% for an LLM-only classifier; cross-session reset remained a serious weakness (80.0% relative to the undefended baseline). This is author-reported, threat-model-specific evidence, not an absolute attack probability or guarantee. Cross-session persistence is our proposed extension, not a capability demonstrated by this monitor.

Experiment: with synthetic secrets and isolated fixtures, replay benign work and security-policy violations across compaction, session restart, process restart, and two agents sharing an artifact. Assert hard forbids, no unauthorized effects, correct tenant separation and preserved decision lineage; measure escalation rate, p50/p95/p99 overhead and missed effects. Compare a session-only store to the durable task ledger. Keep independent OS/network restrictions even when the monitor performs well.

Sources: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/ and technical report §§3, 5, 6, 9 https://deepmind.google/documents/63/SecurityOversightAgent.pdf

## Audit new control-plane actions on harness upgrades (OpenCode 2.7)

OpenCode 2.7.0 (2026-12-29) exposes selected internal API routes to Code Mode via its own `opencode_api` permission. Older shell restrictions do not govern that new route surface. Web fetch also moves into Code Mode and requires the appropriate execute and webfetch permissions. Removed experimental switches no longer disable graduated features. Custom subagents have their own permissions rather than automatically inheriting a parent's restrictions.

For a locked-down reviewer, explicitly deny the new actions until reviewed; V2 ordered permission-rule example, merged into the existing agent-specific policy (do not replace unrelated rules):

~~~json
{"action":"opencode_api","resource":"*","effect":"deny"}
~~~

Use the installed version's effective configuration and test with disposable sessions and a synthetic external directory. Exercise read-only tools, API session creation, worktree creation, external-directory access and background jobs under both parent and child identities. Assert denied operations have no observed effect, not merely a refusal message. If web research is needed, add only a reviewed narrow permission and independent egress containment. Re-run the same negative suite for every new tool route or upgraded harness; diff action inventories and deny unknown privileged actions in our own broker.

This is an upgrade-specific example, not a claim that OpenCode's policy alone provides an OS sandbox. The release also documents child-job joins and checkpoint retention; these do not prove durable external effects.

Sources: https://github.com/anomalyco/opencode/releases/tag/v2.7.0 ; https://opencode.ai/docs/permissions/
