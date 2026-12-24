# Migrations

RUPA's migration engine is built for production databases that several
deploys, operators and runners touch. Every migration is explicit: it is a
file you wrote and committed. The engine never diffs your entities against
the database to invent DDL.

Enable the `migrations` feature and a driver. Supported engines: SQLite,
PostgreSQL (sync, tokio-postgres and sqlx) and MySQL (sync and sqlx). Every
driver of one engine runs the same session protocol: the same lock, the same
history tables, the same checks. So a native runner and a sqlx runner exclude
each other and continue each other's history.

> This page is the overview. The complete reference is
> [`docs/migrations.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations.md),
> and the operator runbooks are in
> [`docs/migrations-runbooks.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations-runbooks.md).

## Layout

A typical application keeps entities and migrations in a `db` crate and runs
them from the `app` binary:

```
db/
├── build.rs                       rupa_build::Migrations::new("primary").compile()
├── migrations/
│   ├── 0001_create_notes.sql      SQL migration, version 1
│   ├── 0001_create_notes.down.sql its down script (optional)
│   ├── 0002_normalize_titles.rs   scripted Rust migration
│   ├── 0003_add_slugs/mod.rs      scripted Rust migration with helper files
│   ├── 0004_create_tags.rs        planned Rust migration
│   └── snapshots/0003_base.sql    snapshot: a fresh database can start here
└── src/lib.rs                     pub mod migrations { rupa::migrate::include_migrations!("primary"); }
app/
└── src/main.rs                    embeds the operator command line
```

`rupa-build` reads the directory at build time and generates a **catalog**.
Adding a migration means adding a file. Versions are either numbered
(`0001_`) or timestamped, chosen per stream. An application can have several
independent streams, each with its own database.

## Four kinds of migration

| kind | file | what it is | checksummed |
|---|---|---|---|
| **SQL** | `NNNN_name.sql` | a script, split statement by statement with a dialect-aware lexer | the script |
| **Planned Rust** | `NNNN_name.rs` with `schema_change!`, or implementing `PlannedMigration` | a pure `plan()` of typed schema operations, rendered per dialect | the plan |
| **Scripted Rust** | `NNNN_name.rs` or a directory implementing `Migration<S>` | imperative code that can query, transform data and run steps in between | metadata only |
| **Snapshot** | in `snapshots/` | the full schema at a version, so new databases skip replaying history | the script or plan |

A planned migration describes the schema in Rust, so one migration works on
every engine:

```rust
rupa::table!(Accounts = "accounts" {
    #[id(generated)] id: i64,
    nick: Option<VarChar<64>>,
    prefs: Json<Prefs>,
});

impl PlannedMigration for CreateAccounts {
    fn plan(&self) -> Plan {
        Plan::new()
            .create_table(Table::of::<Accounts>())
            .create_index(Index::on("accounts_nick", Accounts::NICK).unique())
    }
}
```

The schema operations cover tables and columns, bounded and fixed-length
types, exact decimals, expression and partial indexes, index kinds (B-tree,
hash, GIN, GiST), `CHECK` and `UNIQUE` constraints, and foreign keys
including composite ones. PostgreSQL-only features (extensions, operator
classes such as `TrgmOps`, native SQL steps) come from a `PgPlanExt` trait
that the PostgreSQL drivers export. The portable `Plan` never grows a variant
only one engine understands.

### `schema_change!`

> `schema_change!`, type steps, transactions inside a migration and name
> checks are new after `0.1.0-pre.4`, and still in
> [pull requests under review](https://github.com/upwell-rs/rupa/pull/293).

`schema_change!` writes a planned migration as steps. RUPA can read it without
running it, so it also works for [Schema Generation](Schema-Generation) in the
same crate:

```rust
//! Create the tags table.

use rupa::VarChar;

rupa::schema_change! {
    /// Creates `tags`.
    pub CreateTags;

    up {
        /// Labels attached to notes.
        create_table "tags" {
            #[id(generated)] id: i64,
            #[column(references = "notes"."id", on_delete = cascade)] note_id: i64,
            label: VarChar<64>,
        }
        create_unique_index "tags_note_label" on "tags" (note_id, label);
    }

    down { drop_table "tags"; }
}
```

The type has the file's name in PascalCase: `0002_create_tags.rs` declares
`CreateTags`. Other steps are `alter_table`, `rename_table`, `add_unique`,
`drop_index`, the type steps below and `sql ".."` for anything else. Without a
`down` block the migration can't be reverted. The `///` comments and extra
attributes go to the generated entity; they aren't in the checksum.

### Types

`create_type`, `alter_type`, `rename_type` and `drop_type` manage
[enums and composites](Entities-and-Tables#enums-composites-arrays-and-sets),
as methods of `Plan` and as steps of `schema_change!`:

```rust
alter_type "tier" {
    add value "Trial" before "Free";
    rename value "Paid" to "Plus";
}
```

- **Enum steps work on every engine.** MySQL and SQLite have no enum types, so
  RUPA changes the columns of the enum there. On MySQL, give each change of an
  enum a migration of its own: its DDL commits statement by statement.
- **Composites are PostgreSQL only.** Elsewhere their steps run nothing and
  warn, and a column of one is refused.
- PostgreSQL can't remove a label, so there is no step for it.

### Transactions inside a migration

PostgreSQL can't use a new enum label until the transaction that added it
commits. `Plan::commit()`, or a `transaction { .. }` block in
`schema_change!`, commits in the middle of a migration:

```rust
Plan::new()
    .alter_type(STATUS, TypeChange::AddValue { value: "paid", position: ValuePosition::Last })
    .commit()
    .sql("UPDATE orders SET status = 'paid' WHERE paid_at IS NOT NULL")
```

Each part is journaled when it commits. If a later part fails, the earlier
ones stay, and the next `apply` continues with the first part that didn't
commit. Until it has finished, `revert` is refused. Use it only where a step
needs an earlier one to be committed; otherwise write two migrations.

**Upgrade every runner of a database first.** An older RUPA can't read the
history once a migration with a commit has run, also after it has finished.

## Checksums: what is frozen

An applied migration is history. If its content changes, `apply` refuses to
continue. What counts as "content" depends on the kind:

- **SQL**: the script body. Comment headers (the description) are excluded,
  so you can reword them.
- **Planned**: the plan itself, so editing the source without changing the
  plan is fine. If a shared entity used by a plan changes, the plan changes
  and the checksum catches it.
- **Scripted Rust**: identity metadata only (stream, version, kind, policy,
  declared inputs). Hashing Rust code would promise guarantees about runtime
  behaviour that a checksum can't give. Instead, `rupa-build` **isolates**
  scripted migrations: they can't reach `crate::`, `super::` above
  themselves, `#[path]` modules or include files outside their directory. A
  migration can't silently start depending on code that changes later.
  Declare the tables it needs locally with `rupa::table!`.

Checksums are dialect-specific when the rendering depends on the dialect. The
format is versioned (`rupa-artifact-v1/sha256`). The encoding is frozen once
shipped: changing it needs a new format version, never an edit to pinned
digests.

## Applying

```rust
use rupa::migrate::sync::Apply;            // or rupa::migrate::asynchronous::Apply

let report = db::migrations::catalog()?.apply(SqliteExecutor::open("app.db")?)?;
```

`apply` takes a **dedicated** connection, not a pool. It holds the engine's
lock for the whole run:

- **PostgreSQL**: an advisory lock keyed by the target's identity. It is
  checked before every write. If the lock is lost, the session is poisoned.
- **MySQL**: named locks. DDL commits implicitly on MySQL, so only
  non-transactional migrations are allowed there. Transactional requirements
  are refused before the run starts.
- **SQLite**: a claim row, plus an authorizer that blocks writes to RUPA's
  own tables.

Each migration runs in its own transaction where the engine allows it.
Mark a migration `nontransactional` in its header for operations such as
PostgreSQL `CREATE INDEX CONCURRENTLY`:

```sql
-- Index titles without blocking writes.
-- rupa: { policy: nontransactional }
CREATE INDEX CONCURRENTLY notes_title ON notes (title);
```

### Order and late migrations

By default, a migration older than the newest applied one (for example, one
merged from a long-lived branch) **blocks** `apply`. `Order::AllowLate`
permits it for a single run, as an explicit decision.

### Safety checks

Before anything is sent, the engine refuses scripts that could break the
session or bypass history: transaction control inside a transactional script,
statements against RUPA's reserved tables, MySQL `sql_mode` or prepared
statements, PostgreSQL changes to `standard_conforming_strings`, and more.
The engine also follows what each migration makes, renames and drops, and
refuses a step on something an earlier one dropped or renamed. With the
`schema` feature of `rupa-migrate` it reads SQL migrations for this too:
tables, types, views, functions, triggers, sequences and extensions. A name no
migration creates is only a warning from `validate`.

Statement and lock-wait timeouts can be set per session
(`Timeouts::new().with_statement(..)`, PostgreSQL). They are restored when the
session ends.

## Reverting, adopting, recovering

- **Revert** runs down scripts (`.down.sql`, or `down` in Rust) to a version
  or for the last N migrations. History is append-only: a revert is recorded
  as a new `down` row that refers to what it undid, and nothing is edited.
- **Adopt** marks an existing, hand-managed database as being at version V,
  with a reason and evidence that are journaled. Nothing is verified, and the
  report says so.
- **Recover** resolves an attempt whose outcome is unknown (the process died
  mid-migration). An operator states what happened (`completed`, `restored`),
  with a reason. The engine never guesses.
- **Snapshots** let a fresh database start at the snapshot's version.
  Reverts can't cross the boundary a snapshot covers.

## Operator commands

`migration-cli` gives you an embeddable clap command line. RUPA ships no
binary of its own; your application's `main` runs it:

```rust
#[derive(Subcommand)]
enum Stream { Primary(Migrate), Reporting(Migrate) }

match App::parse().stream {
    Stream::Primary(m) => execute(&m, &db::migrations::catalog()?, connect),
    Stream::Reporting(m) => execute(&m, &db::reporting::catalog()?, connect),
}
```

```sh
app primary status
app primary plan --through 12
app primary apply
app primary revert --last 1 --dry-run
app primary validate                     # every engine, offline
app primary create add_tags --as planned
```

`--format json` prints a versioned report (`rupa-migrate-report/1`) for CI and
deploy tooling. Exit codes are stable:

| exit | status | meaning |
|---|---|---|
| 0 | `success` | done, or nothing blocking |
| 1 | `failed` | database, filesystem or connection failure |
| 2 | `usage` | invalid arguments |
| 3 | `blocked` | refused before changing anything |
| 4 | `busy` | another runner owns the target |
| 5 | `uncertain` | an unresolved attempt needs `recover` |
| 6 | `reconciled` | interrupted attempts were rolled back; run it again |
| 7 | `migration` | a migration body failed; earlier commits remain |

Passwords in URLs are redacted from every report, including inside driver
errors that echo the connection string.

## Not yet

- Migrations through the type-erased `Database` (#135). Use the native
  driver connection for now.
- Generating migrations by diffing entities against a database. This is a
  deliberate non-goal for 0.1; the other way, entities from migrations, is
  [Schema Generation](Schema-Generation). See
  [Design Decisions](Design-Decisions#migrations-are-explicit).
