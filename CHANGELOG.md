# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.0] - 2026-12-26

### Added

- v3 distributed-theater orchestration with always-on Saga + Compensation workflow
- Deterministic chaos engine with seed-based fault injection and bounded jitter
- SQLite durability layer (`node:sqlite`) with migrations and replayable event log
- Idempotency repository and deduplicated delivery semantics
- Projection replay service with deterministic checksum snapshots
- New ops tools: `hello.enterprise.v2.incident.simulate` and `hello.enterprise.v2.replay.projections`
- New ops resources: `hello://v2/topology`, `hello://v2/runbooks`, and `hello://v2/incidents`
- Expanded orchestrator request schema with required `delivery`, `traceContext`, `routing`, `saga`, `chaos`, and `governance` envelopes
- Expanded orchestrator response fields: `sagaExecution`, `routingDecision`, `chaosReport`, `durability`, `runbook`, and `incident`
- Additional test coverage for saga paths, chaos determinism, replay/projection, idempotency, and ops surfaces

### Changed

- Kept existing v2 MCP identifiers while expanding contracts and runtime behavior for v3 architecture
- Updated README examples for distributed-theater payloads and operations tooling
- Added local SQLite path defaults and gitignore rules for durable runtime storage
- Updated runtime dependencies: `@modelcontextprotocol/sdk` 1.32.3 and `dotenv` 18.0.10.
- Updated development tooling, including TypeScript 6, Vitest 5, ESLint 10 and tsup 9, and the pinned GitHub Actions.

### Security

- Refreshed the lockfile to resolve a critical and two high advisories in `cross-spawn` (GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f) and a low advisory in `hono` (GHSA-fchq-xxfc-3c5m). `pnpm audit` reports no known vulnerabilities.
