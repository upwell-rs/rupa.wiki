# Architecture

This page is the short map. The file-by-file walkthrough is
[`docs/architecture.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/architecture.md).

## Crates

```mermaid
flowchart TB
    app["your crate<br/>#[derive(Entity)] · #[repository] · #[query]"]
    macros["rupa-macros<br/>proc-macros: generate builder calls"]
    facade["rupa (facade)<br/>re-exports, cargo features, registry()"]
    core["rupa-core (sans-IO)<br/>Value · IR · Query&lt;R&gt; · builders · traits"]
    sql["rupa-sql<br/>IR → SQL + params · render cache · script lexer"]
    dsl["rupa-dsl-std<br/>built-in DSL functions"]
    migrate["rupa-migrate / rupa-build<br/>migration engine · build-time catalogs"]
    drivers["drivers<br/>tokio-postgres · postgres · rusqlite · mysql · sqlx · memory"]
    db[("database")]

    app --> facade
    app -. expands via .-> macros
    facade --> core & sql & dsl & migrate & drivers
    drivers --> core
    drivers -- "SQL drivers" --> sql
    drivers --> db
```

| crate | owns |
|---|---|
| `rupa` | the facade: re-exports, the feature graph, the driver registry (`dynamic`) |
| `rupa-core` | values, the query IR, typed builders, entity/row/dialect traits, the connection, transaction, pool, portal and lock traits. **No IO.** |
| `rupa-macros` | `Entity`, write-capability derives, `Model`, `Filter`, `table!`, `on!`, `#[query]`, `#[repository]`, `#[dsl::function]` |
| `rupa-sql` | rendering per dialect, the shape-keyed render cache, the script lexer and splitter |
| `rupa-dsl-std` | `ilike`, `lower`, `upper`, JSON helpers and other built-in functions |
| `rupa-migrate` | catalogs, plans, the per-engine session protocols, history, reports and operator commands |
| `rupa-build` | build-script discovery of migration directories, with isolation checks |
| `rupa-driver-*` | binding, reading, error classification, pools, cursors |
| `rupa-conformance` | the shared behaviour suite every driver must pass |
| `rupa-bench` | Criterion and allocation-count benchmarks (unpublished) |

## One call, end to end

```rust
#[repository]
pub trait Users {
    #[query(filter = email == $email)]
    fn by_email(&self, email: &str) -> Result<Option<User>, rupa::DatabaseError>;
}
UsersRepo::new(&pool).by_email("a@b.c")?;
```

1. **Compile time.** `#[derive(Entity)]` emits `Relation`, `Entity`, `FromRow`
   and a typed handle per column. `#[repository]` turns the filter into
   builder code, `select::<User>().filter(User::EMAIL.eq(Placeholder::<&str>::new(0))).optional()`,
   picks `.optional()` from the `Option<User>` return type, and keeps that
   query in a `static StaticQuery` beside the trait, because no argument
   shapes it.
2. **Build, once.** On the first call the `static` builds the
   `Query<Option<User>>`. The email is slot 0 in the IR (`ExprNode::Param`),
   never a value.
3. **Bind.** Each call borrows its arguments as `ValueRef`s (`&str` stays a
   `&str`) and hands the statement and its values (`Bound`) to the
   connection's `Executor::execute_bound`.
4. **Check out.** The pool lends a connection. Typed pools do this without
   allocating.
5. **Render, once per dialect.** The statement is validated (columns belong
   to their sources) and rendered by `rupa_sql::prepare` into a `Prepared`:
   the SQL text and what each placeholder binds. It is kept in the `static`
   per dialect, so later calls look nothing up. (A query built per call,
   such as a builder query or a method whose `$param` shapes the statement,
   goes through the shape-keyed render cache instead: its *shape*, node
   kinds and identifiers with values as placeholders, is looked up in a
   sharded LRU.)
6. **Prepare (cached).** The driver's per-connection prepared-statement cache
   is keyed by the shared SQL text.
7. **Run and decode.** rusqlite, postgres and tokio-postgres bind the
   borrowed values directly; other drivers bind them into a copy of the
   statement. Rows are read by position and decoded into `User`. At most
   two rows are fetched for an `Option`, enough to detect `TooManyRows`.
8. **Errors** are classified by the driver into `ErrorKind`, boxed into
   `rupa::DatabaseError` and converted into the method's error type.

A builder query run with `query.execute(&handle)` takes the same road from
step 4, through the mode trait's `Executor::run`, with the render cache in
step 5. A model with `#[loaded]` fields runs more statements after the
first, on the same connection.

## Modes

```mermaid
flowchart LR
    subgraph static ["default: statically typed"]
        R1["Repo&lt;SqlitePool&gt;"] --> P1["SqlitePool"] --> E1["SqliteExecutor"]
    end
    subgraph dynamic ["feature dynamic"]
        C["DbConfig"] --> REG["rupa::registry()"] --> DB["Database (Arc&lt;dyn DynPool&gt;)"]
        R2["Repo&lt;Database&gt;"] --> DB --> BE["BoxExecutor"] --> E2["any driver's executor"]
    end
```

- `rupa::sync` and `rupa::asynchronous` hold the two modes' traits under the
  same names. `Blocking<E>` adapts a sync engine to the async traits.
- Streaming goes through one driver hook, `Portal::cursor`. Decoding,
  batching and error handling are shared. A `Gate` per connection makes
  statements fail with `Busy` while a stream is open (where the backend
  can't interleave them; today every driver), without locks or system
  calls on the normal path.

## Where to change things

| to change | look in |
|---|---|
| what a query can express | `rupa-core/src/ir/`, `builder/`, `expr.rs` |
| the `#[query]` grammar | `rupa-macros/src/dsl.rs`, `query/` |
| the SQL a dialect gets | `rupa-sql/src/writer/`, `postgres.rs` / `mysql.rs` / `sqlite.rs` |
| caching | `rupa-sql/src/cache/`, [`docs/design/caching.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/design/caching.md) |
| statements built once | `rupa-core/src/prepared/`, `rupa-macros/src/repository/statics.rs`, `rupa_sql::prepare` in `rupa-sql/src/lib.rs`, each driver's `execute_bound` |
| a driver's value mapping | `<driver>/src/value.rs` |
| streaming | `rupa-core/src/fetch/`, `portal/`, `<driver>/src/portal.rs` |
| advisory locks | `rupa-core/src/lock/`, `rupa-sql/src/writer/lock.rs` |
| shared behaviour | `rupa-conformance` |
| a dialect-only schema feature | `rupa-migrate/src/<dialect>/` |
