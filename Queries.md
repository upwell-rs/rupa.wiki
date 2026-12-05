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
| `select::<M>()…all()` | `Vec<M>` for a `#[derive(Model)]` struct: its columns, joins and aggregates in one `SELECT`, and its `#[loaded]` relations after it, see [Models](#models) |
| `select::<E>()…streamed()` / `.batches(n)` / `.batched::<N>()` | a lazy row stream, see [Streaming](#streaming) |

`filter` can be called several times; the conditions are joined with `AND`.

### Expressions

Column handles carry their Rust type, so comparisons are checked at compile
time:

```rust
User::EMAIL.eq("ada@example.com")
User::AGE.gt(18).and(User::AGE.lt(65))
User::NICKNAME.is_null()
User::ID.in_([1, 2, 3])                       // or a subquery, see below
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

Rows decode into tuples, where a left-joined side becomes `Option`. To pick
exactly the columns a screen needs, or to nest one row inside another,
declare a [model](#models) instead.

Up to 16 sources can be joined. A join is to-one. To read one-to-many
relations into nested collections (`Vec<Book>` per author), give a model a
[`#[loaded]` field](#loaded-relations-loaded).

## Models

**An `Entity` is a table you work with; a `Model` is what you read.** An
entity holds every column of its table and is what you insert, update and
get by id. A `#[derive(Model)]` struct is the shape of one read: each field
is a column, a joined row or an aggregate, all read in one `SELECT`, or a
[loaded relation](#loaded-relations-loaded), read right after it. Every
entity is the trivial model (all its own columns), so `select::<User>()` is
unchanged.

```rust
#[derive(Model)]
#[model(entity = User)]
struct Brief {
    id: i64,
    name: String,
}

#[derive(Model)]
#[model(entity = Order, left_join = Line)]          // a global join: a source, not a field
struct Summary {
    id: i64,                                         // Order's `id` column, by name
    #[from(placed)] when: i64,                       // Order's `placed`, renamed
    #[from(Line::qty)] qty: Option<i32>,             // a global join's column; left-joined: Option
    #[inner_join(via = Order::user)] customer: Brief,   // a nested model
    #[left_join(via = Order::reviewer)]
    reviewer: Option<User>,                          // a whole entity; a left join is an Option
}

let rows: Vec<Summary> = select::<Summary>()
    .filter(|s| s.customer.name.eq("Ada").and(s.qty.gt(2)))
    .order_by(|s| s.when.desc())
    .all()
    .execute(&db)?;
```

- **The base.** `#[model(entity = ..)]` names the table the rows come from:
  an entity or a `rupa::table!` marker.
- **Plain fields.** A field without an attribute is the base's column of the
  same name. `#[from(column)]` reads another of its columns,
  `#[from(Table::column)]` a column of the base or of a global join, found
  by type, and `#[from(alias::column)]` one of a join under an alias.
- **Global joins.** `inner_join = ..` and `left_join = ..` in `#[model(..)]`
  take the `#[query]` grammar, `Table [as alias] [via Entity::relation | on <condition>]`.
  They bring a table into reach of `#[from(..)]` and aggregates, and never
  become a field.
- **Joined fields.** `#[inner_join]` and `#[left_join]` fill a field with a
  whole entity or a nested model, through the one declared relation,
  `via = Entity::relation`, or `on = <condition>`. The join is to-one: the
  earlier table holds the reference, so the field is one row.
- **Left joins are `Option`s**, both a left-joined field and a column of a
  left-joined table. A `#[left_join]` field that isn't an `Option` doesn't
  compile.
- **Aggregate fields** (`#[count]`, `#[sum(..)]`, ..) make the model one row
  per group, see [Aggregates](#aggregates).
- **Loaded fields** (`#[loaded]`) fill a `Vec<M>` or `Option<M>` with the
  rows that refer to the row, see
  [Loaded relations](#loaded-relations-loaded).

A join can be on a condition. A plain name in it is a column of the base, a
path that starts with an alias or a joined field's name walks the model's
handles, and a path that starts with a type names a table:

```rust
#[derive(Model)]
#[model(entity = Order, inner_join = User as buyer on buyer::id == user_id)]
struct Bought {
    id: i64,
    #[from(buyer::name)] buyer_name: String,
}

#[derive(Model)]
#[model(entity = User)]
struct Boss {
    name: String,
    #[left_join(on = boss::id == manager_id)]
    boss: Option<Brief>,
}
```

**Paths follow the struct.** A joined field's name, or a global join's
alias, is a step in a path: `customer::name` in `#[query]` and
`s.customer.name` in a closure reach the `name` of `Summary`'s customer, and
a nested model's own joins go one step further (`customer::manager::name`,
when the customer's model joins its manager). Nothing is flattened, so
renaming a field inside `Brief` can't change what another model's query
means. Each step is a field of a generated handle
struct, so a misspelled column or step is rustc's own `no field` error on
the token you wrote, and a field of the wrong type, or a missing or
ambiguous relation, doesn't compile either.

**`#[query]` reads the model its return type names.** The query names no
`entity` and no joins: the model declares them.

```rust
#[query(filter = customer::name == $name && qty > 2, order_by = when desc)]
fn for_customer(name: &str) -> Vec<Summary>;

#[query(filter = Order::reviewed_by is_null && Line::qty > 1)]
fn unreviewed() -> Vec<Summary>;

#[query(filter = buyer::name == $name)]
fn bought_by(name: &str) -> Vec<Bought>;
```

A path is read by its spelling, as Rust spells fields and types. When every
segment is lower case it walks the model's handles; when one starts with a
capital (or is `crate::`, `self::`, `super::` or a leading `::`) it names a
table, the base or a global join, found by type. A bare name is a field of
the model.

A model's rows count and exist like an entity's:
`select::<Summary>().count()` is an `i64` and `.exists()` a `bool`. A
`#[query]` with those results has no row type to read the model from, so it
names it: `#[query(entity = Summary, count, ..)]`. Models page like rows
too (`Paged<Summary>`, `CursorPage<Summary>`), see [Pagination](#pagination).

### Loaded relations: `#[loaded]`

A join reads one row per row. For the rows that *refer to* a row (an
author's posts, a post's comments), mark a field `#[loaded]`:

```rust
#[derive(Debug, Model)]
#[model(entity = Post)]
pub struct PostView {
    id: i64,
    title: String,
    #[loaded(order_by = id desc)]
    comments: Vec<Comment>,                          // Comment::post_id references Post
}

#[derive(Debug, Model)]
#[model(entity = User)]
pub struct Author {
    id: i64,
    name: String,
    #[loaded(via = Post::author, order_by = id desc, limit = 2)]
    latest: Vec<PostView>,                           // a model, with its own #[loaded] field
    #[loaded(via = Post::editor, filter = title != "draft")]
    edits: Vec<Post>,
    #[loaded]
    profile: Option<Profile>,                        // at most one row refers to the user
}

#[query(order_by = id)]
fn authors() -> Vec<Author>;

let all: Vec<Author> = authors().execute(&db)?;
let one: Option<Author> = select::<Author>().filter(|a| a.id.eq(7)).optional().execute(&db)?;
```

- **Two shapes.** `Vec<M>` holds every row of `M` that refers to the row
  (to-many). `Option<M>` holds the one that does (a reverse to-one); more
  than one fails with `LoadError::TooManyChildren`. `M` is an entity or a
  model, and a model's own `#[loaded]` fields load too, a level at a time.
- **The link is a declared relation.** The child must reference the base
  (`#[column(references = ..)]` or a composite `foreign_key(..)`). When it
  references the base more than one way, name the relation:
  `via = Post::author`. Nothing is matched by name.
- **Arguments.** `filter = <condition>` over the child's fields,
  `order_by = key [asc|desc]` (repeatable) and `limit = n`, the first `n`
  rows per parent. The filter takes no `$param`: the child's statement is
  built once, without the query's arguments.
- **Order.** Children come back ordered by the relation's key, then the
  field's `order_by`, then their own primary key, so the order is always
  deterministic. A row without children gets an empty `Vec` or `None`.
- **Paging applies to the base rows.** `Paged<Author>` and
  `CursorPage<Author>` page authors, and each author on the page gets its
  posts.

**How it runs.** The base rows come from one `SELECT`. Then each
`#[loaded]` field, per nesting level, runs one more statement:
`WHERE fk IN (..)` over the distinct keys of the rows read, or a row-value
`(a, b) IN ((..), (..))` for a composite key. Keys are chunked under the
dialect's parameter limit (32 766 on SQLite, 65 535 on PostgreSQL and
MySQL), so a very large result takes a few statements per field instead of
failing. There is never one statement per row (no N+1).

**One snapshot, one connection.** The statements run on one connection,
including on a pool (one checkout). Outside a transaction they also run in
one **read-only snapshot transaction**, so a write committed between them
is never half seen:

| backend | begins |
|---|---|
| PostgreSQL | `BEGIN ISOLATION LEVEL REPEATABLE READ READ ONLY` |
| MySQL | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ`, then `START TRANSACTION WITH CONSISTENT SNAPSHOT, READ ONLY` |
| SQLite | a deferred `BEGIN`, whose first read takes the snapshot |

On MySQL the isolation level applies to that transaction only, whatever the
session's level, because `WITH CONSISTENT SNAPSHOT` is only a snapshot
under `REPEATABLE READ`. The same access mode is available to your own
transactions as `TxOptions::default().snapshot()`.

- **Inside your transaction** the statements simply run in it: no nested
  transaction, no savepoint, and your isolation level applies.
- **Opting out.** `#[model(snapshot = false)]`, `#[query(snapshot = false)]`
  or `.snapshot(false)` on the query turn the snapshot off. The query's
  choice wins over the model's, so `#[query(snapshot = true)]` turns it back
  on. Without it the statements still share one connection, but each sees
  what was committed before it ran. `snapshot` on a `#[query]` whose result
  loads nothing (raw `sql`, a CRUD verb, tuple joins) doesn't compile.
- **The erased `Database` and `BoxExecutor`** run the statements one at a
  time without a snapshot, each on a connection of its own (#242).

```rust
let rows = select::<Author>().all().snapshot(false).execute(&pool)?;
```

**Not yet:**

- **Streaming.** A model with `#[loaded]` fields can't be streamed yet:
  `.streamed()`, `.batches(n)` and streaming `#[query]` or repository
  methods build, but running them fails before anything is sent, with
  `ResultError::Load(LoadError::Streamed)` ("read it with `all`"). Streaming
  loaded models is in progress (M5 of #214).
- **Decoding by hand.** `Query::decode` runs no other statement and refuses
  such a query with `LoadError::Unloaded`. Run it with `execute`.
- A model with `#[loaded]` fields can't be nested in a `#[inner_join]` or
  `#[left_join]` field (a compile error).
- Only the rows that refer to the base load. A row the base refers to is a
  to-one [join](#models).
- `limit = n` is applied as rows are read: every child row is still fetched.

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
- `#[query]` checks the sort keys at compile time for an entity's rows and
  for tuple joins. Over a model, as in the builders, they are checked when
  the query is built, before any SQL runs: keys that could tie are refused with
  `CursorError::NotUnique` (in `ResultError::Cursor`).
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

For several columns per group, give a [model](#models) aggregate fields:

```rust
#[derive(Debug, Model)]
#[model(entity = Book, inner_join = Author)]
struct BooksPerAuthor {
    #[group_by(Author::name)] author: String,
    #[count(id)] books: i64,
    #[sum(pages)] pages: Option<i64>,
    #[avg(pages)] avg_pages: Option<f64>,
}

let prolific = select::<BooksPerAuthor>()
    .having(|r| r.books.gt(5))
    .order_by(|r| r.books.desc())
    .all()
    .execute(&db)?;

#[query(having = books > $min, order_by = books desc)]
fn prolific(min: i64) -> Vec<BooksPerAuthor>;
```

- **Aggregate fields.** `#[count]` (`COUNT(*)`), `#[count(col)]`,
  `#[count_distinct(col)]`, `#[sum(col)]`, `#[avg(col)]`, `#[min(col)]` and
  `#[max(col)]`, over a column named as in `#[from(..)]`. A field of another
  type than the aggregate's doesn't compile.
- **What a model groups by.** With a `#[group_by(col)]` field, by its
  `#[group_by]` fields only. Without one, by the primary key of every table
  its other fields read, so the aggregates run over the rows a global join
  adds: `#[model(entity = Order, left_join = Line)]` with `id: i64` and
  `#[count(Line::id)] lines: i64` counts each order's lines.
- **Handles, not aliases.** The closures of `having` and `order_by` take the
  model's handles (`r.books`). A handle renders as the field's full
  expression, because PostgreSQL accepts no output alias in `HAVING`. One
  condition can mix handles, base columns and aggregate expressions.
- **Aggregates stand only where SQL allows them.** An aggregate in a
  `filter` (an aggregate field's handle included), or nested inside another
  aggregate, doesn't compile.
- **Grouped columns.** A grouped select reads a column as a grouping key,
  inside an aggregate, or as a column that depends on a grouped primary key
  (PostgreSQL's rule, applied on every backend).
- **Never approximated.** An integer `SUM` that doesn't fit an `i64` fails
  instead of wrapping or clamping. A decimal `SUM` keeps the column's
  precision. `AVG` is the one floating-point aggregate and divides the same
  way everywhere.
- **Counts are `i64`**, the type of SQL's `COUNT`, because PostgreSQL has no
  unsigned integers. Rows affected by a write stay `u64`.

A `#[query]` groups when its result type is a model with aggregate fields,
or when it has a `having`. In its `having` and `order_by`, a bare name is a
field of the model and a call (`count(Book::id)`) an aggregate, and one
condition may mix both. `#[query(count)]` returns an `i64`: the number of
rows, or of groups. See
[`docs/aggregates.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/aggregates.md).

## Subqueries

A select can stand where an expression does: as the list of an `IN`, under
`EXISTS`, or as a single value. A subquery is typed like any other
expression, and its columns are checked against its own entity.

```rust
use rupa::prelude::*;   // exists, not_exists, scalar

let featured = select::<Review>()
    .filter(Review::STARS.eq(5))
    .column(Review::BOOK_ID);
let books = select::<Book>().filter(Book::ID.in_(featured)).all();

let reviewed = select::<Book>()
    .filter(exists(select::<Review>().filter(Review::STARS.ge(4))))
    .all();

let newest = scalar(select::<Book>().column(max(Book::PUBLISHED)));
let latest = select::<Book>().filter(Book::PUBLISHED.eq(newest)).all();
```

| form | SQL | takes | type |
|---|---|---|---|
| `x.in_(q)`, `x.not_in(q)` | `x IN (..)`, `x NOT IN (..)` | a query of one column: `select::<E>().column(..)` | `Expr<bool>` |
| `exists(q)`, `not_exists(q)` | `EXISTS (..)`, `NOT EXISTS (..)` | a select builder, a join, or a query of rows | `Expr<bool>` |
| `scalar(q)` | `(..)` | a query of one column | `Expr<Option<T>>` |

- `in_` and `not_in` take a list or a one-column query, whose type must be
  the tested expression's. An `i64` column tested against a query of
  `String`s doesn't compile.
- `exists` ignores what the select projects and how it orders, so a grouped
  select works as it is. Unlike the `.exists()` terminal, it keeps `limit`
  and `offset`, because they change whether a row is left.
- `scalar` is `NULL` when the query yields no row, so its type is
  `Option<T>`, even over a `NOT NULL` column.
- `x NOT IN (q)` keeps SQL's `NULL` semantics on every backend, the memory
  backend included: a `NULL` in `q` and no match make the test `NULL`, which
  no filter keeps. Filter `NULL`s out in the subquery when the column is
  nullable.
- Parameters are numbered in writing order through nested statements, so
  values always line up with their placeholders.

Subqueries are built with the builders; the `#[query]` grammar doesn't
have them. Lateral joins and common table expressions are out of scope.

### Correlated subqueries

A correlated subquery reads a column of the statement it is nested in.
Take that statement's columns with `.outer()`, and start the subquery with
`correlate` instead of `filter`:

```rust
let reviews_of_book = select::<Review>().correlate(Review::BOOK_ID.eq(Book::ID.outer()));

let reviewed = select::<Book>().filter(exists(reviews_of_book.clone())).all();
let unreviewed = delete::<Book>().filter(not_exists(reviews_of_book.clone())).affected();
let best = select::<Book>()
    .column(scalar(reviews_of_book.column(max(Review::STARS))));
```

- `correlate` returns a `CorrelatedSelect<Review, Book>`, with `filter`,
  `correlate`, `group_by`, `having`, `order_by`, `limit`, `offset` and
  `column`. Its conditions read `Review`'s columns and, through `.outer()`,
  `Book`'s.
- **The types keep each column in its statement.** The `exists`,
  `not_exists`, `scalar` and `in_` of a correlated select have the scope
  `Book`, so they only compile nested in a statement over `Book`: a select,
  an update's `filter` or `set_expr`, or a delete. `Book::ID.outer()` in a
  plain `filter`, an aggregate over outer columns only, or the wrong
  enclosing entity don't compile.
- `.outer().outer()` reads two levels out, and a further `.correlate(..)`
  adds a condition on another enclosing statement. A join is the enclosing
  statement through its source handles: `b.col(Review::BOOK_ID).outer()`.
- In a grouped statement, a correlated subquery reads only the group's keys.
- An upsert's assignments can't correlate with the insert
  (`SourceError::InsertCorrelation`).

A statement that a correlated subquery reads gets table aliases (`"t0"`,
`"t1"`, ..), including `UPDATE .. AS` and `DELETE FROM .. AS`. A statement
that no subquery reads keeps the SQL it had before.

### A scalar subquery of several rows

A scalar subquery expects at most one row. What more rows do is up to each
driver: it fails the statement, or takes the first row.

| driver | more than one row |
|---|---|
| PostgreSQL | fails: `ErrorKind::TooManyRows` |
| MySQL | fails: `ErrorKind::TooManyRows` |
| memory | fails: `ErrorKind::TooManyRows` |
| SQLite | would take the first row, so RUPA refuses at render what it can't prove returns one |

`DatabaseError::is_too_many_rows()` agrees with `kind()`, so it is true for
the database's own cardinality error too.

To keep the answer the same everywhere, RUPA renders a scalar subquery on
SQLite only when its shape proves it yields at most one row:

- an aggregate without `GROUP BY`, such as `.column(max(..))` or
  `.column(count_all())`;
- a filter that pins every primary-key column to a value or to an outer
  column: `.filter(E::ID.eq(id))` or
  `.correlate(E::ID.eq(Other::E_ID.outer()))`;
- a limit of 0 or 1.

Anything else fails on SQLite before it runs, with
`RenderError::Subquery { refusal: SubqueryRefusal::ScalarRows, .. }`. Add
`.limit(1)` (with an `order_by`) to accept the first row explicitly: that
means the same on every driver.

### MySQL

MySQL refuses two subqueries that the other databases run, but runs them
as a derived table. RUPA writes them that way on MySQL only:

- a `LIMIT` or `OFFSET` inside an `IN` or `NOT IN` subquery (MySQL error
  1235);
- an `UPDATE` or `DELETE` whose *uncorrelated* subquery reads the table it
  writes (error 1093). MySQL materializes the derived table before the
  write.

```sql
DELETE FROM `app`.`books`
WHERE `id` IN (SELECT * FROM (SELECT `id` FROM `app`.`books` WHERE `price` > ?) AS `t0`)
```

One form has no correct MySQL equivalent: a *correlated* subquery of an
`UPDATE` or `DELETE` that reads the target table. As written MySQL refuses
it (1093); as a derived table it would return wrong rows. RUPA refuses it on
MySQL with `SubqueryRefusal::CorrelatedWriteTarget { table }`. Read the ids
first with a select, then write by them. PostgreSQL, SQLite and the memory
backend run it as written.

A subquery is also refused in DDL (a `CHECK` constraint or an index
expression: `ExprRefusal::Subquery`). The full reference is
[`docs/subqueries.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/subqueries.md).

## Declared queries: `#[rupa::query]`

A free function signature becomes a query constructor. The body is written
for you, and the function returns `Query<R>`:

```rust
#[rupa::query(filter = active == $active && prefs.theme == $theme,
              order_by = created_at desc, limit = 50)]
fn active_by_theme(active: bool, theme: &str) -> Vec<User>;

#[rupa::query(filter = customer::name == $name, order_by = when desc)]
fn for_customer(name: &str) -> Vec<Summary>;               // a model: its joins come from the struct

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
raw().sql("UPDATE counters SET n = n + 1 WHERE id = ").bind(7_i64).affected()      // Query<u64>
raw().sql("DELETE FROM sessions WHERE expired").build::<bool>()                       // any row written
raw().sql("SELECT id, email FROM users WHERE active").rows::<Vec<User>>()
```

Name the result type in `rows::<R>()` or `build::<R>()` (or in the query's
own type): `execute` can't infer it from how its result is used.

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
function also needs a memory evaluator (`eval = ..`); without one it fails
on `MemoryDb`.

**A lowering never sees a bound value.** A statement is rendered once per
dialect and bound many times (see
[statements built once](Repositories#statements-built-once)), so how a call
lowers can't depend on the values it runs with. An `Expr<T>` parameter is
an expression: the lowering sees whether it is a column, a parameter or a
constant, never the value bound to it. A parameter of any other type
(`&str`, `&[u8]`, or a column type such as `i64` or `String`) is a
**constant** of the statement, which the lowering reads as its Rust value:

```rust
#[rupa::dsl::function(eval = eval_ends_with)]
fn ends_with(s: Expr<String>, suffix: &str) -> Expr<bool> {
    Expr::raw_op("LIKE", s, Expr::<String>::constant(format!("%{suffix}")))
}

select::<User>().filter(ends_with(User::EMAIL, ".org"))

#[query(filter = ends_with(email, ".io"), order_by = id)]
fn dot_io() -> Vec<User>;
```

- `Expr::constant(value)` makes a constant inside a lowering, such as the
  pattern above or a JSON path prefix. It is part of the statement, and is
  still bound as a parameter, never written into the SQL text.
- A constant argument given as a `$param` in a repository method
  (`ends_with(email, $suffix)`) makes that method build its statement per
  call, since the statement then depends on the value.
- A parameter that is neither an `Expr<T>` nor a constant type doesn't
  compile ("`PathBuf` can't be a parameter of a DSL function").
- Functions defined without the macro build their definition with
  `DslFnDef::new(name, lower)` and `.with_eval(eval)`; it is
  `#[non_exhaustive]` and can't be written as a struct literal.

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
- A model with [`#[loaded]` fields](#loaded-relations-loaded) can't be
  streamed yet: it fails with `LoadError::Streamed` before anything is
  sent. Read it with `.all()` or a page until streaming loaded models
  lands (M5 of #214).

`#[query]` functions and [repository methods](Repositories#streaming-methods) stream the same way.

## Still to come

- **Streaming models with `#[loaded]` fields** (M5 of #214), in progress.

See [Roadmap and Status](Roadmap-and-Status).
