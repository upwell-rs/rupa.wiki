# Backends and Drivers

Each driver is a cargo feature of `rupa`, re-exported under `rupa::drivers`.
You compile only the drivers you enable. Every driver passes the same
conformance suite, so a query means the same on each; the pages below cover
what is specific to one driver.

| database | feature | driver page | mode | pool |
|---|---|---|---|---|
| PostgreSQL | `postgres` | [tokio-postgres](Driver-tokio-postgres) | async | deadpool |
| PostgreSQL | `postgres-sync` | [postgres](Driver-postgres) | sync (not inside tokio) | r2d2 |
| PostgreSQL | `sqlx-postgres` | [sqlx](Driver-sqlx) | async | deadpool |
| SQLite ≥ 3.38 | `sqlite` (`sqlite-unbundled` for the system SQLite) | [rusqlite](Driver-rusqlite) | sync | r2d2 |
| SQLite ≥ 3.38 | `sqlx-sqlite` (`sqlx-sqlite-unbundled`) | [sqlx](Driver-sqlx) | async (one worker thread per connection) | deadpool |
| MySQL ≥ 8.0.19 | `mysql` | [mysql](Driver-mysql) | sync | r2d2 |
| MySQL ≥ 8.0.19 | `sqlx-mysql` | [sqlx](Driver-sqlx) | async | deadpool |
| in memory | `memory` | [memory](Driver-memory) | sync and async | one shared connection |

TLS: `tls-rustls` (rustls with ring) for every enabled networked driver.
native-tls isn't offered, because it pulls in OpenSSL on Linux.

## Which driver should I use?

- **PostgreSQL in an async service:** `postgres` (tokio-postgres). It
  pipelines statements, keeps a per-connection prepared-statement cache, and
  streams batches from server-side cursors inside transactions.
- **PostgreSQL in a CLI or a sync program:** `postgres-sync`. It drives its
  own runtime internally, so it can't run inside a tokio runtime; it panics
  there.
- **SQLite, sync or async:** `sqlite` (rusqlite). It is **3–6× faster per
  statement** than sqlx-sqlite, because sqlx sends every statement to a
  worker thread and back (about 20–30 µs). Async repositories run on it
  directly. Inside tokio, a SQLite statement takes a few microseconds, so
  blocking a worker that long doesn't matter.
- **MySQL:** `sqlx-mysql` in async code, `mysql` in sync code.
- **You already use sqlx:** the sqlx drivers share sqlx's connection
  handling, while keeping rupa's typed queries, repositories and
  migrations.
- **Tests:** in-memory SQLite. `memory` is a small test double; see
  [Testing](Testing).

> **Sync drivers inside tokio** block a worker thread for the whole
> statement. For SQLite that's microseconds and harmless. For a networked
> database it is a full round trip, and with more concurrent requests than
> workers, other tasks wait. Use an async driver for networked databases in
> async code.

## Comparison

| | PostgreSQL (all three) | MySQL (both) | SQLite (both) | memory |
|---|---|---|---|---|
| `RETURNING` (insert, upsert) | yes | no | yes | yes |
| upsert `outcome()` | yes | refused | `do_nothing` only | yes |
| `ILIKE` operator ([`ilike`](DSL-Functions#ilike)) | native | `LOWER() LIKE LOWER()` | `LOWER() LIKE LOWER()` | eval |
| JSON containment ([`json_contains`](DSL-Functions#json_contains)) | `@>` | `JSON_CONTAINS` | doesn't compile | eval |
| read-only transactions | yes | yes | refused | yes |
| `.snapshot()` transaction | `REPEATABLE READ READ ONLY` | `WITH CONSISTENT SNAPSHOT, READ ONLY` | deferred `BEGIN` | yes |
| `.write()` transaction | plain `BEGIN` | plain `START TRANSACTION` | `BEGIN IMMEDIATE` | yes |
| savepoints | yes | yes | yes | yes |
| advisory locks | native (two `int4`) | named locks | no | in-process table |
| row-level security (`begin_with_security`) | yes | doesn't compile | doesn't compile | doesn't compile |
| parameters per statement | 65 535 | 65 535 | 32 766 | 65 535 |
| batches in a transaction | server-side cursor | read from the wire | stepped in process | evaluated snapshot |
| a stream dropped early | rest discarded by the client | rest drained before release | statement reset | nothing to drain |
| enum columns | enum type | `ENUM` | text | yes |
| sets (`enumset`) | `BIT(64)` | `SET` | `INTEGER` | yes |
| composites, arrays | yes | refused | refused | yes |
| decimals | `NUMERIC(P, S)` | `DECIMAL(P, S)` | scaled `INTEGER`, `P ≤ 18` | exact |
| `PgPlanExt` (extensions, operator classes) | yes | refused | refused | n/a |

Enum, set, composite and array columns are new after `0.1.0-pre.4`.

Upserts, subqueries and schema changes have more per-database rules; each
driver page lists its refusals.

Capabilities are compile-time markers on the dialect
(`rupa::dsl::{Supports, caps}`): a DSL function declared
`requires = JsonContainment` doesn't compile for a dialect without it, and
`begin_with_security` needs `NativeRls`.

## Feature flags

| feature | adds |
|---|---|
| *(default)* | the sans-IO core, `chrono` and `uuid` column types |
| `sync` | sync executors, transactions, pools, plain `fn` repositories, sync migrations. Enabled by sync drivers. |
| `async` | the async equivalents. No runtime by itself. |
| `dynamic` | `rupa::connect`, `rupa::registry()`, the type-erased `Database` |
| `decimal` | `Decimal<P, S>` on `rust_decimal` |
| `enumset` | set columns, `EnumSet<E>` |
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
  major version, the next rupa release raises the minimum to the oldest
  supported major.
- **MySQL 8.0.19** is the floor because rupa's upserts use the row-alias form
  of `ON DUPLICATE KEY UPDATE`. The older `VALUES()` form is deprecated. CHECK
  constraints need 8.0.16+. Adding MySQL 9.7 LTS, then dropping 8.0, is
  tracked in #165.
- **SQLite 3.38** brings the JSON functions rupa relies on.

## Configuration and run-time selection

A `DbConfig` is plain data, deserializable with serde. The driver is a
flattened `driver` tag, and its options sit next to the shared fields:

```toml
[database]
url = "sqlite://data/app.db"
driver = "sqlite"               # optional: inferred from the URL scheme
busy_timeout = "2s"             # SqliteOptions
journal_mode = "wal"

[database.pool]
max_size = 16
acquire_timeout = "5s"          # a number of milliseconds, or "500ms", "5s", "2m", "1h"
idle_timeout = "10m"
max_lifetime = "off"            # "off" (or null) disables a timeout
```

| `driver` | options | feature |
|---|---|---|
| `postgres` | `PostgresOptions` | `postgres` |
| `postgres-sync` | `PostgresOptions` | `postgres-sync` |
| `sqlite` | `SqliteOptions` | `sqlite` |
| `mysql` | `MySqlOptions` | `mysql` |
| `sqlx-postgres` | `PostgresOptions` | `sqlx-postgres` |
| `sqlx-sqlite` | `SqliteOptions` | `sqlx-sqlite` |
| `sqlx-mysql` | `MySqlOptions` | `sqlx-mysql` |
| `memory` | none | `memory` |
| anything else | any keys, as strings | a third-party driver |

Pool defaults (`PoolConfig`): `max_size` 10, `acquire_timeout` 30 s,
`idle_timeout` 10 min, `max_lifetime` 30 min, no `min_idle`.

With `dynamic`, every enabled driver registers itself under its name and URL
schemes. `rupa::connect(&config)` picks one:

- `driver = "…"` picks that driver.
- Without a tag and without options, the URL scheme decides. When two
  drivers serve a scheme, networked databases prefer the async driver and
  SQLite prefers rusqlite.
- Without a tag but with options, the variant is inferred from the scheme:
  `postgres:` → `postgres`, `sqlite:` → `sqlite`, `mysql:` → `sqlx-mysql`.
- If the named driver isn't compiled in, another driver for the same
  database serves it (`driver = "sqlite"` works in a build with only
  `sqlx-sqlite`).
- Unknown keys are an error for every known driver.

## Writing a driver

A driver is small. It implements binding (`Value` → driver type), reading
(driver row → `Value`), its error type with an `ErrorKind` classification, a
pool, transaction control, and `Portal::cursor` for streaming. Rendering,
caching, decoding, batching and the busy/poison bookkeeping are shared. It
may override `execute_bound` to bind repository statements without copying
their values. Run it against `rupa-conformance` to show it behaves like the
built-in drivers.
