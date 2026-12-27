# Repository Guidelines

## Project Structure & Module Organization
- This repository is a **parent POM** for the `com.robertboothby` Maven plugin ecosystem. It currently has no module subdirectories or Java sources.
- Core configuration lives in `pom.xml`. Future child modules are expected to be added as sibling directories and listed under `<modules>` when they exist.
- Documentation is minimal and lives in `readme.md`.

## Build, Test, and Development Commands
- `mvn -q -DskipTests install` — build and install the parent POM to the local repository.
- `mvn test` — runs unit tests when child modules add tests (JUnit 4 is declared).
- `mvn -Prelease verify` — runs release profile tasks (sources, javadocs, GPG signing). Requires GPG and Sonatype credentials configured.

## Coding Style & Naming Conventions
- Follow standard Java/Maven conventions.
- Indentation: 4 spaces, no tabs, keep XML aligned like `pom.xml`.
- Artifact/version naming follows `maven-plugin-parent` and `x.y.z[-SNAPSHOT]` patterns.

## Testing Guidelines
- Testing framework: JUnit 4 (declared as `test` scope).
- Test naming should follow typical Maven/Java conventions (e.g., `*Test.java`).
- Run tests via `mvn test` from the repository root.

## Commit & Pull Request Guidelines
- Commit messages in history are descriptive, sentence-style updates (e.g., “Updated project version to release version 0.1.0.”). Match this style.
- PRs should describe the change, include rationale, and note any release-impacting updates to `pom.xml` (versions, profiles, distribution management).

## Release & Configuration Notes
- Java version is set to 21 via `maven.compiler.source`/`target`.
- Release profile configures source/javadoc jars, GPG signing, and Sonatype staging; ensure credentials and keys are set before releasing.
