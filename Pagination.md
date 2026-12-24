# Pagination

Three kinds of page, for three kinds of screen:

| page | for | result |
|---|---|---|
| `page(Page)` | "next/previous" with offsets | `Vec<T>` |
| `page(Page).paged()` | "page 3 of 12" | `Paged<T> { items, total, page }` |
| `after(cursor).limit(n).cursor_page()` | infinite scroll, deep pages | `CursorPage<T> { items, next }` |

All three work on entities, [joins](Joins), [read models](Read-Models) and
grouped models (where they page groups).

## Offset pages

```rust
select::<Book>().order_by(Book::ID.asc()).page(Page::number(3, 20)).all();

#[query(filter = $filter, order_by = id, page = $page)]
fn page_of(filter: &BookFilter, page: Page) -> Vec<Book>;
```

`Page` is a limit and an offset: `Page::first(20)`, `Page::number(3, 20)`
(1-based), `page.next()`. It is stable only over an `order_by` that ends in
a unique key. `.limit(n)` and `.offset(n)` set the two directly.

## Pages with a total

```rust
#[query(filter = $filter, order_by = id, page = $page)]
fn search(filter: &BookFilter, page: Page) -> Paged<Book>;

let found = select::<Book>()
    .filter(&filter)
    .order_by(Book::ID.asc())
    .page(Page::number(3, 20))
    .paged()
    .execute(&db)?;
let more = found.has_next();
```

`Paged<T>` holds the page's items, the `total` over every page (an `i64`,
like every count) and the `page` it was cut with. The total is a window
column selected after the page's columns, so it counts the rows in the same
statement and the same snapshot:

```sql
SELECT "id", "title", COUNT(*) OVER () FROM "books" WHERE .. ORDER BY "id" LIMIT $1 OFFSET $2
```

- **Past the end.** A page past the end has no row to carry the total, so
  `execute` runs a second statement, `SELECT COUNT(*)` with the same filter
  and joins and no order, limit or offset. It runs on the same connection:
  inside a transaction on that transaction, and on a pool on the same
  checkout as the page. The first page of a positive limit never needs it:
  if it is empty, nothing matches.
- **No limit.** Without a limit the page is every row from the offset on,
  with the same total, and its `page.limit` is `u64::MAX`.
- **Joins and groups.** Joins page with a total (`Paged<(Book, Author)>`,
  or a model over a join). A model with aggregate fields pages its groups:
  windows run after `GROUP BY` and `HAVING`, so `COUNT(*) OVER ()` counts
  groups, and the count past the end wraps the grouped select.
- **No cursor.** A cursor page has no offset, so a total of it means
  nothing. `#[query]` refuses `after` with a `Paged<T>` result; a builder
  with `after` fails before it runs with
  `ResultError::Paged(PagedError::AfterCursor)`.
- **Running statements yourself.** `Query::finish` returns the result, or
  the count statement to run next (`Step::Then`). `Query::decode` alone
  refuses a page it can't count with `PagedError::Uncounted`.

## Cursor pages

A keyset cursor starts the next page strictly after the last row of this
one, so a deep page costs the same as the first and rows inserted meanwhile
are neither repeated nor skipped.

```rust
#[query(order_by = published desc, order_by = id, after = $after, limit = 20)]
fn newest(after: Option<&Cursor>) -> CursorPage<Book>;

let page = newest(None).execute(&db)?;
let more = match &page.next {
    Some(next) => newest(Some(next)).execute(&db)?.items,
    None => Vec::new(),
};
```

With the builder: `.order_by(..)`, `.after(cursor.as_ref())`, `.limit(n)`,
then `.cursor_page()`.

- `CursorPage { items, next }` holds at most `limit` rows and, when more
  follow, the `Cursor` of the last one. The query fetches `limit + 1` rows
  to know.
- A `Cursor` is opaque, URL-safe text (`Display`, `FromStr`, serde) that
  encodes the sort-key values of a row. Those values are always bound as
  parameters.
- A cursor page has no total.

### Keyset rules

The `order_by` keys must hold the primary key or a unique key whose columns
are `NOT NULL`, so no two rows share a position.

- In `#[query]` that is a compile error, over entities and tuple joins.
- A builder's query (and a `#[query]` over a model, or one whose join
  compile time can't see) is refused when it is built, before it runs, with
  `CursorError::NotUnique` (in `ResultError::Cursor`).
- JSON, enum, composite, array and set columns can't be sort keys of a cursor.

The condition after a cursor is a row-value comparison (`(a, b) > ($1,
$2)`) when every key sorts in the same direction and none is nullable.
Otherwise it expands to `a > $1 OR (a = $1 AND b > $2)`. A nullable key
follows PostgreSQL's order on every backend: `NULL`s last ascending, first
descending.

### Cursor pages over joins

A join's keys are columns of any source, and together they must fix the row
of every source. Keys fix a source's row when they hold its primary key or
a `NOT NULL` unique key, or when a join condition equates such a key with
values that are fixed (functional dependence). So a child joined to the
parent its foreign key references pages by the child's key alone:

```rust
let page = select::<Review>()
    .join::<Item>()
    .inner()
    .order_by(|(review, _)| review.col(Review::ID).asc())
    .after(cursor.as_ref())
    .limit(20)
    .cursor_page();
```

- An `INNER JOIN` and a `LEFT JOIN` both qualify: each child row meets at
  most one parent row, because the parent's key is unique.
- Dependence follows chains: a chapter's key fixes its book, and the book's
  reference fixes its author.
- It never runs from a parent to its children. `Item ⋈ Review` sorted by
  the item's key alone is refused, as an item has many reviews; add the
  review's key:

```rust
let page = select::<Item>()
    .join::<Review>()
    .left()
    .order_by(|(_, review)| review.col(Review::STARS).desc())
    .order_by(|(item, _)| item.col(Item::ID).asc())
    .order_by(|(_, review)| review.col(Review::ID).asc())
    .after(cursor.as_ref())
    .limit(20)
    .cursor_page();
```

A `#[derive(Model)]` needn't read its keys: a key it lacks is selected
after its fields.

### Cursor pages over groups

Groups page by cursor over the fields of a model with aggregate fields. The
keys must fix every grouping key: a grouping key is fixed when it is a sort
key, or a column of a source the sort keys fix. A key may be an aggregate;
then the condition after the cursor goes in `HAVING` instead of `WHERE`.

### Cursors are checked, not trusted

A cursor carries a fingerprint of its tables, how they are joined (or the
fields of its groups) and its sort keys, plus a checksum. Running it with
another order, or after it was altered or truncated, fails before anything
runs with `ResultError::Cursor`: `OtherQuery`, `Malformed`, or a key count
or type that doesn't match.

- The fingerprint leaves the filter out on purpose, so a refined search can
  keep scrolling.
- The checksum catches mistakes, not forgery. A cursor is a position, not a
  credential, so filter by what the caller may see. Opt-in HMAC-signed
  cursors are planned (#206).

## Paging models with `#[loaded]` fields

Paging applies to the base rows: `Paged<Author>` and `CursorPage<Author>`
page authors, and each author on the page gets its loaded rows. See
[Read Models](Read-Models#loaded-relations).

The full reference is
[`docs/filters.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/filters.md).
