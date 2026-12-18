---
title: Spring Cloud Oracle Release Notes
description: Release notes and changes for Spring Cloud Oracle, including Oracle AI Database starters, OCI integrations, TxEventQ, and Spring AI Oracle.
keywords:
  - Spring Cloud Oracle release notes
sidebar_position: 1
---

# Release Notes

List of upcoming and historic changes to Spring Cloud Oracle.

#### 2.0.5, TBD

#### Database Starters

- Published sources and Javadoc JARs for the JSON Collections, OKafka, Spatial, and Wallet starters
- Replaced the legacy Oracle JDBC OpenTelemetry provider with the Oracle JDBC observability provider in the OpenTelemetry starter
- Defaulted the UCP starter's JDBC session program to `SPRING_CLOUD_ORACLE`, preserving explicitly configured connection properties
- Updated third-party dependencies

#### Spring Cloud Stream Binder for TxEventQ

- Fixed the deploy script to skip integration tests as well as unit tests
- Updated third-party dependencies

#### Spring AI Oracle

- Fixed streamed tool calls failing after execution when OCI Generative AI returned the uppercase type `FUNCTION` ([#360](https://github.com/oracle/spring-cloud-oracle/issues/360))
- Published sources and Javadoc JARs for the Oracle model starter
- Updated third-party dependencies

#### Spring Cloud OCI

- Published sources and Javadoc JARs for the dependency-only OCI starters
- Updated third-party dependencies

#### 2.0.4, September 21st, 2026

#### Database Starters

- Expanded the UCP with JPA sample dashboard with pool inventory, lifecycle, and acquisition-duration views, and made pool filtering safe for multi-select values
- Added the `oracle-spring-boot-testcontainers` module with `OracleContainer`, `ADBContainer`, `TrueCacheContainer`, and `OrdsContainer` definitions for the official Oracle AI Database Free and ORDS images
- Added the opt-in UCP Micrometer module, exporting UCP pool statistics with `ucp.connections.*` metrics
- Upgraded Spring Boot to 4.1.1
- Refreshed third party dependencies

#### Spring Cloud Stream Binder for TxEventQ

- Upgraded Spring Boot to 4.1.1 Boot starter, and Maven test plugin versions
- Refreshed third party dependencies

#### Spring AI Oracle

- Initial release of Spring AI Oracle, supporting autoconfiguration for OCI Generative AI.
- Upgraded Spring AI to 2.0.1 and Spring Boot to 4.1.1
- Refreshed third party dependencies

#### Spring Cloud OCI

- Upgraded Spring Boot to 4.1.1
- Refreshed third party dependencies

### 2.0.2, May 26th 2026

#### Database Starters

- Upgraded Spring Boot to 4.0.6
- Scoped the GitHub Actions test workflow to Database Starters changes

#### Spring Cloud Stream Binder for TxEventQ

- Upgraded Spring Boot to 4.0.6, imported the Spring Boot dependency BOM to keep transitive Spring Boot artifacts on the patched version, and refreshed related Spring Framework, Testcontainers, Jackson, and SLF4J patch versions

#### Spring AI Oracle

- Added Spring AI Oracle with model, auto-configuration, and starter modules prepared for Oracle Cloud Infrastructure Generative AI bindings
- Added Spring AI Oracle to the GitHub Actions test workflows and scoped the workflow to Spring AI Oracle changes

#### Spring Cloud OCI

- Upgraded Spring Boot to 4.0.6 and refreshed related Spring Framework, Netty, Jackson, OCI SDK, NoSQL driver, and Springdoc patch versions
- Scoped the GitHub Actions test workflow to Spring Cloud OCI changes
- OCI Functions invocation now resolves the function invoke endpoint from OCI metadata using the function OCID, so callers no longer need to supply an endpoint separately
- OCI GenAI module deprecated in favor of Spring AI
- OCI GenAI documentation now clarifies that `ChatModel` requests are stateless and that multi-turn context must be supplied by the application

### 2.0.1, April 14th 2026

#### Database Starters

- Upgrade third-party dependencies
- OpenTelemetry with Oracle AI Database documentation:
  - Added starter usage and configuration guidance for `spring-boot-starter-oracle-otel`
  - Documented how Oracle JDBC tracing spans flow into OpenTelemetry backends
- Oracle Spatial documentation and sample:
  - Added starter documentation for GeoJSON-first `SDO_GEOMETRY` development
  - Added the spatial sample reference covering the REST-based landmarks example

#### Spring Cloud Stream Binder for TxEventQ

- Upgrade third-party dependencies

#### Spring Cloud OCI

- Upgrade third-party dependencies
- OCI Object Storage `WritableResource` support:
  - The OCI Object Storage Spring `Resource` now also implements `WritableResource`, allowing object uploads through `getOutputStream()`
  - The Object Storage sample now demonstrates Spring `Resource`, `WritableResource`, and direct `Storage` API round trips for objects and bucket lifecycle operations
  - The Object Storage documentation now includes `WritableResource` usage in addition to the existing `Resource` examples

### 2.0.0, March 31st

The 2.0.0 adds support for Spring Boot 4 and Spring Framework 7, and includes numerous third party dependency updates. 

Notably, the documentation has been updated and moved to a new site. For historic documentation in the 1.x release line, review documentation from prior releases on GitHub. 

#### Database Starters

- Upgrade third-party dependencies and migrated to Spring Boot 4

#### Spring Cloud Stream Binder for TxEventQ

- Upgrade third-party dependencies and migrated to Spring Boot 4

#### Spring Cloud OCI

- Upgrade third-party dependencies and migrated to Spring Boot 4
