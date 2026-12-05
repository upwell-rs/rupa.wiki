# Driver: memory (test double)

> **A test double, not a database.** The memory backend exists for small,
> quick tests of rupa and of code built on it. It imitates PostgreSQL only
> partly. For anything beyond a quick test, use in-memory SQLite
> (`sqlite::memory:` on [rusqlite](Driver-rusqlite)): a real database with
> real SQL, just as fast to set up. See [Testing](Testing).

Crate: `rupa-driver-memory`. Facade path: `rupa::drivers::memory`. Feature:
`memory`. It evaluates the query IR directly and never renders SQL.

## Using it

```rust
use rupa::drivers::memory::MemoryDb;

let mut db = MemoryDb::new();
db.register::<Account>();             // creates (or empties) the table, with its declared unique keys

let accounts = AccountsRepo::new(db);  // any repository runs on it
```

(adapted from `crates/rupa/examples/memory_repository_test`)

- `MemoryDb` is the sync handle; `into_async()` (or `AsyncMemoryDb`) is the
  async one.
- Tables must be registered before use. `foreign_keys::<E>()` enforces the
  references `E` declares; `unique_key(table, key)` adds a unique key to a
  table created by hand.
- With `dynamic`, the registry driver is `memory` with the URL `memory:`.
  Each connect creates a fresh, empty database served as one shared
  connection (pool settings are ignored); register tables with
  `MemoryDriver::new().setup(|db| { db.register::<User>(); })`.

## What matches PostgreSQL

Three-valued logic, `NULL` ordering (`NULLS LAST` ascending, `NULLS FIRST`
descending), `LIKE`, JSON `->`/`->>`, primary-key and declared unique-key
uniqueness, foreign keys (once enabled), upserts (`ON CONFLICT`), `NOT NULL`
columns, savepoints, read-only transactions and advisory locks (in an
in-process `LockTable`; databases sharing a table contend for its keys).

## What doesn't

- Text compares by byte order (PostgreSQL's `C` collation), not by locale.
- Type errors surface when a row is evaluated, not when the query is
  planned.
- `->>` on a JSON object or array is unsupported.
- Raw SQL is unsupported, and so are DSL functions without an `eval`
  (every `rupa::dsl` built-in has one; your own need `eval = ..`).
- An upsert's `on_constraint` names only a declared unique key
  (`ConflictError::UnknownTarget` otherwise).
- **Streams read a snapshot.** A streamed result is evaluated in full when
  it opens and then decoded a row or batch at a time, so batch size doesn't
  bound memory. The busy contract is the same as everywhere: while a result
  is open, other statements fail with `TxError::Busy`.
- **Models with `#[loaded]` fields stream** as on every driver: the cursor
  runs the loading statements on the database beside its rows, a batch at a
  time. The base result is already in memory, as every result is here.
- Statements built once are bound through the default path (values copied
  into the statement); #258 tracks a borrowed override.
