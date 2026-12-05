# DSL Functions

A DSL function is a Rust function that lowers to SQL per dialect. You call
it like any other expression, from the builders and inside `#[query]`
conditions, and it renders to whatever the connection's dialect needs:

```rust
use rupa::dsl;

select::<User>().filter(dsl::ilike(User::EMAIL, "ada%"))

#[query(filter = dsl::ilike(email, $pattern) && dsl::json_contains(prefs, $prefs), order_by = id)]
fn search(pattern: &str, prefs: serde_json::Value) -> Vec<User>;
```

The built-ins below (from `rupa-dsl-std`, re-exported at `rupa::dsl`) are
written with the same `#[rupa::dsl::function]` macro you use for your own:
nothing about them is special-cased in the grammar or the core.

| function | gate | PostgreSQL | MySQL | SQLite | memory |
|---|---|---|---|---|---|
| [`ilike(s, pattern)`](#ilike) | at render | `s ILIKE p` | `LOWER(s) LIKE LOWER(p)` | `LOWER(s) LIKE LOWER(p)` | eval |
| [`lower(s)`, `upper(s)`](#lower-and-upper) | none | `lower(s)` | `lower(s)` | `lower(s)` | eval |
| [`json_contains(doc, part)`](#json_contains) | compile time: `JsonContainment` | `doc @> part` | `JSON_CONTAINS(doc, part)` | not available | eval |
| [`json_has_key(doc, key)`](#json_has_key) | compile time: `JsonPath` | `jsonb_exists(doc, key)` | `JSON_CONTAINS_PATH(..)` | `json_type(..) IS NOT NULL` | eval |

Every argument that carries data is a bound parameter.

## Gating: at render or at compile time

A function can refuse a dialect two ways:

- **At render.** The lowering takes `dialect: &dyn Dialect` and returns
  `Result<Expr<_>, DslError>`; for a dialect it doesn't support it returns
  `DslError::unsupported(name, dialect)`, and the query fails before it is
  sent. `ilike` works this way.
- **At compile time.** `#[function(requires = Capability)]` makes the
  function available only on dialects with that capability. A
  `#[repository]` over a typed connection whose dialect lacks it doesn't
  compile. `json_contains` and `json_has_key` work this way, and still check
  the dialect at render for the erased `Database`, whose dialect is known
  only at run time.

## ilike

Case-insensitive `LIKE`:

```rust
ilike(dialect, s: Expr<String>, pattern: Expr<String>) -> Result<Expr<bool>, DslError>
```

- PostgreSQL renders `ILIKE`.
- MySQL and SQLite render `LOWER(s) LIKE LOWER(pattern)`. It is a real
  `LIKE` node, so SQLite's `ESCAPE` handling applies. SQLite's `lower`
  folds ASCII only.
- Other dialects are refused at render with `DslError::Unsupported`.
- A [`#[derive(Filter)]`](Filtering-and-Expressions#filter-structs) field
  with `#[filter(ilike = column)]` lowers to this function.

## lower and upper

```rust
lower<T: Text = String>(s: Expr<T>) -> Expr<T>
upper<T: Text = String>(s: Expr<T>) -> Expr<T>
```

Standard SQL, available everywhere. They give back the text type they are
given: `lower` of a `VarChar<64>` column is an `Expr<VarChar<64>>` (so a
MySQL index on it can match), and of a `String` an `Expr<String>`.

```rust
#[query(filter = dsl::lower(email) == $email)]
fn by_email_ci(email: &str) -> Option<User>;
```

The length bound assumes case maps one character at a time, which holds on
MySQL, on PostgreSQL with libc collations and on SQLite (ASCII only). A full
Unicode mapping (PostgreSQL with ICU, the memory backend) can lengthen text
(`ß` to `SS`); such a result fails to decode into a `VarChar<N>` rather than
being cut.

## json_contains

Whether a JSON document contains another (PostgreSQL's `jsonb @>`):

```rust
#[query(filter = dsl::json_contains(prefs, $part), order_by = id)]
fn with_prefs(part: serde_json::Value) -> Vec<User>;

let dark = with_prefs(serde_json::json!({ "theme": "dark" })).execute(&db)?;
```

PostgreSQL renders `doc @> part` and MySQL `JSON_CONTAINS(doc, part)`.
Gated on `JsonContainment`, which SQLite lacks: a repository over SQLite
that uses it doesn't compile.

## json_has_key

Whether a JSON object has a top-level key:

| dialect | renders |
|---|---|
| PostgreSQL | `jsonb_exists(doc, key)` |
| MySQL | `JSON_CONTAINS_PATH(doc, 'one', CONCAT('$."', key, '"'))` |
| SQLite | `json_type(doc, '$."' \|\| key \|\| '"') IS NOT NULL` |

Gated on `JsonPath`. On MySQL and SQLite the key becomes part of a JSON
path, so a key containing `"` isn't supported there.

## Writing your own

```rust
use rupa::dsl::{self, Dialect, DialectId, DslError, Expr, Text, Value};

/// Available everywhere: standard SQL, with an eval for the memory backend.
#[dsl::function(eval = eval_longer_than)]
pub fn longer_than(s: Expr<String>, n: Expr<i64>) -> Expr<bool> {
    Expr::raw_op(">", Expr::<i64>::call("char_length", [s]), n)
}

fn eval_longer_than(args: &[Value]) -> Result<Value, DslError> {
    match args {
        [Value::Text(s), Value::I64(n)] => Ok(Value::Bool(s.chars().count() as i64 > *n)),
        _ => Ok(Value::Null(rupa::SqlType::Bool)),
    }
}

/// Refused at render on dialects without `reverse`.
#[dsl::function(eval = eval_reversed)]
pub fn reversed<T: Text = String>(dialect: &dyn Dialect, s: Expr<T>) -> Result<Expr<T>, DslError>
where
    Expr<T>: Clone,
{
    match dialect.id() {
        DialectId::Postgres | DialectId::MySql => Ok(Expr::call("reverse", [s])),
        other => Err(DslError::unsupported("reversed", other)),
    }
}
```

Then use it as a built-in:

```rust
select::<User>().filter(longer_than(User::EMAIL, 15_i64))

#[query(filter = dsl::ilike(email, $pattern) && longer_than(email, $n), order_by = id)]
fn search(pattern: &str, n: i64) -> Vec<User>;
```

**The building blocks** inside a lowering:

| call | builds |
|---|---|
| `Expr::<T>::call(name, [args])` | `name(args..)` |
| `Expr::raw_op(op, left, right)` | `left op right`, for an operator the DSL has no method for |
| `Expr::<T>::constant(value)` | a constant of the statement, still bound as a parameter |
| the `ExprOps` methods (`.like`, `.eq`, `.is_not_null`, ..) | the ordinary expression nodes, with each dialect's handling |

**What the macro generates**, under the function's name: a function that
takes any `IntoExpr` arguments (columns, values, `$param`s) and returns an
`Expr` whose scope is merged from its arguments, so a call over one table's
columns stays an expression over that table; and a marker type that
implements `DslAvailable<D>` for the dialects it supports.

**Type parameters** (each with a default) type the builder only. Every
instantiation shares one definition: one lowering, run at the defaults, one
statement-cache and checksum identity.

### A lowering never sees a bound value

A statement is rendered once per dialect and bound many times (see
[statements built once](Performance#statements-built-once)), so how a call
lowers can't depend on the values it runs with. An `Expr<T>` parameter is an
expression: the lowering sees whether it is a column, a parameter or a
constant, never the value bound to it.

A parameter of any other type (`&str`, `&[u8]`, or a column type such as
`i64` or `String`) is a **constant** of the statement, which the lowering
reads as its Rust value:

```rust
#[dsl::function(eval = eval_ends_with)]
pub fn ends_with(s: Expr<String>, suffix: &str) -> Expr<bool> {
    Expr::raw_op("LIKE", s, Expr::<String>::constant(format!("%{suffix}")))
}

#[query(filter = ends_with(email, ".io"), order_by = id)]
fn dot_io() -> Vec<User>;
```

- `Expr::constant(value)` makes a constant inside a lowering, such as the
  pattern above or a JSON path prefix. It is part of the statement, and is
  still bound as a parameter, never written into the SQL text.
- A constant given as a `$param` in a repository method
  (`ends_with(email, $suffix)`) makes that method build its statement per
  call, because the statement then depends on the value.
- A parameter that is neither an `Expr<T>` nor a constant type doesn't
  compile ("`PathBuf` can't be a parameter of a DSL function").

### The memory backend needs an eval

The memory backend runs no SQL, so it evaluates a function call with its
`eval = path` function, which takes the argument values and returns the
result (`fn(&[Value]) -> Result<Value, DslError>`). A function without one
fails on `MemoryDb` when the query runs. Every built-in has one.

### Names are checked

- Function and operator names are checked against a conservative character
  set when rendered (`RenderError::InvalidToken`), so a lowering can't
  smuggle SQL text through a name.
- In DDL expressions (a `CHECK`, an index expression, a generated column),
  the target dialect's built-in aggregates, window functions and volatile
  functions are refused. Schema-qualified user functions such as
  `billing.total(a, b)` are left to the database (except PostgreSQL's
  `pg_catalog`).

### Without the macro

A definition can be built by hand with `DslFnDef::new(name, lower)` and
`.with_eval(eval)`. `DslFnDef` is `#[non_exhaustive]` and can't be written
as a struct literal. The macro is the supported path.

## Errors

`DslError` is what a lowering or an eval returns:

| variant | meaning |
|---|---|
| `Unsupported { function, dialect }` | the function has no rendering for this dialect (`DslError::unsupported(..)`) |
| `Arity { function, expected, got }` | called with the wrong number of arguments |
| `NotConstant { function }` | a constant argument's node isn't a constant (a call built by hand with something else in its place) |
| `Constant { function, source }` | a constant holds a value of another type than the parameter's |
| `Other(String)` | anything else, such as an eval given the wrong value types |
