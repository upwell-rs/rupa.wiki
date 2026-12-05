# Guide: Transactions and Consistency

Most data bugs under load are not wrong queries but right queries that
interleave: two requests read the same row, both decide, both write, and
one write is lost. This guide shows which tool prevents which race, from
the cheapest (one statement) to the heaviest (serializable transactions
with retries). The API reference is
[Connections and Transactions](Connections-and-Transactions).

## What runs atomically without a transaction

- **Every statement.** Outside a transaction each statement commits on its
  own, and a single statement is atomic: an `UPDATE` matching ten rows
  changes all ten or none.
- **Every repository method.** A `#[query]` method is one statement, with
  one exception that is still consistent: a [read model](Read-Models) with
  `#[loaded]` fields reads its rows and their relations in one read-only
  snapshot transaction, on one connection, when no transaction is open.
- **A `Paged` page and its total.** The total is a window column of the same
  statement, so it counts the rows of the same snapshot.
- **An upsert.** One statement, atomic at every isolation level.

So the first question is always: **can this be one statement?**

## 1. Prefer one statement

Read-then-write in application code is the classic lost update:

```rust
// Wrong: two requests both read n = 5 and both write 6.
let c = get::<Counter>(&id).execute(&db)?.unwrap();
update::<Counter>().set(Counter::N, &(c.n + 1)).filter(Counter::ID.eq(id)).affected().execute(&db)?;
```

Let the database compute the new value in the statement instead. rupa's
expressions have no arithmetic operators, so an increment is a line of
[raw SQL](Raw-SQL), still with bound values:

```rust
raw().sql("UPDATE counters SET n = n + 1 WHERE id = ").bind(id).affected().execute(&db)?;
```

(A [DSL function](DSL-Functions#writing-your-own) lowering to
`Expr::raw_op("+", a, b)` can make it typed, for use in `set_expr`.)

**Insert or update: use an upsert.** "Select, then insert or update" lets
two writers both see nothing and both insert, so one fails on the unique
key. An upsert decides in one statement:

```rust
insert::<Setting>()
    .value(&row)
    .on_conflict((Setting::STACK, Setting::KEY))
    .do_update((Setting::VALUE, Setting::UPDATED_AT))
    .affected()
    .execute(&db)?;
```

rupa's conformance suite runs concurrent upserts on PostgreSQL and MySQL to
show no write is lost and no duplicate-key error escapes. See
[Writes → Upserts](Writes#upserts) for what each backend reports.

**Move a row only if it is still in the state you saw: a conditional
update.** Put the condition in the `WHERE` clause and check the count:

```rust
#[derive(Updatable)]
#[updatable(entity = Doc)]
struct DocEdit {
    body: Option<String>,
    version: Option<i64>,
}

let edit = DocEdit { body: Some(new_body), version: Some(seen.version + 1) };
let matched = update::<Doc>()
    .apply(&edit)
    .filter(Doc::ID.eq(seen.id).and(Doc::VERSION.eq(seen.version)))
    .affected()
    .execute(&db)?;

if matched == 0 {
    return Err(EditError::ChangedMeanwhile);   // someone else saved first
}
```

This is optimistic concurrency: no lock is held while the user edits, and
the second writer is told instead of silently overwriting. An update counts
matched rows on every backend, MySQL included, so `0` always means the
condition failed.

## 2. Group writes that must all happen

When several statements must succeed or fail together, run them in a
transaction:

```rust
let tx = pool.begin()?;
let note = notes.tx(&tx).create(&new_note)?;
insert::<Tag>().values(&tags_for(note.id)).affected().execute(&tx)?;
tx.commit()?;                       // dropped without commit, it rolls back
```

Or as a closure, which commits on `Ok` and rolls back on `Err` (and on a
panic, in sync code):

```rust
pool.transaction(|tx| {
    delete::<Tag>().filter(Tag::NOTE_ID.eq(id)).affected().execute(tx)?;
    delete::<Note>().by_id(&id).affected().execute(tx)
})?;
```

- **Every query and repository runs on a transaction** as on a pool:
  `.execute(&tx)`, `NotesRepo::new(&tx)`, `repo.tx(&tx)` for an injected
  `Arc<dyn Trait>`, or `repo.open_tx(None)` to open one from a concrete
  repository.
- **Nesting is savepoints.** `begin()` on a transaction opens a savepoint;
  rolling it back undoes only its work.
- **One transaction per connection.** A second top-level `begin()` on the
  same connection fails with `TxError::AlreadyOpen` rather than joining or
  committing the first.
- **Async cancellation is not guessed.** A dropped async transaction is
  rolled back before the connection's next statement. A `COMMIT` future
  dropped mid-flight poisons the connection (`TxError::Poisoned`), since
  nobody knows whether it committed; a cancelled commit is never retried.

A transaction does not by itself prevent the lost update of section 1: at
the default isolation level two transactions can still both read 5 and
both write 6. That needs one of the next two sections.

## 3. Read, decide, write: isolation and retries

When a decision needs a read (is the balance enough? is the slot free?) and
the write depends on it, ask the database to detect interference with
`Serializable`, and retry the losers:

```rust
use rupa::IsolationLevel;
use rupa::drivers::postgres::PgPool;
use rupa::prelude::*;

async fn transfer(pool: &PgPool, from: i64, to: i64, cents: i64) -> Result<(), TransferError> {
    let options = TxOptions::default().isolation(IsolationLevel::Serializable);
    let mut attempt = 0;
    loop {
        attempt += 1;
        match try_transfer(pool, options, from, to, cents).await {
            Err(TransferError::Database(e)) if e.is_retryable() && attempt < 3 => continue,
            done => return done,
        }
    }
}

async fn try_transfer(
    pool: &PgPool,
    options: TxOptions,
    from: i64,
    to: i64,
    cents: i64,
) -> Result<(), TransferError> {
    let tx = pool.begin_with(options).await.map_err(DatabaseError::from)?;
    let source = get::<Account>(&from).execute(&tx).await.map_err(DatabaseError::from)?;
    if source.map_or(true, |a| a.balance < cents) {
        return Err(TransferError::Insufficient);   // dropped: rolls back
    }
    raw().sql("UPDATE accounts SET balance = balance - ").bind(cents)
        .sql(" WHERE id = ").bind(from)
        .affected().execute(&tx).await.map_err(DatabaseError::from)?;
    raw().sql("UPDATE accounts SET balance = balance + ").bind(cents)
        .sql(" WHERE id = ").bind(to)
        .affected().execute(&tx).await.map_err(DatabaseError::from)?;
    tx.commit().await.map_err(DatabaseError::from)?;
    Ok(())
}
```

`TransferError` is your own error with `Insufficient` and a
`Database(#[from] DatabaseError)` variant.

- **`is_retryable()`** is true exactly for `ErrorKind::Conflict`: a
  deadlock or a serialization failure, which the database already rolled
  back. Retry the whole transaction, from its first read. Constraint
  violations and timeouts are not retryable: running the same work again
  fails the same way.
- **Retry the commit too.** PostgreSQL can report a serialization failure
  at `COMMIT`; the loop above covers it, because the commit is inside the
  attempt.
- **Bound the retries**, and keep the transaction short: every statement in
  it widens the window for a conflict.

What each backend does with the level:

| backend | default level | `Serializable` |
|---|---|---|
| PostgreSQL | `READ COMMITTED` | true serializability (SSI); losers fail with a serialization failure |
| MySQL (InnoDB) | `REPEATABLE READ` | plain reads take shared locks; conflicts surface as deadlocks (1213, retryable) or lock-wait timeouts (not retryable) |
| SQLite | always serializable | every level is accepted: there is one writer at a time |

## 4. SQLite: declare write intent

SQLite allows one writer at a time. A plain `BEGIN` takes the write lock at
the first write; if the transaction has already read and another connection
holds the lock by then, that write fails with `SQLITE_BUSY` at once,
without waiting. Begin a transaction that reads before it writes with write
intent:

```rust
let tx = pool.begin_with(TxOptions::default().write())?;   // BEGIN IMMEDIATE
```

`BEGIN IMMEDIATE` takes the lock up front, and a concurrent writer waits
within `busy_timeout` (5 s by default) instead of failing halfway through.
PostgreSQL and MySQL lock rows as statements touch them, so they begin a
`write()` transaction like any other. Use WAL mode
(`journal_mode = "wal"`) so readers don't wait for the writer. See
[Driver: rusqlite](Driver-rusqlite#transactions).

## 5. Consistent reads

A report that runs several queries should see one state of the database:

```rust
let tx = pool.begin_with(TxOptions::default().snapshot()).await?;
let open = select::<Order>().filter(Order::OPEN.eq(true)).count().execute(&tx).await?;
let lines = select::<Line>().count().execute(&tx).await?;
tx.commit().await?;
```

`snapshot()` reads every statement from one snapshot, read-only:
PostgreSQL `REPEATABLE READ READ ONLY`, MySQL `WITH CONSISTENT SNAPSHOT,
READ ONLY`, SQLite a deferred `BEGIN`. `read_only()` alone only forbids
writes; it doesn't fix the snapshot on PostgreSQL's default level. SQLite
refuses `read_only()` (`UnsupportedCapability`) rather than pretending.

Models with `#[loaded]` fields take a snapshot by themselves, and run in
yours, unnested, inside a transaction.

## 6. Mutual exclusion across processes: advisory locks

Some work must not run twice at once even though it doesn't conflict on any
row: a nightly job, an external API call per tenant. Take a named lock:

```rust
use rupa::lock::{LockKey, LockNamespace};

const JOBS: LockNamespace = LockNamespace::new("jobs");

let tx = pool.begin().await?;
match tx.try_lock(LockKey::new(JOBS, job_id)).await? {
    Some(_) => run_job(&tx).await?,      // held until the transaction ends
    None => return Ok(()),               // another instance is on it
}
tx.commit().await?;
```

PostgreSQL uses advisory locks and MySQL named locks; keys are hashed with a
stable function (FNV-1a 64), so other services can compute the same lock.
SQLite has none and refuses them before any IO. Session-scoped locks
(`conn.lock_session(key)`) outlive transactions and are released on drop.

## 7. Row-level security is a transaction too

On PostgreSQL, `begin_with_security(options, SecurityContext)` opens a
transaction with transaction-local settings and a role, so RLS policies see
the tenant, and repositories run unchanged inside it. See
[Connections and Transactions](Connections-and-Transactions#row-level-security-postgresql).

## Pitfalls

- **Holding a transaction across slow work.** Don't call external services
  or wait for a user while a transaction is open: it holds locks (and on
  SQLite, the write lock) the whole time.
- **A stream inside a transaction occupies it.** While a streamed query is
  open on a transaction, other statements on it fail at once with
  `TxError::Busy`. Collect, or finish the stream, first. See
  [Streaming](Streaming).
- **MySQL DDL commits implicitly.** Don't mix schema changes into data
  transactions; on MySQL rupa's migration engine runs only
  non-transactional migrations for this reason.
- **Updates and deletes without a filter touch every row.** A filter built
  conditionally that ends up empty updates the whole table. See
  [Writes](Writes#results).

## Which tool

| situation | use |
|---|---|
| a counter, a balance change | one `UPDATE` computing from the current value |
| insert if absent, else update | an upsert |
| save an edit only if nobody else did | a conditional update on a version column |
| several writes that must all happen | a transaction |
| decide from a read, then write | `Serializable` and a retry loop (SQLite: `write()`) |
| several reads that must agree | `TxOptions::default().snapshot()` |
| one runner at a time across instances | an advisory lock |
