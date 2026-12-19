# RustSQL

An experimental, single-node relational database engine written in Rust. The goal is to run a useful subset of PostgreSQL SQL and measure how it performs against PostgreSQL under equivalent correctness and durability guarantees.

**Status: planning.** There is no engine release, measured speedup, or drop-in compatibility claim yet.

## Roadmap

| Milestone | What ships | Done when |
| --- | --- | --- |
| 0. PostgreSQL baseline | Pinned PostgreSQL version, deterministic synthetic dataset, shared query fixtures and benchmark runner | A clean Linux environment can reproduce the baseline and save raw results and machine/config metadata. |
| 1. Durable storage | On-disk rows, primary-key index, transactions, commit/rollback and crash recovery | Acknowledged commits survive an unclean stop in recovery tests; uncommitted writes are invisible, and multi-row changes are never half-applied. |
| 2. Basic SQL and client | CREATE TABLE, INSERT, SELECT, UPDATE, DELETE, WHERE and ORDER BY/LIMIT; parameterized queries; narrow PostgreSQL wire support | `psql` and one PostgreSQL driver run the shared basic fixtures and produce equivalent rows, errors and transaction outcomes. Unsupported syntax errors explicitly. Local-only serving until authentication and operational safeguards are verified. |
| 3. Concurrent reads/writes | Multiple clients; bounded resources; defined isolation and locking behavior | Basic parity and retry/conflict tests pass and throughput, CPU, RAM and tail latency are measured across client counts. Publish where the engines' concurrency behavior still differs. |
| 4. Complex queries and first report | Indexed range scans, INNER JOIN, GROUP BY and aggregates with NULL/type behavior documented | Correct results on seeded reference data; publish comparable simple and complex workloads, including PostgreSQL wins and unsupported cases. |

Start with integers, text, booleans and NULL. Leave replication, distributed writes, extensions, full ORM/tool compatibility and broad PostgreSQL feature parity out of the first milestone. Use only synthetic data in public artifacts.

## Benchmark matrix

| Workload | Measure |
| --- | --- |
| Idle, startup and load | Startup time, idle CPU and memory, bulk load rows/sec and resulting disk size |
| Read-heavy | Indexed point reads, indexed range reads, and a read-only scan |
| Durable writes | Individual inserts, batched inserts, updates and a committed multi-row transaction; crash/restart is a separate correctness check |
| Mixed traffic | Seeded mixed read/write requests across 1, 8, 32 and 128 clients; a hotspot case separately from uniform traffic |
| Complex SQL | A JOIN with filtering, a GROUP BY aggregation and an ordered top-N query as equivalent features land |

For every timed workload capture operations or transactions per second, p50/p95/p99 latency, error/retry rates, total server CPU (including worker processes), peak working-set RAM and disk I/O. On Linux record memory for each service as a whole, using cgroup peak or proportional process memory consistently; record load-generator resources separately. Report CPU in core-seconds and per 1,000 successful operations for efficiency comparisons. Measure warm-cache and restarted-server runs separately and label them accurately; restarting the server does not guarantee a cold OS cache.

### Fair-comparison rules

- Use identical hardware, resource limits, dataset seeds, access paths, connection counts and client transport. Pin OS, tool and database versions; use the same client harness. Run the same SQL scripts where supported and verify output equivalence before timing. For transaction workloads with different isolation guarantees, label them separately rather than presenting a like-for-like win.
- Match commit durability: PostgreSQL fsync and synchronous_commit stay enabled for durable comparisons, and RustSQL must offer the same tested guarantee. Use separate clearly labeled exploratory modes, never as the headline.
- Run release builds, warm up consistently, repeat each run at least five times, alternate engine order, and publish raw data and configuration with results. Use synthetic datasets at a fit-in-memory size and a larger-than-memory size when practical.
- Publish metrics and configuration, not a single cherry-picked score. A case is **not comparable** until correctness, durability and measurement conditions match.
- Use [PostgreSQL pgbench](https://www.postgresql.org/docs/current/pgbench.html) as a baseline tool and use the same load driver and workload definition against both engines once the required driver behavior works.

**First deliverable:** a reproducible PostgreSQL baseline plus a shared correctness and benchmark contract. RustSQL's first performance claim comes only after the same workloads pass on both engines.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) to report issues, share benchmark results, or submit a pull request. RustSQL is licensed under [Apache License 2.0](LICENSE).
