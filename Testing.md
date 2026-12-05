# Testing

Because queries are values and repositories are traits, most data-access code
can be tested without a database server. There are three levels, from
fastest to most realistic. [Guide: Testing](Guide-Testing) puts them
together for a whole application.

## 1. Test the query, not the database

A query renders without a connection, so you can assert what SQL a dialect
gets and that values stayed bound:

```rust
let q = books_by("Ada");
let sql = rupa::sql::render_query(&q, &rupa::Postgres)?;
assert!(sql.sql.contains("JOIN"));
assert!(!sql.sql.contains("'Ada'"));   // bound, not spliced
assert_eq!(sql.params.len(), 1);
```

This is useful for custom DSL functions and dialect-specific behaviour.

Repository methods whose statement is
[built once](Repositories#statements-built-once) render it on their first
call. `rupa::verify!` renders all of them for every SQL dialect in one test,
so a statement a dialect can't run fails here instead of on its first call
in production:

```rust
#[test]
fn repository_statements_render() {
    rupa::verify!(Accounts, Notes);
}
```

## 2. Run the real repository on in-memory SQLite (recommended)

In-memory SQLite is a real SQL engine. It starts in microseconds and needs no
files or Docker. Async repositories run on the sync SQLite pool without a
runtime adapter:

```rust
#[test]
fn signup_rejects_duplicate_email() {
    let pool = SqlitePool::connect(&DbConfig::new("sqlite::memory:")).unwrap();
    raw().sql(ACCOUNTS_DDL).affected().execute(&pool).unwrap();

    let svc = Signups { accounts: Arc::new(AccountsRepo::new(pool)) };
    pollster::block_on(svc.signup("a@b.c")).unwrap();
    assert!(matches!(pollster::block_on(svc.signup("a@b.c")), Err(SignupError::Taken)));
}
```

RUPA's own semantics (PostgreSQL behaviour, emulated where needed) are
checked against SQLite by the conformance suite, so results match what you
get in production on PostgreSQL or MySQL. Differences between engines show up
as typed refusals, not as different answers.

## 3. `MemoryDb`: a small test double

`rupa-driver-memory` (feature `memory`) evaluates the query IR directly in
Rust, with PostgreSQL semantics:

```rust
let mut db = rupa::drivers::memory::MemoryDb::new();
db.register::<Account>();

let signups = Signups { accounts: Arc::new(AccountsRepo::new(db)) };
```

Know its limits before you rely on it:

- It is a **test double**, not a database. Lookups scan every row, and a
  transaction snapshots every table. Keep tables small.
- It imitates only part of PostgreSQL. Foreign keys are opt-in
  (`MemoryDb::foreign_keys`), and custom DSL functions need a memory evaluator
  or they fail.
- When in doubt, prefer in-memory SQLite. It runs real SQL.

## Mocks

For a unit test that should return scripted data, write a mock with
`#[repository]` on the `impl` block:

```rust
struct FakeAccounts(Vec<Account>);

#[repository]
impl Accounts for FakeAccounts {
    async fn by_email(&self, email: &str) -> Result<Option<Account>, DatabaseError> {
        Ok(self.0.iter().find(|a| a.email == email).cloned())
    }
}
```

## Testing against real servers

RUPA's own PostgreSQL and MySQL suites use
[testcontainers](https://crates.io/crates/testcontainers-modules), and you can
do the same. The repository's container tests show the pattern, for example
[`rls.rs`](https://github.com/upwell-rs/rupa/blob/release/stable-api/crates/rupa-driver-postgres/tests/rls.rs).

```sh
cargo nextest run --workspace --features rupa/full   # needs Docker for Postgres/MySQL
RUPA_TEST_POSTGRES=15-alpine RUPA_TEST_MYSQL=8.0 cargo nextest run -E 'group(docker)'
```

## The conformance suite

`rupa-conformance` is how RUPA keeps rule 5 ("a query means the same thing on
every backend"). It runs the same behaviour cases through every driver's
harness, each case on a fresh empty schema:

- query semantics: NULL handling, ordering, JSON paths, decimals, text
  functions
- upserts, including concurrent writers racing on one key (no lost updates,
  no escaped duplicate-key errors)
- transactions, savepoints, advisory locks, streaming and `Busy` rules
- migrations: the same catalogs on every engine

A driver that differs from the shared expectation fails the suite. If you
write a third-party driver, run it against `rupa-conformance` to show it
behaves like the built-in ones.
