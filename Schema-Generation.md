# Schema Generation

`rupa-build` can write your entities for you. A build script reads your
migrations, or a database they were applied to, and generates one
`#[derive(Entity)]` struct per table. When a migration removes or renames a
column, the code that uses it stops compiling.

It is optional: entities written by hand work as before. The direction is
always from migrations to Rust. RUPA never turns entities into DDL, see
[Design Decisions](Design-Decisions#migrations-are-explicit).

> New after `0.1.0-pre.4`, and still in [pull requests under review](https://github.com/upwell-rs/rupa/pull/293):
> the links to the guide and the example open once those are merged.
>
> This page is the overview. The complete reference is
> [`docs/schema-generation.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/schema-generation.md),
> and
> [`examples/migrations/schema`](https://github.com/upwell-rs/rupa/tree/release/stable-api/examples/migrations/schema)
> is an example that compiles.

## Quick start

This needs no database. `rupa` needs the features `migrations`, `sync` and a
driver such as `sqlite`. `rupa-build`, a build dependency, needs `schema`.

```sql
-- Create the notes table.

-- One row per note.
CREATE TABLE notes (
    id INTEGER PRIMARY KEY,
    title TEXT NOT NULL -- as typed
);
```

Save it as `migrations/0001_create_notes.sql` and generate from the build
script:

```rust
// build.rs
use rupa_build::{Engine, Migrations, SchemaOptions};

fn main() -> Result<(), rupa_build::Error> {
    Migrations::new("primary")
        .schema(SchemaOptions::new(Engine::Sqlite))
        .compile()
}
```

```rust
// src/lib.rs
pub mod migrations {
    rupa::migrate::include_migrations!("primary");
}

pub mod schema {
    rupa::include_schema!("primary");
}
```

`schema::Notes` is now an entity with the fields `id: i64` and
`title: String`. `Engine` names the database your SQL is written for.

## Pick a source

| | `Migrations::new(stream)` | `Migrations::from_catalog(&catalog)` | `Migrations::from_database(stream, schema)` |
|---|---|---|---|
| reads | the crate's migration files | the catalog of another crate | a database you migrated |
| needs a database | no | no | yes |
| SQL and `schema_change!` migrations | yes | yes | yes |
| planned migrations written by hand | no | yes | yes |
| scripted migrations | no | no | yes |
| `--` comments become rustdoc | yes | yes | no |

Start with `Migrations::new`. Use `from_catalog` for planned migrations
written by hand, since only another crate can run their code. Use
`from_database` for scripted migrations and for SQL that RUPA can't read.
RUPA starts no database itself: the build script uses in-memory SQLite or a
container of its own.

A migration that a source can't read is a build error that names it. One that
changes no table or type can say so in its header and is then skipped:

```sql
-- Refill the search table.
-- rupa: { schema: none }
```

## What is generated

| in the database | in Rust |
|---|---|
| a table with a primary key of one to four columns | a struct deriving `Debug`, `Clone` and `Entity` |
| a table without such a key | a [`table!`](Entities-and-Tables#tables-without-a-row-type-table) marker |
| a column with a default, or computed | `#[column(generated)]` |
| a nullable column | `Option<T>` |
| a foreign key to another entity's whole primary key | `references` or `foreign_key(..)` |
| a PostgreSQL enum, or an enum made by `create_type` | an enum deriving `EnumValue` |
| a MySQL `ENUM` / `SET` column | an enum of its own / an `EnumSet` of one |
| a PostgreSQL composite type | a struct deriving `Composite` |
| a PostgreSQL array | `Vec<T>` |
| a JSON column | `Json<serde_json::Value>` |

- **Names** are the table's in PascalCase, never made singular: `notes` is
  `Notes`. Rename with `TableOptions::name`.
- **A whole-row `insert` or `update` never sends a column with a database
  default.** Whatever you put in the field is ignored. Turn that off with
  `ColumnOptions::new().generated(false)`.
- **A type without a Rust type fails the build**, naming the column and the
  type. RUPA never falls back to `String`. Give the type yourself or skip the
  column.
- **Only entities** are generated. Write the insert and update shapes you
  need.

## Options

```rust
let options = SchemaOptions::new(Engine::Postgres)
    .capabilities(Capabilities::GET | Capabilities::INSERT)
    .derive("serde::Serialize")
    .database_type("citext", "String")            // every column of that type
    .skip("spatial_ref_sys")
    .table("notes", TableOptions::new()
        .name("Note")
        .column("prefs", ColumnOptions::new().ty("crate::Prefs"))
        .column("search", ColumnOptions::new().skip()));
```

`enumeration` and `composite` name generated enums and structs, share one enum
between columns, or use one you already have. An option that names a table or
column the schema doesn't have fails the build.

## Known limits

- **From a database**, the migrations must be in another crate, and types are
  what the database reports: a `bool` on SQLite comes back as `i64` until
  `ColumnOptions::ty` says otherwise.
- **From files or a catalog**, SQL that may change a table but can't be read
  (`DO`, `CALL`, `CREATE TABLE .. AS`) fails the build.
- There are no types for views, and no calls for functions or procedures.
- PostgreSQL and SQLite store a [set](Entities-and-Tables#sets) as bits. Rows
  of a set that raw SQL copies are not followed, so the enum must keep its
  discriminants, and nothing tells you if it doesn't.
