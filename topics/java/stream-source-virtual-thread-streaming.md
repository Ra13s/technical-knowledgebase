# Consume data streams imperatively with stream-source and virtual threads

## What it is / use when

Spring's experimental, framework-independent stream-source library supplies a closeable pull-style stream, producer/consumer handoff and JDK Flow interoperability. Try it in Java services consuming SSE, token streams or other incremental network data when an imperative virtual-thread stack is already in use and Reactor is not otherwise needed. It is not a reason to migrate a working reactive service.

## Version and setup

The 1 December 2026 announcement and Maven Central identify **0.8.0**. Java 17 is the library baseline, with virtual threads used by default on Java 21+. Prefer JDK 25 for a pilot. The only required dependencies are JSpecify and SLF4J; Spring Framework itself is not needed.

~~~xml
<dependency>
  <groupId>io.spring.streamsource</groupId>
  <artifactId>stream-source</artifactId>
  <version>0.8.0</version>
</dependency>
~~~

## Implementation shape

The following fragments use documented API names; source creation and business processing are application-specific, and these fragments have not been compiled here.

~~~java
// incoming is an application-provided Source<String>.
try (var stream = incoming) {
    while (stream.receiveNext()) {
        process(stream.next());
    }
}
~~~

Receive is blocking; false signals end of stream. Read the current item only after successful receive. Scope resource ownership with try-with-resources, including early exit and exceptions.

A direct source couples producer advancement to consumer work. When downstream processing makes I/O calls and you need independent producer progress, introduce the library's task/handoff abstraction:

~~~java
// incoming is an application-provided Source<String>.
var producerTask = SourceTask.fromSource(incoming);
try (var stream = producerTask.start()) {
    while (stream.receiveNext()) {
        process(stream.next());
    }
}
~~~

~~~text
upstream source -> producer task -> Exchange (Sink / Source)
                                   -> consumer virtual thread
                                   -> processing and close
~~~

The main Exchange implementation uses a blocking queue to mediate unequal rates. Configure a finite handoff capacity if the selected implementation exposes one; verify the actual version's capacity/default before rollout. Do not accumulate unbounded tokens or events in application buffers. A bound on item count is not a bound on bytes: cap item size and aggregate concurrency too.

For interoperability use the JDK java.util.concurrent.Flow adapters documented in the library rather than assuming it already provides an org.reactivestreams or Reactor integration. Verify adapter lifecycle and demand behavior. Keep the library behind an application-owned stream boundary to isolate API changes.

## Cancellation and failure gates

- Assert normal ordered delivery, empty-stream completion and upstream error propagation.
- Break after one item, close, and verify upstream network subscription and producer task terminate within a deadline; repeat when the producer is blocked on handoff and when the consumer is blocked on receive. Test interruption and timeout explicitly.
- Run a fast producer with a slow consumer; instrument memory, queue occupancy and blocked time. Establish a finite buffer and maximum concurrent streams before serving real traffic.
- Do not retry a partially delivered LLM/SSE stream as though it never emitted anything. Define deduplication/resume rules at the application protocol level, or surface an explicit partial failure.
- Virtual threads do not make CPU work free or remove downstream connection/pool limits. Do not block a reactive event-loop thread; place the blocking adapter on an appropriate execution boundary. Capture tenant identity and trace context explicitly across producer/consumer tasks.
- Check 0.8.0 implementation semantics against the source before depending on cancellation behavior; the linked design docs track main and can change.

## Experiment

Build one bounded SSE consumer behind an application interface; compare a direct source, independent producer task and existing Reactor/client implementation using identical upstream latency, item sizes and cancellation scenarios. Measure throughput, p95 delivery latency, heap, peak concurrent connections and time until upstream closes. Use a slow-client and cancellation storm test. Adopt only if it reduces complexity without worsening lifecycle or resource behavior.

## Compatibility and evidence

This is a pre-1.0 experimental API, not a standardized JDK channel. Spring's published roadmap targets stream-source 1.0 and Spring AI 3.0 / MCP SDK integration in May 2027, Spring Framework 7.2 support later in 2027. These are plans, not shipped integration in Spring AI 2.1 or Boot 4.2. The announcement and project documentation establish API intent, not comparative performance or production maturity.

## Sources

- https://spring.io/blog/2026/12/01/stream-source-announcement/
- https://central.sonatype.com/artifact/io.spring.streamsource/stream-source
- https://github.com/spring-projects-experimental/stream-source
- https://github.com/spring-projects-experimental/stream-source/blob/main/DESIGN.md
- https://github.com/spring-projects-experimental/stream-source/blob/main/CANCELLATION.md

## Related

- [JVM timeout thread dumps](../testing/jvm-ci-timeout-thread-dumps.md)
- [Durable Spring AI session replay](../spring/spring-ai-session-parts-replay.md)
