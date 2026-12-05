# Streaming

`.all()` buffers the whole result in a `Vec`. To read rows as they arrive,
build a streamed query and run it with the same `.execute`:

```rust
let q = select::<Event>().order_by(Event::ID.asc()).streamed();   // one row per item
let q = select::<Event>().batches(NonZeroUsize::new(500).unwrap()); // Vec<Event> per item
let q = select::<Event>().batched::<64>();                         // Batch<64, Event> per item

// sync: an Iterator
for event in q.execute(&tx) { handle(event?); }

// async: a Stream
let mut rows = q.execute(&tx);
while let Some(event) = rows.next().await { handle(event?); }
```

`execute` stays the one entry point: on a sync connection a streamed query
returns an `impl Iterator`, on an async one an `impl Stream`.

## What to expect

- **Errors are items.** A failure while opening, reading or decoding arrives
  as the last item, as an `Err`, and keeps the driver's typed error.
- **A stream holds one connection.** On a connection or transaction it
  borrows that connection. While the stream is open, a statement on the
  same connection fails at once with `TxError::Busy` rather than
  deadlocking. Today every driver refuses them all; where the backend can
  interleave them (a PostgreSQL cursor inside a transaction, SQLite), a
  later release may run them. Dropping the stream frees the connection.
- **Pools stream too.** On a pool, the stream checks a connection out on
  its first read and holds it until it is dropped, so it is never `Busy`:
  the pool's other statements use other connections. Many open streams can
  exhaust the pool, as any other long checkout would. The erased
  `Database`, `BoxExecutor` and `Database::single` stream the same way.
- **A stream never opens a transaction on its own,** except the read-only
  snapshot a [model with `#[loaded]` fields](#models-with-loaded-fields)
  streams in, outside a transaction.
- **Batch sizes** bound how many rows are decoded and held at once.
  `batches(n)` takes a `NonZeroUsize` at run time; `batched::<N>()` fixes
  it at compile time and yields a `Batch<N, T>`.

## Per driver

| driver | how rows are read | a stream dropped early |
|---|---|---|
| [tokio-postgres](Driver-tokio-postgres), [postgres](Driver-postgres) | batches inside a transaction: a server-side cursor (`DECLARE … NO SCROLL CURSOR`, `FETCH n`); otherwise from the wire as they arrive | the cursor is closed (async: owed and sent before the next statement); outside a cursor the rest is still sent and discarded |
| [sqlx](Driver-sqlx) PostgreSQL | as above for batches in a transaction; otherwise as sqlx reads them | as above |
| [mysql](Driver-mysql), sqlx MySQL | from the wire, a row at a time; the server sends the whole result | the rest is **drained** before the connection is released |
| [rusqlite](Driver-rusqlite), sqlx SQLite | the statement is stepped one row at a time, at most one row ahead | the statement is reset at once |
| [memory](Driver-memory) | the result is evaluated in full when it opens, then decoded as read | nothing to drain |

On SQLite, an open stream outside a transaction is a read transaction of
its own: in rollback-journal mode writers on other connections wait for it.

## `#[query]` functions and repositories

A declared query or repository method whose return type is
`impl Iterator<Item = ..>` (sync) or `impl Stream<Item = ..>` (async)
streams the same way:

```rust
#[query(filter = done == $done, order_by = id)]
fn open_tasks(done: bool) -> impl Iterator<Item = Task>;   // `impl Stream` when async

#[repository]
pub trait Events: Send + Sync {
    #[query(order_by = id, batches = $size)]
    fn in_batches(&self, size: NonZeroUsize) -> impl Stream<Item = Result<Vec<Event>, DatabaseError>>;
}
```

See [Repositories → Streaming methods](Repositories#streaming-methods) for
the two forms (a stream at once, or a `Result` of a stream after the
statement has run).

## Models with `#[loaded]` fields

A model with [`#[loaded]` fields](Read-Models#loaded-relations) streams like
any other row type. Rows, `batches(n)`, `batched::<N>()`, sync and async all
work, and so do streamed `#[query]` functions and repository methods,
through `&dyn` and `repo.tx(&tx)` included:

```rust
// Author has `#[loaded] latest: Vec<PostView>` and `#[loaded] profile: Option<Profile>`
let authors = select::<Author>().order_by(|a| a.id.asc()).streamed();

for author in authors.execute(&db) {
    let author = author?;          // its posts and profile are already attached
}

#[repository]
pub trait AuthorRows {
    #[query(order_by = id, batches = $size)]
    fn in_batches(&self, size: NonZeroUsize)
        -> impl Iterator<Item = Result<Vec<Author>, DatabaseError>>;
}

let repo: &dyn AuthorRows = &AuthorRowsRepo::new(&db);
let tx = db.begin()?;
for batch in repo.tx(&tx).in_batches(NonZeroUsize::new(2).unwrap()) {
    let batch = batch?;            // two authors, every level loaded
}
tx.rollback()?;
```

**How it runs.** The stream reads a batch of base rows: its batch size, or
**256 rows** for `streamed()`. It then runs the statements that load the
batch's `#[loaded]` fields (one per level, as `.all()` does) on the **same
connection**, beside its open result. It yields the batch only once every
level is attached. Then it reads the next batch, and so on.

**One snapshot.** Outside a transaction the stream owns a read-only
snapshot, so the base rows and every load see the database as of one moment.
It is the same snapshot `.all()` opens for these models (see
[Read Models](Read-Models#loaded-relations)), held until the stream ends or
is dropped. Inside a transaction everything runs in your transaction.
`.snapshot(false)` (or `#[model(snapshot = false)]` /
`#[query(snapshot = false)]`) keeps the one connection without a snapshot:
each load then sees what was committed before it ran.

### Memory: some backends read the rest of the base result first

To run a load statement, the connection must answer it. Not every backend
can pause a result to answer another statement. Where it can't, the stream
reads **every remaining base row into memory** before the first batch's
loads run, then serves the rows from there. The children are still loaded
a batch at a time, but memory grows with the whole base result, as if you
had called `.all()` on the base rows:

| backend | base rows of a loaded stream |
|---|---|
| [rusqlite](Driver-rusqlite) | stepped beside the loads, one batch at a time |
| PostgreSQL ([postgres](Driver-postgres), [tokio-postgres](Driver-tokio-postgres), [sqlx](Driver-sqlx)) in the snapshot (the default) or in a transaction | a server-side cursor (`DECLARE`, then one `FETCH` per batch), one batch at a time |
| PostgreSQL with `snapshot(false)`, outside a transaction | **the rest of the result is read into memory first** |
| MySQL ([mysql](Driver-mysql), sqlx MySQL) | **the rest of the result is read into memory first** |
| SQLite on [sqlx](Driver-sqlx) | **the rest of the result is read into memory first** |
| [memory](Driver-memory) | already in memory: the backend evaluates every result in full |

A stream of rows **without** `#[loaded]` fields isn't affected; it reads as
the [per-driver table](#per-driver) above says.

To stream a large loaded result with bounded memory:

- on PostgreSQL, keep the snapshot (the default) or stream inside a
  transaction;
- on MySQL and sqlx SQLite, read it a page at a time with a
  [cursor page](Pagination) (`after`) instead of streaming it;
- or stream the base model without `#[loaded]` fields and load what you
  need per batch yourself.

### Errors

Errors stay items: a failed load ends the stream with an `Err` item, and
the batch it interrupted isn't yielded. Every driver rupa ships runs loads
beside its rows. A third-party driver whose cursor can't
(`RowCursor::run_beside` left at its default) fails the stream with
`ResultError::Load(LoadError::Beside)` as its one item; read such rows with
`.all()` there.

### For driver authors

A loaded stream needs three things from a driver, all with defaults that
keep an older driver compiling:

- `RowCursor::run_beside` (async: `AsyncRowCursor::poll_beside`) runs a
  statement on the cursor's connection while its result is open. The
  default answers "can't", which is `LoadError::Beside`.
- `AsyncRowCursor::poll_end` finishes what the cursor owes once its rows
  are read, such as the snapshot's `COMMIT`.
- `Portal::snapshot_cursor` opens a cursor that owns a read-only snapshot
  outside a transaction. It defaults to `cursor`, which is right inside a
  transaction. `rupa::sync::begin_snapshot` and `rupa::asynchronous::Snapshot`
  help a connection implement it.

`DynPortal` has no default: it gained the required method
`snapshot_cursor_dyn` (a breaking change in #260).

## Streaming or buffering?

- Use `.all()` (or a page) for results that fit comfortably in memory and
  are needed whole: it holds the connection only for the statement.
- Stream exports, reports and batch jobs over many rows, and process each
  batch as it arrives. Keep the work per batch short: the connection, and
  on SQLite a read transaction, stays open while you iterate.
- Over MySQL, put a `limit` on streams you may abandon, since a dropped
  stream reads the rest of the result.

See [Performance](Performance) for measurements.
