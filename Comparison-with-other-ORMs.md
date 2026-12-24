# Comparison with other ORMs

How RUPA compares with the main Rust persistence libraries, as of
**December 2026**:

- [Diesel](https://diesel.rs) **2.4** (with `diesel-async`)
- [SeaORM](https://www.sea-ql.org/SeaORM/) **2.0**
- [Toasty](https://github.com/tokio-rs/toasty) **0.11**, the Tokio project's ORM
- [SQLx](https://github.com/launchbadge/sqlx) **0.9**. Not an ORM, but often
  the alternative people weigh against one.

We try to be fair. Each section ends with what the other library does better.
Facts about other projects come from their documentation and release notes
(linked at the end). If something here is out of date, please open an issue.

## At a glance

| | **RUPA** | **Diesel** | **SeaORM** | **Toasty** | **SQLx** |
|---|---|---|---|---|---|
| Style | declared entities + declared repository traits; typed query builder | typed query builder over a generated `schema.rs` | ActiveRecord-style entities and active models over a run-time query builder (SeaQuery) | model-centric ORM with generated per-index access methods | hand-written SQL, checked at compile time |
| Sync / async | **both, same API**; async repositories also run on sync connections | sync; async via the separate `diesel-async` | async; `sea-orm-sync` (rusqlite only) since 2.0 | async only | async only |
| Databases | PostgreSQL 15+, MySQL 8.0.19+, SQLite 3.38+, in-memory test backend | PostgreSQL, MySQL, MariaDB, SQLite | PostgreSQL, MySQL, SQLite; SQL Server through the commercial SeaORM X | SQLite/Turso, PostgreSQL, MySQL/MariaDB, DynamoDB | PostgreSQL, MySQL/MariaDB, SQLite |
| Source of truth | explicit migrations + the Rust entity, written by hand or [generated from the migrations](Schema-Generation) | the database (`diesel print-schema` → `table!`) | entities (2.0 "entity first") or the database (`sea-orm-cli generate`) | the Rust model | the database |
| Compile-time checking | typed column handles; capability and key checks; no database needed to build | full query typing against `schema.rs`; no database needed after generation | partial (typed column constants in 2.0); much is checked at run time | typed generated methods | SQL checked against a live database or cached metadata |
| Data-access layer | `#[repository]` traits: declared methods, dyn-compatible, mockable | hand-written functions | entity methods; hand-written services | generated methods on models | hand-written functions |
| Relations | declared FKs, typed joins, `#[derive(Model)]` read models with nested to-one joins and `#[loaded]` one-to-many and reverse to-one relations (one batched query per level, in one snapshot) | `belongs_to`, `belonging_to` + `grouped_by` | `HasOne`/`HasMany`/`BelongsTo`, loaders, nested active models | `has_many`/`belongs_to`, `.include()` eager loading | manual |
| Aggregates / subqueries | typed `COUNT`/`SUM`/`AVG`/`MIN`/`MAX`, `GROUP BY`, `HAVING`, aggregate fields in a `Model`; typed `IN`, `EXISTS` and scalar subqueries, correlated ones included | yes | yes | — | it's SQL |
| Dynamic filters / pagination | `#[derive(Filter)]`; offset pages, `Paged<T>` with a window-function total, keyset cursors | `into_boxed()` for dynamic filters; paging by hand | `Condition` with `add_option`; `paginate` with counts, `cursor_by` | — | it's SQL |
| Upserts | atomic; refuses ambiguous MySQL targets; typed outcome | `on_conflict` | `on_conflict` | not documented | it's SQL |
| Streaming | lazy streams and batches, from pools too; streaming repository methods; PostgreSQL server-side cursors | `load_iter` (sync), `load_stream` (diesel-async) | `.stream()` | not documented | `fetch()` streams |
| Testing without a server | in-memory SQLite, `MemoryDb`, render-only tests, `#[repository]` mocks | SQLite, test transactions | `MockDatabase` (scripted results) | SQLite | SQLite, `#[sqlx::test]` |
| Migrations | SQL / planned Rust / scripted Rust; checksums; per-engine locks; revert, adopt, recover; embeddable CLI with stable exit codes | `diesel_migrations`; Rust migrations new in 2.4 | `sea-orm-migration` + CLI; schema sync from entities | migration core since 0.7; embedded migrations since 0.10 | `sqlx migrate` + `migrate!` |
| Row-level security | native PostgreSQL RLS transactions | manual | role-based access control (2.0), application-level | — | manual |
| Advisory locks | typed, PostgreSQL + MySQL | manual | manual | — | manual |
| Run-time backend choice | opt-in (`dynamic`) | `#[derive(MultiConnection)]` | built in (`DatabaseConnection`) | by connection URL | `Any` driver |
| Maturity | pre-1.0 (`0.1.0-pre.3`) | 1.0 since 2018; most mature | 2.0 stable since July 2026 | 0.x preview; frequent breaking changes | widely used; 0.x |

"—" means we couldn't find it documented.

## The same tasks, side by side

The RUPA snippets come from the runnable examples. The others are
**illustrative**: written against each library's documented API, trimmed of
imports and schema declarations, and not compiled in this repository.

### A data-access layer with CRUD

**RUPA:** declare the trait; the macro writes the queries.

```rust
#[repository]
trait Books {
    #[query(insert, returning)]
    fn create(&self, book: &NewBook) -> Result<Book, DatabaseError>;

    #[query(get)]
    fn get(&self, id: i64) -> Result<Option<Book>, DatabaseError>;

    #[query(filter = author == $author && read == false, order_by = year)]
    fn unread_by(&self, author: &str) -> Result<Vec<Book>, DatabaseError>;
}

let books = BooksRepo::new(&pool);
let dune = books.create(&new_book)?;
```

**Diesel:** queries are written where they're used, or wrapped by hand.

```rust
let dune: Book = diesel::insert_into(books::table).values(&new_book).get_result(&mut conn)?;
let unread: Vec<Book> = books::table
    .filter(books::author.eq("Herbert").and(books::read.eq(false)))
    .order(books::year)
    .load(&mut conn)?;
```

**SeaORM:** entities and active models carry the operations.

```rust
let dune = book::ActiveModel { title: Set("Dune".into()), author: Set("Herbert".into()), ..Default::default() }
    .insert(&db).await?;
let unread = Book::find()
    .filter(book::COLUMN.author.eq("Herbert"))
    .filter(book::COLUMN.read.eq(false))
    .order_by_asc(book::COLUMN.year)
    .all(&db).await?;
```

**Toasty:** the model declares its keys and indexes, and access methods are
generated for indexed fields.

```rust
#[derive(Debug, toasty::Model)]
struct User {
    #[key] #[auto] id: u64,
    name: String,
    #[unique] email: String,
}

let user = User::get_by_email(&mut db, "ada@example.com").await?;
```

**SQLx:** you write the SQL; `query_as!` checks it against the database at
build time.

```rust
let unread = sqlx::query_as!(Book,
    "SELECT * FROM books WHERE author = $1 AND NOT read ORDER BY year", author)
    .fetch_all(&pool).await?;
```

### A transaction across two data-access objects

**RUPA:** a repository opens a transaction and stays the same repository;
another joins it. `commit` doesn't compile while the transaction is still
borrowed.

```rust
let tx = notes.open_tx(None)?;
tx.add(&note)?;
tags.tx(tx.connection()).add(&tag)?;
tx.commit()?;
```

**Diesel:** a closure receives the connection.

```rust
conn.transaction(|conn| {
    diesel::insert_into(notes::table).values(&note).execute(conn)?;
    diesel::insert_into(tags::table).values(&tag).execute(conn)?;
    Ok::<_, diesel::result::Error>(())
})?;
```

**SeaORM / SQLx:** the transaction is passed where the connection would be
(`&txn`, `&mut *tx`).

### Testing without a server

- **RUPA:** run the real repository on in-memory SQLite or `MemoryDb`.
  Application code depending on `Arc<dyn Trait>` runs unchanged.
- **Diesel:** SQLite in memory, or `begin_test_transaction` on a real
  database.
- **SeaORM:** `MockDatabase` returns scripted results and records the
  statements it received.
- **SQLx:** `#[sqlx::test]` creates a test database per test (needs a
  server for PostgreSQL and MySQL).

## Where RUPA is different

1. **Sync and async are both first-class, with one API.** Diesel's core is
   sync, SeaORM's is async with a generated sync variant for SQLite, and
   Toasty and SQLx are async only. RUPA's sync and async drivers implement
   the same traits, and an async repository even runs on a sync connection.
   That matters for CLIs, migrations and SQLite.
2. **The data-access layer is declared.** `#[repository]` turns a trait into
   an implementation that runs on a pool, a transaction, an RLS transaction
   or an in-memory backend. The trait is dyn-compatible, so it can be
   injected and mocked without a second abstraction.
3. **It refuses rather than approximates.** Where a backend can't reproduce
   the reference semantics (MySQL upsert targets, `RETURNING`, upsert
   outcomes, JSON ordering), RUPA fails with a typed error before running.
   A shared conformance suite checks every driver.
4. **Production-grade migrations.** Checksums with deliberate scope,
   per-engine locking, isolation checks on scripted migrations, append-only
   history, uncertain-attempt recovery, adoption of existing databases, and
   an embeddable CLI with stable exit codes and JSON reports.
5. **Cancellation safety is designed in.** An interrupted async `COMMIT`
   poisons the connection instead of guessing. Pools discard poisoned and
   dirty connections.
6. **PostgreSQL features are first-class, but kept out of portable code:**
   native RLS, advisory locks, server-side cursors, extensions and operator
   classes, all behind PostgreSQL-specific types.
7. **Performance is a tested property.** Allocation counts per call are
   pinned in CI.

## What each does better

Be honest with yourself about these before choosing.

- **Diesel** checks queries against the database schema at compile time. A
  renamed column breaks the build. In RUPA it does too with
  [generated entities](Schema-Generation); with entities written by hand it
  fails in tests. Diesel is the most
  mature option, with the largest ecosystem and years of production use. Its
  query DSL covers a wide range of SQL. It now has views, Rust migrations
  and a MariaDB backend (2.4).
- **SeaORM** has the deepest relation support (loaders, nested active
  models, saving object graphs), code generation from an existing database,
  schema sync from entities, GraphQL generation (Seaography), an admin panel,
  and a large community. If you want convention and tooling over
  explicitness, it's the more complete package today.
- **Toasty** targets NoSQL (DynamoDB) as well as SQL, and generates access
  methods from indexes, which suits key-value access patterns. It's backed by
  the Tokio project. It is still an early preview.
- **SQLx** gives you exactly the SQL you write, checked against a real
  database at build time, with no abstraction cost. For SQL-fluent teams
  that don't want an ORM, it's hard to beat.

## Other libraries

- **[Cornucopia](https://github.com/cornucopia-rs/cornucopia):** generates
  typed Rust from PostgreSQL queries (SQL-first, PostgreSQL only). The
  Clorinde fork merged back into it in 2026.
- **[Welds](https://github.com/weldsorm/welds):** an async ORM on SQLx and
  Tiberius, including SQL Server.
- **[rbatis](https://github.com/rbatis/rbatis):** an async ORM with dynamic
  SQL generated at compile time, supporting many databases (MySQL,
  PostgreSQL, SQLite, SQL Server, Oracle, TiDB, DuckDB and more).
- **[Butane](https://github.com/Electron100/butane):** an experimental ORM
  for SQLite and PostgreSQL with automatic migrations.

## When to choose RUPA

**Choose RUPA if** you want:

- an explicit, reviewable mapping with no conventions;
- one data layer for sync and async code (a CLI and a service sharing a
  crate);
- repository traits you can inject, mock and run in memory;
- migrations you can operate safely in production;
- PostgreSQL-first semantics that stay correct on MySQL and SQLite, or refuse.

**Look elsewhere if** you need, today:

- compile-time checking against the live schema (Diesel, SQLx);
- SQL Server, Oracle or DynamoDB (SeaORM X, rbatis, Toasty);
- deep relation graphs: nested active models and saving whole object
  graphs (SeaORM);
- a 1.0 API with years of production history (Diesel).

## Sources

- Diesel: [changelog](https://diesel.rs/changelog/), [2.4.0 release notes](https://diesel.rs/news/2_4_0_release/)
- SeaORM: [2.0 announcement](https://www.sea-ql.org/blog/2026-07-27-sea-orm-2.0/), [what's new](https://www.sea-ql.org/SeaORM/docs/introduction/whats-new/), [sea-orm-sync](https://www.sea-ql.org/blog/2025-12-12-sea-orm-2.0/), [SeaORM X](https://www.sea-ql.org/blog/2026-02-25-sea-orm-x/)
- Toasty: [release announcement](https://tokio.rs/blog/2026-04-03-toasty-released), [0.6 announcement](https://tokio.rs/blog/2026-05-15-announcing-toasty-0-6-0), [README](https://github.com/tokio-rs/toasty), [changelog](https://github.com/tokio-rs/toasty/blob/main/crates/toasty/CHANGELOG.md)
- SQLx: [README](https://github.com/launchbadge/sqlx)
- Others: [Welds](https://github.com/weldsorm/welds), [rbatis](https://github.com/rbatis/rbatis), [Butane](https://github.com/Electron100/butane), [Clorinde](https://github.com/halcyonnouveau/clorinde)
