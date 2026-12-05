# Joins

Joins follow declared relations or explicit conditions. Nothing is matched
by column name. A join is to-one: each row of the result is one row of each
source (or `NULL`s where a left join found none). For the rows that refer
to a row (an author's books), see [`#[loaded]`](Read-Models#loaded-relations).

## Over a declared relation

A relation is declared on the referencing column, with
`#[column(references = Author)]` (or a composite
`#[entity(foreign_key(..))]`); see [Entities and Tables](Entities-and-Tables).

```rust
// Book::author_id references Author
let rows: Vec<(Author, Option<Book>)> =
    select::<Author>().join::<Book>().left().all().execute(&db)?;

// the other direction, naming the relation when there are several
let rows: Vec<(Book, Author)> =
    select::<Book>().join::<Author>().inner_via(Book::author()).all().execute(&db)?;
```

`join::<J>()` finds the one declared relation between `J` and the sources
so far; finish it with `.inner()` or `.left()`. When `J` has several
relations to the sources, `.inner_via(rel)` / `.left_via(rel)` name one.
An ambiguous or missing relation doesn't compile.

## On a condition

```rust
let rows: Vec<(User, Option<Order>)> = select::<User>()
    .left_join_on::<Order>(|(u, o)| o.col(Order::USER_ID).eq(u.col(User::ID)))
    .filter(|(u, _)| u.col(User::ACTIVE).eq(true))
    .all()
    .execute(&db)?;
```

The closures of `left_join_on`, `inner_join_on`, `filter`, `order_by`,
`group_by`, `having` and `column` receive a tuple of source handles, one
per source in join order. `src.col(E::COL)` accepts only columns of that
source's entity, so every column names its table. A column used without a
handle refers to the first source.

`on!` writes the same closure by finding each entity's source by type,
which works whenever the entity is a source exactly once:

```rust
select::<User>()
    .left_join_on::<Order>(on!(Order::user_id == User::id))
    .filter(on!(Order::total > $min && User::active));
```

## Results

- Rows decode into tuples: an entity per source, `Option<E>` for a
  left-joined one (`None` when the join found no match).
- A join has up to **16 sources**: the first table and 15 joins. A 17th
  doesn't compile. Rows of more than 12 sources are tuples without `Debug`
  or `PartialEq`; read wide joins through a model.
- A join has the select's terminals: `all`, `optional`, `one`, `exists`,
  `count`, `page`, `paged`, `after`/`cursor_page`, and streaming.
- `filter_opt(Option<cond>)` adds a condition when it is `Some`;
  `filter_by(&filter)` adds a `#[derive(Filter)]` whose fields read joined
  entities (`#[filter(eq = Author::name)]`).

To pick exactly the columns a screen needs, or to nest one row inside
another, declare a [read model](Read-Models) with joined fields instead of
decoding tuples:

```rust
#[derive(Model)]
#[model(entity = Order)]
struct OrderLine {
    id: i64,
    #[inner_join(via = Order::user)] customer: Brief,
    #[left_join(via = Order::reviewer)] reviewer: Option<User>,
}
```

## In `#[query]`

A query returning tuples names its joins with `inner_join` / `left_join`,
over a declared relation, `via T::relation`, or `on <condition>`:

```rust
#[query(inner_join = Author on Author::id == Book::author_id, filter = $filter)]
fn by_author(filter: &ByAuthor) -> Vec<(Book, Author)>;     // ByAuthor reads Author::name
```

A query returning a model names no joins: the model declares them.

## Aggregates and pages over joins

Grouping, `having` and aggregate columns work on joins through the same
handles; see [Aggregates and Grouping](Aggregates-and-Grouping). A join
pages by cursor when its sort keys fix the row of every source; a child
joined to its parent pages by the child's key alone. See
[Pagination](Pagination#cursor-pages-over-joins).

## Not supported

Lateral joins and common table expressions are out of scope. Joins in
`UPDATE` and `DELETE` are not available; use a [subquery](Subqueries) in
the filter instead.
