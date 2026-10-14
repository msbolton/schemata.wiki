A `service` names a set of operations, each a call that takes a request and returns a response,
both of them models or unions the schema declares. A service is written at the top level of a
file, beside the declarations, never inside a model. It is not a type, so no field can hold one
(SCH1006), but it shares its schema's type names: a service may not take the name of a
declaration or of another service in the same schema (SCH1004). Two targets read services: the
openapi target writes an OpenAPI document for them, and the Protobuf target writes each one as a
gRPC `service` in its schema's `.proto` file. The Postgres, XSD, and JSON Schema targets write
the same output with or without them.

```schemata
/// Orders and their lines.
schema shop.orders

model OrderId { #1 id uuid { id } }

model ListOrders { #1 status Status?  #2 limit int32 { id, min 1, max 200 } = 50 }

model PlaceOrder { #1 customer_id uuid { id }  #2 lines Order.Line[] { minItems 1 } }

model Order {
  #1 id     uuid           { id }
  #2 status Status
  #3 lines  Line[]
  #4 total  decimal(12, 2)

  model Line { #1 sku string { max 64 }  #2 quantity int32 { min 1 } }
}

enum Status { #1 pending #2 paid #3 shipped #4 cancelled }

model Chunk { #1 bytes bytes { id } }

model Receipt { #1 count int64 { id } }

/// Place and read orders.
service Orders {
  /// Fetch one order.
  #1 get(OrderId): Order  get "/orders/{id}"
  /// Orders matching a filter, newest first.
  #2 list(ListOrders): stream Order  get "/orders"
  #3 place(PlaceOrder): Order  post "/orders"
  #4 cancel(OrderId)  delete "/orders/{id}"
  #5 upload(stream Chunk): Receipt
  reserved #6, "archive"
}
```

## Operations

An operation is written `#n name(Request): Response`, optionally followed by a binding and by an
`errors` clause ([Success codes and errors](#success-codes-and-errors)). Its name is lower_snake
and unique within its service (SCH1005). Either payload may be left out: `cancel`
above returns nothing, and `ping(): Pong` would take nothing. A payload names a model or a union,
directly or through an alias, and may come from another schema, as a field's type can. It may
not be nullable, a scalar, an enum, or a collection (SCH1047); wrap such a value in a model. A
payload is the whole model even when the model has a key: a request or a response is the document
itself, where a field typed as a keyed model holds only the key ([Models](Declarations#models)).

Operations take ordinals and `reserved` exactly as a model's fields do
([Reserved](Declarations#reserved) and [Ordinals](Declarations#ordinals)): every operation of a
service carries an ordinal or none does (SCH1013), `--strict` reports implicit ones, and `reserved`
keeps an ordinal or a name from coming back (SCH1020). `diff` matches operations by ordinal, so
number them. A doc comment and `@deprecated` apply to a service and to each operation.

```schemata error SCH1047
schema shop.orders

model Order { #1 id uuid { id } }

service Orders {
  #1 get(uuid): Order
}
```

## Bindings

A binding gives an operation its HTTP verb and path: `get "/orders/{id}"`. The verb is one of
`get`, `post`, `put`, `patch`, `delete`, `head`, and `options` (SCH0006). The path starts with
`/`, ends with one only when it is `/` itself, and is made of segments of letters, digits, `.`,
`_`, `~`, and `-`, or of parameters written `{name}` in lower_snake (SCH0007).

Each `{name}` binds the request model's field of that name. The field must exist, must be a
scalar or an enum, and must not be nullable, since a path segment is always present; a path names
each parameter once, and only a model request can bind one, not a union (SCH1048). A verb and a
path belong to one operation in a schema, across all of its services, and paths that differ only
in their parameters' names, such as `/orders/{id}` and `/orders/{order_id}`, are one path
(SCH1048). OpenAPI holds such paths as one under every verb, so the target applies the same
path-template rule across verbs (SCH2602), stated in [The OpenAPI document](#the-openapi-document).

The request's other fields go where the verb puts them:

| Verb | A field the path binds | Every other field |
|---|---|---|
| `get`, `delete`, `head`, `options` | a path parameter | a query parameter; it must be a scalar, an enum, or a list of either (SCH2601), and a union request, having no fields to spread, cannot use these verbs (SCH2601) |
| `post`, `put`, `patch` | a path parameter | the request body: the whole model when the path binds nothing, an object of the remaining fields when it binds some, and no body when it binds them all; a union request is always the whole body |

An operation without a binding is `post /<tag>/<operation>`, where the tag is the service's name or
its `@openapi(name)`, and its request is the body: `upload` above is `post /Orders/upload`.

```schemata error SCH1048
schema shop.orders

model OrderId { #1 id uuid { id } }

service Orders {
  #1 get(OrderId): OrderId  get "/orders/{order}"
}
```

```schemata error SCH1048
schema shop.orders

model OrderId { #1 id uuid { id } }

service Orders {
  #1 get(OrderId): OrderId  get "/orders/{id}"
  #2 fetch(OrderId): OrderId  get "/orders/{id}"
}
```

## Streams

`stream` before a payload makes it a sequence of values instead of one. A streamed response is
server-sent events, `text/event-stream`, one value per event; a streamed request is
newline-delimited JSON, `application/x-ndjson`, one value per line. A streamed request is always a
body, so it binds no path parameters and needs `post`, `put`, or `patch` (SCH1048).

```schemata error SCH1048
schema shop.uploads

model Chunk { #1 bytes bytes { id } }

service Uploads {
  #1 upload(stream Chunk): Chunk  get "/uploads"
}
```

## The OpenAPI document

The openapi target writes one OpenAPI 3.1 document for each schema that declares a service, at
the schema's path with `.openapi.json` (`shop/orders.openapi.json`). Its `info.title` is the
schema name, `info.description` the schema's doc comment, and `info.version` the schema's
`@openapi(version)`, or `1.0.0`; `@openapi(server)` gives `servers` its one entry.

Each service is a tag, named by the service or its `@openapi(name)`, described by the service's doc
comment. Each operation sits under its path and verb, the paths in the order their first operation
is declared. Its `operationId` is `<tag>_<operation>` (`Orders_get`) unless the operation sets
`@openapi(name)`. A tag or an `operationId` holds only letters, digits, `_`, `.`, and `-`
(SCH2603); two services with one tag, two operations with one `operationId`, an operation without
a binding whose derived verb and path another operation binds, or two operations whose paths differ
only in their parameters' names, whatever their verbs, are an error (SCH2602), since OpenAPI holds
such paths as one. Two bindings of one verb and path, parameter names aside, are already refused
(SCH1048). The first paragraph of an operation's doc comment is its `summary` and the rest its
`description`. `@deprecated` on an operation, or on its service, marks the operation
`deprecated: true`; on a service, the tag's description also says `Deprecated.`

A parameter is named by its field, or by the field's `@openapi(name)` (below), carries the
field's doc comment and `@deprecated`, and takes the field's schema: its type, refinements, and
default. `@jsonschema(name)` renames a property, never a parameter (SCH2604, unless the field
also sets a valid `@openapi(name)`). A path parameter is always `required`, and its field is never
nullable (SCH1048); a query parameter is `required` unless its field is nullable or has a
default, and is written `style: form` with `explode: true`, so a list repeats the parameter. A
nullable field is an optional parameter with the plain schema, a `$ref` or `type: T` with no
`{"type": "null"}`, since a query string has no null; a request or response body keeps the
nullable shape.

A response is `200`, with the response's schema as `application/json`, or as `text/event-stream`
when it is streamed; an operation without a response answers `204`. A binding can name another
code, and an `errors` clause adds error responses
([Success codes and errors](#success-codes-and-errors)). Every model, enum, and union
an operation reaches is a component under `#/components/schemas`, keyed `<schema>.<Name>`
(`shop.orders.Order`, `shop.orders.Order.Line`) and lowered exactly as the JSON Schema target
lowers it. A model's nested declarations are components beside it even when no operation reaches
them, since a model lowers together with its nested declarations. A request model whose fields
become parameters or a partial body, as `OrderId`'s and `ListOrders`'s do above, is not a component
itself; only the types its fields name are.

`get` and `cancel` above share a path; in `shop/orders.openapi.json` they become:

```json
    "/orders/{id}": {
      "get": {
        "operationId": "Orders_get",
        "tags": [
          "Orders"
        ],
        "summary": "Fetch one order.",
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "pattern": "^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
            }
          }
        ],
        "responses": {
          "200": {
            "description": "Order",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/shop.orders.Order"
                }
              }
            }
          }
        }
      },
      "delete": {
        "operationId": "Orders_cancel",
        "tags": [
          "Orders"
        ],
        "parameters": [
          {
            "name": "id",
            "in": "path",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "pattern": "^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
            }
          }
        ],
        "responses": {
          "204": {
            "description": "No content"
          }
        }
      }
```

The three `@openapi` keys, together:

```schemata
schema shop.orders @openapi(version: "2.1.0", server: "https://api.example.com/v2")

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

@openapi(name: "orders")
service Orders {
  @openapi(name: "getOrder") #1 get(OrderId): Order  get "/orders/{id}"
  #2 ping(): Order
}
```

The document's version is `2.1.0` and its server `https://api.example.com/v2`; the tag is
`orders`, `get`'s `operationId` is `getOrder`, and `ping` is `post /orders/ping` with
`operationId` `orders_ping`.

`@openapi(name: "…")` on a field names the path or query parameter it becomes, and a path
parameter's `{…}` segment with it, so a parameter keeps a wire name that is not lower_snake; the
binding still names the field:

```schemata
schema shop.orders

model OrderLine { #1 order_id uuid { id } @openapi(name: "orderId")  #2 line_no int32 }

model ListOrders { #1 cursor string { id }  #2 page_size int32? @openapi(name: "pageSize") }

model Order { #1 id uuid { id } }

service Orders {
  #1 line(OrderLine): Order  get "/orders/{order_id}/lines/{line_no}"
  #2 list(ListOrders): Order  get "/orders"
}
```

`line` is `get /orders/{orderId}/lines/{line_no}` with the path parameters `orderId` and
`line_no`, and `list` takes the query parameters `cursor` and `pageSize`. A parameter name is not
empty and holds no whitespace, no control character, and none of `{ } / ? # & = %` (SCH2603). Two
parameters of one operation in one place with one name are an error (SCH2602), and so is
`@openapi(name)` beside `@openapi(header)`, since a header is named by its `@openapi(header)`
alone (SCH2605). On a field that is not a path or query parameter, `@openapi(name)` changes
nothing.

## Success codes and errors

A binding may end with the operation's success code, one space after the path:
`post "/orders" 201`. The code is `200`, `201`, `202`, or `204`. Without one, an operation with a
response answers `200` and one without answers `204`, as before. A `204` on an operation with a
response is an error, and so is a code other than those four (SCH1055). The code is part of the
binding, so an operation without a binding has none to write.

An `errors { … }` clause lists the operation's error responses: each a code from `400` to `599`, or
`default` for any other, optionally followed by its body. A body names a model or a union, directly
or through an alias, from this schema or another, under the rule of a payload: it may not be
nullable, a scalar, an enum, or a collection (SCH1055). Written as a member of a service, the clause
applies to every operation of the service. Written at the end of an operation, after its binding
when it has one, it adds codes to the service's and replaces the service's body for a code both
list. A clause belongs to an operation only when it opens on the line where the operation's
signature or binding ends; a clause that opens on a later line is the service's. A code listed twice
in one clause, a code outside its range, and a service with two clauses are errors (SCH1055); a code
that is neither a number nor `default` is a syntax error (SCH0010), as is an `errors` without its
braces (SCH0001), and a code too large for 32 bits is SCH0003. `errors` and `default` are clauses'
words only there: a field, an operation, or a model may still be named either. Inside a clause
`default` reads as the code, so a type named `default` cannot be an error body.

The OpenAPI document writes each code as a response after the success response, in ascending order
with `default` last. A body is `application/json` with a `$ref` to its component, or with the
object of its other fields when the body model has header fields (below), and the response's
description is the body's name, as the success response's is. A code without a body is a response
with a description only, the code's reason phrase: `Not Found` for `404`, and `Error` for
`default`. An error body is a component like every type an operation reaches. No other target
writes a success code or an error response: gRPC has no typed error bodies, and the other targets
read no services.

```schemata
schema shop.orders

model Problem { #1 instance string { id }  #2 title string  #3 status int32 }

model Conflict { #1 order_id uuid { id }  #2 reason string }

model OrderId { #1 id uuid { id } }

model PlaceOrder { #1 customer_id uuid { id }  #2 sku string }

model Order { #1 id uuid { id }  #2 sku string }

service Orders {
  errors { 400 Problem  409 Problem  default Problem }
  #1 get(OrderId): Order  get "/orders/{id}"  errors { 404 Problem }
  #2 place(PlaceOrder): Order  post "/orders" 201  errors { 409 Conflict }
  #3 cancel(OrderId)  delete "/orders/{id}"  errors { 404 Problem  503 }
}
```

`get` answers `200`, `400`, `404`, `409`, and `default`; `place` answers `201`, and its `409` is a
`Conflict`; `cancel` answers `204` and its own `404` and `503`:

```json
        "responses": {
          "204": {
            "description": "No content"
          },
          "400": {
            "description": "Problem",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/shop.orders.Problem"
                }
              }
            }
          },
          "404": {
            "description": "Problem",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/shop.orders.Problem"
                }
              }
            }
          },
          "409": {
            "description": "Problem",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/shop.orders.Problem"
                }
              }
            }
          },
          "503": {
            "description": "Service Unavailable"
          },
          "default": {
            "description": "Problem",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/shop.orders.Problem"
                }
              }
            }
          }
        }
```

```schemata error SCH1055
schema shop.orders

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

service Orders {
  #1 get(OrderId): Order  get "/orders/{id}" 204
}
```

```schemata error SCH0010
schema shop.orders

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

service Orders {
  #1 get(OrderId): Order  get "/orders/{id}"  errors { 404 Order  others Order }
}
```

## Headers

`@openapi(header: "Name")` on a field of a model moves the field into the HTTP header `Name`
wherever the model is an operation's request, response, or error body.

On a request the field is a parameter `in: header`, `required` unless the field is nullable or has
a default, and it is never a query parameter or part of the body. A request model with a header
field is a partial request, as one whose fields the path binds is: its body is an object of its
other fields, and the model is not a component itself.

On a response or an error body the field is an entry of that response's `headers`, with the
field's schema and doc comment, `required` by the same rule, and the body is an object of the
other fields. A model whose fields are all headers answers with headers and no body.

Anywhere else the attribute changes nothing and the field is an ordinary field: as another model's
field, as a union member, in the model's own component when an operation reaches the model as a
plain type, and on every other target.

```schemata
schema shop.orders

model Order { #1 id uuid { id }  #2 sku string { max 64 } }

/// Places one order, however often the request is retried.
model PlaceOrder {
  #1 idempotency_key uuid   { id } @openapi(header: "Idempotency-Key")
  #2 sku             string { max 64 }
}

/// The order placed.
model Placed {
  /// The URL of the new order.
  #1 location string { id, max 2048 } @openapi(header: "Location")
  #2 order    Order
}

service Orders {
  #1 place(PlaceOrder): Placed  post "/orders" 201
}
```

`place` sends its key as a header and `sku` as its body, and answers with `Location` and an
object holding `order_id`, the key of `Order`:

```json
        "parameters": [
          {
            "name": "Idempotency-Key",
            "in": "header",
            "required": true,
            "schema": {
              "type": "string",
              "format": "uuid",
              "pattern": "^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$"
            }
          }
        ],
        "requestBody": {
          "required": true,
          "content": {
            "application/json": {
              "schema": {
                "description": "Places one order, however often the request is retried.",
                "type": "object",
                "properties": {
                  "sku": {
                    "type": "string",
                    "maxLength": 64
                  }
                },
                "required": [
                  "sku"
                ],
                "additionalProperties": false
              }
            }
          }
        },
        "responses": {
          "201": {
            "description": "Placed",
            "headers": {
              "Location": {
                "description": "The URL of the new order.",
                "required": true,
                "schema": {
                  "type": "string",
                  "maxLength": 2048
                }
              }
            },
```

A header field is a scalar or an enum, not a list, a map, a model, or a union. Its name is an HTTP
token, made of letters, digits, and ``!#$%&'*+-.^_`|~``, and two header fields of one model may not
share a name, ignoring case. `Accept`, `Content-Type`, and `Authorization` are refused, since
OpenAPI ignores them as header parameters; a security scheme sends `Authorization` (below). Each
of these is SCH2605, at the field's name, since an attribute carries no position of its own for
each key. A cookie is not a header field: an API key in a cookie is a
security scheme.

```schemata error SCH2605
schema shop.orders

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id }  #2 kind string @openapi(header: "Content-Type") }

service Orders {
  #1 get(OrderId): Order  get "/orders/{id}"
}
```

## Security

A schema's security schemes are `@openapi` keys of its `schema` line, at most one of each kind.
Each is written under its key's name in `components.securitySchemes`, `oauth2` for the two OAuth
keys, in the order of this table:

| Key | Scheme |
|---|---|
| `bearer`, or `bearer: "JWT"` | `type: http`, `scheme: bearer`, the value as `bearerFormat` |
| `basic` | `type: http`, `scheme: basic` |
| `api_key: "<in> <name>"` | `type: apiKey`, sent in a `header`, the `query`, or a `cookie` under that name: `"header X-API-Key"` |
| `oauth2_token_url: "…"` | `type: oauth2` with a `clientCredentials` flow; with `oauth2_authorization_url: "…"` as well, an `authorizationCode` flow with both URLs instead |
| `openid: "…"` | `type: openIdConnect` with that discovery URL |

The implicit and password flows of OAuth 2.0 are deprecated by OAuth 2.1, and are not offered.

`@openapi(auth: …)` names the scheme an operation requires. It goes on the schema line, a service,
or an operation, and the nearest wins: `auth: bearer` requires that scheme, `auth: (bearer,
api_key)` accepts either, and `auth: none` requires nothing. `@openapi(scopes: "a:read b:write")`,
one string of names separated by spaces since a scope name often holds a `:`, gives the scopes an
`oauth2` or `openid` scheme of the requirement needs. Scopes are inherited together with the `auth`
they belong to, so a nearer level that writes `auth` without `scopes` requires that scheme with no
scopes: a service's `@openapi(scopes: "orders:read")` and an operation's `@openapi(auth: oauth2)`
give that operation `security: [{"oauth2": []}]`. A level that writes `scopes` but no `auth` keeps
the inherited schemes and replaces their scopes. An `oauth2` scheme's `scopes` map holds every scope
any requirement names, sorted, each with an empty description.

The schema line's `auth` is the document's top-level `security`. OpenAPI has no security for a tag,
so a service's or an operation's requirement is written as each operation's own `security`, and
only where it differs from the document's; `auth: none` there writes `security: []`. An operation
with no `auth` in effect writes no `security`. A scheme may be declared and never required.

```schemata
schema shop.orders @openapi(bearer: "JWT", api_key: "header X-API-Key", auth: bearer)

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

model Health { #1 status string { id } }

service Orders {
  #1 get(OrderId): Order  get "/orders/{id}"
  @openapi(auth: (bearer, api_key))
  #2 lookup(OrderId): Order  get "/lookup/{id}"
  @openapi(auth: none)
  #3 health(): Health  get "/health"
}
```

The document requires `bearer`. `get` writes no `security` of its own, `lookup` writes
`[{"bearer": []}, {"api_key": []}]`, and `health` writes `[]`. The two schemes become:

```json
    "securitySchemes": {
      "bearer": {
        "type": "http",
        "scheme": "bearer",
        "bearerFormat": "JWT"
      },
      "api_key": {
        "type": "apiKey",
        "name": "X-API-Key",
        "in": "header"
      }
    }
```

An OAuth 2.0 scheme with scopes per service and per operation:

```schemata
schema shop.admin @openapi(oauth2_token_url: "https://id.example.com/token", oauth2_authorization_url: "https://id.example.com/authorize", auth: oauth2)

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

@openapi(scopes: "orders:read")
service Admin {
  #1 get(OrderId): Order  get "/admin/orders/{id}"
  @openapi(scopes: "orders:read orders:write")
  #2 cancel(OrderId)  delete "/admin/orders/{id}"
}
```

The document requires `oauth2` with no scopes, so both operations write their own `security`:
`get`'s is `[{"oauth2": ["orders:read"]}]`. The scheme is:

```json
      "oauth2": {
        "type": "oauth2",
        "flows": {
          "authorizationCode": {
            "authorizationUrl": "https://id.example.com/authorize",
            "tokenUrl": "https://id.example.com/token",
            "scopes": {
              "orders:read": "",
              "orders:write": ""
            }
          }
        }
      }
```

An `auth` that names a scheme the schema does not declare, `none` together with a scheme, `scopes`
where the requirement in effect has no `oauth2` or `openid` scheme, an `api_key` that is not one of
`header`, `query`, or `cookie` followed by a name, an `oauth2_authorization_url` without an
`oauth2_token_url`, and a URL that is not absolute `http` or `https` are errors (SCH2606), each at
the schema line, service, or operation that writes the key, since an attribute carries no position
of its own for each key. A requirement that every one of several schemes be presented at once, and a
second scheme of one kind, cannot be written. Every other target ignores these keys, as it ignores
bindings.

```schemata error SCH2606
schema shop.orders @openapi(bearer, auth: basic)

model OrderId { #1 id uuid { id } }

model Order { #1 id uuid { id } }

service Orders {
  #1 get(OrderId): Order  get "/orders/{id}"
}
```

## Protobuf

The Protobuf target writes each service as a gRPC `service` at the end of its schema's `.proto`
file, after the messages and enums, in the order the services are declared, with one `rpc` per
operation in the order the operations are written.

A service is named by its own name, or by its `@proto(name)`. It shares the package's names with
the messages and enums, so a service and a message or enum of one proto name are an error
(SCH2004). An rpc is named by the UpperCamel form of its operation's name, `list_orders` becoming
`ListOrders`, or by the operation's `@proto(name)`; two rpcs of one name in a service are an error
too (SCH2004). An override that is not a valid Protobuf identifier is SCH2007.

A request or a response is written the way a field of that type would be: the message's name as it
stands in the file, `Order` or `Order.Line`, or `.shop.catalog.Money` with an `import` of its file
when it comes from another schema. Under the schema layout a type from another schema of the same
cycle shares the file and is written by its name with no import. Under the type layout a service
is a file of its own in its schema's package, so it imports the file of every type it names, and a
type in another package, one of a schema of the same cycle included, is written by its full name,
as `.cyc.beta.Customer`. protoc looks an rpc's types up from inside the service, where the
service's rpc names are names too, so a message that is named like one of them, or whose path
begins with one, is written from the package instead: `order(Order.Line)` becomes
`rpc Order(.shop.orders.Order.Line)`, and a message `Order` under an rpc `Order` becomes
`.shop.orders.Order`. A union is the message the union lowers to, and an alias the type it stands
for. `stream` carries over as it is. An operation without a request or a response takes
`.google.protobuf.Empty` in its place, and the file imports `google/protobuf/empty.proto`.

The `Orders` service at the start of this page becomes, at the end of `shop/orders.proto`:

```proto
// Place and read orders.
service Orders {
  // Fetch one order.
  rpc Get(OrderId) returns (Order);  // schemata: get "/orders/{id}"
  // Orders matching a filter, newest first.
  rpc List(ListOrders) returns (stream Order);  // schemata: get "/orders"
  rpc Place(PlaceOrder) returns (Order);  // schemata: post "/orders"
  rpc Cancel(OrderId) returns (.google.protobuf.Empty);  // schemata: delete "/orders/{id}"
  rpc Upload(stream Chunk) returns (Receipt);
  // schemata: reserved #6, "archive"
}
```

What gRPC has no place for rides in a `// schemata:` note, the same comment that carries a field's
refinements, so `import --from proto` can read it back ([Importing](Importing)):

| Schemata | Protobuf |
|---|---|
| a service | `service`, named by its name or its `@proto(name)` |
| an operation | `rpc`, named by the UpperCamel form of its name or by its `@proto(name)` |
| a request or a response | the message, `stream` included |
| no request, or no response | `.google.protobuf.Empty`, and its import |
| a doc comment | a `//` comment above the service or the rpc |
| `@deprecated` | `option deprecated = true;` inside the service, or in a body the rpc then takes |
| a binding | a note after the rpc: `// schemata: get "/orders/{id}"` |
| an ordinal | a note after the rpc, `// schemata: #5`, unless the ordinal is both the rpc's position in the service, counting from 1, and one more than the ordinal before it |
| `reserved` | a note line after the last rpc: `// schemata: reserved #6, "archive"` |
| a success code, an `errors` clause, and the `@openapi` keys | nothing |

An rpc with both an ordinal and a binding takes one note, the ordinal first, the two separated by
`; `. Every one of those carriers, in one schema:

```schemata
/// Orders served as a gRPC API under a pinned package.
schema corpus.grpc @proto(package: "shop.v1")

model OrderId { #1 id int64 { id } }

model Order { #1 id int64 { id }  #2 note string }

model Summary { #1 count int64 { id } }

model Chunk { #1 seq int64 { id }  #2 data bytes }

/// Read and feed orders.
@proto(name: "OrderApi")
service Orders {
  /// Fetch one order.
  @proto(name: "Fetch") #1 get(OrderId): Order  get "/orders/{id}"
  #2 watch(): stream Summary  get "/summary"
  /// Feed order data; replaced by a batch import.
  @deprecated #5 upload(stream Chunk)  post "/chunks"
  reserved #3..#4, "old"
}
```

gives, in `corpus/grpc.proto`:

```proto
// Read and feed orders.
service OrderApi {
  // Fetch one order.
  rpc Fetch(OrderId) returns (Order);  // schemata: get "/orders/{id}"
  rpc Watch(.google.protobuf.Empty) returns (stream Summary);  // schemata: get "/summary"
  // Feed order data; replaced by a batch import.
  rpc Upload(stream Chunk) returns (.google.protobuf.Empty) {  // schemata: #5; post "/chunks"
    option deprecated = true;
  }
  // schemata: reserved #3..#4, "old"
}
```

`upload` is the third rpc but `#5`, so its note says so; `get` and `watch` sit at their ordinals
and need none.

## Evolving and formatting

`schemata diff` compares services too, a service by its qualified name and an operation by its
ordinal. The openapi and proto rulebooks judge a change to a service; [Evolving a
schema](Evolving-a-Schema) lists their verdicts.

`fmt` writes a service in braces, one operation per line, with two spaces before the binding and
one before a success code. A short `errors` clause written on one line stays on its operation's
line, two spaces after what comes before it and two between its entries, as in
`errors { 404 Problem  503 }`; a service's clause is a line of its own. A clause written over
several lines, or holding a comment, stays one code per line even when it would fit on one, its
`{` still on the line the clause opens on. When an operation's line would pass 100 columns, the
binding moves to the next line, one level deeper, and a clause that does not fit in 100 columns is
written one code per line. A service with no members and no comments inside its braces is
`service S {}`.
