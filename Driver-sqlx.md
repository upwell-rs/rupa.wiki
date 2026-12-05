# Driver: sqlx (PostgreSQL, MySQL, SQLite; async)

Async executors on [`sqlx`](https://docs.rs/sqlx) for PostgreSQL, MySQL and
SQLite. Choose them when your application already uses sqlx, or for MySQL
in async code. One generic executor, pool and registry driver are
instantiated per database.

Crate: `rupa-driver-sqlx`. Facade path: `rupa::drivers::sqlx::{postgres,
mysql, sqlite}`. The `sqlx` crate itself is re-exported as
`rupa::drivers::sqlx::sqlx`.

| facade feature | database | module | registry name | URL schemes |
|---|---|---|---|---|
| `sqlx-postgres` | PostgreSQL 15+ | `rupa::drivers::sqlx::postgres` | `sqlx-postgres` | `postgres`, `postgresql` |
| `sqlx-mysql` | MySQL 8.0.19+ | `rupa::drivers::sqlx::mysql` | `sqlx-mysql` | `mysql` |
| `sqlx-sqlite` (`sqlx-sqlite-unbundled` for the system SQLite) | SQLite 3.38+ | `rupa::drivers::sqlx::sqlite` | `sqlx-sqlite` | `sqlite` |

Every backend passes the shared conformance suite, and values are stored
exactly as the native drivers store them: a database written by
[rusqlite](Driver-rusqlite) or [mysql](Driver-mysql) reads the same here.
The dialect, capabilities, type mapping and refusals are those of the
database, so read them on its native page:
[tokio-postgres](Driver-tokio-postgres), [mysql](Driver-mysql),
[rusqlite](Driver-rusqlite).

## Cargo features

```toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["sqlx-postgres", "tls-rustls"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

`tls-rustls` enables TLS on rustls, configured in the URL. `migrations`
adds the migration sessions (and `PgPlanExt` under `sqlx::postgres`);
`dynamic` registers the drivers.

## Connecting

Each module has the same names: `PgPool`/`PgExecutor`/`PgTx`/`PgManager`
under `postgres`, `MySqlPool`/`MySqlExecutor`/... under `mysql`,
`SqlitePool`/`SqliteExecutor`/... under `sqlite`.

```rust
use rupa::DbConfig;
use rupa::drivers::sqlx::sqlite::SqlitePool;

let pool = SqlitePool::connect(&DbConfig::new("sqlite::memory:")).await?;
```

(from `crates/rupa/examples/sqlite_async.rs`)

| database | URL | TLS | options |
|---|---|---|---|
| PostgreSQL | `postgres://user:password@host/db` | `?sslmode=require` | `PostgresOptions` |
| MySQL | `mysql://user:password@host:3306/db` | `?ssl-mode=REQUIRED` | `MySqlOptions` (`statement_cache_size`, `init`) |
| SQLite | as for [rusqlite](Driver-rusqlite#connecting) | none | `SqliteOptions` (`busy_timeout`, `foreign_keys`, `journal_mode`, `statement_cache_size`) |

An in-memory SQLite database gets exactly one connection.

To build a pool from sqlx's own connection options:

```rust
use rupa::PoolConfig;
use rupa::drivers::sqlx::postgres::{PgManager, PgPool};
use rupa::drivers::sqlx::sqlx::postgres::PgConnectOptions;

let options: PgConnectOptions = url.parse()?;
let manager = PgManager::new(options)
    .connect_timeout(Some(std::time::Duration::from_secs(5)))
    .init(["SET statement_timeout = '5s'".to_owned()]);
let pool = PgPool::new(manager, &PoolConfig::default()).await?;
```

One connection: `PgExecutor::connect(url).await` (sqlx's defaults) or
`SqlxExecutor::new(conn)` around a sqlx connection. `executor.script(sql).await`
runs a `;`-separated script without binding, for DDL or fixtures.

### Why deadpool, not sqlx's pool

A pooled rupa connection carries state sqlx's pool can't hold: the rollback
a dropped transaction still owes, which must be sent before anyone else
uses the connection. deadpool lets the pool own the executors, so that
state travels with the connection, as in the tokio-postgres driver. sqlx
still does everything below the connection: the wire protocol, TLS and the
prepared-statement cache. Sizing and timeouts come from the same
`PoolConfig` as every other driver. The pool needs a tokio runtime.

A connection returned with its transaction still open, owing an
advisory-lock release, or holding a migration run's state is closed at
once. The exception is in-memory SQLite, whose single connection *is* the
database: it is kept and rolled back before reuse.

## Type mapping by backend

- **PostgreSQL**: values are bound with their own types (`bigint` for
  `i64`, `jsonb` for JSON, `timestamptz` for `DateTime<Utc>`); PostgreSQL
  casts them to the column's type where an implicit or assignment cast
  exists. Integer columns are read at any width.
- **MySQL**: UUIDs and JSON as text, `DateTime<Utc>` as a UTC
  `DATETIME(6)`, `bool` as `TINYINT(1)`, decimals as `DECIMAL(P, S)` (bound
  with sqlx's `rust_decimal` codec). sqlx sets the session time zone to UTC.
- **SQLite**: integers and booleans as `INTEGER`, floats as `REAL`, UUIDs as
  hyphenated text, dates and times as ISO-8601 text with microseconds
  (`DateTime<Utc>` with a `Z`), JSON as text, `Decimal<P, S>` as the scaled
  integer `value * 10^S`.

## Transactions

`begin` returns a `SqlxTx`; `begin` on that opens a savepoint. Transaction
control is rendered by rupa (isolation levels, read-only, savepoints) and
sent as plain SQL; sqlx's `Transaction` type is not involved, so the
rendering matches the native drivers'. A `SqlxTx` dropped while open marks
the executor dirty, and the rollback is sent before the connection's next
statement.

- **MySQL** connections use `CLIENT_FOUND_ROWS`, so an `UPDATE` reports
  matched rows as on PostgreSQL (an unchanged row counts 1).
- **SQLite** begins deferred, so a transaction that reads before it writes
  can fail its first write with `SQLITE_BUSY` when another connection
  writes at the same time. Begin it with `TxOptions::default().write()`
  (`BEGIN IMMEDIATE`).
- **Advisory locks** work on PostgreSQL and MySQL as in their native
  drivers. SQLite refuses them with `TxError::Unsupported`.

`#[loaded]` fields load in one snapshot transaction on one connection,
as on the native drivers.

## Streaming and busy

`SqlxExecutor` is an async portal. A streamed query reads its result as it
is polled (`SqlxCursor`), holding the connection until the stream is
dropped; meanwhile the executor's other statements fail with
`TxError::Busy` without waiting. Batches of a `select` inside a transaction
on PostgreSQL come from a server-side cursor; everything else is read as
sqlx reads it and grouped into batches on the client.

A model with `#[loaded]` fields runs its loads on the same connection,
beside the open result. Outside a transaction the cursor owns a read-only
snapshot, begun on its first poll and committed after its last row (for a
stream dropped earlier, the executor owes the rollback). How the base rows
are read depends on the backend:

| backend | base rows of a loaded stream |
|---|---|
| PostgreSQL, in the snapshot or a transaction | a server-side cursor, one `FETCH` per batch; the loads run between two `FETCH`es (the cursor locks the connection per `FETCH`, and the busy check keeps other statements out) |
| PostgreSQL with `snapshot(false)` outside a transaction | **the rest of the result is read into memory first** |
| MySQL | **the rest of the result is read into memory first** |
| SQLite | **the rest of the result is read into memory first** (unlike [rusqlite](Driver-rusqlite), which steps it beside the loads) |

See [Streaming](Streaming#models-with-loaded-fields).

## Statements built once

Rendered SQL is cached by shape, and handed to sqlx as the render cache's
`Arc<str>` without copying. Prepared statements are sqlx's own LRU per
connection, sized by `statement_cache_size` (sqlx's default: 100).
Repository statements built once are bound through the default path, which
copies the call's values into the statement first; a borrowed-binding
override for sqlx is tracked in #258.

## Performance notes

- **SQLite**: rusqlite is 3–6× faster per statement. sqlx runs each SQLite
  connection on its own worker thread and hands every statement to it and
  back (~20–30 µs). Prefer [rusqlite](Driver-rusqlite) unless you need
  sqlx.
- **Networked databases**: the round trip dominates, and the benchmarks
  can't rank sqlx against tokio-postgres or the mysql crate. See
  [Performance](Performance).

## Quirks

- `PRAGMA case_sensitive_like`: the rusqlite driver enables it so `LIKE` is
  case-sensitive as on PostgreSQL. This snapshot's sqlx SQLite backend
  doesn't set it, so there `LIKE` ignores ASCII case (SQLite's default).
  When you build the pool yourself, add it with
  `SqliteManager::init(["PRAGMA case_sensitive_like = ON".to_owned()])`.
- The facade infers a `mysql:` URL that has options but no `driver` tag as
  `sqlx-mysql`.
