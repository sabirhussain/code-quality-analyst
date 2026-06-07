# AGENTS Guide

## Scope of This File

- Use this file for discoverable repo reality: architecture, workflows, and integration wiring.
- For coding policy and decision rules, see `.github/copilot-instructions.md`.
- If `pom.xml`, test plugins, or integration wiring changes, update this file in the same PR.

## Project Snapshot

- This repository is currently a Spring Boot 4.0.6 scaffold with minimal business code.
- The only runtime entrypoint is
  `src/main/java/io/xprevel/sample/ai/code/quality/analyst/CodeQualityAnalystApplication.java`.
- Configuration is intentionally small: `src/main/resources/application.yaml` only sets `spring.application.name`.
- Treat the architecture as "single-module monolith in bootstrap phase"; there are no internal service boundaries yet.

## Big-Picture Architecture (Current State)

- Bootstrapping is annotation-driven (`@SpringBootApplication`) and depends on component scanning under
  `io.xprevel.sample.ai.code.quality.analyst`.
- There are currently no controllers/services/repositories in `src/main/java`.
- `pom.xml` preloads future integration capabilities:
    - HTTP + MVC: `spring-boot-starter-webmvc`
    - Observability/admin: Actuator + Spring Boot Admin client
    - AI stack: Spring AI OpenAI model + PGVector vector store + vector-store advisors
- `src/main/resources/application.yaml` currently contains only `spring.application.name`.

## Developer Workflows

- Use Maven wrapper from repo root for consistency:
    - `./mvnw.cmd test` (Windows)
    - `./mvnw test` (Unix)
- Java toolchain requirement is strict: `pom.xml` sets `<java.version>25</java.version>`.
- Verified locally: running tests with a lower JDK fails at compile with `release version 25 not supported`.
- Packaging command: `./mvnw.cmd package` produces `target/code-quality-analyst-0.0.1-SNAPSHOT.jar`.

## Testing Reality in This Repo

- Unit tests (UT): `*Test.java` files run via Surefire on `test` phase.
- Integration tests (IT): `*IT.java` files run via Failsafe, gated behind the `integration-tests` Maven profile.
- Existing test file is `src/test/java/io/xprevel/sample/ai/code/quality/analyst/CodeQualityAnalystApplicationIT.java`
  with `@SpringBootTest` and `contextLoads()`.
- Workflow:
    - `mvn clean test` — UT only (Surefire).
    - `mvn clean install` — UT only; IT skipped (Failsafe not active without profile).
    - `mvn clean verify -P integration-tests` — UT + IT.
    - `mvn verify -P integration-tests -DskipTests` — IT only (skip UT).

## Project-Specific Conventions to Preserve

- Keep package root under `io.xprevel.sample.ai.code.quality.analyst` to stay inside Spring scan boundaries.
- `pom.xml` currently imports BOMs for Spring AI (`spring-ai-bom`) and Spring Boot Admin
  (`spring-boot-admin-dependencies`).
- Lombok is allowed and annotation processing is explicitly configured for both compile and test-compile in
  `maven-compiler-plugin`.
- Parent-POM metadata (`licenses`, `developers`, `scm`) is intentionally blanked in `pom.xml`.

## Integration Points to Wire Carefully

- OpenAI integration path: Spring AI model starter in `pom.xml` (expects runtime API key/config properties).
- Vector storage path: PGVector starter in `pom.xml` (expects Postgres + pgvector connection settings).
- Ops/monitoring path: Actuator endpoints + Spring Boot Admin client dependency (expects admin server URL when enabled).
- Add config incrementally in `application.yaml` and document required env vars close to where they are introduced.

