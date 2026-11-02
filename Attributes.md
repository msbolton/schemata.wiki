Attributes tune what a target writes; the language's own facts are options ([Fields, builtin types,
and options](Fields-and-Types#fields-builtin-types-and-options)). An attribute is written
`@target(key)` for a flag, `@target(key: value)` for a value, or `@target(k1, k2: v)` for several
keys at once. A schema's attributes follow its name on the `schema` line; a field's follow its type
and options on the field's line, or lead the field on lines of their own above it, where `fmt` keeps
them; an enum's, a union's, an alias's, a service's, an operation's, and an enum value's are written
before it. A model's are block attributes, written `@@target(…)` at the end of its body after the
fields and any `reserved` lines. A target's model-level key and `@deprecated` may instead lead the
`model` line with a single `@`, as 1.x wrote them; `@@id`, `@@unique`, `@@index`, and `@@timestamps`
are block attributes only. An attribute that starts on a later line than what it would trail leads
the next member instead, so `fmt` never wraps a trailing attribute onto a line of its own.

Three attributes belong to the language rather than to a target: `@deprecated("reason")`, which
applies to a model (as `@@deprecated("…")`), an enum, a union, an alias, a field, an enum value, a
service, or an operation; `@relation(…)` on a reference or a back-reference
([Models](Declarations#models)); and `@name("Type")`, the name of a field's inline shape or enum
([Models](Declarations#models)). `@@id`, `@@unique`, `@@index`, and `@@timestamps` are the
language's block attributes ([Models](Declarations#models)).

`@proto(package: "…")` renames a schema's Protobuf package. `@proto(name: "…")` renames a single
declaration, field, enum value, service, or operation; [Services](Services) shows it on the last
two.

The language file options of Protobuf are `@proto` keys of the schema line: `java_package`,
`java_outer_classname`, `java_multiple_files` (a boolean), `csharp_namespace`, `go_package`,
`objc_class_prefix`, `php_namespace`, `php_class_prefix`, `php_metadata_namespace`, `ruby_package`,
and `swift_prefix`. To put the Java classes of a schema under `com.example.shop.orders`, write
`@proto(package: "shop.orders.v1", java_package: "com.example.shop.orders", java_multiple_files:
true, csharp_namespace: "Example.Shop.Orders")`. The file gets an `option` line for each key a
schema declares, after the imports and in the order above, and none for a key left out. A value has
the shape its language needs, and any other is an error (SCH2007): dotted identifiers for
`java_package` and `csharp_namespace`, backslash-separated identifiers for the two PHP namespaces,
`::`-separated identifiers for `ruby_package`, a single identifier for a class name or a prefix,
and a non-empty path for `go_package`. `csharp_namespace`, the two PHP namespaces, and the three
prefixes also accept an empty value, which protoc reads as the global namespace or no prefix.
`java_multiple_files` is `true` or `false`.

protoc's Java generator refuses a file whose outer class name is the name of a message, enum, or
service the file declares, nested ones included. So when a schema declares `java_outer_classname`,
a declaration or service of its file whose Protobuf name is exactly that name, at any depth, is an
error at its name (SCH2004), saying that `protoc --java_out` refuses the file: rename it, set
`@proto(name)` on it, or choose another class name. When the key is not set, protoc derives the
name itself and steers clear of the clash, so nothing is checked.
protoc also writes a class for each map field, named after the field (`tags` gives `TagsEntry`),
and an outer class name equal to one is SCH2004 at the field. A `[proto] java_outer_classname` from
`schemata.toml` is checked as one written on the `schema` line.

Protobuf cannot import files in a cycle, so under the schema layout, the default, schemas that
reference each other in a cycle are written as one `.proto` file; the type layout, below, splits
them by type instead. A reference is a stored field's type, a union member, or an rpc's request or
response, whether directly or through other schemas; a back-reference ties nothing, and neither
does a reference that carries a single key, which becomes a key field. The file's package is the
one the schemas declare with `@proto(package)`. When none declares one, it is the leading dotted
segments their names share, so `cyc.alpha` and `cyc.beta` give package `cyc` and file
`cyc.proto`; when they share none, or the shared segments are the name or the package of another
schema or cycle, it is the alphabetically first schema's name. Either way, when no schema declares
a package the merge is reported as SCH2001, and its help says to set `@proto(package)` to one
value on each schema to choose the package. Schemas of one cycle that declare different packages
are an error (SCH2007) and nothing is written. Each language option takes the one value the
schemas of the cycle declare, and a schema that declares none adds nothing; different values are an
error (SCH2007) and nothing is written.

A top-level name that two schemas of the merged file declare is kept by one of them. A name set by
`@proto(name)` and the name of a service are never changed, so a plain name loses to them wherever
they are declared; otherwise the alphabetically first schema keeps it. Each plain name that loses
is prefixed with its schema's UpperCamel name, reported as SCH2001: `Task` declared by `niem_core`
and by `vnd_work_orders` stays `Task` in the first and becomes `VndWorkOrdersTask` in the second.
Set `@proto(name)` on one of the declarations to choose its name. A reference from a
schema outside the cycle is written `.cyc.Customer` with `import "cyc.proto"`.

Under the schema layout, a schema that joins or leaves a cycle without `@proto(package)` changes
its package, and a schema that joins a cycle and sorts earlier can take a name from a declaration
already published, which is then renamed: its generated classes and its `Any` type URL change.
Under the type layout the same holds for a type that joins or leaves a reference cycle with types
of another schema: it moves into or out of another schema's package, or takes a prefixed name
there. `diff` reports none of these yet. When they matter, pin the package with `@proto(package)`
and the names with `@proto(name)` under the schema layout; under the type layout, read the SCH2001
note on each moved declaration and choose the schema that hosts the file with `@proto(name)`.

The type layout, `--proto-layout type`, writes each schema as a directory named by its own package
path, the package it declares with `@proto(package)` or else its name, so `shop.orders` gives
`shop/orders/`, with one `.proto` file for each top-level type and each service. A file is named
by the snake case of the emitted name, so `Order` is `order.proto`, `HTTPStatus` is
`http_status.proto`, and `@proto(name)` on a declaration names its file too. A nested declaration
stays inside its parent's message. A file imports the files of the types it references, in its
package or another, and writes a type of another package by its full name, `.cyc.beta.Customer`.
Protobuf forbids import cycles between files, not between packages, so schemas that reference each
other in a cycle are not merged here: each keeps its own package and directory, and only
declarations that reference each other, directly or through others, share one file. The file
takes the first sorting name and is reported once as SCH2001, as in `model 'Customer' and model
'Order' reference each other; Protobuf cannot import files in a cycle, so they share
shop/orders/customer.proto`. Its help says to set `@proto(name)` on the member that should name
the file. The schema layout's note on a merged cycle is not reported under this layout.

Every file has a host schema, whose directory and package it takes, with that package's option
lines: the schema of its declarations, or, when declarations of more than one schema share the file,
the schema of the one whose file name sorts first. The declarations of the other schemas move into
the host's package, and the first of them gets a second SCH2001 note, which names every declaration
that moved: `model 'cyc.alpha.Order' is written under package 'cyc.beta' in cyc/beta/customer.proto`
for the `cyc.alpha` and `cyc.beta` cycle. Its help says to break the reference cycle, or to set
`@proto(name)` so that a declaration of the moved one's own schema names the file. A moved
declaration's full name, and with it its `Any` type URL and the package of its generated classes,
come from the host schema; the options of its own schema's package do not apply to it. A moved
declaration whose name a declaration or a service of the host schema already has is prefixed with
its own schema's UpperCamel name, reported as SCH2001 as under the schema layout, unless it sets
`@proto(name)`, which keeps its name; a prefixed name that is still taken is an error (SCH2004). Two
schemas of one cycle that declare the same `@proto(package)` stay one package, sharing its
directory, and the schema layout's renames apply between them. Schemas of one cycle that declare
different packages may declare different language options under this layout without an error, since
no file takes options from more than one package. Schemas that declare the same package must agree
on them as under the schema layout: each option takes the one value they declare, a schema that
declares none adds nothing, and different values are an error (SCH2007) and nothing is written.

A key record, such as the `SeatKey` synthesized for a composite key, is always its own file,
`seat_key.proto`, even when its model shares a cycle file in another package: the key record stays
in its model's own package. After an import it is an ordinary model, and the round trip stays byte
for byte. protoc names each file's Java wrapper class after the file, so with `java_multiple_files`
the wrapper of `http_status.proto`, `HttpStatus`, and the message `HTTPStatus` would be two Java
files whose names differ only by case, and on a case-insensitive file system one would overwrite the
other. Every file of a package whose options set `java_multiple_files: true` therefore writes
`option java_outer_classname = "<Stem>Proto";`, in its key-order place after `java_package`, the
stem being the file name in UpperCamel: `order.proto` gets `OrderProto`. A top-level declaration or
service whose name equals, ignoring case, the class name of any file of its package is an error
(SCH2004), as in `model 'OrderProto' and the Java class of order.proto both lower to 'OrderProto'`;
set `@proto(name)` on it. A nested declaration whose name is exactly its own file's class name,
such as `model OrderProto` inside `Order`, is an error at its name as well (SCH2004), since
protoc's Java generator refuses the file. A declared `java_outer_classname` is refused (SCH2007)
for a package
written as two or more files, because it would name one Java class for every file; a package written
as one file keeps it, as the schema layout does. Two declarations, or a declaration and a service,
whose file names coincide in one directory are an error (SCH2004), as in `model 'HTTPServer' and
model 'HttpServer' both lower to file 'shop/orders/http_server.proto'`; set `@proto(name)` on one of
them.

`@sql(schema: "…")` renames a schema's Postgres schema. `@@sql(table: "…")` and `@sql(column: "…")`
rename a model's table or a field's column. An empty `@sql(schema | table | column)` is an error
(SCH2114); the derived name is used. The primary key, unique constraints, and indexes are options
and block attributes, not `@sql` keys ([Models](Declarations#models)). `@sql(type: "…")` overrides
the column type. `@sql(strategy: table | json)`, and the option `{ embed }`, override how a field
lowers to Postgres, within this matrix:

| Field's shape | Default | Also allowed |
|---|---|---|
| a model without a key | embedded columns | `json` |
| a model with a key | a reference (foreign key) | `json`, `table` |
| a list of models | `table` | `json` |
| a list of scalars | array | `table`, `json` |
| `map` | `json` | `table` |
| a union | embedded columns | `json` |

For Postgres, `{ embed }` on a model without a key or on a union asks for what is already the
default, and on a keyed model it is an error (SCH2110); the other targets are the ones it changes
([Models](Declarations#models)).

`@xsd(namespace: "…")` sets a schema's target XML namespace; without it, the schema lowers to
`urn:schemata:<schema name>`. `@xsd(name: "…")` renames a model, an enum, a union, a field, or an
enum value; the name must be a valid XML name (SCH2205), except an enum value's, which becomes the
`xs:enumeration` value and may be any text but empty, such as `@xsd(name: "2d")`.
`@xsd(attribute)` on a field lowers it to an XML attribute instead of a child element;
only a scalar or enum field can be one (SCH2204 otherwise). `@@xsd(root: false)` on a model keeps
it from getting the global element every model gets by default, for a model meant to appear only
nested inside another. The remaining `@xsd` keys write XML Schema constructs Schemata has no type
for, and are what `import --from xsd` uses to carry them ([Importing](Importing)): `@xsd(any)`,
`@xsd(any_attribute)`, `@xsd(any_type)`, and `@xsd(mixed)` on a string, list, or map field write a
wildcard, an attribute wildcard, an `xs:anyType` element, or mixed content, with `@xsd(process)`
and `@xsd(wildcard)` giving a wildcard's `processContents` and namespace constraint; `@@xsd(all)`
on a model writes `xs:all` instead of a sequence; `@xsd(list)` on a list field writes a list simple
type instead of a repeated element; and `@xsd(element_form)` and `@xsd(attribute_form)` on a schema
set the XML Schema's form defaults.

`@jsonschema(id: "…")` sets a document's `$id`; without it, the schema lowers to
`urn:schemata:<schema name>`. `@jsonschema(name: "…")` renames a model, an enum, a union, a field,
or an enum value (the `$defs` key, the property name, or the enum value string). A name must be
non-empty and must not contain whitespace or any of `/ ~ # % ? " \`, which a `$ref` cannot carry.
Two declarations, fields, union members, or enum values that lower to one JSON name are an error
(SCH2302). `@@jsonschema(open)` on a model drops `additionalProperties: false`, so instances may
carry properties the model does not declare.

`@openapi(version: "…")` and `@openapi(server: "…")` on a schema set its OpenAPI document's
`info.version` (default `1.0.0`) and its one server URL, which must be an absolute URL or a path
(SCH2603). `@openapi(name: "…")` renames a service's tag or an operation's `operationId`, and on
a field names the path or query parameter the field becomes; [Services](Services) shows each of
them. `@openapi(header: "…")` on a field moves it into an HTTP header wherever its model is an
operation's request, response, or error body. The security schemes of a schema's
document are keys of its `schema` line, one of each kind: `bearer` (bare, or `bearer: "JWT"` to
name the token's format), `basic`, `api_key: "header X-API-Key"`, `oauth2_token_url: "…"` with an
optional `oauth2_authorization_url: "…"`, and `openid: "…"`. `@openapi(auth: …)` and
`@openapi(scopes: "…")`, on the schema line, a service, or an operation, say which of them an
operation requires; [Services](Services) shows the headers and every security key.

`guide/annotations.md` lists every key each target accepts, the elements it applies to, and the
codes each target can report.

```schemata
schema shop.orders @proto(package: "shop.orders.v1") @sql(schema: "shop_orders")

model OrderLine { #1 id int64 { id }  #2 quantity int32 }
```

```schemata
schema shop.orders

model OrderLine {
  #1 order_id int64
  #2 sku      string
  #3 quantity int32

  @@id(order_id, sku)
}
```

```schemata
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 attrs map<string, int32> @sql(strategy: table) }
```

```schemata error SCH1049
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 tags string[] { unique } }
```

```schemata
schema contacts @xsd(namespace: "http://example.com/contacts")

model Contact {
  #1 id   int64    { id } @xsd(attribute)
  #2 name string   { max 100 } @xsd(name: "full-name")
  #3 tags string[]
}
```

```schemata
schema contacts @jsonschema(id: "https://example.com/schemas/contacts")

model Contact {
  #1 id   int64  { id } @jsonschema(name: "contactId")
  #2 name string { max 100 }

  @@jsonschema(open)
}
```
