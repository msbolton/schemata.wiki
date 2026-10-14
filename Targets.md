The OpenAPI document holds, under `#/components/schemas`, only the declarations its operations
reach, each lowered as the JSON Schema target lowers it; its `@jsonschema` keys apply there too. The
Protobuf target writes a service as a gRPC `service` after its schema's messages; the Postgres, XSD,
and JSON Schema targets read no service. [Relations](#relations) follows a reference through every
target.

| Construct | Protobuf | Postgres | XSD | JSON Schema | OpenAPI |
|---|---|---|---|---|---|
| a model without a key | a nested or referenced message field | embedded: the model's fields become columns on the containing table, prefixed by the field name | an `xs:complexType` plus a global element | an `object` in `$defs` with `additionalProperties: false` unless `@@jsonschema(open)`; a field of the type is a `$ref` | as JSON Schema, as a component keyed `<schema>.<Name>`; a field of the type is a `$ref` to `#/components/schemas/<schema>.<Name>` |
| a keyed model (`{ id }` or `@@id(a, b)`) | an ordinary message; a field elsewhere of this type holds the model's key, not the message: one key field becomes `<field>_<key>` of the key's type, a composite key a field of a `<Model>Key` message declared beside the model; a list of the model lists the key; `{ embed }` holds the message instead | its own table, keyed by the declared column or columns; a field elsewhere of this type becomes a foreign key to it | as Protobuf: an element `<field>_<key>`, or one of a `<Model>KeyType` complexType, which gets no global element | as Protobuf: a property `<field>_<key>`, or a `$ref` to a `<Model>Key` def | as JSON Schema, the key def a component like any other |
| a model declared inside another (`Order.Line`) | a nested message under the enclosing message | nesting only scopes the name; the field that uses the type still follows the model or collection rules in this table |
| an inline shape or enum (`shipping { … }`, `status enum { … }`) | hoisted to a nested declaration named `<Model><Field>` or by `@name`, then as a nested model or enum | as a nested model or enum | as a nested model or enum | as a nested model or enum | as a nested model or enum | its own named type, `OuterInnerType` | its own `$defs` entry, keyed `Outer.Inner` | its own component, keyed `<schema>.Outer.Inner` |
| an enum | `enum`, always with a synthesized zero value (SCH2001) | `text`, with a CHECK restricting it to the declared values | an `xs:simpleType` restricting `xs:string` to an enumeration | `type: string` with `enum`; when a value has a doc, `oneOf` of `const` entries so the docs survive | as JSON Schema |
| a union | a message holding a `oneof`; the field holds that message; each member is a field named from the member type's simple name in lower_snake or its `@proto(name)` | a discriminator column plus each member's columns, with a CHECK tying the discriminator to the columns a given member requires | a complexType holding an `xs:choice`, one element per member | an object with `oneOf`, one single-property closed object per member, tagged by the member type's name in lower snake (`bank_transfer`, `int64`), or by its `@jsonschema(name)` as written | as JSON Schema |
| a list of scalars (`T[]`) | `repeated <scalar>` | an array column by default; `@sql(strategy: table)` gives it a child table, `json` a `jsonb` column | a repeated element | an `array` with `items`, `minItems`, `maxItems` | as JSON Schema |
| a list of models without a key | `repeated <Message>` | a child table by default, named `<parent>_<field>`, keyed by the parent's key columns plus `position`; `@sql(strategy: json)` gives it a `jsonb` column | a repeated element of the model's type | an `array` of `$ref` items | as JSON Schema |
| a list of keyed models | a repeated key field, as a single reference holds one | a child table named `<parent>_<field>` of the parent's key columns, `position`, and a copy of each element's key, with a foreign key to the element's table | a repeated key element | an `array` of keys | as JSON Schema |
| `map<K, V>` | the native `map<K, V>` type | `jsonb` by default; `@sql(strategy: table)` gives it a child table with `key` and `value` columns | a wrapper element holding `entry` elements keyed by a `key` attribute; a refined scalar value sits in a `value` child element, since an extension cannot carry facets | an `object` with `additionalProperties`; an integer key adds a digit pattern on `propertyNames`, a refined string key its constraints | as JSON Schema |
| a nullable field (`T?`) | proto3 `optional` for a scalar or enum; a plain `repeated` or `map` for a nullable list or map (SCH2001); a plain message field for a nullable model, union, `instant`, or `duration`, whose presence is already implicit, with a trailing `// schemata: T?` comment | the column allows `NULL` | `minOccurs="0"` on an element, or `use="optional"` on an attribute | not `required`; a scalar's `type` becomes `[T, "null"]`, anything else `anyOf` with `{"type": "null"}` | as JSON Schema; as a query parameter, not `required` and with the plain schema, no `null` |
| a default (`= literal`) | dropped, and kept only as a trailing comment (SCH2001) | a `DEFAULT` clause on the column | `default=` on the element or attribute; on an element, XSD applies it only when the element is present and empty | `default`, an annotation the reader applies; the field is not `required` | as JSON Schema; as a query parameter, not `required` |
| a bound or pattern (`min`, `max`, `match`, `minItems`, `maxItems`) | dropped, and kept only as a trailing comment (SCH2001) | a narrower column type, such as `varchar(100)` or `numeric(19, 4)`, or a CHECK constraint; a `match` pattern with a construct Postgres regexes lack (`\p{…}`, `\b` as a word boundary, named groups, possessive quantifiers) drops the CHECK with a warning (SCH2105); lookahead and lookbehind are fine | facets on the restriction, such as `xs:maxLength` or `xs:pattern`; a pattern is anchored by wrapping an unanchored side in `.*`, and XSD's `.` excludes newlines | `minimum`/`maximum`, `minLength`/`maxLength`, `pattern` unchanged (both dialects match anywhere); a construct ECMA-262 lacks drops the pattern (SCH2301), including an identity escape such as `\-` outside a class, which the Unicode dialect JSON Schema assumes rejects; `min`/`max` on a decimal are dropped, since a decimal is a string with a precision-and-scale pattern (SCH2301); `bytes` bounds become base64 lengths (SCH2301 for `max`) | as JSON Schema, with SCH2604 where JSON Schema reports SCH2301 |
| a back-reference (`@relation(field)`) | nothing | nothing | nothing | nothing | nothing |
| `@relation(onDelete: …)` | nothing | `ON DELETE CASCADE` or `ON DELETE SET NULL` on the foreign key; `restrict`, the default, writes no clause | nothing | nothing | nothing |
| `@@timestamps`; `@@timestamps(#n, #m)` pins the two ordinals | two fields, `created_at` and `updated_at`, like any declared | two columns, `created_at timestamptz NOT NULL` and a nullable `updated_at` | two elements | two properties | as JSON Schema |
| `{ unique }`, `{ index }`, `@@unique`, `@@index` | nothing | a `UNIQUE` constraint or an index | nothing | nothing | nothing |
| an alias | transparent: it lowers exactly as its underlying type would | transparent, for the same reason | inlined: the alias itself is not represented | inlined | inlined |
| a doc comment (`///`) | a `//` comment above the declaration | `COMMENT ON TABLE` or `COMMENT ON COLUMN` | an `xs:documentation` element inside `xs:annotation` | `description` | `description`, as JSON Schema |
| `@deprecated` | `option deprecated = true` or `[deprecated = true]` | not represented | not represented | `deprecated: true` on the def or property; not on enum values | as JSON Schema |
| `reserved` | `reserved <n>;` and `reserved "name";` inside the message; in a service, a `// schemata: reserved …` line | nothing | not represented | not represented | not represented |
| a service | a `service`, named by its name or `@proto(name)`; [Services](Services) | nothing | nothing | nothing | a tag; [Services](Services) |
| an operation | an `rpc`, named in UpperCamel or by `@proto(name)`; no payload is `.google.protobuf.Empty`, and the binding and an ordinal off its position ride in a `// schemata:` note | nothing | nothing | nothing | an operation under its path and verb; [Services](Services) |
| a success code (`post "/orders" 201`) | nothing | nothing | nothing | nothing | the status of the success response; [Services](Services) |
| an `errors` clause | nothing | nothing | nothing | nothing | one response per code after the success response, ascending with `default` last, each body a component; [Services](Services) |
| `@openapi(header)` on a field | an ordinary field | an ordinary column | an ordinary element | an ordinary property | a header parameter where its model is a request, a response header where it is a response or an error body, and elsewhere an ordinary property; [Services](Services) |
| `@openapi(name)` on a field | nothing | nothing | nothing | nothing | the name of the path or query parameter the field becomes, and of its `{…}` segment in the path; elsewhere nothing; [Services](Services) |
| the `@openapi` security keys | nothing | nothing | nothing | nothing | `components.securitySchemes`, the document's `security`, and an operation's own `security` where its requirement differs; [Services](Services) |

The JSON Schema target writes a tagged union as `type: object` beside its `oneOf`; every arm pins
`type: object` itself, so the outer type is a harmless statement of the whole. A field default on
a referenced type is written as a `default` beside the `$ref`, which draft 2020-12 applies.

## Relations

A reference to a keyed model is the model's key on every target. Given

```schemata
schema shop.orders

model Customer {
  #1 id     uuid    { id }
  #2 name   string  { max 100 }
  #3 orders Order[] @relation(customer)
}

model Order {
  #1 id       uuid     { id }
  #2 customer Customer @relation(onDelete: cascade)
  #3 billing  Address
}

model Address { #1 street string { max 200 }  #2 city string { max 100 } }
```

`Order.customer` lowers to:

| Target | `customer Customer` |
|---|---|
| Protobuf | `string customer_id = 2;` with a `// schemata: uuid` note, in `message Order` |
| Postgres | a column `"customer_id" uuid NOT NULL` and a foreign key to `"customer" ("id")` with `ON DELETE CASCADE` |
| XSD | an element `customer_id`, a string restricted to the uuid pattern |
| JSON Schema | a required property `customer_id`, a uuid string |
| OpenAPI | as JSON Schema, inside the `shop.orders.Order` component |

`Customer.orders` is a back-reference and appears in no output; `Order.billing` names a model
without a key, so it is composition: embedded `billing_street` and `billing_city` columns in
Postgres, and a nested `Address` message, element, or object elsewhere. Had `Customer` a composite
key, `@@id(tenant, code)`, the reference would lower to one field `customer` of a `CustomerKey`
message, complexType, or def declared beside `Customer`, holding `tenant` and `code` in key order.
`customer Customer { embed }` would instead hold the whole `Customer` on the four non-SQL targets,
and is an error for Postgres (SCH2110).

## Validating JSON instances

A document has no top-level `type`; validate an instance against one definition by its pointer,
`<$id>#/$defs/<Name>`, for example `urn:schemata:shop.orders#/$defs/Order`. Register every
generated document with your validator by its `$id` (most validators take a map from `$id` to
document), because references across schemas are absolute. `format` keywords (`uuid`, `date`,
`date-time`, `duration`) are assertions only when the validator enables format assertions; `uuid`
also carries a pattern so it is enforced regardless. `int64` is an `integer` with its full range,
`decimal(p, s)` is a string such as `"24.4800"`, and `bytes` is a base64 string. `time` is a string
matched by a pattern rather than a `format`, because RFC 3339's `time` requires a zone offset and a
Schemata `time` has none. An integer map key is checked only by its digit pattern; its range is not
enforced. JSON Schema has no per-value deprecation for enum values, so `@deprecated` on an enum
value is not carried.
