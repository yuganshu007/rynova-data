# Rynova Data Platform

Rynova Data Platform is a self-contained audit and demo project for the
Rynova Softwares data-platform work. It packages the backend, ETL,
streaming, validation, observability, benchmark, and test code needed to
run the project locally without external services.

The project is designed to be deterministic. Synthetic fixtures are
generated locally, the Kafka layer is represented by an in-memory broker,
and the SQL benchmarks use local SQLite data. This keeps the repository
fast to run while still exercising the same platform concerns as the
production implementation.

## Project Scope

The API layer uses FastAPI with an asynchronous event bus and a Java bridge
that mirrors the service boundary used by the backend. The SQL package
contains query planning, date-shard partition pruning, and pagination
helpers used by the latency benchmarks.

The ETL package provides a small pipeline runtime with stage-level schema
validation, schema evolution support, data-quality checks, and retry
handling for transient failures. The validation package exposes reusable
checks for nulls, ranges, sets, regular expressions, uniqueness, and batch
validation.

The streaming package provides an in-memory Kafka-compatible broker,
producer, consumer, committed offsets, partition routing, and an idempotent
sink that deduplicates records by topic, partition, key, and value hash.
The observability package publishes Prometheus metrics and builds the
health report consumed by the Grafana dashboard in
`dashboards/grafana_health.json`.

## Requirements

This project requires Python 3.10 or newer. Development commands are
managed through the included `Makefile`, and Python dependencies are
declared in `requirements.txt`, `requirements-dev.txt`, and
`pyproject.toml`.

## Setup

Run the setup from the repository directory:

```bash
cd rynova-data-platform
make install-dev
make data
```

The `make install-dev` command installs runtime, test, lint, and typecheck
dependencies. The `make data` command generates deterministic synthetic
fixtures under `data/`.

## Running Tests and Benchmarks

Use the standard test and benchmark commands during local development:

```bash
make test
make bench
```

For a faster benchmark smoke run, use:

```bash
make bench-quick
```

The complete local CI sequence is:

```bash
make ci
```

CI uses the same flow through `ci/rynova.yml` when this project is copied
into the target repository workflow path.

## Repository Layout

```text
rynova-data-platform/
  Makefile
  pyproject.toml
  requirements.txt
  requirements-dev.txt
  benchmarks/
  ci/
  dashboards/
  data/
  deliverables/
  docs/
  scripts/
  src/rynova_platform/
  tests/
```

The source tree is organized by platform responsibility. API code lives in
`src/rynova_platform/api`, ETL code lives in `src/rynova_platform/etl`,
Java bridge code lives in `src/rynova_platform/java_bridge`, observability
code lives in `src/rynova_platform/observability`, SQL code lives in
`src/rynova_platform/sql`, streaming code lives in
`src/rynova_platform/streaming`, and reusable validation code lives in
`src/rynova_platform/validation`.

## Useful Commands

```bash
make install
make install-dev
make data
make test
make lint
make typecheck
make bench
make bench-quick
make ci
make clean
```

## License

Apache-2.0.
