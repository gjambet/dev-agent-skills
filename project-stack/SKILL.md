---
name: project-stack
description: Apply the required project technology stack. Use when creating, bootstrapping, modifying, or reviewing Java projects, choosing build tools, application frameworks, or database schema migration tools, configuring Secret Manager retrieval observability, or auditing stack compliance.
---

# Project Stack

## Java projects

- Use Maven as the build and dependency-management tool for every Java project.
- Define the build in `pom.xml`; use a root Maven reactor for multi-module projects.
- Use Spring Boot as the application framework for Java projects.
- Keep local development, CI, and container builds aligned with the Maven build and Spring Boot configuration.
- Do not introduce Gradle, Ant, or an alternative application framework as a substitute for this required stack.

## Secret Manager observability

- For every Spring Boot application consuming secrets from Secret Manager, expose retrieval metadata through the Spring Boot Actuator `info` endpoint using an `InfoContributor` or equivalent supported mechanism. Use the non-default web base path and anonymous access required by `java-coding-standards`.
- List every configured variable name read from Secret Manager and the size of its successfully retrieved secret in UTF-8 bytes (`sizeBytes`).
- Distinguish successfully retrieved, empty, missing, and failed retrievals using an explicit status; report zero bytes for an empty secret and no size for missing or failed retrievals. Base the metadata on actual application retrieval results, not merely configured keys, and update it when secrets are refreshed.
- Never expose secret values, prefixes, suffixes, hashes, encoded values, or raw retrieval errors through the endpoint or logs. Keep the anonymous metadata response limited to safe metadata; apply network-level isolation where appropriate, without requiring authentication at the info endpoint.
- Verify the endpoint reports names, sizes, and statuses correctly without leaking secret values, including for missing and empty secrets.

## Backend database schemas

- Use Flyway for versioned schema migrations in every backend that manages a relational database schema.
- Store migrations in version control and apply them through Flyway as part of application startup or the deployment workflow.
- Use Flyway as the schema evolution mechanism; do not rely on Hibernate automatic schema creation or updates in production.
- Set Hibernate `ddl-auto` to `validate` or `none` when Hibernate is used.
- Add new migrations for subsequent changes; do not modify migrations already applied to shared environments.
- Do not require Flyway for backends that manage no relational database schema.

## Existing projects

- Check the build configuration and application bootstrap when assessing compliance; a declared dependency alone does not prove that the required stack is used.
- Report existing deviations through the `project-compliance` workflow and its policy-exception and technical-debt rules.
- Keep any migration scoped to the requested work; do not silently rewrite an existing project's stack.
