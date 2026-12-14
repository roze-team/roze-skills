# Service Patterns

Use this reference for generated REST/RPC service structure, ownership, Roze native HTTP, middleware, validation, context, errors, health behavior, and lifecycle behavior.

## REST Layout

Generated REST projects use this stable shape:

```text
config.yaml
Cargo.toml
src/
  main.rs
  application.rs
  application_config.rs
  config/mod.rs
  route/
  handler/
  logic/
  middleware/
  openapi/mod.rs
  svc/mod.rs
  types/mod.rs
```

Ownership rules:

- `src/logic/**.rs` is the default place for business logic.
- `src/logic/prelude.rs` is application-owned shared logic prelude for declarations, imports, attributes, and re-exports that generated REST logic modules include.
- `src/logic/<group>/prelude.rs` is application-owned REST group-local prelude when generated.
- `src/logic/mod.rs` and REST `src/logic/<group>/mod.rs` are generated indexes and are refreshed by `--update`.
- `src/application.rs` is the preserved async service-context configuration hook.
- `src/application_config.rs` is the preserved typed declaration for the top-level `application` config section. Current generated `src/config/mod.rs` owns it as a path module and re-exports it through the generated binary root, so additional binaries should import the config module instead of declaring `application_config` again.
- `src/handler/**` is generator-owned HTTP adaptation: parse request, extract context, call logic, wrap response.
- `src/route/**` is generator-owned route registration.
- `src/types/mod.rs` is generated DTO code from `.api`.
- `src/openapi/mod.rs` is generated OpenAPI glue.
- `src/middleware/mod.rs` is generated aggregation.
- `src/middleware/*.rs` custom middleware files are application-owned and preserved by `--update`.
- `src/svc/mod.rs` is generator-owned service dependency wiring and is refreshed by REST/RPC `--update`; do not place custom resources or business workflows there.
- `config.yaml` is local/deployment config and is preserved by `--update`.

REST responses should use `roze-result::ApiResponse` through `roze_http::IntoResponse`. Roze exposes one numeric envelope: success uses `code: 0`, and standard framework errors use their HTTP status as the numeric code. Keep HTTP status as the transport outcome instead of inferring it only from the body. OpenAPI, generated Web SDKs, mocks, and contract tests must use the same numeric shape; Roze does not generate a parallel string business-code envelope or string-code `.api` annotations. HTTP errors should use Roze error types and helpers instead of custom JSON.

Prefer generated REST adapters and Roze HTTP helpers for routing, request extraction, response wrapping, validation, timeout metadata, context propagation, WebSocket upgrades, client address extraction, middleware ordering, health, metrics, and OpenAPI exposure. Add custom Tower layers only after confirming the generated middleware/config surface cannot express the behavior.

Generated services and framework crates should not expose Axum types. Roze native HTTP owns the public REST surface: `roze_http::Router`, method routers, `MethodFilter`, `roze_http::body`, typed extractors such as `Path`, `RawPathParams`, `Query`, `Json`, `Form`, `State`, `Extension`, `OriginalUri`, `MatchedPath`, and `NestedPath`, `IntoResponse`, `Response`, `ErrorResponse`, and Tower-compatible middleware helpers.

Prefer `Router::nest`, `nest_service`, `merge`, `route_service`, method service helpers, `method_not_allowed_fallback`, `route_layer`, `into_make_service`, and `into_make_service_with_connect_info` over introducing Axum just for composition or serving. `Router::route_layer` applies only to matched routes and leaves 404/405 fallbacks untouched; call it only after registering routes. Nested routers receive prefix-stripped current URIs while `OriginalUri`, `MatchedPath`, and `NestedPath` preserve external routing context for middleware and observability.

## REST Operational Endpoints

Generated REST services expose:

- `GET /healthz`
- `GET /readyz`
- `GET /startupz`
- `GET /metrics`
- `POST /reports/exports`
- `GET /reports/exports/:id`
- `DELETE /reports/exports/:id`
- `POST /charts/query`
- `GET /openapi.json`

The generated `ServiceContext` owns a `roze_health::HealthRegistry`. Register dependency checks there when startup-created clients need readiness reporting.

`HealthRegistry` executes registered dependency checks concurrently while preserving report order. Checks have a default timeout and panics are isolated into unhealthy probe results; use `HealthRegistry::with_check_timeout(Duration)` when a service needs a stricter budget.

Generated entrypoints should run under `roze_service::ServiceGroup` when the active checkout supports it. On shutdown, generated lifecycle glue marks the shared `HealthRegistry` as draining so `/readyz` stops reporting ready while the process exits through the unified shutdown path.

Generated REST and RPC entrypoints call `src/application.rs::register_services(&mut ServiceGroup, &ServiceContext)` before starting servers. Register application-owned background workers there so they share Roze shutdown, failure propagation, and lifecycle observability. On the first `--update` of projects generated before this hook existed, `rozectl` can append the default no-op hook transactionally, then preserves the file on later updates.

`/reports/exports` and `/charts/query` are stable framework-owned interface contracts. Application logic should back them with `roze_report` and Roze query primitives for bounded chart queries, asynchronous CSV/XLSX exports, tenant/auth binding, cancellation, expiry, object storage, and audit behavior instead of inventing parallel report protocols. Register the whitelisted `Arc<dyn roze_report::ReportDataSource>` or `ReportCatalog` from `src/application.rs::configure_context`; an unconfigured source should fail closed with `503`, not return fabricated empty data.

Annotate a GET route with `@websocket` to generate a native Roze WebSocket endpoint. Generated handler and route glue use `roze_http::ws::WebSocketUpgrade`; application-owned frame handling lives under `src/logic/**` and is preserved by `--update`. WebSocket routes use `EmptyReq`/`EmptyResp`, cannot use idempotency middleware, and are excluded from OpenAPI and normal HTTP SDK generation. Generated fully prefixed upgrade routes are added to `auth_public_routes`; this exempts only the HTTP upgrade, so application-owned WebSocket logic must reject business frames until its protocol authentication succeeds. Use `roze_http::ws::{WebSocket, Message, CloseFrame, WebSocketConfig}` instead of depending on Hyper upgrade internals.

Annotate a REST route with `@maud` when its application-owned logic should render server-side HTML. The route must omit its response DTO or use `EmptyResp`; generated logic returns `maud::Markup`, starts with a complete escaped `maud::html!` document, and is preserved by `--update`. Generated handlers retain normal extraction, validation, auth, permission, rate-limit, timeout, fallback, tracing, and request context, then respond as `text/html; charset=utf-8`. OpenAPI describes a `text/html` string, TypeScript/JavaScript clients return `string`, and generated mocks and contract tests use HTML semantics. Do not combine `@maud` with `@websocket` or idempotency middleware.

Use `roze_http::Html<T>` when any template engine can render into a string. For handwritten Maud handlers, enable the optional `roze-http` `maud` feature and keep `maud` as a direct dependency; do not enable Maud's `axum` feature in a Roze service.

When `rest.connect_info: true`, generated entrypoints use `RestServer::with_connect_info()` so handlers and middleware can extract `ConnectInfo<SocketAddr>` and policy-resolved `roze_http::client_ip::ClientIp`. Generated REST and WebSocket handlers copy the verified value into request-context metadata as `client_ip` before rate limiting and application logic. Forwarded headers are ignored unless the direct peer matches `rest.middlewares.trusted_proxy_cidrs`; configuring trusted proxy CIDRs without connect info is a startup error.

## RPC Layout

Generated RPC projects use this stable shape:

```text
config.yaml
Cargo.toml
build.rs
proto/service.proto
src/
  main.rs
  application.rs
  application_config.rs
  client/mod.rs
  config/mod.rs
  pb/mod.rs
  server/mod.rs
  svc/mod.rs
  types/mod.rs
  logic/
```

Ownership rules:

- `src/logic/*.rs` is application-owned RPC business behavior and is preserved by `--update`.
- `src/logic/prelude.rs` is application-owned shared logic prelude for declarations, imports, attributes, and re-exports that generated RPC logic modules include.
- `src/logic/mod.rs` is a generated index and is refreshed by `--update`.
- `src/application.rs` is the preserved async service-context configuration hook.
- `src/application_config.rs` is the preserved typed declaration for the top-level `application` config section. Current generated `src/config/mod.rs` owns it as a path module and re-exports it through the generated binary root, so additional binaries should import the config module instead of declaring `application_config` again.
- `src/server/mod.rs` is generator-owned tonic server adaptation.
- `src/client/mod.rs` is generator-owned client code.
- `src/pb/mod.rs`, `build.rs`, and `proto/service.proto` are generator-owned.
- `src/svc/mod.rs` is generator-owned service dependency wiring and is refreshed by REST/RPC `--update`.

RPC servers should restore request context with `roze_rpc::rpc::request_context`. RPC clients should accept `&roze_context::Context` as the first business context parameter. RPC errors should convert through `roze_rpc::rpc::status_from_error(err, &request_ctx)` and preserve bounded numeric error code, error kind, request id, trace id, locale, and retry delay metadata. `RozeError::Conflict` maps to gRPC `AlreadyExists`, while `RozeError::FailedPrecondition` maps to `FailedPrecondition`; both round-trip through Roze error-kind metadata.

Prefer `roze_rpc` server/client scaffolding, registry integration, timeout/retry/breaker metadata, and error metadata helpers over direct tonic-only wiring when building Roze services. Custom tonic interceptors should preserve Roze context and status metadata contracts.

`rozectl rpc protoc --update` preserves application-owned logic files and `src/logic/prelude.rs`, but refreshes `src/logic/mod.rs` to match current RPC methods. Move custom module declarations, imports, attributes, and re-exports into the prelude before regenerating.

Generated RPC entrypoints should use the same `roze_service::ServiceGroup` lifecycle behavior as REST services when available. Avoid creating separate shutdown channels or ad hoc readiness flags unless the active checkout lacks lifecycle support.

Generated RPC servers use `roze_grpc::GrpcRouter` to dispatch standard `/{service}/{method}` paths and to register both the application service and `grpc.health.v1.Health`. The dependency graph should not reintroduce `axum` or `axum-core` for gRPC routing. The overall server and generated protobuf service report `NOT_SERVING` during startup, dependency failure, and draining, and `SERVING` when the shared `HealthRegistry` is ready. The generated `grpc-health-sync` lifecycle task refreshes status and publishes `NOT_SERVING` before shutdown.

`roze-config::ServiceConfig` supports a default `rpc_client` and named `rpc_clients.<name>` entries. Use `ServiceConfig::rpc_client_config(name)` or `rpc_client_config_ref(name)` when generated services call multiple upstream RPC services. Each client config must choose exactly one connection mode: `target`, `endpoints`, or `etcd`.

The preferred Roze 1.x workflow manages generated API/RPC service dependencies through `roze-service.yaml` and `rozectl service dependency add/remove/list` plus `rozectl service sync`. The manifest is the source of truth for cross-service RPC dependencies; sync updates the `*-rpc` Cargo path dependency, generated non-secret defaults in `config/roze-dependencies.yaml`, and managed client fields/startup/readiness/accessors in `src/svc/mod.rs`. `service sync --check` should run in CI to catch drift.

Generated `ServiceContext` connects each declared upstream RPC client once at startup, stores the cloneable client in a framework-owned field, registers `rpc:<name>` readiness after connection succeeds, and exposes a `<name>()` accessor. Existing projects can be adopted by `dependency add`, which imports usable local `*-rpc` path dependencies and named `rpc_clients` config; it refuses migration when connection configuration is missing. Do not hand-wire tonic channels in application logic when the generated surface can own them.

Generated dependency readiness should use dynamic `HealthRegistry::register_dependency` checks where the runtime provides one: SQL health through `roze-db`, Redis `PING`, NATS state, object storage stat/probe where configured, and upstream RPC/gRPC health for managed clients. Avoid replacing these with one-time startup markers; app-owned resources attached through `src/application.rs` should register their own timeout-bound checks.

The manual `Cargo.toml` plus `rpc_clients.<name>` flow remains available for projects that have not adopted `roze-service.yaml`, but it is no longer the preferred path.

Generated RPC clients pass the inbound `roze_context::Context` into Roze's shared retry executor. Retryable failures use exponential full-jitter backoff, service/method retry budgets, remaining-deadline checks before sleeping, and cancellation checks before and after sleep. Request-level retry budget propagates as `x-roze-retry-budget-remaining`; if absent, the first governed RPC client initializes it from effective `max_attempts - 1` capped at 64. Context clones/forks share one atomic budget, concurrent downstream calls receive at most half the currently available credits, and unused child credits may be restored only up to the delegated amount. `roze_resilience_decisions_total` records `attempt` only immediately before a real retry call; budget, request-budget, deadline, and cancellation exhaustion use bounded decisions such as `budget_exhausted`, `request_budget_exhausted`, `deadline_exhausted`, and `cancelled`.

Roze circuit breakers isolate state by normalized dependency/service plus route or method, so one failing operation does not open unrelated RPC calls. Closed, open, and half-open transitions serialize the half-open probe: exactly one request probes while concurrent requests remain rejected. Success closes; failure or cancellation reopens for the reset interval, while cancellation does not increment failure count. Circuit-open REST responses include integer `Retry-After`; RPC responses include `retry-after` metadata and preserve the 503/unavailable error contract. Use the built-in breaker and bounded stale-on-error cache policy for suitable last-known-good reads instead of implementing a process-wide breaker.

REST and RPC route/method rate limiting uses the generated `Arc<roze_rate_limit::RateLimiter>` from `ServiceContext`, not process-local ad hoc counters. The sustained rate is `tokens_per_refill / refill_ms`; `tokens_per_refill` defaults to 1 and supports high rates without sub-millisecond windows. REST rejections return HTTP `429` with integer `Retry-After`; RPC rejections use gRPC `ResourceExhausted` with `retry-after` metadata. Redis-backed stores are registered in readiness as `rate-limit:redis`; production services with rate limiting enabled must not fall back to memory.

Generated AI modules attach `Arc<roze_ai::AiRuntime>` through existing application extension hooks. Keep AI runtime access behind `application::ai::runtime(&ctx)` and pass inbound `&roze_context::Context` through model, tool, graph, RAG, and team calls so permissions, deadlines, cancellation, tenant, trace, and request IDs stay uniform.

## Stream Worker Layout

Generated stream workers use Roze MQ primitives and are beta-level scaffolds. They generate producer, consumer, envelope, config, type, and README files from event-capable contracts.

Ownership rules:

- `src/stream/consumer.rs` owns business message handling and is preserved by `--update`.
- generated envelope/type/config glue is generator-owned.
- stream consumers should use `roze_mq::{Delivery, Subscriber}` and make `ack`, `nack`, retry, dead-letter, and idempotency behavior explicit.
- stream handlers should preserve Roze tracing/context conventions and avoid blocking async worker tasks.
- generated stream worker entrypoints should run under `roze_service::ServiceGroup`, propagate shutdown into consumer tasks, and stop workers before returning.
- generated stream worker create, `--update`, and `--force` paths should leave framework-owned Rust glue rustfmt-clean while preserving `src/stream/consumer.rs` during updates.

## API Contract Syntax

Roze `.api` files support:

- `syntax = "v1"`
- `info (...)`
- `type Name { ... }` and grouped `type (...)`
- `service name { ... }`
- `@server`, `@handler`, `@doc`, `@middleware`, and REST `@maud`
- `@permission` before REST routes or RPC methods
- imports
- HTTP methods `get`, `post`, `put`, `patch`, and `delete`
- route signatures with optional request and response types

Routes without request types receive `EmptyReq`. Routes without response types receive `EmptyResp`.

Do not generate REST from contracts containing RPC-only definitions, or RPC from contracts containing REST-only route definitions.

Go-zero-compatible block comments (`/* ... */`) preserve source line numbers in parser diagnostics. Route `@doc` blocks can set `respCode` to select the OpenAPI response schema's status and `responses` to document additional statuses using entries such as `201-Created<br>409-Conflict`. These annotations feed exported OpenAPI and `/openapi.json`. The handler controls the status sent on the wire.

## Permissions And Idempotency

Use `@permission` before REST routes or RPC methods to declare required permissions. Generated REST handlers call `roze_middleware::enforce_permissions` after authentication; generated RPC servers call `roze_rpc::rpc::enforce_permissions`. All declared permissions are required. Permission values come from Roze request context metadata and propagate as `x-roze-meta-permissions`; REST OpenAPI operations expose them as `x-roze-permissions`.

Generated application logic should read identity and authorization state through stable helpers such as `current_subject`, `current_user_id`, `current_admin_id`, `current_tenant`, `current_roles`, `current_permissions`, and `current_scope`. Applications still own authentication and must populate subject, tenant, roles, scopes, and permissions in `roze_context::Context`.

When service-level `auth` is configured in `rest.middlewares`, generated common middleware should require Bearer JWTs except for `auth_public_routes`. Verified claims populate subject, tenant, roles, permissions, and scopes. Client-supplied identity propagation headers such as `x-roze-subject`, `x-roze-tenant`, roles, permissions, scopes, and legacy aliases are stripped by default; enable `trust_forwarded_identity_headers` only behind a trusted proxy that authenticates and replaces those headers.

Use `@middleware idempotency` before mutating REST routes or RPC methods to opt into duplicate-request handling. REST requires an `Idempotency-Key` header and RPC requires `idempotency-key` metadata. Generated `ServiceContext` holds `Arc<dyn roze_middleware::IdempotencyStore>`. `idempotency.store: auto` selects `RedisIdempotencyStore` when `cache.url` exists, `redis` requires cache configuration, and a generated production service with idempotent routes refuses a memory store. Use service/environment-specific Redis key prefixes and load Redis URLs through secret configuration.

Generated TypeScript clients expose `IdempotentRequestOptions` and require `idempotencyKey` for idempotent REST route calls. Generated JavaScript clients document the same required option with JSDoc. The SDK forwards it as `Idempotency-Key`; callers must reuse a key only for retrying the same logical mutation.

Idempotency records include key scope, canonical request fingerprint, processing lease, and completed JSON response. Matching completed requests replay, live leases conflict, expired leases can be reclaimed, different requests with the same key conflict, and failed logic releases unfinished records. Preserve stable error codes such as `IDEMPOTENCY_MISSING_KEY`, `IDEMPOTENCY_IN_FLIGHT`, `IDEMPOTENCY_KEY_REUSED`, `IDEMPOTENCY_STORAGE_UNAVAILABLE`, and `IDEMPOTENCY_REPLAY_INVALID`.

## Field Sources And Types

Fields can bind from `path`, `query`, `form`, `header`, or JSON tags. Without a source tag, `rozectl` infers path parameters from `:name` route segments and otherwise treats fields as JSON body fields.

Generated DTO fields use Rust `snake_case` and `serde(rename = "...")` when wire names differ.

Header fields marked `validate:"optional"` or `validate:"omitempty"` generate as `Option<T>` and are optional OpenAPI parameters. Missing headers reach application logic as `None`; present values are parsed and validated normally. Header fields without either rule remain required.

Common scalar mappings:

- `string` or `String` to `String`
- `int` to `i64`
- `uint` to `u64`
- `bool` to `bool`
- explicit Rust-like numeric types to the same Rust type
- `[]T` or `Vec<T>` to `Vec<T>`
- `map[K]V` or `HashMap<K,V>` to `std::collections::HashMap<K,V>`

## Validation

`rozectl` reads Go validator-style tags. Prefer native Rust `validator` derive attributes where possible, then generated request-level checks for rules Rust derive cannot express.

Important mappings:

- `required` on strings/containers maps to non-empty length checks.
- `min`, `max`, `len`, `gt`, `gte`, `lt`, and `lte` map to length/range checks depending on type.
- `email`, `url`, `ip`, `ipv4`, `ipv6`, `contains`, and `excludes` map to native validator support.
- `oneof`, `startswith`, `endswith`, `alpha`, `alphanum`, `ascii`, `numeric`, case rules, cross-field comparisons, and conditional required rules are request-level checks.
- `optional` and `omitempty` skip generated validation.

Cross-field comparisons should be generated only when both fields map to the same Rust type.

## Middleware

Service-wide REST middleware lives under `rest.middlewares` in `config.yaml`. Built-ins include recover, trace, stat, prometheus, cors, timeout, max connections, shedding, gunzip, request context, auth, and request body limits. When configured, `request_body_limit_bytes` replaces the native extractor's 2 MiB default and enforces the actual decompressed body size before extraction, including requests without `Content-Length`; optional gunzip runs first. Oversized bodies return `413`, while accepted JSON/Form/raw/custom extraction reuses shared body bytes without a second payload copy. Without the setting, native extractors retain the 2 MiB default.

Route-scoped middleware declared in `.api` is resolved as built-in first. Unknown names generate custom application middleware files.

Built-in names include `auth`, `jwt`, `trace`, `recover`, `stat`, `prometheus`, `metrics`, `cors`, `timeout`, `rate_limit`, `breaker`, `max_conns`, `shedding`, `gunzip`, `body_limit`, and `idempotency`.

Prefer built-in middleware names in `.api` annotations and `config.yaml` before generating custom middleware files. Custom middleware should focus on product-specific behavior and should still preserve Roze request context, tracing spans, metrics labels, error shape, and timeout/cancellation behavior.

Business logic should log with `tracing` macros directly. Do not pass or construct trace ids manually; Roze middleware carries trace ids in the request span.

Generated REST, RPC, and stream entrypoints emit structured lifecycle logs for configuration readiness, dependency setup, registry or subscription readiness, shutdown, stop, and failure. Generated binaries retain `roze_log::TracingGuard` for the complete service lifetime. Application logic emits started and exactly one completed or failed event with elapsed time and request correlation; Maud adds `html.render.completed` without rendered HTML. Safe debug logs may include route matches, middleware plans, retry decisions, stream ack/nack, model query kinds, WebSocket lifecycle decisions, and ServiceGroup phase changes, but must not include request/message bodies, rendered HTML, auth/cookie values, SQL arguments, fallback payloads, or dependency response bodies. Use `roze_log::Sensitive` when a value must be represented as `[REDACTED]` for both `Display` and `Debug`.

## HTTP Request Signing And CORS

Set `signature: true` in the applicable `.api` `@server` group and regenerate with `rozectl api generate --update`. A nested `signature: false` overrides inheritance. Configure `rest.middlewares.signature` with a service-specific `audience`, `tolerance_secs`, and a `keys` map of key IDs to secret references. Supply unpredictable keys of at least 32 bytes and keep both key IDs configured while rotating. Configure `redis_url` for a shared replay store across replicas. The default in-memory replay store is per process and replay-store failures deny requests.

Use TLS and the framework's `roze_middleware::signature::sign_request` for Rust integrations. Sign the outgoing method, exact raw path/query, content type, and body bytes as received after any configured gzip decoding. Use a fresh nonce on every attempt, including retries, and keep HMAC keys in the backend for browser-to-backend integrations. Routes can combine signatures with JWT. Invalid, expired, and replayed signatures produce `401`. Oversized signed bodies produce `413`. Generated OpenAPI groups all four signing headers in one security requirement object. Use the upstream contract for wire-format details. [Roze middleware contract](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/contracts/middleware.md#http-request-signing)

For credentialed browser requests, set `allow_credentials: true` with an explicit trusted `allow_origins` list. Empty and wildcard origin lists allow public origins without credentials. With explicit origins and credentials enabled, wildcard methods and headers reflect the actual preflight request values.

## Service Context And Lifecycle

`src/svc/mod.rs` is the generated place for shared clients and framework state, not business workflows, and REST/RPC `--update` may replace it. Use `src/application.rs::configure_context` for application-specific attachment of report data sources and other resources after the generated `ServiceContext` is constructed, and `src/application.rs::register_services` for background workers that must join the generated `ServiceGroup`. Prefer generated `ServiceContext` slots and Roze crates for:

- health registry and dependency readiness checks
- optional cache clients
- shared memory/Redis rate limiter
- optional NATS JetStream/MQ clients
- outbox relay state and persistent outbox stores
- optional object storage clients
- idempotency stores
- managed upstream RPC clients discovered by `rozectl`
- model/search clients generated by `rozectl`
- registry/config/gateway clients where the generated surface supports them

Generated model clients attached to `ServiceContext` own Roze database routing. SeaORM is the default for newly generated SQL models; select Toasty explicitly with `--orm toasty`. Mongo model generation records `[package.metadata.roze.model] backend = "mongo"`, adds the optional `roze_mongo::MongoDatabase`, connects it from typed config, registers its health check, and supplies the model context hook. REST/RPC `--update` uses that metadata to restore generated Mongo wiring, so keep application resources in `src/application.rs` instead of editing `src/svc/mod.rs`.

Use `ctx.model().transaction(...)` for atomic SeaORM work across generated repositories: the scoped client retains hooks, policies, scopes, and builders, pins all reads/writes to the same primary transaction, bypasses cached reads, flushes invalidations only after commit, and discards them on rollback. For sharded entities, use generated routed accessors such as `ctx.model().order_for_key(&tenant_id)?` or `ctx.model().toasty_db_for_key(&tenant_id)?`; a plain repository accessor for a sharded SeaORM model is intentionally rejected before SQL. Use `ctx.model().transaction_for_key(&key, ...)` for one-shard SeaORM work or the lower-level `ctx.sharded_db()?.transaction_for_key` boundary; neither creates a cross-shard transaction.

`roze_service::ServiceGroup` provides `RuntimeService`, `FnService`, `ServiceGroupConfig`, `ServiceGroupHandle`, and `LifecycleState` with `Starting`, `Running`, `Draining`, `Stopped`, and `Failed` phases. Use it for HTTP/RPC/consumer/job/background services that must share one shutdown signal and stop-hook timeout. When jobs are involved, prefer the `roze-job::JobService` adapter instead of hand-rolled loops.

Do not keep `/readyz` green during shutdown. If adding custom background services, wire them into the shared lifecycle so readiness, draining, stop hooks, lifecycle snapshots, and task timeouts remain observable and testable.

On readiness failure or startup timeout, the service group signals shutdown, runs bounded stop hooks, and waits for service tasks. The generated stream scaffold reports unexpected worker exits, dropped deliveries, and broker settlement failures to `ServiceGroup`.

## Generated Ops Assets

Generated REST and RPC services may include `ops/production-evidence.md`, `ops/governance-baseline.yaml`, Prometheus/Grafana/SLO assets, failure-injection, rollout, incident-response, capacity, security, runtime-hardening, error, communication, cache, data-access, and interface-governance plans, plus `ops/production-verify.ps1`, `ops/production-verify.sh`, `ops/ci-evidence-policy.yaml`, `ops/evidence-manifest.yaml`, and `.github/workflows/roze-production-verify.yml`.

Treat those files as generated production gates and review artifacts, not business logic. In CI or release checks, run:

```powershell
powershell -ExecutionPolicy Bypass -File ops\production-verify.ps1
```

On Linux CI, run `bash ops/production-verify.sh`. Treat CI success as a precondition, not a replacement, for soak and failure-injection evidence.

Keep these generated assets aligned with the service boundary whenever `.api`, `.proto`, config, generated layout, or production-readiness rules change.
