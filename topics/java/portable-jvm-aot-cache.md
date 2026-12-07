# Build portable HotSpot AOT caches for container images

## What it is / use when

A JVM ahead-of-time cache can accelerate startup, but a JDK 25 cache containing CPU-specific adapters can crash on a less capable CPU even within the same architecture. For prebuilt Spring Boot images deployed to mixed CI or cloud fleets, keep cached machine code out unless CPU compatibility is assured.

Axelix reported startup SIGILL on ARM64 without SVE and x86-64 without AVX, then removed CPU-specific adapter caching while retaining the other cached data. Adoptium issue 1507 independently records a similar crash and confirms the adapter-disable workaround.

## Version decision

- Upgrade early JDK 25 builds to a supported patched vendor build. The OpenJDK 25.0.5 fix disables adapter caching by default rather than backporting feature matching; confirm your distribution has the fix.
- If stuck on an earlier JDK 25 build, explicitly disable adapters at assembly; the Adoptium reporter also confirmed disabling them for training/runtime. Rebuild old caches; don't just swap the runtime binary.
- JDK 27 reportedly stores CPU features and discards incompatible machine code while retaining other cached data. Exact feature matching can still make cached code of little value on heterogeneous nodes. Confirm on your vendor build; the upstream ticket pages were inaccessible during intake.
- This is HotSpot AOT cache (Leyden), not GraalVM native image or Spring AOT bean generation. Preserve application/classpath, JDK distribution/build, OS and architecture identity across assembly and runtime.

## Recipe: explicit two-phase build on JDK 25

Use the identical JDK image digest for training/assembly/runtime, per target architecture. The example assumes an executable Spring Boot jar and a disposable training profile that exits cleanly after representative initialization (verify this for your app).

~~~sh
java -XX:+UnlockDiagnosticVMOptions -XX:-AOTAdapterCaching   -XX:AOTMode=record -XX:AOTConfiguration=app.aotconfig   -jar app.jar --spring.context.exit=onRefresh

java -XX:+UnlockDiagnosticVMOptions -XX:-AOTAdapterCaching   -XX:AOTMode=create -XX:AOTConfiguration=app.aotconfig   -XX:AOTCache=app.aot -jar app.jar

java -XX:+UnlockDiagnosticVMOptions -XX:-AOTAdapterCaching   -XX:AOTMode=auto -XX:AOTCache=app.aot -jar app.jar
~~~

Use a clean training shutdown or application-specific workload instead of the on-refresh shortcut when the startup profile is insufficient. Train without customer data, real credentials or production side effects; isolate network and dependencies. For single-command recording with AOTCacheOutput, assembly is a child JVM: explicitly propagate relevant assembly flags with JDK_AOT_VM_OPTIONS as documented, or use the two-step form.

Check flag availability for the exact JVM:

~~~sh
java -XX:+UnlockDiagnosticVMOptions -XX:+PrintFlagsFinal -version | grep AOTAdapterCaching
java -Xlog:help
~~~

Use appropriate AOT/class-loading log selectors for the actual JDK, and verify cache use rather than inferring it from a successful start. Production auto mode is deliberate: cache incompatibility should not turn into a service outage. In CI also test a required-cache mode (JDK 25 on; JDK 27 required) to detect unexpected cache rejection.

## Verification matrix

Build once per architecture, then start the same image digest on multiple CPU-feature baselines (real representative hosts preferred; emulation as a supplemental test). Check exit status, readiness/health, representative requests and logs, not just container creation. Include a no-cache control and an incompatible-cache test; retain a cache-off rollout option. Use a single-JDK image pair with a controlled classpath; never promote an image that crashes or silently fails application acceptance. Record startup p50/p95, first-request latency, memory and image size on each target.

Axelix reported local context refresh around 7.3 s without cache vs 5.4 s after its fix; this is one local observation, not a portable performance guarantee. Separate CPU architectures are not sufficient to guarantee feature compatibility. Do not prescribe AVX or SVE restrictions universally.

## Sources

- Axelix maintainer report, republished 2026-12-01: https://foojay.io/today/aot-cache-sigill/
- Adoptium issue and upstream fix confirmation: https://github.com/adoptium/adoptium-support/issues/1507
- JDK 25 java command: https://docs.oracle.com/en/java/javase/25/docs/specs/man/java.html
- JDK 27 java command: https://docs.oracle.com/en/java/javase/27/docs/specs/man/java.html
- Upstream identifiers (reported by maintainers, not directly retrieved): JDK-8388703, JDK-8377507, JDK-8381975.

## Related

- [JVM tail latency external driver](../testing/jvm-tail-latency-external-driver.md)
