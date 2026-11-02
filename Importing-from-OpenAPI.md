`import --from openapi` reads OpenAPI 3.0 and 3.1 documents, in YAML or JSON. A file named on the
command line is always read; a `.yaml`, `.yml`, or `.json` file found by walking a directory is
read only when its top level has an `openapi` or a `swagger` key, so a `package.json` or a
`docker-compose.yml` beside the documents is passed over, and a directory holding no document is a
usage error. A Swagger 2.0 document is refused, naming its version (SCH2401): convert it to
OpenAPI 3 first. A file that is not YAML or JSON, or has no `openapi` key, is an error (SCH2401),
and so is every problem the reader finds in a document it cannot read; one it finds in a document
it can read is a warning, and the import goes on (SCH2405). Once read, a document keeps no line
numbers, so every message names its file and a JSON pointer to the construct, with `/` in a key
written `~1`: `shop.yaml: #/paths/~1orders/get/parameters/2: cookie parameter 'session' dropped`.

A `$ref` inside a document, `#/components/schemas/Order`, resolves directly. One to another file,
`common.yaml#/components/schemas/Money` or a whole `common.yaml`, is read from disk relative to the
referring document, as an `xs:include` is; the file need not be among the inputs. A reference with a
URL scheme, such as `http:` or `https:`, is refused (SCH2401) and never fetched, and the import
fetches nothing else either: it reads only local files. A reference that resolves nowhere is an
error (SCH2401). A node reached through a `$ref` belongs to the schema of the file that holds it,
not of the document that refers to it: a component of `common.yaml` is declared in the schema
`common.yaml` names, and the referring document imports that schema and refers to the component
qualified.

Each document is one schema. `--namespace` names it when it is the only input. Otherwise a document
found by walking a directory takes its path under that directory, without the extension and without
a trailing `.openapi`, so `storefront/orders.openapi.json`, which is where the openapi target writes
schema `storefront.orders`, imports as `storefront.orders` again; a document named on its own takes
its file stem, lower-snaked, and reports the name it derived (SCH2402). A component named the way
the openapi target names one, lower_snake schema segments and then UpperCamel names, belongs to
that schema and nests by its names: `storefront.common.Problem` is model `Problem` of schema
`storefront.common`, and `storefront.orders.Order.Line` is model `Line` nested in `Order`. A
component of the document's own schema, or with any other name, is a declaration of the document's
schema. A schema that only such components name has declarations and no service. The same
component in several documents, as the target copies a shared declaration into every document that
uses it, is one declaration when its definitions are equal, the first document's; when they differ
the import is an error (SCH2401) naming both files. So the storefront example's eight documents,
imported together, write `storefront/common.schemata` once.

Declarations are UpperCamel, and fields and enum values lower_snake. A name that changes keeps its
wire text in `@jsonschema(name: "…")`, or, on the field of a path or query parameter, in
`@openapi(name: "…")` ([The OpenAPI document](Services#the-openapi-document)), so compiling the
import writes the same names back: a property `createdAt` imports as `created_at @jsonschema(name:
"createdAt")`, an enum value `PENDING` as `@jsonschema(name: "PENDING") pending`, and a query
parameter `pageSize` as `page_size @openapi(name: "pageSize")`. Every collision is resolved the same
way: the first keeps the name and each later one takes a numeric suffix, `2`, `3`, …, in document
order, and the import reports it (SCH2402), with the help "rename one of them in the document, or
keep the suffixed name". It covers two names that convert to one in the same scope, such as `userId`
and `user_id` in one model, which become `user_id` and `user_id2`; an inline shape whose
`<Model><Field>` name a component already has; and a tag that names a model. A `Cart` tag beside a
`Cart` schema imports as service `Cart2` with `@openapi(name: "Cart")`, so compiling the import
writes the tag back as `Cart`. Fields, enum values, and union members take no ordinals; operations
take `#1`, `#2`, … in document order within their service.

### Schemas

Each component under `components/schemas` becomes a declaration, in document order.

| OpenAPI schema | Schemata type | Notes |
|---|---|---|
| `boolean` | `bool` | |
| an `integer`, `number`, or `boolean` with an `enum` | its base type; the values are not kept | SCH2404 |
| `integer` with format `int32`, or with no format and both bounds within `int32` | `int32` | |
| any other `integer` | `int64` | |
| `number` with format `float` | `float32` | see the limit below |
| any other `number` | `float64` | |
| `string` | `string` | |
| `string` with format `uuid` | `uuid` | the target's own uuid pattern dropped silently; any other pattern on this and the other format scalars is dropped (SCH2405) |
| `string` with format `date`, `date-time`, `duration` | `date`, `instant`, `duration` | |
| `string` with format `time`, or with the pattern the openapi target writes for `time` | `time` | |
| `string` with the pattern the openapi target writes for `decimal(p, s)` | `decimal(p, s)` | |
| `string` with format `byte` or `binary`, or `contentEncoding: base64` | `bytes` | |
| `string` with any other format, such as `email` or `uri` | `string` | SCH2403 |

`minLength` and `maxLength`, `minimum` and `maximum`, `minItems` and `maxItems`, and `pattern`
become `min`, `max`, `minItems`, `maxItems`, and `match`. A bound equal to the type's own limit,
which the openapi target writes on every `int32` and `int64`, is no refinement. A base64 length
becomes the byte count it encodes, three bytes for every four characters, and one that is not a
multiple of four is approximated (SCH2403). On a `number`, `exclusiveMinimum` and
`exclusiveMaximum` become the inclusive bound (SCH2403). On an `integer` they are exact, since only
whole numbers lie past them: `exclusiveMinimum: 0` is `min 1`. An integer bound that is not whole
rounds inward, `minimum: 1.5` to `min 2` (SCH2403), and one outside `int64`, such as the
`18446744073709551615` a `uint64` is often written with, is dropped (SCH2405). `default` becomes a
default, `description` a doc comment, and `deprecated: true` `@deprecated`.

| OpenAPI schema | Imported as | Notes |
|---|---|---|
| `type: object` with `properties` | a model, its fields in property order | |
| a property in `required` that is not nullable | `T` | |
| a property not in `required` that has a `default` and is not nullable | `T` with that default, as the openapi target writes one | |
| any other property: not in `required`, `nullable: true` (3.0), `type: [T, "null"]` (3.1), or `anyOf: [T, {type: "null"}]` | `T?` | |
| an object with no `additionalProperties`, or `additionalProperties: true` | an open model, `@@jsonschema(open)` | |
| `additionalProperties: false` | a closed model | |
| `additionalProperties: <schema>` beside `properties` | an open model | SCH2403 |
| `additionalProperties: <schema>` with no `properties` | `map<string, T>` | |
| an object with neither, free-form | `map<string, string>` | SCH2403 |
| `type: array` | `T[]` | |
| `uniqueItems` | nothing; a Schemata list has no such option | SCH2405 |
| `enum` of strings, or a `oneOf` of `const`s with descriptions | an enum, its values' docs from the descriptions | |
| an empty string among an `enum`'s values | nothing; an enum value cannot be empty | SCH2405 |
| an `enum`, or a `oneOf` of `const`s, whose every value is an empty string | `string`, since no enum value can be written | SCH2403 |
| `oneOf` or `anyOf` of `$ref`s, with or without a `discriminator` | a union, which the openapi target writes in its own externally tagged form | SCH2403: the document's untagged or in-band form is not kept, or a mapping the union cannot write back |
| an object whose `oneOf` holds one-property objects, the openapi target's union | a union | see below |
| `allOf` | a model with its parts' fields, flattened in order | SCH2403 when two parts disagree on a property |
| `allOf` of a `$ref` to an enum or union and parts that only annotate it: `description`, `title`, `nullable`, `default`, `deprecated`, `readOnly`, `writeOnly`, `example`, `examples` | that enum or union, nullable, defaulted, or deprecated as the parts say | SCH2405 for the parts' keywords Schemata has no place for |
| an inline object, enum, or `oneOf` on a property | a declaration nested in the model, named `<Model><Field>`, which compiles as an inline shape would | |
| `readOnly`, `writeOnly`, `example`, `examples`, `xml`, `externalDocs` | nothing | SCH2405 |
| `not`, `if`, `then`, `else`, `patternProperties`, `multipleOf`, or a model's `oneOf` or `anyOf` beside its `properties` | nothing | SCH2405 |
| a `discriminator` on anything but a union | nothing | SCH2405 |
| a `default` the field's type cannot hold, such as an integer outside it | nothing | SCH2405 |
| a union member that is null | the member without its null | SCH2403 |

A `float32` is written by the openapi target as a plain `number`, the same as a `float64`, so a
document does not say which it was. A `format: float` imports as `float32`, but a hand-written
`float32` field does not reach a fixpoint: compiling it writes `number`, and importing that again
gives `float64`.

The union the openapi target writes is an object whose `oneOf` holds one closed object for each
member, `{"properties": {"<tag>": <member>}, "required": ["<tag>"], "additionalProperties": false}`.
Each member needs its `additionalProperties: false`; without it the `oneOf` is no such union, and
its members are read as the models they are. The tag is the member's own name, and a different
one is reported (SCH2403). When members lower to the same type, such as two strings, they cannot be
told apart by type, so each is wrapped in a model named `<Union>Member<n>` that holds the value
(SCH2403). A member that is one scalar under a snake_case tag becomes a model carried by its key,
named after the tag, since that is how the target writes a reference to a keyed model (SCH2403).
When a component already has that name and is a model of one field of the member's type, the
member refers to it, and the regenerated union writes that model rather than the value (SCH2403);
a component of any other shape leaves the made-up model a numeric suffix, `Email2`, whose
`@jsonschema(name)` keeps the tag (SCH2402).

### Operations and responses

Each operation goes to the service of its first tag. A tag's description is the service's doc;
when it ends in a paragraph `Deprecated.`, the marker the openapi target writes for a deprecated
service, the paragraph is taken off and the service is `@deprecated`. An operation's summary and
description, a blank line between them, are the operation's doc, and its `deprecated: true` is
`@deprecated`. A JSON body is one whose media type is `application/json` or ends in `+json`, such
as `application/problem+json`. `<OpId>` is the operationId the target writes for the operation in
UpperCamel: the document's own `operationId` when it is valid, otherwise `<Tag>_<op>`, so the
models of `getOrder` are `GetOrderRequest` and `GetOrderResponse` whatever the tag.

Services follow the order of the top-level `tags`, then the tags the document uses without
declaring, in the order they are first used, then the untagged service last. A service's
operations follow the order of the paths. Operations that share one path are ordered by the first
component each reaches, since the target writes a path's operations in verb order and leaves only
that trace of their order in the service. A known limit follows: a service whose operations on one
path are not adjacent, with an operation of another path between them, can come back in another
order.

| OpenAPI | Imported as | Notes |
|---|---|---|
| a tag | a service named after it in UpperCamel, with `@openapi(name)` when the tag is spelled otherwise | |
| an untagged operation | an operation of a service named after the schema's last segment, in UpperCamel | |
| `operationId` | the operation's name, lower-snaked, with `@openapi(name)` unless the target would write it back as `<Tag>_<name>`; a `<Tag>_` prefix is taken off only when the rest is already lower_snake (`Orders_get_order` is `get_order`, but `Orders_getOrder` is `orders_get_order`) | |
| no `operationId` | a name made from the verb and the path | |
| a tag or `operationId` that is not `[A-Za-z0-9_.-]+` | a name made from it, with no `@openapi(name)`, since the target would refuse the value | SCH2402 |
| the verb and path | the binding, each `{parameter}` written as its field's name | |
| a path, query, or header parameter | a field of the request model; a header's carries `@openapi(header: "…")` | |
| a JSON body and no parameters | the request: the body's component, through any component that is only a `$ref` to another, or `<OpId>Request` when it is inline or a `$ref` to a file or into a component | |
| parameters and a JSON body | `<OpId>Request`: the parameter fields, path then query then header, then the body's fields | SCH2403 when they are copied from a `$ref` body |
| a component nested in `<OpId>Request`, such as `shop.CreateOrderRequest.Line`, where the target writes the request model inline beside its path or header parameters | a declaration nested in the request model, which keeps its name; a response or error model fills the empty model its nested component made in the same way | |
| a path, query, or header parameter whose field name a body field has, or a body property's name | a field with a numeric suffix, since the body's property names are the wire contract: a path or query parameter keeps its name with `@openapi(name)`, added when the wire name is a valid parameter name, a query parameter sent in the body keeps it with `@jsonschema(name)`, and a header field takes the suffix only, since `@openapi(header)` already names its header | SCH2402 |
| a query parameter sent in the body whose name a body property has | nothing | SCH2405 |
| an `application/x-ndjson` body holding a `$ref`, with no parameters | a streamed request, `stream T`, as the target writes one | |
| a request body that is an array or a scalar | `<OpId>Request` with one field `items` | SCH2403 |
| a query parameter on a verb that sends a body | a field of the body | SCH2403 |
| a body on `get` | nothing | SCH2405 |
| a cookie parameter, a parameter with an object schema, any other body | nothing | SCH2405 |
| a header `Accept`, `Content-Type`, or `Authorization`, or one that is not a scalar or an enum | nothing | SCH2405 |
| an operation with a verb Schemata lacks, a path no binding can write, or a path parameter that is not a scalar or an enum | nothing; the operation is dropped | SCH2405 |
| the lowest of `200`, `201`, `202`, `204` | the success response, its code written after the path when it is not the one the default rule gives | |
| another of those four beside it | nothing | SCH2405 |
| any other `2xx` alone | `200` | SCH2403 |
| no success response | a `204` | SCH2403 |
| a `1xx` or `3xx` response | nothing | SCH2405 |
| content on a `204` | nothing | SCH2405 |
| a JSON response body | the response: the body's component, through any component that is only a `$ref` to another, or `<OpId>Response` when it is inline or a `$ref` to a file or into a component | |
| a response body that is an array or a scalar | `<OpId>Response` with one field `items` | SCH2403 |
| a `text/event-stream` body | a streamed response, `stream T` | |
| response headers | a model of the body's fields and then `@openapi(header)` fields, named by the response's `description` when that is an UpperCamel name and not an HTTP reason phrase such as `Created` or `Unauthorized`, compared without spaces, since the target describes such a response by its model's name; otherwise `<OpId>Response`, or `<OpId>Error<code>` | SCH2403 when the body's fields are copied from a `$ref` |
| a `4xx`, `5xx`, or `default` response | an `errors` entry, its body a component, or `<OpId>Error<code>` when inline (`<OpId>ErrorDefault` for `default`) | |
| a code every operation of a service of two or more operations answers with the same body | an entry of the service's `errors` clause instead | |
| `info.version` | `@openapi(version)` on the schema line, unless it is `1.0.0`, the target's default | |
| the first entry of `servers` | `@openapi(server)` on the schema line | |
| any later entry of `servers` | nothing | SCH2405 |
| `info.description` | the schema's doc comment | |
| `info.title` that is not the schema name | nothing | SCH2405 |
| `webhooks` | nothing; Schemata has no webhooks | SCH2405 |
| `externalDocs` of the document, a tag, or an operation | nothing | SCH2405 |

Shared `components/parameters` and `components/responses` are read where an operation refers to
them, as if written there, and so is a path item that is a `$ref`, to another file or to a place in
one: its operations are the path's.

### Security

| OpenAPI | Imported as | Notes |
|---|---|---|
| an `http` `bearer` scheme | `@openapi(bearer)`, or `@openapi(bearer: "<bearerFormat>")` | |
| an `http` `basic` scheme | `@openapi(basic)` | |
| an `apiKey` scheme | `@openapi(api_key: "<in> <name>")` | |
| an `apiKey` scheme with an empty name or one holding whitespace, an `oauth2` URL that is not absolute | nothing | SCH2405 |
| an `oauth2` scheme's `clientCredentials` flow | `@openapi(oauth2_token_url: "…")` | |
| an `oauth2` scheme's `authorizationCode` flow | `@openapi(oauth2_authorization_url: "…", oauth2_token_url: "…")` | |
| an `openIdConnect` scheme | `@openapi(openid: "<url>")` | |
| an `openIdConnect` scheme whose URL is not absolute http or https | nothing | SCH2405 |
| an `implicit` or `password` flow, a second scheme of one kind | nothing; the first scheme of the kind is kept | SCH2405 |
| the document's `security` | the schema line's `auth` and `scopes` | |
| a requirement every operation of a service of two or more operations shares | the service's `auth` and `scopes` | |
| an operation's own requirement | the operation's `auth` and `scopes` | |
| the document's `security: []` | `@openapi(auth: none)` on the schema line | |
| an empty requirement beside others, or one that names a scheme the import dropped | nothing | SCH2405 |
| scopes on several alternatives | those of the first scheme that carries scopes | SCH2403 when another's differ |
| an `oauth2` scheme's scopes, when they are not exactly those its requirements name or carry descriptions | nothing; the target writes the scopes the requirements name, sorted and undescribed | SCH2405 |
| several alternatives, `[{A: []}, {B: []}]` | `auth: (a, b)` | |
| a requirement that combines schemes, `{A: [], B: []}` | its first scheme | SCH2405 |

Requirements name the document's schemes by the keys above: `BearerAuth` in a requirement is
`bearer`, whatever the scheme was called.

```yaml
openapi: 3.0.3
info:
  title: Shop API
  version: 1.0.0
paths:
  /orders/{orderId}:
    get:
      operationId: getOrder
      tags: [Orders]
      parameters:
        - name: orderId
          in: path
          required: true
          schema: {type: string, format: uuid}
      responses:
        "200":
          description: The order
          content:
            application/json:
              schema: {$ref: "#/components/schemas/Order"}
        "404":
          description: No such order
          content:
            application/problem+json:
              schema: {$ref: "#/components/schemas/Problem"}
components:
  schemas:
    Order:
      type: object
      required: [id, status]
      properties:
        id: {type: string, format: uuid}
        status: {$ref: "#/components/schemas/OrderStatus"}
        placedAt: {type: string, format: date-time}
    OrderStatus:
      type: string
      enum: [PENDING, PAID]
    Problem:
      type: object
      required: [title]
      properties:
        title: {type: string}
        status: {type: integer, format: int32}
```

`schemata import --from openapi api`, with that document at `api/shop.yaml`, writes
`out/import/shop.schemata`:

```
schema shop

model Order {
  id        uuid
  status    OrderStatus
  placed_at instant?    @jsonschema(name: "placedAt")

  @@jsonschema(open)
}

enum OrderStatus { @jsonschema(name: "PENDING") pending @jsonschema(name: "PAID") paid }

model Problem {
  title  string
  status int32?

  @@jsonschema(open)
}

model GetOrderRequest { order_id uuid @openapi(name: "orderId") }

service Orders {
  @openapi(name: "getOrder") #1 get_order(GetOrderRequest): Order  get "/orders/{order_id}"  errors {
    404 Problem
  }
}
```

and reports the title, `Shop API`, which is not the schema's name (SCH2405). Compiling it writes
the path `/orders/{orderId}`, the parameter `orderId`, the operation `getOrder`, and the property
`placedAt` back as the document had them. The `404` stays on the operation: a service's `errors`
clause holds only what two or more of its operations answer alike.

### What each construct becomes

| OpenAPI construct | Imported as | Code |
|---|---|---|
| an OpenAPI 3.0 or 3.1 document, YAML or JSON | a schema | SCH2402 when its name is derived |
| a Swagger 2.0 document | nothing | SCH2401 |
| a file that is not a document | nothing | SCH2401 |
| a problem the reader finds in a document it can read | nothing | SCH2405 |
| a `$ref` inside the document or to a sibling file | the declaration it names | SCH2401 when it resolves nowhere |
| a `$ref` to a URL | nothing; never fetched | SCH2401 |
| a component | a declaration, nested by its dotted name | |
| one component in several documents | one declaration | SCH2401 when the copies differ |
| a name that is not UpperCamel or lower_snake | the converted name, with `@jsonschema(name)` or `@openapi(name)` | |
| two names that convert to one, an inline shape's name taken, a tag that names a model | a numeric suffix on the later | SCH2402 |
| a union member that shares its type with another, or is one scalar under a snake_case tag | a model that holds it | SCH2403 |
| an object with properties | a model | |
| `additionalProperties` | open or closed, or `map<string, T>` | SCH2403 beside `properties`, or free-form |
| a scalar | per the type table | SCH2403 for an unknown format |
| `exclusiveMinimum`, `exclusiveMaximum` | the inclusive bound, exact on an integer | SCH2403 on a number |
| an integer bound that is not whole, or outside `int64` | the bound rounded inward, or nothing | SCH2403, or SCH2405 |
| a base64 length not a multiple of four | the nearest byte count | SCH2403 |
| `nullable`, `type: [T, "null"]`, `anyOf` with `null` | `T?` | |
| an array | `T[]` | |
| `uniqueItems` | nothing | SCH2405 |
| an enum | an enum | SCH2405 for an empty value |
| `oneOf`, `anyOf` of references | a union | SCH2403 unless in the target's tagged form, or for a discriminator mapping |
| `allOf` | a flattened model | SCH2403 when parts conflict |
| `allOf` that annotates a reference to an enum or union | that enum or union | |
| a `discriminator` on a model | nothing | SCH2405 |
| an inline object, enum, or `oneOf` on a property | a nested declaration, `<Model><Field>` | |
| `readOnly`, `writeOnly`, `example`, `examples`, `xml`, `externalDocs` | nothing | SCH2405 |
| `not`, `if`, `then`, `else`, `patternProperties`, `multipleOf` | nothing | SCH2405 |
| `default`, `description`, `deprecated` | a default, a doc comment, `@deprecated` | |
| a tag | a service | SCH2402 when its name is not an id the target writes |
| an operation | an operation with its ordinal and binding | SCH2402 when its `operationId` is not an id the target writes |
| path, query, and header parameters | fields of the request model | SCH2402 for one named like a body field or property, which keeps its name with `@openapi(name)`, added when the wire name is a valid parameter name, with `@jsonschema(name)` when sent in the body, or by its `@openapi(header)` |
| a query parameter sent in the body, named like a body property | nothing | SCH2405 |
| a cookie parameter, or one with an object schema | nothing | SCH2405 |
| a JSON request body | the request, or `<OpId>Request` | SCH2403 when copied from a `$ref` beside parameters |
| an `application/x-ndjson` request body | a streamed request | |
| any other request body | nothing | SCH2405 |
| a `200`, `201`, `202`, or `204` response | the success response and its code | SCH2405 for a second one |
| any other `2xx` response | a `200` | SCH2403 |
| a `1xx` or `3xx` response | nothing | SCH2405 |
| a response body that is not a model or union | `<OpId>Response` with `items` | SCH2403 |
| a response with headers | a model named by its `description`, unless that is a reason phrase, else `<OpId>Response` | |
| a `text/event-stream` response | a streamed response | |
| a response header | an `@openapi(header)` field | SCH2403 when copied from a `$ref` body |
| a `4xx`, `5xx`, or `default` response | an `errors` entry, on the service when every one of its two or more operations shares it | |
| a `default` the type cannot hold | nothing | SCH2405 |
| an integer, number, or boolean enum | its base type | SCH2404 |
| a union member that is null | the member without its null | SCH2403 |
| a pattern on a format scalar, other than the target's own | nothing | SCH2405 |
| a model's `oneOf` or `anyOf` beside `properties` | nothing | SCH2405 |
| a request body that is not a model or union | `<OpId>Request` with `items` | SCH2403 |
| a query parameter on a verb that sends a body | a body field | SCH2403 |
| a body on `get`, a header that is ignored or not a scalar, an operation with a bad verb or path | nothing | SCH2405 |
| a scope set that differs between requirements | the first scheme's | SCH2403 |
| scopes of an `oauth2` scheme other than those its requirements name, or described | nothing | SCH2405 |
| a security scheme | an `@openapi` key on the schema line | SCH2405 for an implicit or password flow, or a second scheme of a kind |
| a security requirement | `auth` and `scopes` on the schema line, service, or operation | SCH2405 for one that combines schemes |
| `info.version`, the first server, `info.description` | `@openapi(version)`, `@openapi(server)`, the schema's doc | SCH2405 for a later server |
| `info.title` | nothing | SCH2405 when it is not the schema name |
| a path item `$ref` | the path's operations, read where it points | SCH2405 when it names no path item |
| `webhooks`, and the `externalDocs` of the document or a tag | nothing | SCH2405 |
| text the source cannot carry, such as a control character in a description | nothing; the import writes no file | SCH2401 |
