# Changelog

See the [Maven Central version history](https://central.sonatype.com/artifact/eu.metaengine/metaengine-openapi-java-spring-maven-plugin/versions) for all published versions.

## 1.1.0

- Generate Java Spring clients for HTTP QUERY operations in OpenAPI 3.2 specifications, including JSON request bodies.

## 1.0.1

First functional release — **use 1.0.1 or later.**

- **Fix:** the published plugin JAR now bundles the .NET runner. 1.0.0 shipped without it (a release-pipeline packaging defect) and fails immediately with `Runner bundle not found in plugin JAR`.

## 1.0.0

> ⚠️ **Defective — do not use.** The published JAR is missing the bundled generator and cannot run; superseded by 1.0.1. Maven Central releases are immutable, so 1.0.0 cannot be removed.

Initial release — generate Java Spring services and models from OpenAPI specifications.

- **Spring RestClient services** — typed service clients with base-URL injection via a Spring property
- **Models** — Java types generated from OpenAPI schemas
- **Authentication** — `bearerAuth`, `bearerAuthHeader`, `basicAuth`, and repeatable `customHeaders` from environment variables
- **Resilience** — `timeout` (or split `timeoutConnect` / `timeoutRead`) and `retry` with exponential backoff
- **Error handling** — `errorHandling` enables smart error handling on the RestClient
- **JavaDoc** — `documentation` emits doc comments from OpenAPI descriptions and examples
- **Tag filtering** — `includeTags` generates only the operations you need
- **Options-object pattern** — `optionsThreshold` collapses long parameter lists into an options object
- **Strict validation** — `strictValidation` for stricter OpenAPI spec checking
- **Output management** — `clean` and configurable `outputDirectory`
