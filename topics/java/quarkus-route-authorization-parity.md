# Verify route authorization at the resolved endpoint

## What it is
HTTP security policy and request routing must agree on which endpoint and method a request reaches. A path filter at one layer is not proof that the invoked handler enforces the same permission. Two critical Quarkus Vert.x HTTP issues (CVE-2026-121844 and CVE-2026-121840) demonstrate this failure class in December 2026.

## Immediate action for Quarkus
Upgrade affected streams to at least the following fixed releases (or newer supported patched releases):
| Stream | Affected versions | Fixed |
|---|---|---|
| 3.33 LTS | 3.33.2.1–3.33.5 | 3.33.5.1 |
| 3.40 LTS | 3.40.0–3.40.2 | 3.40.2.1 |
| 4.0 | 4.0.0–4.0.2 | 4.0.2.1 |

Check the resolved platform BOM and deployed artifact, not just a source property. Quarkus identifies applications relying solely on Keycloak policy enforcement, or particular combinations of HTTP path permissions and method-limited permit rules, as affected. Resource-level authorization annotations are not affected by these specific bypasses. The vendor recommends upgrading rather than relying on workarounds.

## Reusable implementation rule
- Declare sensitive operations with a resource/method-level authorization check as a separate layer where supported. For example, on a Jakarta REST method use `@RolesAllowed("admin")` from `jakarta.annotation.security.RolesAllowed`; dynamic ownership/tenant checks still belong in the domain or service layer.
- Keep ingress route policy and handler-level policy synchronized; use deny-by-default for unclassified operations.
- Reject ambiguous request targets consistently; do not silently decode or normalize at several independent layers. The patched Quarkus releases return HTTP 400 for ambiguous paths when a security extension is installed, before authentication and authorization.
- For legitimate arbitrary path-like data, use a query parameter or request body as appropriate, validating it independently. Do not weaken path validation to preserve an unusual client encoding.

## Regression matrix (local or authorized staging)
Run through the actual proxy and application stack as well as directly against the service. For each sensitive handler test anonymous, permitted and wrong-role principals; ordinary canonical paths, rejected ambiguous inputs, overlapping route policies and allowed/disallowed HTTP methods. Verify response, actual handler invocation and absence of unauthorized data or mutations, not only status. Use a raw-request-capable test client so test libraries cannot silently normalize the cases before sending them. Test legitimate paths on the patched version to catch compatibility regressions. Use synthetic data and no real side effects.

For an admin read endpoint a basic Quarkus test can use RestAssured:
~~~java
given().when().get("/admin/report").then().statusCode(401);
~~~
This assumes the endpoint uses an authentication mechanism returning 401 for anonymous callers. Check the actual mechanism, and add wrong-role, authorized and ambiguity cases; the single assertion is not a complete security test. Test the packaged artifact, including native mode if deployed that way.

## Why / limitations
An edge proxy can normalize differently than the application; handler checks add independent protection, but role annotations are not object-level authorization and do not replace the patched framework. A successful response for an authorized principal does not prove a denial works. The version table is scoped to the vendor announcements, not an assertion about all historical versions or other frameworks. No application was tested in this intake.

## Sources
- Quarkus 3.33.5.1, 2026-12-15: https://quarkus.io/blog/quarkus-3-33-5-1-released/
- Quarkus 3.40.2.1, 2026-12-15: https://quarkus.io/blog/quarkus-3-40-2-1-released/
- Quarkus 4.0.2.1, 2026-12-16: https://quarkus.io/blog/quarkus-4-0-2-1-released/

## Related
- [Protected goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
- [Architecture contract gates](../platform/calm-architecture-contract-gates.md)
