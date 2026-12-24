# Design Decisions

This page records the decisions that shape RUPA and the reasons behind them.
Most of them trade some convenience for explicitness, predictability or
safety. If a choice looks strange, the reason is probably here.

---

## Explicit over inferred

**Decision.** Nothing is derived from names. The table is
`#[entity(table = "..")]`, never the pluralized struct name. A relation is
`#[column(references = Author)]`, never "a field called `author_id`". Join
conditions, conflict targets and unique keys are all declared.

**Why.**
- **Renames are safe.** Renaming a Rust struct or field never quietly
  changes which table or column a query touches.
- **Code review sees everything.** The mapping is on the struct. There are no
  conventions to remember and no configuration hidden elsewhere.
- **No surprises across databases.** Naming conventions differ between
  engines, schemas and teams. Explicit declarations don't.

**Cost.** A few more attributes than a convention-based ORM.

---

## Queries are values; the core does no IO

**Decision.** `rupa-core` is sans-IO. Builders produce `Query<R>`, a plain
value holding a dialect-neutral IR. Rendering (`rupa-sql`) and execution
(drivers) are separate layers.

**Why.**
- **Testing.** A query can be rendered and inspected without a connection,
  or evaluated by the in-memory backend.
- **Caching.** Because the IR is data, its *shape* can be hashed, and the
  rendered SQL reused across calls with different values (see
  [Performance](Performance)).
- **Drivers stay small.** A driver binds values, reads rows and classifies
  errors. Everything else is shared, so all drivers behave the same.
- **Portability.** The same query value runs on PostgreSQL, MySQL, SQLite or
  in memory.

---

## Values are always bound

**Decision.** A value enters the IR only as a parameter node. Rendering never
writes a value into SQL text. That covers DSL functions and JSON paths too.
`raw().sql(..)` only accepts `&'static str`, so even raw SQL can't be built
by string formatting.

**Why.** SQL injection becomes structurally impossible through the API,
rather than something you have to remember. It also makes the render cache
sound: values never influence the SQL text, so the text can be shared.

---

## Statements are built once; a lowering never sees a bound value

**Decision.** A repository method whose statement doesn't depend on its
values builds it once, renders it once per dialect, and binds each call's
arguments borrowed (#36). For that to be sound, how a statement renders
can't depend on the values bound to it, so the IR keeps bound values out of
reach: a call's value is a *slot* (`ExprNode::Param(slot)`), not a value. A
DSL function's lowering sees the dialect, its arguments' types, and whether
each argument is a column, a parameter or a constant. It never sees a bound
value, and there is no run-time check to forget, because there is nothing
to inspect. What a lowering may read are **constants**: a `#[dsl::function]`
parameter that isn't an `Expr<T>` (such as `suffix: &str`), or a value it
makes with `Expr::constant`. Constants are part of the statement and are
still bound as parameters.

**Why.** A lowering that branched on a value ("skip this filter for a
sentinel") would make one statement render differently per call, which
rules out rendering it once. Choices like that belong in Rust before the
query is built, or in an `Option` filter. `DslFnDef` is `#[non_exhaustive]`,
so an opt-in for functions that must see values (rendered per call) can be
added later without a breaking change, if a real need appears.

---

## Opt-in capabilities

**Decision.** `#[derive(Entity)]` gives reads only. Looking up by id,
inserting, updating columns and deleting are the entity's
**capabilities**, opted into on the attribute:
`#[entity(table = "..", get, insert, delete)]`. Write shapes
(`#[derive(Insertable)]`, `#[derive(Updatable)]`) are the same idea from the
value's side: what a separate input struct or patch can do for an entity.

**Why.** An audit-log table shouldn't have a `delete`. A view shouldn't have
an `insert`. When the capability isn't declared, the mistake doesn't
compile. Separate write shapes (`#[insertable(entity = User)] struct NewUser`)
keep "what I read" and "what I write" apart, and the derive checks they
agree.

**Why "capability" and not "permission".** A permission suggests an
authorization system, with users and roles. These options say what the table
supports, for every caller. Authorization stays where it belongs, in the
database (roles, [row-level security](Connections-and-Transactions#row-level-security-postgresql)).

---

## PostgreSQL semantics are the reference, and RUPA refuses rather than approximates

**Decision.** A query means the same thing on every backend. Where engines
differ, RUPA renders SQL that reproduces PostgreSQL's behaviour. Where it
can't do that reliably, it **refuses with a typed error before running**.
A shared conformance suite checks every driver against the same
expectations.

Examples of refusing instead of guessing:

- MySQL upserts render only when the declared unique keys prove the conflict
  target (`ON DUPLICATE KEY UPDATE` fires on *any* unique key).
- `outcome()` (inserted vs updated) is refused where the backend can't tell
  the two apart.
- `RETURNING` isn't emulated with a second query on MySQL.
- JSON values have no `<`/`>` comparisons, because engines order JSON
  differently.
- Row-level security exists only on PostgreSQL. It isn't simulated elsewhere.
- A key too long for its `VarChar<N>` id is refused, never truncated into a
  different key.

**Why.** An ORM that "mostly works" across databases moves bugs from
development to production, where the database differs. A refusal at
development time is cheap. A silently different answer is not.

---

## No artificial bounds

**Decision.** RUPA refuses an input, a type or a combination only when it is
unsound or ambiguous. When there is an obvious meaning, it is supported.

Two examples shaped the rule:

- **Pools stream.** A stream needs one connection for its whole life. That
  is no reason to refuse pools: the stream checks one out and holds it.
  Running out of connections because of many open streams is ordinary pool
  behaviour, not a hazard to design around.
- **Filters take plain fields.** `#[derive(Filter)]` started out as
  "optional criteria", and refused fields that weren't `Option`. But a
  plain field has an obvious meaning: a criterion every search has.

**Why.** Every refusal is friction the user has to work around, usually by
writing the same thing by hand, with less checking. A "can't" in an old
issue is often a scoping note from when the work was split, not a technical
limit, so it gets checked before anything is designed around it. What stays
refused has a reason that can be written down: a cursor over keys that
aren't unique would repeat or skip rows, and `page` together with `limit`
is ambiguous.

---

## The Rust entity is the schema source

**Decision.** The entity and the migrations are the source of truth. RUPA
doesn't check SQL against a live database at compile time (SQLx's `query!`).
Entities can be [generated from the migrations](Schema-Generation), which needs
no database either; that is optional.

**Why.** Builds don't need a database or cached query metadata. The schema is
reviewed as Rust code. Migrations are explicit artifacts with checksums.

**Cost.** If the deployed database drifts from the entities, the compiler
won't notice. Migrations and the test suite catch it instead. With entities
written by hand, a column that a migration renames is caught when tests run;
with generated ones it is caught at compile time, as in Diesel. See
[Comparison](Comparison-with-other-ORMs#what-each-does-better).

---

## Sync and async are equal citizens

**Decision.** Every runtime contract exists twice, in `rupa::sync` and
`rupa::asynchronous`, with identical names. Drivers enable the mode they
implement. The core compiles with neither. There is one way to run anything:
`query.execute(&connection)`, and the connection's mode decides whether you
`.await`.

- An async repository runs on sync connections without an adapter
  (`Blocking` hands back already-completed futures).
- RUPA **never blocks on a future**. Blocking inside a current-thread runtime
  can deadlock, so async repositories accept only `async fn` methods. The
  old blocking helpers were removed.

**Why.** CLIs, migrations and SQLite workloads are naturally sync. Services
are async. Both deserve a native API without `block_on` glue, and code
written against a repository trait shouldn't care which one it's running on.

---

## Zero-cost, measured against hand-written code

**Decision.** On the default path (a concrete repository or executor on a
typed connection or pool, sync or async), RUPA aims to do **the same work as
hand-written driver code for the same statement, and no more**. We get as
close as we possibly can **without sacrificing API usability or actual
performance**. Hand-written baselines sit next to the RUPA cases in the
benchmarks (#201), so the distance is a number, not a claim.

**Why.** An ORM is on the hot path of every request, and "zero-cost
abstraction" only means something if it's checked against the code you'd
otherwise write. Two limits keep it honest:

- **Usability comes first.** Optimisations go behind the API, into macros,
  statics and drivers. They never force type-level gymnastics, unreadable
  errors or slow compiles on users.
- **Allocations are a proxy.** A path can allocate nothing and still be slow.
  Hot-path changes also have to get the algorithm right: O(1) lookups,
  shared state built for contention, no hidden round trips, SQL that keeps
  indexes usable, and batched relation loading instead of N+1 queries.

This is also why RUPA doesn't build SQL in the type system the way Diesel's
query types do. With repository statements built once per method (#36),
the steady state is the same: no lookup per call. Building SQL at compile time
would save only the first render, at the cost of a second renderer, a type
per column and exactly the usability above. Types are used for correctness
instead (#94). The full principles are in
[`docs/design/performance.md`](https://github.com/upwell-rs/rupa/blob/release/stable-api/docs/design/performance.md)
and on the [Performance](Performance#the-goal) page.

---

## Static dispatch by default, dynamic by opt-in

**Decision.** Repositories are generic over their connection and
monomorphized. Run-time driver selection (`rupa::connect`, `Database`) is the
`dynamic` feature.

**Why.** Most applications know their database at compile time and shouldn't
pay for type erasure. Measured: a repository over a typed SQLite pool adds
about 70 ns; the erased `Database` adds about 0.25 µs more per call. That's
negligible next to a network round trip, but it's still opt-in.

---

## Repositories are dyn-compatible traits

**Decision.** Every `#[repository]` trait can be used as `Arc<dyn Trait>`. In
the trait, async methods return `RepoFuture`, one boxed future per call. The
generated `{Trait}Repo<C>` has inherent methods with the same names that
return **unboxed** futures. There used to be a separate static-dispatch mode;
it was removed in favour of this single mode.

**Why.** Dependency injection, mocks and decorators need `dyn`. Concrete code
shouldn't pay for it. One mode means one thing to learn. The remaining box
for `query.execute` on async engines exists because `impl Trait` in
associated types isn't stable yet. It goes away when it stabilizes, and #174
works on making `RepoFuture` allocation-free.

---

## One `Connection` abstraction

**Decision.** Pools, connections, transactions, savepoints, RLS transactions,
and references or smart pointers to any of them all implement `Connection`.
Repositories and queries take any of them.

**Why.** Earlier designs had separate repository, view and transaction-session
types. Every function then needed a `_tx` twin. With one abstraction a
repository moves into a transaction (`open_tx`, `tx(&tx)`) without new
types, and an injected `Arc<dyn Trait>` can borrow a caller's transaction.

---

## Unknown outcomes poison; nothing is repaired by guessing

**Decision.** If an async `BEGIN`, `COMMIT`, `ROLLBACK`, savepoint or lock
operation is cancelled mid-flight, or its answer is lost to an IO error, the
connection is **poisoned**. It fails every statement, and pools discard it. A
cancelled `COMMIT` is never retried. The migration engine follows the same
rule: an interrupted attempt is recorded as *uncertain* until an operator
recovers it.

**Why.** After an interrupted `COMMIT` nobody knows whether the data was
written. Any guess (retry, assume rollback, carry on) can duplicate writes or
run later statements inside a transaction nobody tracks. Closing the session
lets the server roll back whatever it still holds. That's the only
consistent state.

---

## Typed errors, never strings

**Decision.** Errors carry structure: `ErrorKind` trees, `#[source]` chains,
structured `RowError` variants and `DecodeError` reasons, the driver's own
error, and a parser's or library's own error as the `source()` (#204). A typed error is
never flattened into a `String` variant. Growing enums are
`#[non_exhaustive]`.

**Why.** Callers need to branch on causes (unique violation, deadlock,
timeout) portably. Logs need the full chain, and code needs to downcast to
the library's error rather than parse a message. And a type mismatch never
copies the value into the error, because values can be secrets.

---

## Borrowing is a first-class concern

**Decision.** APIs accept borrowed forms wherever the data allows: `&str`
keys for `String` ids, `(i64, &str)` for composite keys, repository
arguments bound as borrowed `ValueRef`s into statements built once, borrowed
text and blob binding in drivers, `Arc<str>` SQL text shared with
prepared-statement caches. Allocation counts per call are **pinned in CI**, so an added
allocation fails the build.

**Why.** An ORM sits on the hot path of every request. Small per-call costs
multiply. Pinning counts makes performance a tested property, not an
aspiration. See [Performance](Performance).

---

## Dialect-only features live in extension traits

**Decision.** Portable types (`Statement`, `Plan`, `SchemaOp`) never gain a
variant that only one engine understands. PostgreSQL extensions, operator
classes and native steps come from `PgPlanExt` and friends, re-exported by
the PostgreSQL drivers. Other engines refuse such a step before running
anything.

**Why.** Portable code stays portable. A PostgreSQL-only feature is visible
as a PostgreSQL import.

---

## Migrations are explicit

**Decision.** Migrations are files you write: SQL, planned Rust or scripted
Rust. RUPA doesn't diff entities against a database to generate DDL. History
is append-only: reverts add `down` rows and edit nothing.

**Why.** Generated DDL guesses intent: was that a rename or a drop and add?
In production a wrong guess loses data. An explicit migration is reviewed,
checksummed and replayed identically everywhere.

What is checksummed is chosen deliberately:

- SQL migrations: the script body.
- Planned migrations: the plan they produce, not their source code.
- Scripted Rust: identity metadata only. Hashing code would suggest
  guarantees about runtime behaviour that a hash can't give. Build-time
  isolation rules stop scripted migrations from depending on application
  code that changes later.

---

## Exact decimals on `rust_decimal`, capped at 28 digits

**Decision.** `Decimal<P, S>` wraps `rust_decimal`, with precision and scale
in the type. SQLite stores it as a scaled `i64` and allows `P <= 18`. Wider
precision is planned as a separate `BigDecimal<P, S>` (#100).

**Why.** An established representation is better than a home-grown one. Type
-level precision lets DDL, Rust-side validation and checksums agree, so
`12.5` and `12.50` are the same value.

---

## A stable API by construction

**Decision.** New public structs are `#[non_exhaustive]` with builders.
There are no per-engine copies of an options type with fewer fields. All
crates are versioned in lockstep and pinned to each other exactly
(`=0.1.0-…`), because macros emit paths into `rupa-core`'s hidden API.

**Why.** After 0.1, options can gain fields without breaking anyone, and
mismatched crate versions can't resolve.

---

## Support follows upstream

**Decision.** The PostgreSQL minimum is the oldest major upstream still
supports (15 today). CI tests the oldest and newest supported servers.

**Why.** Supporting servers that upstream abandoned costs testing time and
holds features back.
