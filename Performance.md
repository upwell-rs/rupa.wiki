# Performance

## The short version

- **For a networked database, RUPA's overhead is noise.** A PostgreSQL round
  trip costs hundreds of microseconds. RUPA's own work per query (building,
  rendering from cache, binding, decoding) costs around one or two
  microseconds.
- **For SQLite, RUPA is close to the driver.** A cached lookup by id through
  a repository on in-memory SQLite takes about 1.3–2 µs end to end, and the
  repository layer adds about 60–70 ns over the raw executor.
- **The things that cost more are opt-in and measured:** type erasure
  (`dynamic`), `dyn` repositories, and the in-memory test backend.
- **Allocation counts are pinned in CI.** A change that adds an allocation to
  a hot path fails the build.

## The goal

**On the default path, RUPA does no more work than hand-written driver code
for the same statement.** The default path is a concrete repository or
executor on a typed connection or pool. For a SQLite lookup the hand-written
reference is: prepare (cached), bind, and decode straight from the row into
the struct. We get as close to that as we can, without sacrificing:

- **API usability.** Speed is gained behind the API (macros, statics,
  drivers), never by making users write worse code or read worse errors.
- **Actual performance.** Time, throughput under contention, round trips and
  the plan the database picks. Allocation counts are pinned in CI because
  they're exact, but they're a proxy: a path can allocate nothing and still
  be slow because of a scan, lock contention, an extra round trip or SQL
  that defeats an index.

Where we stand today, for a repository `by_id` on SQLite: **13 allocations
against about 2** for hand-written rusqlite. The gaps are tracked:

| gap | removed by |
|---|---|
| the statement is rebuilt on every call | #36: one static statement per method |
| the SQL is found through the shape cache | #36: a per-dialect slot; a bitmask table for optional filters (#25) |
| text parameters are copied | #36: borrowed binding |
| rows are buffered before decoding | #166: run and decode in one executor call |
| one boxed future per async call | #166 and #174 |

#201 adds the hand-written baselines to `rupa-bench` and, once these land,
makes CI fail when the typed SQLite path allocates more than the baseline.
The rules for hot-path changes are in
[`docs/design/performance.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/design/performance.md).

## What to expect, per layer

Medians from `rupa-bench`, `--quick`, release builds. The numbers come from
different machines and dates, so compare within a row, not across rows. The
full tables and methods are in
[`docs/benchmarks.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/benchmarks.md).

| operation | cost | notes |
|---|---|---|
| build a lookup by id | ~175 ns | allocates 4 times |
| render a lookup by id, uncached | ~260–390 ns | per dialect |
| render through the render cache | ~130–190 ns | 2× faster for lookups, 2.6–4× for a filtered page |
| render a filtered, paged select (cached) | ~270–350 ns | uncached: 0.9–1.8 µs |
| SQLite `get_by_id`: executor / repository / repository over `Database` | 1.33 / 1.41 / 1.65 µs | macOS, Apple silicon |
| pool checkout + return: `SqlitePool` / `Database` | 143 / 197 ns | typed pool: 0 allocations |
| `begin` + `rollback` on a pool | ~0.85–1.0 µs | SQLite |
| PostgreSQL `get_by_id` (Docker Desktop) | ~390–500 µs | the round trip dominates |

What this means in practice:

- **Repositories are close to free.** A concrete repository adds about 60–70
  ns over calling the executor directly, and zero allocations.
- **`Arc<dyn Trait>` costs one allocation per call** (the boxed future), and
  about the same time as an allocation.
- **The erased `Database` costs about 0.25–0.6 µs and 2 allocations per
  call** (checkout, boxing, dynamic dispatch). Use the typed pool unless you
  really choose the database at run time.
- **Large multi-row inserts gain little from the render cache.** Copying
  their bound values costs as much as rendering. #36 (borrowed binding)
  addresses this.

## Why it's fast

### Rendered SQL is cached by shape

Repeated queries differ only in their values. RUPA hashes the statement's
**shape** (node kinds, identifiers by `&'static str` address, one placeholder
token per value), and caches the SQL text plus a binding plan in a sharded,
process-wide LRU (16 shards, 1024 shapes). Values never enter the cache.
Very large statements (over 16 KiB of SQL) bypass it so they don't crowd out
the common ones.

### Prepared statements are cached per connection

Each driver keeps the database's prepared statements, keyed by the shared
`Arc<str>` SQL text: tokio-postgres and postgres 256 per connection, rusqlite
128, mysql 32. All of them are configurable. On a networked database this is
the bigger win, because it removes a parse/plan round trip.

### Static dispatch, unboxed futures

Repositories are generic over their connection and monomorphized. Inherent
repository methods return unboxed futures. Only `dyn` calls box.

### Borrowing instead of copying

`&str` and tuple keys borrow. rusqlite binds text and blobs without copying.
SQL text is shared as `Arc<str>` between the render cache and the statement
caches. A SQLite repository lookup allocates 13 times in total (build,
render, bind, decode); the counts are pinned exactly in `tests/allocs.rs`.

### Streaming instead of buffering

`.all()` buffers. `.streamed()` / `.batches(n)` read lazily: server-side
cursors on PostgreSQL, statement stepping on SQLite, row-by-row reads on
MySQL. Memory stays bounded, whatever the size of the result. A stream on a
pool holds one checked-out connection for its lifetime.

### Totals without a second query

`Paged<T>` reads the total from `COUNT(*) OVER ()` in the page's own
statement, so a "page 3 of 12" screen costs one round trip, not two. The
second `COUNT(*)` only runs for a page past the end, which has no row to
carry the total.

## Choosing a driver for speed

| workload | recommendation |
|---|---|
| SQLite | `sqlite` (rusqlite). It's 3–6× faster per statement than sqlx-sqlite, which pays ~20–30 µs to hand each statement to a worker thread. |
| PostgreSQL, async | `postgres` (tokio-postgres). It pipelines and supports server-side cursors. |
| PostgreSQL, sync | `postgres-sync`, outside a tokio runtime |
| MySQL | either. The network dominates. |

On a networked database, driver differences of a few to tens of microseconds
of CPU are below the run-to-run noise of a Docker round trip. RUPA's
benchmarks can't rank tokio-postgres against sqlx-postgres; that needs a
native server on Linux.

## What RUPA doesn't optimise (yet)

- **#36: compile statements once, then only bind.** Repository statements
  would be rendered once and only bound afterwards, with borrowed values.
  This is planned for 0.1.
- **#174: an allocation-free `RepoFuture`.**
- **#166: `Executor::run`**, to remove the boxed future from
  `query.execute` on async engines, and to decode rows in place instead of
  buffering them first.
- **#201: hand-written baselines** in the benchmarks, so the distance to
  zero-cost is measured.
- **#127: broader measurement:** instruction counts, memory footprint,
  leaks.
- **Pipelining and batching** of many statements in one round trip is not
  implemented.
- **The in-memory backend is slow on purpose.** It scans every row and
  snapshots every table per transaction (about 40 µs for a lookup over 1000
  rows). It's a test double, not a cache.

## Compared with other ORMs

We have **not** published head-to-head benchmarks against Diesel, SeaORM,
Toasty or SQLx yet. Any number quoted here would be a guess. The qualitative
expectation, from how each library is built:

- **Diesel** builds SQL from types at compile time, with very little per-call
  work. It should stay at least as fast as RUPA on CPU per query. RUPA's
  cached render path aims for the same order of magnitude.
- **SeaORM** builds every statement at run time through SeaQuery and runs it
  on SQLx. We expect RUPA's cached, typed path to do less work per call. That
  is an expectation, not a measurement.
- **Toasty** runs each query through a query engine that plans for the
  target database's capabilities. Its own posts make no performance claims.
- **SQLx** with `query!` is a thin layer over the driver. On SQLite,
  RUPA-on-rusqlite measured 3–6× faster per statement than sqlx-sqlite.
  That difference comes from the drivers, not the query layers.

Adding comparative workloads to `rupa-bench` is part of #127. Until then,
treat these as design-based expectations.

## Running the benchmarks

```sh
cargo bench -p rupa-bench                               # all, except Postgres
cargo bench -p rupa-bench --bench execute -- sqlite     # one group
cargo bench -p rupa-bench --bench allocs                # allocation counts
RUPA_BENCH_POSTGRES_URL=postgres://… cargo bench -p rupa-bench --bench postgres

# compare a branch against master
git checkout master && cargo bench -p rupa-bench -- --save-baseline master
git checkout my-branch && cargo bench -p rupa-bench -- --baseline master
```
