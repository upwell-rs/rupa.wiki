# Subqueries

A select can stand where an expression does: as the list of an `IN`, under
`EXISTS`, or as a single value. A subquery is typed like any other
expression, and its columns are checked against its own entity. Subqueries
are built with the builders; the `#[query]` grammar doesn't have them.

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

Lateral joins and common table expressions are out of scope.

## Correlated subqueries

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

## A scalar subquery of several rows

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

## MySQL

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


## Refusals

A subquery is refused in DDL: in a `CHECK` constraint, an index expression
or a partial index's filter (`ExprRefusal::Subquery`). Only a select or raw
SQL can be nested; any other statement is refused with
`SubqueryRefusal::Statement`.

The full reference is
[`docs/subqueries.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/subqueries.md).
