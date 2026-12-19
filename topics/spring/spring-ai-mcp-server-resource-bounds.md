# Bound Spring AI MCP server sessions and request bodies

## What it is / use when

Spring AI 2.1.1 and 2.0.4 (18 December 2026) address resource-exhaustion vulnerabilities in legacy Streamable HTTP session retention and WebMVC MCP request handling. Use when exposing MCP over HTTP, especially to clients outside a trusted network. Modern stateless MCP has no legacy session lifecycle; it still needs ingress limits, auth, and concurrency control.

## Implementation

Upgrade the Spring AI BOM to 2.1.1 (Boot 4.2.1 baseline) or 2.0.4 (Boot 4.1.4 baseline) or a later supported patched release. Verify resolved dependencies rather than just the declared BOM:

~~~bash
./mvnw dependency:tree -Dincludes=org.springframework.ai:*,io.modelcontextprotocol.sdk:*
~~~

CVE-2026-59490 introduces these Streamable HTTP server settings:

~~~yaml
spring:
  ai:
    mcp:
      server:
        streamable-http:
          max-sessions: 500
          session-idle-timeout: 5m
~~~

The example values are a starting point for load testing, not vendor recommendations. Fixed defaults are 10000 and 30m; a zero idle timeout disables eviction. Size from measured per-session heap and peak concurrency, with headroom for non-session workload. For a temporarily pinned affected deployment, Spring's advisory describes defining the transport provider bean and setting maxSessions and sessionIdleTimeout on its builder.

For CVE-2026-59493, bound request bytes at a trusted ingress before parsing/buffering, including unknown-length requests; require authentication and per-principal rate limits. An example NGINX location (choose path, size and upstream to match deployment):

~~~nginx
location /mcp {
    client_max_body_size 1m;
    proxy_pass http://mcp_backend;
}
~~~

Do not expose a bypass route directly to the origin. Coordinate proxy streaming timeouts/buffering with SSE behavior; the example is only a request-size limit. Bound concurrent active requests and downstream tool execution separately. Global session caps cannot by themselves prevent one authenticated user from exhausting all capacity.

The same maintenance releases fix CVE-2026-59491 in ParagraphPdfDocumentReader. Do not feed untrusted PDFs to affected versions; even patched ingestion should use byte/page/time/heap budgets and isolated workers where appropriate.

## Verification

Run only against an isolated test server with synthetic clients and a deliberately small session cap. Check:

- Idle session reclamation and admitted/rejected counts after the configured TTL; verify active sessions and normal reconnects still work.
- An extra session at capacity is rejected without unbounded heap growth; freed capacity is usable again.
- Oversized normal and chunked request bodies are rejected at the ingress and cannot reach the parser, including attempts against an alternate origin route.
- Auth failures and over-quota clients cannot starve legitimate callers. Check HTTP/SSE streaming, cancellation, server restart and client recovery.
- Record heap/GC, p95 latency, active sessions, rejected requests and per-caller concurrency under matched traffic. Repeat on the exact patched dependency versions.

## Compatibility and caveats

Advisory affected ranges: session limits 2.1.0 and 2.0.1–2.0.3; WebMVC body handling 2.1.0 and 2.0.0–2.0.3. The settings above are for sessionful Streamable HTTP server starters, not modern MCP client scope or arbitrary servlet endpoints. Keep authorization at each tool invocation. Pin model IDs explicitly during the upgrade: the release changes default OpenAI chat/image models, so rerun model-dependent acceptance tests.

## Sources

- Spring AI maintenance release (2026-12-18): https://spring.io/blog/2026/12/18/spring-ai-2-1-1-and-2-0-4-available-now/
- Session retention advisory (2026-12-17): https://spring.io/security/cve-2026-59490/
- WebMVC request limit advisory: https://spring.io/security/cve-2026-59493/
- PDF reader advisory: https://spring.io/security/cve-2026-59491/

## Related

- [Caller-scoped modern MCP clients](spring-ai-modern-mcp-client-scope.md)
- [Agent platform capacity isolation](../ai/agent-platform-capacity-isolation.md)
