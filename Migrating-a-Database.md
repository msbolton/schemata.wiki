    schemata migrate [--out DIR] [--allow-destructive] [--strict] [--format human|json] [--color auto|always|never] [--config FILE|--no-config] OLD NEW
    schemata migrate [--dir DIR] [--name SLUG] [--baseline] [--check] [--allow-destructive] [--strict] [--format human|json] [--color auto|always|never] [--config FILE|--no-config] [PATHS...]

`migrate OLD NEW` writes the Postgres DDL that carries a database created from OLD's `compile`
output to one identical to NEW's. Both sides load as `diff` loads them, and the same `SCH2503`
applies when a side does not analyse. The SQL target then lowers both sides; an SQL error on
either side is reported and nothing is written, exactly as `compile` behaves. One file is written
per schema with a relational change, `--out/migrate/<schema name as a path>.sql`, each wrapped in
`BEGIN;` … `COMMIT;` so a failing statement rolls that schema back; a run with no change prints
`no changes`. Apply the files in path order: a foreign key between two schemas is added by the
file that sorts later, the same rule `compile` follows, and dropped by the earlier one. The tool
never connects to a database; run the files with `psql`, or hand them to the migration tool you
already use. The exit code is 0 when every step is clean, 2 when any step is a warning, and 1 on any
error, including a destructive step without `--allow-destructive`, in which case nothing is
written. `migrate` reports only its own codes; the SQL lowering's warnings belong to `compile`.

## Identity

Tables and columns are matched by what produced them (the model, and the chain of fields and union
members from that model), never by name. So a field renamed under its ordinal is a `RENAME COLUMN`,
a model renamed with `@@sql(table)` is a `RENAME TABLE` whose primary key and child table follow,
and a rename pinned by `@sql(column)` is no step at all. A model renamed by its declaration is a new
table and a dropped one, as evolution's identity rule says. Identity also follows what a field
refers to: when a field's model or union is swapped for another, or a union member's type changes,
the columns and child tables under it are new and the old ones are dropped. A column that copies a
key (a reference, or a child table's parent column) is identified by the key field it copies, so
moving `{ id }` to another field drops the old copies and adds new ones. A back-reference has no
column, so adding or removing one plans no step. Number a schema before relying on `migrate`, for
the same reason as `diff`. A column added later sits at the end of its table, so a migrated database
can differ from a freshly created one only in column order, which no migration changes.

## Steps and their risk

Every step is `clean`, `may fail`, or `destructive`:

- **clean** — applying it keeps every row and every value.
- **may fail** (`SCH2702`, a warning) — the statement is right but Postgres can reject it on the
  rows the database holds: `SET NOT NULL` where a row is NULL, a tightened check, a new unique or
  primary key, a required column added without a default. The help names the backfill to run
  first. `--strict` makes these errors, for a CI that wants only unconditionally safe migrations.
- **destructive** (`SCH2701`) — the statement loses data: a dropped column or table, a narrowing
  or recasting type change (values that do not fit the new type: the cast fails or truncates), a
  union member removed, a strategy change, a moved key. It is an error and nothing is written until
  you rerun with `--allow-destructive`, which writes the step under a one-line comment naming the
  code and reports it as a warning instead.

Within a schema the steps run in a fixed order: the schema created; table renames; primary-key,
unique, and index renames (these share the schema's relation names with tables, so they move
before any new table could take a vacated name); new tables; column renames; added columns;
constraint and index drops; type changes; defaults; enum value renames (one
`UPDATE … SET col = CASE col WHEN 'old' THEN 'new' … END` per column, so a swap or a chain of
renames never merges two values); backfills and nullability; constraints added, foreign keys last;
indexes added; column drops; table drops; comments; the schema dropped. Constraint and index drops
precede type changes because Postgres re-checks checks and foreign keys on a column whose type
changes. Three cases move a drop earlier still: a dropped column or table whose name an added or
renamed one takes, a constraint or index naming a column whose type changes, and a rename cycle,
which routes through a temporary name `<name>__schemata_tmp`. A required column that replaces a
dropped shape (a strategy change) or copies a moved key is made `NOT NULL` only after the drops and
the keys, so its data can be moved or filled first. Primary-key and unique drops are
`DROP CONSTRAINT … CASCADE`, so a foreign key in another schema's file never blocks them; a
foreign key between two schemas is dropped `IF EXISTS` in the earlier of their two files and
re-added in the later.

| Change | Steps | Risk |
|---|---|---|
| Field added, nullable or defaulted | `ADD COLUMN` (with `DEFAULT` when the field has one; `NOT NULL` when defaulted and non-null) | clean |
| Field added, required, no default | `ADD COLUMN` nullable, then `SET NOT NULL` | may fail (SCH2702, help names the backfill) |
| Field removed | `DROP COLUMN` (and the constraints that named it) | destructive |
| Field renamed (emitted name changes) | `RENAME COLUMN`; constraints and indexes whose definition is unchanged are renamed in place | clean |
| Scalar widened (`int32`→`int64`, `float32`→`float64`, longer `varchar`, wider `numeric` at the same scale, `uuid`→`text`) | `DROP DEFAULT` when the column had one, `ALTER COLUMN … TYPE … USING "col"::<type>`, `SET DEFAULT` when NEW has one (Postgres cannot recast a stored default) | clean |
| Scalar narrowed or recast otherwise | `ALTER COLUMN … TYPE … USING` | destructive |
| Nullable → non-null, with default | `Backfill` (`UPDATE … SET col = default WHERE col IS NULL`), `SET NOT NULL` | clean |
| Nullable → non-null, no default | `SET NOT NULL` | may fail |
| Non-null → nullable | `DROP NOT NULL` | clean |
| Refinement tightened | drop and re-add the check | may fail |
| Refinement loosened | drop and re-add the check | clean |
| Default added, changed, or removed | `SET DEFAULT` / `DROP DEFAULT` | clean (a removal on a non-null column stays clean here; inserts are the application's concern) |
| Enum value added | drop and re-add the enum check | clean |
| Enum value removed | drop and re-add the enum check | may fail |
| Enum value renamed (emitted name changes) | `UPDATE … SET col = CASE col WHEN 'old' THEN 'new' … END WHERE col IN (…)`, one statement per column covering every renamed value, then drop and re-add the enum check | clean |
| Union member added | `ADD COLUMN` per variant column, re-add the kind and variant checks | clean |
| Union member removed | `DROP COLUMN` per variant column, re-add the checks | destructive |
| Union member type changed, or a field's referenced model or union changed | the columns and child tables under that field or member are a new identity: drop the old (destructive), add the new | destructive |
| `{ id }` or `@@id` added or removed | drop the primary key (and the foreign keys that referenced it), add the new | may fail (duplicates or nulls in the new key) |
| `{ id }` moved to other fields | drop the primary key; the reference and parent columns that copied the old key are dropped and new ones added for the new key (they are identified by the key field they copy, so a moved key is a new column), then the keys are re-added | destructive (the links must be populated from the parent before the keys are re-added; the help says so) |
| `{ unique }` or `@@unique` added | `ADD CONSTRAINT … UNIQUE` | may fail |
| `{ unique }` or `@@unique` removed, `{ index }` or `@@index` added or removed | `DROP CONSTRAINT` / `DROP INDEX`, `CREATE INDEX` | clean |
| `@relation(onDelete)` changed | drop the foreign key and add it again with the new `ON DELETE` | clean |
| Back-reference added or removed | nothing | clean |
| `@sql(type)` changed | `ALTER COLUMN … TYPE … USING` | clean when the spelled types are a known lossless widening, else destructive |
| `@sql(strategy)` changed | drop the old shape (columns or child table), create the new | destructive, help says to move the data between the two statements |
| `{ embed }` added or removed | no step on a model without a key or a union, where it is the default; on a keyed model the SQL target refuses it (SCH2110), the error is reported, and no file is written | clean, or an error |
| `@sql(table|column|schema)` changed | `RENAME TABLE` / `RENAME COLUMN` / `ALTER TABLE … SET SCHEMA` after `CREATE SCHEMA` | clean |
| Declaration added | `CREATE TABLE` when it has a table | clean |
| Declaration removed | `DROP TABLE` when it had one, child tables first | destructive |
| Schema added or removed | as its declarations; a removed schema ends with `DROP SCHEMA` when empty | as its declarations |
| Doc changed | `COMMENT ON` | clean |

A backward migration is the forward migration with the sides swapped: `schemata migrate NEW OLD`.
The same gate applies, so undoing an added column is destructive and says so.

## Migration directories

Without `OLD NEW` (or whenever `--dir`, `--name`, `--baseline`, or `--check` is passed), `migrate`
maintains a numbered migration directory (`--dir`, `[migrate] dir`, or `migrations` by default) over
`PATHS...` or `[sources]` from `schemata.toml`.

Each run with relational changes writes one transactional SQL file, `<dir>/NNNN_<slug>.sql`,
combining every changed schema's steps in path order inside a single `BEGIN;` … `COMMIT;` block, and
updates `<dir>/schemata.snapshot` to the new SQL-projected head schema (with explicit ordinals and
materialized `[sql]` defaults, omitting services and non-SQL attributes so non-SQL edits leave the
directory untouched). `--name` chooses a `lower_snake` slug; omitted, the first greenfield revision
is `0001_initial.sql` and later revisions derive a slug from their leading step.

To adopt a migration directory on an existing database, run `schemata migrate --baseline`: it writes
`schemata.snapshot` without emitting a `.sql` file, recording revision `0000` in an empty directory
or adopting an existing contiguous `0001..NNNN` sequence so the next change continues at `NNNN + 1`.

Previously written `.sql` files are append-only history that you may hand-edit to add data backfills
between statements. `schemata migrate --check` writes nothing and exits 1 if `schemata.snapshot` is
corrupt (`SCH2703`), the `.sql` numbering has duplicates, gaps, bad filenames, or disagrees with the
snapshot's revision (`SCH2704`), or the schema has unmigrated relational changes (`SCH2705`). Under
`--strict`, stateful `migrate` also requires explicit ordinals on current sources (`SCH1014`).

## Reporting

The human report lists each file and its steps (`add column "customer"."tier"    clean`), then a
trailer with the step and file counts and how many are destructive or may fail; each risky step
also renders as its own diagnostic with the changed side's excerpt. The JSON document is `diff`'s
for the sql rulebook plus `steps` (`file`, `kind`, `sql`, `risk`, `path`, `line`, and `code`,
`message`, `help` for a step that is not clean, null otherwise) and `files` (`path`, `content`).
`errors` holds only errors: `SCH2503` when the sides cannot be compared, or a side's SQL errors.

## Worked example

From `schemata-cli/src/test/resources/evolution/may-fail/old/s.schemata`:
```
schema s

model Customer {
  #1 id    uuid    { id }
  #2 email string? { max 254 }
  #3 age   int32   { min 0 }
  #4 code  string  { max 8 }
}
```

From `schemata-cli/src/test/resources/evolution/may-fail/new/s.schemata`:
```
schema s

model Customer {
  #1 id    uuid   { id }
  #2 email string { max 254 }
  #3 age   int32  { min 18 }
  #4 code  string { unique, max 8 }
}
```

`schemata migrate old new` writes `migrate/s.sql`:

```
BEGIN;

ALTER TABLE "s"."customer" DROP CONSTRAINT "ck_customer_age_min";
ALTER TABLE "s"."customer" ALTER COLUMN "email" SET NOT NULL;
ALTER TABLE "s"."customer" ADD CONSTRAINT "uq_customer_code" UNIQUE ("code");
ALTER TABLE "s"."customer" ADD CONSTRAINT "ck_customer_age_min" CHECK ("age" >= 18);

COMMIT;
```

and reports:

```
s.sql
  drop constraint "customer"."ck_customer_age_min"    clean
  set not null "customer"."email"    may fail
  add constraint "customer"."uq_customer_code"    may fail
  add constraint "customer"."ck_customer_age_min"    may fail

4 steps in 1 file
0 destructive, 3 may fail

warning[SCH2702] (lossy): s.Customer.email: SET NOT NULL on "email" fails when a row holds NULL
 --> new/s.schemata:5:6
  |
5 |   #2 email string { max 254 }
  |      ^^^^^
  = help: run UPDATE "s"."customer" SET "email" = … WHERE "email" IS NULL before applying

warning[SCH2702] (lossy): s.Customer.age: CONSTRAINT "ck_customer_age_min" fails when a row violates it
 --> new/s.schemata:6:6
  |
6 |   #3 age   int32  { min 18 }
  |      ^^^
  = help: fix or delete the rows the new constraint rejects before applying

warning[SCH2702] (lossy): s.Customer.code: UNIQUE "uq_customer_code" fails when rows duplicate the key
 --> new/s.schemata:7:6
  |
7 |   #4 code  string { unique, max 8 }
  |      ^^^^
  = help: remove duplicate rows before applying

0 errors, 3 warnings
```
