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
| `limit = n`, `offset = n` | paging (literals or `$param`) |
| `entity = T` | the entity, when the result type doesn't name it (`bool`, `u64`, joins) |
| `inner_join = T`, `left_join = T` | joins over declared relations, or `on <expr>` / `via T::relation` |
| `get` | by-id lookup. Needs `Gettable`. |
| `insert` | insert one (`&T`) or many (`&[T]`) rows |
| `update` | update by id, from a full row or a keyed patch |
| `delete` | delete by id |
| `upsert, on = (a, b), update = c` / `do_nothing` / `on_constraint = ".."` | an atomic upsert, see [Queries → Upserts](Queries#upserts) |
| `returning` | return the stored row(s) of a write (not on MySQL) |
| `sql = ".."` | hand-written SQL with `$param` placeholders, still bound |

The **return type picks the terminal**:

| declared result | runs |
|---|---|
| `Vec<T>` | all rows |
| `Option<T>` | at most one row; a second row is an error |
| `T` | exactly one row |
| `bool` | `EXISTS` for a read; "any row written" for a write |
| `u64` | affected rows |
| `Upserted` | `Inserted`, `Updated` or `Skipped` for one upserted row |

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
rewritten to the trait's `RepoFuture` signature:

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
