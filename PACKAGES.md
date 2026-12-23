# Laravel Go packages

[Abdulsalam Alkhatib](https://github.com/abdulsalamalkhatib96) · [Browse the collection](https://github.com/abdulsalamalkhatib96?tab=repositories&q=laravel-go-&type=public) · [Go lessons](https://github.com/abdulsalamalkhatib96/laravel-go-tutorials)

Choose a package by the problem you need to solve. Each **example** opens the relevant section of its README. These projects are maintained independently of Laravel.

## Start with a use case

| Package | What it does | Try it | Checks |
| --- | --- | --- | --- |
| [MongoDB](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb) | Map BSON documents to Go structs and page through results with a keyset cursor. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb#example) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb/actions/workflows/ci.yml) |
| [ClickHouse](https://github.com/abdulsalamalkhatib96/laravel-go-clickhouse) | Route analytical queries through named ClickHouse connections. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-clickhouse#try-it) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-clickhouse/actions/workflows/ci.yml) |
| [SQL Server](https://github.com/abdulsalamalkhatib96/laravel-go-sqlserver) | Run T-SQL over encrypted connection pools using database/sql. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-sqlserver#query-an-existing-table) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-sqlserver/actions/workflows/ci.yml) |
| [Soft Deletes](https://github.com/abdulsalamalkhatib96/laravel-go-soft-deletes) | Hide and restore SQL rows within the active tenant. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-soft-deletes#read-and-change-rows) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-soft-deletes/actions/workflows/ci.yml) |
| [RabbitMQ](https://github.com/abdulsalamalkhatib96/laravel-go-queue-rabbitmq) | Publish delayed jobs with confirms and consume them from quorum queues. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-queue-rabbitmq#installation) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-queue-rabbitmq/actions/workflows/ci.yml) |
| [gRPC](https://github.com/abdulsalamalkhatib96/laravel-go-grpc) | Connect Go clients and services with TLS and gRPC health checks. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-grpc#run-a-local-example) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-grpc/actions/workflows/ci.yml) |
| [Model States](https://github.com/abdulsalamalkhatib96/laravel-go-model-states) | Guard a state transition and commit the audit trail in the same transaction. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-model-states#run-a-complete-example) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-model-states/actions/workflows/ci.yml) |
| [Settings](https://github.com/abdulsalamalkhatib96/laravel-go-settings) | Read typed settings and handle concurrent configuration updates. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-settings#quick-start) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-settings/actions/workflows/ci.yml) |
| [Validation Rules](https://github.com/abdulsalamalkhatib96/laravel-go-validation-rules) | Validate country codes, phone numbers and IBANs in request structs. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-validation-rules#installation) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-validation-rules/actions/workflows/ci.yml) |
| [Localization](https://github.com/abdulsalamalkhatib96/laravel-go-localization) | Choose the right Arabic or English plural form for a count. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-localization#quick-start) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-localization/actions/workflows/ci.yml) |
| [Testcontainers](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers) | Run integration tests against isolated, authenticated services in Docker. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers#first-test) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers/actions/workflows/ci.yml) |
| [Telemetry](https://github.com/abdulsalamalkhatib96/laravel-go-telemetry) | Export OpenTelemetry metrics and structured logs without global providers. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-telemetry#try-it) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-telemetry/actions/workflows/ci.yml) |
| [JWT](https://github.com/abdulsalamalkhatib96/laravel-go-jwt) | Issue access tokens and rotate refresh tokens with explicit revocation policies. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-jwt#core) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-jwt/actions/workflows/ci.yml) |
| [AI](https://github.com/abdulsalamalkhatib96/laravel-go-ai) | Stream responses, validate JSON and authorize typed tool calls. | [Example](https://github.com/abdulsalamalkhatib96/laravel-go-ai#try-it-without-credentials) | [CI](https://github.com/abdulsalamalkhatib96/laravel-go-ai/actions/workflows/ci.yml) |

## Compatibility

This is a snapshot of tagged packages on 23 December 2026. Version links point to the corresponding source tree. **Go** is the minimum declared by the root module at the linked tag. Check nested modules and their dependencies separately.

| Package | Tagged version | Go | Core | Integration notes |
| --- | --- | --- | --- | --- |
| MongoDB | [v0.11.0-beta.1](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb/tree/v0.11.0-beta.1) | 1.27 | Beta | Public beta, MongoDB driver v2 |
| ClickHouse | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-clickhouse/tree/v1.0.0) | 1.27.5 | Stable | Experimental adapter |
| SQL Server | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-sqlserver/tree/v1.0.0) | 1.27.0 | Stable | Experimental adapter, use explicit T-SQL |
| Soft Deletes | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-soft-deletes/tree/v1.0.0) | 1.27.5 | Stable | Experimental adapter |
| RabbitMQ | [v0.11.0-beta.1](https://github.com/abdulsalamalkhatib96/laravel-go-queue-rabbitmq/tree/v0.11.0-beta.1) | 1.27 | Beta | Public beta, quorum queues |
| gRPC | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-grpc/tree/v1.0.0) | 1.27.5 | Stable | Experimental adapter |
| Model States | [v1.2.0](https://github.com/abdulsalamalkhatib96/laravel-go-model-states/tree/v1.2.0) | 1.23.0 | Stable | Native adapter, MongoDB store in beta |
| Settings | [v0.10.0-beta.1](https://github.com/abdulsalamalkhatib96/laravel-go-settings/tree/v0.10.0-beta.1) | 1.23.0 | Beta | Separate adapter requires Go 1.27+ |
| Validation Rules | [v0.10.0-beta.1](https://github.com/abdulsalamalkhatib96/laravel-go-validation-rules/tree/v0.10.0-beta.1) | 1.27 | Beta | Public beta, import the rules subpackage |
| Localization | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-localization/tree/v1.0.0) | 1.27.5 | Stable | Experimental adapter |
| Testcontainers | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers/tree/v1.0.0) | 1.27.0 | Stable | Experimental adapter |
| Telemetry | [v1.0.0](https://github.com/abdulsalamalkhatib96/laravel-go-telemetry/tree/v1.0.0) | 1.27.0 | Stable | Experimental adapter |
| JWT | [v0.3.0-alpha.1](https://github.com/abdulsalamalkhatib96/laravel-go-jwt/tree/v0.3.0-alpha.1) | 1.27.5 | Alpha | Evaluation only, independent review pending |
| AI | [v0.1.0-alpha.1](https://github.com/abdulsalamalkhatib96/laravel-go-ai/tree/v0.1.0-alpha.1) | 1.27 | Alpha | Evaluation only, simulated examples |

The listed releases target Laravel Go **v0.3.0** where applicable. Settings and Model States use separate framework modules. SQL Server has an independent core and an experimental integration. The development branches of JWT and Validation Rules already reference **v0.4.0**. Check the selected tag before upgrading.

**Stable** applies to the named core. Experimental adapters may change independently. Beta APIs can change before v1. Treat both alpha packages as evaluation builds.

## Try a package

From a Go module with a compatible toolchain, install a pinned version. For example, to try MongoDB, run

```sh
go get github.com/abdulsalamalkhatib96/laravel-go-mongodb@v0.11.0-beta.1
```

Then follow the [typed query example](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb#example). For a test that creates its own dependencies, use the [Testcontainers walkthrough](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers#first-test) on an isolated Docker host.

## Feedback

Open an issue in the package repository. Include your Go version, package tag, framework version and a minimal example with synthetic data. Keep tokens, credentials and private endpoints out of reports.
