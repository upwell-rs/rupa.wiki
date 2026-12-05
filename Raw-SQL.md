# Raw SQL

When the builders can't say it, write the SQL yourself. Raw SQL is still a
`Query<R>`, run with the same `.execute`, and its values are still bound
parameters. What you give up is portability and checking: rupa sends the
text as written to whatever dialect the connection speaks.

## The builder

```rust
use rupa::prelude::*;

raw().sql("UPDATE counters SET n = n + 1 WHERE id = ").bind(7_i64).affected();   // Query<u64>
raw().sql("DELETE FROM sessions WHERE expired").build::<bool>();                 // any row written
raw().sql("SELECT id, email FROM users WHERE active").rows::<Vec<Contact>>();    // decoded rows
```

| method | does |
|---|---|
| `sql(fragment)` | appends a `&'static str` fragment |
| `bind(value)` | appends a bound parameter, rendered as the dialect's placeholder (`$1`, `?`) |
| `bind_value(Value)` | appends an untyped `rupa::Value` |
| `bind_param::<B, _>(value)` | binds a parameter-like value (`&str`, `&T`, `T`) typed as `B`; panics when given an expression such as a column |
| `rows::<R>()` | finishes as a row-returning query (`Vec<T>`, `Option<T>`, `T`) |
| `build::<R>()` | finishes as an affected-row result, `u64` or `bool` |
| `affected()` | `build::<u64>()` |

- **Name the result type** in `rows::<R>()` or `build::<R>()`, or in the
  query's own type: `execute` can't infer it from how its result is used.
- **Rows decode by position**, in the order the row type declares its
  columns. Select exactly those columns, in that order.
- **Only static text.** `sql` takes a `&'static str`, so SQL text can come
  only from literals and constants in your code; runtime values go through
  `bind`. Building SQL with `format!` doesn't compile.

## In `#[query]` and repositories

```rust
#[query(sql = "SELECT id, email, nickname, active, created, prefs FROM app.users WHERE email = $email")]
fn raw_by_email(email: &str) -> Vec<User>;

#[query(sql = "UPDATE app.users SET active = false WHERE id = $id")]
fn deactivate(id: i64) -> u64;
```

Placeholders are named after the function's parameters and rendered per
dialect, so the same text binds as `$1` on PostgreSQL and `?` on MySQL and
SQLite. A positional `$1` is a compile error ("use named parameters"). The
return type picks the terminal as for any declared query; `sql` can't be
combined with `filter`, `order_by`, `limit` or `offset`.

## Raw SQL inside a typed query

A raw query finished with `rows::<Vec<T>>()` can stand where a subquery
does: under `exists` / `not_exists`, and, when `T` is one column such as
`i64`, as the list of an `IN` or under `scalar`; see
[Subqueries](Subqueries). Only a select or raw SQL nests; any
other statement is refused with `SubqueryRefusal::Statement`.

## Running a script

`raw().sql` sends one statement. To run a file of DDL, split it with the
SQL script parser, which knows each dialect's quoting, comments and dollar
quotes, and run each statement. This is how the examples create their
schema:

```rust
use rupa::drivers::sqlite::SqlitePool;
use rupa::sql::script::{Grammar, Script};
use rupa::{DbConfig, Execute as _, raw};

pub fn open(schema: &'static str) -> Result<SqlitePool, Box<dyn std::error::Error>> {
    let pool = SqlitePool::connect(&DbConfig::new("sqlite::memory:"))?;
    for statement in Script::parse(schema, Grammar::Sqlite)?.statements() {
        raw().sql(statement).affected().execute(&pool)?;
    }
    Ok(pool)
}
```

`Grammar` has `Postgres`, `MySql(..)` and `Sqlite`. For real schemas, use
[migrations](Migrations) instead: they track what ran and refuse drift.
Some drivers also run a multi-statement script directly; see the
[driver pages](Backends-and-Drivers).

## When to reach for it

- A feature rupa has no builder for: lateral joins, CTEs, window functions
  beyond `COUNT(*) OVER ()`, vendor statements.
- Before that, check [DSL functions](DSL-Functions): a single SQL function
  or operator is better written once as a typed `#[function]` than as raw
  text at every call site.
- rupa can't check raw text against your entities, and trusts its result
  shape. Keep each raw query near a test that runs it on the real backend.
