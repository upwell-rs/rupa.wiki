# Guide: Performance

rupa's own work per query is a microsecond or two; a PostgreSQL round trip
is hundreds. So the performance of an application on rupa is mostly the
performance of its SQL: how many statements a request sends, and whether
each one can use an index. This guide is a checklist in that order: round
trips first, then plans, then rupa's own costs. [Performance](Performance)
has the measurements and the internals.

## 1. Know what you send

A query is a value; render it to see exactly what a dialect gets:

```rust
let q = select::<Note>().filter(Note::ARCHIVED.eq(false)).order_by(Note::ID.desc()).limit(20).all();
let rendered = rupa::sql::render_query(&q, &rupa::Postgres)?;
println!("{}", rendered.sql);    // run EXPLAIN ANALYZE on this in psql
```

Values are bound parameters (`rendered.params`), never spliced, so the
text is the same for every call and the database can cache its plan.

## 2. Fewer round trips

Each statement on a networked database costs a round trip. Look for the
places where a request sends more than it needs to:

| instead of | use | saves |
|---|---|---|
| a query per parent to load its children (N+1) | a [read model](Read-Models) with `#[loaded]` fields: one `WHERE fk IN (..)` per field, chunked under the parameter limit | N − 1 statements |
| a row, then its parent in a second query | a joined field in a read model, or a [join](Joins) | one statement |
| `SELECT COUNT(*)` beside a page | `paged()`: the total is `COUNT(*) OVER ()` in the same statement | one statement (except past the end) |
| inserting rows one by one | `insert().values(&rows)` or `#[query(insert)]` with `&[T]`: one multi-row statement | N − 1 statements |
| a select, then insert or update | an [upsert](Writes#upserts) | one statement, and the race |
| an insert, then a select for the generated id | `returning_one()` / `#[query(insert, returning)]` (not on MySQL) | one statement |
| reading a whole row to change one column | `update().set(..)` or a patch, filtered | the read |
| `exists` by fetching rows | `.exists()` or a `bool` result: `EXISTS`, ordering and limits dropped | the rows |

Multi-row writes are one statement, so rows × columns must stay under the
dialect's parameter limit (65 535 on PostgreSQL and MySQL, 32 766 on
SQLite); split very large batches yourself.

## 3. Plans the database can run fast

rupa never adds an index for you: indexes come from your migrations.
Index the columns you filter, join and sort by, in the order of the
`order_by`. Some rupa-specific points:

- **Deep pages: keyset, not offset.** `OFFSET 100000` reads and discards
  100 000 rows. A [cursor page](Pagination#cursor-pages) starts after the
  last row's sort keys, so page 5 000 costs what page 1 does, given an index
  on the sort keys.
- **Case-insensitive search.** `dsl::ilike` is `ILIKE` on PostgreSQL but
  `LOWER(a) LIKE LOWER(b)` on MySQL and SQLite, which a plain index on `a`
  can't serve. For an exact case-insensitive match, filter on
  `dsl::lower(col) == $value` and index that expression:

  ```rust
  use rupa::dsl_std::lower;
  use rupa::migrate::schema::{BTree, IndexKind};

  Plan::new().create_index(BTree::on_expr("accounts_email_lower", lower(Account::EMAIL)).unique())
  ```

  `lower` of a `VarChar<N>` column keeps its length, so MySQL can index it.
- **JSON.** On PostgreSQL, `json_contains` (`@>`) and `json_has_key` use a
  GIN index on the column (`Gin::on(..)`, or `jsonb_path_ops` through
  `Gin::on_with(..)` for containment only). A JSON path comparison
  (`prefs.theme == $t`) needs an expression index on that path.
- **Partial indexes** (`.filter(..)` on an index) suit a filter every query
  of a screen shares, like `archived == false`.
- **An update or delete filters like a select.** Without a filter it
  touches every row, and with one it needs an index as a select would.

See [Migrations](Migrations) and the
[index reference](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations.md#index-kinds).

## 4. Large results: stream them

`.all()` holds every row in memory before you see the first. For exports
and batch jobs, [stream](Streaming) instead: `.batches(n)` decodes and
holds at most `n` rows at a time, and on PostgreSQL inside a transaction it
reads through a server-side cursor.

- A stream holds its connection until it is dropped; keep the work per
  batch short.
- On MySQL a stream dropped early still reads the rest of the result, so
  put a `limit` on streams you may abandon.
- A model with `#[loaded]` fields streams too, each batch loaded before it
  is yielded, but on MySQL, sqlx SQLite, and PostgreSQL with
  `snapshot(false)` outside a transaction **the rest of the base result is
  read into memory first**. There, page through a large loaded result with
  a cursor page instead. On PostgreSQL keep the snapshot (the default) and
  memory stays bounded. See
  [Streaming](Streaming#memory-some-backends-read-the-rest-of-the-base-result-first).

## 5. Keep repository statements static

A repository method whose statement doesn't depend on its values builds
and renders it once, keeps it in a `static`, and only binds each call's
values (borrowed, without copying them, on rusqlite, postgres and
tokio-postgres). That makes a repository call cheaper than building the
same query by hand. Two things make a method build per call instead:

- **A constant DSL argument given as a `$param`**, such as
  `ends_with(email, $suffix)`: the statement depends on the value. Write the
  constant in the attribute, or make the function take an `Expr<T>`.
- **`filter = $filter`** with a `#[derive(Filter)]` whose `None` fields
  drop conditions: each combination is a different statement (#25).

`rupa::verify!` renders every static statement in a test, so a statement a
dialect can't run fails there; see
[Repositories → Statements built once](Repositories#statements-built-once).

## 6. Use the typed path

| choice | cost |
|---|---|
| a concrete pool and `NotesRepo<PgPool>` | the baseline: static dispatch, unboxed futures, no allocation for the checkout |
| `Arc<dyn Notes>` | one allocation per async call (the boxed future), about as much time as an allocation |
| the erased `rupa::Database` (`dynamic`) | about 0.25–0.6 µs and one or two allocations per statement |
| `MemoryDb` | slow on purpose (scans every row); a test double, never a cache |

On PostgreSQL these differences are below the noise of a round trip; on
SQLite, where a lookup takes about a microsecond, they show. Use `dyn` for
injection where it helps your design, and `Database` only when the
database really is chosen at run time.

## 7. Drivers, pools and caches

- **SQLite:** use `sqlite` (rusqlite). It is 3–6× faster per statement than
  sqlx-sqlite, which hands each statement to a worker thread. Turn on WAL
  (`journal_mode = "wal"`) so readers don't wait for the writer, and begin
  read-then-write transactions with `TxOptions::default().write()`.
- **PostgreSQL:** `postgres` (tokio-postgres) for async; `postgres-sync`
  outside a tokio runtime.
- **Pool size.** `max_size` defaults to 10. Open streams and long
  transactions hold connections; if requests wait on `acquire_timeout`,
  look for those before raising the size. A database has a connection limit
  of its own.
- **Prepared statement caches** are per connection: 128 statements on
  rusqlite, 256 on tokio-postgres by default (`statement_cache_size`). An
  application with more distinct hot statements than that re-prepares them;
  raise the size.
- **sqlx and mysql** still copy a static statement's values per call
  (#258); the native PostgreSQL and SQLite drivers don't.

See [Backends and Drivers](Backends-and-Drivers) for every option.

## 8. Measure

- `rupa-bench` in the repository has the Criterion benchmarks behind the
  numbers on [Performance](Performance), and allocation counts that CI pins.
- For your application, measure requests, not queries: time per request,
  statements per request, and the database's own statistics
  (`pg_stat_statements`, MySQL's performance schema).

## Checklist

- [ ] No N+1: children through `#[loaded]`, parents through joins.
- [ ] Totals through `paged()`, batches through `values(..)`, ids through
      `RETURNING`, read-then-write through upserts.
- [ ] Deep or infinite lists page by cursor.
- [ ] Every filter, join and sort key has an index; case-insensitive and
      JSON filters have the matching expression or GIN index.
- [ ] Large results stream in batches.
- [ ] Hot repository methods are static (no constant `$param`s), and
      `rupa::verify!` covers them.
- [ ] Typed pools and repositories on hot paths; rusqlite for SQLite.
