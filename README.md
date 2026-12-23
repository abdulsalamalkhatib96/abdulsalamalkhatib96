![Abdulsalam Alkhatib · Senior Backend Engineer](assets/cover.png)

[LinkedIn](https://www.linkedin.com/in/abdulsalam-alkhatib/) &nbsp; · &nbsp; [Package guide](https://github.com/abdulsalamalkhatib96/abdulsalamalkhatib96/blob/main/PACKAGES.md) &nbsp; · &nbsp; [30 days of Go](https://github.com/abdulsalamalkhatib96/laravel-go-tutorials) &nbsp; · &nbsp; [Public repositories](https://github.com/abdulsalamalkhatib96?tab=repositories&type=public)

I’m **Abdulsalam**, a backend engineer based in Ajman, UAE. I’ve spent 8+ years building web applications, payment integrations and APIs. I work primarily in PHP and Laravel and maintain 14 independent Go packages for the Laravel Go ecosystem.

I like working on the parts of a system that are hard to see in a demo. What happens when two workers approve the same request? Can a client safely retry a payment after a timeout? How do you reproduce either failure in a test?

![PHP, Laravel, Go, MySQL, MongoDB, Redis and RabbitMQ](assets/stack.png)

## Laravel and PHP

| Problem | Start here |
| --- | --- |
| Two requests update the same record | [Race Lab](https://github.com/abdulsalamalkhatib96/laravel-race-lab) pauses PHP workers at specific checkpoints so you can reproduce a lost update. |
| A payment request arrives twice | [Idempotency](https://github.com/abdulsalamalkhatib96/laravel-idempotency) compares request fingerprints and tracks the outcome of a retry. |
| A deployment works on one node and fails on another | [Production Doctor](https://github.com/abdulsalamalkhatib96/laravel-production-doctor) checks configuration, queues and database indexes. |

## Laravel Go

These are independent projects. A stable Go core can have an experimental framework adapter. The [compatibility guide](https://github.com/abdulsalamalkhatib96/abdulsalamalkhatib96/blob/main/PACKAGES.md) links to each tagged version, example and CI workflow. You can also [browse the illustrated guide](https://github.com/abdulsalamalkhatib96/abdulsalamalkhatib96/tree/main/cards).

| Area | Packages |
| --- | --- |
| Data | [MongoDB](https://github.com/abdulsalamalkhatib96/laravel-go-mongodb) · [ClickHouse](https://github.com/abdulsalamalkhatib96/laravel-go-clickhouse) · [SQL Server](https://github.com/abdulsalamalkhatib96/laravel-go-sqlserver) · [Soft Deletes](https://github.com/abdulsalamalkhatib96/laravel-go-soft-deletes) |
| Messaging | [RabbitMQ](https://github.com/abdulsalamalkhatib96/laravel-go-queue-rabbitmq) · [gRPC](https://github.com/abdulsalamalkhatib96/laravel-go-grpc) |
| Application logic | [Model States](https://github.com/abdulsalamalkhatib96/laravel-go-model-states) · [Settings](https://github.com/abdulsalamalkhatib96/laravel-go-settings) · [Validation Rules](https://github.com/abdulsalamalkhatib96/laravel-go-validation-rules) · [Localization](https://github.com/abdulsalamalkhatib96/laravel-go-localization) |
| Testing and observability | [Testcontainers](https://github.com/abdulsalamalkhatib96/laravel-go-testcontainers) · [Telemetry](https://github.com/abdulsalamalkhatib96/laravel-go-telemetry) |
| Early experiments | [JWT](https://github.com/abdulsalamalkhatib96/laravel-go-jwt) · [AI](https://github.com/abdulsalamalkhatib96/laravel-go-ai) |

## Developer tools

I use local experiments to study failures before they reach a live system.

- Run concurrent requests in [ConcurrencyLab](https://github.com/abdulsalamalkhatib96/ConcurrencyLab) and introduce HTTP or TCP faults with [ChaosLab](https://github.com/abdulsalamalkhatib96/ChaosLab).
- Simulate an external API with [MockStudio](https://github.com/abdulsalamalkhatib96/MockStudio) and route a macOS client to it with [MapRemote](https://github.com/abdulsalamalkhatib96/MapRemote).
- Find the process listening on a local port with [PortPilot](https://github.com/abdulsalamalkhatib96/PortPilot).

## Activity and contact

**14 Go packages** · 8 stable cores · 4 public betas · 2 evaluation alphas · [Recent contributions](https://github.com/abdulsalamalkhatib96?tab=overview)

For a package question, open an issue in the relevant repository with the version and a small example. For engineering roles or collaborations, [message me on LinkedIn](https://www.linkedin.com/in/abdulsalam-alkhatib/).
