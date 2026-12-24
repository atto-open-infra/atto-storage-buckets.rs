# atto-storage-buckets.rs

Provider-independent bucket client adapters for language-native durable actors and self-hosted Atto infrastructure. This README describes planned contracts, not implemented capabilities.

## Scope

AWS S3, Cloudflare R2, Google Cloud Storage, Azure Blob and self-hosted S3-compatible endpoints. Share protocol implementations where appropriate; qualify conditional create/update/delete, opaque version tokens, consistency, checksums, multipart uploads and range reads per provider. Reject unsupported coordination contracts. Keep credentials scoped and never log them. This is a client library, not the native object-store server. Reconcile the legacy atto-storage-s3.rs adapter without duplicating implementations.

## Language-native durable computing and self-hosting

Implement public Atto standard-library contracts defined in atto-spec. Stable typed actor identities, per-actor SQLite and explicit durability profiles enable local-first execution and distributed sharding, fenced migration and recovery. No mandatory Kubernetes, OCI, cloud provider or external collector. Public components must not depend on private infrastructure. Integrate into a single binary where applicable.

## Implementation and telemetry gates

Rust first, progressively adopt Atto. Full AOT, zero-GC capable deterministic reclamation, no interpreter fallback; JIT only for optimization and instrumentation. Python is blacklisted in source, tests, scripts, benchmarks, build and CI; enforce automatically. Pin dependencies, least privilege, AI provenance and executable negative tests. Use atto-telemetry.rs for bounded OpenTelemetry, W3C context, tenant isolation, redaction and optional OTLP; exporter failure cannot compromise correctness. Qualify resource bounds, cancellation, single/multithread parity and declared failure tolerance before release.
