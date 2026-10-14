    schemata upgrade [--check] [--format human|json] [--color auto|always|never] [--config FILE|--no-config] [PATHS...]

2.0 changed the syntax, not the data model: a 1.x schema means in 2.0 what it meant in 1.x, with one
exception, below. `schemata upgrade` rewrites 1.x files in place, mechanically, and reports the few
it cannot convert (below) without touching them; [The CLI](Command-Line) describes the command. A
1.x file given to any other command, or opened in the editor, is reported as one error, SCH0008, so
nothing is compiled from it by mistake. To move a project:

1. Run `schemata upgrade` over every directory that holds `.schemata` files at once, so it sees
   every schema name, and commit the result on its own, so the review sees only the rewrite. Read
   its warnings: each names a name it renamed (SCH0009, below).
2. Run `schemata upgrade --check` in CI beside `fmt --check`, so no 1.x file comes back.
3. Compile, and read the outputs' diff for the change of meaning below: every Protobuf, XSD, JSON
   Schema, and OpenAPI output that held a keyed model inside another changes.
4. To compare the old version with the new one under `diff` or `migrate`, upgrade a copy of the
   old version first; both sides must be 2.0.

## What `upgrade` rewrites

| 1.x | 2.0 |
|---|---|
| `namespace x.y` with leading annotations | `schema x.y @…` on one line |
| `record X` | `model X` |
| `#n name: T` | `#n name T` |
| `list<T>`, `list<T>(min = a, max = b)` | `T[]`, `T[] { minItems a, maxItems b }` |
| `list<T?>`, `list<T>?` | `T?[]`, `T[]?` |
| `T(min = a, max = b, pattern = "p")` | `T { min a, max b, match "p" }` (`decimal(p, s)` unchanged) |
| `list<string(max = 16)>` | `string[] { max 16 }`: the element's options share the list's block, after its own |
| `list<list<T>>`, `list<map<K, V>(max = a)>(max = b)` | `list<T[]>`, `list<map<K, V> { maxItems a }> { maxItems b }`: the outer `list<…>` stays where `T[]` cannot say it |
| `@sql(key)`, `@sql(unique)`, `@sql(index)` on a field | `{ id }`, `{ unique }`, `{ index }` |
| `@sql(key = (a, b))` on a record | `@@id(a, b)` |
| `@sql(strategy = embed)` | `{ embed }` |
| `@t(k = v)` | `@t(k: v)` |
| annotations on a record | `@@` block attributes at the end of the body |
| `enum E { a, b }` | `enum E { a b }` |
| a union member's refinements, `string(max = 5)` | the member's option block, `string { max 5 }` |
| an identifier that is a 2.0 keyword (`schema`, `model`) | `<name>_value`, with the emitted SQL name kept by `@sql(schema: …)` on the schema or `@sql(column: …)` on a field; references follow; an enum value keeps its Protobuf, XSD, and JSON names through `@proto(name: …)`, `@xsd(name: …)`, and `@jsonschema(name: …)` written beside it; an operation is renamed without an override; every rename is reported as a warning (SCH0009) |
| everything else (enums, unions, aliases, services, reserved, docs, comments) | unchanged spelling |

Only a lower_snake name can be a keyword, so the rename touches a schema name segment, a field,
an enum value, an operation, or an import alias, never a type. A 1.x annotation that carried a
comment of its own stays on a line above its field, so the comment keeps its line. `upgrade` reads
its own output back and checks that it says what the 1.x file said; a difference is an error, and
nothing is written.

A renamed enum value changes what Postgres stores, since an enum is a text column with a CHECK of
its values: from the next migration on, the column takes `schema_value`, and rows that still hold
`schema` fail the new CHECK. `migrate` cannot plan this step, because both sides it compares are
2.0 and agree on the new name, so run it by hand before applying the migration:

    UPDATE shop.orders SET kind = 'schema_value' WHERE kind = 'schema';

## What `upgrade` cannot convert

Each of these is an error naming its place; fix the 1.x file and run `upgrade` again.

- A positional refinement on anything but `decimal(p, s)`, such as `string(3)`: name the bound,
  `string(max = 3)`.
- A refinement given as a bare name, or written on a service payload: write it as a literal, or
  move it to an alias.
- A keyword rename onto a name already declared in the same scope: a field `model` beside a field
  `model_value`, or an enum value `schema` beside `schema_value`.
- A schema renamed onto a schema another file of the run declares: `shop.schema` beside
  `shop.schema_value`, which would merge the two.

## The one change of meaning

In 1.x, a field typed as a keyed record was a foreign key in Postgres and a copy of the whole record
everywhere else. In 2.0 every target holds the key ([Models](Declarations#models)): a Protobuf
field, an XSD element, a JSON Schema property, and an OpenAPI property `<field>_<key>`, or one
`<Model>Key` object for a composite key, where 1.x wrote the referenced message, element, or object.
Lists, union members, and map values of a keyed model follow. Postgres output does not change, nor
does a service's request or response that names a model, which is the document itself.

Where a document should still carry the copy, add `{ embed }` to the field after upgrading;
Protobuf, XSD, JSON Schema, and OpenAPI then write what 1.x wrote. On Postgres, `{ embed }` copies
the model's columns, its key among them, with no foreign key, which is what 1.x's
`@sql(strategy = embed)` did and what `upgrade` turns it into, so a 1.x copy stays a copy on every
target. `upgrade` does not add `{ embed }` anywhere else: holding the key is the behaviour 2.0 is
for.

## What else looks different

- `schemata diff --format json` and `migrate --format json` name the kinds `schema.added`,
  `schema.removed`, `model.added`, `model.removed`, and `model.kindChanged` where 1.x wrote
  `namespace.*` and `declaration.*`; every other kind is unchanged.
- Messages and helps say `model`, `schema`, `T[]`, `{ id }`, and `key: value`, and spell types as
  2.0 does (`refinements on string { max 100 } are not enforced by Protobuf`). Codes keep their
  numbers and meanings.
- The `// schemata:` and `-- schemata:` notes in the Protobuf and Postgres outputs are written in
  2.0 spelling, and `import` reads that spelling only: re-import a 1.x compiler's output after
  compiling it again with 2.0.
- `import` writes 2.0, carries `ON DELETE` and composite unique constraints and indexes back from
  Postgres DDL ([Importing](Importing)), and writes a name that is a 2.0 keyword with `_value`.
- New codes: SCH0008 (a 1.x file), SCH0009 (a name `upgrade` renamed), SCH1049 (an option a
  type cannot carry), SCH1050 and SCH1051 (a back-reference that names no reference, or could
  follow several), SCH1052 (`set_null` on a reference that cannot be null), and SCH1053 (a hoisted
  name already taken).
- Keys are checked for every target, not only Postgres: a nullable key field is SCH1049 where 1.x
  reported SCH2107 under `--target sql`, and SCH2107 is retired. `@@id` naming a field that cannot
  be a key is SCH1018.
- `diff` judges a change to a model's key against the models that reference it ([Evolving a
  schema](Evolving-a-Schema)).

Every 1.x schema in the repository as it stood at 1.4.0 (each example, each corpus case, both
sides of each evolution case) has been compiled by the 1.4.0 compiler and, once upgraded, by 2.0,
and the outputs compared file by file: with the references' lines left out, they are identical, and
otherwise they differ only by the 2.0 spelling of notes and messages and by warnings about the key
fields a reference now writes. Each diagnostics fixture reports the same codes under both, apart
from the checks 2.0 moved into options and the refinements `upgrade` cannot convert.
