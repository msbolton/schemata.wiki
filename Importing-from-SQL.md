`import --from sql` reads Postgres DDL, hand-written or as `pg_dump` writes it. Every input is read
into one catalog, so a constraint, index, or comment may name a table another file creates, as the
sql target itself writes a foreign key between two files into the later one. A statement the reader
cannot parse is an error (SCH2401), and reading resumes after the next `;`.

The statements read are `CREATE SCHEMA`, `CREATE TABLE`, `CREATE [UNIQUE] INDEX`,
`ALTER TABLE … ADD` of a constraint, and `COMMENT ON TABLE` and `COMMENT ON COLUMN`. Statements with
no bearing on the shape of the data are ignored silently: `SET`, `SELECT`, `GRANT`, `REVOKE`,
transactions, `DROP`, every other `ALTER`, `CREATE SEQUENCE`, `EXTENSION`, `ROLE`, and the like,
and a comment on anything but a table or a column. Statements that define something Schemata has
no place for, or carry data, are dropped (SCH2405): views, types, domains, functions, procedures,
triggers, rules, policies, and the rest of `CREATE`'s forms, `CREATE TEMP TABLE`,
`CREATE TABLE … AS`, `OF`, and `PARTITION OF`, `ALTER TABLE … ADD COLUMN`, `DO`, `INSERT`, `UPDATE`,
`DELETE`, `COPY`, and an index on an expression. On a table, `INHERITS`, `PARTITION BY`, `WITH`,
`TABLESPACE`, `USING`, `ON COMMIT`, `UNLOGGED`, `LIKE`, and an `EXCLUDE` constraint are dropped
(SCH2405), and a `GENERATED … STORED` column imports as a plain column (SCH2405).

Each Postgres schema becomes one Schemata schema, named as the command section describes; one
sharing its file with others takes its own name, or the stem when its name is not a schema name.
Tables created without a schema are in `public`, which is never a schema's name. Every table becomes
a model named after it in UpperCamel, with `@sql(table: "…")` when the name will not regenerate, and
each column becomes a field, lower-snaked with `@sql(column: "…")` when need be, `?` when the column
allows `NULL` and is not in the primary key. A table created twice is an error, the second ignored
(SCH2401).

| Postgres type | Schemata type | Notes |
|---|---|---|
| `boolean` | `bool` | |
| `integer`, `bigint` | `int32`, `int64` | |
| `real`, `double precision` | `float32`, `float64` | |
| `numeric(p, s)`, `numeric(p)` | `decimal(p, s)`, `decimal(p, 0)` | |
| `numeric` | `decimal(38, 9)` | SCH2403 |
| `text` | `string` | |
| `varchar(n)` | `string { max n }` | |
| `bytea`, `uuid`, `date`, `time` | `bytes`, `uuid`, `date`, `time` | |
| `timestamptz`, `interval` | `instant`, `duration` | |
| `smallint`, `serial`, `smallserial` | `int32` with `@sql(type)` | SCH2404; a serial's generation SCH2403 |
| `bigserial` | `int64` with `@sql(type)` | SCH2404; its generation SCH2403 |
| `char(n)` | `string { min n, max n }` with `@sql(type)` | SCH2404 |
| `timestamp`, `timetz`, `interval` with fields | `instant`, `time`, `duration` with `@sql(type)` | SCH2404 |
| `money` | `decimal(19, 4)` with `@sql(type)` | SCH2404 |
| any other type, such as `citext`, `inet`, or `jsonb` with no note | `string` with `@sql(type)` | SCH2404 |
| `T[]` | `T[]` | SCH2404 when `T` is not a type the sql target writes |
| `json` with a note | as `jsonb` | SCH2404 |

Spellings are read as Postgres reads them: `character varying(n)` is `varchar(n)`, `int4` is
`integer`, `timestamp with time zone` is `timestamptz`, and so on. A type the sql target would not
write for the field keeps its spelling in `@sql(type: "…")`, so the regenerated column is the same.
An identity column keeps its type, its generation dropped (SCH2403). A `DEFAULT` carries over when
it is a literal of the field's type, and is dropped otherwise, `now()` among them (SCH2403).

A `jsonb` column whose note names a model, a list, or a map holds that type, stored as json:
`@sql(strategy: json)`, which a map goes without since json is a map's default. A model the
note names that no table defines, which is every model the sql target stores as json, becomes an
empty model nested beside the field, reported (SCH2403), since the DDL never held its fields. A
note naming a type in another schema (`other.ns.Address`) imports that schema instead.

```sql
CREATE TABLE shop.customer (
  id uuid PRIMARY KEY,
  address jsonb NOT NULL,  -- schemata: Address
  prefs jsonb,  -- schemata: map<string, string>
  extra jsonb
);
```

```schemata
schema shop

model Customer {
  id      uuid                 { id }
  address Address              @sql(strategy: json)
  prefs   map<string, string>?
  extra   string?              @sql(type: "jsonb")

  model Address {}
}
```

### Checks

A `CHECK` on one column becomes refinements on its field when every part of it says one: `c >= n`,
`c <= n`, `c BETWEEN a AND b`, `c > n` and `c < n` on an integer (shifted by one), the same on
`char_length(c)`, `length(c)`, or `octet_length(c)` for a string's or bytes' length, and `c ~ '…'`
for a pattern. `c ~* '…'` becomes a pattern too, its case-insensitivity dropped (SCH2404). A `c IN
('a', 'b')` check on a `text` column makes the column an enum. The all-or-none and presence checks
the structures below use are read by those structures. Any other check is dropped (SCH2405), quoted
in the message.

```sql
CREATE TABLE shop."order" (
  id uuid PRIMARY KEY,
  status text NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'paid')),
  qty integer NOT NULL CHECK (qty BETWEEN 1 AND 99),
  code text CHECK (code ~ '^[A-Z]{3}$')
);
```

```schemata
schema shop

model Order {
  id     uuid    { id }
  status Status  = pending
  qty    int32   { min 1, max 99 }
  code   string? { match "^[A-Z]{3}$" }

  enum Status { pending paid }
}
```

An enum is nested in its model and named after its column, with a value that is not lower_snake
lower-snaked and reported (SCH2403), since the regenerated check will list it that way. A note
naming a type on an `IN`-checked column names the enum. The sql target writes a list of an enum as
a `text[]` column with no check on its elements, so it imports as `string[]`; a note on that
column, `-- schemata: Status[]`, gives the field `Status[]` when `Status` is an enum this import
nests in the same model or one around it, as another column's `IN` check makes one. A note on an
array column that names any other type is ignored (SCH2403).

### Structures

The sql target spreads one model over columns, constraints, and other tables. The importer reads
each structure back by its shape, never by a constraint's name, so a hand-written file reads the
same as the target's own output, and a table with none of these shapes is a plain model.

Keys. A primary key gives its fields `{ id }` when they are in key order among the fields, and
is written on the model otherwise, `@@id(code, tenant_id)`. A table with no primary key imports
without one (SCH2403); add `{ id }` by hand before compiling to SQL. A key field cannot be a
reference, so a key column a foreign key also covers, as in a join table, stays a plain key field
typed and named as its column, and the foreign key is dropped (SCH2405). A `UNIQUE` constraint or a
plain index over exactly one field's columns becomes `{ unique }` or `{ index }`, and one over the
columns of several of the model's own fields becomes `@@unique(a, b)` or `@@index(a, b)`, naming
the fields in the order their first columns appear; a unique index is a `@@unique` too. One over
the primary key adds nothing. One whose columns no set of fields holds exactly (part of a composite
reference, or part of an embedded model's columns), one naming a list or a map, a partial index,
and an index using another method than `btree` are dropped (SCH2405).

```sql
CREATE TABLE shop.plan (
  tenant_id uuid NOT NULL,
  code varchar(8) NOT NULL,
  name text NOT NULL,
  PRIMARY KEY (code, tenant_id)
);
```

```schemata
schema shop

model Plan {
  tenant_id uuid
  code      string { max 8 }
  name      string

  @@id(code, tenant_id)
}
```

References. A foreign key to the whole primary key of another table's model is a field of that
model's type, `?` when its columns allow `NULL`, named `f` when its columns are `<f>_<key column>`,
and otherwise after its first column, kept with `@sql(column)` (SCH2403). `ON DELETE CASCADE`
becomes `@relation(onDelete: cascade)` and `ON DELETE SET NULL` `@relation(onDelete: set_null)` on a
nullable reference; on a child table's element reference the action goes to the list field. `ON
DELETE RESTRICT` and `NO ACTION` are the default and add nothing. `ON DELETE SET DEFAULT`, `SET
NULL` on a reference that cannot be null, an action on a union member's or a map value's reference,
`ON UPDATE`, `DEFERRABLE`, `INITIALLY DEFERRED`, and `MATCH FULL` have no Schemata equivalent and
are dropped (SCH2403). A foreign key to anything but a primary key is dropped (SCH2405), and one to
a table not among the inputs is an error (SCH2401), its column kept as a plain field. An imported
reference holds the key on every target, as [Models](Declarations#models) describes.

```sql
CREATE TABLE shop.customer (id uuid PRIMARY KEY);
CREATE TABLE shop."order" (
  id uuid PRIMARY KEY,
  customer_id uuid NOT NULL REFERENCES shop.customer (id) ON DELETE CASCADE,
  referrer_id uuid REFERENCES shop.customer (id) ON DELETE SET NULL
);
```

```schemata
schema shop

model Customer { id uuid { id } }

model Order {
  id       uuid      { id }
  customer Customer  @relation(onDelete: cascade)
  referrer Customer? @relation(onDelete: set_null)
}
```

Child tables. A table named `<parent>_<field>`, keyed by the parent's key columns, each prefixed
`<parent>_`, plus `position integer` or `key`, with a cascading foreign key to the parent, is a list
(`position`) or map (`key`) field of the parent, not a model of its own. Its other columns are the
element: one `value` column a scalar or an enum, `value_…` columns under a foreign key a reference,
and any other columns a model nested in the parent and named after the field in the singular
(`lines` gives `Line`), with the child's own child tables as its fields.

```sql
CREATE TABLE shop."order" (id uuid PRIMARY KEY);
CREATE TABLE shop.order_lines (
  order_id uuid NOT NULL REFERENCES shop."order" (id) ON DELETE CASCADE,
  position integer NOT NULL,
  sku text NOT NULL,
  quantity integer NOT NULL,
  PRIMARY KEY (order_id, position)
);
CREATE TABLE shop.order_tags (
  order_id uuid NOT NULL REFERENCES shop."order" (id) ON DELETE CASCADE,
  position integer NOT NULL,
  value text NOT NULL,
  PRIMARY KEY (order_id, position)
);
CREATE TABLE shop.order_prices (
  order_id uuid NOT NULL REFERENCES shop."order" (id) ON DELETE CASCADE,
  key text NOT NULL,
  value numeric(10, 2) NOT NULL,
  PRIMARY KEY (order_id, key)
);
```

```schemata
schema shop

model Order {
  id     uuid                        { id }
  lines  Line[]
  tags   string[]                    @sql(strategy: table)
  prices map<string, decimal(10, 2)> @sql(strategy: table)

  model Line { sku string  quantity int32 }
}
```

Unions. A `<f>_kind` text column whose `IN` check lists member names, beside columns named
`<f>_<member>` or `<f>_<member>_…`, is a union field `f`, its union nested in the model. A member
named after a builtin with no columns of its own is that builtin; a member with one `<f>_<member>`
column is that column's type; one whose columns a foreign key covers is a reference; any other is a
model of its columns, nested beside the union, each field required when the member's presence
check, `(<f>_kind <> 'm') OR (… IS NOT NULL …)`, names it. A member model that would take a name
another declaration in the model already has is numbered, reported because the regenerated kind
literal follows the new name (SCH2403).

```sql
CREATE TABLE shop."order" (
  id uuid PRIMARY KEY,
  payment_kind text NOT NULL CHECK (payment_kind IN ('card', 'cash', 'uuid')),
  payment_card_last4 varchar(4),
  payment_card_brand text,
  payment_uuid uuid,
  CHECK ((payment_kind <> 'card') OR (payment_card_last4 IS NOT NULL)),
  CHECK ((payment_kind <> 'uuid') OR (payment_uuid IS NOT NULL))
);
```

```schemata
schema shop

model Order {
  id      uuid    { id }
  payment Payment

  union Payment = Card | Cash | uuid

  model Card { last4 string { max 4 }  brand string? }

  model Cash {}
}
```

Embedded models. Two or more columns under one prefix `<f>_` with an all-or-none check,
`(a IS NULL AND b IS NULL) OR (a IS NOT NULL AND b IS NOT NULL)`, are a nullable field `f` of a
model nested in the table's, its fields the columns without the prefix, required when the check
names them. The sql target writes that check, `ck_<table>_<field>_present`, only for a nullable
embedded model with two or more required fields, so any other embedded model leaves nothing to
group its columns by, and they import as plain fields of the table's model.

```sql
CREATE TABLE shop.site (
  id uuid PRIMARY KEY,
  home_street text,
  home_zip varchar(10),
  CHECK ((home_street IS NULL AND home_zip IS NULL)
      OR (home_street IS NOT NULL AND home_zip IS NOT NULL))
);
```

```schemata
schema shop

model Site {
  id   uuid  { id }
  home Home?

  model Home { street string  zip string { max 10 } }
}
```

### Comments and dumps

`COMMENT ON TABLE` becomes the model's doc comment and `COMMENT ON COLUMN` the field's. A
`-- schemata:` comment on a column's line, or alone on the next line when the column's line has
none, is the column's note, read as the Protobuf section describes and applied when it fits the
column; one that does not fit or does not read is ignored (SCH2403). Every other SQL comment is
ignored.

`pg_dump` splits a table across statements, and the reader puts it back together: constraints
added by `ALTER TABLE ONLY … ADD CONSTRAINT` attach to their table, an
`ALTER COLUMN … ADD GENERATED … AS IDENTITY` marks the column an identity, a
`SET DEFAULT nextval(…)` on an `integer`, `bigint`, or `smallint` column reads as the `serial` it
expanded from, casts such as `'pending'::text` are read through, and `= ANY (ARRAY[…])` reads as
`IN (…)`. The settings, ownership, and sequence statements around them are ignored, so a dump
imports as the DDL it was made from does.

### What each construct becomes

| Postgres construct | Imported as | Code |
|---|---|---|
| `CREATE SCHEMA` | a schema, or `@sql(schema)` beside a path's | SCH2402 when derived |
| `CREATE TABLE` | a model | |
| a table created twice | the first | SCH2401 |
| a column | a field of the type in the type table | SCH2404 when widened |
| `NOT NULL` | a required field | |
| `DEFAULT` with a literal of the field's type | a default | |
| any other `DEFAULT` | nothing | SCH2403 |
| an identity or serial column | its integer type | SCH2403 |
| `GENERATED … STORED` | a plain column | SCH2405 |
| a single-column check of a refinement's shape | refinements | SCH2404 for `~*` |
| `IN` check on a `text` column | a nested enum | SCH2403 when a value is renamed |
| any other check | nothing | SCH2405 |
| `PRIMARY KEY` | `{ id }`, or `@@id(a, b)` out of field order | |
| no primary key | no key | SCH2403 |
| a foreign key over a primary key column | nothing; the column is a plain key field | SCH2405 |
| `UNIQUE` or an index over one field | `{ unique }` or `{ index }` | |
| `UNIQUE` or an index over several fields | `@@unique(a, b)` or `@@index(a, b)` | SCH2405 when no fields hold exactly its columns |
| `UNIQUE` or an index that is partial or not `btree` | nothing | SCH2405 |
| a foreign key to a primary key | a reference field | |
| `ON DELETE CASCADE`, `ON DELETE SET NULL` | `@relation(onDelete: cascade)`, `@relation(onDelete: set_null)` | SCH2403 for `SET NULL` on a reference that cannot be null |
| `ON DELETE RESTRICT`, `NO ACTION` | nothing, the default | |
| `ON DELETE SET DEFAULT`, `ON UPDATE`, deferral, `MATCH FULL` | nothing | SCH2403 |
| a foreign key column not named `<field>_<key>` | a field named after the column | SCH2403 |
| a foreign key to anything else | nothing | SCH2405 |
| a foreign key to a table not in the inputs | a plain field | SCH2401 |
| a child table | a list or map field | |
| `<f>_kind` with member columns | a union field | SCH2403 when a member model is numbered |
| a column group with an all-or-none check | a nullable embedded model | |
| `jsonb` with a note | the noted type, stored as json | SCH2403 for a model the DDL does not define |
| `COMMENT ON TABLE`, `COMMENT ON COLUMN` | doc comments | |
| `-- schemata:` note | the type and default it gives | SCH2403 when ignored |
| a view, type, function, or other `CREATE` form | nothing | SCH2405 |
| a data statement (`INSERT`, `UPDATE`, `DELETE`, `COPY`) | nothing | SCH2405 |
| a table option or `LIKE`, `EXCLUDE` | nothing | SCH2405 |
| a setting, grant, ownership, or sequence statement | nothing, silently | |
