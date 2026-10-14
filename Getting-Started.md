This page walks through one small schema from an empty directory to the output of every target.
It assumes `schemata` is on your `PATH` ([Installation](Installation)).

## Write a schema

Save this as `contacts.schemata`:

```schemata
schema contacts

enum Kind { #1 personal #2 work }

model Contact {
  #1 id      int64  { id }
  #2 name    string { max 100 }
  #3 email   string { unique, max 254, match "^[^@]+@[^@]+$" }
  #4 kind    Kind   = personal
  #5 company Company?
}

model Company {
  #1 id   int64  { id }
  #2 name string { max 200 }
}
```

Every file begins with a `schema` line that names its schema. A field is `name Type`, then options
in braces for what the language itself knows (a key, a bound, a pattern, a unique constraint), then
any `@target(key: value)` attributes that tune one output. `Company?` is nullable: a contact may
have no company. `company` refers to a model with a key, so every target stores the company's key,
`company_id`, rather than a copy of the company. The `#1`, `#2` ordinals are optional; they pin
each field's identity, such as its Protobuf field number, so that reordering or renaming a field
later does not change it ([Ordinals](Declarations#ordinals)).

[Schemas and files](Schemas-and-Files), [Fields and types](Fields-and-Types), and
[Declarations](Declarations) describe everything a schema can say.

## Check it

```text
schemata check contacts.schemata
```

`check` reports everything `compile` would and writes nothing. Each diagnostic has a code, a
location, and help text; [Diagnostics](Diagnostics) lists them all. The exit code is 0 when
nothing is reported, 2 for warnings only, and 1 for any error.

## Compile it

```text
schemata compile --out out contacts.schemata
```

`compile` writes `out/<target>/<file>` for every target: `out/proto/contacts.proto`,
`out/sql/contacts.sql`, `out/xsd/contacts.xsd`, and `out/jsonschema/contacts.schema.json`. A
schema that declares a service also gets `out/openapi/contacts.openapi.json`. `--target` picks
some of them, for example `--target proto,sql`.

The compiler prints one warning per thing a target cannot carry. Here Protobuf has no place for
the email pattern or the `kind` default, so it reports both and exits 2; the other targets carry
them. `--strict` turns every warning into an error, which suits CI. [Targets](Targets) shows how
each construct lowers on each target.

## Add a service

A `service` describes the operations that use the models. A smaller schema with one, saved as
`api/contacts.schemata`:

```schemata
schema contacts

model Contact {
  #1 id   int64  { id }
  #2 name string { max 100 }
}

model ContactId { #1 id int64 { id } }

/// Read and create contacts.
service Contacts {
  /// Fetch one contact.
  #1 get(ContactId): Contact  get "/contacts/{id}"
  #2 create(Contact): Contact  post "/contacts" 201
}
```

The OpenAPI target writes the service as an OpenAPI 3.1 document with each operation under its
path and verb, and the Protobuf target writes it as a gRPC `service`. [Services](Services) covers
bindings, streams, error responses, headers, and security.

## Keep it tidy

```text
schemata fmt contacts.schemata
```

`fmt` rewrites files in the canonical layout; `fmt --check` writes nothing and fails while any
file would change. A `schemata.toml` at the project root holds defaults for every command's
options and the schema files to read when a command is given no paths
([Project configuration](Project-Configuration)).

## Change it safely

Keep the released version of a schema, edit a copy, and compare them:

```text
schemata diff old/ new/
```

`diff` judges every change against each target's compatibility rulebook, so a breaking change is
caught before it ships ([Evolving a schema](Evolving-a-Schema)). `migrate old/ new/` writes the
Postgres DDL that carries a database from one version to the next
([Migrating a database](Migrating-a-Database)).

## Start from an existing schema

```text
schemata import --from proto --out out protos/
```

`import --from xsd|proto|sql|openapi` reads existing XML Schema, Protobuf, Postgres DDL, or OpenAPI
files and writes one `.schemata` file per schema under `out/import/`, reporting everything it could
not carry over exactly ([Importing](Importing)).

## Next

- [Worked examples](Worked-Examples) walks through five complete example schemas and their output.
- [Editor support](Editor-Support) sets up highlighting, hover, go-to-definition, and rename.
