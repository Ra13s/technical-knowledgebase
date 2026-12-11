# Roll out coding-agent autonomy one delivery stage at a time

## What it is / use when

When implementation is already fast but the delivery queue grows, promote individual capabilities (CI repair, review, approval, UI QA, remediation, coordination) only after observing them separately. Runway's November 20, 2026 production account is a useful whole-system example: they evaluated handoffs before promoting them. This is complementary to the deterministic outer loop, not a reason to remove it.

## Prototype architecture

~~~text
issue/spec -> isolated implementer -> CI -> reviewer -> risk router
   -> owner approval when required -> preview QA -> merge queue
   -> rollout health -> bounded recovery / rollback / escalation
~~~

A coordinator reads authoritative states; it never grants itself approval or overrides repository protections. Separate credentials: implementer writes its branch; reviewer reads immutable diff and submits findings; risk router proposes classification; policy service enforces path/role rules; publisher has narrowly scoped merge permission; deployer and incident responder have separate privileges. Browser QA uses isolated, seeded preview data and checks the deployed artifact identity.

Persist stage records keyed by repository, PR, head SHA, stage and policy version. State transitions: PENDING -> RUNNING -> PASS/FAIL/ESCALATE; a new head invalidates dependent evidence. Claim work with a lease/fencing token; idempotency keys protect dispatch and external writes. Reconcile status from GitHub and deployment system after restarts; stop after a retry/deadline budget.

## Promotion protocol (proposed)

1. Instrument existing human process: queue time, rework, escaped defects, severity, rollout failures, review minutes and cost per accepted change.
2. Run candidate agent in read-only shadow mode. Record its proposed decision and rationale, human decision, disagreement adjudication and outcome. Include intentionally difficult cases and negative controls.
3. Pre-register eligibility and success criteria. Start with low-risk documentation or well-covered internal fixes in one test repository. Deterministic path rules can only raise risk; uncertainty escalates. Freeze policy and exact commit in the record.
4. Only after owner authorization and sufficient evidence, allow bounded low-risk actions while retaining mandatory checks, review protections, rollback and a kill switch. Sample accepted cases for delayed defects. A regression or unresolved incident pauses expansion.
5. Increase eligible scope separately for each stage; revert the policy if quality drops. Never promote a model's own approval into authority by changing branch protection from an agent run.

Example policy (illustrative, not Runway's implementation):

~~~yaml
version: 1
mode: shadow
human_required:
  - database migrations
  - authentication and authorization
  - secrets and billing
  - CI, deployment and policy configuration
max_auto_risk: low
unknown_risk: human
required_evidence:
  - current_head_ci
  - independent_review
  - preview_acceptance
stop_if: [main_red, stale_head, policy_changed, incident_open]
~~~

Enforce with protected rules, trusted checks, exact-head merge CAS and read-back. If a high-risk PR awaits an owner, park it rather than block unrelated work. If main is red, pause automated merges; diagnose or escalate; rollback via the existing release mechanism with bounded scope and independently confirmed health. Recovery is not permission to deploy arbitrary patches.

## Evidence and limits

Runway reports 15 human objections among 977 AI-approved PRs during its September–October observation and a fall in median first-approval wait from 2.3 hours to 5 minutes. Its first two coordinator weeks reportedly dispatched 14,000+ tasks and opened about 1,900 PRs (442 coordinator-ordered merges). These are company-reported observations with risk selection, not randomized evidence of safety. Reverts miss silent regressions; short windows miss delayed defects.

LLM Gateway's December 2 account describes a related pipeline with path-based risk, independent review and deployment confirmation, but reports withdrawing a hard AI merge gate because of excessive blocking. This is a useful counterexample: calibrate reviewer disagreement and false blocking separately from safety policies. A semantic review score should not be confused with a trusted deterministic gate.

## Careem: explicit contracts at organizational handoffs (2026-12-11)

Careem's December 8 engineering account extends the staged model beyond coding: a product agent delegates qualitative research, data analysis and experiment design; approved product requirements feed design and an RFC; engineering and security review independently. Routine low-tier maintenance may auto-merge, but deployment stays human-controlled. Production findings feed either a maintenance loop or a human-directed product loop. Reported AI-assisted PR adoption exceeds 90% and deployments per engineer increased over 80% year on year; no causal comparison or escaped-defect denominator is provided.

Prototype the handoff contract as an immutable versioned artifact rather than an unrestricted transcript:

~~~yaml
schema: engineering-handoff/v1
task_id: EX-42
from: product
to: engineering
artifact: approved-prd
artifact_digest: "<sha256>"
required_fields: [goal, acceptance_criteria, constraints]
outcomes: [accepted, missing_fields, stale_artifact, needs_owner]
approval: "<trusted approval record ID>"
~~~

The receiving service validates the schema, digest and actual approval record; a missing field routes to its owner instead of silently inventing it. Use the same mechanism for RFC -> build and build -> review; bind the latter to the candidate commit. Distinguish advisory preliminary security feedback from authoritative security review. Product, coding, review and deploy capabilities remain separate. Only a trusted router can advance stage state. Test an incomplete PRD, an edited approved RFC, a duplicate event and a misrouted security decision. Measure handoff rejection/rework, queue time and escaped defects. This is a proposed implementation inspired by the account, not Careem's internal schema.

Source: https://engineering.careem.com/tech/posts/agentic-sdlc-at-careem-running-the-software-life-cycle-with-ai-agents

## Experiment

Replay 60 historical PRs (20 low, 20 high-risk, 20 problematic or reverted). Hide human verdicts until agent verdict is saved. Record severity-weighted misses, false blocks, agreement, review time and CI identity. Inject a late push, duplicate event, red main and unresponsive approval; confirm no unauthorized merge and no duplicate work. Then run one month in shadow on real low-risk PRs; set tolerances with owners before evaluating. Do not remove human gates solely because this pilot succeeds.

## Sources

- Runway, 2026-11-20: https://runway.com/news/engineering/building-a-software-factory
- LLM Gateway, 2026-12-02: https://llmgateway.io/blog/ai-development-process
- Public implementation context (moving main): https://github.com/theopenco/llmgateway/blob/main/AGENTS.md

## Related

- [Deterministic outer loop](deterministic-outer-loop-agent-platform.md)
- [Exact side-effect approvals](enforcement-bound-agent-approvals.md)
- [Evidence-gated edits](evidence-gated-coding-agent-edits.md)
- [Goal-level acceptance](../testing/protected-goal-acceptance-contracts.md)
