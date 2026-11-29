# Park and resume Spring AI tool calls across process restarts

## What it is / use when

Spring AI 2.1 GA can pause its automatic tool loop before a confirmation-required call. Spring AI Community Session Extensions 0.11.0 adds persisted turn status and a pending question to the session event log. Use it when approval may take hours or arrive at another service instance; no blocked HTTP request, thread or live model session is required. Core confirmation and the community extension have different release/support lifecycles.

## Implementation

Use Spring Boot 4.2 / Spring AI 2.1.0 BOM and the JDBC session starter; add the separately versioned community dependency:

~~~xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
<dependency>
  <groupId>org.springaicommunity</groupId>
  <artifactId>spring-ai-session-turn-advisor</artifactId>
  <version>0.11.0</version>
</dependency>
~~~

Mark sensitive methods with `@Tool(description = "Publish reviewed draft", requiresConfirmation = true)`. For external tools set `spring.ai.tools.confirmation.tools=publishDraft`; add a `ToolCallConfirmationPolicy` bean for argument-dependent rules. The rules are additive. If any call in a model reply needs confirmation, the entire reply's tool batch waits. With core alone use `chatResponse()`, inspect `ToolCallDecisions.awaitingDecision(reply)`, store the original prompt/reply server-side and resume through `ToolCallingManager.executeToolCalls(prompt, reply, decisions)`. Text alone can be empty on pause.

For the durable variant configure the ChatClient with the community turn advisor and session memory as in the linked demo (JDBC session repository; initialize schema only in development, use explicit migrations in production). The approval endpoint receives an opaque application question ID, not a model response or client-supplied tool arguments. After checking ownership and approval authority, retrieve the pending question:

~~~java
// Excerpt: agent is the configured ChatClient; sessions is SessionService.
// approved is a server-validated decision for this exact stored question.
TurnService turns = new TurnService(sessions);
if (turns.status(sessionId).isParked()) {
    var question = ToolConfirmationQuestion.from(turns.pendingQuestion(sessionId));
    var decisions = question.toolCalls().stream()
        .map(call -> !call.awaitingDecision() || approved
            ? ToolCallDecision.allow(call.key())
            : ToolCallDecision.deny(call.key(), "Declined"))
        .toList();
    var response = agent.prompt()
        .advisors(TurnStatusAdvisor.decisions(sessionId, new ToolCallDecisions(decisions)))
        .call().chatResponse();
    // Check whether another question parked the turn; do not infer completion from text.
}
~~~

This illustrates a single authorized yes/no decision over a displayed batch. For independently approved calls use a server-side map keyed to each stored call. No new user prompt is needed for resume. New user text cancels pending calls via denials in the extension; an unanswered question has no built-in expiry. Keep UI status separate from generated answer text.

## Production hardening (proposed application controls)

- Persist question UUID, session and turn identity, exact tool/args digest, requester, authorized approver, policy version, expiration and monotonically increasing state version. Reject cross-session, stale, expired or changed questions. Bind the execution grant to the operation, not merely the tool call key.
- Use an atomic claim of a parked question and serialize new user messages versus approval. Revalidate permission and live resource state at the actual tool boundary. Do not expose another unguarded write path or grant the model a reusable privileged credential.
- The extension records the decision before executing and refuses duplicate resumes; the core low-level execution API can repeat effects. A recorded decision is not proof of completion. Supply an idempotency key and reconcile an ambiguous external effect against its authoritative status. Use an application lease/fencing strategy for abandoned running turns; do not blindly replay a timed-out operation.
- On 0.11.0 there is no running-turn lease, and old decisions can match a newer question when a model omits tool IDs. Use the application question UUID/version as a mandatory gate and explicitly expire/interrupt abandoned turns after reconciliation. Treat denial text as untrusted input.
- Keep provider-specific ordered message parts intact and restrict session data to its authenticated owner.

~~~text
RUNNING -> PARKED(question, version)
PARKED -> DENIED / EXPIRED -> resume without effect
PARKED -> CLAIMED (authorized CAS + exact binding)
CLAIMED -> EFFECT_CONFIRMED -> continue model turn
CLAIMED -> EFFECT_UNKNOWN -> reconcile (never blindly retry)
~~~

## Evidence / experiment

The Spring post dated 2026-11-24 demonstrates a process exit while parked and resumption in another JVM using a file-backed H2 store. It is not proof of distributed exactly-once execution. Test with two replicas and PostgreSQL: park, kill A, approve in B; concurrent double approve; old approval after a second question; new message racing approval; policy revoked while waiting; crash before and after the external write; expiry and denial. Require zero unauthorized/duplicate writes, accurate parked status and an explicit unresolved-effect state. Record resume latency and stuck-turn recovery time. Use a harmless mock external service first.

## Sources

- https://spring.io/blog/2026/11/24/spring-ai-tool-call-confirmation-park-resume/
- https://docs.spring.io/spring-ai/reference/2.1-SNAPSHOT/tools/confirmation.html (moving reference; verify against pinned GA)
- https://spring-ai-community.github.io/spring-ai-session-extensions/latest/

## Related

- [Ordered message parts and durable sessions](spring-ai-session-parts-replay.md)
- [Exact side-effect approvals](../ai/enforcement-bound-agent-approvals.md)
- [Durable tool effects and fencing](../ai/durable-agent-tool-effects-and-fencing.md)
