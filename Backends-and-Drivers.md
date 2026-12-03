# Backends and Drivers

Each driver is a cargo feature of `rupa`, re-exported under `rupa::drivers`.
You compile only the drivers you enable.

| database | feature | driver crate | mode | pool |
|---|---|---|---|---|
| PostgreSQL | `postgres` | `rupa-driver-tokio-postgres` | async | deadpool |
| PostgreSQL | `sqlx-postgres` | `rupa-driver-sqlx` | async | deadpool |
| PostgreSQL | `postgres-sync` | `rupa-driver-postgres` | sync (not inside tokio) | r2d2 |
| SQLite ≥ 3.38 | `sqlite` (`sqlite-unbundled` for the system SQLite) | `rupa-driver-rusqlite` | sync | r2d2 |
| SQLite ≥ 3.38 | `sqlx-sqlite` (`sqlx-sqlite-unbundled`) | `rupa-driver-sqlx` | async (one worker thread per connection) | deadpool |
| MySQL ≥ 8.0.19 | `mysql` | `rupa-driver-mysql` | sync | r2d2 |
| MySQL ≥ 8.0.19 | `sqlx-mysql` | `rupa-driver-sqlx` | async | deadpool |
| in memory | `memory` | `rupa-driver-memory` | sync and async | one shared connection |

TLS: `tls-rustls` (rustls with ring) for every enabled networked driver.
native-tls isn't offered, because it pulls in OpenSSL on Linux.

## Which driver should I use?

- **PostgreSQL in an async service:** `postgres` (tokio-postgres). It
  pipelines statements, keeps a per-connection prepared-statement cache, and
  supports server-side cursors for streaming.
- **PostgreSQL in a CLI or a sync program:** `postgres-sync`. It drives its
  own runtime internally, so it can't run inside a tokio runtime; it panics
  there.
- **SQLite, sync or async:** `sqlite` (rusqlite). It is **3–6× faster per
  statement** than sqlx-sqlite, because sqlx sends every statement to a
  worker thread and back (about 20–30 µs). Async repositories run on it
  directly. Inside tokio, a SQLite statement takes a few microseconds, so
  blocking a worker that long doesn't matter.
- **MySQL:** `sqlx-mysql` in async code, `mysql` in sync code.
- **You already use sqlx:** the sqlx drivers let RUPA share sqlx's
  connection handling, while keeping RUPA's typed queries, repositories and
  migrations.
- **Tests:** in-memory SQLite. `memory` is a small test double; see
  [Testing](Testing).

> **Sync drivers inside tokio** block a worker thread for the whole
> statement. For SQLite that's microseconds and harmless. For a networked
> database it is a full round trip, and with more concurrent requests than
> workers, other tasks wait. Use an async driver for networked databases in
> async code.

## Feature flags

| feature | adds |
|---|---|
| *(default)* | the sans-IO core, `chrono` and `uuid` column types |
| `sync` | sync executors, transactions, pools, plain `fn` repositories, sync migrations. Enabled by sync drivers. |
| `async` | the async equivalents. No runtime by itself. |
| `dynamic` | `rupa::connect`, `rupa::registry()`, the type-erased `Database` |
| `decimal` | `Decimal<P, S>` on `rust_decimal` |
| `tls-rustls` | TLS for networked drivers |
| `migrations` | the migration engine |
| `migration-commands` | operator commands with human/JSON reports and exit statuses |
| `migration-cli` | `migration-commands` plus the clap command line |
| `migrations-postgres` | PostgreSQL-only plan steps for driver-agnostic migration crates |
| `full` | every driver, `dynamic` and `migrations` |

Both modes use the same names (`rupa::sync::Transactional`,
`rupa::asynchronous::Transactional`). The prelude brings every enabled mode's
method traits into scope anonymously, so `.begin()` and `.commit()` resolve
in either mode whatever cargo's feature unification turns on.

## Supported database versions

| database | minimum | tested in CI |
|---|---|---|
| PostgreSQL | 15 | 15 and 19 |
| MySQL | 8.0.19 | 8.0 and 8.4 |
| SQLite | 3.38 | the bundled SQLite |

- **PostgreSQL** follows upstream support. When upstream ends support for a
  major version, the next RUPA release raises the minimum to the oldest
  supported major.
- **MySQL 8.0.19** is the floor because RUPA's upserts use the row-alias form
  of `ON DUPLICATE KEY UPDATE`. The older `VALUES()` form is deprecated. CHECK
  constraints need 8.0.16+. Adding MySQL 9.7 LTS, then dropping 8.0, is
  tracked in #165.
- **SQLite 3.38** brings the JSON functions RUPA relies on.

## Run-time selection

With `dynamic`, every enabled driver registers itself under its name and URL
schemes. `rupa::connect(&config)` picks one:

- `driver = "mysql"` in the configuration picks that driver.
- Otherwise the URL scheme decides. When two drivers serve a scheme,
  networked databases prefer the async driver and SQLite prefers rusqlite.
- If the named driver isn't compiled in, another driver for the same
  database serves it.

## Writing a driver

A driver is small. It implements binding (`Value` → driver type), reading
(driver row → `Value`), its error type with an `ErrorKind` classification, a
pool, transaction control, and `Portal::cursor` for streaming. Rendering,
caching, decoding, batching and the busy/poison bookkeeping are shared. Run
it against `rupa-conformance` to show it behaves like the built-in drivers.
