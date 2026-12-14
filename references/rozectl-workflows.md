# rozectl Workflows

Use this reference when a task involves generating, regenerating, diffing, documenting, testing, or deploying Roze services.

## Command Selection

Inspect or maintain the installed CLI before generation work:

```bash
rozectl env
rozectl upgrade --dry-run
rozectl completion powershell
```

For a published Linux or Windows x86-64 release, choose an available tag and follow the [release installer instructions](https://github.com/roze-team/roze/blob/19341825c4efe26808c2ad6c067190a4ad4efbf3/docs/usage/README.md#install-rozectl). The installers verify the archive against `SHA256SUMS`, check the installed version, and keep the previous executable for rollback. Set `ROZECTL_INSTALL_DIR` to upgrade a custom install and check which executable `PATH` resolves after installation.

For a source build from the matching checkout, use `cargo install --locked --path apps/rozectl`. On Linux the checkout also provides `scripts/install-rozectl.sh`. On Windows select the checkout's `rust-toolchain.toml` toolchain and use a persistent Cargo build directory. `rozectl upgrade` and the Linux source installer use system Git, clear compiler wrappers for the Cargo process, and accept `ROZECTL_BUILD_DIR`. Use `rozectl upgrade --dry-run --rev <commit>` to inspect a pinned source upgrade. For production, pin the framework revision or signed tag separately from the installed CLI and check the runtime evidence.

Generate REST from `.api` route declarations:

```bash
cargo run -p rozectl -- api generate example/user.api --out apps/roze-example --roze-source path
```

Generate RPC from `.api` RPC method declarations:

```bash
cargo run -p rozectl -- rpc generate example/user.api --out apps/user-rpc --roze-source path
```

Generate RPC from proto3:

```bash
cargo run -p rozectl -- rpc protoc example/user.proto --out apps/user-rpc --roze-source path
```

Use `--client-only` for an independent Rust library of Protobuf types and tonic clients. Repeat `-I` for import paths. This mode compiles in-process and supports multiple services and streaming methods. It exports packages under `proto`, refreshes `src/rozectl_proto/`, and preserves the existing `Cargo.toml` and `src/lib.rs` during updates.

```bash
rozectl rpc protoc orders.proto --client-only -I shared/protos --out clients/orders
rozectl rpc protoc orders.proto --client-only -I shared/protos --out clients/orders --update
```

Generate a stream worker scaffold from event-capable RPC/API contracts:

```bash
cargo run -p rozectl -- stream gen example/events.api --out apps/events-worker --roze-source path
cargo run -p rozectl -- stream gen example/events.api --out apps/events-worker --broker rdkafka --roze-source path
cargo run -p rozectl -- stream gen example/events.api --out apps/events-worker --broker rdkafka-cmake --roze-source path
```

`rdkafka-cmake` enables the bundled CMake build for native Windows hosts but still writes runtime `kafka.provider: rdkafka`; it is a Cargo build feature, not a separate runtime provider. The build host needs CMake and a compatible C/C++ toolchain.

Generate an AI module inside an existing generated REST/RPC project:

```bash
cargo run -p rozectl -- ai generate assistant --out services/support --roze-source path
rozectl ai generate assistant --out services/support --with-workflow --with-rag --with-team
```

Regenerate framework-owned files while preserving application-owned files:

```bash
cargo run -p rozectl -- api generate example/user.api --out apps/roze-example --update --roze-source path
```

Use `--update` for normal regeneration. It preserves:

- REST `src/logic/<group>/<method>.rs`
- REST/RPC `src/logic/prelude.rs`
- REST `src/logic/<group>/prelude.rs`
- REST `src/config/mod.rs`, except exact recognized legacy loader migration
- REST `src/handler/<group>/<method>.rs`
- REST/RPC `src/application.rs`
- REST/RPC `src/application_config.rs`
- REST custom middleware files under `src/middleware/<name>.rs`
- RPC `src/config/mod.rs`, except exact recognized legacy loader migration
- RPC `src/logic/<method>.rs`
- `config.yaml`
- model extension files `src/model/*_ext.rs`

Generated glue such as route registration, handler indexes, generated logic indexes, DTOs, OpenAPI, RPC server/client adapters, protobuf include modules, `build.rs`, `proto/service.proto`, and REST/RPC `src/svc/mod.rs` is refreshed. Do not put custom fields, initialization, methods, or business workflows in `src/svc/mod.rs`; move them to preserved `src/application.rs` hooks before upgrading. Put shared custom logic module declarations, imports, attributes, and re-exports in preserved `src/logic/prelude.rs`; put REST group-local declarations in `src/logic/<group>/prelude.rs`. RPC `--update` removes stale generated logic declarations from `src/logic/mod.rs`, so do not rely on that generated index for custom module declarations. On the first update of legacy projects, `rozectl` can transactionally append a missing default `register_services` hook and migrate resolvable custom `mod` plus related `use` declarations from old generated logic indexes into the matching prelude; the migration runs in the staging project and repeated updates preserve the migrated files. If a service uses generated models, run model generation after REST/RPC regeneration so model-specific context wiring is re-applied to the refreshed service context.

Keep application-specific configuration fields in preserved `src/application_config.rs`. Current generated `src/config/mod.rs` owns that module through `#[path = "../application_config.rs"]`, exposes `ServiceConfigWithApplication<application_config::ApplicationConfig>`, and calls `load_service_with_application`. Newly generated application config derives always-on Veil `Debug` redaction for every field and keeps a hidden zero-sized marker while empty; generated manifests include direct Veil support with runtime toggling disabled. This lets extra binary targets reuse the config module without declaring a duplicate root module.

During `--update`, `rozectl` migrates only exact historical generated config loaders using `roze_config::load`, `load_service`, or the first root-level typed loader. An unrecognized custom `src/config/mod.rs` is preserved and emits an actionable manual-migration warning; do not silence that warning by overwriting custom config code.

REST/RPC `--update` also adds standard dependencies newly required by current templates, such as direct Veil support. Existing application versions, features, local paths, application-only dependencies, and unrelated Cargo sections remain authoritative. Current REST projects use directory modules at `src/config/mod.rs`, `src/types/mod.rs`, `src/openapi/mod.rs`, and `src/middleware/mod.rs`; after migration, remove the former flat files instead of retaining duplicate modules or compatibility forwarders.

Use `--force` only for a deliberate full rebuild.

For server-rendered HTML, place `@maud` before a REST route whose response is omitted or `EmptyResp`. REST generation adds the appropriate Maud dependency, creates application-owned `src/logic/**` markup returning `maud::Markup`, and preserves that file under `--update`; route, handler, OpenAPI, Web SDK, mock, and contract-test glue remain generator-owned. Maud routes keep the normal REST middleware/governance chain but cannot also use `@websocket` or idempotency middleware. Standalone projects receive `maud = "0.27"`; parent workspaces use `maud.workspace = true` only when declared there.

REST `.api` fields may use `json` or `any` for intentionally free-form payloads. They generate `serde_json::Value`, unconstrained OpenAPI schemas, representative object mocks, and `unknown` in TypeScript/JavaScript clients. Keep business validation in logic or use a named DTO when clients need a stable shape. This type is REST-only: declare RPC arbitrary JSON explicitly as `google.protobuf.Value` or `google.protobuf.Struct`; automatic `.api`-to-protobuf generation rejects `json` and `any`.

API, RPC, stream, model, and search generation stages and validates changes before committing them. For an existing project, the commit applies changed paths in place and retains the project root, Git metadata, build cache, and unrelated files. One generator can update the project at a time. A concurrent edit to a path being changed aborts the commit and rolls back changes already applied. If rollback fails, inspect the retained recovery files at the path reported by `rozectl` before retrying.

Model generation consumes the versioned `roze-ent` project requirements for dependencies, features, and runtime capabilities. Mongo output records its backend in package metadata so REST/RPC updates can restore model context, connection, and health wiring. Declare `workspace = true` only for entries present in `[workspace.dependencies]`. When a service inherits Roze crates, the workspace's canonical source, including a floating source, also controls newly required crates. Away from that inheritance, new Git dependencies use the exact revision embedded in the CLI. Updates reuse a single existing Roze `rev`, `tag`, or `branch` for floating dependencies, preserve Cargo features, and reject conflicting pins. Review explicit and inherited sources together.

Stream generation formats framework-owned Rust before commit. Stream `--update` refreshes managed dependencies and preserves application-added dependencies, including crates used only by `src/stream/consumer.rs`. A stream target excluded from its parent workspace gets explicit dependencies and its own empty `[workspace]` boundary. `--force` recreates the stream scaffold.

AI generation is also transactional and independent from API/RPC/model/search/stream generation. `src/ai/mod.rs` and `src/ai/generated.rs` are framework-owned; `src/ai/agent.rs`, `src/ai/tools.rs`, `src/ai/prompts/**`, optional `workflow.rs`, `rag.rs`, and `team.rs` are application-owned and preserved by `--update`. `--force` replaces the complete AI scaffold intentionally.

## Service Dependencies

Generated API and RPC services should manage cross-service RPC dependencies through `roze-service.yaml` instead of hand-editing generated client fields or accessors. Add or import a dependency with:

```bash
rozectl service dependency add order --project services/payment --crate shop-order-rpc --path ../shop-order-rpc --endpoint 127.0.0.1:4002
rozectl service dependency list --project services/payment
rozectl service dependency remove order --project services/payment
rozectl service sync --project services/payment --check
```

`dependency add` validates the upstream RPC crate/contract, writes the manifest, and synchronizes the `*-rpc` Cargo path dependency, non-secret defaults in `config/roze-dependencies.yaml`, managed client startup/readiness/accessor sections in `src/svc/mod.rs`, and the generated project kind (`api` or `rpc`). The first dependency add must canonicalize adopted local path dependencies immediately, including defaults and ordering, so an immediate `service sync --check` passes. `service sync --check` writes nothing and fails on drift; run it in release pipelines for every service with `roze-service.yaml`.

`config/roze-dependencies.yaml` is loaded before `config.yaml`; deployment config and `ROZE__...` environment variables override generated dependency defaults. Do not put secrets, tokens, passwords, or certificates in `roze-service.yaml`.

Create starter projects through the same generator path:

```bash
rozectl quickstart user-api --kind api --out services/user-api
rozectl quickstart user-rpc --kind rpc --out services/user-rpc
rozectl api new user-api --out services/user-api
rozectl rpc new user-rpc --out services/user-rpc
```

For teams migrating from goctl, prefer Roze's compatibility surface instead of custom conversion scripts:

```bash
rozectl migrate api --from go-zero --api user.api --out roze.api
rozectl migrate api user.api --check
rozectl migrate api user.api --write
rozectl api go --api example/user.api --dir apps/roze-example
```

`quickstart`, `api new`, `rpc new`, and goctl-compatible generation can read starter templates from `--home`, `--remote`, and `--branch`.

## Dry Runs And Compatibility

Validate and format contracts before generating or reviewing diffs:

```bash
rozectl api validate example/user.api
rozectl api format example/user.api --check
rozectl api format example/user.api --write
```

`api validate` catches duplicate types/fields/routes/RPC methods, invalid generated Rust identifiers, unknown request/response types, path parameter mismatches, middleware name collisions, and other generation-blocking contract errors.

Preview changes without writing to the target:

```bash
rozectl diff api example/user.api --out apps/roze-example --roze-source path
rozectl diff rpc example/user.api --out services/user-rpc --roze-source path
rozectl diff model example/user.sql --out services/user-api --format sql
```

Check API contract compatibility:

```bash
rozectl contract check --old example/user.v1.api --new example/user.v2.api
rozectl contract diff --old example/user.v1.api --new example/user.v2.api --out contract-diff.md
```

Treat removed routes, removed RPC methods, changed request/response types, removed fields, field source/type changes, and newly required fields as breaking unless the command documents otherwise. Use `contract diff` when reviewers need one semantic report across REST, RPC, OpenAPI, and TypeScript SDK surface changes; it writes the report before failing so CI can retain the artifact.

Run the release-facing semantic gate across API/OpenAPI, search, and SQL schema contracts:

```bash
rozectl gate check --manifest roze-gate.yaml --report target/roze-gate.json --markdown target/roze-gate.md
```

Gate manifests use version `1`, declare `domain: api|search|sql`, and can require checked-in acknowledgement records bound to exact SHA-256 digests for blocking changes. Exit code `0` passes, `1` means an unacknowledged blocking change, and `2` means invalid manifest, acknowledgement, or input.

Inspect and maintain local or remote starter templates through built-in commands:

```bash
rozectl template list
rozectl template show api
rozectl template init --home templates
rozectl template diff api --home templates
rozectl template update api --home templates
rozectl template revert api --home templates
```

## Mock, Tests, OpenAPI, And SDKs

Generate a mock REST server:

```bash
rozectl mock gen --api example/user.api --out mock-server
```

Generate HTTP contract tests:

```bash
rozectl test gen --api example/user.api --out contract-tests
```

Generated contract tests cover API routes and framework-owned endpoints such as `/healthz`, `/readyz`, `/startupz`, `/metrics`, `/openapi.json`, `POST /reports/exports`, `GET/DELETE /reports/exports/:id`, and `POST /charts/query`. Use `ROZE_E2E_SERVICES=name=http://host:port,...` to run the generated readiness flow against several services from one test command.

For native WebSocket routes, add `@websocket` to a GET route in `.api`. `rozectl api generate --update` refreshes route/handler upgrade glue while preserving application-owned frame logic in `src/logic/**`; WebSocket routes are excluded from OpenAPI and normal HTTP SDK output and cannot use idempotency middleware. Generated route metadata adds the fully prefixed method-qualified upgrade path to common auth public routes so browser clients can upgrade without an HTTP `Authorization` header; the application WebSocket protocol must authenticate business frames itself.

Generate OpenAPI:

```bash
rozectl openapi generate example/user.api --out openapi.json
```

Generate clients:

```bash
rozectl api client ts example/user.api --out sdk/user.ts
rozectl api client js example/user.api --out sdk/user.js
```

For mobile SDKs, `rozectl api client mobile` delegates Kotlin, Java, and Dart to goctl. Use a go-zero-compatible `.api` and optionally select the executable with `--goctl`. Kotlin reads `Title` and `Desc` from `info`; Dart also needs its SDK on `PATH`. The output is committed after goctl succeeds. The native Swift generator uses Roze's parser and produces a Swift Package for iOS 15+ and macOS 12+ with typed DTOs, an async `APIClient`, and started WebSocket tasks. Supply authentication through client or request headers.

```bash
rozectl api client mobile kotlin orders.api --out clients/kotlin --package com.example.orders
rozectl api client mobile java orders.api --out clients/java
rozectl api client mobile dart orders.api --out clients/dart --hostname api.example.com
rozectl api client mobile swift orders.api --out clients/swift --package OrdersSDK
swift build --package-path clients/swift
```

Generated TypeScript interfaces preserve the complete API type graph independent of declaration order: custom object fields, nested custom objects, arrays such as `[]Type`/`Vec<Type>`, `Option<T>` nullability, JSON field renames, and `validate:"optional"` / `validate:"omitempty"` optional properties should remain typed instead of collapsing to `unknown`. JavaScript clients should carry the same request-building behavior with JSDoc typedefs.

Generated TypeScript and JavaScript clients unwrap successful standard Roze `{ code, msg, data }` envelopes to typed `data`. Non-zero envelope codes raise `RozeApiError` using server `msg`, `trace_id`, and `data`; non-envelope endpoints keep their raw response shape.

For REST routes using `@middleware idempotency`, generated TypeScript clients require `IdempotentRequestOptions` with a reusable `idempotencyKey`; generated JavaScript clients document the same required option through JSDoc. The client forwards that value as `Idempotency-Key`, so callers must reuse it only for retries of the same logical mutation and generate a new value for a different mutation.

Generate Markdown API docs:

```bash
rozectl api doc --api example/user.api --dir . --out docs/api
rozectl doc service --api example/user.api --out SERVICE.md
```

Run a custom API plugin after parsing the `.api` once:

```bash
rozectl api plugin --plugin ./tools/api-plugin.sh --api example/user.api --dir generated
```

Plugins receive normalized API JSON through stdin and `ROZECTL_API_SPEC_JSON`; `ROZECTL_API_FILE` and `ROZECTL_OUT_DIR` identify the input and output directories. Plugin outputs are plugin-owned files under the requested directory.

For Rust-side generator extensions, `rozectl` is also a library. Use the versioned extension APIs (`GENERATOR_EXTENSION_API_VERSION` and `MODEL_GENERATOR_EXTENSION_API_VERSION`, currently `1`) instead of depending on private formatting helpers. Command extensions register on `GeneratorRegistry` and run before/after built-in generation; model extensions transform a `ModelGenerationGraph` and may emit generated or application-owned model extension files. Extension outputs must stay in their own unmarked files or documented application-owned extension points; absolute paths, parent traversal, and replacing core model artifacts are rejected.

## Local Environment Commands

Check local tools, config files, ports, and dependency TCP endpoints:

```bash
rozectl doctor --config apps/roze-example/config.yaml --port 3000
rozectl doctor --tcp 127.0.0.1:6379 --tcp 127.0.0.1:9092
rozectl doctor --tool helm --tool etcdctl
```

Start or inspect the local dependency stack:

```bash
rozectl dev up --detach
rozectl dev status
rozectl dev down
```

`rozectl dev` defaults to `docker-compose.integration.yml` unless a compose file is supplied.

Generated REST/RPC binaries resolve config from `ROZE_CONFIG_PATH`, then `config.yaml` beside the crate manifest, then working-directory `config.yaml`. Deployment units should set `ROZE_CONFIG_PATH` to the deployment-owned YAML path instead of copying config into the build checkout.

Validate deployment-owned service configuration before rollout:

```bash
rozectl config validate --file deploy/config/rest.production.yaml
```

This parses the YAML, resolves secret references, and runs typed service/application validation. `rozectl doctor` now applies the same semantic validation when checking a config file. Source-tree `apps/*/config.yaml` files are development defaults; production images should set `ROZE_CONFIG_PATH=/etc/roze/config.yaml` and mount the reviewed non-secret YAML read-only rather than baking it into the image.

## Deployment Artifacts

Generate Docker and Kubernetes assets:

```bash
rozectl docker --binary user-api --port 8080
rozectl kube deploy --name user-api --image registry.example.com/user-api:latest --port 8080
rozectl kube job --name order-cleanup --schedule '0 * * * *' \
  --image registry.example.com/order-cleanup@sha256:<64-hex-digest> \
  --out deploy/order-cleanup.yaml
```

`kube job` emits a `batch/v1` CronJob with a non-root user/group, a read-only root filesystem, and writable `/tmp`. Deployment and Helm scaffolds configure `net.ipv4.ip_unprivileged_port_start` for container ports 1 through 1023.

Keep generated deployment files aligned with public docs and smoke scripts whenever command flags or defaults change. Generated Kubernetes/Helm assets expose immutable image digests, Secret/ConfigMap references, Prometheus scrape settings, TLS secret mounts, private registry `image.pullSecrets`, Pod security context defaults, and offline validation. Use `rozectl helm validate` where available to catch malformed values before Helm rendering.

## Generator Smoke Checks

For ordinary parser/generator changes:

```bash
cargo test -p rozectl -- --skip postgres --skip mysql --skip mongo
```

Generated REST, RPC, stream, Toasty, and SeaORM templates also have ignored compile-smoke tests that create temporary crates and run `cargo check`, plus `cargo clippy --all-targets -- -D warnings` where applicable:

```bash
cargo test -p rozectl -- --ignored --skip postgres --skip mysql --skip mongo
```

Run database-specific tests only when local credentials or compose dependencies are available.

For release-sensitive generator work, run the explicit compile-smoke slices when relevant:

```bash
cargo test -p rozectl generated_rest_project_compiles_with_model_and_search -- --ignored
cargo test -p rozectl generated_rpc_project_compiles -- --ignored
cargo test -p rozectl generated_stream_project_compiles -- --ignored
```

Generated production reference systems live under `example/production-systems/` in Roze. Use them when generator changes touch REST/SQL/search, managed REST-to-RPC dependencies, stream workers, repeated updates, dependency synchronization, or generated ops assets:

```bash
bash scripts/generated-reference-systems.sh
bash scripts/reference-systems-integration.sh
bash scripts/production-soak-generated-systems.sh
```

The generated reference-system matrix is compile/regeneration evidence. The integration and soak paths need Linux plus Docker-backed dependencies and are still not a substitute for a completed long-run promoted evidence report.

Before a release, run `bash scripts/release-gate.sh` on Linux or WSL. On Windows, `powershell -ExecutionPolicy Bypass -File scripts/release-preflight.ps1` is useful but non-authoritative because it omits Unix-only rdkafka-enabled targets. Runtime-critical maturity changes also require `bash scripts/production-evidence-gate.sh` and `bash scripts/production-release-audit.sh --json-out target/production-release-audit.json`; model parity work should include `bash scripts/model-parity-gate.sh` when the active checkout provides it.
