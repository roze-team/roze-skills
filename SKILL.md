---
name: roze-skills
description: Roze Rust microservice framework guidance for AI agents. Use when working with roze-team/roze, rozectl, Roze .api/.proto/.ent contracts, generated REST/RPC/stream/AI services, native HTTP/WebSocket/Maud HTML routes, Roze crates and built-in infrastructure, Rust engineering inside Roze, numeric response/error contracts, typed config and redaction, structured logging/audit, lifecycle/observability/governance, gateway/cache/rate-limit/MQ/external DTM/transactions/storage/SMS, model/search/AI generation, production gates, or troubleshooting Roze conventions.
---

# Roze Skills

Use this skill to build, modify, review, or troubleshoot projects based on the Roze Rust microservice framework.

Treat the active Roze checkout as the source of truth. This skill gives stable guidance and navigation, but agents must inspect the target repository before changing code, generated templates, docs, tests, or public command behavior.

Roze is IDL-first and convention-driven:

- Define REST routes, RPC methods, DTOs, and annotations in `.api` or `.proto` contracts.
- Use `rozectl` to generate framework-owned boundaries.
- Prefer Roze built-in generators, crates, middleware, config, governance, context, error, health, metrics, tracing, registry, gateway, AI runtime, rate limiting, cache, MQ, local transactions/outbox, RPC-client, and search/model helpers before introducing custom infrastructure. Use the independent `roze-dtm` project for distributed TCC/Saga/Message coordination.
- Put business behavior in generated logic stubs, shared logic declarations/imports in `src/logic/prelude.rs`, REST group-local preludes, custom middleware, `src/application.rs`, and application-owned modules.
- Preserve generated ownership boundaries during regeneration.
- Validate changes with targeted crate tests and smoke scripts.

## Load References As Needed

Read only the files relevant to the current task:

- [references/rozectl-workflows.md](references/rozectl-workflows.md): use for `rozectl` commands, API/RPC generation, service dependency manifests, workspace dependency normalization, legacy config-loader migration, update vs force, stream brokers including `rdkafka-cmake`, validate/format/diff, OpenAPI, Web SDK, mock, contract check/diff, gate checks, generator extensions, API plugins, quickstart/template/migrate, docker, kube, env/upgrade/completion, doctor, generated ops assets, and dev stack workflows.
- [references/service-patterns.md](references/service-patterns.md): use for generated REST/RPC/stream layouts, Roze native HTTP handlers/router/extractors/responses, WebSocket and Maud HTML routes, server adapters, managed upstream RPC clients, logic placement, service context, typed application config, numeric response envelopes, validation, context and client-IP propagation, permissions, idempotency, semantic errors, middleware/body limits, health endpoints, lifecycle/bootstrap, and generated ownership.
- [references/data-search-patterns.md](references/data-search-patterns.md): use for independent `roze-ent` model parsing/inspection/rendering and structured project requirements, `rozectl` model dependency/runtime host wiring, `.ent` model generation, SeaORM-default and Toasty-explicit generation, generated model manifest dependencies, SQL constraints, Mongo inspection and service-context restoration, explicit `RozeShard` database sharding, scoped SeaORM model transactions, model migrations, deterministic model fixtures/seeds, ent-style repository/client/query/mutation/conditional-update/projection/aggregate/hook/policy/mixin builders, SeaORM primary/replica read-source selection, decimal/smallint mappings, search DSL/inspection, and Elasticsearch/OpenSearch/Meilisearch support.
- [references/ai-patterns.md](references/ai-patterns.md): use for `roze-ai`, `rozectl ai generate`, provider-neutral chat models/tools/agents, workflow graphs, streaming, checkpoints, RAG, teams, OpenAI-compatible providers, and AI module ownership.
- [references/governance-operations.md](references/governance-operations.md): use for typed application config, strict ServiceConfig validation, always-on redaction, stable structured events, SQL logging/slow-query policy, database direct/proxy/sharded modes, registry, gateway, Redis standalone/Cluster topology, distributed rate limiting, MQ, external DTM integration, adaptive SeaORM/Toasty transactional persistent outbox relay, cache consistency, provider-neutral SMS, object storage, Qiniu Kodo/S3-compatible storage, read-model composition, VM/systemd deployment layout, lifecycle, metrics, tracing, release gates, production evidence, smoke/soak scripts, and hot-path expectations.
- [references/logging-patterns.md](references/logging-patterns.md): use for `ServiceConfig.logging`, text/JSON output, asynchronous stdout/file sinks, rolling files, retention/compression, dropped-line metrics, stable events, sensitive fields, dedicated non-lossy audit JSONL, and tracing guard lifecycle.
- [references/rust-engineering.md](references/rust-engineering.md): use as the BeautifulRust-aligned source of truth for Rust mindset, ownership/lifetimes, type-driven APIs, naming, traits/generics, idioms, error/panic handling, async/concurrency, resource lifecycle, crate/module/dependency design, documentation/tests, performance, unsafe/FFI, and Roze service constraints.
- [references/rust-official-standards.md](references/rust-official-standards.md): use for the version-matched official authority map covering the Rust Reference, standard library, editions, Cargo/resolver/features/SemVer/MSRV, rustdoc/rustfmt, rustc/Clippy lints, unsafe/FFI, precedence, and update triggers.
- [references/rust-review.md](references/rust-review.md): use for read-only Rust/Roze code reviews, evidence commands, severity, finding structure, and prioritized correctness/API/lifecycle/framework checks; shared rules stay in `rust-engineering.md`.
- [references/rust-porting.md](references/rust-porting.md): use when porting C/C++/Python/Go/JavaScript/TypeScript into idiomatic Rust and Roze while preserving observable behavior and test mappings.
- [references/rust-lints.md](references/rust-lints.md): use for the BeautifulRust Cargo/clippy baseline, reasoned suppressions, workspace adoption, and Roze/generated-code reconciliation.
- [references/rust-bevy.md](references/rust-bevy.md): read only when a target depends on `bevy` or `bevy_ecs`; it overrides general parameter, prelude, field-visibility, complexity-lint, ECS-correctness, and system-test guidance where Bevy conventions require it.
- [references/troubleshooting.md](references/troubleshooting.md): use when diagnosing generator issues, mixed API/RPC contracts, regeneration overwrites, validator mappings, config failures, dependency stack problems, or tests to run.

Use [rozectl workflows](references/rozectl-workflows.md) for binary installers, mobile SDKs, Protobuf client-only libraries, and CronJobs. Use [service patterns](references/service-patterns.md#http-request-signing-and-cors) for signed REST routes and credentialed CORS, [AI patterns](references/ai-patterns.md) for MCP tool endpoints and TypeSafe System One, and [governance and operations](references/governance-operations.md) for Gateway JSON-to-gRPC, Kubernetes discovery, and broker settlement.

## Core Workflow

1. Identify the target project's Roze revision and inspect that checkout first. Read `README.md`, `docs/project-standards.md`, the relevant `docs/usage/*` and `docs/contracts/*`, `apps/rozectl`, and the touched `crates/roze-*` modules. Check the matching `rozectl --help` or subcommand help before applying newer examples. For model parser/inspector/renderer work, also inspect the exact `roze-ent` revision pinned by `apps/rozectl/Cargo.toml`.
2. Identify whether the task touches generated code, runtime crates, application logic, docs, or tests.
3. Check whether Roze already provides the needed capability through `rozectl`, a generated extension point, or a `roze-*` crate before writing custom framework code.
4. If changing generated output, update its owning generator rather than hand-editing generated glue. Model schema parsing, normalization, SQL/Mongo inspection, SeaORM/Toasty/MongoDB rendering, dependency/version/feature requirements, and runtime capability requirements belong to the pinned `roze-ent`; Roze consumes that versioned contract for CLI/project wiring in `apps/rozectl`.
5. If changing a generated service, keep application behavior in REST `src/logic/<group>/<method>.rs`, RPC `src/logic/<method>.rs`, shared `src/logic/prelude.rs`, REST `src/logic/<group>/prelude.rs`, `src/application.rs`, `src/middleware/*.rs`, `src/model/*_ext.rs`, `src/stream/consumer.rs`, or app-owned modules.
6. Prefer `--update` for regeneration. Use `--force` only for intentional full rebuilds.
7. For Roze 1.x, treat public APIs, CLI commands, generated layouts, config schemas, metrics, and documented runtime ordering as SemVer-governed stable contracts. Keep operational evidence separate: pin the Roze Git revision or signed tag, review generated diffs, run documented smoke/release gates, and do not claim battle-tested 24h/72h behavior unless production evidence exists.
8. Run focused verification. For generator work, include `cargo test -p rozectl -- --skip postgres --skip mysql --skip mongo` unless the task needs real database inspect coverage.
9. Sync docs and this skill when public commands, runtime contracts, generated layouts, config fields, lifecycle behavior, smoke scripts, or production behavior change.

## Roze Principles

- IDL first: `.api` and `.proto` are the source of boundary contracts.
- Rust native: generated services use Roze native HTTP/Tower for REST, tonic/prost for RPC, and Roze crates for framework behavior.
- Generated boundaries stay explicit: route registration, handlers, RPC adapters, protobuf include modules, DTOs, OpenAPI, and deployment files are generator-owned.
- Application logic stays explicit: complex SQL, transactions, authorization, permission checks, domain validation, search ranking, and business orchestration are not invented by the generator.
- Framework behavior should come from Roze first: prefer built-in middleware, `roze_context`, `roze_result`, `roze_error`, `roze_health`, `roze_config`, `roze_log`, `roze_rpc`, `roze_gateway`, `roze_http`, `roze_ai`, `roze_rate_limit`, `roze_mq`, `roze_cache`, `roze_local_cache`, `roze_singleflight`, `roze_query`, `roze_storage`, `roze_transaction`, `roze_search`, `roze_report`, generated RPC clients, service dependency manifests, and generated repositories before adding local equivalents. Treat `roze_dtm` as a pinned external dependency, not a Roze workspace crate.
- Generated service entrypoints should use Roze lifecycle/bootstrap primitives where available, especially `roze_service::ServiceGroup`, health/readiness state, graceful shutdown, and generated readiness/draining behavior.
- Context, errors, logs, metrics, config, registry, and middleware behavior should be uniform across REST, RPC, gateway, MQ, and jobs.

## Common Commands

Use local source dependencies inside the Roze repository:

```bash
cargo run -p rozectl -- api generate example/user.api --out apps/roze-example --roze-source path
cargo run -p rozectl -- rpc generate example/user.api --out apps/user-rpc --roze-source path
cargo run -p rozectl -- api generate example/user.api --out apps/roze-example --update --roze-source path
cargo run -p rozectl -- stream gen example/events.api --out apps/user-stream --roze-source path
cargo run -p rozectl -- stream gen example/events.api --out apps/user-stream --broker rdkafka-cmake --roze-source path
cargo run -p rozectl -- ai generate assistant --out apps/roze-example --roze-source path
cargo run -p rozectl -- service dependency add order --project apps/payment --crate shop-order-rpc --path ../shop-order-rpc --endpoint 127.0.0.1:4002
```

Use installed `rozectl` outside the repository:

```bash
rozectl api generate example/user.api --out services/user-api
rozectl rpc protoc example/user.proto --out services/user-rpc
rozectl model generate model/schema.ent --out services/user-api --format ent
rozectl model generate model/schema.ent --out services/user-api --format ent --orm toasty
rozectl ai generate assistant --out services/user-api --with-workflow --with-rag --with-team
rozectl openapi generate example/user.api --out docs/openapi.json
rozectl service sync --project services/user-api --check
rozectl config validate --file deploy/config/rest.production.yaml
```

## Do Not

- Do not put business logic in generated handlers, route files, RPC server/client adapters, protobuf include modules, DTO files, or OpenAPI glue.
- Do not hand-edit generated files when a template or generator test should change instead.
- Do not mix REST routes and RPC methods in one generation path; use the appropriate `api` or `rpc` command.
- Do not construct ad hoc HTTP error JSON or gRPC status metadata outside Roze error helpers.
- Do not expose Axum types from generated services or framework crates; use `roze_http` request, response, router, extractor, middleware, and body APIs.
- Do not replace built-in Roze middleware, context, config, health, registry, rate limiting, cache, MQ, local transaction/outbox, metrics, tracing, or search/model helpers with local implementations unless the active checkout lacks the needed capability and the gap is documented. Do not copy the external `roze-dtm` coordinator or SDK into a Roze service.
- Do not add public behavior without updating docs and tests.
