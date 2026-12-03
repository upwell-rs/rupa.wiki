# Entities and Tables

An **entity** is a Rust struct mapped to one table. Its attributes and field
types are the whole mapping. Nothing is read from naming conventions, and
nothing is generated that you didn't ask for.

## The `Entity` derive

```rust
use rupa::prelude::*;

#[derive(Entity)]
#[entity(table = "users", schema = "app")]
struct User {
    #[id(generated)] id: i64,
    email: VarChar<320>,
    nickname: Option<String>,
    #[column(name = "created", generated)] created_at: DateTime<Utc>,
    prefs: Prefs,                 // Serialize + Deserialize: a JSON column
}
```

It generates:

- `Relation`: the table's identity (schema and name), its id columns, and
  constant column metadata (`Relation::COLUMNS`: SQL type, nullability,
  primary key, generation, foreign-key target).
- `Entity`: the id type and field values, plus `FromRow` to decode by
  position.
- One typed **column handle** per field: `User::EMAIL: Column<User,
  VarChar<320>, Scalar>`. Handles are how queries name columns, so a typo
  or a type mismatch fails to compile.

An entity with only `#[derive(Entity)]` can be read and nothing else.

### Entity attributes

| attribute | meaning |
|---|---|
| `#[entity(table = "..")]` | the table. Required, never inferred. |
| `#[entity(schema = "..")]` | the schema the table lives in. Optional. |
| `#[entity(unique_keys("name" = (a, b), ..))]` | every unique key besides the primary key. MySQL upserts need it to prove a conflict target. |
| `#[entity(foreign_key(fields = (a, b), references = E, relation = name))]` | a composite foreign key onto `E`'s composite id, checked part by part at compile time. |
| `#[rupa(crate = path)]` | the crate root generated code names, when `rupa` is re-exported under another path. |

### Field attributes

| attribute | meaning |
|---|---|
| `#[id]` | the primary key. Two to four `#[id]` fields make a composite key, `Entity::Id = (A, B, ..)` in field order. |
| `#[id(generated)]` | a key the database assigns (identity / autoincrement). Inserts leave it out. A composite key is never generated. |
| `#[column(name = "..")]` | the column name. Defaults to the field name. |
| `#[column(generated)]` | the database supplies the value (defaults, generated columns). Entity-level inserts and updates skip it. |
| `#[column(references = E)]` | a single-column foreign key onto `E`. The field's type must match `E`'s id type; this is checked at compile time. It also declares a relation for joins. |
| `#[column(scalar)]` / `#[column(json)]` | overrides the inferred column kind. |

## Column types

The column kind is chosen at compile time from the field type:

| field type | column |
|---|---|
| `bool`, `i16`, `i32`, `i64`, `f32`, `f64` | the matching SQL type |
| `String` | unbounded text |
| `VarChar<N>` | bounded text, `VARCHAR(N)`. Values longer than `N` are rejected, never truncated. |
| `Vec<u8>`, `VarBinary<N>`, `[u8; N]` | bytes, bounded bytes, fixed-length bytes (enforced with a length `CHECK`, not padding) |
| `Decimal<P, S>` (feature `decimal`) | exact decimal on `rust_decimal`, precision up to 28. SQLite stores it as a scaled integer and allows `P <= 18`. |
| `chrono::NaiveDate`, `NaiveTime`, `NaiveDateTime`, `DateTime<Utc>` (feature `chrono`, default) | date, time, timestamp, timestamptz |
| `uuid::Uuid` (feature `uuid`, default) | UUID: `uuid` on PostgreSQL, `CHAR(36)` on MySQL |
| `Option<T>` | the nullable column of `T` |
| any other `Serialize + DeserializeOwned` type | a JSON document column (`jsonb` on PostgreSQL) |
| `Json<T>` | an explicit JSON document. It tells SQL `NULL` (`None`) apart from JSON `null`. |

Your own types can be columns by implementing `ColumnKind` and
`ScalarColumn`. The
[`docs/migrations.md` "Extending column types"](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/migrations.md#extending-column-types)
section shows a `BigText` and a pgvector-style `Vector<N>`. Kinds that need a
cast to bind (`tsvector`, `vector(N)`) are limited to DDL and indexes for now;
read and write their values with raw SQL until #91 lands.

**Why bounded types?** `VarChar<N>` puts the length into the type, so the
migration DDL, the Rust-side check and the database's check all agree. An
oversized key passed to `get` is refused before anything is sent, instead of
being truncated into a different key.

## Entity capabilities

An entity can be read with `select` and nothing more until it opts in.
Which statements its table supports are the entity's **capabilities**,
declared as options on `#[entity(..)]`:

```rust
#[derive(Entity)]
#[entity(table = "users", schema = "app", get, insert, delete)]
struct User { /* .. */ }
```

| option | trait | allows |
|---|---|---|
| `get` | `CanGet` | `get::<E>(&id)` and `#[query(get)]` |
| `insert` | `CanInsert` | `insert::<E>()` through any insert shape, upserts, `#[query(insert)]` and `#[query(upsert)]` |
| `update_columns` | `CanUpdateColumns` | `update::<E>().set(..)` / `.set_expr(..)`, an upsert's `do_update` / `do_update_set` |
| `delete` | `CanDelete` | `delete::<E>()` by id, by entity value or by filter; `#[query(delete)]` |

A missing capability is a compile error that names the option to add
("`AuditEntry` has no `delete` capability"). An audit log without `delete`,
a view without `insert`, or an append-only table filled by triggers can't
be written by mistake.

These are capabilities, not permissions: there is no authorization system.
They say what the table supports, for every caller. Who may do what is the
database's business (roles, [row-level security](Connections-and-Transactions#row-level-security-postgresql)).

### Write shapes

The struct you read is rarely the struct you write. A **write shape** is the
capability a separate value brings for an entity: `Insertable<E>` says "I
am an insert into `E`", `Updatable<E>` says "I am a patch of `E`". Both live
in `rupa::capability` next to the entity capabilities, because they are the
same idea seen from the value's side. Declare inputs separately and point
them at the entity:

```rust
#[derive(Insertable)]
#[insertable(entity = User)]
struct NewUser { email: VarChar<320>, prefs: Prefs }

#[derive(Updatable)]
#[updatable(entity = User)]
struct RenameUser {
    #[id] id: i64,
    nickname: Option<Option<String>>,   // None = unchanged; Some(None) = set NULL
}
```

The derive checks at compile time that:

- each field exists on the entity with the same type, and
- an insert shape sets every non-nullable, non-generated column.

Patch fields are `Option<_>`, and `None` means "leave unchanged". A patch
with an `#[id]` field targets that one row. A patch without one applies to a
filter: `update::<User>().apply(&p).filter(..)`.

How the two kinds combine:

- **Inserting needs both** the `insert` capability and an insert shape. The
  table must accept inserts, and the value must set its required columns.
- **Updating through a shape needs only the shape.** Declaring
  `RenameUser` is the opt-in to the columns it writes, and that includes a
  whole-row `Updatable` derived on the entity itself.
- **Setting columns without a shape** (`update::<User>().set(..)`, an
  upsert's `do_update`) needs `update_columns`.

Deriving `Insertable` or `Updatable` on the entity itself is for when the
whole row really is the input.

## Keys

- **Single keys** are any scalar type: `i64`, `Uuid`, `String`,
  `VarChar<N>`, bytes.
- **Composite keys** have two to four `#[id]` fields. They work everywhere a
  single key does: `get`, `delete`, upserts, repositories, joins, foreign
  keys and migration DDL.
- **Lookups borrow.** `get`, `delete().by_id` and repository methods take
  any key the id accepts (`IdArg`): the id itself, `&str` for a `String` or
  `VarChar<N>` id, `&[u8]` for a byte id, or a tuple for a composite key.
  A caller holding a `&str` never allocates a `String` to look a row up:

```rust
#[derive(Entity)]
#[entity(table = "entries", get)]
struct Entry {
    #[id] stack: VarChar<64>,
    #[id] key: String,
    value: String,
}

let e = get::<Entry>(&("main", "a.b")).execute(&db)?;
```

## Relations

A relation is declared, never inferred from a field called `author_id`:

```rust
#[derive(Entity)]
#[entity(table = "books")]
struct Book {
    #[id] id: i64,
    #[column(references = Author)] author_id: i64,
    title: String,
}
```

That gives the foreign key to migrations, and lets `join::<Author>()` find
the join condition. See [Queries → Joins](Queries#joins).

## Tables without a row type: `table!`

Sometimes you need typed columns but no struct to decode into. The main case
is a migration, which must describe the table **as it was then** and not as
the application's entity looks today. `rupa::table!` declares a typed snapshot:

```rust
rupa::table!(Accounts = "main"."accounts" {
    #[id(generated)] id: i64,
    #[column(references = Owners)] owner_id: i64,
    nick: Option<VarChar<64>>,
    prefs: Prefs,
});

update::<Accounts>()
    .set(Accounts::NICK, &None)
    .filter(Accounts::ID.gt(10))
```

- The plain form is a zero-sized marker. It implements `Relation`, so it
  supports schema builders, unkeyed `update`/`delete` and insert shapes, but
  not selects. It has the `insert`, `update_columns` and `delete`
  capabilities.
- `table!(Accounts = "accounts" as Row { .. })` also emits a `Row` struct
  with every derive and all four capabilities, for migrations that read
  data.
- A `table!` and the entity it was copied from produce the **same
  checksum**, so copying an entity into a migration is safe.

## Entity vs Relation

This split runs through the API, so it helps to know it:

- **`Relation`** is the table: its name and columns. Schema operations,
  unkeyed writes and insert shapes need only this.
- **`Entity`** is a `Relation` plus a row type: decoding and key values.
  Selects, `get` and keyed updates and deletes need an `Entity`.

A hand-written `Entity` must implement `Relation` too.
