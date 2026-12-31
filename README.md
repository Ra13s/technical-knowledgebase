# Technical Knowledgebase

A small, **actionable** engineering knowledgebase for things we can reuse while building software: APIs, annotations, libraries, configuration, implementation recipes, tests/checks, coding-agent workflows and concrete decision rules.

The admission test is simple:

> **Could we reasonably use this in a real development task? What exactly would we do differently?**

If the answer is vague, the item belongs in the processed-source log, not canonical knowledge.

## Clone this system

The intake workflow itself is reusable:

- [`prompts/knowledgebase-intake.md`](prompts/knowledgebase-intake.md) — the full governing prompt used to discover, admit, synthesize, publish and merge new knowledge.
- [`docs/chatgpt-setup.md`](docs/chatgpt-setup.md) — how to fork/clone the repository, connect GitHub to ChatGPT, test a manual run, and run the intake repeatedly with ChatGPT Scheduled Tasks.

The prompt lives in Git deliberately. A scheduled ChatGPT task can stay small and load the current prompt from the repository at the start of every run, so improvements to the system are versioned and automatically picked up later.

## Run briefs

Each completed intake gets a separate chat-style brief under [`briefs/`](briefs/). These are meant to be readable summaries of what the run actually taught us; the full discovery/synthesis stays under [`intakes/`](intakes/).

- [2026-12-31 — Build the comparison system before optimizing the agent](briefs/2026-12-31.md)

- [2026-12-27 — Ground obligations and compare bounded verification](briefs/2026-12-27.md)

- [2026-12-23 — Evaluate tool interfaces and preserve execution authority](briefs/2026-12-23.md)
- [2026-12-19 — Bound agent progress, incident evidence and MCP resources](briefs/2026-12-19.md)
- [2026-12-15 — Verify the requirement, boundary and implementation separately](briefs/2026-12-15.md)
- [2026-12-11 — Treat agent handoffs as versioned engineering interfaces](briefs/2026-12-11.md)
- [2026-12-07 — Promote autonomy by delivery stage](briefs/2026-12-07.md)
- [2026-12-03 — Measure discovery before buying repair autonomy](briefs/2026-12-03.md)

- [2026-11-29 — Buy missing agent capabilities, preserve durable authority](briefs/2026-11-29.md)
- [2026-11-25 — Protect whole-goal acceptance and capture direct evidence](briefs/2026-11-25.md)
- [2026-11-21 — Caller-scoped agent authority, caching and live costs](briefs/2026-11-21.md)
- [2026-11-17 — Independent evidence before autonomous scale](briefs/2026-11-17.md)
- [2026-11-13 — Three states an agent must restore or verify](briefs/2026-11-13.md)
- [2026-11-09 — Bind engineering decisions to verified versions](briefs/2026-11-09.md)
- [2026-11-05 — Narrow contracts and common identity across agents, search and tracing](briefs/2026-11-05.md)
- [2026-11-01 — Separate agent proposals from publish permissions](briefs/2026-11-01.md)
- [2026-10-28 — Narrow authority before scaling automation](briefs/2026-10-28.md)
- [2026-10-24 — Enforce agent effects; bound work before execution](briefs/2026-10-24.md)
- [2026-10-20 — Crash recovery and durable engineering workflows](briefs/2026-10-20.md)
- [2026-10-16 — Acceptance beyond the generated patch](briefs/2026-10-16.md)
- [2026-10-12 — Evaluate the reviewer, constrain the side effect](briefs/2026-10-12.md)
- [2026-10-04 — Separate adaptive behavior from authoritative state](briefs/2026-10-04.md)
- [2026-09-30 — Profile the work before optimizing it](briefs/2026-09-30.md)
- [2026-09-26 — Put guarantees in infrastructure, not in “be careful” prompts](briefs/2026-09-26.md)
- [2026-09-22 — Every autonomous claim needs identity, proof and lifecycle state](briefs/2026-09-22.md)
- [2026-09-18 — Turn organizational knowledge into executable capabilities](briefs/2026-09-18.md)

## Canonical knowledge

### Java

- [Quarkus route authorization parity](topics/java/quarkus-route-authorization-parity.md) — patch route-policy bypasses and verify authorization at the resolved endpoint.

- [Portable JVM AOT caches for containers](topics/java/portable-jvm-aot-cache.md) — avoid CPU-specific adapter crashes and verify actual image startup on mixed CPU fleets.

- [`Virtual-thread streaming with stream-source`](topics/java/stream-source-virtual-thread-streaming.md) — experiment with a closeable pull stream, bounded handoff and cancellation using 0.8.0.

- [`Switching over evolving sealed APIs`](topics/java/evolving-sealed-api-switches.md) — keep compiler exhaustiveness for hierarchies we own, but control the runtime failure path for independently evolving sealed dependencies.
- [`Java 27 hybrid post-quantum TLS 1.3`](topics/java/java-27-hybrid-tls-key-exchange.md) — canary JSSE hybrid named groups, confirm real negotiation, test middleboxes and classic fallback.
- [`Java 26 HTTP/3 with java.net.http.HttpClient`](topics/java/java-26-http3-httpclient.md) — opt into HTTP/3 with the standard client, choose fallback/discovery behavior explicitly and verify the negotiated response version on the real network path.
- [`Java 27 JFR in-process redaction`](topics/java/java-27-jfr-in-process-redaction.md) — keep selected sensitive startup data out of supported JFR events at capture time, preserve the runtime defaults and canary-test the exact coverage.

### Persistence

- [`Hibernate @Immutable`](topics/java/hibernate-immutable.md) — make an entity/attribute/collection intentionally read-only to Hibernate; for immutable-by-convention JSON/custom values, avoid unnecessary deep-copy/cache serialization with a compatible `@Mutability` plan.
- [`Hibernate @EmbeddedTable`](topics/java/hibernate-embedded-table.md) — map a complete embeddable to a secondary table without repetitive per-member table overrides in Hibernate ORM 7.2+.
- [`Hibernate ORM 7.4 core @Audited`](topics/java/hibernate-core-audited.md) — keep entity audit history in Hibernate core, query historical state through normal sessions/HQL, and optionally migrate a compatible Envers schema.

### Spring / Java

- [Thwart compiled template migration](topics/spring/thwart-compiled-template-migration.md) — pilot typed compiled MVC views against a protected behavioral and security baseline.

- [`Spring Boot outbound SSRF mitigation with InetAddressFilter`](topics/spring/spring-boot-inetaddressfilter-ssrf.md) — filter resolved outbound HTTP destinations globally or per client, with explicit CIDR policies and tests.
- [`Spring Data type-safe property paths`](topics/spring/spring-data-typed-property-paths.md) — replace compile-time-known string property names with refactoring-safe method references and typed nested paths.
- [`JSpecify + NullAway null-safety`](topics/spring/jspecify-null-safety.md) — make packages non-null by default with `@NullMarked`, mark nullable type uses explicitly and optionally fail the build on contract violations.
- [`DuckDB for set-based Spring Batch transforms`](topics/spring/spring-batch-duckdb-transforms.md) — replace large in-memory grouping/join/aggregation loops with an embedded analytical SQL step when the workload fits.

### Spring / AI

- [Spring AI MCP server resource bounds](topics/spring/spring-ai-mcp-server-resource-bounds.md) — cap sessions, idle retention and HTTP request sizes on patched releases.

- [Spring AI typed agent graphs](topics/spring/spring-ai-typed-agent-graphs.md) — compose typed agents and deterministic nodes with explicit context and replay-aware checkpoints.

- [`Spring AI durable tool confirmation`](topics/spring/spring-ai-durable-tool-confirmation.md) — park a confirmation-required turn across JVM restarts with a persistent question, exact approval binding and effect recovery.

- [`Spring AI modern MCP caller-scoped clients`](topics/spring/spring-ai-modern-mcp-client-scope.md) — choose per-request or per-principal MCP discovery/invocation identity and test private tool-list isolation, credential revocation and blocking callback resolution.
- [`Spring AI Redis semantic cache isolation`](topics/spring/spring-ai-semantic-cache-scope.md) — scope semantic cache hits to trusted user/entitlement context in Spring AI 2.1/2.0.3 and test cross-tenant collisions, TTL and bypasses.
- [`Spring AI ordered message parts and durable sessions`](topics/spring/spring-ai-session-parts-replay.md) — preserve signed reasoning and tool-call order, JDBC session events and turn-safe compaction in Spring AI 2.1 GA with replay and identity checks.
- [`Spring AI HyDE query transformation`](topics/spring/spring-ai-hyde-retrieval.md) — turn conversational questions into answer-like retrieval queries when user vocabulary does not match indexed documentation; keep the hypothetical text out of answer evidence.
- [`Spring AI structured output validation and self-correction`](topics/spring/spring-ai-structured-output-validation.md) — combine provider-native schema enforcement with bounded response validation/retry for typed LLM outputs.
- [`Spring AI ToolSearchToolCallingAdvisor`](topics/spring/spring-ai-tool-search-advisor.md) — progressively disclose tools instead of injecting a large tool catalog into every model request.
- [`Spring AI 2.1 DecisionModel typed decision gates`](topics/spring/spring-ai-typesafe-jev-decision-gates.md) — migrate Jev/TypeSafe-specific integrations to core typed decisions with refusal handling, calibrated thresholds and separate community extensions.

### Coding agents / AI protocols

- [Agent CLI contract evaluation](topics/ai/agent-cli-contract-evaluation.md) — design predictable machine interfaces and benchmark task-level commands against generic API access.

- [Compaction livelock governor](topics/ai/compaction-livelock-governor.md) — check working-set feasibility, detect stalled context epochs and checkpoint safely.
- [Progressive incident investigations (WaOps)](topics/ai/progressive-incident-investigation-waops.md) — deduplicate alerts, publish fast/deep evidence-linked reports and enforce tool risk.

- [Stage-level shadow rollout of coding-agent autonomy](topics/ai/staged-agent-autonomy-rollout.md) — calibrate each delivery stage before granting scoped authority.
- [Checkpoint-triggered code cleanup](topics/ai/checkpoint-triggered-code-cleanup.md) — compare isolated cleanup at settled subtasks against protected acceptance and artifact quality.

- [`Event-triggered infrastructure agents with PR-first plan gates`](topics/ai/event-triggered-infrastructure-agent-pr-gates.md) — investigate alerts with scoped read-only access and propose versioned IaC changes behind an independent preview, policy and deployment authority.
- [`Reference-oracle autonomous agent factory`](topics/ai/reference-oracle-autonomous-agent-factory.md) — independent reference-validated tests, issue finders and bounded fixers behind conformance and merge gates.
- [`Evidence-gated production agent quality outer loop`](topics/ai/production-agent-quality-outer-loop.md) — sample deployed trajectories, cluster recurring failures, independently verify and diagnose against immutable deployed source.
- [`Checkpoint agent sandbox OS state at turn boundaries`](topics/ai/agent-sandbox-turn-checkpoint-restore.md) — use eBPF-guided ZFS/CRIU savepoints to restore local files/processes without confusing rollback with external side effects.
- [`Revision-bound source graph navigation for coding agents`](topics/ai/revision-bound-source-graph-navigation.md) — retrieve bounded definitions, callers and impact evidence at the exact repository revision, then verify live source and tests.
- [`Compile repo agents into constrained GitHub Actions`](topics/ai/compiled-agentic-workflows-safe-outputs.md) — compile an agent workflow while mediating writes through allowlisted Safe Outputs, CI and review gates.
- [`Audit agentic CI taint from issue text to privileged scripts`](topics/ai/agentic-ci-taint-flow-gates.md) — detect Prompt-to-Agent and Prompt-to-Script flows and verify that model output remains untrusted data.
- [`Workload-owned Copilot SDK authentication`](topics/ai/copilot-sdk-workload-identity.md) — use organization installation tokens or scoped Actions credentials for unattended inference with independent repo-write gates.
- [`Durable agent tool effects and fencing`](topics/ai/durable-agent-tool-effects-and-fencing.md) — recover from worker crashes without blindly replaying ambiguous tool operations.

- [`Repository policy and trajectory compliance gates`](topics/ai/repository-policy-compliance-gates.md) — enforce applicable contribution rules on observed agent actions and final PR artifacts, not just functional tests.
- [`Compile agent-built prototypes out of production`](topics/ai/compile-out-prototype-app-variants.md) — separate sandbox and release build graphs and verify packaged artifacts contain no unfinished features.
- [`Evidence-gated coding-agent edits`](topics/ai/evidence-gated-coding-agent-edits.md) — require observable current-state evidence before edits, bind CI/tests to the exact head SHA, and verify the authoritative postcondition after merge.
- [`Narrow-contract background coding agent`](topics/ai/narrow-contract-background-coding-agent.md) — run background agents only from explicit triggers, reject underspecified tasks before editing, use a fresh-context reviewer, and preserve normal human/CI/security gates.
- [`Event-reducer orchestration for bounded coding-agent PRs`](topics/ai/event-reducer-coding-agent-orchestration.md) — pure state/event transitions, durable claims, isolated stages and bounded retries for recoverable low-risk draft-PR automation.
- [`Deterministic outer loop for coding-agent platforms`](topics/ai/deterministic-outer-loop-agent-platform.md) — keep snapshots, validation, retries, lifecycle hooks and publication under deterministic workflow control while the model handles reasoning and edits.
- [`Expose one agent harness through a stable event protocol`](topics/ai/stable-agent-harness-event-protocol.md) — keep thread/turn/item lifecycle, approvals and durable task state in one harness and expose it through a versioned bidirectional protocol to IDE, CLI, web and remote clients.
- [`Build agent-addressable application feedback loops`](topics/ai/agent-addressable-application-feedback-loop.md) — give coding agents typed inspect/navigate/act control surfaces for running apps so UI validation is not bottlenecked on screenshots, simulator clicks or human narration.
- [`Encode organizational workflows as executable agent playbooks`](topics/ai/executable-agent-playbooks.md) — package repeatable engineering work as discoverable, versioned workflows with explicit tools, permissions, deterministic gates and outputs rather than burying institutional knowledge in static prompts/docs.
- [`Ablate coding-agent harness scaffolding when models change`](topics/ai/ablate-agent-harness-scaffolding.md) — re-test planners, context resets, evaluators and other non-safety scaffolding one component at a time after model upgrades instead of preserving obsolete workarounds as cargo cult.
- [`Search-based code optimization agents with hard fitness gates`](topics/ai/search-based-code-optimization-agents.md) — use LLMs to generate candidates inside a bounded search loop; validate correctness first and, for production code, ground/freeze the fitness benchmark against real workload signals before optimizing.
- [`Layered scoped agent memory with stateless reasoning sessions`](topics/ai/layered-scoped-agent-memory.md) — keep durable memory external, scoped and versionable; use live domain artifacts such as issues/PRs as handoff state where possible, and reconstruct each reasoning session from current source-of-truth state.
- [`Engineer agent fleets with outcome-denominated unit economics`](topics/ai/agent-fleet-unit-economics.md) — benchmark models on real work and optimize cost per accepted outcome, routing bounded work cheaply while measuring context/tool-call waste and quality.
- [`Profile agent fleets by semantic operation`](topics/ai/semantic-agent-trajectory-profiling.md) — aggregate many trajectories into semantic token/time/effect profiles so harness optimization targets repeated fleet hotspots rather than anecdotal single runs.
- [`Protect shared agent platforms with workload classes and bounded recovery`](topics/ai/agent-platform-capacity-isolation.md) — inventory full agent trajectories, propagate workload identity, reserve capacity by service class and bound recovery per run and across shared dependencies.
- [`Gate coding-agent harness configuration as a supply chain`](topics/ai/agent-harness-supply-chain-gates.md) — lint persistent agent configuration at install and assembly boundaries; pin runtime tool dependencies and gate only validated, deterministic defect classes.
- [`Resolve repository instructions by target path`](topics/ai/path-scoped-repository-instructions.md) — compose only ancestor instructions relevant to the active path, refresh them as tools move through a monorepo, and bound/observe instruction context explicitly.
- [`Operation-level sandbox and temporal tool policies`](topics/ai/operation-level-agent-sandbox-policy.md) — put cross-tool, history-aware policy at trusted execution boundaries alongside OS containment; verify instrumentation coverage.
- [`Identity-scoped MCP gateway`](topics/ai/identity-scoped-mcp-gateway.md) — share remote tools across humans and bots with different identities, per-call permission checks, downstream credential brokerage and bounded catalogs.
- [`Contain coding agents at the environment boundary first`](topics/ai/environment-first-agent-containment.md) — keep filesystem, network, process and credential blast radius deterministic; treat model safety and approval dialogs as additional layers rather than the final boundary.
- [`Evaluate AI code reviewers with grounded and augmented findings`](topics/ai/reviewbench-code-review-evaluation.md) — evaluate frozen PR diffs against known and newly validated findings, with human audit and production-aligned cost/quality metrics.
- [`Precision-first multi-stage AI code review`](topics/ai/precision-first-multi-stage-code-review.md) — localize risk first, gather bounded primary evidence, use review-specific context, explicitly try to disprove candidate findings, then dedupe and publish only high-signal comments.
- [`Gate agentic security findings with localized threat models and proof`](topics/ai/agentic-security-presubmit-pipeline.md) — scan changes with live threat context, then require structural reachability or sandbox reproduction before surfacing findings or asking an agent to patch them.
- [`Bind agent approvals to the exact side effect`](topics/ai/enforcement-bound-agent-approvals.md) — require mandatory human approval at the execution boundary, bind it to exact arguments/target/identity/expiry, and revalidate before executing.
- [`Make agent side effects idempotent in the tool contract`](topics/ai/idempotent-agent-tool-side-effects.md) — attach stable logical operation keys to persistent writes, expose authoritative status, and avoid unsafe blind retries.
- [`Externalize authoritative agent telemetry`](topics/ai/external-authoritative-agent-telemetry.md) — keep model/tool/executor evidence in control-plane telemetry outside the mutable task workspace.
- [`Review AI-generated Maven build changes`](topics/ai/review-ai-generated-maven-build-changes.md) — inspect dependency tree, effective POM/settings and plugin dependencies whenever an agent changes Maven build configuration.
- [`OpenAI Programmatic Tool Calling`](topics/ai/openai-programmatic-tool-calling.md) — use generated code for bounded deterministic tool-call reduction while keeping approval-, semantic- and citation-sensitive work direct.
- [`MCP protocol upgrades and conformance`](topics/ai/mcp-protocol-upgrades-and-conformance.md) — isolate protocol-version adapters at the boundary, test old/new contracts and run the official MCP conformance suite in CI.

### Testing / API contracts

- [Historical PR coding-agent benchmark](topics/testing/historical-pr-coding-agent-benchmark.md) — reconstruct private tasks and independently score correctness, quality and cost.
- [Self-service performance baseline gates](topics/testing/self-service-performance-baseline-gates.md) — pin comparable workloads and artifacts, validate runs and guard AI-assisted analysis.

- [Specification-clause mutation testing](topics/testing/specification-clause-mutation-testing.md) — mutate requirements before generation; diagnose test gaps separately from generator insensitivity.

- [`Open-ended bug discovery evaluation`](topics/testing/open-ended-bug-discovery-eval.md) — measure evidence-grounded discovery separately from repair using frozen snapshots, protected tests and matched budgets.

- [`Protected goal-level acceptance contracts`](topics/testing/protected-goal-acceptance-contracts.md) — freeze human-reviewed behavioral fixtures and verify mandatory outcomes against one immutable artifact, not aggregate partial scores.
- [`JVM CI timeout thread dumps`](topics/testing/jvm-ci-timeout-thread-dumps.md) — capture JVM stacks before Surefire/Failsafe or CI kills hung test processes; preserve bounded diagnostics.
- [`Gate agent-generated tests with reference validity and mutants`](topics/testing/agent-generated-test-mutation-gates.md) — reject tests that pass but cannot catch independent requirement defects; pilot with TestSuiteBench and PIT.
- [`Record/replay AI model calls with request-signed cassettes`](topics/testing/ai-model-vcr-record-replay-tests.md) — record realistic Spring AI/LangChain4j provider interactions once, then use strict request-matched playback for deterministic offline CI while keeping live evals separate.
- [`Microcks Testcontainers contract testing`](topics/testing/microcks-testcontainers-contract-tests.md) — generate mocks and provider conformance tests from the same OpenAPI/AsyncAPI artifact inside local JUnit/CI tests.

### Platform / CI / dependency automation

- [PostgreSQL migration safety gates](topics/platform/postgresql-migration-safety-gates.md) — lint changes, replay populated upgrades and rehearse locking under concurrent traffic.

- [Scenario-bound fake providers](topics/platform/scenario-bound-fake-providers.md) — exercise real workflows with synthetic-only adapters and persisted failure scenarios.
- [CALM architecture contract gates](topics/platform/calm-architecture-contract-gates.md) — validate machine-readable architecture patterns and independently verify implemented controls.

- [`AWS Emulator local SDK integration tests`](topics/platform/aws-emulator-local-integration-tests.md) — run SigV4/HTTPS AWS SDK integration tests in isolated local emulator instances while retaining real-cloud fidelity gates.
- [`Client journey trace forests`](topics/platform/client-journey-trace-forests.md) — group multiple separate client/server OTel request traces under an opaque page-context ID, with coordinated sampling and privacy gates.
- [`Composable search index fragments`](topics/platform/composable-search-index-fragments.md) — project service-owned fields into a common index with shared bootstrap/CDC mapping, relationships and source-validation gates.
- [`Temporal Standalone Nexus Operations in Java`](topics/platform/temporal-standalone-nexus-java.md) — invoke one durable cross-service operation directly from Java, with stable IDs, idempotent handlers and crash recovery.

- [`Per-key write serialization with object-store replicas`](topics/platform/per-key-write-serialization-object-store-replicas.md) — coordinate only contending mutable refs, durably store immutable objects and handle stale reads explicitly.
- [`Time-window pushdown before aggregation`](topics/platform/time-window-before-aggregation.md) — use an indexed date range before grouping or paginating time-series counts; verify scan work and current-state semantics.
- [`Durable document ingestion`](topics/platform/durable-document-ingestion-pipeline.md) — recover download/parse/chunk/index stages with parser caching, callback correlation and verification.

- [`Rootless Kubernetes nodes for agent and test sandboxes`](topics/platform/rootless-kubernetes-agent-sandbox.md) — run Kubernetes 1.37+ node components in a Linux user namespace for lower-privilege agent/integration-test clusters; validate CNI/CSI compatibility explicitly.
- [`Migrate Kubernetes extended resources to DRA without changing workloads`](topics/platform/kubernetes-dra-extended-resource-migration.md) — map existing resource names to DRA `DeviceClass` objects in Kubernetes 1.37+ so device allocation can migrate node-by-node without forcing workload manifests to adopt `ResourceClaim` immediately.
- [`Migrate stored Kubernetes API objects with StorageVersionMigration`](topics/platform/kubernetes-storage-version-migration.md) — declaratively rewrite CRD/API objects to the current storage version in Kubernetes 1.37+, with observable completion gates for API-version retirement and encryption-key rotation.
- [`Scale queue-driven workloads to zero with Kubernetes HPA 1.37`](topics/platform/kubernetes-hpa-scale-to-zero.md) — use external/object metrics that survive zero Pods, verify HPA ownership of the zero state, and measure cold-start plus metrics-pipeline risk.
- [`OpenTelemetry Java agent 3.0 preview migration`](topics/platform/opentelemetry-java-agent-3-preview-migration.md) — compare database/messaging telemetry, alert units and trace topology before upgrading.
- [`Git 2.56 safe conflict staging`](topics/platform/git-2-56-safe-conflict-staging.md) — use git add --resolved to stage only currently conflicted files without leftover markers; still inspect the staged diff and tests.
- [`GitHub Actions transitive dependency lockfiles`](topics/platform/github-actions-transitive-dependency-lockfiles.md) — lock direct/transitive action commits and repository IDs, verify reproducibility, and separately guard reusable workflows.
- [`One aggregate required check for conditional GitHub Actions CI`](topics/platform/github-actions-aggregate-required-check.md) — keep path-specific CI conditional while exposing one always-present status check to branch protection and merge queues.
- [`Renovate + Gradle dependency verification metadata`](topics/platform/renovate-gradle-verification-metadata.md) — regenerate Gradle verification metadata in the same Renovate dependency-update PR with tightly allowlisted post-upgrade commands.

## Intake

- [`sources/processed.md`](sources/processed.md) — legacy deduplication ledger.
- [`sources/processed/`](sources/processed/) — append-only dated processed-source logs for newer runs.
- [`briefs/`](briefs/) — readable per-run briefs in the same style as the post-run ChatGPT summary.
- [`intakes/`](intakes/) — editorial run syntheses: what changed in our engineering model, what was added/rejected, and experiments worth trying.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — canonical admission and entry rules.
