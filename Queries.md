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
| `get::<E>(&id)` | `Option<E>`, by primary key (needs `Gettable`) |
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
- A column of another table is refused before the query runs
  (`SourceError::ForeignColumn`). So `select::<User>().filter(Post::ID.eq(5))`
  is an error rather than silently becoming `users.id = $1`. #94 moves this
  check into the type system (`Expr<T, S>`).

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
update::<User>().set(User::NICKNAME, &None).filter(User::ID.gt(10)).affected();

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
- **A stream holds one connection.** Run it on a connection or transaction,
  not on a pool. Streaming from a pool does not compile; call
  `pool.begin()` first. While the stream is open, other statements on that
  connection fail at once with `TxError::Busy` rather than deadlocking.
  Dropping the stream frees the connection.
- **PostgreSQL** uses a server-side cursor (`DECLARE … NO SCROLL CURSOR`,
  `FETCH n`) for batches inside a transaction. Elsewhere it reads the result
  from the wire as it arrives. **SQLite** steps the statement one row at a
  time. **MySQL** reads the result row by row.
- A stream never opens a transaction on its own.

Streaming repository methods are the last part of #67 and land in 0.1.

## Planned before 0.1

- **#25** dynamic optional filters and pagination (`Paged<T>` with a total
  from `COUNT(*) OVER ()`).
- **#22** aggregates, `GROUP BY` and `HAVING`.
- **#23** subqueries (`IN`, `EXISTS`, scalar).
- **#24** one-to-many relation loading.

See [Roadmap and Status](Roadmap-and-Status).
