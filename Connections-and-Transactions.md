# Connections and Transactions

The API reference. Which tool prevents which race is in
[Guide: Transactions and Consistency](Guide-Transactions-and-Consistency).

## One abstraction: `Connection`

Everything a statement can run on is a `Connection`:

- a pool (`SqlitePool`, `PgPool`, `MySqlPool`, the sqlx pools)
- a single connection (`SqliteExecutor`, `PgExecutor`, …)
- a transaction or savepoint (`Tx`), and a row-level-security transaction
  (`SecureTx`)
- any `&`, `&mut`, `Box`, `Rc` or `Arc` of one of those

Queries and repositories accept all of them. You don't need a `_tx` variant
of any function.

```rust
let open = select::<User>().all().execute(&pool)?;          // sync engine
let open = select::<User>().all().execute(&tx).await?;      // async engine
```

The connection decides whether you `.await`. Sync engines complete
immediately (`Engine::Mode = Immediate`), async engines return a future
(`Awaited`). The query and the method name stay the same.

`execute` is the prelude trait `Execute`, so `use rupa::prelude::*` (or
`use rupa::Execute as _`) brings it into scope. Behind it, a buffered query
runs through the mode trait's `Executor::run`: on a concrete async executor
that is the executor's own future, not a boxed one, and a pool checks a
connection out once per query, so a `Paged` page and its fallback count, or
a model and its [`#[loaded]`](Read-Models#loaded-relations) statements,
run on the same connection. The erased `Database` still checks out once
per statement (#242). A streamed query returns the `Iterator` or `Stream`
itself.

## Pools

Use the driver's pool directly. It is statically typed, so every call is
monomorphized and doesn't go through a vtable:

```rust
let pool = PgPool::connect(&DbConfig::new("postgres://app@db/app")).await?;
let pool = SqlitePool::connect(&DbConfig::new("sqlite://data/app.db"))?;
```

Sync drivers pool with r2d2, async drivers with deadpool. A pool checkout
through a typed pool allocates nothing.

### Configuration

`DbConfig` is serde-friendly, so it can live in your configuration file:

```toml
[database]
url = "sqlite://data/app.db"   # the scheme picks the driver...
driver = "sqlite"              # ...or name it explicitly
busy_timeout = "2s"            # options of that driver, type-checked
journal_mode = "wal"

[database.pool]
max_size = 8
acquire_timeout = "5s"
```

### Choosing the database at run time (`dynamic`)

Applications that pick their database from configuration enable the
`dynamic` feature:

```rust
let db: rupa::Database = rupa::connect(&config.database).await?;
```

`Database` is a cheaply cloneable, type-erased pool. Everything a typed pool
does works through it, streaming included. It costs one box and one
virtual call per statement, about 0.25–0.6 µs (see
[Performance](Performance)). Sync drivers are served through `Blocking`. The
static path is the default; the erased path is opt-in.

## Transactions

```rust
// guard style
let tx = pool.begin()?;
insert::<Note>().value(&note).affected().execute(&tx)?;
tx.commit()?;                 // dropping without commit rolls back

// closure style: commits on Ok, rolls back on Err (or a panic, in sync mode)
pool.transaction(|tx| delete::<Note>().by_id(&id).affected().execute(tx))?;

// options
let tx = pool.begin_with(TxOptions::default().read_only()).await?;
let tx = pool.begin_with(TxOptions::default().isolation(IsolationLevel::Serializable)).await?;
```

- **Savepoints.** `begin()` on a transaction opens a savepoint. Nesting is
  tracked by depth.
- **One transaction per connection.** A second top-level `begin()` on the
  same connection fails with `TxError::AlreadyOpen`. It doesn't silently
  commit or join the first one.
- **Write intent.** `TxOptions::default().write()` (`TxAccess::Write`)
  declares that a transaction reads and then writes. SQLite begins it with
  `BEGIN IMMEDIATE`, so a concurrent writer waits within `busy_timeout`
  instead of failing with `SQLITE_BUSY` halfway through. A dialect that can't
  honor an access mode refuses it (`RenderError::UnsupportedTxAccess`)
  instead of starting an ordinary transaction.
- **Snapshot reads.** `TxOptions::default().snapshot()` (`TxAccess::Snapshot`)
  reads every statement from one snapshot, read-only: PostgreSQL begins it
  `ISOLATION LEVEL REPEATABLE READ READ ONLY`, MySQL sets `REPEATABLE READ`
  for that transaction and starts it `WITH CONSISTENT SNAPSHOT, READ ONLY`,
  SQLite uses a deferred `BEGIN`. A model with
  [`#[loaded]` fields](Read-Models#loaded-relations) opens one by itself
  when it runs outside a transaction, and runs in yours, unnested, when it
  runs inside one.

### Cancellation safety (async)

Async Rust can drop a future at any `.await`. RUPA treats an interrupted
transaction-control statement as **unknown state**, not as success or failure:

- A dropped async transaction can't roll back in `Drop`. It marks the
  connection, and the rollback is sent before the connection's next
  statement. Pools clean connections when they are returned.
- If a `BEGIN`, savepoint, `COMMIT` or `ROLLBACK` future is dropped
  mid-flight, nobody knows whether it took effect. The connection is
  **poisoned**: every later statement fails with `TxError::Poisoned`, and the
  pool discards it. A cancelled `COMMIT` is never retried.

This is deliberate. Guessing would let later statements run inside a
transaction nobody tracks.

## Advisory locks

For mutual exclusion across processes, on PostgreSQL and MySQL:

```rust
use rupa::lock::{LockKey, LockNamespace};

const JOBS: LockNamespace = LockNamespace::new("jobs");

let key = LockKey::new(JOBS, job_id);          // a namespace plus a value
tx.lock(key).await?;                           // held until the transaction ends
let got = tx.try_lock(key).await?;             // None if another session holds it
tx.lock_with_timeout(key, Duration::from_secs(2)).await?;

let guard = conn.lock_session(key).await?;     // released on unlock() or drop
```

- Keys are hashed with a stable, documented function (FNV-1a 64), so other
  services can compute the same lock.
- Transaction-scoped locks follow savepoints. MySQL, which only has session
  locks, gets this emulated.
- A timeout that runs out is `TxError::LockTimeout` on every engine.
- SQLite has no named locks and refuses them with a typed `Unsupported`
  error before any IO. (`BEGIN IMMEDIATE` already serializes its writers.)

## Row-level security (PostgreSQL)

`begin_with_security` opens a transaction with transaction-local, bound
settings and an optional role, so PostgreSQL RLS policies see the tenant:

```rust
let ctx = SecurityContext::new()
    .set("tenant_id", tenant.to_string())
    .role("app_user");

let tx = pool.begin_with_security(TxOptions::default(), ctx).await?;
let docs = DocsRepo::new(&tx).visible().await?;    // repositories run unchanged
tx.commit().await?;
```

It only compiles for dialects with native RLS (`Supports<caps::NativeRls>`).
RUPA does not approximate RLS on MySQL or SQLite, because a security
feature that silently doesn't apply is worse than none.

## Streams occupy a connection

A [streamed query](Streaming) holds a connection until it is
dropped:

- **On a connection or transaction**, it borrows that connection. While it
  is open, a statement on the same connection that the driver can't run
  beside it fails at once with `TxError::Busy` (today every driver refuses
  them all; backends that can interleave them may allow them later). Failing fast avoids a deadlock: a statement waiting for a
  stream that its own task holds.
- **On a pool**, it checks a connection out on its first read and returns it
  when dropped. It is never `Busy`, because the pool's other statements use
  other connections. Open streams count against the pool's size like any
  other checkout, so many long-lived streams can exhaust it.
- **On `Database`**, it streams through the pool or connection it erases.
- **On `Database::single(..)`**, a single connection shared between tasks,
  the stream holds the connection, and a statement or `begin` from another
  task waits until the stream is dropped, as it waits for an open
  transaction. That is how a pool of one connection behaves too. Don't run a
  statement on it from the task that holds the stream open: that statement
  waits forever.
