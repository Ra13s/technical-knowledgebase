# Spring AI Agent: typed graphs, context propagation and checkpoints

## What it is / use when

Spring AI Agent 0.8.0 (announced 2026-12-03) is an incubating abstraction over Spring AI 2.1. Use it for JVM workflows where model reasoning is only one part of a typed graph containing deterministic nodes, subagents and human decisions. Avoid introducing a graph for a single straightforward ChatClient call. The planned integration into Spring AI 3.0 in May 2027 is a roadmap, not a released feature.

## Dependencies and primitives

Add to a compatible Spring AI 2.1 project (Spring Initializr offers an experimental option):

~~~xml
<dependency>
  <groupId>org.springframework.experimental.ai</groupId>
  <artifactId>spring-ai-agent</artifactId>
  <version>0.8.0</version>
</dependency>
~~~

Add separate artifacts spring-ai-agent-checkpoint and spring-ai-agent-session (same group/version) for checkpointing and conversation storage. The upstream project build requires JDK 17.0.19 or later; verify the exact Boot/BOM combination and use Java 21+ for virtual threads. A2A client/server modules are optional, not necessary for in-process agents.

- `Agent<I,O>`: typed input and output, result(input) for synchronous completion and run(input) for asynchronous execution.
- ChatClientAgent: adapt a ChatClient to a typed agent; non-`String` output uses structured output.
- ModelGraphAgent: combine model/tool loops with deterministic nodes and interrupts.
- GraphAgent: orchestrate agents as nodes, selecting subsequent nodes through graph edges rather than letting the model choose every handoff.
- AgentNodes.parallel and SelectionPolicy: select all, first, firstMatching or a bounded quorum; use parallelism only where independent work warrants it.

## Example: a review report followed by a deterministic check

Illustrative Java excerpt using documented builder APIs; application records, clients and validation functions must be supplied.

~~~java
Agent<String, ReviewReport> reviewer =
    ChatClientAgent.of(reviewClient, ReviewReport.class);

var check = Node.builder("validate")
    .inputType(ReviewReport.class)
    .outputType(VerifiedReport.class)
    .action(ReviewValidator::validate)
    .build();

var graph = Graph.builder()
    .inputType(ReviewReport.class)
    .outputType(VerifiedReport.class)
    .build(g -> g.edge(g.start, check).edge(check, g.end));

var verifier = GraphAgent.builder(graph).build();
var report = reviewer.result(frozenDiff).output();
var verified = verifier.result(report).output();
~~~

The validator must check the actual candidate SHA, evidence paths and severity rules, not trust a typed model result as fact. A graph may include an interrupt using AgentNodes.interrupt for a flagged result. A typed approval answer still needs an authenticated application-level decision bound to the exact operation.

Use narrow tools and independently scoped credentials for each role. Choose DELEGATED propagation where the parent needs the request and result in its conversation; use FORKED for parallel branches where only results should be joined. Neither context mode is an authorization boundary. Pass authenticated caller information via trusted execution attributes, not model arguments; reestablish it on resume.

## Execution and recovery

Enable SessionFeature(sessionService) and CheckpointFeature(checkpointStore) on the top-level agent builder. Hooks run synchronously at lifecycle boundaries, interceptors wrap operations and listeners observe asynchronously. Use synchronous enforcement for mandatory checks; an async listener cannot reliably prevent an effect.

The upstream design describes checkpoints after nodes and completed ChatClientAgent tool rounds. The run identity is distinct from the conversation/session identity. On interruption, resumeResult(runId, answer) or resumeRun(runId, answer) resumes the run; completed checkpoints are removed on success. The provided in-memory and file stores are not a distributed lease or transaction manager.

~~~text
run ID + session ID + graph version + authenticated principal
  -> model proposal -> deterministic validation -> checkpoint
  -> optional authorized decision -> scoped effect -> reconciliation
  -> final independent evidence / result
~~~

On recovery, graph edges may be traversed again, so predicates and transformers must be pure. An interrupted node can rerun, and a parallel node is replayed as a unit. Never place a non-idempotent external effect inside an unguarded replayable node. Persist a stable effect ID, reconcile unknown outcomes, and serialize concurrent resumes in application storage. Pin graph/schema versions or supply a migration/rejection policy for outstanding runs.

Streaming events are observation, not acceptance. A guardrail applied to the completed node cannot retract text already sent to a client. Buffer sensitive output until validated. The upstream design also notes limits around repeated subagent-as-tool names and thread-local propagation in parallel branches; confirm behavior on the pinned version.

## Prototype experiment

Use upstream offline ScriptedChatModel integration tests as starting points (MultiAgentCompositionTests, HumanInTheLoopTests, RunIdentityTests, ParallelTests). Build a read-only reviewer graph first. Check invalid structured output, stale revision, missing evidence, canceled branch, crash before and after a checkpoint, double resume, revoked principal, and late output rejection. Add a mock idempotent write only after these pass. Compare against a plain ChatClient + Java state machine by replay correctness, implementation effort, p95 latency and cost. No local execution of this recipe yet.

## Sources

- Spring announcement: https://spring.io/blog/2026/12/03/spring-ai-agent-announcement/
- Modules and offline tests: https://github.com/spring-projects-experimental/spring-ai-agent
- Design (moving main; verify against release): https://github.com/spring-projects-experimental/spring-ai-agent/blob/main/DESIGN.md

## Related

- [Durable tool confirmation](spring-ai-durable-tool-confirmation.md)
- [Virtual-thread streaming](../java/stream-source-virtual-thread-streaming.md)
- [Durable effects and fencing](../ai/durable-agent-tool-effects-and-fencing.md)
- [Deterministic outer loop](../ai/deterministic-outer-loop-agent-platform.md)
