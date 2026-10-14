Schemata is a schema language and compiler. You describe a data model once in `.schemata` files
and compile it to Protobuf, Postgres DDL, XML Schema, and JSON Schema, and the services that use it
to OpenAPI 3.1 and to gRPC `service` blocks in the Protobuf output, with every lossy decision
reported as a warning. It also imports an existing XML Schema, Protobuf, Postgres DDL, or OpenAPI
schema into the language. A reference to a model with a key means that key on every target.

```schemata
schema contacts

model Contact {
  id    int64  { id }
  name  string { max 100 }
  email string { unique, max 254 }
}
```

This wiki describes Schemata 2.x. What a 2.x release promises about the language, its output, and
its diagnostics is on the [What is stable](What-Is-Stable) page. A file written for 1.x converts
with `schemata upgrade`; [Upgrading from 1.x](Upgrading-from-1x) lists what changed.

## Start here

- [Installation](Installation): Homebrew, the release binaries, the jar, and building from source
- [Getting started](Getting-Started): write a schema, compile it, and read what each target wrote
- [Worked examples](Worked-Examples): the schemas under `examples/` and their committed output

## The language

- [Schemas and files](Schemas-and-Files): the `schema` line, imports, comments, and naming
- [Fields and types](Fields-and-Types): builtin types, options, nullability, defaults, and aliases
- [Declarations](Declarations): models, keys and relations, enums, unions, collections, reserved
  names, and ordinals
- [Attributes](Attributes): the `@proto`, `@sql`, `@xsd`, `@jsonschema`, and `@openapi` keys that
  tune one target
- [Services](Services): operations, HTTP bindings, streams, success codes and errors, headers,
  security, and what the OpenAPI and gRPC output holds
- [Targets](Targets): how every construct lowers on each of the five targets

## Tools

- [Command line](Command-Line): `compile`, `check`, `fmt`, `targets`, `config`, `upgrade`, and
  `lsp`, their options and exit codes
- [Importing](Importing): `import` from [XSD](Importing-from-XSD),
  [Protobuf](Importing-from-Protobuf), [Postgres DDL](Importing-from-SQL), and
  [OpenAPI](Importing-from-OpenAPI)
- [Evolving a schema](Evolving-a-Schema): `diff` and each target's compatibility rulebook
- [Migrating a database](Migrating-a-Database): `migrate` and the DDL it writes between versions
- [Editor support](Editor-Support): the language server and the VS Code and Zed extensions
- [Project configuration](Project-Configuration): `schemata.toml`
- [Upgrading from 1.x](Upgrading-from-1x): what `upgrade` rewrites and the one change of meaning

## Reference

- [What is stable](What-Is-Stable): the 2.x compatibility promise
- [Annotations](Annotations): every attribute key, generated from the compiler
- [Diagnostics](Diagnostics): every code the compiler can report, generated from its fixtures

## Links

- [Releases](https://github.com/msbolton/Schemata/releases) and the
  [Homebrew tap](https://github.com/msbolton/homebrew-schemata)
- [Source and issues](https://github.com/msbolton/Schemata)
