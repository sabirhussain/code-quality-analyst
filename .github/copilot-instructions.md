This project implements a PR review agent that analyzes code quality using OpenAI and PGVector.
This will contain skills where various guidelines, conventions, and best practices for code quality are encoded as
vectorized knowledge in PGVector.
The agent will use OpenAI to reason about code changes in PRs and query the vector store for relevant advice.
The agent is designed to be modular and extensible, allowing for easy integration of additional features in the future.

Scope:

- This file defines coding and implementation rules.
- For current repository layout, workflows, and integration wiring, see `AGENTS.md`.

Rules:

- Use Java 25 and Spring Boot 4.0.6.
- Prefer records and sealed classes for data modeling over POJOs where appropriate.
- Prefer constructor injection for Spring components and avoid field injection.
- Use immutable data structures where possible to enhance thread safety and reduce side effects.
- Use immutable models for configuration properties and bind them using `@ConfigurationProperties` with constructor
  binding.
- Use immutable models for service layer data transfer objects (DTOs) and domain models, leveraging Java records where
  suitable.
- Use tool pattern.
- Skills orchestrate tools, and tools do not call other tools directly; all orchestration logic should be in the skill
  layer.
- Tools never call LLMs directly; they should only perform specific tasks and return results to the skill layer, which
  can then decide how to use those results in conjunction with LLM reasoning.
- Follow standard Spring Boot project structure and conventions.
- Use Lombok for boilerplate code reduction where appropriate.
- Ensure all new features are added with proper layering (controllers, services, repositories) instead of embedding
  logic in the main application class.
- Add necessary configuration properties incrementally in `application.yaml` and document required environment variables
  close to where they are introduced.
- Preserve the existing package structure under `io.xprevel.sample.ai.code.quality.analyst` to maintain Spring component
  scanning boundaries.
- Use BOM-managed versions for dependencies and avoid hardcoding versions in the codebase.
- Do not reintroduce inherited metadata from the parent POM unless explicitly requested; keep the project POM overrides
  for `licenses`, `developers`, and `scm` as they are.