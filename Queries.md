# Queries

A query in rupa is a **value**. Builders produce a `Query<R>`, where `R` is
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

## The pages

| page | covers |
|---|---|
| [Filtering and Expressions](Filtering-and-Expressions) | `filter`, comparison and logic, `IN`, `LIKE`, `NULL`, casts, JSON paths, `#[derive(Filter)]` structs |
| [Joins](Joins) | joins over declared relations and on conditions, `on!`, tuple results |
| [Read Models](Read-Models) | `#[derive(Model)]`: exactly the columns a screen needs, nested joined rows, `#[loaded]` to-many relations |
| [Aggregates and Grouping](Aggregates-and-Grouping) | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, aggregate models |
| [Subqueries](Subqueries) | `IN (select)`, `EXISTS`, scalar and correlated subqueries |
| [Pagination](Pagination) | offset pages, pages with a total, keyset cursor pages |
| [Streaming](Streaming) | reading rows as they arrive, per row or in batches |
| [Writes](Writes) | insert, update, delete, upserts, `RETURNING` |
| [Raw SQL](Raw-SQL) | hand-written SQL with bound parameters |
| [DSL Functions](DSL-Functions) | `ilike`, `lower`, the JSON functions, and writing your own |

## Reading

| builder | result |
|---|---|
| `select::<E>()…all()` | `Vec<E>` |
| `select::<E>()…optional()` | `Option<E>`. More than one row is an error (`TooManyRows`). |
| `select::<E>()…one()` | `E`. Zero or several rows is an error. |
| `select::<E>()…exists()` | `bool`. Ordering, limit and offset are dropped. |
| `select::<E>()…count()` | `i64`, the number of matching rows (of groups, on a grouped select) |
| `get::<E>(&id)` | `Option<E>`, by primary key (needs the `get` [capability](Entities-and-Tables#entity-capabilities)) |
| `select::<E>()…page(p).all()` / `.paged()` / `.after(c).limit(n).cursor_page()` | a page, a page with its total, or a keyset page; see [Pagination](Pagination) |
| `select::<M>()…all()` | `Vec<M>` for a `#[derive(Model)]` struct; see [Read Models](Read-Models) |
| `select::<E>()…group_by(..).column(..)` | one value per group; see [Aggregates and Grouping](Aggregates-and-Grouping) |
| `select::<E>()…streamed()` / `.batches(n)` / `.batched::<N>()` | a lazy row stream; see [Streaming](Streaming) |

`filter` can be called several times; the conditions are joined with `AND`.

## Writing

| builder | result |
|---|---|
| `insert::<E>().value(&v)` / `.values(&rows)` | `.affected()`, `.build::<bool>()`, `.returning_one()`, `.returning_all()` |
| `update::<E>().one(&v)` / `.apply(&patch)` / `.set(col, &value)` | `.affected()` (rows matched), `.build::<bool>()` |
| `delete::<E>().one(&v)` / `.by_id(&id)` / `.filter(..)` | `.affected()`, `.build::<bool>()` |
| `insert::<E>()…on_conflict(..).do_update(..)` / `.do_nothing()` | an atomic upsert; `.affected()`, `.outcome()`, `.returning_one()` |
| `raw().sql("..").bind(v)` | `.rows::<R>()`, `.affected()` |

See [Writes](Writes) and [Raw SQL](Raw-SQL).

## Declared queries: `#[rupa::query]`

A free function signature becomes a query constructor. The body is written
for you, and the function returns `Query<R>`:

```rust
#[rupa::query(filter = active == $active && prefs.theme == $theme,
              order_by = created_at desc, limit = 50)]
fn active_by_theme(active: bool, theme: &str) -> Vec<User>;

#[rupa::query(filter = customer::name == $name, order_by = when desc)]
fn for_customer(name: &str) -> Vec<Summary>;               // a model: its joins come from the struct

#[rupa::query(sql = "SELECT id, email, nickname, active, created, prefs FROM users WHERE email = $email")]
fn raw_by_email(email: &str) -> Vec<User>;

#[rupa::query(filter = $filter, order_by = id, page = $page)]
fn search(filter: &BookFilter, page: Page) -> Paged<Book>;

#[rupa::query(filter = done == $done, order_by = id)]
fn open_tasks(done: bool) -> impl Iterator<Item = Task>;   // streams; `impl Stream` when async

let users = active_by_theme(true, "dark").execute(&db)?;
```

The same grammar is used inside [Repositories](Repositories), whose page
has the full key table. `$name` binds a parameter, and `prefs.theme` is a
JSON path into the `prefs` column. The return type picks the terminal: a
`Vec`, an `Option`, one row, a `bool`, a count, a page or a stream.

## Streaming models with `#[loaded]` fields

They stream like any other rows (M5 of #214, done): each batch is loaded
before it is yielded, in a read-only snapshot outside a transaction. On
some backends the rest of the base result is read into memory first. See
[Streaming](Streaming#models-with-loaded-fields).

See [Roadmap and Status](Roadmap-and-Status) for what's still to come.
