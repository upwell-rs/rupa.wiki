# Guide: Testing

This guide sets up the tests for the app from
[Guide: Building an App](Guide-Building-an-App): its migrations, its
repositories, and the services that use them. [Testing](Testing) is the
short reference for each technique; this page puts them together.

## What to test where

| what | how | needs |
|---|---|---|
| every repository statement renders for every dialect | `rupa::verify!` | nothing |
| a query renders the SQL you expect, values bound | `rupa::sql::render_query` | nothing |
| the migrations apply, revert and match | apply the catalog to in-memory SQLite | `migrations`, `sqlite` |
| repositories return the right rows | the real repository on in-memory SQLite, migrated | `sqlite` |
| services make the right decisions | the service over a migrated SQLite database, or a mock | `sqlite`, or nothing |
| PostgreSQL- or MySQL-specific behaviour | the same tests on a real server in a container | Docker |

Most tests belong in the first four rows: they need no server, run in
milliseconds and exercise real SQL.

## 1. Check every statement: `rupa::verify!`

A repository method whose statement doesn't depend on its values builds it
once, on its first call. `verify!` builds and renders all of them now, for
every SQL dialect, and fails with each one that couldn't run and why:

```rust
// db/tests/statements.rs
#[test]
fn repository_statements_render() {
    rupa::verify!(db::Notes, db::Cards);
}
```

`verify!` is on `release/stable-api` and ships in the pre-release after
`pre.4`. Name the dialects when a repository uses functions only some dialects
have: `rupa::verify!(db::Notes; dialects = [rupa::Postgres, rupa::Sqlite])`.
This one test catches a statement your production dialect refuses before
its first call in production does.

## 2. A migrated database per test

In-memory SQLite is a real SQL engine that starts in microseconds. Apply
the real migrations to it, so the tests run against the schema production
gets:

```rust
// db/tests/support/mod.rs
use rupa::drivers::sqlite::SqliteExecutor;
use rupa::migrate::sync::Session;

/// A private in-memory database with every migration applied.
pub fn migrated() -> SqliteExecutor {
    let mut db = SqliteExecutor::open_in_memory().expect("in-memory SQLite");
    // A pool turns this on; a bare connection doesn't.
    db.connection().pragma_update(None, "foreign_keys", true).expect("enforce references");
    db.apply(&db::migrations::catalog().expect("the catalog validates"))
        .expect("the migrations apply");
    db
}
```

`Session::apply` keeps the connection for you to use afterwards; the
production path, `Apply::apply`, consumes its dedicated connection. Every
test gets its own database, so tests run in parallel and never see each
other's rows.

```toml
# db/Cargo.toml
[dev-dependencies]
rupa = { version = "0.1.0-pre.4", features = ["sqlite", "migrations"] }
```

## 3. Repository tests

The repository under test is the real one: the same `#[query]`
declarations production runs, over the migrated connection.

```rust
// db/tests/notes.rs
mod support;

use db::{NewNote, NotePatch, Notes, NotesRepo};
use rupa::prelude::*;

fn new_note(title: &str) -> NewNote {
    NewNote { title: title.into(), body: String::new(), archived: false }
}

#[test]
fn archived_notes_leave_the_inbox() {
    let db = support::migrated();
    let notes = NotesRepo::new(&db);

    let kept = notes.create(&new_note("keep")).unwrap();
    let gone = notes.create(&new_note("archive me")).unwrap();
    assert!(notes.patch(&NotePatch { id: gone.id, title: None, body: None, archived: Some(true) }).unwrap());

    let inbox = notes.inbox(Page::first(10)).unwrap();
    assert_eq!(inbox.total, 1);
    assert_eq!(inbox.items, [kept]);
}

#[test]
fn patching_a_missing_note_matches_nothing() {
    let db = support::migrated();
    let notes = NotesRepo::new(&db);

    let patch = NotePatch { id: 404, title: Some("x".into()), body: None, archived: None };
    assert!(!notes.patch(&patch).unwrap());
}
```

- Assert on the values the repository returns, not on SQL text. The SQL is
  rupa's business; the rows are yours.
- An **async** repository runs on the same sync connection. Every future it
  returns there is already complete, so read it with
  `rupa::core::now(notes.get(1))` or `pollster::block_on(..)`; no runtime is
  needed.
- **Transactions** work as in production. To check a rollback, open one
  with `notes.open_tx(None)`, write, call `rollback()`, and read through
  the original repository.

## 4. Errors are typed: assert on the kind

```rust
use rupa::{ConstraintKind, ErrorKind};

let db = support::migrated();
let err: DatabaseError = insert::<Tag>()
    .value(&NewTag { note_id: 999, label: "x".into() })
    .affected()
    .execute(&db)
    .unwrap_err()
    .into();
assert_eq!(err.kind(), ErrorKind::Constraint(ConstraintKind::ForeignKey));
```

Every driver error converts into `DatabaseError`, and repository methods
return it (or your own error built from it) directly.

Branch and assert on `kind()`, `is_not_found()` or `is_retryable()`, never
on a message, so the test holds on every backend. See
[Error Handling → Comparing errors in tests](Error-Handling#comparing-errors-in-tests).

## 5. Service tests

A service that holds `Arc<dyn Notes>` gets the real repository over a test
database. An owned `SqliteExecutor` is `Send + Sync`, so it can back an
`Arc<dyn Trait>`:

```rust
let notes: Arc<dyn Notes> = Arc::new(NotesRepo::new(support::migrated()));
```

A service that also opens transactions on a pool (as `NoteService` does)
needs a pool over the same database. An in-memory database is private to
its connection, so migrate a file in a temporary directory and open the
pool on it:

```rust
use std::sync::Arc;

use db::NotesRepo;
use rupa::drivers::sqlite::{SqliteExecutor, SqlitePool};
use rupa::migrate::sync::Apply;
use rupa::prelude::*;

fn service() -> (NoteService, tempfile::TempDir) {
    let dir = tempfile::tempdir().unwrap();
    let path = dir.path().join("notes.db");
    db::migrations::catalog().unwrap().apply(SqliteExecutor::open(&path).unwrap()).unwrap();

    let pool = SqlitePool::connect(&DbConfig::new(format!("sqlite://{}", path.display()))).unwrap();
    let notes = Arc::new(NotesRepo::new(pool.clone()));
    (NoteService { notes, pool }, dir)  // keep `dir` alive for the test's length
}
```

(`tempfile` is an ordinary dev-dependency.) For schemas without Rust
migrations, a pool on `sqlite::memory:` with the DDL run through
`raw().sql(..)` is lighter; see
[Raw SQL → Running a script](Raw-SQL#running-a-script).

## 6. Mocks, for scripted answers

When a test is about the service's decisions, not the data, script the
repository instead. `#[repository]` on an `impl` block turns ordinary
methods into the trait's signatures:

```rust
struct NoNotes;

#[repository]
impl Notes for NoNotes {
    fn get(&self, _id: i64) -> Result<Option<Note>, DatabaseError> {
        Ok(None)
    }
    // ... the other methods
}
```

A mock must implement every method of the trait. Prefer the real
repository over a migrated database where you can: a mock tests what you
believe the database does.

## 7. `MemoryDb`, the in-process test double

`rupa-driver-memory` (feature `memory`) evaluates queries directly in Rust
with PostgreSQL semantics, with no SQL engine at all:

```rust
let mut db = rupa::drivers::memory::MemoryDb::new();
db.register::<Note>();
let notes = NotesRepo::new(db);
```

It is useful where even SQLite isn't available, but it is a double, not a
database: it scans every row, snapshots every table per transaction,
enforces foreign keys only when asked (`MemoryDb::foreign_keys`), and runs
your own DSL functions only through their `eval`. It doesn't run your
migrations either: `register` creates each table from its entity. Prefer
in-memory SQLite. See [Driver: memory](Driver-memory).

## 8. Test the migrations

The fixture already applies every migration on every test. Add a test that
the reversible ones revert and apply again:

```rust
use rupa::migrate::RevertTarget;
use rupa::migrate::sync::Session;

#[test]
fn the_newest_migration_reverts_and_reapplies() {
    let catalog = db::migrations::catalog().unwrap();
    let mut db = support::migrated();

    let report = db.revert(&catalog, RevertTarget::Last(1)).unwrap();
    assert_eq!(report.reverted.len(), 1);

    db.apply(&catalog).unwrap();
}
```

A migration without a down body refuses a revert that reaches it, before
anything runs. The example
[`db/tests/migrations.rs`](https://github.com/upwell-rs/rupa/blob/release/stable-api/examples/migrations/db/tests/migrations.rs)
also checks that a fresh database started from a snapshot matches a full
replay (`ApplyOptions { init: Init::FullReplay, .. }`).

## 9. Real servers, for engine-specific behaviour

Run PostgreSQL- or MySQL-specific tests (row-level security, advisory
locks, `JSON_CONTAINS`, isolation behaviour) against a real server in a
container, with [testcontainers](https://crates.io/crates/testcontainers-modules),
as rupa's own suites do. Keep the test bodies on the repository trait
(`&dyn Notes`) so the same body runs on SQLite locally and on the server in
CI.

rupa's [conformance suite](Testing#the-conformance-suite) already runs the
same behaviour cases on every driver, so you don't need to re-test that a
filter means the same on SQLite and PostgreSQL. Test what is yours: your
schema, your queries' intent, your error handling.

## Checklist

- [ ] `rupa::verify!` over every repository.
- [ ] A migrated in-memory SQLite fixture; one database per test.
- [ ] Repository tests assert returned values, not SQL.
- [ ] Errors asserted by `kind()`.
- [ ] Migrations: apply on every test; revert and reapply once.
- [ ] Engine-specific features covered on a real server in CI.
