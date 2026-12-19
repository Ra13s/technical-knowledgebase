# Progressive, evidence-linked incident investigations (WaOps)

## What it is / use when

WhatsApp's WaOps is a deployed operations-agent design described by Meta engineers on 14 December 2026. Start a bounded investigation at alert time, before the engineer arrives, and progressively surface completed analyses from configured harness/effort variants. It complements a PR-first remediation pipeline: diagnosis is useful even when there is no code change.

## Reusable architecture

~~~text
alert firing -> rule match -> persistent dedupe / storm aggregation
             -> governed read-only investigator (fast)
             -> governed read-only investigator (deep, budget permitting)
             -> per-variant evidence reports -> ranked alert-page projection
             -> human continuation / verdict -> reviewed skill change
             -> optional remediation PR, independent review and deployment
~~~

Use a unique alert-instance key for durable claims; keep original event IDs on aggregated storms. A configuration rule maps urgency and owning rotation to runbook/skill version, investigation deadline, permitted data sources, and variant budget. All variants share the same versioned domain skills, loaded selectively, and use existing diagnostic CLIs. Automatic runs use a dedicated agent principal; interactive runs use the invoking engineer's allowed scope.

Proposed report contract (not WaOps's exact schema):

~~~yaml
alert_id: alert-123
variant: deep-v1
runbook_revision: abc123
observation_window: [start, end]
hypotheses:
  - cause: dependency saturation
    confidence: medium
    evidence_query_ids: [query-7, query-9]
    disconfirming_query_ids: [query-11]
root_cause: unknown
impact: partial
next_steps: [inspect deployment timeline]
status: completed
~~~

The investigator localizes by region/instance, evaluates competing hypotheses and correlates changes. The projection shows the highest-ranked completed variant for the same alert; a later low-quality result cannot overwrite a higher-ranked one. Display observation age and unresolved disagreements, not just a polished summary. An unknown cause is valid. Every factual claim should reference an authorized, reproducible query or an immutable evidence record. Do not expose private log material to an unauthorized viewer through the report.

## Tool and approval boundary

WaOps declares command risk in its operations CLI (unclassified subcommands fail compilation) and enforces risk with shared tooling across languages. It distinguishes data-access authorization from mutation risk, uses credential-bound agent identification plus environment checks, and adds execution policy and harness allowlists.

For our prototype, default to deny and fail closed for all writes, even transient ones. A typed tool registration must specify data scope, risk, and required approver; no declaration means no registration. An arbitrary-command wrapper must classify the concrete operation server-side or reject it. A human approval must bind the precise operation; use a separate deploy identity. WaOps permits fail-open for a narrow transient class; do not copy that exception by default. Keep agents unable to grant themselves authority.

## Evidence and caveats

The experience report describes 10,408 investigated alerts in a 30-day window, about five minutes median first analysis, and 33% engagement among rendered alert panels. On independently reconstructed ground truths with blinded model judges, 41% exact and another 24% directionally correct diagnoses, 4% misleading. Missing/unusable reports were unscored. The 32% shorter median remaining resolution time is an age-matched observational association, not causal. Multiple variants cost capacity; ranking is not proof of correctness. Causal misattribution and incomplete investigation remain common failure modes.

## Prototype experiment

Replay 40 historical incidents using bounded read-only synthetic telemetry and human-authored cause labels withheld from investigators. Compare one generic run, one skill-guided run, and fast+deep ranked publication under matched total budget. Measure time to first useful report, exact/directional/misleading/unknown rates, missing reports, evidence-link validity, human review time and cost. Inject duplicated alerts, a misleading coincident deploy, unavailable evidence and a forbidden write; require one active claim per instance, no unauthorized effects and explicit uncertainty. Test user-facing redaction and stale evidence before rollout.

## Sources

- Ilango et al., Beyond Coding Agents: Deploying LLM Agents for Production Operations at WhatsApp (2026-12-14): https://arxiv.org/html/2612.21445v1

## Related

- [Event-triggered infrastructure agent PR gates](event-triggered-infrastructure-agent-pr-gates.md)
- [Enforcement-bound approvals](enforcement-bound-agent-approvals.md)
- [Executable agent playbooks](executable-agent-playbooks.md)
- [Production agent quality outer loop](production-agent-quality-outer-loop.md)
