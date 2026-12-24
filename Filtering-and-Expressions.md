# Filtering and Expressions

A filter is a typed boolean expression. Column handles carry their Rust
type and their table, so a comparison of the wrong type, or a column of a
table the query doesn't read, doesn't compile. Every value becomes a bound
parameter; it is never written into the SQL text.

## Filtering a select

```rust
let adults = select::<User>()
    .filter(User::ACTIVE.eq(true))
    .filter(User::AGE.ge(18))                 // repeated filters are ANDed
    .all();

let by_title = select::<Book>()
    .filter_opt(title.map(|t| Book::TITLE.eq(t)))   // None adds nothing
    .all();
```

`filter_opt` takes an `Option` of a condition, for one optional input. For
a search form with many optional criteria, derive a [filter](#filter-structs).

## Expressions

```rust
User::EMAIL.eq("ada@example.com")
User::AGE.gt(18).and(User::AGE.lt(65))
User::AGE.lt(18).or(User::AGE.ge(65))
!User::ACTIVE.eq(true)
User::NICKNAME.is_null()
User::NICKNAME.is_not_null()
User::ID.in_([1, 2, 3])                       // or a one-column subquery, see Subqueries
User::ID.not_in([4, 5])
User::EMAIL.like("%@example.com")
User::NAME.cast::<VarChar<32>>()               // text cut to its first 32 characters
rupa::dsl::ilike(User::EMAIL, "%@EXAMPLE.COM")   // see DSL Functions
rupa::dsl::lower(User::NAME).eq("ada")
```

| method | SQL |
|---|---|
| `eq ne lt le gt ge` | `= <> < <= > >=` |
| `like(pattern)` | `LIKE pattern`, case-sensitive on every backend (`\` escapes) |
| `in_(list or query)`, `not_in(..)` | `IN (..)`, `NOT IN (..)`; an empty list is `FALSE` / `TRUE` |
| `is_null()`, `is_not_null()` | `IS NULL`, `IS NOT NULL` |
| `cast::<VarChar<N>>()` | text as bounded text, cut to its first `N` characters on every dialect |
| `asc()`, `desc()` | sort keys for `order_by` |
| `.and(..)`, `.or(..)`, `!` | `AND`, `OR`, `NOT` |
| `unscoped()` | drops the compile-time table check (dynamic columns) |

- **Comparisons need `Comparable` types.** JSON documents aren't, because
  "less than" on JSON means different things on each engine. `is_null` is
  always available.
- **`Option<T>` columns compare with `T`.** `User::NICKNAME.eq("ada")` is
  fine; `NULL` never equals anything, so test it with `is_null`.
- **Text functions keep their input type.** A function that can change a
  string's length (concatenation) doesn't claim a bound; write
  `.cast::<VarChar<N>>()` to state one. That cast is the only one on
  expressions: it keeps the first `N` characters (`CAST(.. AS varchar(N))`
  on PostgreSQL, `LEFT(..)` on MySQL, `substr(..)` on SQLite), so MySQL can
  index the result. A JSON path has its own `cast::<T>()`.
- **`LIKE` is case-sensitive everywhere** (SQLite gets
  `PRAGMA case_sensitive_like` on the rusqlite driver; MySQL follows the
  column's collation). Use `ilike` for a case-insensitive match.

## An expression knows its table

`Expr<T, S>` carries the type of its value and its *scope*: the table it
reads. `User::ID.eq(5)` is an `Expr<bool, User>`.

- `select::<User>().filter(Post::ID.eq(5))` doesn't compile, where it would
  otherwise quietly become `users.id = $1`.
- Mixing two tables in one expression (`User::ID.eq(Post::ID)`) doesn't
  compile either. [Joins](Joins) scope their conditions to the join's
  sources, through closures over source handles.
- `.unscoped()` opts out of the compile-time check, for dynamic columns
  (`Column::dynamic`). Mixing an unscoped expression into a scoped one makes
  the result unscoped. The run-time check still refuses a column of another
  table before the query runs (`SourceError::ForeignColumn`).

## JSON paths

A JSON column (`Json<T>`, or a field marked `#[column(json)]`) has paths into it.
Every key is a `&'static str`, and a missing key yields SQL `NULL`, so a
path's value is always nullable:

```rust
User::PREFS.path("theme").text().eq("dark")               // ->> as text
User::PREFS.path("limits").key("daily").cast::<i64>().gt(100)
User::PREFS.path("tags").index(0).text().eq("admin")
User::PREFS.path("theme").is_in(["dark", "dim"])
User::PREFS.path("theme").like("d%")
User::PREFS.path("theme").is_null()                        // missing or JSON null
User::PREFS.is_null()                                      // the column is SQL NULL
```

| path method | gives |
|---|---|
| `key(k)`, `index(n)` | one step further in |
| `text()` | `Expr<Option<String>>` |
| `json()` | `Expr<Option<serde_json::Value>>` |
| `cast::<T>()` | `Expr<Option<T>>` |
| `is_in(list)`, `like(p)`, `is_null()` | a condition (`compare(op, v)` takes an IR `BinOp`) |

On MySQL `->>` is written with `JSON_TYPE`, so a JSON `null` reads as SQL
`NULL` there too; the memory backend refuses `->>` on an object or array.
For containment and key tests, use [`json_contains`](DSL-Functions#json_contains)
and [`json_has_key`](DSL-Functions#json_has_key).

## Filters in `#[query]`

In `#[query]` attributes and [repositories](Repositories), conditions use a
small Rust-like grammar:

```rust
#[query(filter = active == $active && prefs.theme == $theme,
        order_by = created_at desc, limit = 50)]
fn active_by_theme(active: bool, theme: &str) -> Vec<User>;

#[query(filter = (role == "admin" || role == "owner") && !(email like "%@test.%"))]
fn staff() -> Vec<User>;

#[query(filter = deleted_at is_null && id in $ids)]
fn live(ids: &[i64]) -> Vec<User>;

#[query(filter = rupa::dsl::ilike(email, $pattern))]
fn search(pattern: &str) -> Vec<User>;
```

- Operators: `||`, `&&`, `!`, `==`, `!=`, `<`, `<=`, `>`, `>=`, `in`,
  `like`, postfix `is_null`.
- A bare name is a field of the entity (or of the model the result names);
  `prefs.theme` is a JSON path; `Entity::field` names a column of a joined
  table; `alias::field` walks a model's joins.
- `$name` binds a method parameter, literals are written in place (and
  still bound), and `path(args)` calls a DSL function.
- A whole `$filter` that is a `#[derive(Filter)]` value is a condition.

Names are resolved by rustc, not by string matching: a misspelled column is
a `no field` error on the token you wrote.

## Filter structs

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

#[query(filter = $filter && published == true, order_by = id)]
fn published(filter: &BookFilter) -> Vec<Book>;
```

- **Plain fields are required.** A plain `T` field always adds its
  condition, for criteria every search has (the tenant, the shelf). An
  `Option<T>` field adds its condition only when it is `Some`.
- **Every field names its operator**: `eq`, `ne`, `lt`, `lte`, `gt`,
  `gte`, `like`, `ilike`, `is_in`, `is_null`, `with` and `flatten`.
  Nothing is inferred from field names. A value of the wrong type, or an
  unknown column, doesn't compile.
- **Empty lists.** An empty `is_in` list on an `Option` field adds no
  condition, so a form with no status ticked shows every status. On a
  required field an empty list matches no row (`IN ()` renders as
  `FALSE`), as an allow-list should: an empty list of the ids a user may
  see must not show every row. `empty = absent` or `empty = match_none`
  picks either rule explicitly.
- **An empty filter is `TRUE`.** With no required field and nothing set,
  the filter adds no `WHERE` clause.
- **Joins.** A field may read a joined entity's column
  (`#[filter(eq = Author::name)]`). Such a filter only compiles in a query
  that has that join.

[`docs/filters.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/filters.md)
has the full reference.
