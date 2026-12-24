# Driver: rusqlite (SQLite)

The SQLite driver on [`rusqlite`](https://docs.rs/rusqlite). It is
synchronous, pools on r2d2, and is the recommended SQLite driver in sync
and async code alike: a SQLite statement takes microseconds, so it is 3–6×
faster per statement than [sqlx-sqlite](Driver-sqlx), which hands every
statement to a worker thread. In-memory SQLite on this driver is also the
recommended test database (see [Testing](Testing)).

Crate: `rupa-driver-rusqlite`. Facade path: `rupa::drivers::sqlite`.
Requires SQLite 3.38 or newer (for the JSON functions).

## Cargo features

```toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["sqlite"] }
```

| feature | what it gives |
|---|---|
| `sqlite` | the driver with SQLite compiled in (bundled) |
| `sqlite-unbundled` | the driver linked against the system SQLite |
| `decimal` | `Decimal<P, S>` columns, stored as scaled integers |
| `migrations` | the migration session for this driver |
| `dynamic` | registers the driver as `sqlite` for `sqlite:` URLs |

## Connecting

One connection:

```rust
use rupa::drivers::sqlite::SqliteExecutor;

let db = SqliteExecutor::open("app.db")?;          // a file
let test = SqliteExecutor::open_in_memory()?;      // a private in-memory database
let wrapped = SqliteExecutor::new(rusqlite::Connection::open("app.db")?)?;
```

A single executor turns on `case_sensitive_like` and `foreign_keys`, as the pool does.
`.foreign_keys(false)?` on the executor turns enforcement off.

A pool, from a URL:

```rust
use rupa::DbConfig;
use rupa::drivers::sqlite::SqlitePool;

let pool = SqlitePool::connect(&DbConfig::new("sqlite://data/app.db").max_connections(4))?;
```

| URL | database |
|---|---|
| `sqlite::memory:`, `sqlite://:memory:` | a private in-memory database; the pool keeps exactly one connection |
| `sqlite://data/app.db`, `sqlite:data/app.db` | a file relative to the working directory |
| `sqlite:///var/lib/app.db` | an absolute path |
| `…?mode=rwc` (default), `?mode=rw`, `?mode=ro` | create if missing, must exist, read-only |

Any other query parameter is an error (`SqliteUrlError::UnsupportedParameter`).

Options come from `SqliteOptions` in the configuration, or from the
manager when you build the pool yourself:

| option | default | effect |
|---|---|---|
| `busy_timeout` | 5 s | how long a statement waits for another connection's lock |
| `foreign_keys` | on | `PRAGMA foreign_keys`, so references are enforced as in PostgreSQL |
| `journal_mode` | SQLite's | `PRAGMA journal_mode`, e.g. `wal` for concurrent readers |
| `statement_cache_size` | 128 | prepared statements kept per connection; `0` prepares every query anew |

```toml
[database]
url = "sqlite://data/app.db"
busy_timeout = "2s"
journal_mode = "wal"

[database.pool]
max_size = 8
```

```rust
use rupa::PoolConfig;
use rupa::drivers::sqlite::{SqliteManager, SqlitePool, SqliteTarget};

let manager = SqliteManager::new(SqliteTarget::parse("sqlite://data/app.db")?)
    .journal_mode("wal")
    .on_connect(|conn| conn.execute_batch("PRAGMA cache_size = -20000"));
let pool = SqlitePool::new(manager, &PoolConfig::default())?;
```

`on_connect` runs on every new connection: attach databases or load
extensions there. There is no TLS: SQLite runs in process.

## Type mapping

SQLite has no date, UUID or JSON types. Values are stored in fixed text
formats, chosen so that text order is value order:

| Rust value | column type (migrations) | stored as |
|---|---|---|
| `bool` | `INTEGER` | 0 / 1 |
| `i16`, `i32`, `i64` | `INTEGER` | integer |
| `f32`, `f64` | `REAL` | float |
| `String`, `VarChar<N>` | `TEXT` (`VarChar` adds a length `CHECK`) | text |
| `Vec<u8>`, `Bytes`, `VarBinary<N>`, `[u8; N]` | `BLOB` (bounded and fixed ones add a length `CHECK`) | blob |
| `DateTime<Utc>` | `TEXT` | `YYYY-MM-DDTHH:MM:SS.ffffffZ` (UTC, always 6 digits) |
| `NaiveDateTime` | `TEXT` | `YYYY-MM-DDTHH:MM:SS.ffffff` |
| `NaiveDate` / `NaiveTime` | `TEXT` | `YYYY-MM-DD` / `HH:MM:SS.ffffff` |
| `Uuid` | `TEXT` | hyphenated |
| JSON (`Json<T>`, or `#[column(json)]`) | `TEXT` | JSON text |
| `Decimal<P, S>` (`decimal`) | `INTEGER` | the value times `10^S`; `P` at most 18 |
| an `EnumValue` enum | `VARCHAR(256)`, a length SQLite doesn't check | the label |
| `EnumSet<E>` (`enumset`) | `INTEGER` | one bit per variant |

Composites and arrays are refused in a migration; use `#[column(json)]`.

A scaled integer keeps decimals exact and makes comparison, ordering,
`UNIQUE` and `SUM` numeric. A `Decimal` with `P` over 18 is refused when the
schema is rendered (`SchemaError::DecimalPrecision`). Reading also accepts
other common forms (a space separator, offsets, 16-byte UUID blobs).

The [sqlx SQLite backend](Driver-sqlx) stores values the same way, so one
database file works with either driver.

## Semantics

- `SqliteExecutor::new` enables `PRAGMA case_sensitive_like`, so `LIKE` is
  case-sensitive as on PostgreSQL. Use [`ilike`](DSL-Functions#ilike) for a
  case-insensitive match.
- `ORDER BY … NULLS LAST/FIRST` is written with SQLite's own keywords; an
  offset without a limit renders `LIMIT -1`; `LIKE` patterns use
  `ESCAPE '\'`.
- A cast to a decimal is refused at render.
- Capabilities: `JsonPath`, `Returning`, `Savepoints`. No `Ilike` operator,
  no JSON containment (so [`json_contains`](DSL-Functions#json_contains)
  doesn't compile for SQLite), no read-only transactions, no advisory locks.

## Transactions

`begin` returns a `SqliteTx`; `begin` on a `SqliteTx` opens a savepoint. A
dropped `SqliteTx` rolls back immediately; if that rollback fails, the
executor is marked dirty and the rollback is retried before the next
statement.

| `TxOptions` | SQLite |
|---|---|
| default (`ReadWrite`) | `BEGIN` (deferred) |
| `.write()` | `BEGIN IMMEDIATE` |
| `.snapshot()` | `BEGIN`; its first read takes the snapshot |
| `.read_only()` | refused: `UnsupportedCapability(ReadOnlyTransactions)` |
| any `.isolation(..)` | accepted; SQLite is always serializable |

**Deferred begin and `SQLITE_BUSY`.** A deferred transaction takes the
write lock at its first write. If it has read by then and another
connection holds the lock, that write fails with `SQLITE_BUSY` at once,
without waiting for the busy timeout. Begin a transaction that reads before
it writes with `TxOptions::default().write()`: `BEGIN IMMEDIATE` takes the
lock up front and waits within the busy timeout. There is no pool-wide
"immediate" option; write intent is declared per transaction.

A model with [`#[loaded]`](Read-Models#loaded-relations) fields runs its
statements in one snapshot transaction when none is open (a deferred
`BEGIN`, whose first read fixes the snapshot).

## Streaming and busy

`SqliteExecutor` and `SqliteTx` are portals, read through a `SqliteCursor`:

- The cursor steps the prepared statement one row at a time as you iterate.
  Batches are grouped on the client and no more than one row is read ahead.
- Dropped early, the statement is reset, which ends its read at once.
- While a cursor lives it holds the connection's lock; any other statement
  on that executor fails with `TxError::Busy` on any thread, without
  waiting. Finish or drop the stream first, or use a pool.
- Outside a transaction, an open stream is a read transaction of its own.
  In rollback-journal mode, writers on other connections wait for it
  (within their busy timeout); in WAL mode they don't.

A model with `#[loaded]` fields streams with bounded memory: the cursor
steps its base statement beside the statements loading the fields, one
batch at a time, without reading ahead. Outside a transaction its snapshot
is a deferred `BEGIN`, rolled back when the cursor is dropped. See
[Streaming](Streaming#models-with-loaded-fields).

## Sharing

A `rusqlite::Connection` can't be used from two threads at once, so the
executor holds it behind a mutex taken for each statement. One executor,
and a transaction on it, can be shared by reference; use `SqlitePool` when
several threads query concurrently.

## Statements built once

Two caches mean a repeated query neither renders nor parses again:

- rendered SQL by statement shape, process-wide;
- prepared statements by SQL text, per connection (rusqlite's
  `prepare_cached`, 128 by default; `set_statement_cache_size` changes it).

Repository statements built once (`StaticQuery`) are bound per call with
borrowed values: this driver overrides `execute_bound`, so a call renders
nothing and copies no values. See [Performance](Performance#statements-built-once).

## Parameter limits

SQLite allows 32 766 parameters per statement. Loading `#[loaded]`
children chunks the parent keys under that limit. A single insert of many
rows is one statement, so split very large inserts yourself (rows ×
columns must stay under the limit).

## Async code

Repositories need no adapter: every connection, sync or async, runs their
`async fn` methods. To drive the sync pool through the async traits (for
example an async migration runner), wrap it in `rupa::asynchronous::Blocking`:

```rust
use rupa::asynchronous::Blocking;
use rupa::drivers::sqlite::SqliteExecutor;

let blocking = Blocking(SqliteExecutor::open_in_memory()?);
```

Each statement blocks the calling worker for its few microseconds.

## Refusals and quirks

- **Scalar subqueries of several rows.** SQLite would read the first row
  where PostgreSQL and MySQL fail. rupa renders a scalar subquery on SQLite
  only when its shape proves at most one row (an aggregate without
  `GROUP BY`, a filter on the whole primary key, or `.limit(1)`), and
  refuses others with `SubqueryRefusal::ScalarRows`. See
  [Subqueries](Subqueries#a-scalar-subquery-of-several-rows).
- **Schema changes.** SQLite can't add or drop constraints on an existing
  table (`ConstraintAlteration`). An added column can't be `UNIQUE` (add an
  index instead) or `NOT NULL` without a default. Identity columns can't be
  added later. No hash, GIN or GiST indexes; no cross-schema references.
- **Upserts.** `on_constraint(..)` is refused (`ConstraintTarget`): name
  the conflict columns. `outcome()` works only with `do_nothing`. See
  [Writes](Writes#upserts).
- **Advisory locks** are not available; migrations use a claim row plus an
  authorizer instead.
