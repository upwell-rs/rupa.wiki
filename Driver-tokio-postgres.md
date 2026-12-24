# Driver: tokio-postgres (PostgreSQL, async)

The async PostgreSQL driver on
[`tokio-postgres`](https://docs.rs/tokio-postgres), pooled on deadpool. It
is the recommended driver for PostgreSQL in async code: statements are
pipelined, each connection keeps a server-side prepared-statement cache,
and batches inside a transaction stream from a server-side cursor.

Crate: `rupa-driver-tokio-postgres`. Facade path: `rupa::drivers::postgres`.
PostgreSQL 15 or newer. Needs a tokio runtime.

For a sync program use [Driver-postgres](Driver-postgres); if you already
use sqlx, see [Driver-sqlx](Driver-sqlx). PostgreSQL behaves the same on all
three: they share the dialect, the type mapping and the conformance suite.

## Cargo features

```toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["postgres", "tls-rustls"] }
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

| feature | what it gives |
|---|---|
| `postgres` | this driver, async mode and the deadpool pool |
| `tls-rustls` | TLS on rustls (ring, Mozilla's root certificates) |
| `decimal` | `Decimal<P, S>` as `NUMERIC(P, S)` |
| `migrations` | the migration session, plus `PgPlanExt` and the operator classes |
| `dynamic` | registers the driver as `postgres` for `postgres:` and `postgresql:` URLs |

## Connecting

A pool, from a URL:

```rust
use rupa::DbConfig;
use rupa::drivers::postgres::PgPool;

let pool = PgPool::connect(&DbConfig::new("postgres://app:secret@db:5432/app")).await?;
```

The URL is anything `tokio_postgres::Config` parses:
`postgres://user:password@host:5432/db?application_name=app`, or the
key-value form. `PgPool::connect` opens the first connection, so bad
credentials fail there. Connection futures are spawned on the current tokio
runtime, so the pool must be used inside one.

| `PostgresOptions` | default | effect |
|---|---|---|
| `application_name` | the URL's | reported in `pg_stat_activity` |
| `connect_timeout` | the URL's | how long opening one connection may take |
| `statement_cache_size` | 256 | server-side prepared statements per connection; `0` prepares every query anew |

```toml
[database]
url = "postgres://app:secret@db:5432/app?sslmode=require"
application_name = "billing"

[database.pool]
max_size = 16
acquire_timeout = "5s"
```

Build the pool yourself for another TLS setup, or wrap a deadpool pool you
already have:

```rust
use rupa::PoolConfig;
use rupa::drivers::postgres::{PgManager, PgPool};

let config: tokio_postgres::Config = "host=db user=app dbname=app".parse()?;
let manager = PgManager::new(config).statement_cache_size(Some(512));
let pool = PgPool::new(manager, &PoolConfig::default()).await?;
```

`PgManager::with_tls(config, tls)` takes any `tokio_postgres` TLS
connector; `PgPool::from_deadpool` and `pool.deadpool()` convert to and from
a `deadpool` pool.

One connection, outside a pool:

```rust
use rupa::drivers::postgres::PgExecutor;

let (client, connection) = tokio_postgres::connect(url, tokio_postgres::NoTls).await?;
tokio::spawn(connection);
let db = PgExecutor::new(client);
```

**TLS.** With `tls-rustls`, `PgPool::connect` and the registry negotiate TLS
as the URL's `sslmode` asks (`prefer`, the default, tries it; `require`
insists). Without the feature, no TLS is used.

## Type mapping

Values are bound with their own PostgreSQL types and the server infers the
parameter types; integers are narrowed or widened to the inferred width when
the value fits, so an `i64` can be compared with an `integer` column.
Integer columns are read at any width.

| Rust type | column type (migrations) |
|---|---|
| `bool` | `BOOLEAN` |
| `i16` / `i32` / `i64` | `SMALLINT` / `INTEGER` / `BIGINT` |
| `f32` / `f64` | `REAL` / `DOUBLE PRECISION` |
| `String` / `VarChar<N>` | `TEXT` / `VARCHAR(N)` |
| `Vec<u8>`, `Bytes` / `VarBinary<N>` / `[u8; N]` | `BYTEA` (bounded and fixed ones with an `octet_length` `CHECK`) |
| `Uuid` | `UUID` |
| `NaiveDate` / `NaiveTime` | `DATE` / `TIME` |
| `NaiveDateTime` / `DateTime<Utc>` | `TIMESTAMP` / `TIMESTAMPTZ` |
| JSON (`Json<T>`, or `#[column(json)]`) | `JSONB` |
| `Decimal<P, S>` (`decimal`) | `NUMERIC(P, S)` |
| an `EnumValue` enum | its enum type, or `TEXT` without a `name` |
| a `Composite` struct | its composite type |
| `Vec<T>` | an array of `T`'s type |
| `EnumSet<E>` (`enumset`) | `BIT(64)` |

## Semantics and capabilities

PostgreSQL is the reference: the other drivers reproduce its results.
Capabilities: `Ilike`, `JsonPath`, `JsonContainment`, `Returning`,
`Savepoints`, `NativeRls`, `ReadOnlyTransactions`, `AdvisoryLocks`. So
[`ilike`](DSL-Functions#ilike) renders `ILIKE`,
[`json_contains`](DSL-Functions#json_contains) renders `@>`, and
`RETURNING` works on inserts and upserts.

## Transactions

`begin` returns a `PgTx`, itself an executor; `begin` on a `PgTx` opens a
savepoint.

| `TxOptions` | PostgreSQL |
|---|---|
| default | `BEGIN` |
| `.isolation(level)` | `BEGIN ISOLATION LEVEL …` |
| `.read_only()` | `BEGIN READ ONLY` |
| `.write()` | `BEGIN` (rows are locked as statements touch them) |
| `.snapshot()` | `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY`; a given level wins |

A model with [`#[loaded]`](Read-Models#loaded-relations) fields runs all of
its statements in one snapshot transaction on one connection when none is
open.

**Dropped transactions.** Rust has no async `Drop`, so a `PgTx` dropped
without `commit` or `rollback` can't roll back on the spot. It marks the
executor dirty, and the rollback is sent before the connection's next
statement. The pool closes a connection returned with its transaction still
open (or owing an advisory-lock release), so its row locks, snapshot and
advisory locks end with the session instead of waiting idle in the pool.

**Row-level security.** `begin_with_security(options, context)` opens a
transaction with a `SecurityContext` applied (`set_config`, `SET LOCAL
ROLE`) in one step. It compiles only for dialects with native row-level
security, which today means PostgreSQL. See
[Connections and Transactions](Connections-and-Transactions).

**Advisory locks** are PostgreSQL's own, keyed by two `int4`s. A dropped
session lock guard is released before the next statement, after any owed
rollback.

## Streaming and busy

`PgExecutor` and `PgTx` are portals, read through a `PgCursor`:

- **Batches inside a transaction** (`batches(n)`, `batched::<N>()` on a
  `select`) come from a server-side cursor: `DECLARE` once, `FETCH n` per
  batch, so only one batch is held at a time. A stream dropped before its
  last batch can't await the `CLOSE`; the executor owes it and sends it
  before its next statement (a commit or rollback closes the cursor too).
- **Everything else** (one-row items, and anything outside a transaction)
  is read from the wire as it arrives and grouped into batches on the
  client. rupa never opens a cursor, or a `WITH HOLD` cursor, outside a
  transaction. Dropped early, the rest of the result is still sent; the
  connection task discards it.
- While a stream lives, the executor's other statements fail with
  `TxError::Busy` without waiting. Statements that passed their busy check
  before it opened finish first, so pipelining is kept.

A pool checks out a connection per stream.

A model with `#[loaded]` fields streams through a server-side cursor in its
read-only snapshot (`REPEATABLE READ READ ONLY`, outside a transaction) or
in the caller's transaction, one batch at a time: the loads run between two
`FETCH`es. **With `snapshot(false)` outside a transaction, the rest of the
base result is read into memory** before the first loads run, because the
protocol answers one statement at a time. The snapshot is begun on the
first poll and committed after the last row; for a stream dropped
earlier, the executor owes the rollback. See
[Streaming](Streaming#models-with-loaded-fields).

## Statements built once

- Rendered SQL is cached by statement shape, process-wide.
- Prepared statements are cached by SQL text per connection (256 by
  default, an LRU; `with_statement_cache_size` or `statement_cache_size`
  changes it). A cached query costs one round trip instead of two. A
  statement whose execution failed is evicted, since it may be stale.
- Repository statements built once are bound per call with borrowed values:
  text, bytes and JSON are written from the caller's own. See
  [Performance](Performance#statements-built-once).

## Parameter limits

PostgreSQL allows 65 535 parameters per statement. `#[loaded]` children are
chunked under that limit. A multi-row insert is one statement, so keep rows
× columns below it.

## Dialect features: `PgPlanExt`

PostgreSQL-only migration steps come from a trait the PostgreSQL drivers
export with `migrations`, so the portable `Plan` never grows a variant that
only one engine understands:

```rust
use rupa::drivers::postgres::{BtreeGist, Extension, JsonbPathOps, PgPlanExt, TrgmOps};
use rupa::migrate::schema::{Gin, Gist, IndexKind};

Plan::new()
    .create_extension(Extension::PG_TRGM)
    .create_extension(Extension::BTREE_GIST)
    .create_table(Table::of::<Article>())
    // CREATE INDEX .. USING gin ("title" "gin_trgm_ops")
    .create_index(Gin::on_with("articles_title_trgm", TrgmOps, Article::TITLE))
    // CREATE INDEX .. USING gist ("rank")
    .create_index(Gist::on_with("articles_rank_gist", BtreeGist, Article::RANK))
    // CREATE INDEX .. USING gin ("doc" "jsonb_path_ops")
    .create_index(Gin::on_with("articles_doc_path", JsonbPathOps, Article::DOC))
```

Every other engine refuses such a plan before anything runs
(`ValidationError::Native`). A migration crate that doesn't depend on a
driver gets the same trait from the `migrations-postgres` feature.

## Quirks

- `ORDER BY … NULLS LAST` and `LIKE` work as written; `LIKE` is
  case-sensitive.
- A sum past `i64` is computed as `NUMERIC` and cast back to `bigint`, so it
  fails with an out-of-range error instead of wrapping. See
  [Aggregates and Grouping](Aggregates-and-Grouping#sums-past-i64).
- A `CHECK` on a bounded byte column uses `octet_length`.
