# Read Models

**An `Entity` is a table you work with; a `Model` is what you read.** An
entity holds every column of its table and is what you insert, update and
get by id. A `#[derive(Model)]` struct is the shape of one read: each field
is a column, a joined row or an aggregate, all read in one `SELECT`, or a
[loaded relation](#loaded-relations), read right after it. Every entity is
the trivial model (all its own columns), so `select::<User>()` is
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

## Field kinds

| field | attribute | reads |
|---|---|---|
| a base column | none | the base's column of the field's name |
| a renamed base column | `#[from(column)]` | another column of the base |
| a column of a global join | `#[from(Table::column)]`, `#[from(alias::column)]` | found by type, or through the alias; `source = N` picks one of a table joined twice |
| a joined row | `#[inner_join]`, `#[left_join]` (optionally `via = Entity::relation` or `on = <condition>`) | a whole entity or a nested model, to-one |
| an aggregate | `#[count]`, `#[count(col)]`, `#[count_distinct(col)]`, `#[sum(col)]`, `#[avg(col)]`, `#[min(col)]`, `#[max(col)]` | one value per group; see [Aggregates and Grouping](Aggregates-and-Grouping) |
| a grouping key | `#[group_by(col)]` | a column the model groups by |
| loaded rows | `#[loaded]`, `#[loaded(via = .., filter = .., order_by = .., limit = n)]` | the rows that refer to this one, in a `Vec<M>` or `Option<M>` |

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
  per group, see [Aggregates](Aggregates-and-Grouping).
- **Loaded fields** (`#[loaded]`) fill a `Vec<M>` or `Option<M>` with the
  rows that refer to the row, see
  [Loaded relations](#loaded-relations).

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
too (`Paged<Summary>`, `CursorPage<Summary>`), see [Pagination](Pagination).


A model is not generic. A `#[left_join]` field that isn't an `Option` is
refused at compile time. A plain field neither grouped nor determined by a
grouped key (beside a `#[group_by]` field) is refused when the query runs,
as `SourceError::UngroupedColumn`. A joined field's condition that walks
into the field's own nested joins (`boss::manager::id` in `boss`'s) fails
before the query reaches the database, with `RenderError::UnknownSource`.

## Loaded relations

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

**Streaming.** `.streamed()`, `.batches(n)`, `.batched::<N>()` and
streamed `#[query]` or repository methods load these fields too. The stream
reads a batch of base rows (256 for `streamed()`), runs the batch's loads on
the same connection and yields it once every level is attached, all in the
snapshot above (or your transaction). That includes a stream on the erased
`Database`, which keeps its one checked-out connection for the stream. On
some backends the rest of the base result is read into memory first; see
[Streaming](Streaming#models-with-loaded-fields).


**Not yet:**

- **Decoding by hand.** `Query::decode` runs no other statement and refuses
  such a query with `LoadError::Unloaded`. Run it with `execute`.
- A model with `#[loaded]` fields can't be nested in a `#[inner_join]` or
  `#[left_join]` field (a compile error).
- Only the rows that refer to the base load. A row the base refers to is a
  to-one join field.
- `limit = n` is applied as rows are read: every child row is still fetched.
