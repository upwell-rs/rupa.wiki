# Error Handling

RUPA's errors are typed all the way down. A driver error is classified once,
by the driver, into a portable `ErrorKind`. Your code then decides what to do
without matching on SQLSTATEs, MySQL error numbers or SQLite result codes.

## `rupa::DatabaseError`

Repository methods and query execution return `rupa::DatabaseError`, or any
error type with `From<rupa::DatabaseError>`:

```rust
#[derive(Debug, thiserror::Error)]
enum SignupError {
    #[error("that email is taken")]
    Taken,
    #[error(transparent)]
    Database(#[from] rupa::DatabaseError),
}
```

## Classify with `kind()`

```rust
use rupa::{ConstraintKind, ErrorKind};

match accounts.create(&new_account).await {
    Err(e) if e.kind() == ErrorKind::Constraint(ConstraintKind::Unique) => Err(SignupError::Taken),
    Err(e) if e.is_retryable() => retry().await,
    other => Ok(other?),
}
```

The kinds form a small tree:

| kind | causes | what it means |
|---|---|---|
| `NotFound` | | `.one()` matched no row |
| `TooManyRows` | | `.one()` / `Option<T>` matched more than one, or a [scalar subquery](Subqueries#a-scalar-subquery-of-several-rows) returned several rows |
| `Constraint(_)` | `Unique`, `ForeignKey`, `NotNull`, `Check`, `Exclusion`, `Any` | the write breaks an integrity rule. Retrying fails the same way. |
| `Conflict(_)` | `Deadlock`, `Serialization`, `Any` | lost to a concurrent transaction. `is_retryable()` is true. |
| `Connection(_)` | `Refused`, `Closed`, `TooManyConnections`, `Auth`, `Tls`, … | the connection could not be opened, was lost, or couldn't be checked out |
| `Timeout(_)` | `Statement`, `Lock`, `Transaction`, `IdleInTransaction`, `IdleSession`, `Connect`, … | a wait ran out |
| `Cancelled` | | cancelled on request (`pg_cancel_backend`, `KILL QUERY`, `sqlite3_interrupt`) |
| `Other` | | anything else |

Each group ends in `Any`, for a cause the backend didn't report. Match the
group (`ErrorKind::Constraint(_)`) unless you need the exact cause. All these
enums are `#[non_exhaustive]`, so new kinds can be added without breaking
your `match`. Always include a wildcard arm.

## What the database named

```rust
if let Some(name) = e.constraint() { /* "users_email_key" */ }
e.table();
e.column();
```

These are borrowed from the driver's error. For anything finer, the driver's
own error stays reachable with `e.downcast_ref::<PgError>()`.

## Row and decoding errors

Reading a row fails in two places, and each has a structured error, not a
string.

**The driver can't read a column: `RowError`.**

- `IndexOutOfRange`: the row has fewer columns than the query projected
- `Mismatch`: the database type is never read as the expected type
- `OutOfRange`: an integer doesn't fit (an `i64` into an `i32`)
- `Invalid`: the value failed to parse (text that isn't UTF-8, a UUID or a
  date), with the parser's error as `source()`
- `Read`: the driver library failed, with its error as `source()`
- `NotEnabled`: the type is behind a cargo feature you didn't enable

Each one names the column index, the type it was read as, and what the
column held (the database's type name, where the driver knows it).

**A value can't become the field's type: `DecodeError`.** It is a struct:
`column()` names the field's column when known, and `reason()` returns a
`DecodeReason`:

| reason | what happened | `source()` |
|---|---|---|
| `Mismatch { expected, found }` | a value of another SQL type | |
| `Null { expected }` | `NULL` for a field that isn't an `Option` | |
| `TextTooLong(_)` | text longer than its `VarChar<N>` | `TooLong` |
| `BytesTooLong(_)` | bytes longer than their `VarBinary<N>` | `BytesTooLong` |
| `BytesLength { expected, len }` | another length than an `[u8; N]` field | |
| `Decimal(_)` | too many digits for a `Decimal<P, S>` | `DecimalError` |
| `UnknownLabel` | an enum or set label the Rust enum doesn't have | |
| `UnknownBit` | a stored set bit the Rust enum doesn't have | |
| `NullElement` | a `NULL` in an array read into a `Vec` of a type without `NULL` | |
| `Json(_)` | a JSON document that doesn't deserialize into the field | `serde_json::Error` |
| `Other(_)` | your `ScalarColumn` refused it with its own error | that error |
| `Message(_)` | your `ScalarColumn` refused it with a message | |

`source()` is the library's own error, so you can downcast to it:

```rust
use std::error::Error as _;
use rupa::{DecodeReason, ResultError};

if let Some(ResultError::Decode(d)) = e.downcast_ref::<ResultError>() {
    if let DecodeReason::Json(_) = d.reason() {
        let json = d.source().and_then(|s| s.downcast_ref::<serde_json::Error>());
    }
}
```

In your own `ScalarColumn` implementation, refuse a value with
`DecodeError::other(parse_error)` so callers get the same; use
`DecodeError::new("..")` only when no error type describes the problem.

**Values stay out of the messages where possible.** A type mismatch names
only the types; it doesn't copy the value with `Debug`. Error messages are
often logged, and the value might be a password hash or personal data.
Range errors do print the number that didn't fit (an integer in
`OutOfRange`, a decimal in `DecimalError`), and a parser's own error may
quote what it parsed.

Errors in a [stream](Streaming) keep the driver's typed error too:
a division by zero on row three of a PostgreSQL stream is a `PgError::Db`
with its SQLSTATE, the same error the buffered path returns.

A [`#[loaded]`](Read-Models#loaded-relations) `Option<M>` field that
finds more than one row for its parent fails with
`ResultError::Load(LoadError::TooManyChildren)`.

## Connection and configuration errors

Turning a `DbConfig` into a pool (`rupa::connect`, or a driver's
`connect`) fails with a `ConnectError`, and each cause is its own variant:

| variant | cause |
|---|---|
| `UnknownDriver { name, available }` | `driver = ".."` names no registered driver |
| `UnknownScheme { scheme, available }` / `MissingScheme { url }` | no driver accepts the URL's scheme, or the URL has none |
| `SchemeNotAccepted { driver, scheme, accepted }` | the configured driver doesn't take that scheme |
| `InvalidUrl(_)` | the driver's URL parser refused the URL; its error is `source()` |
| `InvalidOption { key, message }` / `InvalidOptionValue { key, source }` | a pool setting or driver option is unknown or invalid; where a parser refused the value, its error is the source |
| `Connect(_)` | the first connection failed, as a `DatabaseError` with its `ErrorKind` |

The configuration parsers return typed errors of their own, which become
those sources: `DurationError` (`busy_timeout = "2 parsecs"`),
`DriverOptionsError` and `SqliteUrlError`. `MissingScheme` and
`SqliteUrlError::NotSqlite` quote the URL with its password redacted.

## Refusals before IO

Many mistakes are caught before anything is sent. They show up as typed
errors on the query:

| error | example |
|---|---|
| `ResultError::Key` | a key longer than its `VarChar<N>` id. It is refused, never truncated into another key. |
| `SourceError::ForeignColumn` | a column of another table in a single-table query, through `.unscoped()` (without it, the query doesn't compile) |
| `SourceError::MisplacedAggregate` | an aggregate in `WHERE`, `ON` or `GROUP BY` built from dynamic expressions |
| `ResultError::Cursor` | a keyset cursor from another query, or one that was altered or truncated; or sort keys that could tie (`CursorError::NotUnique`), refused before the query runs |
| `ConflictError::*` | an upsert whose outcome or target the backend can't determine |
| `RenderError::UnsupportedCapability` | `RETURNING` on MySQL |
| `RenderError::UnsupportedTxAccess` | a transaction access mode the dialect can't honor |
| `RenderError::Subquery { refusal, .. }` | a [subquery](Subqueries) the dialect can't run as written: `SubqueryRefusal::ScalarRows` (SQLite, a scalar subquery that may yield several rows), `CorrelatedWriteTarget` (MySQL, a correlated subquery of an `UPDATE` or `DELETE` that reads its target) |
| `SourceError::InsertCorrelation` | an upsert assignment correlated with the insert |
| `ResultError::Load(LoadError::Beside)` | a model with [`#[loaded]` fields](Read-Models#loaded-relations) streamed through a third-party driver whose cursor can't run statements beside its rows (every driver rupa ships can) |
| `ResultError::Load(LoadError::Unloaded)` | such a model decoded by hand with `Query::decode`, which runs no other statement |
| `TxError::Busy` | a statement the driver can't run beside a stream open on its connection |
| `TxError::CannotStream` | an async repository streaming through `dyn` over a sync connection |
| `TxError::AlreadyOpen` | a second top-level transaction on one connection |
| `TxError::Poisoned` | a connection whose transaction state became unknown (a cancelled `COMMIT`) |
| `TxError::LockTimeoutTooLong` | an advisory-lock timeout above PostgreSQL's limit |
| `ResultError::Unbound` | a statement built once run with fewer values than it has slots (hand-written `StaticQuery` code; repositories always bind them all) |
| `RenderError::Dsl(DslError::Unsupported { .. })` | a DSL function that has no lowering for the dialect; [`rupa::verify!`](Repositories#check-them-in-a-test-rupaverify) finds these in a test |

## Comparing errors in tests

Most error types are `Clone` but not `PartialEq`, because they can hold
another library's error (a parser's, the driver's). That includes
`ResultError`, `DecodeError`, `DslError` and `RenderError`. Match on the
variant instead of comparing with `assert_eq!`:

```rust
// Author has #[loaded] fields; decoding by hand runs none of their statements
assert!(matches!(
    select::<Author>().all().decode(rupa::core::Output::Affected(0)),
    Err(ResultError::Load(LoadError::Unloaded))
));
assert!(matches!(err, RenderError::Subquery { refusal: SubqueryRefusal::ScalarRows, .. }));
```

Small, value-only enums such as `ErrorKind`, `SubqueryRefusal`, `LoadError`
and `TxError` still compare with `==`.

## Why typed errors

- **Portable handling.** "Unique violation" is one value on every backend.
  You don't keep a table of SQLSTATEs per database.
- **No information is thrown away.** Errors keep their `source()` chain and
  the driver's original error. RUPA never turns a typed error into a string
  variant. Where an error must stay `Clone` while holding a library error
  that isn't, it keeps it in `rupa::error::Shared<E>`, an `Arc` that is
  deliberately not an error itself, so `source()` returns the library's
  error and `downcast_ref` finds it.
- **Retry decisions are explicit.** `is_retryable()` is true only for
  conflicts, where running the transaction again may succeed. A constraint
  violation will fail again, so it isn't retryable.
