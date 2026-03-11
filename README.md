# Rust Learning Plan

## Goal

Build a small analytics backend (PostHog-like ingestion), while learning Rust deeply enough to discuss design tradeoffs in interviews.

Time budget: **2 to 3 hours/day**.

Primary outcome: **learning quality**, not leaderboard output.

---

## Product You Will Build

"PostHog-lite" service with:

1. `POST /capture` -> accepts events, responds fast (`202`).
2. Background worker -> validates/enriches/dedupes/batches writes.
3. `GET /events-summary?from&to` -> counts/events stats by window.
4. Basic reliability behavior -> retries, backpressure, metrics, logs.

Tech baseline:

- `tokio` (async runtime)
- `axum` (HTTP API)
- `serde` (JSON + types)
- `sqlx` + Postgres (storage)
- `tracing` (observability)

---

## Study System (keep this every week)

Use this weekly cadence:

- **Day 1 (learn):** read docs + tiny exercises.
- **Day 2 (build):** implement minimal feature.
- **Day 3 (stabilize):** tests + edge cases.
- **Day 4 (stress):** load test + inspect failures.
- **Day 5 (reflect):** short write-up (what clicked, what broke, why).

Rule: never optimize before correctness + observability.

---

## 10-Week Concrete Plan

## Week 1 - Rust Core Language

### Do

- Install toolchain (`rustup`, `cargo`, `clippy`, `rustfmt`).
- Solve Rust basics exercises daily.
- Build 2 tiny CLIs:
  - parse JSON event from stdin
  - aggregate count by event name

### Concepts

- ownership/borrowing
- `struct`, `enum`, `impl`
- `Result`, `Option`, `match`

### Where to learn

- Rust Book ch. 1-6: <https://doc.rust-lang.org/book/>
- Rustlings: <https://rustlings.cool/>
- Rust by Example: <https://doc.rust-lang.org/rust-by-example/>

### Checkpoint

- You can explain move vs borrow without guessing.

---

## Week 2 - Data Modeling and Error Design

### Do

- Define event domain types (`CaptureEvent`, `StoredEvent`, `SummaryRow`).
- Add custom error enums for parse/validation/storage layers.
- Add unit tests for validation rules.

### Concepts

- traits and generics (light use)
- error boundaries (`thiserror`)
- module organization

### Where to learn

- Rust Book ch. 7-10, 18
- thiserror docs: <https://docs.rs/thiserror/latest/thiserror/>

### Checkpoint

- Errors are explicit and map cleanly to API responses.

---

## Week 3 - Async Foundations with Tokio

### Do

- Build in-memory pipeline: ingest -> channel -> worker.
- Use bounded channel for backpressure.
- Add retry with exponential backoff and max attempts.
- Add graceful shutdown signal handling.

### Concepts

- async tasks
- channels and backpressure
- cancellation/shutdown
- timeout patterns

### Where to learn

- Tokio tutorial: <https://tokio.rs/tokio/tutorial>
- Tokio channels: <https://docs.rs/tokio/latest/tokio/sync/>

### Checkpoint

- You can reason about what happens when workers are slower than ingest.

---

## Week 4 - HTTP API with Axum

### Do

- Create service skeleton with `axum`.
- Implement `POST /capture` and return `202`.
- Implement request validation and typed error responses.
- Add `GET /health`.

### Concepts

- handlers, extractors, shared state (`State`)
- API schema discipline
- fast response path vs slow processing path

### Where to learn

- Axum docs: <https://docs.rs/axum/latest/axum/>
- Axum examples: <https://github.com/tokio-rs/axum/tree/main/examples>

### Checkpoint

- API stays responsive even when worker is busy.

---

## Week 5 - Postgres Integration (First Storage Milestone)

### Do

- Add Postgres via Docker Compose.
- Create migration for events table.
- Persist events with `sqlx`.
- Add idempotency key (`event_id`) unique constraint.

### Concepts

- SQL migrations
- upsert/idempotency (`ON CONFLICT`)
- connection pool basics

### Where to learn

- SQLx docs: <https://docs.rs/sqlx/latest/sqlx/>
- SQLx guide: <https://github.com/launchbadge/sqlx/tree/main/examples>
- Postgres docs index: <https://www.postgresql.org/docs/current/>
- `INSERT ... ON CONFLICT`: <https://www.postgresql.org/docs/current/sql-insert.html>

### Checkpoint

- Duplicate `event_id` does not duplicate storage.

---

## Week 6 - Summary Queries and Time Windows

### Do

- Implement `GET /events-summary?from&to`.
- Return counts by event name and total events.
- Add index strategy for time window queries.
- Add integration tests for time boundaries.

### Concepts

- time-window correctness
- query planning and indexes
- numeric/date precision concerns

### Where to learn

- Postgres indexing: <https://www.postgresql.org/docs/current/indexes.html>
- `EXPLAIN`: <https://www.postgresql.org/docs/current/using-explain.html>

### Checkpoint

- Summary endpoint matches known seeded dataset exactly.

---

## Week 7 - Reliability Behaviors

### Do

- Add retry policy (network/timeout only, not validation errors).
- Add dead-letter table/queue for exhausted retries.
- Add small in-memory or Postgres-backed backlog when sink unavailable.
- Add structured logs for each stage.

### Concepts

- transient vs permanent failure
- retry safety + idempotency
- dead-letter processing

### Where to learn

- AWS retry/backoff guidance (generic concepts): <https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/retry-backoff.html>
- Idempotency primer: <https://stripe.com/blog/idempotency>
- tracing docs: <https://docs.rs/tracing/latest/tracing/>

### Checkpoint

- You can crash Postgres, recover it, and explain what was lost vs preserved.

---

## Week 8 - Observability and Load Testing

### Do

- Add metrics: ingest rate, queue depth, retry count, lag.
- Add request latency histogram.
- Create k6 scenario for burst + sustained load.
- Document bottlenecks found and fixes tried.

### Concepts

- RED metrics (rate, errors, duration)
- queue lag as first-class signal
- baseline vs regression testing

### Where to learn

- k6 docs: <https://k6.io/docs/>
- OpenTelemetry concepts (optional): <https://opentelemetry.io/docs/concepts/>

### Checkpoint

- You have a repeatable load test and can read its results confidently.

---

## Week 9 - Performance Pass (After Correctness)

### Do

- Profile hot paths.
- Test batch size variants.
- Tune pool size and channel capacity.
- Compare one change at a time and record impact.

### Concepts

- throughput vs latency tradeoff
- contention and allocation hotspots
- controlled experiment design

### Where to learn

- `cargo bench` basics: <https://doc.rust-lang.org/cargo/commands/cargo-bench.html>
- Criterion (optional): <https://bheisler.github.io/criterion.rs/book/>

### Checkpoint

- You can justify each tuning decision with data, not intuition.

---

## Week 10 - Interview Packaging (PostHog Target)

### Do

- Write architecture doc (1-2 pages).
- Write tradeoff memo: why Postgres first, what breaks at scale.
- Prepare 3 incident stories from your own test failures.
- Prepare next-step plan (ClickHouse, Kafka, feature flags service).

### Concepts

- communicating engineering judgment
- scaling path articulation
- incident ownership narrative

### Where to learn

- PostHog engineering blog: <https://posthog.com/blog>
- DDIA chapter picks (for system tradeoffs):
  - ch. 1 reliability
  - ch. 3 storage/query
  - ch. 11 stream processing

### Checkpoint

- You can explain your system at three levels: 30s, 5min, 20min deep dive.

---

## Suggested Repository Structure

Use this when you start implementation:

```text
rust-posthog-lite/
  src/
    api/
    domain/
    ingest/
    storage/
    workers/
    telemetry/
  migrations/
  tests/
  docker-compose.yml
  README.md
```

---

## Daily Session Template (2-3h)

1. 20m review notes from previous day.
2. 70-90m focused build/study block.
3. 30m tests/debugging.
4. 10m learning log:
   - what I learned
   - what confused me
   - one question for tomorrow

---

## Learning Log Prompts

Use these prompts every Friday:

- What Rust concept moved from "I can copy" to "I can explain"?
- What bug taught me the most this week?
- Where did I trade correctness for speed by mistake?
- What would I do differently if starting over?

---

## After Week 10 (optional extension)

Then move from Postgres to more PostHog-like stack:

1. Add ClickHouse sink.
2. Add Kafka/Redpanda ingestion buffer.
3. Add near-realtime feature flag evaluation service.

Only do this after your current version is stable and observable.
