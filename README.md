# Roze Skills

AI-optimized knowledge base for working with the [Roze](https://github.com/roze-team/roze) Rust microservice framework.

This repository packages Roze project conventions, `rozectl` workflows, generated service layouts, runtime boundaries, and troubleshooting notes as an Agent Skill. It is intended for coding agents that need to build, modify, review, or debug Roze-based services with less rediscovery and fewer convention mistakes.

## What This Skill Covers

- `rozectl` API/RPC/model/search/OpenAPI workflows, TypeScript and JavaScript Web SDKs, Kotlin/Java/Dart and native Swift mobile SDKs, Protobuf client libraries, and Kubernetes workloads
- Linux and Windows x86-64 release installers, source builds, and workspace-aware Roze dependency pins
- Roze `.api` and `.proto` contract-first development
- Generated REST service structure with Roze native HTTP, Tower, Roze middleware, typed application configuration, numeric response envelopes, and semantic Roze errors
- Native server-rendered HTML through `roze_http::Html<T>` and generated `@maud` routes, including preserved markup logic and HTML-aware OpenAPI, Web SDK, mock, and contract-test output
- Generated RPC service structure with tonic/prost, Roze gRPC routing, managed upstream RPC clients, readiness checks, typed application configuration, and numeric error metadata round trips
- `roze-service.yaml` dependency manifests for generated API/RPC service-to-service calls
- Generated stream worker scaffolds with Roze MQ/Kafka provider primitives, native-Windows `rdkafka-cmake` builds, preserved application manifest dependencies, and rustfmt-clean generated Rust glue
- Native AI runtime and `rozectl ai generate` scaffolds with provider-neutral models, tools, agents, workflow graphs, RAG, teams, streaming, and checkpoints
- Provider-neutral `roze-sms` delivery with Aliyun support, bounded retries/metrics, redaction, and Roze rate-limit/idempotency/outbox composition
- Generated service lifecycle/bootstrap with `roze_service::ServiceGroup`, readiness/draining behavior, health probes, and generated ops assets
- Production logging through `ServiceConfig.logging`, bounded async sinks, rotation/compression/retention, stable event names, sensitive-value handling, and fail-closed non-lossy audit JSONL
- Independent `roze-dtm` integration guidance with exact revision pins, release-revision checks, compatibility reports, and recovery evidence boundaries
- Application-owned vs generator-owned file boundaries, including generated logic indexes, preserved `src/logic/prelude.rs`, REST group preludes, legacy config-loader migration, `src/application_config.rs`, and preserved `src/application.rs` hooks
- Prefer-Roze guidance for using built-in generators, crates, middleware, config, governance, context, errors, health, metrics, tracing, registry, rate limiting, cache, MQ, local transactions/outbox, and search/model helpers
- Permission annotations, trusted client-IP propagation, request-body limits, idempotency middleware, Redis standalone/Cluster topology, high-rate distributed token buckets, SeaORM/Toasty transactional SQL outbox, object storage, cache consistency, and read-model query composition
- Native WebSocket route generation, Roze WebSocket runtime API, client address extraction, and trusted proxy policy
- Reporting and chart endpoint contracts backed by Roze report/query primitives and preserved `src/application.rs` data-source hooks
- Independent `roze-ent` model parser/inspector/renderer and structured project-requirements ownership, `rozectl` dependency/runtime host wiring, Mongo service-context restoration, `.ent` model source guidance, and ent-style query/create/update/delete/conditional-update/projection/aggregate/hook/policy/mixin builders
- Version-matched official Rust authority guidance plus BeautifulRust-aligned engineering adapted to Roze, with merged core rules and dedicated review, behavior-preserving porting, Cargo/clippy lint, and Bevy references
- SeaORM-default and explicit Toasty model generation patterns, including direct `serde` derive dependencies, workspace-aware manifests, scoped SeaORM model transactions and row locks, primary/replica read selection, key-preserving SQLite writes, portable string predicates, `update_where()` optimistic locking, SQL table constraints, explicit `.ent` `RozeShard` database sharding, and generated routed model accessors
- Elasticsearch, OpenSearch, and Meilisearch search generation patterns with typed filters/sorts/pages, lifecycle tasks, multi-schema updates, and dependency-pin inheritance
- Config, typed top-level application config, strict production config validation, SQL logging/slow-query policy, database direct/proxy/sharded modes, registry, gateway native HTTP governance, REST/RPC/Gateway rate limiting and isolated circuit breakers, MQ/job governance, adaptive persistent outbox relay, cache, Redis topology, Qiniu Kodo/S3-compatible storage, external DTM integration, minimal `/opt/<project-name>/<service-name>` VM/systemd layout, metrics, tracing, release gates, generated production reference systems, competitive benchmarks, production release audits, production evidence verification/promotion, and smoke/soak checks
- Roze 1.x stability vs operational evidence guidance
- Common troubleshooting paths for regeneration, validation, middleware, context, and local dependencies

## Install

Install as a project-level skill:

```bash
git submodule add https://github.com/roze-team/roze-skills.git .codex/skills/roze-skills
```

Or clone directly:

```bash
git clone https://github.com/roze-team/roze-skills.git .codex/skills/roze-skills
```

Install as a personal skill:

```bash
git clone https://github.com/roze-team/roze-skills.git ~/.codex/skills/roze-skills
```

## Usage

Ask your agent to use the skill when working on Roze tasks:

```text
Use $roze-skills to add a new Roze REST endpoint from this .api file.
Use $roze-skills to review this rozectl generator change.
Use $roze-skills to diagnose why --update rewrote a file I expected to preserve.
Use $roze-skills to generate model/search scaffolding guidance for this service.
```

The skill should also trigger naturally when the task mentions `roze-team/roze`, `rozectl`, Roze `.api` files, generated REST/RPC services, or `crates/roze-*` runtime modules.

## Structure

```text
roze-skills/
  SKILL.md
  agents/openai.yaml
  references/
    rozectl-workflows.md
    service-patterns.md
    data-search-patterns.md
    ai-patterns.md
    governance-operations.md
    logging-patterns.md
    rust-engineering.md
    rust-official-standards.md
    rust-review.md
    rust-porting.md
    rust-lints.md
    rust-bevy.md
    troubleshooting.md
```

`SKILL.md` is the entry point. It gives the agent the core workflow and tells it which reference file to load for the task at hand.

The `references/` files are intentionally split by domain so agents can load only the context they need.

## Source Of Truth

This skill summarizes Roze conventions, but the active Roze checkout remains the source of truth. Agents should inspect the target repository before editing code, especially:

- `README.md`
- `docs/project-standards.md`
- `docs/usage/*`
- `docs/contracts/*`
- `apps/rozectl`
- the exact `roze-ent` revision pinned by `apps/rozectl/Cargo.toml` for model parser/inspector/renderer changes
- touched `crates/roze-*` modules

When Roze code and this skill disagree, update the skill after confirming the current behavior in code and tests.

The framework guidance was last reviewed against [Roze commit `19341825c`](https://github.com/roze-team/roze/commit/19341825c4efe26808c2ad6c067190a4ad4efbf3) on 2026-12-14. Check the target revision before relying on a command or configuration introduced after that target was pinned.

## Maintenance Checklist

Update this skill when Roze changes:

- public `rozectl` commands or flags
- generated REST/RPC/model/search layouts
- ownership rules for generated vs application files
- runtime contracts for context, errors, middleware, registry, gateway, MQ, cache, or DTM
- verification commands, smoke scripts, or production expectations
- docs that are used as agent guidance
- the reviewed revision above after verifying the affected references against upstream source, command help, or focused tests

Keep `SKILL.md` concise and move detailed patterns into `references/`.
