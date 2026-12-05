# Aggregates and Grouping

`COUNT`, `SUM`, `AVG`, `MIN` and `MAX`, with `GROUP BY` and `HAVING`, are
typed like every other expression. Each aggregate has one result type on
every backend, an aggregate stands only where SQL allows one, and a grouped
select reads only its grouping keys and aggregates. All of it is checked
before a statement reaches a database, the same way on every backend.

## Result types

| aggregate | Rust type | notes |
|---|---|---|
| `count_all()` (`COUNT(*)`), `count(x)`, `count_distinct(x)` | `i64` | `count(x)` skips `NULL`s; 0 over no rows |
| `sum(x)` of an integer column | `Option<i64>` | `NULL` over no rows or only `NULL`s |
| `sum(x)` of a `Decimal<P, S>` column | `Option<Decimal<P, S>>` | the column's own precision |
| `avg(x)` | `Option<f64>` | of integers and floats |
| `min(x)`, `max(x)` | `Option<T>` | `T` is the column's type |

`SUM`, `AVG`, `MIN` and `MAX` are `Option` even over a `NOT NULL` column,
because over no rows they are `NULL`. A field or `column` of another type
doesn't compile. The functions are in the prelude and at
`rupa::{count, count_all, count_distinct, sum, avg, min, max}`.

**Counts are `i64`, affected rows `u64`.** `count()` and `#[query(count)]`
return an `i64`, the type of SQL's `COUNT` (PostgreSQL has no unsigned
integers). The number of rows a write changed stays a `u64`: one is a value
the database computes, the other a count the driver reports.

## The builder

```rust
use rupa::prelude::*;

let per_flag: Vec<i64> = select::<Item>()
    .group_by(Item::ACTIVE)
    .having(count(Item::ID).gt(1))
    .order_by(Item::ACTIVE.asc())
    .column(count_all())
    .execute(&db)?;

let active: i64 = select::<Item>().filter(Item::ACTIVE.eq(true)).count().execute(&db)?;
```

- `group_by(key)` adds a grouping key; repeated calls add keys.
- `having(cond)` is a condition over the groups, ANDed when repeated.
- `column(expr)` selects one expression, a grouping key or an aggregate,
  and makes the query return `Vec` of that expression's type.
- `count()` is the number of matching rows.

On a join, each takes a closure over the source handles, as `filter` does:

```rust
select::<Item>()
    .left_join_on::<Review>(|(i, r)| r.col(Review::ITEM_ID).eq(i.col(Item::ID)))
    .group_by(|(i, _)| i.col(Item::ID))
    .having(|(_, r)| count(r.col(Review::ID)).ge(1))
    .column(|(_, r)| sum(r.col(Review::STARS)))
```

`count_all().over()` is `COUNT(*) OVER ()`: on every row, the number of rows
(or groups) before `LIMIT` and `OFFSET`. It is what [`Paged`](Pagination#pages-with-a-total)
selects for its total.

### `count()` of a grouped select counts groups

A grouped select yields a row per group, so `count()` wraps it and counts
those rows, `HAVING` applied, ordering and paging dropped:

```sql
SELECT COUNT(*) FROM (SELECT COUNT(*) FROM "items" GROUP BY "label" HAVING COUNT(*) > $1) AS "counted"
```

No group counts 0. To count each group's rows instead, select
`column(count_all())`.

## Models with aggregate fields

For several columns per group, derive [`Model`](Read-Models) on a struct
whose fields are grouping keys, columns and aggregates:

```rust
#[derive(Debug, Model)]
#[model(entity = Book, inner_join = Author)]
struct BooksPerAuthor {
    #[group_by(Author::name)]
    author: String,
    #[count(id)]
    books: i64,
    #[sum(pages)]
    pages: Option<i64>,
    #[avg(pages)]
    avg_pages: Option<f64>,
    #[max(title)]
    last_title: Option<String>,
}

let prolific = select::<BooksPerAuthor>()
    .having(|r| r.books.gt(5))
    .order_by(|r| r.books.desc())
    .all()
    .execute(&db)?;
```

| attribute | SQL |
|---|---|
| `#[count]` | `COUNT(*)` |
| `#[count(col)]`, `#[count_distinct(col)]` | `COUNT(col)`, `COUNT(DISTINCT col)` |
| `#[sum(col)]`, `#[avg(col)]`, `#[min(col)]`, `#[max(col)]` | the aggregate of `col` |
| `#[group_by(col)]` | a column field that is a grouping key |

A plain name is a column of the base, `Entity::col` a column of a global
join (`inner_join = ..` / `left_join = ..` in `#[model]`), and `alias::col`
one of a join under an alias. A field of a left-joined table must be an
`Option`.

**What a model groups by.** With a `#[group_by]` field, by its
`#[group_by]` fields only. Without one, by the keys of what it reads: the
base's primary key when it reads a column of the base, and each joined
part's key. So `#[model(entity = Order, left_join = Line)]` with `id: i64`
and `#[count(Line::id)] lines: i64` counts each order's lines.

**Handles, not aliases.** The closures of `having` and `order_by` take the
model's field handles. A handle renders as the field's full expression,
never as an output alias (`HAVING COUNT("t0"."id") > $1`), because
PostgreSQL accepts no alias in `HAVING`. Handles, base columns and
aggregates of base columns mix in one condition:

```rust
select::<PerAuthorId>()
    .having(|r| r.rows.gt(1).and(Book::AUTHOR_ID.ne(7)))
    .having(|_| max(Book::PAGES).lt(400))
    .order_by(|r| r.rows.gt(r.lengths).desc())
```

A model's `count()` is the number of groups after `having`. A model with
aggregate fields [pages](Pagination) like rows: `Paged<M>` counts groups,
and `CursorPage<M>` pages groups by keys that fix every grouping key.

## `#[query]`

```rust
#[query(having = books > $min, order_by = books desc)]
fn prolific(min: i64) -> Vec<BooksPerAuthor>;

#[query(having = count(Book::id) > $min && sum(Book::pages) >= $pages)]
fn prolific_by_count(min: i64, pages: i64) -> Vec<BooksPerAuthor>;

#[query(filter = Book::id > $after, order_by = count() desc)]
fn per_author(after: i64) -> Vec<PerAuthorId>;

#[query(entity = Book, count, filter = pages is_null)]
fn without_pages() -> i64;
```

- A query returning a model with aggregate fields (`Vec<M>`, `Option<M>`,
  `M`, `Paged<M>`, `CursorPage<M>`) is grouped as the model is, and names
  no joins.
- In `filter`, `having` and `order_by`, a bare name is a field of the
  model, `alias::name` a field of a joined part, `Entity::col` a column of
  the base or a global join, and a call (`count()`, `count(col)`,
  `count_distinct`, `sum`, `avg`, `min`, `max`) an aggregate.
- `count` returns the number of matching rows as an `i64`, and with
  `having` the number of groups. `#[query(entity = Book, count, having =
  count() > $n)]` is 1 or 0: without keys, `having` makes one group of
  every row, or none. A `bool` result with `having` says whether that group
  exists.
- `count` can't be combined with `order_by`, `limit` or `offset`.
- A query returning an entity groups only with `having` and `count`; an
  aggregate sort key there doesn't compile.

## The rules a grouped select follows

- **An aggregate stands only in the projection, `HAVING` and `ORDER BY`.**
  In `WHERE`, `ON`, `GROUP BY`, a `SET` or a conflict target it is refused
  (`SourceError::MisplacedAggregate`, naming the clause). An aggregate in a
  `filter`, an aggregate field's handle included, doesn't compile.
  Aggregates don't nest: the argument of an aggregate is a row expression,
  checked at compile time.
- **Functional dependence.** A grouped select reads a column as a grouping
  key, inside an aggregate, or from a table whose whole primary key it
  groups by (`SourceError::UngroupedColumn` otherwise). That last is
  PostgreSQL's rule: each group has one row of that table, so `GROUP BY
  books.id` reads `books.title`, on either side of a join. rupa applies it
  on every backend:
  - MySQL (with `ONLY_FULL_GROUP_BY`) accepts the same in the select list
    and `ORDER BY`, but resolves a bare `HAVING` column against the select
    list only, so there rupa reads such a column in `HAVING` as `MIN(..)`;
    every row of the group holds its one value.
  - SQLite and the memory backend read the group's first row, which is that
    one row.

  So no backend picks an arbitrary row.
- **`HAVING` reads the same sources as `WHERE`.**

## Sums past i64

An integer `SUM` is an `i64` on every backend, and is never approximated:

| backend | a sum past `i64` |
|---|---|
| PostgreSQL | widens to `numeric`, cast back to `bigint`: fails with an out-of-range error |
| MySQL | widens to `DECIMAL`, read back and refused when it doesn't fit an `i64` |
| SQLite | fails with `integer overflow` |
| memory | fails |

A decimal `SUM` keeps the column's decimal and is refused when it exceeds
`Decimal<P, S>`; it is never rounded or read as a float. `AVG` is the one
floating-point aggregate: its values are cast to `double precision` first,
so every backend divides the same way (MySQL's `AVG` of integers would
otherwise be a `DECIMAL` with four more digits).

The full reference is
[`docs/aggregates.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/aggregates.md).
