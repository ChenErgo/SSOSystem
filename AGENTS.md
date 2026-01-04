# Repository Guidelines

## Project Structure & Module Organization
`pom.xml` is the Maven build config (Java 21). Application code lives in
`src/main/java/com/rongxii/sso`, resources in `src/main/resources`, and tests
in `src/test/java` (currently empty). Build output is written to `target/` and
should not be edited by hand.

## Build, Test, and Development Commands
- `mvn clean package`: compile and build the jar in `target/`.
- `mvn -DskipTests package`: faster local build without tests.
- `mvn test`: run unit tests once added.
- Run locally: `mvn spring-boot:run` (starts on `http://localhost:9000`).

## Coding Style & Naming Conventions
Use 4-space indentation with braces on the same line. Keep package names
lowercase (e.g., `com.rongxii.sso`). Use UpperCamelCase for classes, and
lowerCamelCase for methods/fields; constants should be UPPER_SNAKE_CASE. No
formatter or linter is configured, so follow existing style and keep changes
consistent.

## Testing Guidelines
Place tests under `src/test/java` with matching packages. Name tests `*Test` to
match Maven Surefire defaults. If introducing a test framework, add the
dependency in `pom.xml` and note how to run tests in this file.

## Commit & Pull Request Guidelines
There is no established commit history yet, so use clear, imperative commit
messages (e.g., "Add token validation"). PRs should include a brief summary,
test status (commands run or "not run"), and note any config changes.

## Security & Configuration Tips
Avoid committing secrets. Use environment variables or local config files that
are ignored by VCS. Document new configuration keys and defaults in this file
or the README when added.
