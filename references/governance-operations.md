# Governance And Operations

Use this reference for production behavior across config, middleware, registry, gateway, MQ, cache, DTM, metrics, tracing, and smoke verification.

## Configuration

Applications should use `roze-config::ServiceConfig`. Generated REST/RPC services wrap it in `ServiceConfigWithApplication<ApplicationConfig>` and load the preserved typed top-level `application` section through `load_service_with_application`. Local files default to `config.yaml`; environment variables and config center values are overrides or hot-update sources.

Prefer Roze config loading, environment override, config center, typed service and application config, strict service validation, and hot-reload hooks before introducing application-local config systems. Application values receive normal Roze secret resolution, the whole typed payload is redacted from `Debug`, and production rejects unknown fields against both built-in and application schemas before binding listeners. Newly generated `ApplicationConfig` derives Veil redaction for every field; preserve its hidden zero-sized marker when extending an initially empty type. Existing application-owned config files require explicit migration because `--update` preserves them.

Use built-in secret references for sensitive configuration: `env://NAME`, `${NAME}`, and `file://path`. Relative secret files resolve beside the primary config file, trailing line endings are removed, and `load_with_secret_provider` supports custom providers. JWT key IDs must be unique, resolved HMAC secrets must be at least 32 bytes, and startup fails before listeners are created when secret resolution or validation fails. Roze re-exports Veil derives through `roze_config::redaction`; keep `veil` as a direct dependency where generated derive code references it, disable its runtime-toggle feature, and use fixed-length masking. This protects `Debug` only, not `Display`, Serde, responses, or storage, so never log secret fields directly.

Config center reloads must preserve the last valid configuration when a new payload fails to parse. Rebuild hot-updated subsystems by changed section or config signature instead of restarting everything for unrelated changes.

A single change event applies after the debounce window, with newer snapshots superseding pending ones. Etcd reads an initial snapshot and watches from the next revision. After compaction it resnapshots and resumes from the fresh revision. Dropping the last `ConfigCenter` handle cancels the poll or watch.

Current generated application integrations require an explicit `ROZE_CONFIG_CENTER_KEY`. Treat `ROZE_CONFIG_CENTER_NAMESPACE` and `ROZE_CONFIG_CENTER_APP` as audit metadata only; do not infer a key from them or depend on legacy environment aliases.

Generated services should load config through `roze_config::load_service`, which resolves secrets and validates semantic constraints before listeners bind. Production rejects unknown fields, invalid governance ranges, zero limits, zero `tokens_per_refill`, zero timeouts, overflowing refill arithmetic, invalid rate-limit key policies, missing production Redis configuration for enabled rate limits, and empty rate-limit namespaces. Development and test profiles keep unknown fields warning-only so app-owned experimental sections remain usable. Debug output must redact database, cache, broker, storage, registry, RPC-client, rate-limit Redis, token, and credential values. Roze now uses `jsonwebtoken` 11 while retaining the explicit AWS-LC provider and existing JWT/OIDC validation contract.

Generated REST/RPC binaries resolve configuration from `ROZE_CONFIG_PATH`, then `config.yaml` beside the crate manifest, then working-directory `config.yaml`. In deployments, prefer `ROZE_CONFIG_PATH` pointing at the deployment-owned YAML and keep source-tree configs as examples or development defaults.

AI provider settings live under `ServiceConfig.ai` and use the same secret reference resolution. `roze-ai` must not read config files or environment variables directly; provider debug output must not include API keys.

When adding config fields, update example configs, contract docs, and tests.

Database config supports `direct`, `proxy`, and `sharded` modes. Direct/proxy modes use one logical primary `url` plus optional top-level `replicas`; proxy mode delegates physical table sharding to a ShardingSphere/Vitess-compatible proxy. Native sharded mode requires `database.topology.name`, `routing: fnv1a64-jump-v1`, and explicit shard IDs with one primary and optional replicas. In sharded mode, top-level `url` and `replicas` must be absent. Duplicate, empty, or unsafe shard IDs fail startup, and pool limits apply per primary or replica.

Full SQL statement logging is disabled by default with `database.sqlx_logging: false`. When enabled, ordinary statements log at `DEBUG` and queries slower than the positive `slow_query_threshold_ms` log at `WARN`; the default threshold is 1000 ms. Keep production `INFO` output to bounded operation summaries, duration, and affected-row counts rather than full SQL text or arguments.

Treat shard topology changes as data-placement changes. Reordering YAML is safe because shard IDs are sorted before routing, but adding a shard ID must append after existing IDs to keep Jump Hash movement bounded. Insert, removal, or rename requires an application-owned migration or dual-read/write plan before publishing the topology. Roze does not move shard data automatically.

## Context, Errors, Logs, And Metrics

REST, RPC, gateway, MQ, and job entry points should propagate standard Roze context values:

- request id
- trace id
- tenant
- locale
- auth subject
- verified client IP when available
- metadata
- retry budget

If request id or trace id is missing, the entry point should generate and return it where the protocol supports headers/metadata.

HTTP errors use `RozeError` and `roze-result::ApiResponse`. The generated contract has one numeric envelope: `code: 0` means success, and standard framework errors use their HTTP status as the numeric code. Use typed response data for domain details, and never place user input, resource identifiers, or high-cardinality values in `code`. RPC errors use `roze_rpc::rpc::status_from_error` and preserve bounded numeric code, kind, request/trace IDs, locale, and retry metadata.

Use the documented standard numeric meanings consistently: 400 invalid request, 401 missing or invalid authentication, 403 authorization failure, 404 not found, 409 state or uniqueness conflict, 412 failed precondition, 429 rate limit, 500 internal failure, and 503 temporary unavailability. HTTP status remains authoritative even when the body carries a numeric code.

Critical generated lifecycle, REST, RPC, Stream, WebSocket, Maud, AI, and job boundaries emit stable dotted `event` fields from `roze_log::events`. HTTP request middleware and generated gRPC adapters own terminal events. Error conversion supplies the bounded status, code, and error kind, and the boundary records correlation fields. Keep the returned `TracingGuard` alive for the complete service lifetime so asynchronous logs and OpenTelemetry spans flush during orderly shutdown. [Logging patterns](logging-patterns.md)

Prefer Roze context, error, result, tracing, and metrics helpers at every protocol boundary. Do not invent parallel request-id, trace-id, locale, tenant, response-envelope, or error-code conventions inside one service.

Context is request metadata, not a global resource container. Keep DB/Redis/RPC clients in `ServiceContext`; keep business user details in explicit request extensions or logic parameters. Do not automatically propagate tokens, cookies, authorization headers, arbitrary user input, or high-cardinality values into context metadata or metrics labels.

AI model, tool, workflow, RAG, and team boundaries must receive the inbound Roze context. Do not create a separate AI context, permission system, retry loop, cache, storage layer, or service lifecycle.

Metrics conventions:

- HTTP route metrics: `roze_http_route_*`
- RPC method metrics: `roze_rpc_method_*`
- gateway metrics: `roze_gateway_*`
- MQ metrics include topic, group, partition, offset, attempt, and outcome labels where relevant
- database sharding metrics include `roze_database_shard_routes_total{topology,shard}` and `roze_database_shard_health_checks_total{topology,shard,outcome}`

Logs for request-scoped work should include request id or trace id through spans. Governance events such as hot reload, retry, breaker, rate limit, dead letter, and fallback should use structured fields.

## Registry, Gateway, And Route Governance

Service discovery should go through `roze_rpc::registry`, including memory, DNS, etcd, consul, and cached resolver modes.

Etcd registry and RPC-client discovery support TLS, mTLS, authentication, token refresh, CA files, client cert/key pairs, and endpoint failover through `RegistryConfig` / `RpcClientEtcdConfig`. Configure cert/key fields together, keep `insecure_skip_verify` false outside controlled diagnostics, and keep credentials in secret references rather than `roze-service.yaml`.

Prefer Roze registry, gateway, retry, timeout, breaker, rate-limit, fallback, and outlier detection surfaces before adding local service-discovery or traffic-governance code.

Gateway upstreams can come from static upstream config or registry discovery. Dynamic discovery should filter by instance tags, health, and outlier state before weighted selection.

Route-level governance has higher priority than service-level and global config. This applies to timeout, retry, rate limit, breaker, fallback, and related controls.

Retries should count only real retry attempts, not the final failed attempt.

`roze_config::GovernanceConfig` is the source of truth for shared policy. At protocol boundaries, resolve one authoritative `GovernancePolicy` with `resolve_policy(key)` or `resolve_policy_for(keys)` instead of merging global and scoped fields independently. Scoped fields override only when present, omitted fields inherit global values, and disabled fallback entries do not silently inherit as enabled.

REST applies timeout, rate limit, breaker, shedding, and fallback. RPC applies timeout, retry budget, rate limit, breaker, shedding, and fallback. MQ `spawn_consumer_with_governance` and job helpers such as `add_governed`, `spawn_with_governance`, and `spawn_once_with_governance` apply timeout, bounded full-jitter retry, retry budget, rate limit, breaker, and shedding before ack/nack or job completion settlement. Fallback is response-oriented; MQ and Job must not reinterpret fallback as ack, success, or suppressed failure.

All governed boundaries should emit `roze_resilience_decisions_total` with bounded `boundary` values such as `rest`, `rpc`, `gateway`, `mq`, or `job`. Keep policy state local to the data path except for explicitly configured external stores such as Redis-backed rate limiting.

Distributed rate limiting uses one Roze contract across REST, RPC, and Gateway. Token buckets use capacity `burst` and sustained rate `tokens_per_refill / refill_ms`; `tokens_per_refill` defaults to 1 for compatibility, and retry delays round up to at least one millisecond. Memory and Redis stores must use the same calculation. `governance.rate_limiter.store: auto` selects an explicit `governance.rate_limiter.redis_url`, then `cache.url`, then memory only outside production; `redis` requires a usable URL. `key_prefix` plus namespace scopes Redis keys, and generated services default namespace to `ServiceConfig.profile`. Store operations are bounded by `timeout_ms`; `fail-closed` returns REST/Gateway `503` or RPC `Unavailable` on store outage, while `fail-open` allows the request and records a degraded decision.

Rate-limit keys are composite and ordered. Supported dimensions are route, verified client IP, authenticated subject, authenticated tenant, and explicitly listed headers or RPC metadata. Use `missing: reject` for production policies unless grouping missing identities is intentional. Header dimensions must not contain secrets; prefer subject or tenant claims over client-controlled headers. Roze hashes complete identity material before storage, and raw identity values must not appear in Redis keys, logs, or metrics.

Shard and rate-limit metric labels must stay bounded. Never use tenant IDs, raw shard keys, database URLs, SQL, credentials, auth values, request bodies, subjects, client IPs, or arbitrary header values as metric labels or debug log fields.

For in-cluster RPC discovery, set `target: k8s://orders/order-rpc:8080`. The resolver merges Service EndpointSlices, filters out endpoints marked `ready: false`, and relists when a watch ends or its revision expires. Without an explicit port it selects the first valid TCP port on each slice. Enable the caller Pod's ServiceAccount token and CA mount when using this mode, and grant the account `list` and `watch` for `discovery.k8s.io/endpointslices` in the target namespace. The deployment template disables automount by default. [Roze microservice contract](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/contracts/microservice-framework.md)

## Gateway Native HTTP Governance

The native HTTP gateway compiles route policy into an immutable runtime snapshot. Precedence is explicit route fields, then `governance.routes`, then global governance, then gateway defaults. Ordinary HTTP requests enforce method constraints, request-size limits, rate limits, shared breaker state, bounded adaptive shedding, timeout, fallback, and gateway metrics.

Gateway retries are limited to idempotent HTTP methods: `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, and `TRACE`. Network failures and 500/502/503/504 responses use Roze's exponential full-jitter backoff, `max_backoff_ms`, route/service retry budgets, and the inbound deadline. Do not schedule a retry if its backoff would consume the remaining deadline. Count `attempt` only for calls that actually reach an upstream, and settle the breaker once for the final logical result.

Registry-backed gateway routes should rediscover before every upstream attempt. Merge service and route instance tags with route tags taking precedence; tag mismatches fail closed. Weighted selection uses bounded cursor selection rather than expanding candidates by weight. Connection errors, timeouts, and 5xx responses feed passive outlier ejection, so retries pick again from the remaining healthy set. Active probes use separate healthy/unhealthy thresholds and should end when the gateway runtime is dropped.

Native CORS runs before route matching and before the governance chain. Preflight checks validate origin, method, and headers without consuming rate-limit, breaker, shedding, or upstream capacity; accepted and rejected preflights still produce metrics. Ordinary responses should emit allow-origin only for configured origins.

SSE and WebSocket forwarding must stream without buffering full upstream bodies. The route timeout covers request and response headers; after an SSE or WebSocket stream is established, use `stream_idle_timeout_ms` and `max_stream_connections` with route, service, then gateway precedence. WebSocket upgrades still pass through auth, rate limit, breaker, shedding, registry/tag/health/outlier decisions, validate RFC 6455 version/key and `Sec-WebSocket-Accept`, and reject unrequested subprotocols. `wss`/`https` upstreams use strict TLS validation; plaintext fallback is forbidden.

Config-center reloads build a complete new runtime before atomic replacement. New requests use the new snapshot, in-flight HTTP/SSE/WebSocket work keeps its old snapshot, and rate limits, breaker state, retry budgets, outlier/health state, stream capacity, registry cursors, HTTP client, and TLS state survive replacement. Changes outside `gateway`, `auth`, `governance`, or `registry` should be skipped. Parse errors, invalid policy, registry construction failures, gateway-section removal, and listen-address changes retain the last valid runtime and record structured reload outcomes.

For HTTP/JSON-to-gRPC, configure a route's `grpc.descriptor_set` using Protobuf descriptors built with imports, plus `grpc.method` with the fully qualified method name. Map each input field from one of the body, query, or path. Gateway auth, rate limiting, deadlines, and upstream selection apply. A static upstream can use `grpc_discovery_prefix` for reflection discovery of `google.api.http` bindings, with explicit routes taking precedence. Server streams return `application/x-ndjson`. Client uploads stream within the body limit and are consumed once, so retries require replayable input. Full-duplex use needs HTTP/2 and disabled request and response buffering at intermediate proxies. [Roze gateway contract](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/contracts/gateway.md)

## Data, Cache, Events, And DTM

Use `roze-sms` for provider-neutral SMS delivery. Its native Aliyun Dysmsapi provider uses a shared HTTP client, ACS3-HMAC-SHA256 signing, startup validation, bounded metrics, fixed redaction, and conservative retries. Compose sends with `roze-rate-limit`, Redis idempotency, and SQL outbox plus `roze-job`/`roze-mq`; never log phone numbers, OTPs, template parameters, or credentials. Treat timeout and response-body failures as `UnknownOutcome` and do not retry automatically because the provider may already have accepted the message. OTP generation, digest storage, TTL/attempt limits, one-time consumption, captcha, and abuse policy remain application responsibilities. Use `MockSmsProvider` in tests; its health check performs local validation and never sends a real message.

Use `roze-local-cache` for in-process Moka-backed cache with TTL, capacity eviction, time-to-idle, and hit/miss statistics.

Use `roze-cache` and Redis helpers for distributed cache. Cache-aside loading should use `roze-singleflight` to avoid hot-key miss stampedes.

`roze-redis` owns standalone and Redis Cluster topology. Standalone `cache.url` remains backward compatible; Cluster services configure `cache.cluster_urls`. `roze-cache`, Redis idempotency, and `roze-rate-limit` reuse that topology so MOVED/ASK, slot discovery, and topology refresh stay in the shared Redis client. Generated REST/RPC `ServiceContext` must pass `cache.cluster_urls` to primary cache construction, idempotency, and inherited rate-limit configuration. Existing single-URL services require no change.

Redis Lua operations currently use one key per invocation and are single-slot safe. New multi-key Redis scripts or transactions must use an explicit shared hash tag such as `{tenant-id}` and validate it before execution.

Prefer Roze cache abstractions, singleflight, outbox, object storage, MQ publisher/consumer, local transaction helpers, and `roze-query` read-model composition before adding local concurrency, retry, dead-letter, transaction orchestration, media URL, or fan-out query code. Use the independent `roze-dtm` contract for distributed coordination.

High-frequency in-memory lookup/index paths use concurrent maps/sets where the framework already chose them, including metrics, singleflight, registry, session, WebSocket, eventbus, and MQ stores.

Reliable event publishing should prefer outbox relay and publish through a `roze_mq::Publisher`.

Generated REST/RPC `ServiceContext` values can expose `Arc<dyn roze_transaction::OutboxStore>`. The default in-memory outbox is for local development and tests. `roze-transaction-sql` is the official PostgreSQL/MySQL `OutboxStore` and implements `TransactionalOutbox` for both `sea_orm::DatabaseTransaction` and `toasty::Transaction`; both adapters use the same schema and idempotency rules. Toasty rejects non-SQL drivers and backend/dialect mismatches before insert. Generated `outbox.store: auto` selects SQL when `database.url` is configured, and production rejects an enabled memory store. Use bundled migrations or an approved migration flow, then run the long-lived relay through `roze_transaction::run_outbox_relay`, which accepts concrete or dynamic `roze_mq::Publisher` values. Local enqueue notifications wake it immediately, empty polls back off from positive `interval_ms` to `max_idle_interval_ms`, and non-empty batches drain without delay. Keep bounded polling because other processes and commit timing can bypass in-process notifications; require `max_idle_interval_ms >= interval_ms`. Its `relay_outbox_batch` primitive still owns claim, lease recovery, retry/dead-letter state, replay, cleanup, and `roze_outbox_events_total` metrics.

Generated object-storage integration should keep application logic working with object keys and `FileMetadata`. Use `ServiceContext::media_url` / `resolve_media_url` instead of constructing provider URLs by hand; `issue_upload_token` should return normalized keys, expiration, upload policy, and provider presigned requests.

`roze-storage` supports local storage and an S3-compatible runtime adapter with AWS Signature V4, path-style endpoints, `put_object`, `get_object`, `delete_object`, `stat_object`, and bounded signed PUT/GET URLs. Qiniu Kodo reuses the same SigV4 runtime through its official S3-compatible endpoint, region ID, S3 bucket name, and AK/SK. Tenant prefixes, upload validation, metadata, ETags, and endpoint ports in the canonical `Host` header are framework-owned behavior. Aliyun OSS and Tencent COS remain provider-SDK boundaries and their mutation methods should fail closed until dedicated signing exists. Real MinIO/S3 evidence requires the ignored round-trip test with `ROZE_TEST_S3_ENDPOINT`; real Kodo evidence is credential-gated and must never print AK/SK.

Generated model repositories use versioned cache keys via `roze_cache::model_cache_key`, and create/update/delete/soft-delete paths should invalidate every configured lookup key after a successful database write. Use `InvalidationPlan` for writes outside generated repositories. For bounded-staleness read models, use `get_or_load_consistent_option` with `CacheConsistencyPolicy` so stale-on-error cannot outlive the hard TTL window.

Use `roze-query::QueryComposer` for read-model fan-out. Configure total request budget, per-upstream timeout, max fan-out, concurrency, and strict vs partial failure behavior instead of hand-rolling joins across downstream calls.

MQ consumers must make ack/nack, retry, dead letter, and idempotency behavior explicit. Kafka should be constructed through `roze_kafka::build_runtime` or generated stream workers so business code depends only on `roze_mq::{Publisher, Subscriber}`. Use provider `rdkafka` for production consumers; `rozectl stream gen --broker rdkafka-cmake` selects the Windows-friendly bundled build while retaining runtime provider `rdkafka`. `memory` is for development/testing, and `rust-native`/rskafka is experimental publish-only because it lacks consumer groups and offset commit semantics.

NATS JetStream subscriptions are subject-scoped by default. Use `NatsSubscribeOptions` when filter subject, durable name, ack policy, or deliver policy must be explicit. Reusing an explicit durable across processes opts into competing consumers; reusing one with incompatible filter/ack/deliver configuration fails with a diagnostic error instead of silently sharing the wrong consumer.

Distributed TCC, Saga, Message, Workflow, and XA coordination belongs to the independent [`roze-dtm`](https://github.com/roze-team/roze-dtm) repository. Roze keeps local transactions, in-process compensation, inbox/outbox, MQ, context, config, and governance primitives; it does not mount or deploy the coordinator. Depend on `roze-dtm` with a full Git revision and use its `DtmHttpClient` or `DtmGrpcClient`; do not copy its SDK or invent an in-workspace `apps/roze-dtm` service.

Pin the exact Roze revision consumed by DTM, deployed DTM revision, package/OpenAPI protocol versions, topology, storage, and evidence digests. Run `python scripts/check-roze-dtm-compatibility.py --dtm-dir ../roze-dtm --output <report>` from the Roze checkout; release CI must check the revision recorded in `docs/integrations/roze-dtm-compatibility.json`, not moving `main`. Use `--require-roze-head` only for coordinated upgrades that require DTM's Roze dependency to equal the current checkout.

Keep DTM endpoints, token secrets, timeouts, and `expected_revision` in typed application configuration. Before traffic, compare that exact full revision with `GET /api/dtmsvr/version`'s `release_revision`; missing or mismatched production configuration fails closed. Propagate Roze request/trace context, use a stable idempotency key per logical mutation, and query state after ambiguous timeouts.

Deploy DTM as a separate workload with explicit TLS/trust roots, bearer scope, network policy, persistent storage, workers, recovery, retention, audit, readiness, metrics, tracing, and topology. Generated `ops/data-consistency.yaml` treats it as an external dependency. Distributed-transaction production claims require exact-revision evidence for failure injection, crash/restart and delayed-message recovery, cross-language compatibility, and sustained runs; Roze's local outbox/compensation reference systems do not prove coordinator behavior.

Kafka manual settlement advances a partition commit only past consecutively settled deliveries. Kafka and NATS JetStream keep the original delivery unsettled if publishing to the retry or dead-letter destination fails. If any NATS server URL is `tls://`, configure TLS trust for the entire connection pool, including discovered servers. For RabbitMQ, use `roze_rabbitmq::RabbitMq` as the publisher/subscriber and call `declare_topic` to bind a consumer group before publishing. Use publisher confirms, handle unroutable publishes, and configure prefetch and dead-letter policy for consumers. [Roze queue contract](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/contracts/queue.md)

Persistent outbox messages stop being eligible at the attempt limit. Explicit dead-letter replay resets the attempts. Custom durable `OutboxStore` implementations need an atomic lease comparison in `settle_claim` so a stale worker cannot settle a delivery reclaimed by another worker. [Roze persistent outbox contract](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/contracts/persistent-outbox.md)

## VM And Systemd Deployment Layout

Every deployment must declare a canonical project name and service name. Use lowercase kebab-case for both. The project name groups related services under `/opt/<project-name>/`; the service name identifies one executable and is the top-level `name` in that service's deployment-owned `config.yaml`.

Deploy each host-based service under `/opt/<project-name>/<service-name>/`. The service directory contains exactly two files and one directory:

```text
/opt/one-auth/
  <service-name>/
    <service-name>
    config.yaml
    logs/
```

For this project, the project root is `/opt/one-auth/`. Each immediate child directory is one service named `<service-name>`, and its config path is `/opt/one-auth/<service-name>/config.yaml`. The matching deployment config must declare the service name:

```yaml
name: <service-name>
```

For any project, set `WorkingDirectory=/opt/<project-name>/<service-name>`, `ExecStart=/opt/<project-name>/<service-name>/<service-name>`, and `Environment=ROZE_CONFIG_PATH=/opt/<project-name>/<service-name>/config.yaml`. Name the systemd unit `<project-name>-<service-name>.service` so services with the same local name cannot collide across projects.

Do not place source code, `Cargo.toml`, shell scripts, `.env` files, PID files, release archives, checksums, temporary downloads, backups, or versioned release directories inside a live service directory. Keep the systemd unit under `/etc/systemd/system/`, secrets in an approved external secret/file location, and release plus rollback artifacts in a deployment-owned staging/archive location outside `/opt/<project-name>/<service-name>`.

Create `logs/` before startup and make only that directory writable by the service account. Keep the binary executable and non-writable by the service process; keep `config.yaml` read-only with the narrowest practical group access. When Roze file logging or audit logging is enabled, resolve its directories under `/opt/<project-name>/<service-name>/logs/`; otherwise the platform may collect stdout while the required `logs/` directory remains available.

Stage and verify a release outside the live directory, stop or drain the service, replace only the binary and deployment-owned `config.yaml`, preserve `logs/`, then restart and verify startup, readiness, and revision. Store the previous binary/config outside the live service directory for rollback. A deployment check must fail when the configured service `name`, service-directory basename, binary, or systemd service component differ, or when the service directory contains anything other than `<service-name>`, `config.yaml`, and `logs`.

This layout governs VM/bare-metal and systemd deployments. Container images retain Roze's generated image contract, including `/usr/local/bin/<service-name>` and `ROZE_CONFIG_PATH=/etc/roze/config.yaml`; do not force the `/opt` host layout into a container image.

## Production And Smoke Verification

Roze 1.x provides stable public APIs, CLI commands, generated layouts, configuration schemas, metrics/events, and documented runtime ordering under Semantic Versioning. Operational evidence is independent: stable API does not mean every workload, dependency topology, or failure mode is battle-tested. Pin the Roze Git revision or signed tag, inspect generated diffs, run smoke/release gates, and only make long-run production claims when the maturity matrix and production evidence link passing artifacts.

Run targeted crate tests for local changes. Useful slices:

```bash
cargo test -p rozectl -- --skip postgres --skip mysql --skip mongo
cargo test -p rozectl -- --ignored --skip postgres --skip mysql --skip mongo
cargo test -p roze-rpc
cargo test -p roze-config
cargo test -p roze-mq
cargo test -p roze-gateway
cargo test -p roze-service -p roze-bootstrap -p roze-shutdown
cargo test -p roze-job
cargo test -p roze-storage
```

Project-level smoke scripts:

```bash
bash scripts/production-smoke.sh
bash scripts/production-smoke.sh --with-compose
bash scripts/rozectl-smoke.sh
bash scripts/release-gate.sh
bash scripts/production-evidence-smoke.sh
bash scripts/production-evidence-promotion-smoke.sh
bash scripts/production-release-audit.sh --json-out target/production-release-audit.json
```

`--with-compose` starts integration dependencies such as etcd, consul, Kafka, NATS, Redis, Postgres, MySQL, MongoDB, Elasticsearch, OpenSearch, and Meilisearch.

`scripts/release-gate.sh` is the high-signal local gate for formatting, clippy, Gateway, Config Center, MQ, lifecycle/bootstrap, `roze-job`, `rozectl` smoke, generated compile smoke, production evidence smoke, and production smoke without external Compose dependencies.

For external dependency verification:

```bash
scripts/roze-project-external-smoke.sh
```

Production-grade adapters should cover real integration behavior, reconnects, retry, timeout, cancellation, metrics labels, trace/context propagation, and localized error responses.

## Production Evidence And Soak

Release gates and smoke scripts are not long-run production evidence. Runtime-critical modules need reproducible reports before stable claims.

Use the built-in report scaffold instead of inventing ad hoc report formats:

```bash
bash scripts/production-evidence.sh \
  --area lifecycle \
  --duration 24h \
  --workload "start, drain, shutdown, failed task, timeout hooks" \
  --failure-injection "stuck task, signal shutdown, hook timeout" \
  --command "ROZE_LIFECYCLE_SOAK_SECONDS=86400 bash scripts/production-soak-lifecycle.sh"
```

Short soak entrypoints validate the harness. Increase duration and workload before using them as evidence:

```bash
bash scripts/production-soak-gateway.sh
bash scripts/production-soak-mq.sh 300
bash scripts/production-soak-config-center.sh 300
bash scripts/production-soak-lifecycle.sh 300
```

For generated service matrices, use:

```bash
bash scripts/generated-reference-systems.sh
bash scripts/reference-systems-preflight.sh
bash scripts/reference-systems-integration.sh
bash scripts/production-soak-generated-systems.sh
```

These exercise the authoritative `example/production-systems/` inputs for REST/SQL/search, managed REST-to-RPC dependencies, stream workers, repeated regeneration, dependency disconnect/recovery, generated operations assets, and Docker-backed registry/storage/broker/search/database dependencies. Set `ROZE_REFERENCE_EVIDENCE_DIR` when retaining machine-readable integration bundles. Direct soak runs should set `ROZE_DIRECT_SOAK_EXPECTED_REVISION` to the release commit so the runner fails closed when `HEAD` differs. Treat compile, preflight, direct dependency probes, or short integration success as generator/runtime coverage, not as long-run production proof.

Competitive benchmark assets under `benchmarks/competitive/` compare generated Roze and go-zero services. They are machine-readable benchmark contracts, not evidence by themselves. Validate structure with `node scripts/competitive-baseline-verify.js` and `node scripts/competitive-input-verify.js`; source builds and echo smoke prove generation/process wiring only. A passing competitive claim requires the fixed runner, digest-bound dependencies, adjacent counterbalanced pair samples, sample/report verifiers, and `scripts/competitive-report-verify.js`; producer-provided pass fields or scores are not trusted.

Evidence reports should record the Roze Git revision, Rust toolchain, OS, command, dependency topology, workload, duration, success criteria, error budget, latency/throughput/resource trends, restart count, leak checks, failure injection timeline, and final verdict.

Keep report verdicts conservative: use `inconclusive` until measurements and artifacts are filled in. Do not fabricate 24h/72h results or call beta/scaffold modules stable based only on short-run smoke checks.

Lifecycle evidence can include a validated summary line:

```bash
bash scripts/production-evidence.sh \
  --area lifecycle \
  --duration 24h \
  --workload "start, drain, shutdown, failed task, timeout hooks" \
  --failure-injection "stuck task, signal shutdown, hook timeout" \
  --command "bash scripts/production-soak-lifecycle.sh" \
  --lifecycle-summary "roze_lifecycle_soak cycles=2 worker_exits=8 stop_hooks=8 running_snapshots=2 stopped_snapshots=2 max_service_count=4"
```

`scripts/production-evidence-smoke.sh` verifies report scaffold generation and rejects lifecycle summaries with missing fields, non-numeric fields, non-lifecycle usage, or inconsistent counts.

Passing reports must come from fixed-runner artifacts, not from manual report edits. `scripts/production-soak-preflight.sh` validates the runner before long workloads. `scripts/production-evidence-promote.sh` promotes a downloaded artifact only after checking terminal run metadata, elapsed duration, resource samples, boundary summaries, portable SHA-256 manifests, artifact digest, and GitHub provenance. `scripts/production-evidence-report-verify.sh` is the independent predicate used by the maturity evidence gate, including area-specific boundary schemas, counter invariants, percentile ordering, fault counts, sampler coverage, and memory-decline bounds.

`scripts/production-evidence-gate.sh` prevents runtime-critical maturity entries from moving to `stable` without complete passing 24h/72h evidence. Supply-chain gates should run RustSec advisory, dependency license, and registry/source policy checks against `Cargo.lock`, `audit.toml`, and `deny.toml`; exceptions must be narrow, owned, dated, and removable.

`scripts/production-release-audit.sh` is the S6 release predicate. Candidate mode can emit `api_stable_long_run_pending`. The GitHub Release gate requires strict `--require-long-run` verification of authenticated 24h/72h artifacts for all five areas and the exact candidate commit. Soak jobs upload raw evidence. A separate GitHub-hosted job verifies checksums, attests the manifest with fresh credentials, and publishes the promoted report. Run a strict local audit with authenticated `gh` and `--github-repo <owner/repo>`. The tag workflow verifies the tag signature, repeats the strict gate, checks native fresh installs and upgrades, and verifies the published asset hashes. A failing RustSec audit blocks release. [Roze release procedure](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/release.md#github-release)

## Documentation Sync

Update docs when changing:

- public `rozectl` commands or flags
- generated layouts
- runtime contracts
- config fields
- SDK/OpenAPI/deployment behavior
- production checklists or smoke behavior

Capability matrices and docs should describe implemented and tested behavior, not plans.
