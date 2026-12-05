# Driver: postgres (PostgreSQL, sync)

The synchronous PostgreSQL driver on the
[`postgres`](https://docs.rs/postgres) crate, pooled on r2d2. Use it in
CLIs, batch jobs and other sync programs.

Crate: `rupa-driver-postgres`. Facade path: `rupa::drivers::postgres_sync`.
PostgreSQL 15 or newer.

> **Not inside tokio.** The `postgres` crate drives its own runtime and
> panics inside tokio's ("Cannot start a runtime from within a runtime").
> In async code use [Driver-tokio-postgres](Driver-tokio-postgres) or
> [Driver-sqlx](Driver-sqlx).

The dialect, type mapping, capabilities, transaction rendering, parameter
limit and `PgPlanExt` are the same as the async driver's; see
[Driver-tokio-postgres](Driver-tokio-postgres). This page covers what
differs.

## Cargo features

```toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["postgres-sync", "tls-rustls"] }
```

| feature | what it gives |
|---|---|
| `postgres-sync` | this driver, sync mode and the r2d2 pool |
| `tls-rustls` | TLS on rustls, as the URL's `sslmode` asks |
| `decimal`, `migrations` | as for the async driver (`PgPlanExt` is re-exported here too) |
| `dynamic` | registers the driver as `postgres-sync` for `postgres:` and `postgresql:` URLs |

## Connecting

```rust
use rupa::DbConfig;
use rupa::drivers::postgres_sync::PgPool;

let pool = PgPool::connect(&DbConfig::new(&url).max_connections(2))?;
```

That line is from `examples/execution/src/postgres.rs`, which runs the
PostgreSQL-only features (secured transactions, advisory locks, cursor
batches) on this driver.

The options are `PostgresOptions` (`application_name`, `connect_timeout`,
`statement_cache_size`, default 256). To build the pool yourself:

```rust
use rupa::PoolConfig;
use rupa::drivers::postgres_sync::{PgManager, PgPool};

let config: postgres::Config = "host=db user=app dbname=app".parse()?;
let pool = PgPool::new(PgManager::new(config), &PoolConfig::default())?;
```

`PgManager::with_tls(config, tls)` takes another TLS connector, and
`.statement_cache_size(Some(n))` sets the cache. One connection:
`PgExecutor::new(postgres::Client)`.

**Selecting it at run time.** Both PostgreSQL drivers serve `postgres:`
URLs, and the registry prefers the async one. Name this one explicitly:

```toml
[database]
url = "postgres://app:secret@db/app"
driver = "postgres-sync"
```

## Transactions

`begin` returns a `PgTx`; `begin` on it opens a savepoint. Unlike the async
driver, a `PgTx` dropped without `commit` or `rollback` **rolls back
immediately**. If that rollback fails (the connection broke, say), the
executor is marked dirty and the rollback is retried before the next
statement.

Advisory locks are PostgreSQL's own, keyed by two `int4`s. A session-lock
release the server refused (inside an aborted transaction) stays owed and is
sent after that transaction's rollback. One whose answer was lost (the
connection failed) poisons the executor: every later statement fails with
`TxError::Poisoned`, and a pool discards it.

```rust
use rupa::lock::LockNamespace;
use rupa::sync::{Locking as _, Pool as _};

let key = LockNamespace::new("example").key("notes");
let conn = pool.get()?;
let tx = conn.begin()?;
let _held = tx.lock(key)?;         // until the transaction ends
tx.commit()?;
```

## Sharing

A `postgres::Client` runs one statement at a time through `&mut`, so the
executor holds it behind a mutex taken for each statement. One executor,
and a transaction on it, can be shared by reference; use `PgPool` when
several threads query concurrently.

## Streaming and busy

`PgExecutor` and `PgTx` are portals, read through a `PgCursor` that holds
the client's lock while it lives:

- **Batches inside a transaction** come from a server-side cursor
  (`DECLARE` once, `FETCH n` per batch). The cursor is closed after the
  last batch, or in `Drop` when the stream is dropped earlier.
- **Everything else** is read from the wire as it arrives and grouped on
  the client. Dropped early, the rest of the result is still sent, and the
  client discards it before the next statement's answer.
- While a cursor lives, the executor's other statements fail with
  `TxError::Busy` on any thread, without waiting.
- **A model with `#[loaded]` fields** streams through a server-side cursor
  in its read-only snapshot (a `REPEATABLE READ READ ONLY` transaction the
  cursor owns outside a transaction, rolled back when it is dropped) or in
  your transaction. The loads run between two `FETCH`es, one batch at a
  time. **With `snapshot(false)` outside a transaction, the rest of the
  base result is read into memory** before the first loads run, since the
  protocol answers one statement at a time. See
  [Streaming](Streaming#models-with-loaded-fields).

```rust
use std::num::NonZeroUsize;

const TWO: NonZeroUsize = NonZeroUsize::new(2).unwrap();

let tx = conn.begin()?;
for batch in select::<Note>().order_by(Note::ID.asc()).batches(TWO).execute(&tx) {
    let batch = batch?;            // one FETCH 2 each
}
tx.commit()?;
```

## Statements built once

As in the async driver: rendered SQL is cached by shape, prepared statements
by SQL text per connection, and repository statements built once are bound
per call with borrowed values.
