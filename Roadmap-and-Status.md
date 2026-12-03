# Roadmap and Status

*Last updated 2026-12-03. The source of truth is the roadmap issue,
[#139](https://github.com/upwell-rs/rupa/issues/139).*

## Where we are

RUPA is in the **final stretch toward 0.1**, the first release whose API we
intend to keep stable.

- Work collects on the `release/stable-api` branch, which ships
  pre-releases: `0.1.0-pre.N` while waves land, then `rc.N` once a build
  could ship as is.
- **Current pre-release:** `0.1.0-pre.3`. `pre.4` is being prepared.
- 0.1.0 itself is released by squash-merging `release/stable-api` into
  `master` and publishing from there.

**The rule for 0.1:** anything that breaks the public API lands *before* 0.1,
while breaking changes are still free. Correctness fixes come next, then the
ORM features the first real consumer (a standalone PostgreSQL CLI) needs,
then docs. Additive work can follow the release.

## Done

| area | what |
|---|---|
| Entities | `Entity` and write-capability derives, separate write shapes, composite keys (up to 4), borrowed keys, `table!` snapshots, foreign keys and declared relations, bounded and fixed-length types, exact decimals, JSON columns |
| Queries | typed builders, expressions and DSL functions, JSON paths, joins (up to 10 sources) and `Joined` structs, atomic upserts, raw SQL, cross-table column refusal |
| Repositories | `#[repository]`: one dyn-compatible mode, `RepoFuture`, unboxed inherent methods, `open_tx` / `tx`, mocks via `#[repository] impl` |
| Execution | one `Connection` abstraction; sync and async mode modules; one `query.execute` entry point, including streamed queries |
| Streaming | lazy streams and batches on every driver; PostgreSQL `DECLARE`/`FETCH` cursors; `Busy` instead of deadlocks |
| Transactions | savepoints, isolation, access modes (`BEGIN IMMEDIATE` on SQLite), cancellation poisoning, advisory locks, native PostgreSQL RLS |
| Errors | `rupa::DatabaseError` with a portable `ErrorKind` tree; typed row and stream errors |
| Drivers | tokio-postgres, postgres, rusqlite, mysql, sqlx (PostgreSQL, MySQL, SQLite), memory; pools; TLS; configuration-driven selection |
| Performance | render cache by shape, prepared-statement caches, allocation counts pinned in CI |
| Migrations | SQL / planned / scripted Rust migrations, checksums, per-engine session protocols, revert, adopt, recover, snapshots, timeouts, operator CLI |
| Release | release-plz pipeline, pre-releases on crates.io |

## In progress for 0.1

| issue | what | notes |
|---|---|---|
| [#94](https://github.com/upwell-rs/rupa/issues/94) | compile-time source typing, `Expr<T, S>` | the run-time guard is already in |
| [#30](https://github.com/upwell-rs/rupa/issues/30) | table permissions vs write shapes | `#[entity(get, insert, update_columns, delete)]`; `Gettable` / `Deletable` derives removed |
| [#67](https://github.com/upwell-rs/rupa/issues/67) | streaming repository methods | the core and every driver are done |
| [#36](https://github.com/upwell-rs/rupa/issues/36) | compile repository statements once, then only bind | borrowed binding |
| [#166](https://github.com/upwell-rs/rupa/issues/166) | `Executor::run` | behind the one `query.execute` entry point |
| [#201](https://github.com/upwell-rs/rupa/issues/201) | analysis: the distance to hand-written driver code | which gaps need breaking changes; those land before 0.1, the rest after |
| [#25](https://github.com/upwell-rs/rupa/issues/25) | dynamic optional filters and pagination | `Paged<T>` totals from `COUNT(*) OVER ()` |
| [#22](https://github.com/upwell-rs/rupa/issues/22) | aggregates, `GROUP BY`, `HAVING` | fixed result types, explicit casts |
| [#23](https://github.com/upwell-rs/rupa/issues/23) | subqueries (`IN`, `EXISTS`, scalar) | |
| [#24](https://github.com/upwell-rs/rupa/issues/24) | one-to-many relation loading | after the query DSL work |
| [#28](https://github.com/upwell-rs/rupa/issues/28) | docs: write-method example, in-memory testing, comparison | this wiki is part of it |

## After 0.1

Additive work that doesn't change existing APIs:

- MySQL 9.7 LTS in CI, then a MySQL 8.4 minimum (#165)
- migrations through the erased `Database` (#135)
- `BigDecimal<P, S>` beyond 28 digits (#100), typed decimal DDL defaults (#107)
- typed value transfer for custom column kinds (#91)
- `LIKE` on `VarChar<N>` and other text kinds (#103)
- JSON bound as raw text without an intermediate `serde_json::Value` (#105)
- `unique_keys` on `table!` markers, so MySQL upserts work on them (#108)
- MySQL index key-length and row-size preflight (#102)
- broader performance measurement, including comparisons (#127)
- an allocation-free `RepoFuture` (#174)
- memory-driver foreign keys matching the SQL engines (#86)
- write shapes with lifetime parameters (#87)
- named filter functions and better diagnostics in the query DSL (#27)
