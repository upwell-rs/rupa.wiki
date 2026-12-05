# Writes

Inserts, updates, deletes and upserts are queries like any other: a
builder produces a `Query<R>`, and `.execute(&connection)` runs it. Which
columns a write may touch is decided by the entity's
[capabilities](Entities-and-Tables#entity-capabilities) and its
[write shapes](Entities-and-Tables#write-shapes) (`Insertable`,
`Updatable`).

## Insert

```rust
insert::<User>().value(&new_user).affected();          // Query<u64>
insert::<User>().values(&rows).affected();             // one multi-row statement
insert::<User>().value(&new_user).build::<bool>();     // any row inserted
insert::<User>().value(&new_user).returning_one();     // Query<User>
insert::<User>().values(&rows).returning_all();        // Query<Vec<User>>
```

- `value(&v)` / `values(&[v])` take an `Insertable<User>`: an input struct
  with the columns to set, or the entity itself for whole rows. The derive
  checks at compile time that every non-nullable, non-generated column is
  set. The table needs the `insert` capability.
- `values` writes **one** statement for all rows. Rows × columns must stay
  under the dialect's parameter limit (32 766 on SQLite, 65 535 elsewhere),
  so split very large batches yourself.
- **`RETURNING`** gives back the stored rows, including generated ids and
  defaults. It is never emulated: MySQL has no `RETURNING`, so a returning
  terminal fails there when rendered (`UnsupportedCapability(Returning)`)
  instead of running a second query. Name the result type with
  `returning::<R>()` when it isn't `returning_one`/`returning_all`.

## Update

```rust
update::<User>().one(&user).affected();                // a full row, by its id
update::<User>().one(&patch).affected();               // a keyed patch, by its id
update::<User>().apply(&patch).filter(User::ACTIVE.eq(false)).affected();
update::<User>().set(User::NICKNAME, &None).filter(User::ID.gt(10)).affected();   // needs `update_columns`
update::<Item>().set_expr(Item::LABEL, Item::NAME).affected();                     // a column from an expression
```

| method | what it does | needs |
|---|---|---|
| `one(&v)` | sets `v`'s columns on the row `v`'s id names | an `Updatable` with an id (a full entity or a keyed patch) |
| `apply(&v)` | adds `v`'s assignments without restricting rows | an `Updatable`; combine with `filter` |
| `set(col, &value)` | sets one column to a value, encoded as the entity stores it | the `update_columns` capability |
| `set_expr(col, expr)` | sets a scalar column to an expression over the entity's columns (another column, a [correlated subquery](Subqueries#correlated-subqueries)) | the `update_columns` capability |
| `filter(cond)` | restricts the rows; repeated calls are ANDed | |

Patch fields are `Option<_>`: `None` leaves a column unchanged, and
`Some(None)` on an `Option<Option<T>>` sets `NULL`. A patch whose fields
are all `None` has no assignments, and rendering refuses it
(`RenderError::EmptyUpdate`) instead of writing invalid SQL.

## Delete

```rust
delete::<User>().one(&user).affected();                // by the entity's id
delete::<User>().by_id(&42).affected();                // by an id, borrowed
delete::<Entry>().by_id(&("main", "a.b")).affected();  // a composite key
delete::<User>().filter(User::ACTIVE.eq(false)).affected();
```

`by_id` takes any key the id accepts: the id itself, `&str` for a `String`
id, a tuple for a composite key. A key that can't identify a row fails with
`ResultError::Key` before anything runs. The table needs the `delete`
capability.

## Results

| terminal | update / delete / insert |
|---|---|
| `affected()` | `u64`: rows inserted, deleted, or **matched** by an update |
| `build::<bool>()` | whether any row was written |
| `build::<u64>()` | as `affected()` |

An update counts matched rows, as PostgreSQL does, on every backend: the
MySQL drivers connect with `CLIENT_FOUND_ROWS`, so a row set to the value
it already had still counts.

> **Updates and deletes without a filter touch every row.** `update` and
> `delete` without `one`, `by_id` or `filter` apply to the whole table,
> as their SQL does. Nothing refuses it, so review a write whose filter is
> built conditionally.

`RETURNING` is available on inserts and upserts only; the update and delete
builders have no returning terminal.

## Upserts

An upsert is one atomic statement: of two writers racing on the same key,
one inserts and the other updates (or skips). Never write "select, then
insert or update": two writers can both see nothing and both insert, or
lose an increment.

```rust
use rupa::excluded;

insert::<Setting>()
    .value(&row)
    .on_conflict((Setting::STACK, Setting::KEY))     // or .on_constraint("settings_stack_key")
    .do_update((Setting::VALUE, Setting::UPDATED_AT))
    .affected();

insert::<Setting>()
    .value(&row)
    .on_conflict((Setting::STACK, Setting::KEY))
    .do_update_set([
        Setting::VALUE.to(excluded(Setting::VALUE)),  // the proposed value
        Setting::HITS.to(0_i64),                      // a bound value
    ])
    .outcome();                                       // Query<Upserted>: Inserted | Updated | Skipped

insert::<Setting>().value(&row).on_conflict(Setting::KEY).do_nothing().returning_one();
```

- **The target** is one column, a tuple of columns, or a named unique
  constraint (`on_constraint`). A conflict on any other unique key is still
  an error.
- **`do_update(cols)`** overwrites those columns with the proposed values.
  **`do_update_set([..])`** takes assignments (`E::FIELD.to(value)`), where
  the value is another column (the existing row), `excluded(E::FIELD)` (the
  proposed row) or a bound value. Each assignment sees the row as it was
  before the update. Both need `update_columns`; every upsert needs
  `insert`.
- **`do_nothing()`** keeps the existing row.

| terminal | PostgreSQL, memory | SQLite | MySQL |
|---|---|---|---|
| `affected()` | 1 per inserted or updated row, 0 per skipped | same | 1 per inserted, skipped or unchanged row, 2 per updated |
| `build::<bool>()` | whether any row was written | same | `do_update`: always true; `do_nothing`: refused |
| `outcome()` → `Upserted` | `Inserted`, `Updated` or `Skipped` | `do_nothing` only; `do_update` refused | refused |
| `returning_one()` / `returning_all()` | the stored rows (none for a skipped one) | same | refused: no `RETURNING` |

rupa refuses where a backend can't give a reliable answer, rather than
guessing (`ConflictError::OutcomeUnknown`):

- **MySQL** has no conflict target: `ON DUPLICATE KEY UPDATE` fires on any
  unique key. rupa renders it only when the entity's declared
  `unique_keys` prove the target is the only key the row can conflict on
  (`#[entity(unique_keys("settings_stack_key" = (stack, key)))]`), and
  otherwise fails with `ConflictError::AmbiguousTarget`. More MySQL rules
  (assignment order, the row alias, deadlocks) are on
  [Driver-mysql](Driver-mysql#refusals-and-quirks).
- **SQLite** can't name a constraint: `on_constraint` fails with
  `ConflictError::ConstraintTarget`.
- **Memory** knows only the primary key and declared unique keys
  (`ConflictError::UnknownTarget` otherwise).
- `outcome()` covers exactly one row; an insert of several rows is refused.

[`docs/upserts.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/upserts.md)
has the full reference.

## Writes in repositories and `#[query]`

```rust
#[repository]
pub trait Settings {
    #[query(insert, returning)]
    fn create(&self, s: &NewSetting) -> Result<Setting, DatabaseError>;

    #[query(update)]
    fn patch(&self, p: &SettingPatch) -> Result<bool, DatabaseError>;

    #[query(delete, entity = Setting)]
    fn remove(&self, id: i64) -> Result<u64, DatabaseError>;

    #[query(delete, entity = Setting, filter = stack == $stack)]
    fn clear(&self, stack: &str) -> Result<u64, DatabaseError>;

    #[query(upsert, entity = Setting, on = (stack, key), update = value)]
    fn put(&self, s: &NewSetting) -> Result<u64, DatabaseError>;

    #[query(upsert, entity = Setting, on_constraint = "settings_stack_key", do_nothing)]
    fn put_if_absent(&self, s: &NewSetting) -> Result<Upserted, DatabaseError>;

    #[query(upsert, on = (stack, key), update = (value, hits), returning)]
    fn save(&self, s: &Setting) -> Result<Option<Setting>, DatabaseError>;
}
```

- `insert` takes one row (`&T`) or many (`&[T]`). `update` takes a full row
  or a keyed patch and updates by id; it takes its entity from the
  signature and no `filter`. `delete` deletes by id, or with `entity = T,
  filter = ..` every row the filter matches.
- `upsert` takes `on = field | (a, b)` or `on_constraint = "name"`, and
  `update = field | (a, b)` or `do_nothing`; each list takes at most 8
  fields. The entity is `entity = T`, or the parameter's type when that is
  the entity.
- `returning` is available on `insert` and `upsert`, not on `update` or
  `delete` (a compile error).
- The return type picks the result: `u64` (affected rows), `bool` (any row
  written), `Upserted`, or with `returning` the stored row(s).

The example
[`sqlite_repository_crud.rs`](https://github.com/upwell-rs/rupa/blob/release/stable-api/crates/rupa/examples/sqlite_repository_crud.rs)
runs all of these against SQLite. See [Repositories](Repositories) for the
rest of the grammar.
