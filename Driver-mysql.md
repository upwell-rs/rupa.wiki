# Driver: mysql (MySQL, sync)

The synchronous MySQL driver on the [`mysql`](https://docs.rs/mysql) crate,
pooled on r2d2. It blocks the calling thread for each round trip, so in
async code prefer the [sqlx MySQL backend](Driver-sqlx). Both store values
the same way and pass the same conformance suite.

Crate: `rupa-driver-mysql`. Facade path: `rupa::drivers::mysql`.
MySQL 8.0.19 or newer (8.0 and 8.4 are tested).

## Cargo features

```toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["mysql", "tls-rustls"] }
```

| feature | what it gives |
|---|---|
| `mysql` | this driver, sync mode and the r2d2 pool |
| `tls-rustls` | TLS on rustls, configured in the URL (`?require_ssl=true`) |
| `decimal` | `Decimal<P, S>` as `DECIMAL(P, S)` |
| `migrations` | the migration session (named locks, non-transactional migrations only) |
| `dynamic` | registers the driver as `mysql` for `mysql:` URLs |

## Connecting

```rust
use rupa::DbConfig;
use rupa::drivers::mysql::MySqlPool;

let pool = MySqlPool::connect(&DbConfig::new("mysql://app:secret@db:3306/app"))?;
```

URLs are anything `mysql::Opts::from_url` parses.

| `MySqlOptions` | default | effect |
|---|---|---|
| `statement_cache_size` | 32 (the `mysql` crate's) | server-side prepared statements per connection |
| `init` | none | statements run on every new connection, e.g. `"SET time_zone = '+00:00'"` |

**Selecting it at run time.** `driver = "mysql"` picks this driver. A
`mysql:` URL *with options but no `driver` tag* is read as `sqlx-mysql`,
the preferred MySQL driver; without options and tag the registry picks the
first registered driver for the scheme. Name the driver when you want this
one:

```toml
[database]
url = "mysql://app:secret@db:3306/app"
driver = "mysql"
init = ["SET time_zone = '+00:00'"]
```

To build the pool yourself use `MySqlManager::new(opts)` or
`MySqlManager::with_options(opts, options)` and
`MySqlPool::new(manager, &PoolConfig)`. One connection:

```rust
use rupa::drivers::mysql::{MySqlExecutor, found_rows};

let db = MySqlExecutor::connect(mysql::Opts::from_url(url)?)?;
// or, from a connection you open yourself:
let db = MySqlExecutor::new(mysql::Conn::new(found_rows(mysql::Opts::from_url(url)?))?);
```

**`CLIENT_FOUND_ROWS` is required.** rupa reproduces PostgreSQL's results,
and an `UPDATE` must report *matched* rows, not changed ones, for its
`bool` and count results to mean the same. `connect` and the pool set the
flag; a connection passed to `MySqlExecutor::new` must have been opened
with it (`found_rows` adds it).

`MySqlExecutor::script(sql)` runs a multi-statement script, for schema
setup in tests.

## Type mapping

| Rust type | column type (migrations) | travels as |
|---|---|---|
| `bool` | `BOOLEAN` (`TINYINT(1)`) | integer |
| `i16` / `i32` / `i64` | `SMALLINT` / `INT` / `BIGINT` | integer |
| `f32` / `f64` | `FLOAT` / `DOUBLE` | float |
| `String` / `VarChar<N>` | `LONGTEXT` / `VARCHAR(N)` | text |
| `Vec<u8>`, `Bytes` / `VarBinary<N>` / `[u8; N]` | `LONGBLOB` / `VARBINARY(N)` (max 65 535) / `VARBINARY(N)` with an `=` length check | bytes |
| `Uuid` | `CHAR(36)` | text |
| `NaiveDate` / `NaiveTime` | `DATE` / `TIME(6)` | |
| `NaiveDateTime` / `DateTime<Utc>` | `DATETIME(6)` | `DateTime<Utc>` as UTC |
| JSON (`Json<T>`, or `#[column(json)]`) | `JSON` | text |
| `Decimal<P, S>` (`decimal`) | `DECIMAL(P, S)` | text |
| an `EnumValue` enum | `ENUM(..)`, `utf8mb4_bin` | text |
| `EnumSet<E>` (`enumset`) | `SET(..)` | the labels |

Composites and arrays are refused in a migration; use `#[column(json)]`.

Decimal precision is capped at 65 by MySQL (and at 28 by `rust_decimal`).

## Semantics and capabilities

Capabilities: `JsonPath`, `JsonContainment`, `Savepoints`,
`ReadOnlyTransactions`, `AdvisoryLocks`. No `RETURNING`, so
`returning_one()`/`returning_all()` and `#[query(insert, returning)]` fail
when rendered; no native row-level security.

How rupa writes PostgreSQL semantics in MySQL:

- `NULLS LAST` / `NULLS FIRST` are emulated with an `(x IS NULL)` sort key.
- An `OFFSET` without a limit gets an unbounded `LIMIT`.
- `->>` uses `JSON_TYPE`, so a JSON `null` reads as SQL `NULL`.
- There is no `CAST(.. AS BOOLEAN)`: a JSON value is true when its text is
  `true` or `1`. Decimal casts are `DECIMAL(65, 30)`, since a bare
  `DECIMAL` is `DECIMAL(10, 0)` and rounds.
- A `HAVING` that reads a functionally dependent column outside an
  aggregate reads it as `MIN(..)`; MySQL resolves a bare one against the
  select list only, and every row of the group holds the same value.
- [`ilike`](DSL-Functions#ilike) renders `LOWER(a) LIKE LOWER(b)`;
  [`json_contains`](DSL-Functions#json_contains) renders `JSON_CONTAINS`.

**Collation decides text comparison.** Equality, ordering and `LIKE`
follow the column's collation. MySQL's default `utf8mb4_0900_ai_ci` is
case- and accent-insensitive, unlike PostgreSQL. Use `utf8mb4_bin` on
columns where that matters.

## Transactions

`begin` returns a `MySqlTx`; `begin` on it opens a savepoint; a dropped
`MySqlTx` rolls back immediately (or, if that fails, before the next
statement).

| `TxOptions` | MySQL |
|---|---|
| default | `START TRANSACTION` |
| `.isolation(level)` | `SET TRANSACTION ISOLATION LEVEL …` then `START TRANSACTION` |
| `.read_only()` | `START TRANSACTION READ ONLY` |
| `.snapshot()` | `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ`, then `START TRANSACTION WITH CONSISTENT SNAPSHOT, READ ONLY`; a given level wins |

The driver doesn't use the multi-statement protocol, so a begin that
renders as two statements is sent one by one. The isolation level applies
to that transaction only, whatever the session's level.

**Advisory locks** are MySQL named locks (`GET_LOCK`), which belong to the
session. The executor releases a transaction-scoped one right after its
transaction commits or rolls back (or its savepoint is rolled back), so it
behaves like PostgreSQL's `pg_advisory_xact_lock`.

## Streaming and busy

`MySqlExecutor` and `MySqlTx` are portals, read through a `MySqlCursor`:

- Rows are read from the wire as you iterate, and batches are grouped on
  the client. MySQL's server-side cursors aren't exposed by the `mysql`
  crate, so the server sends the whole result and the client reads it a row
  at a time.
- **A stream dropped early drains the rest** of the result from the wire
  before releasing the connection (the protocol can't stop a result). The
  connection stays clean, but the drop takes as long as reading the rest.
  Put a `limit` on queries you may abandon.
- While a cursor lives, the executor's other statements fail with
  `TxError::Busy` on any thread, without waiting.
- **A model with `#[loaded]` fields reads the rest of its base result into
  memory** before the first loads run, then serves the rows from there:
  MySQL answers one statement at a time and has no cursor a statement could
  run between batches. The children still load a batch at a time, but
  memory grows with the whole base result. Outside a transaction the cursor
  owns a `REPEATABLE READ READ ONLY` transaction with a consistent snapshot,
  rolled back when it is dropped. For a large loaded result, read it a
  [cursor page](Pagination) at a time instead. See
  [Streaming](Streaming#models-with-loaded-fields).

## Statements built once

Rendered SQL is cached by shape, and the `mysql` crate keeps prepared
statements per connection (32 by default). Repository statements built once
are bound per call through the default path, which copies the call's
values into the statement first; a borrowed-binding override for this
driver is tracked in #258.

## Parameter limits

65 535 parameters per statement. `#[loaded]` children are chunked under the
limit; a multi-row insert is one statement.

## Refusals and quirks

**Upserts.**

- The conflict target must be a provable unique key of the entity
  (`unique_keys`), or the upsert is refused with `AmbiguousTarget`: MySQL's
  `ON DUPLICATE KEY UPDATE` fires on any unique key.
- rupa uses the row alias form (`AS rupa_excluded`, MySQL 8.0.19).
- `affected()` counts an inserted, skipped or unchanged row as 1 and an
  updated row as 2. `outcome()` and a `bool` result of a `do_nothing` are
  refused (`OutcomeUnknown`): MySQL's count of 1 can't tell them apart.
  `returning_*` needs `RETURNING`, which MySQL lacks.
- A table named `rupa_excluded` collides with the row alias
  (`ReservedTable`).
- An assignment that reads a column assigned before it is refused
  (`AssignmentOrder`), since MySQL evaluates assignments left to right.
- Concurrent upserts can deadlock (error 1213, `ErrorKind::Conflict`, so
  `is_retryable()`).

See [Writes](Writes#upserts).

**Subqueries.** MySQL refuses a `LIMIT` inside `IN (..)` (error 1235) and a
write whose subquery reads its own target (error 1093). rupa writes both as
derived tables:

```sql
DELETE FROM `app`.`books`
WHERE `id` IN (SELECT * FROM (SELECT `id` FROM `app`.`books` WHERE `price` > ?) AS `t0`)
```

A *correlated* subquery of an `UPDATE` or `DELETE` that reads the target
has no correct MySQL form and is refused
(`SubqueryRefusal::CorrelatedWriteTarget`). See [Subqueries](Subqueries#mysql).

**Schema (migrations).**

- DDL commits implicitly, so only non-transactional migrations run here.
- No partial indexes (`IndexRefusal::Partial`); no hash, GIN or GiST.
- Unbounded text, bytes and JSON can't be keys or indexed without a length
  (`Unindexable`, `IndexRefusal::Unbounded`): use `VarChar<N>`.
- `CHECK` constraints can't name an auto-increment column (error 3818,
  `AutoIncrementColumn`) or a column with a `CASCADE`/`SET NULL`
  referential action (error 3823, `ReferentialActionColumn`). A key over a
  length-checked column is refused (`LengthCheckedKey`).
- A backslash in a DDL string literal is refused.
