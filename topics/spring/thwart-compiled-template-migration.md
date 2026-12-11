# Migrate legacy Spring MVC templates to compiled, typed views with Thwart

## What it is / use when

Thwart is an experimental compiled template engine from Chainguard Project Theseus (2026-11-24). It targets legacy servlet Spring applications that need to remove runtime template-expression interpretation without a full UI rewrite. It generates Java at build time; a template receives declared data rather than arbitrary application objects. Consider mature compiled engines such as JTE for greenfield applications. Do not treat this source-only prototype as a supported production dependency.

## Build and migrate a single page

Review the source and pin an upstream commit in a disposable build environment. The upstream README describes source build using JDK 21+ and Maven 3.9+:

~~~bash
git clone https://github.com/chainguard-project-theseus/thwart.git
cd thwart
# checkout the reviewed commit before running the build
mvn -B -ntp install -DskipTests
~~~

The resulting local version is 0.1.0-SNAPSHOT. Add dev.chainguard.thwart:thwart-spring-boot-starter for Jakarta servlet applications (Boot 3+), or thwart-spring-boot-starter-javax for older servlet APIs. Configure the dev.chainguard.thwart:thwart-compiler annotation processor at the same version; merge with existing processors rather than replacing them.

~~~xml
<compilerArgs combine.children="append">
  <arg>-Athwart.templates=${project.basedir}/src/main/resources/templates</arg>
  <arg>-Athwart.package=com.example.templates</arg>
</compilerArgs>
~~~

Add thwart-maven-plugin's check goal so template-only changes trigger compilation. Use the upstream setup guide for full configuration. The project claims Java 8+ app runtime support, Spring MVC 4.3+/Boot 1.5+; it does not support WebFlux.

Example view at src/main/resources/templates/greeting.html:

~~~html
<html xmlns:t="https://thwart.chainguard.dev"
      t:params="String name">
  <body><h1 t:text="name">Guest</h1></body>
</html>
~~~

A controller supplies the name model attribute and returns "greeting". Move formatting/business logic into Java, use contextual escaping and external event listeners rather than inline JavaScript handlers. The new resolver can precede the old resolver to migrate incrementally. Unmigrated views remain outside the new security model.

## Make agent-assisted migration independently verifiable

Before editing, capture authenticated route fixtures and expected DOM with Thwart's migration CLI (upstream spelling: thwart-migrate record / thwart-migrate compare; use the pinned tool's help for flags). Store baselines outside the agent write scope. Include different roles, locale, forms, validation errors and state transitions. Treat legacy defects as explicit exceptions rather than blindly copying them.

Run a clean build and original tests, then compare DOM, browser console and behavior against the baseline. Add targeted escaping, URL, CSP, CSRF, auth and JavaScript interaction checks. Fail if the agent weakens tests, disables CSP, introduces unsafe raw output, or leaves an old-engine fallback on an intended migrated route. Keep an explicit allowlist of reviewed intentional differences. Only remove the old dependency after route inventory and coverage confirm the migration.

The project also ships agent instructions and actionable compiler errors. This is a transferable library-migration pattern: distribute a migration skill, precise compiler diagnostics and an independent parity harness, not just a replacement API.

## Evidence / limitations

The upstream README reports its November 22 run (commit 6329e7d4): all ten larger apps built and passed existing tests, yet only one passed strict migration checks; none of six held-out larger apps passed strictly. Overall nine of eighteen apps passed strictly, including development apps used to shape the implementation. That is a strong reason not to accept an agent-generated migration on a green build alone.

Vendor rendering microbenchmarks reported 19–42x speedups versus Thymeleaf, but end-to-end results ranged from essentially flat on one PetClinic configuration to about 2.5x for jpetstore. Some older PetClinic tail-latency configurations regressed. Neither measurement predicts our application. The security argument concerns compiled template interpretation and documented escaping/CSP coverage, not arbitrary client JavaScript, authorization, SQL injection or other application vulnerabilities.

## Experiment

Migrate three representative views in a disposable Spring MVC project: simple text, role-dependent form, interactive fragment. Measure strict parity, browser errors, build time, latency and allocation. Deliberately introduce a missing model field and a template-only edit; verify build diagnostics. Test special characters, hostile URLs as inert data, invalid form submissions and old-engine fallback. Require all approved behavior and security checks before any rollout. Not executed locally.

## Sources

- https://www.chainguard.dev/unchained/project-theseus-thwart-removes-template-injection-from-java-web-apps
- https://github.com/chainguard-project-theseus/thwart (moving main; includes setup and migration results)

## Related

- [Protected goal-level acceptance contracts](../testing/protected-goal-acceptance-contracts.md)
- [Reference-oracle agent factory](../ai/reference-oracle-autonomous-agent-factory.md)
