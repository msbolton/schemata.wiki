## Files and schemas

Every file begins with a schema declaration: `schema a.b.c`. Each segment of the name is
lower_snake. Several files may declare the same schema; the compilation unit is the whole set of
files given on the command line, with any directories walked recursively. Output paths follow the
schema name, so `schema shop.orders` writes `shop/orders.proto`, `shop/orders.sql`,
`shop/orders.xsd`, and `shop/orders.schema.json`, and `shop/orders.openapi.json` when it declares a
service. Protobuf is the exception: under the default schema layout, schemas whose types reference
each other in a cycle share one `.proto` file, named for their package; the type layout keeps each
type in its own schema's package ([Attributes](Attributes)). A doc comment may precede the `schema`
line, and the schema's attributes follow its name on the same line ([Attributes](Attributes));
`examples/shop/orders.schemata` shows both. A UTF-8 byte-order mark at the start of a file is
skipped; `fmt` never writes one.

A file in the 1.x syntax, one whose first keyword is `namespace`, is reported as a single error,
SCH0008, and nothing else; run `schemata upgrade` on it ([Upgrading from 1.x](Upgrading-from-1x)).

By default, a schema's Postgres schema is the last segment of its name: `shop.orders` lowers to
Postgres schema `"orders"`. Two schemas with the same last segment collide (SCH2102) unless one sets
`@sql(schema: "…")`.

```schemata
schema shop.orders

model Order { #1 id int64 { id } }
--- lines.schemata
schema shop.orders

model OrderLine { #1 id int64 { id } }
```

## Imports

`import shop.customers` brings that schema's declarations into scope by their bare names.
`import shop.customers as cust` makes them available only as `cust.Customer`, not by the bare name.
When two unaliased imports both declare the same name, the bare name is ambiguous (SCH1009); the
fully qualified name always works, with or without an import. An unaliased import is used when a
name from its schema is referenced bare or fully qualified, an aliased one when a name is
referenced through its alias; an unused import is a warning (SCH1012). An alias is
lower_snake, like a segment of a schema name (SCH1045). A file imports a schema once and gives an
alias to one import only; a repeat of either is an error (SCH1046).

```schemata
--- customers.schemata
schema shop.customers

model Customer { #1 id int64 { id } }
--- orders.schemata
schema shop.orders

import shop.customers

model Order { #1 id int64 { id }  #2 customer Customer }
```

```schemata
--- customers.schemata
schema shop.customers

model Customer { #1 id int64 { id } }
--- orders.schemata
schema shop.orders

import shop.customers as cust

model Order { #1 id int64 { id }  #2 customer cust.Customer }
```

```schemata error SCH1009
--- a.schemata
schema shop.a

model Customer { #1 id int64 { id } }
--- b.schemata
schema shop.b

model Customer { #1 id int64 { id } }
--- orders.schemata
schema shop.orders

import shop.a
import shop.b

model Order { #1 id int64 { id }  #2 customer Customer }
```

## Comments

`//` starts a line comment; the parser ignores everything to the end of the line. `/* … */` starts
a block comment, closed by the next `*/`. `///` starts a doc comment; it attaches to the
declaration or field that follows and is carried into the generated Protobuf and SQL as a comment
and into the XSD as `xs:documentation`. A doc comment before the `schema` line is the exception:
the parser keeps it, but none of the outputs carries it. Like a string, a doc comment may hold a tab
but no other control character below U+0020 (SCH0005).

```schemata
schema shop.orders

// Orders placed by customers.
/// A single line on an order.
model OrderLine {
  #1 id       int64 { id }
  /// The number of units ordered.
  #2 quantity int32
}
```

## Identifiers and naming

The segments of a schema name, field names, and operation names are lower_snake: a lowercase
letter, then lowercase letters and digits, with single underscores between runs and none at the
start or the end (`order_line`, `line2`; not `order__line`, `line_`, or `_line`). Type names
(model, enum, union, alias) and service names are UpperCamel. Enum values are lower_snake. The help
suggests a corrected name when it can derive one from what you wrote. No name in a `.schemata`
file, whether a declaration, a service, an operation, a field, or an enum value, may be one of the
language's keywords: `schema`, `import`, `as`, `model`, `enum`, `union`, `alias`, `reserved`,
`true`, `false`, `service`, `operation`, `stream`. `service` starts a service and `stream` marks a
streamed payload ([Services](Services)). `operation` is held for a future version of the language: a
declaration that starts with `operation`, or with `stream` outside a service, is an error
(SCH0002). The HTTP verbs a binding names (`get`, `post`, and the rest) are not keywords, so a
field or an operation may be called `get`, and neither are the option names (`id`, `index`, `min`,
and the rest), so `index int32 { index }` is a field named `index`. An attribute key is exempt
too, so `@xsd(namespace: "…")` is legal. `null` is not a keyword, since `= null` has to be read,
but a field, an operation, an enum value, or a segment of a schema name may not be called `null`
either: `= null` always means the literal, never an enum value of that name. Where a suggested name
would be a keyword, the help adds `_value` (`null_value`, `true_value`), as `schemata upgrade`
does to a 1.x name that 2.0 made a keyword (`schema_value`, `model_value`).

```schemata
schema shop.orders

enum Status { #1 open #2 closed }

model OrderLine { #1 id int64 { id }  #2 status Status }
```

```schemata error SCH1002
schema shop.orders

model order_line { #1 id int64 { id } }
```
