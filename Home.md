# RUPA — Rust Unified Persistence API

RUPA is an explicit, attribute-driven persistence layer for Rust over SQL
databases. You declare entities and repository traits; RUPA writes the
queries, runs them on any driver in either sync or async mode, and gives the
same answer on PostgreSQL, MySQL and SQLite.

```rust
use rupa::prelude::*;

#[derive(Entity, Insertable, Updatable)]
#[entity(table = "users", schema = "app", get, insert, delete)]
struct User {
    #[id(generated)] id: i64,
    email: String,
    nickname: Option<String>,
}

#[repository]
pub trait Users: Send + Sync {
    #[query(filter = email == $email)]
    async fn by_email(&self, email: &str) -> Result<Option<User>, rupa::DatabaseError>;
}

let pool = PgPool::connect(&DbConfig::new("postgres://app@localhost/app")).await?;
let users = UsersRepo::new(&pool);
let ada = users.by_email("ada@example.com").await?;
```

## The five rules

1. **Nothing is inferred from names.** Attributes and types are the whole
   specification: table names, keys, relations, column kinds.
2. **Building a query never does IO.** A query is a plain value
   (`Query<R>`). It is rendered for a dialect, or evaluated in memory, only
   when you run it.
3. **Values are always bound parameters.** That holds inside your own DSL
   functions and JSON paths too. No value is ever spliced into SQL text.
4. **Nothing is generated that you didn't opt into.** An entity has no
   read-by-id, insert, update or delete surface until its `#[entity(..)]`
   names the capability.
5. **A query means the same thing on every backend.** Where engines differ,
   RUPA writes SQL that reproduces PostgreSQL's semantics, or refuses the
   query with a typed error. A shared conformance suite checks every backend.

[Design Decisions](Design-Decisions) explains the reasoning behind each rule.

## Status

RUPA is **pre-1.0**. The current pre-release is `0.1.0-pre.4`, published
from the `release/stable-api` branch. 0.1.0 is the first release whose API we
intend to keep stable. Breaking changes land before 0.1, while they are still
free. See [Roadmap and Status](Roadmap-and-Status) for what is done and what
is still in flight.

Requires Rust 1.100 or newer. Licensed MIT or Apache-2.0.

## Where to start

| If you want to… | read |
|---|---|
| try it in five minutes | [Getting Started](Getting-Started) |
| build a real application, step by step | [Guide: Building an App](Guide-Building-an-App) |
| test without a database server | [Guide: Testing](Guide-Testing) |
| keep data correct under concurrent requests | [Guide: Transactions and Consistency](Guide-Transactions-and-Consistency) |
| keep requests fast | [Guide: Performance](Guide-Performance) |
| map structs to tables | [Entities and Tables](Entities-and-Tables) |
| read exactly what a screen needs, with relations | [Read Models](Read-Models) |
| declare a data-access layer | [Repositories](Repositories) |
| build and run queries | [Queries](Queries), then [filters](Filtering-and-Expressions), [joins](Joins), [aggregates](Aggregates-and-Grouping), [subqueries](Subqueries), [pages](Pagination), [streams](Streaming), [writes](Writes), [raw SQL](Raw-SQL) and [DSL functions](DSL-Functions) |
| pick a driver and feature set | [Backends and Drivers](Backends-and-Drivers), and a page per driver: [tokio-postgres](Driver-tokio-postgres), [postgres](Driver-postgres), [rusqlite](Driver-rusqlite), [mysql](Driver-mysql), [sqlx](Driver-sqlx), [memory](Driver-memory) |
| use transactions, pools, locks and RLS | [Connections and Transactions](Connections-and-Transactions) |
| handle database errors without matching SQLSTATEs | [Error Handling](Error-Handling) |
| evolve a schema safely in production | [Migrations](Migrations) |
| generate entities from your migrations | [Schema Generation](Schema-Generation) |
| understand why RUPA is built this way | [Design Decisions](Design-Decisions) |
| see how a query flows through the crates | [Architecture](Architecture) |
| know what it costs at runtime | [Performance](Performance) |
| compare with Diesel, SeaORM, Toasty, SQLx | [Comparison with other ORMs](Comparison-with-other-ORMs) |

## Deeper reference in the repository

The wiki holds guides and rationale. The exhaustive references live next to
the code and are versioned with it:

- [`docs/architecture.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/architecture.md):
  file-by-file query flow, streaming, transactions and locks.
- [`docs/migrations.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations.md)
  and [`docs/migrations-runbooks.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations-runbooks.md):
  the full migration guide and operator runbooks.
- [`docs/upserts.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/upserts.md),
  [`docs/aggregates.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/aggregates.md),
  [`docs/filters.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/filters.md),
  [`docs/subqueries.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/subqueries.md),
  [`docs/benchmarks.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/benchmarks.md),
  [`docs/design/`](https://github.com/upwell-rs/rupa/tree/release/stable-api/docs/design).
- The runnable [examples](https://github.com/upwell-rs/rupa/tree/release/stable-api/crates/rupa/examples).
  They use SQLite in memory and need no server.
