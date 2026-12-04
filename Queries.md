# Queries

A query in RUPA is a **value**. Builders produce a `Query<R>`, where `R` is
what running it returns. Building does no IO and needs no connection. You run
the query with `.execute(&connection)`, which `.await`s on an async
connection and returns directly on a sync one.

```rust
let q: Query<Vec<User>> = select::<User>()
    .filter(User::ACTIVE.eq(true).and(User::AGE.ge(18)))
    .order_by(User::CREATED_AT.desc())
    .limit(50)
    .all();

let users = q.execute(&pool)?;          // sync driver
let users = q.execute(&pool).await?;    // async driver
```

Because a query is a value you can build it in one place, run it in another,
render it for inspection (`rupa::sql::render_query(&q, &rupa::Postgres)`),
or evaluate it in memory in a test.

## Reading

| builder | result |
|---|---|
| `select::<E>()…all()` | `Vec<E>` |
| `select::<E>()…optional()` | `Option<E>`. More than one row is an error (`TooManyRows`). |
| `select::<E>()…one()` | `E`. Zero or several rows is an error. |
| `select::<E>()…exists()` | `bool`. Ordering, limit and offset are dropped. |
| `select::<E>()…count()` | `i64`, the number of matching rows (of groups, on a grouped select) |
| `get::<E>(&id)` | `Option<E>`, by primary key (needs the `get` [capability](Entities-and-Tables#entity-capabilities)) |
| `select::<E>()…page(p).all()` / `.paged()` / `.after(c).limit(n).cursor_page()` | a page, a page with its total, or a keyset page, see [Pagination](#pagination) |
| `select::<E>()…aggregate::<V>()` | grouped rows into a `#[derive(Aggregate)]` struct, see [Aggregates](#aggregates) |
| `select::<E>()…streamed()` / `.batches(n)` / `.batched::<N>()` | a lazy row stream, see [Streaming](#streaming) |

`filter` can be called several times; the conditions are joined with `AND`.

### Expressions

Column handles carry their Rust type, so comparisons are checked at compile
time:

```rust
User::EMAIL.eq("ada@example.com")
User::AGE.gt(18).and(User::AGE.lt(65))
User::NICKNAME.is_null()
User::ID.is_in([1, 2, 3])
User::EMAIL.like("%@example.com")
rupa::dsl::ilike(User::EMAIL, "%@EXAMPLE.COM")
rupa::dsl::lower(User::NAME).eq("ada")
User::PREFS.path("theme").text().eq("dark")   // JSON path, bound
```

- Every value becomes a bound parameter. It is never written into the SQL
  text.
- Comparisons and ordering need the type to be `Comparable`. JSON documents
  are not, because "less than" on JSON means different things on each
  engine. `is_null` is always available.
- Text functions keep their input type. A function that can change a
  string's length (such as concatenation) does not claim a bound; write
  `.cast::<VarChar<N>>()` to state one.
- **An expression knows its table.** `Expr<T, S>` carries the type of its
  value and its *scope*: the table it reads. `User::ID.eq(5)` is an
  `Expr<bool, User>`, and `select::<User>().filter(Post::ID.eq(5))` does not
  compile, where it would otherwise quietly become `users.id = $1`. Mixing
  two tables in one expression (`User::ID.eq(Post::ID)`) doesn't compile
  either. Joins scope their conditions to the join's sources.
- `.unscoped()` opts an expression out of the compile-time check, for
  dynamic columns. Mixing an unscoped expression into a scoped one makes
  the result unscoped. The run-time check still refuses a column of another
  table before the query runs (`SourceError::ForeignColumn`).

## Writing

```rust
// insert one or many
insert::<User>().value(&new_user).affected();          // Query<u64>
insert::<User>().values(&rows).affected();
insert::<User>().value(&new_user).returning_one();     // Query<User>
insert::<User>().values(&rows).returning_all();        // Query<Vec<User>>

// update
update::<User>().one(&user).affected();                // full row, by id
update::<User>().one(&patch).affected();               // a keyed patch
update::<User>().apply(&patch).filter(User::ACTIVE.eq(false)).affected();
update::<User>().set(User::NICKNAME, &None).filter(User::ID.gt(10)).affected();   // needs `update_columns`

// delete
delete::<User>().by_id(&42).affected();
delete::<User>().filter(User::ACTIVE.eq(false)).affected();
```

- `.affected()` returns the number of rows. `.build::<bool>()` returns
  "was any row written".
- Updates and deletes need a filter or a key. An empty patch (all `None`)
  is refused at render time instead of producing invalid SQL.
- `RETURNING` is never emulated. MySQL has no `RETURNING`, so a returning
  terminal fails there at render time (`UnsupportedCapability(Returning)`)
  instead of silently running a second query.

### Upserts

An upsert is one atomic statement: of two writers racing on the same key, one
inserts and the other updates. Never write "select, then insert or update":
it loses updates under concurrency.

```rust
use rupa::excluded;

insert::<Setting>()
    .value(&row)
    .on_conflict((Setting::STACK, Setting::KEY))     // or .on_constraint("settings_stack_key")
    .do_update_set([
        Setting::VALUE.to(excluded(Setting::VALUE)),  // the proposed value
        Setting::HITS.to(0_i64),
    ])
    .outcome();                                       // Query<Upserted>: Inserted | Updated | Skipped

insert::<Setting>().value(&row).on_conflict(Setting::KEY).do_nothing().affected();
```

RUPA refuses where a backend can't give a reliable answer, instead of
guessing:

- **MySQL** has no conflict target: `ON DUPLICATE KEY UPDATE` fires on any
  unique key. RUPA renders it only when the entity's declared
  `unique_keys` prove the target is the only key the row can conflict on.
  Otherwise the upsert fails with `ConflictError::AmbiguousTarget`.
- **`outcome()`** (inserted vs updated) works on PostgreSQL. SQLite supports
  it for `do_nothing` only, and MySQL not at all. Elsewhere use `affected()`.

[`docs/upserts.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/upserts.md)
has the full per-dialect table.

## Joins

Joins use declared relations or explicit conditions. Nothing is matched by
column name.

```rust
// a declared relation (#[column(references = Author)] on Book::author_id)
let rows: Vec<(Author, Option<Book>)> =
    select::<Author>().join::<Book>().left().all().execute(&db)?;

// the other direction, naming the relation
let rows: Vec<(Book, Author)> =
    select::<Book>().join::<Author>().inner_via(Book::author()).all().execute(&db)?;

// an explicit condition
select::<User>()
    .left_join_on::<Order>(on!(Order::user_id == User::id))
    .filter(on!(Order::total > $min && User::active));
```

Rows decode into tuples, where a left-joined side becomes `Option`, or into a
`#[derive(Joined)]` struct that picks exactly the columns it needs:

```rust
#[derive(Joined)]
struct OrderLine {
    #[from(Order::id)] order_id: i64,
    #[from(Coupon::code)] coupon: Option<String>,   // left-joined: Option
    #[flatten] user: User,                          // a whole entity
}

let lines: Vec<OrderLine> = select::<Order>()
    .join::<User>().inner()
    .join::<Coupon>().left()
    .into::<OrderLine>()
    .all()
    .execute(&db)?;
```

Up to 10 sources can be joined. Loading one-to-many relations into nested
collections (`Vec<Book>` per author) is #24, planned for 0.1.

## Filters

Search screens take a handful of criteria, most of them optional.
`#[derive(Filter)]` turns a struct of criteria into one typed condition:

```rust
#[derive(Debug, Default, Filter)]
#[filter(entity = Book)]
pub struct BookFilter {
    #[filter(eq = shelf_id)]                     // a plain field: required
    pub shelf: i64,
    #[filter(eq = author_id)]                    // an Option: only when set
    pub author: Option<i64>,
    #[filter(ilike = title)]
    pub title: Option<String>,
    #[filter(is_in = status)]                    // empty list: no condition
    pub statuses: Option<Vec<Status>>,
    #[filter(is_null = retired_at)]              // Some(true): IS NULL
    pub in_print: Option<bool>,
    #[filter(with = published_in)]               // any condition you write
    pub year: Option<i32>,
    #[filter(flatten)]                           // a nested filter
    pub pages: PageRange,
}

let books = select::<Book>().filter(&filter).order_by(Book::ID.asc()).all();
```

- **Plain fields are required.** A plain `T` field always adds its condition,
  for criteria every search has, such as the tenant or the shelf. An
  `Option<T>` field adds its condition only when it is `Some`.
- **Every field names its operator.** `eq`, `ne`, `lt`, `lte`, `gt`, `gte`,
  `like`, `ilike`, `is_in`, `is_null`, `with` and `flatten`. Nothing is
  inferred from field names. A value of the wrong type, or an unknown
  column, doesn't compile.
- **Empty lists.** An empty `is_in` list on an `Option` field adds no
  condition, so a form with no status ticked shows every status. On a
  required field, an empty list matches no row (`IN ()` renders as
  `FALSE`), as an allow-list should: an empty list of the ids a user may see
  must not show every row. `empty = absent` or `empty = match_none` picks
  either rule explicitly.
- **An empty filter is `TRUE`.** With no required field and nothing set, the
  filter adds no `WHERE` clause.
- **Joins.** A field may read a joined entity's column
  (`#[filter(eq = Author::name)]`). Such a filter only compiles in a query
  that has that join.

In `#[query]`, a `$parameter` used as a whole condition is a filter:
`#[query(filter = $filter && published == true)]`.

## Pagination

Three kinds of page, for three kinds of screen:

```rust
// offset pages: LIMIT and OFFSET
select::<Book>().order_by(Book::ID.asc()).page(Page::number(3, 20)).all();

// a page with its total, for "page 3 of 12"
let found: Paged<Book> = select::<Book>()
    .filter(&filter)
    .order_by(Book::ID.asc())
    .page(Page::number(3, 20))
    .paged()
    .execute(&db)?;

// keyset cursors, for infinite scroll
#[query(order_by = published desc, order_by = id, after = $after, limit = 20)]
fn newest(after: Option<&Cursor>) -> CursorPage<Book>;
```

**`Page`** is a limit and an offset (`Page::first(20)`, `Page::number(3, 20)`,
`page.next()`). It is stable only over an `order_by` that ends in a unique
key.

**`Paged<T>`** holds the page's items and the total over every page. The
total is a window column, `COUNT(*) OVER ()`, in the same statement and the
same snapshot as the rows. A page past the end has no row to carry the
total, so `execute` then runs a second `SELECT COUNT(*)` on the same
connection or transaction. `Paged` works on joins, on grouped and aggregate
queries (where it counts groups, because window functions run after
`GROUP BY`), and without a limit (the page is every row from the offset).

**`CursorPage<T>`** holds at most `limit` rows and, when more follow, the
`Cursor` of the last one. The next page starts strictly after that row, so
a deep page costs the same as the first, and rows inserted meanwhile are
neither repeated nor skipped.

- A `Cursor` is opaque, URL-safe text (`Display`, `FromStr`, serde). Its
  values are always bound as parameters.
- The sort keys must hold a unique key with `NOT NULL` columns, so no two
  rows share a position. Over a join, that means a unique key of every
  source. Over grouped rows, it means the full grouping key.
- A cursor carries a fingerprint of the query's table and sort keys, plus a
  checksum. A cursor from another query, or one that was edited, is refused
  before anything runs (`ResultError::Cursor`). The fingerprint leaves the
  filter out on purpose, so a refined search can keep scrolling.
- A checksum catches mistakes, not forgery. A cursor is a position, not a
  credential, so filter by what the caller may see. Opt-in HMAC-signed
  cursors are planned (#206).

[`docs/filters.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/filters.md)
has the full reference.

## Aggregates

`COUNT`, `SUM`, `AVG`, `MIN` and `MAX`, with `GROUP BY` and `HAVING`, are
typed like every other expression. Each aggregate has one result type on
every backend:

| aggregate | Rust type |
|---|---|
| `count_all()`, `count(x)`, `count_distinct(x)` | `i64` |
| `sum(x)` of an integer column | `Option<i64>` |
| `sum(x)` of a `Decimal<P, S>` column | `Option<Decimal<P, S>>` |
| `avg(x)` | `Option<f64>` |
| `min(x)`, `max(x)` | `Option<T>`, the column's type |

```rust
let per_flag: Vec<i64> = select::<Item>()
    .group_by(Item::ACTIVE)
    .having(count(Item::ID).gt(1))
    .column(count_all())
    .execute(&db)?;
```

For several columns per group, derive `Aggregate`:

```rust
#[derive(Debug, Aggregate)]
struct BooksPerAuthor {
    #[group_by(Author::NAME)] author: String,
    #[count(Book::ID)] books: i64,
    #[sum(Book::PAGES)] pages: Option<i64>,
    #[avg(Book::PAGES)] avg_pages: Option<f64>,
}

let prolific = select::<Book>()
    .join::<Author>().inner()
    .aggregate::<BooksPerAuthor>()
    .having(BooksPerAuthor::BOOKS.gt(5))
    .order_by(BooksPerAuthor::BOOKS.desc())
    .all()
    .execute(&db)?;

#[query(entity = Book, inner_join = Author, having = books > $min, order_by = books desc)]
fn prolific(min: i64) -> Vec<BooksPerAuthor>;
```

- **Handles, not aliases.** Each field gets a handle (`BooksPerAuthor::BOOKS`)
  for `having` and `order_by`. It renders as the field's full expression,
  because PostgreSQL accepts no output alias in `HAVING`. One condition can
  mix handles and aggregate expressions.
- **Aggregates stand only where SQL allows them.** An aggregate in a
  `filter`, or nested inside another aggregate, doesn't compile.
- **Grouped columns.** A grouped select reads a column as a grouping key,
  inside an aggregate, or as a column that depends on a grouped primary key
  (PostgreSQL's rule, applied on every backend).
- **Never approximated.** An integer `SUM` that doesn't fit an `i64` fails
  instead of wrapping or clamping. A decimal `SUM` keeps the column's
  precision. `AVG` is the one floating-point aggregate and divides the same
  way everywhere.
- **Counts are `i64`**, the type of SQL's `COUNT`, because PostgreSQL has no
  unsigned integers. Rows affected by a write stay `u64`.

A `#[query]` is an aggregate query when its result type is a
`#[derive(Aggregate)]` struct or it has a `having`. `#[query(count)]`
returns an `i64`. See
[`docs/aggregates.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/aggregates.md).

## Declared queries: `#[rupa::query]`

A free function signature becomes a query constructor. The body is written
for you, and the function returns `Query<R>`:

```rust
#[rupa::query(filter = active == $active && prefs.theme == $theme,
              order_by = created_at desc, limit = 50)]
fn active_by_theme(active: bool, theme: &str) -> Vec<User>;

#[rupa::query(entity = Book, inner_join = Author, filter = Author::name == $name)]
fn books_by(name: &str) -> Vec<BookWithAuthor>;

#[rupa::query(sql = "SELECT * FROM users WHERE email = $email")]
fn raw_by_email(email: &str) -> Vec<User>;

#[rupa::query(filter = $filter, order_by = id, page = $page)]
fn search(filter: &BookFilter, page: Page) -> Paged<Book>;

#[rupa::query(filter = done == $done, order_by = id)]
fn open_tasks(done: bool) -> impl Iterator<Item = Task>;   // streams; `impl Stream` when async

let users = active_by_theme(true, "dark").execute(&db)?;
```

The same grammar is used inside [Repositories](Repositories). `$name` binds a
parameter, and `prefs.theme` is a JSON path into the `prefs` column.

## Raw SQL

```rust
raw().sql("UPDATE counters SET n = n + 1 WHERE id = ").bind(7_i64).execute::<u64>()
raw().sql("SELECT id, email FROM users WHERE active").rows::<Vec<User>>()
```

`raw().sql` takes a `&'static str`, so SQL text can only come from string
literals and constants in your code. Runtime values must go through `bind`.
Building SQL by string formatting doesn't compile.

## Custom DSL functions

A DSL function is a Rust function that lowers to SQL per dialect. It can
refuse a dialect it doesn't support:

```rust
#[rupa::dsl::function]
fn same_name_ci(
    dialect: &dyn Dialect,
    left: Expr<String>,
    right: Expr<String>,
) -> Result<Expr<bool>, DslError> {
    match dialect.id() {
        DialectId::Sqlite | DialectId::Postgres | DialectId::MySql => Ok(Expr::raw_op(
            "=",
            Expr::<String>::call("lower", [left]),
            Expr::<String>::call("lower", [right]),
        )),
        other => Err(DslError::unsupported("same_name_ci", other)),
    }
}

select::<Profile>().filter(same_name_ci(Profile::NAME, "ADA"))
```

Arguments stay bound parameters. Function names are checked against the
target dialect's built-ins. Schema-qualified user functions such as
`billing.total(a, b)` are allowed. To run on the in-memory backend a
function also needs a memory evaluator; without one it fails on `MemoryDb`.

## Streaming

`.all()` buffers the whole result in a `Vec`. To read rows as they arrive,
build a streamed query and run it with the same `.execute`:

```rust
let q = select::<Event>().order_by(Event::ID.asc()).streamed();   // one row per item
let q = select::<Event>().batches(500);                            // Vec<Event> per item
let q = select::<Event>().batched::<64>();                         // Batch<64, Event> per item

// sync: an Iterator
for event in q.execute(&tx)? { handle(event?); }

// async: a Stream
let mut rows = q.execute(&tx);
while let Some(event) = rows.next().await { handle(event?); }
```

How it works, and what to expect:

- **Errors are items.** A failure while opening, reading or decoding arrives
  as the last item, as an `Err`, and keeps the driver's typed error.
- **A stream holds one connection.** On a connection or transaction it
  borrows that connection. While the stream is open, a statement on the
  same connection that the driver can't run beside it fails at once with
  `TxError::Busy` rather than deadlocking. Today every driver refuses them
  all; where the backend can interleave them (a PostgreSQL cursor inside a
  transaction, SQLite), a later release may run them. Dropping the stream frees the connection.
- **Pools stream too.** On a pool, the stream checks a connection out on its
  first read and holds it until it is dropped, so it is never `Busy`: the
  pool's other statements use other connections. Many open streams can
  exhaust the pool, as any other long checkout would. The erased
  `Database`, `BoxExecutor` and `Database::single` stream the same way.
- **PostgreSQL** uses a server-side cursor (`DECLARE … NO SCROLL CURSOR`,
  `FETCH n`) for batches inside a transaction. Elsewhere it reads the result
  from the wire as it arrives. **SQLite** steps the statement one row at a
  time. **MySQL** reads the result row by row.
- A stream never opens a transaction on its own.

`#[query]` functions and [repository methods](Repositories#streaming-methods) stream the same way.

## Planned before 0.1

- **#23** subqueries (`IN`, `EXISTS`, scalar).
- **#24** one-to-many relation loading.

See [Roadmap and Status](Roadmap-and-Status).
