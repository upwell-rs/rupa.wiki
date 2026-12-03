# Getting Started

This guide builds a small task list on SQLite in memory. It needs no server
and no Docker. Every step also works on PostgreSQL and MySQL; only the pool
type and the URL change.

## 1. Add the crate

```toml
[dependencies]
rupa = { version = "0.1.0-pre.3", features = ["sqlite"] }
```

Each driver is a cargo feature. `sqlite` is the synchronous rusqlite driver
with a bundled SQLite. For async PostgreSQL use `postgres`
(tokio-postgres). [Backends and Drivers](Backends-and-Drivers) lists them all.

The default build is the sans-IO core with `chrono` and `uuid` column
types. Nothing else is compiled until you ask for it.

## 2. Declare an entity

```rust
use rupa::prelude::*;

#[derive(Debug, Clone, PartialEq, Entity, Gettable, Insertable, Updatable, Deletable)]
#[entity(table = "tasks")]
pub struct Task {
    #[id(generated)]
    pub id: i64,
    pub title: String,
    pub done: bool,
}
```

- `#[derive(Entity)]` maps the struct to a table and decodes rows. On its
  own it gives you **reads only**.
- `Gettable`, `Insertable`, `Updatable` and `Deletable` each add one
  capability. Leave one out and that operation does not compile for this
  entity.
- `#[entity(table = "tasks")]` is required. RUPA never derives a table name
  from the struct name.
- `#[id(generated)]` marks a key the database assigns, so inserts leave it
  out.

The derive also emits a typed column handle per field: `Task::ID`,
`Task::TITLE`, `Task::DONE`. You use them to build queries.

> **Changing before 0.1:** #30 replaces the `Gettable` and `Deletable` derives
> with table permissions on the entity attribute
> (`#[entity(get, insert, update_columns, delete)]`). `Insertable` and
> `Updatable` stay as derives for separate write shapes. This page will be
> updated when it lands.

## 3. Declare write shapes

Inserting a whole `Task` would need an `id` you don't have yet. Declare the
input you do have:

```rust
#[derive(Insertable)]
#[insertable(entity = Task)]
pub struct NewTask {
    pub title: String,
    pub done: bool,
}

#[derive(Updatable)]
#[updatable(entity = Task)]
pub struct TaskPatch {
    #[id]
    pub id: i64,
    pub done: Option<bool>,   // None = leave unchanged
}
```

The derive checks at compile time that every field exists on `Task` with the
same type, and that `NewTask` sets every non-nullable, non-generated column.

## 4. Connect and run queries

```rust
use rupa::drivers::sqlite::SqlitePool;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let pool = SqlitePool::connect(&DbConfig::new("sqlite::memory:"))?;
    raw()
        .sql("CREATE TABLE tasks (id INTEGER PRIMARY KEY, title TEXT NOT NULL, done BOOLEAN NOT NULL)")
        .execute::<u64>()
        .execute(&pool)?;

    // INSERT .. RETURNING: the stored row, with its generated id
    let task = insert::<Task>()
        .value(&NewTask { title: "write docs".into(), done: false })
        .returning_one()
        .execute(&pool)?;

    // get by id
    assert_eq!(get::<Task>(&task.id).execute(&pool)?, Some(task.clone()));

    // patch one column
    update::<Task>()
        .one(&TaskPatch { id: task.id, done: Some(true) })
        .affected()
        .execute(&pool)?;

    // filter with typed column handles
    let done: Vec<Task> = select::<Task>()
        .filter(Task::DONE.eq(true))
        .order_by(Task::ID.asc())
        .all()
        .execute(&pool)?;

    // a closure transaction: commits on Ok, rolls back on Err
    pool.transaction(|tx| delete::<Task>().by_id(&task.id).affected().execute(tx))?;
    Ok(())
}
```

Note the shape of every call: **build** a `Query<R>` (no IO), then
`.execute(&connection)`. `R` is the result type the terminal chose:
`.all()` gives `Vec<Task>`, `.optional()` gives `Option<Task>`,
`.affected()` gives the row count.

In a real application the schema comes from [Migrations](Migrations), not a
`raw()` statement.

## 5. Declare a repository

Most application code shouldn't build queries inline. Declare what it needs
as a trait and let `#[repository]` write the implementation:

```rust
#[repository]
pub trait Tasks {
    #[query(insert, returning)]
    fn create(&self, task: &NewTask) -> Result<Task, rupa::DatabaseError>;

    #[query(get)]
    fn get(&self, id: i64) -> Result<Option<Task>, rupa::DatabaseError>;

    #[query(filter = done == false, order_by = id)]
    fn open(&self) -> Result<Vec<Task>, rupa::DatabaseError>;
}

let tasks = TasksRepo::new(&pool);
let t = tasks.create(&NewTask { title: "ship 0.1".into(), done: false })?;
```

`TasksRepo<C>` works over any connection `C`: the pool, a single
connection, or a transaction. See [Repositories](Repositories).

## 6. Go async

Switch the driver feature and add `async` to the methods. Nothing else
changes:

```toml
rupa = { version = "0.1.0-pre.3", features = ["postgres"] }
tokio = { version = "1", features = ["rt-multi-thread", "macros"] }
```

```rust
#[repository]
pub trait Tasks: Send + Sync {
    #[query(get)]
    async fn get(&self, id: i64) -> Result<Option<Task>, rupa::DatabaseError>;
}

let pool = PgPool::connect(&DbConfig::new("postgres://app@localhost/app")).await?;
let tasks = TasksRepo::new(&pool);
let t = tasks.get(1).await?;
let all = select::<Task>().all().execute(&pool).await?;
```

An async repository also runs on a sync connection such as `SqlitePool`,
with no runtime and no adapter, which makes it easy to unit test.

## Next

- [Entities and Tables](Entities-and-Tables) for composite keys, JSON
  columns, bounded strings, decimals and foreign keys.
- [Queries](Queries) for joins, upserts, streaming and custom DSL functions.
- [Testing](Testing) for running repositories without a database server.
