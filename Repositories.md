# Repositories

A repository is a trait that describes your data access. `#[repository]`
writes its implementation from the `#[query]` attributes, and generates one
repository type that runs on any connection.

```rust
#[repository]
pub trait Books: Send + Sync {
    #[query(insert, returning)]
    async fn create(&self, book: &NewBook) -> Result<Book, DatabaseError>;

    #[query(insert, returning)]
    async fn create_many(&self, books: &[NewBook]) -> Result<Vec<Book>, DatabaseError>;

    #[query(get)]
    async fn get(&self, id: i64) -> Result<Option<Book>, DatabaseError>;

    #[query(update)]
    async fn patch(&self, patch: &BookPatch) -> Result<bool, DatabaseError>;

    #[query(delete, entity = Book)]
    async fn remove(&self, id: i64) -> Result<u64, DatabaseError>;

    #[query(filter = author == $author && read == false, order_by = year desc, limit = 20)]
    async fn unread_by(&self, author: &str) -> Result<Vec<Book>, DatabaseError>;

    #[query(entity = Book, filter = year < $year)]
    async fn any_older_than(&self, year: i32) -> Result<bool, DatabaseError>;
}

let books = BooksRepo::new(&pool);
let dune = books.create(&new_book).await?;
```

## What you control

The macro doesn't hide anything that matters. You decide:

- **The connection.** `BooksRepo::new(c)` takes a pool, a single
  connection, a transaction, or any `&`, `&mut`, `Box`, `Rc` or `Arc` of
  one.
- **Sync or async.** If every method is `async fn`, the repository is async
  and runs on any connection, sync ones included. If every method is a plain
  `fn`, it is sync. Mixing the two is a compile error, because an async
  repository must never block a runtime thread.
- **The error type.** A method returns `Result<R, E>` for any
  `E: From<rupa::DatabaseError>`, so your application error can wrap it with
  `#[from]`.
- **Parameter types.** Declare the borrowed form you have: `email: &str`,
  `ids: &[i64]`, `key: (i64, &str)` for a composite key. Generic methods
  and `impl Trait` arguments are refused, because they would break dyn
  compatibility. Use a concrete type.

## The `#[query]` grammar

| key | meaning |
|---|---|
| `filter = <expr>` | a `WHERE` clause. Fields are written by name, `$param` binds a method parameter, `prefs.theme` is a JSON path. `&&`, `\|\|`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=` and DSL calls such as `rupa::dsl::ilike(email, $p)` are allowed. |
| `order_by = a, b desc` | ordering |
| `filter = $filter` | a `#[derive(Filter)]` parameter as a whole condition, ANDed with the rest; see [Filter structs](Filtering-and-Expressions#filter-structs) |
| `limit = n`, `offset = n`, `page = $p` | paging (literals or `$param`; `page` takes a `Page`) |
| `after = $cursor` | a keyset page after a `Cursor`, with `limit` and a `CursorPage<T>` result |
| `having = <expr>` | a condition over groups. A bare name is a field of the result model; a call such as `count(Book::id)` is an aggregate. |
| `count` | the number of matching rows, as an `i64` |
| `batches = $n` / `batches = n` | the batch size of a streamed method with `Vec<T>` items |
| `entity = T` | the entity or model, when the result type doesn't name it (`bool`, `u64`, `count`, tuple joins) |
| `inner_join = T`, `left_join = T` | joins over declared relations, or `on <expr>` / `via T::relation`, for tuple results; a model declares its own |
| `get` | by-id lookup. Needs the `get` [capability](Entities-and-Tables#entity-capabilities). |
| `insert` | insert one (`&T`) or many (`&[T]`) rows |
| `update` | update by id, from a full row or a keyed patch |
| `delete` | delete by id |
| `upsert, on = (a, b), update = c` / `do_nothing` / `on_constraint = ".."` | an atomic upsert, see [Writes → Upserts](Writes#upserts) |
| `returning` | return the stored row(s) of a write (not on MySQL) |
| `sql = ".."` | hand-written SQL with `$param` placeholders, still bound |
| `snapshot = false` / `snapshot = true` | whether a model's [`#[loaded]` fields](Read-Models#loaded-relations) load in one read-only snapshot outside a transaction (default: the model's `#[model(snapshot = ..)]`, which defaults to `true`). Only for a query of a model's rows. |

The **return type picks the terminal**:

| declared result | runs |
|---|---|
| `Vec<T>` | all rows |
| `Option<T>` | at most one row; a second row is an error |
| `T` | exactly one row |
| `bool` | `EXISTS` for a read; "any row written" for a write |
| `u64` | affected rows |
| `i64` | a count (`count`) |
| `Upserted` | `Inserted`, `Updated` or `Skipped` for one upserted row |
| `Paged<T>` | one page and the total over every page |
| `CursorPage<T>` | a keyset page and the cursor of the next one |
| a `#[derive(Model)]` struct (in `Vec`, `Option`, `Paged`, `CursorPage` or alone) | its columns, joins and aggregates, as `select::<M>()` reads them, then its `#[loaded]` fields; grouped when it has aggregate fields. Paths such as `customer::name` walk its joins; see [Read Models](Read-Models). |
| `impl Iterator<Item = Result<T, E>>` / `impl Stream<..>` | a lazy stream of rows, `Vec<T>` batches or `Batch<N, T>`s; see [Streaming methods](#streaming-methods) |

## Streaming methods

A method that returns a stream reads its rows as the caller goes, instead of
buffering them in a `Vec`:

```rust
#[repository]
pub trait Events: Send + Sync {
    #[query(order_by = id)]
    fn all(&self) -> impl Stream<Item = Result<Event, DatabaseError>>;

    #[query(order_by = id, batches = $size)]
    fn in_batches(&self, size: NonZeroUsize) -> impl Stream<Item = Result<Vec<Event>, DatabaseError>>;

    #[query(filter = kind == $kind, order_by = id)]
    async fn of_kind(&self, kind: &str)
        -> Result<impl Stream<Item = Result<Event, DatabaseError>>, DatabaseError>;
}

let mut events = EventsRepo::new(&pool).all();
while let Some(event) = events.next().await { handle(event?); }

let mut rows = repo.of_kind("signup").await?;    // the statement has run
```

- **Two forms.** A plain `fn` returns the stream at once, and every error,
  including one from opening the result, arrives as a stream item. An
  `async fn` returning `Result<impl Stream, E>` opens the result when you
  `.await` it. Statement errors, a failed pool checkout and `Busy` come back
  from the `.await`, so the stream only yields rows and decoding errors. A
  sync repository uses `impl Iterator` the same way.
- **Every connection streams.** A pool checks a connection out for the
  stream's lifetime; a connection or transaction lends its own. The erased
  `Database` and `Database::single` stream too.
- **Through the trait,** a streamed method returns a boxed `RepoStream`
  (or `RepoIter`) so the trait stays dyn-compatible. `{Trait}Repo<C>`'s own
  method of the same name returns the unboxed stream.
- **Loaded models stream too.** A streamed method of a model with
  `#[loaded]` fields loads each batch before yielding it, through `&dyn`
  and `repo.tx(&tx)` as well. On MySQL, sqlx SQLite, and PostgreSQL with
  `snapshot = false` outside a transaction, the rest of the base result is
  read into memory first; see
  [Streaming](Streaming#models-with-loaded-fields).
- **One limit is real.** An async repository over a *sync* connection can't
  stream through `dyn`, because rusqlite's cursors can't move between
  threads. It fails with `TxError::CannotStream`. The unboxed method, or a
  sync repository, streams fine.

`async fn` peeks at the first row to open the result. sqlx and rusqlite
have no way to send a statement without reading from it, so this one-row
read is how the `.await` can report "the query failed" separately from
"row 500 failed".

## Dependency injection: `Arc<dyn Trait>`

Every repository trait is dyn-compatible, so it can be injected:

```rust
struct Signups {
    accounts: Arc<dyn Accounts>,
}
```

Inside the trait, an `async fn` is declared as returning `RepoFuture<'rupa,
Result<R, E>>`, a boxed future. That costs **one allocation per call through
the trait**. On the concrete `AccountsRepo<C>`, the same methods are inherent
and return unboxed futures, so code that doesn't need `dyn` pays nothing.
#174 is working on removing the remaining allocation.

## Statements built once

Most repository methods run the same statement on every call; only the
values change. For such a method, `#[repository]` keeps the statement in a
`static` beside the trait. It is built on the first call, rendered once per
dialect, and every later call only binds its arguments, **borrowed**: no
query is built, no SQL is looked up, and a `&str` argument is not copied
into an owned value.

```rust
#[repository]
pub trait Users {
    #[query(get)]
    fn by_id(&self, id: i64) -> Result<Option<User>, rupa::DatabaseError>;      // built once

    #[query(filter = email == $email)]
    fn by_email(&self, email: &str) -> Result<Option<User>, rupa::DatabaseError>; // built once

    #[query(filter = $filter, order_by = id)]
    fn search(&self, filter: &UserFilter) -> Result<Vec<User>, rupa::DatabaseError>; // built per call
}
```

A method is **built per call** instead, as any builder query is, when its
statement depends on its values:

- a `$param` that shapes the statement: a whole condition
  (`filter = $filter`), an `in` list (`id in $ids`), an argument of a DSL
  function (`rupa::dsl::ilike(email, $p)`), `limit = $n`, `offset = $n`,
  `page`, `after` or `batches`;
- writes (`insert`, `update`, `delete`, `upsert`), streams, and `Paged` or
  `CursorPage` results;
- generic methods, and parameter or result types a `static` can't name.

A literal limit (`limit = 20`) or a literal argument to a DSL function's
[constant parameter](DSL-Functions#a-lowering-never-sees-a-bound-value) (`ends_with(email, ".io")`)
keeps the method built once. A `get` lookup
borrows its key, and a key too long for its `VarChar<N>` id is still refused
with `ResultError::Key` before anything is sent. A model with
[`#[loaded]` fields](Read-Models#loaded-relations) is built once too;
each call puts its values into the statement and runs its loads and its
snapshot as any query does.

Where the values go depends on the driver. rusqlite, postgres and
tokio-postgres bind the borrowed values directly, through their
prepared-statement caches. mysql, sqlx and the memory backend copy the
statement with the values in place for now (#258). The erased `Database`
and `BoxExecutor` hand the borrowed values on to the driver they wrap.
[Performance](Performance#statements-built-once) has the numbers.

### Check them in a test: `rupa::verify!`

A statement built once is rendered on its first call, so a statement a
dialect can't render (a DSL function it doesn't have, say) would only fail
then. `rupa::verify!` builds and renders every statement built once of the
repositories you name, for PostgreSQL, MySQL and SQLite, and fails the test
with each method and dialect that can't run and why:

```rust
#[test]
fn repository_statements_render() {
    rupa::verify!(Users, Books);
    rupa::verify!(Reports; dialects = [rupa::Postgres, rupa::Sqlite]);   // only these
}
```

Name the dialects when a repository uses functions only some dialects
have. Methods built per call aren't covered; test them as any query.

The building blocks are public in `rupa::core::prepared` for code outside
a repository: `StaticQuery<R>` (a query built once from a `fn`),
`Placeholder<A>` (slot `n`, standing where an argument of type `A` would,
so the statement type-checks as if built with it), `Prepared` (one
dialect's rendering) and `Bound` (a statement with one call's values),
which a driver runs through `Executor::execute_bound`.

## Transactions

A repository can open a transaction and stay the same repository:

```rust
let notes = NotesRepo::new(&pool);
let tx = notes.open_tx(None).await?;            // or Some(TxOptions::default().read_only())
tx.add(&note).await?;
tags.tx(tx.connection()).add(&tag).await?;     // another repository joins it
tx.commit().await?;                             // won't compile while still borrowed
```

An injected `Arc<dyn Trait>` uses a transaction opened anywhere. It borrows
the transaction without allocating a new repository:

```rust
let tx = self.db.begin().await?;
self.notes.tx(&tx).add(&note).await?;
self.tags.tx(&tx).add(&tag).await?;
tx.commit().await?;
```

On a transaction, `open_tx` opens a savepoint. Dropping an uncommitted
transaction rolls it back.

## Mocks and hand-written implementations

Put `#[repository]` on an `impl` block to write `async fn` and have it
rewritten to the trait's `RepoFuture` signature. A streamed method may
return any iterator or stream (a mock's `Vec`, say), and it is boxed into
`RepoIter` or `RepoStream`:

```rust
#[repository]
impl Accounts for FakeAccounts {
    async fn by_email(&self, email: &str) -> Result<Option<Account>, DatabaseError> {
        Ok(self.0.iter().find(|a| a.email == email).cloned())
    }
}
```

Often you don't need a mock at all. Run the real repository on in-memory
SQLite or `MemoryDb`; see [Testing](Testing).

## Naming

The generated type is `{Trait}Repo`. The methods `new`, `connection`,
`into_connection`, `tx`, `open_tx`, `commit` and `rollback` belong to it, so
query methods can't use those names.

If you re-export `rupa` under another path, write
`#[repository(crate = my_crate::rupa)]`.

## Why repositories are declared, not written

- **The data layer becomes an interface.** Application code depends on a
  trait. Tests, mocks and decorators (caching, metrics) are just other
  implementations.
- **The query is visible at the declaration.** The filter, ordering and
  result shape sit on the method. You never have to dig through a hand-written
  body to find out what SQL runs.
- **One implementation for every context.** The same repository runs on a
  pool, inside a transaction, inside a row-level-security transaction, and on
  the in-memory backend. You don't write `_tx` variants.
