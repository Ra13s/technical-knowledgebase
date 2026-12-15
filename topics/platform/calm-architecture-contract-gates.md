# Validate architecture declarations with FINOS CALM patterns and controls

## What it is / use when

FINOS Common Architecture Language Model (CALM) expresses nodes, relationships, flows and controls as machine-readable JSON. Use a reusable JSON Schema pattern to check required topology and control declarations before a PR is reviewed. Give coding agents a compact, versioned architecture map rather than requiring them to infer every boundary from raw source.

CALM validates declarations, not the actual runtime. Use it alongside code-level dependency tests, deployment configuration checks and runtime probes.

## Pilot: one service boundary

Use a vetted, pinned @finos/calm-cli version and matching schema release. The official tutorial uses CALM 1.3. Keep the approved pattern, control schema and resolver mapping in a protected policy snapshot; allow the implementer to propose changes to the service architecture only.

~~~text
policy/patterns/service.pattern.json
policy/controls/encryption.requirement.json
policy/url-mapping.json
architectures/service.architecture.json
~~~

The following is an illustrative fragment to merge into the organization's CALM pattern at the relevant relationship schema (not a complete CALM document). Require both the control object and its intended requirement ID; simply validating existing controls will not catch omission.

~~~json
{
  "required": ["controls"],
  "properties": {
    "controls": {
      "required": ["security"],
      "properties": {
        "security": {
          "required": ["requirements"],
          "properties": {
            "requirements": {
              "contains": {
                "required": ["requirement-url"],
                "properties": {
                  "requirement-url": {
                    "const": "https://controls.example.com/encryption.requirement.json"
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
~~~

The linked requirement extends CALM's control-requirement schema and includes required control-id, name, description and minimum TLS version; constrain the version with const "1.3" if that is the approved organizational policy. An architecture supplies the corresponding config (or config-url) with those values. Use the official tutorial for complete node/relationship and control schema shapes, not a guessed schema.

Map the control URI to a versioned local file, plus other schema references as needed. For example, the JSON mapping includes an entry from https://controls.example.com/encryption.requirement.json to policy/controls/encryption.requirement.json relative to the invocation working directory (verify in the pinned CLI).

~~~bash
# Install the pinned tool via reviewed package-lock.json and npm ci.
# Run from the repository root with the approved policy snapshot materialized.
./node_modules/.bin/calm validate \
  -p policy/patterns/service.pattern.json \
  -a architectures/service.architecture.json \
  -u policy/url-mapping.json --strict -f junit -o calm-results.xml
~~~

Configure trusted CI to use the validator exit code and retain its report against the exact artifact/policy revision. Pin all schemas and control references, restrict remote resolution or vendor local copies, and reject unresolved required documents. Do not give untrusted PR code credentials or allow it to change the validator, pattern, or remote host allowlist. If the CLI version cannot reliably resolve the same artifacts locally and centrally, stop rather than accept inconsistent results.

### Complement the model with actual implementation checks

A declared TLS setting does not establish that the driver verifies certificates or that deployed traffic uses TLS. Require a second gate for applicable controls, for example:

- Test the actual Spring Boot outbound client/driver with a server lacking acceptable TLS or certificates; verify the connection fails.
- Extract service dependencies from build/runtime configuration or ArchUnit rules and compare against approved edges. Flag an unmodeled edge, stale declaration or unknown coverage for review.
- Keep architecture IDs stable. Version exceptions with owner, reason and expiration. Pattern and control changes require architecture/security approval separate from ordinary service changes.

An agent reads the approved pattern and current architecture, proposes an architecture diff with the code change, runs validation for feedback and attaches evidence. A trusted independent runner re-validates. Registry ingestion may classify resources by directory names even if local CLI validation succeeds; test the registry round trip if using CALM Hub.

## Experiment and caveats

Start with one Spring service and one forbidden dependency or required transport control. Create negative fixtures: missing control, weak declared value, unresolved URI, compliant declaration with intentionally noncompliant runtime, and unexpected service edge. Require the first three to fail the declaration gate and the last two to fail the implementation gate (or an explicit withheld verdict if discovery is incomplete). Compare reviewer minutes and false positive counts over ten PRs before mandating broader use.

The December 11 InfoQ article is practitioner evidence, not a measured productivity study. CALM has schema/version authoring cost, registry conventions and cross-repository reference challenges; it complements rather than replaces service catalogs and runtime inventories.

## Sources

- FINOS CALM validate CLI: https://calm.finos.org/calm-cli/validate/
- Controls and patterns tutorial: https://calm.finos.org/tutorials/build-a-calm-architecture/converting-controls/
- Control model: https://calm.finos.org/core-concepts/controls/
- Akshar Prabhu Desai, InfoQ, 2026-12-11: https://www.infoq.com/articles/architecture-as-code-finos-calm/

## Related

- [Repository policy compliance gates](../ai/repository-policy-compliance-gates.md)
- [Revision-bound source graph navigation](../ai/revision-bound-source-graph-navigation.md)
- [Protected goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
