# Guide: Building an App

[Getting Started](Getting-Started) runs a few queries against one table.
This guide builds the shape a real application has: a `db` crate that owns
the entities, repositories and migrations, and an `app` binary that applies
the migrations at startup, opens a pool and hands repositories to its
services. It uses SQLite so it runs anywhere; the last section moves it to
PostgreSQL.

The layout follows the repository's
[`examples/migrations`](https://github.com/upwell-rs/rupa/tree/release/stable-api/examples/migrations)
workspace, and the repository code follows
[`sqlite_repository_crud.rs`](https://github.com/upwell-rs/rupa/blob/release/stable-api/crates/rupa/examples/sqlite_repository_crud.rs).

## 1. Two crates

```
notes/
├── Cargo.toml                 [workspace] members = ["db", "app"]
├── db/
│   ├── Cargo.toml
│   ├── build.rs               compiles migrations/ into a catalog
│   ├── migrations/
│   │   └── 0001_create_notes.sql
│   └── src/lib.rs             entities, repositories, the catalog
└── app/
    ├── Cargo.toml
    └── src/main.rs            config, migrate, pool, services
```

Keeping persistence in its own crate means the app depends on repository
traits and entities, never on SQL, and tests can build the `db` crate's
repositories over any connection.

```toml
# db/Cargo.toml
[dependencies]
rupa = { version = "0.1.0-pre.4", features = ["sqlite", "migrations"] }

[build-dependencies]
rupa-build = "0.1.0-pre.4"
```

```toml
# app/Cargo.toml
[dependencies]
db = { path = "../db" }
rupa = { version = "0.1.0-pre.4", features = ["sqlite", "migrations"] }
serde = { version = "1", features = ["derive"] }
thiserror = "2"
```

`sqlite` is the synchronous rusqlite driver; see
[Backends and Drivers](Backends-and-Drivers) for the others.

> This guide uses read models, `Paged` totals and `#[loaded]` fields, which
> are on `release/stable-api` and ship in the pre-release after `pre.4`.
> Until then, depend on the branch:
> `rupa = { git = "https://github.com/upwell-rs/rupa", branch = "release/stable-api", features = [..] }`,
> and the same for `rupa-build`.

## 2. The first migration

The schema lives in migrations you write and commit; rupa never diffs your
structs against the database.

```sql
-- db/migrations/0001_create_notes.sql
-- Notes, each with a title and a body.
CREATE TABLE notes (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL,
    body TEXT NOT NULL,
    archived BOOLEAN NOT NULL
);
```

The build script compiles the directory into a catalog, and the crate
exposes it:

```rust
// db/build.rs
use rupa_build::Migrations;

fn main() -> Result<(), rupa_build::Error> {
    Migrations::new("primary").compile()
}
```

```rust
// db/src/lib.rs
pub mod migrations {
    rupa::migrate::include_migrations!("primary");
}
```

Adding a migration later means adding a file: `0002_...sql`, or a `.rs`
migration (step 7). See [Migrations](Migrations) for the four kinds.

## 3. Entities and write shapes

```rust
// db/src/lib.rs
use rupa::prelude::*;

#[derive(Debug, Clone, PartialEq, Entity)]
#[entity(table = "notes", get, insert, delete)]
pub struct Note {
    #[id(generated)]
    pub id: i64,
    pub title: String,
    pub body: String,
    pub archived: bool,
}

/// What creating a note needs: everything but the generated id.
#[derive(Debug, Insertable)]
#[insertable(entity = Note)]
pub struct NewNote {
    pub title: String,
    pub body: String,
    pub archived: bool,
}

/// A partial update: `None` leaves a column alone.
#[derive(Debug, Updatable)]
#[updatable(entity = Note)]
pub struct NotePatch {
    #[id]
    pub id: i64,
    pub title: Option<String>,
    pub body: Option<String>,
    pub archived: Option<bool>,
}
```

- `get`, `insert` and `delete` are the table's
  [capabilities](Entities-and-Tables#entity-capabilities): leave one out
  and that operation doesn't compile for `Note`.
- `NewNote` and `NotePatch` are [write shapes](Entities-and-Tables#write-shapes).
  The derive checks at compile time that every field exists on `Note` with
  the same type, and that `NewNote` sets every required column.

## 4. A repository

```rust
#[repository]
pub trait Notes: Send + Sync {
    #[query(insert, returning)]
    fn create(&self, note: &NewNote) -> Result<Note, DatabaseError>;

    #[query(get)]
    fn get(&self, id: i64) -> Result<Option<Note>, DatabaseError>;

    #[query(update)]
    fn patch(&self, patch: &NotePatch) -> Result<bool, DatabaseError>;

    #[query(delete, entity = Note)]
    fn remove(&self, id: i64) -> Result<u64, DatabaseError>;

    #[query(filter = archived == false, order_by = id desc, page = $page)]
    fn inbox(&self, page: Page) -> Result<Paged<Note>, DatabaseError>;

    #[query(filter = archived == false && title like $pattern, order_by = id)]
    fn search(&self, pattern: &str) -> Result<Vec<Note>, DatabaseError>;
}
```

`#[repository]` writes `NotesRepo<C>`, which implements `Notes` on any
connection: a pool, a single connection or a transaction. Methods are plain
`fn`s, so this repository is sync; with `async fn`s it would be async and
run on every connection, sync ones included. The full grammar is on
[Repositories](Repositories), and the write verbs on
[Writes](Writes#writes-in-repositories-and-query).

Each method whose statement doesn't depend on its values builds it once and
only binds values per call, so a repository call costs less than building
the same query by hand ([Performance](Performance#statements-built-once)).

## 5. Startup: configuration, migrations, pool

```rust
// app/src/main.rs
use std::sync::Arc;

use db::{Notes, NotesRepo};
use rupa::drivers::sqlite::{SqliteExecutor, SqlitePool};
use rupa::migrate::sync::Apply;
use rupa::prelude::*;

#[derive(serde::Deserialize)]
struct Config {
    database: DbConfig,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config: Config = load_config()?;          // your own: TOML, env, ...

    // 1. Migrate on a dedicated connection, holding the engine's lock.
    db::migrations::catalog()?.apply(SqliteExecutor::open("data/notes.db")?)?;

    // 2. Open the pool the application uses.
    let pool = SqlitePool::connect(&config.database)?;

    // 3. Hand repositories to the services.
    let service = NoteService { notes: Arc::new(NotesRepo::new(pool.clone())), pool };
    serve(service)                                // your own server loop
}
```

```toml
# config.toml
[database]
url = "sqlite://data/notes.db"
busy_timeout = "2s"
journal_mode = "wal"

[database.pool]
max_size = 8
```

- **Migrations take a dedicated connection, not a pool.** The engine holds
  its lock for the whole run and checks its history before anything is
  sent. Unless you allow it, a migration older than the newest applied one
  blocks the run. On PostgreSQL and MySQL every instance can run this at
  startup: the lock makes the others wait, and they then find nothing
  pending.
- **`DbConfig` is serde-friendly**, and its driver options are type-checked
  for the driver the URL names ([Backends and Drivers](Backends-and-Drivers#configuration-and-run-time-selection)).
- For operators, embed rupa's migration command line in the binary instead
  of (or as well as) applying at startup: `status`, `plan`, `apply`,
  `revert`, with JSON output. See
  [Migrations → Operator commands](Migrations#operator-commands).

## 6. Services depend on traits

```rust
pub struct NoteService {
    notes: Arc<dyn Notes>,
    pool: SqlitePool,
}

#[derive(Debug, thiserror::Error)]
pub enum NoteError {
    #[error("no such note")]
    NotFound,
    #[error(transparent)]
    Database(#[from] DatabaseError),
}

impl NoteService {
    pub fn archive(&self, id: i64) -> Result<(), NoteError> {
        let changed = self.notes.patch(&NotePatch {
            id,
            title: None,
            body: None,
            archived: Some(true),
        })?;
        if changed { Ok(()) } else { Err(NoteError::NotFound) }
    }
}
```

- `Arc<dyn Notes>` lets tests swap in a repository over in-memory SQLite or
  a mock ([Guide: Testing](Guide-Testing)). It costs one allocation per call
  on an async repository's boxed future; code that doesn't need `dyn` can
  hold `NotesRepo<SqlitePool>` and pay nothing.
- A repository method may return any `E: From<DatabaseError>`, so the
  methods can return `NoteError` directly. Branch on
  `DatabaseError::kind()` (a unique violation, a conflict, a timeout) rather
  than on driver errors; see [Error Handling](Error-Handling).
- `patch` returns `bool`: whether a row matched. An update counts matched
  rows on every backend.

## 7. Growing the schema: a second table

Tags belong to notes. Add the entity, and a planned migration that creates
its table from it:

```rust
// db/src/lib.rs
#[derive(Debug, Clone, PartialEq, Entity)]
#[entity(table = "tags", insert, delete)]
pub struct Tag {
    #[id(generated)]
    pub id: i64,
    #[column(references = Note)]
    pub note_id: i64,
    pub label: String,
}

#[derive(Debug, Insertable)]
#[insertable(entity = Tag)]
pub struct NewTag {
    pub note_id: i64,
    pub label: String,
}
```

```rust
// db/migrations/0002_create_tags.rs
use rupa::Relation;
use rupa::migrate::schema::{Index, Table};
use rupa::migrate::{Plan, PlannedMigration};

use crate::Tag;

#[derive(Debug)]
pub struct CreateTags;

impl PlannedMigration for CreateTags {
    fn plan(&self) -> Plan {
        Plan::new()
            .create_table(Table::of::<Tag>())
            .create_index(Index::on("tags_label", Tag::LABEL))
    }

    fn down(&self) -> Option<Plan> {
        Some(Plan::new().drop_index(Tag::TABLE, "tags_label").drop_table(Tag::TABLE))
    }
}
```

The file's name gives the type's name: `0002_create_tags.rs` defines
`CreateTags`. A planned migration is checksummed by the plan it produces, so a later
change to `Tag` that would alter an applied plan is reported, not silently
applied. A migration that transforms data should declare the shape it needs
locally (a scripted migration with a `rupa::table!`), so later changes to
your entities can't change history. See
[Migrations → Checksums](Migrations#checksums-what-is-frozen).

## 8. Reading what a screen needs

A note page shows the note and its tags. A [read model](Read-Models) reads
exactly that, with the tags loaded in one more statement (never one per
note):

```rust
#[derive(Debug, Model)]
#[model(entity = Note)]
pub struct NoteCard {
    pub id: i64,
    pub title: String,
    #[loaded(order_by = label)]
    pub tags: Vec<Tag>,
}

#[repository]
pub trait Cards: Send + Sync {
    #[query(filter = archived == false, order_by = id desc, page = $page)]
    fn inbox(&self, page: Page) -> Result<Paged<NoteCard>, DatabaseError>;
}
```

The page counts notes, not tags, and outside a transaction the note rows
and their tags are read in one read-only snapshot, on one connection.

## 9. Writes that belong together

Creating a note with its tags is one unit of work. Open the transaction on
the pool and run both repositories in it:

```rust
impl NoteService {
    pub fn create_tagged(&self, note: &NewNote, labels: &[&str]) -> Result<Note, NoteError> {
        let tx = self.pool.begin()?;
        let created = self.notes.tx(&tx).create(note)?;
        let tags: Vec<NewTag> = labels
            .iter()
            .map(|l| NewTag { note_id: created.id, label: (*l).to_owned() })
            .collect();
        insert::<Tag>().values(&tags).affected().execute(&tx)?;
        tx.commit()?;                       // dropped without commit, it rolls back
        Ok(created)
    }
}
```

- `self.notes.tx(&tx)` runs the injected repository's queries on the
  transaction, borrowing it, and allocates nothing.
- A builder query runs on the same transaction with `.execute(&tx)`.
- A concrete repository can open the transaction itself:
  `let tx = notes.open_tx(None)?; ...; tx.commit()?;`.

[Guide: Transactions and Consistency](Guide-Transactions-and-Consistency)
covers isolation, write intent, retries and locks.

## 10. Moving to PostgreSQL

Change the feature, the pool and the URL. Entities, queries, read models and
planned migrations stay as they are.

```toml
rupa = { version = "0.1.0-pre.4", features = ["postgres", "migrations"] }
```

```rust
#[repository]
pub trait Notes: Send + Sync {
    #[query(get)]
    async fn get(&self, id: i64) -> Result<Option<Note>, DatabaseError>;
    // ... every method becomes `async fn`
}

let pool = rupa::drivers::postgres::PgPool::connect(&config.database).await?;
```

- `postgres` is the async tokio-postgres driver, so repositories become
  `async fn`. An async repository also runs on a sync connection, so the
  tests can keep using in-memory SQLite.
- Migrations use `rupa::migrate::asynchronous::Apply` on a dedicated
  connection. Each engine's history tables and lock are its own.
- The SQL migration `0001_create_notes.sql` is SQLite DDL. Write SQL
  migrations per engine, or write the schema as planned migrations, which
  render for every engine.
- Choosing the database from configuration at run time is the `dynamic`
  feature and `rupa::connect`, at a small cost per statement
  ([Connections and Transactions](Connections-and-Transactions#choosing-the-database-at-run-time-dynamic)).

## Where next

- [Guide: Testing](Guide-Testing): test the services and the repositories.
- [Guide: Performance](Guide-Performance): keep the hot paths fast.
- [Queries](Queries): everything a query can do.
