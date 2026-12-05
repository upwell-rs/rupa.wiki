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
- **A stream never opens a transaction on its own.**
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

A model with [`#[loaded]` fields](Read-Models#loaded-relations) can't be
streamed yet: running it fails with `ResultError::Load(LoadError::Streamed)`
before anything is sent. Read it with `.all()` or a [page](Pagination)
until streaming loaded models lands (M5 of #214).

## Streaming or buffering?

- Use `.all()` (or a page) for results that fit comfortably in memory and
  are needed whole: it holds the connection only for the statement.
- Stream exports, reports and batch jobs over many rows, and process each
  batch as it arrives. Keep the work per batch short: the connection, and
  on SQLite a read transaction, stays open while you iterate.
- Over MySQL, put a `limit` on streams you may abandon, since a dropped
  stream reads the rest of the result.

See [Performance](Performance) for measurements.
