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
   builder code, `select::<User>().filter(User::EMAIL.eq(email)).optional()`,
   and picks `.optional()` from the `Option<User>` return type.
2. **Build.** The builder produces a `Query<Option<User>>`. The email enters
   the IR only as a parameter node.
3. **Check out.** The pool lends a connection. Typed pools do this without
   allocating.
4. **Render (cached).** The statement is validated (columns belong to their
   sources), then its *shape* (node kinds and identifiers, with values as
   placeholders) is looked up in a sharded LRU. A hit reuses the SQL text and
   binds this call's values through a recorded binding plan.
5. **Prepare (cached).** The driver's per-connection prepared-statement cache
   is keyed by the shared SQL text.
6. **Run and decode.** Values are bound (text and blobs borrowed where the
   driver allows), rows are read by position, and decoded into `User`. At
   most two rows are fetched for an `Option`, enough to detect `TooManyRows`.
7. **Errors** are classified by the driver into `ErrorKind`, boxed into
   `rupa::DatabaseError` and converted into the method's error type.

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
| a driver's value mapping | `<driver>/src/value.rs` |
| streaming | `rupa-core/src/fetch/`, `portal/`, `<driver>/src/portal.rs` |
| advisory locks | `rupa-core/src/lock/`, `rupa-sql/src/writer/lock.rs` |
| shared behaviour | `rupa-conformance` |
| a dialect-only schema feature | `rupa-migrate/src/<dialect>/` |
