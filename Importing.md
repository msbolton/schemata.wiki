    schemata import [--from xsd|proto|sql|openapi] [--out DIR] [--namespace NAME] [--include DIR]... [--strict] [--format human|json] [--color auto|always|never] [--config FILE|--no-config] [PATHS...]

`import` reads a schema that already exists, as XML Schema, Protobuf, Postgres DDL, or an OpenAPI
document, and writes the `.schemata` source, in the 2.0 syntax, that describes the same data,
reporting everything it could not carry over exactly. What the four formats share is on this page;
each has a page of its own: [From XSD](Importing-from-XSD),
[From Protobuf](Importing-from-Protobuf), [From SQL](Importing-from-SQL), and
[From OpenAPI](Importing-from-OpenAPI).

## The command

`--from` names the format: `xsd` reads `.xsd` files, `proto` reads `.proto` files, `sql` reads
`.sql` files of Postgres DDL, and `openapi` reads `.yaml`, `.yml`, and `.json` OpenAPI documents. A
path may be a file or a directory, walked recursively for files of that format, the same as
`compile`. The files found are imported together, so a reference from one
to a declaration in another resolves wherever that declaration is. The output is one file per
schema, written to `--out/import/<schema name as a path>.schemata`: schema `shop.orders` writes
`out/import/shop/orders.schemata`. Nothing is written when any error is reported. Exit codes match
`compile`: `0` when nothing is reported, `2` when every diagnostic is a warning, `1` when any is an
error, or the command line itself was wrong. `--strict` promotes every warning to an error, as it
does for `compile`, and so keeps the import from writing anything. `--format` and `--color` work
as they do for `compile`.

Each format names its schemas from what it has:

- An XML Schema's `targetNamespace` names it, as the XSD subsection describes.
- A `.proto` or `.sql` file found by walking a directory takes its path under that directory, the
  way `protoc` addresses a file and the way `compile` lays its output out:
  `protos/shop/orders.proto`, found by walking `protos`, is `schema shop.orders`. A segment that is
  not lower_snake is lower-snaked and the change reported (SCH2402), so
  `k8s.io/api/core/v1/generated.proto` becomes `k8s_io.api.core.v1.generated`. Importing a directory
  `compile` wrote, such as `out/proto` or `out/sql`, gets every schema back under its own name.
  Proto files that share a package, and a DDL file with tables in several schemas, are named as
  their subsections describe.
- A `.proto` or `.sql` file named on its own has no such path. It takes the name it declares, its
  `package` or the one Postgres schema it puts its tables in, when that is already a schema name,
  and otherwise its file stem, lower-snaked, reporting the name it derived (SCH2402).
- An OpenAPI document found by walking a directory takes its path under that directory the same
  way, with a trailing `.openapi` dropped from the file name, so the openapi target's
  `storefront/orders.openapi.json` is `schema storefront.orders`; one named on its own takes its
  file stem, lower-snaked, and reports it (SCH2402). A component with a dotted name can name
  another schema, as [From OpenAPI](Importing-from-OpenAPI) describes.
- A declared name the schema name does not already say is kept: `@proto(package: "…")` when the
  package differs from the schema name, `@sql(schema: "…")` when the Postgres schema is not the
  name's last segment, which is the one the sql target would otherwise use ([Files and
  schemas](Schemas-and-Files#files-and-schemas)).

`--namespace NAME` gives the schema name of a single input file and silences that note; the flag
keeps its 1.x name. It applies
only when exactly one input file is given; more than one is a usage error, as is a name that is not
dotted lower_snake segments.

`--include DIR` (`-I DIR`) is repeatable and applies only to `--from proto`; with another source it
is a usage error. A Protobuf `import` that is not found among the inputs, beside the importing file,
or under one of their roots is looked up under each include directory in command-line order. A file
found there is named by its path under the include, and it is lowered and written only when an input
refers to one of its types, directly or through another such file; the rest of the directory is
never written. For a corpus managed by `buf`, `buf export` writes the dependencies into a directory
that `--include` can take.

Every import reports in one family:

| Code | Meaning |
|---|---|
| SCH2401 | error: a file cannot be read, a reference or include cannot be resolved, or two constructs lower to one name |
| SCH2402 | warning: a name was derived from a file or directory name or changed on import; a schema name derived rather than taken as written |
| SCH2403 | warning: a construct was approximated; it is kept, but the regenerated schema will differ |
| SCH2404 | warning: a type or facet was widened or dropped |
| SCH2405 | warning: a construct was dropped, or an import that resolves nowhere |

[Diagnostics](Diagnostics) lists each message and its help. Each format's page ends with a table
of the constructs its format can hold, what each becomes, and the code it reports: none when it
lowers exactly, SCH2403 or SCH2404 when it is approximated, and SCH2405 when it is dropped.

An import from XSD, Protobuf, or OpenAPI never carries a key (`{ id }`), since none of the three
declares one, so compiling the result under the sql target reports SCH2106 for every model until
you add one by hand; the proto, xsd, jsonschema, and openapi targets compile it straight away.
Adding a key changes what those targets write for a field typed as that model: it becomes a
reference, and holds the key ([Models](Declarations#models)). A `customer_id` field imported from
any of them stays a scalar. An import from SQL carries the keys its tables declare.

## Round trips

Compiling a schema under one target, importing that output, and compiling the import again under
the same target gives back that target's output byte for byte, for each of the four formats; the
corpus and the examples are tested that way. What the `.schemata` source keeps along the way
depends on the format. A reference to a keyed model reaches the Protobuf, XSD, JSON Schema, and
OpenAPI outputs as its key, so importing one of those gives back a scalar field such as
`customer_id`, which compiles to the same output again but is no longer a reference; only SQL
brings references back as references.

A Protobuf file that merges a reference cycle imports back as one schema named for its package, and
compiling that gives the same file byte for byte. Under the type layout the files of one package
import back as one schema, as above, so a file that types of several schemas share imports as part
of its host's schema ([Attributes](Attributes)): a moved type comes back as a declaration of that
schema and its original schema is lost, and a schema whose declarations all moved and that declares
no service wrote no file of its own and does not come back. Compiling the import under the type
layout gives the same tree byte for byte.

XSD: names, docs, nullability, defaults, refinements, and the `@xsd` keys come back, and importing
the xsd target's own output reports nothing. Ordinals, `reserved`, `@deprecated`, and the other
targets' attributes do not, since an XML Schema holds none of them.

Protobuf: names, ordinals, docs, `@deprecated`, `reserved`, and the language file options come back
from the proto itself, and every refinement, default, and type Protobuf cannot say rides on the
`// schemata:` note the target writes, in 2.0 spelling (`string { max 5 }`,
`Line[] { minItems 1 }`), so importing the proto target's own output reports nothing.
Nullability of a message-typed field rides on the note too: a field of a nullable model, union,
`instant`, or `duration` is written with `// schemata: T?`. A `.proto` written by a compiler
before 1.1, which did not write that note, imports such a field as required.

A service comes back with its operations, their payloads and streams, docs, and `@deprecated` from
the proto, and their bindings, ordinals, and `reserved` from the notes. Names come back as the
proto spells them, so an operation the target named by `@proto(name)` imports under its rpc's
name, lower-snaked; an override such as `@proto(name: "GetURL")`, which no lower_snake name gives
in UpperCamel, comes back as `@proto(name)`, silently, since the override writes the name back
exactly. `@openapi` keys do not come back, since a `.proto` holds none.

SQL: tables, keys, unique constraints and indexes (composite ones as `@@unique` and `@@index`),
references and their `ON DELETE` actions, child tables, unions, embedded models, enums, refinements,
and docs come back from the DDL, but ordinals do not, since a column has none; fields keep column
order, with child tables last. A model stored as json comes back empty, `model Address {}`, reported
(SCH2403), since the DDL holds a `jsonb` column and not the model's fields; that note is the only
one importing the sql target's own output reports. Restore the fields by hand, or import the same
schema from another format.

OpenAPI: importing the openapi target's own output and compiling the import gives back every
document byte for byte, and the import reports nothing. The storefront example's eight documents
are tested imported together, so the `storefront.common` components that each of them copies come
back once, in `storefront/common.schemata`. Names, docs, `@deprecated`, nullability, defaults,
refinements, the `@jsonschema` and `@openapi` keys, bindings, success codes, `errors`, header
fields, and security come back. Ordinals of fields, enum values, and union members, `reserved`,
keys, and the other targets' attributes do not, and neither does a declaration no operation
reaches, since a document holds only what its operations use. A request the target split into
parameters and a body imports as one model, `<OpId>Request`, its parameter fields first; a response
with header fields as `<OpId>Response`, its header fields last; and whether an error code or a
requirement was written on the service or the operation is decided again from the document, a code
every operation of a service of two or more answering alike going on the service. A hand-written
document reaches a fixpoint: importing it, compiling the import, and importing that again gives
the same schema line, services, and declarations, the declarations perhaps in another order, since
a document lists its components in the order its operations first use them. Two limits hold: a
hand-written `format: float` comes back as `float64` on the second import, and a service whose
operations on one path are not adjacent can come back in another order
([From OpenAPI](Importing-from-OpenAPI)).
