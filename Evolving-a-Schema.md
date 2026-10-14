    schemata diff    [--target proto,sql,xsd,jsonschema,openapi] [--proto-layout schema|type] [--strict] [--format human|json] [--color auto|always|never] [--config FILE|--no-config] OLD NEW

`diff OLD NEW` compares two versions of a schema set — each a file or a directory, loaded the same
way `compile` loads one — and judges every change against each target's compatibility rulebook:
whether data produced under OLD stays valid, or readable, under NEW, on that target, and for the
openapi target whether a client generated from OLD's document still makes the same calls. `--target`
restricts which rulebooks judge (default all five); `--strict` promotes every note to a breaking
change. Exit codes match `compile` and `check`: `0` when no selected verdict is a note or a break
(including when there are no changes at all, printed as `no changes`), `2` when there is a note and
no break, `1` when any break. `--format json` prints one document on stdout, for CI; a human report
goes to stderr, the same as `check`. When a side does not parse or analyze cleanly, `diff` reports
`SCH2503` for that side instead of comparing anything; it does the same when the two sides share no
schema at all, since that is two unrelated schema sets rather than two versions of one. A side in
the 1.x syntax is one of those: upgrade both sides before comparing them.

`diff`, like `migrate`, applies one `schemata.toml` to both sides: the file found from the working
directory or named by `--config`, not one beside either tree. The attributes it adds are the same
on OLD and NEW, so they are no change ([Project configuration](Project-Configuration)).

`--proto-layout schema|type` names the Protobuf layout whose packages the proto rulebook reads
method paths under, as `compile` would write them; without it `diff` takes `proto_layout` from the
file, else `schema`. As for `compile`, it is a usage error when `--target` leaves `proto` out.
`migrate` reads the file's `proto_layout` too, so both commands expand the `[proto]` keys of
[Project configuration](Project-Configuration) as `compile` does; it takes no flag, since its SQL
rules read no package.

## Identity

- A schema or declaration matches its counterpart by qualified name. An inline shape or enum
  matches by its hoisted name (`OrderShipping`), so renaming the field renames the type too,
  unless `@name` pins it.
- A field, enum value, or union member matches by ordinal within its declaration — ordinals are the
  stable identity, the same as [Ordinals](Declarations#ordinals) describes. An ordinal left implicit
  matches by position instead, so reordering a field, value, or member without numbering it reads as
  a rename and a type change; number a schema (`check --strict` reports every implicit ordinal)
  before relying on `diff`. When a compared declaration still carries an implicit ordinal on either
  side, the report's trailer says so (`note: 2 declarations have implicit ordinals; run check
  --strict`).
- A field, value, or member that keeps its name but moves to a new ordinal is a removal of the old
  ordinal and an addition of the new one, on every target — even Postgres, XSD, and JSON Schema,
  which never emit ordinals and so judge the move by those two changes, not as a rename. Keep an
  ordinal once published.
- A rename is a change of name under the same ordinal. The name a target actually writes (its
  "emitted name") follows that target's own override (`@proto(name)`, `@sql(column | table |
  schema)`, `@xsd(name)`, or `@jsonschema(name)`), so a rename pinned by an override is compatible
  on that target alone, and a changed override is itself a rename on that target alone, even when
  the declared name did not move.
- A field that turns from stored into a back-reference, or back, under the same ordinal, name,
  and type is removed or added: a back-reference stores nothing.
- A service matches by qualified name and an operation by ordinal within its service, the same way;
  then the operations left unmatched on both sides match by name, so an operation renumbered under
  its own name is moved, not removed and added, since neither an rpc's method path nor an
  `operationId` carries the ordinal. Fields, enum values, and union members never match by name.
  On openapi, a service's emitted name is its tag and an operation's is its `operationId`, each
  after `@openapi(name)`; on proto, they are the service's and the rpc's names, each after
  `@proto(name)`.

## Verdicts

Every change is judged `compatible`, a note, or breaking, independently per target. Compatible means
data produced under OLD stays valid, or readable, under NEW on that target. A note is still
compatible but carries a caveat, printed as a warning (`SCH2502`); breaking is printed as an error
(`SCH2501`). The table below is each target's rulebook; "emitted name" is after the target's own
override, so a pinned rename is a doc-level change only.

| Change | Protobuf | Postgres | XSD | JSON Schema |
|---|---|---|---|---|
| Field added, nullable or defaulted | compatible | compatible | compatible | compatible |
| Field added, required (non-null, no default) | compatible | breaking | breaking | breaking |
| Field removed (any) | compatible on the wire; note when the ordinal or name is not reserved in NEW | breaking (data loss) | breaking (old instances carry an unknown element) | breaking on a closed model; compatible under `@@jsonschema(open)` |
| Field renamed, emitted name changes | compatible; note (the JSON mapping uses names) | breaking | breaking | breaking |
| Field renamed, emitted name pinned | compatible | compatible | compatible | compatible |
| Scalar type changed | compatible for `int32`↔`int64`, `string`→`bytes`, enum↔`int32`; note for `bytes`→`string` (old values must be valid UTF-8); breaking otherwise | compatible for `int32`→`int64`, `float32`→`float64`, a wider `string { max }`, `decimal` to a wider precision at the same scale; breaking otherwise | compatible when every OLD value is valid for NEW (`int32`→`int64`, a wider length or range); breaking otherwise | as XSD, on the JSON forms (`decimal` scale change breaks the pattern) |
| Scalar ↔ model, list, map, or union; model ↔ union; key type of a map | breaking | breaking | breaking | breaking |
| Nullable → non-null, no default | compatible; note | breaking | breaking | breaking |
| Nullable → non-null, with default | compatible; note (default not carried) | breaking (existing NULL rows) | compatible (the element keeps `minOccurs = 0`) | breaking (old documents may carry `null`) |
| Non-null → nullable | compatible | compatible | compatible | compatible |
| Refinement tightened (`max` lower, `min` higher, `match` changed, `minItems` or `maxItems` tightened) | note (not carried) | breaking | breaking | breaking |
| Refinement loosened | compatible | compatible | compatible | compatible |
| Default added or changed | note (not carried) | compatible | note (applied to empty elements only) | compatible |
| Default removed from a non-null field | note | breaking (inserts omitting the column fail) | breaking (the element becomes `minOccurs = 1`, or the attribute `required`) | breaking (`required`) |
| Enum value added | compatible | compatible | compatible | compatible |
| Enum value removed | breaking unless reserved, then note | breaking | breaking | breaking |
| Enum value renamed, emitted name changes | compatible | breaking | breaking | breaking |
| Union member added | compatible | compatible | compatible | compatible |
| Union member removed or type changed, including `{ embed }` added or removed on a member whose model has a key (the member becomes the model or its key) | breaking | breaking | breaking | breaking |
| `{ embed }` added or removed on a union member whose model has no key | compatible | compatible | compatible | compatible |
| Declaration removed | note | breaking when it had a table | breaking when it had a root element, else note | breaking (every def is addressable) |
| Declaration added | compatible | compatible | compatible | compatible |
| Declaration kind changed | breaking | breaking | breaking | breaking |
| Schema removed | as its declarations removed one by one: note | breaking when any had a table | breaking when any had a root element, else note | breaking when it had declarations |
| `@xsd(name)` / `@jsonschema(name)` changed on a declaration | compatible | compatible | breaking when the model had a root element, else note / compatible | compatible / breaking (the `$defs` key changes) |
| `{ id }` or `@@id` added, removed, or moved, or a key made composite, on a model nothing references | compatible | breaking | compatible | compatible |
| The same while other models reference the model by key | breaking (their reference fields change shape) | breaking | breaking (old documents carry the old key) | breaking |
| A key field renamed while other models reference its model | note (their reference fields are named after it; the JSON mapping changes) | the field's own verdict | breaking | breaking |
| A key field's type changed while other models reference its model | the field's own verdict, raised to a note when it is compatible (the references' emitted key fields change with it) | the field's own verdict | as Protobuf | as Protobuf |
| `@sql(strategy)` changed | compatible | breaking | compatible | compatible |
| `@sql(strategy: table)` added or removed on a reference to a keyed model or on a list of models, which take a table without it | compatible | compatible | compatible | compatible |
| `{ unique }` or `@@unique` added | compatible | breaking (existing duplicate rows) | compatible | compatible |
| `{ unique }` or `@@unique` removed, `{ index }` or `@@index` added or removed | compatible | compatible | compatible | compatible |
| Back-reference added or removed | compatible | compatible | compatible | compatible |
| `@relation(onDelete)` added, removed, or changed | compatible | note (existing rows are unaffected; future deletes behave differently) | compatible | compatible |
| `{ embed }` added or removed on a reference to a keyed model | breaking (the field becomes the model or its key) | as `@sql(strategy)` changed: breaking (a foreign key becomes copied columns, or back) | breaking | breaking |
| `{ embed }` added or removed on a reference to a model without a key | compatible | compatible | compatible | compatible |
| `@sql(type)` changed | compatible | breaking | compatible | compatible |
| `@proto(package)` / `@xsd(namespace)` / `@jsonschema(id)` changed | breaking / compatible / compatible | compatible | compatible / breaking / compatible | compatible / compatible / breaking |
| A language `@proto` option (`java_package`, `go_package`, …) added, removed, or changed | note (the generated code moves, the wire does not) | compatible | compatible | compatible |
| `@xsd(attribute)` added or removed on a field | compatible | compatible | breaking (an element becomes an attribute or back) | compatible |
| `@@xsd(root: false)` added to a model that had a root element | compatible | compatible | breaking (old root documents no longer validate) | compatible |
| `@@xsd(root: false)` removed | compatible | compatible | compatible | compatible |
| `@@jsonschema(open)` removed from a model | compatible | compatible | compatible | breaking (extra properties now rejected) |
| `@@jsonschema(open)` added | compatible | compatible | compatible | compatible |
| `reserved` added | compatible | compatible | compatible | compatible |
| `reserved` removed | note (reuse risk) | compatible | compatible | compatible |
| `@deprecated` added or removed | compatible | compatible | compatible | compatible |
| Doc changed | compatible | compatible | compatible | compatible |

`T[]` → `T?[]` is compatible everywhere; the reverse is a nullability tightening on the element.
`@@timestamps` added is two fields added, the second nullable: compatible on Protobuf, and on the
others what a required field added is, for `created_at`. A change to a model's key reaches every
model that references it by key, though those models did not change: their reference fields carry
the key, so Protobuf, XSD, and JSON Schema judge the key's change against them and name them. A
key added, removed, moved, or made composite reshapes those fields, breaking on all three; a key
field renamed renames them, a note on Protobuf, where only the JSON mapping uses names, and
breaking elsewhere; a key field retyped retypes them as it retypes itself, so its own verdict
stands, raised to a note when compatible. Fields, list elements, map values, and union members
count as references; one written `{ embed }` does not. OpenAPI counts only the referencing models
an operation of OLD reaches. Postgres already judges the copied columns as part of the key's
change.

The openapi rulebook judges a change to a model, enum, or union exactly as the JSON Schema column
says when an operation of OLD reaches that declaration, since its component is the JSON Schema
lowering; a change to any other declaration is compatible on openapi, which never writes it. The
Postgres, XSD, and JSON Schema rulebooks call every change to a service compatible, since none of
them writes one. The proto rulebook judges a service by what a gRPC client generated from OLD
calls: each rpc by its method path, `/<package>.<Service>/<Rpc>`, with the request and response
messages it was built against. The package is the one the Protobuf target writes the service under
in the layout `diff` runs with: a service of a schema in a reference cycle takes the cycle's package
under the schema layout and its own schema's under the type layout, so service `S` of `cyc.alpha`,
in a cycle with `cyc.beta`, is called `/cyc.S/…` under one and `/cyc.alpha.S/…` under the other.
A binding rides in a note beside the rpc, never in that path. The two rulebooks' own rows:

| Change | Protobuf | OpenAPI |
|---|---|---|
| Service added, operation added | compatible | compatible |
| Service removed | breaking | breaking |
| Operation removed | breaking; unless its name is `reserved` in NEW, the help suggests reserving it, so a later operation cannot take over its rpc name | breaking; unless its name is `reserved` in NEW, the help suggests reserving it, so a later operation cannot take over its default `operationId` |
| Operation renamed | breaking when its rpc name changes; compatible when `@proto(name)` keeps it | breaking when its `operationId` changes, or, without a binding, its derived URL; compatible when `@openapi(name)` keeps the `operationId` and a binding keeps the URL |
| Operation moved to another ordinal under the same name | compatible: the method path carries no ordinal; its request and response are compared as for any operation | compatible: neither the `operationId` nor the URL carries the ordinal; its request and response are compared as for any operation |
| Request or response changed, `stream` included | breaking | breaking |
| Binding added, removed, or changed | compatible | breaking when the URL moves; binding an operation to its derived URL, or unbinding one that was bound to it, is compatible |
| `@proto(name)` changed on a service or an operation | breaking when the service or rpc name it emits changes | compatible |
| `@openapi(name)` changed on a service or an operation | compatible | breaking when the tag or `operationId` it emits changes; a service's tag prefixes every `operationId` that does not set its own |
| `@openapi(name)` changed on a field | compatible | breaking when an operation of OLD takes the field as a path or query parameter and the parameter name it emits changes; compatible on any other field, on a header field, which `@openapi(header)` names, and when a valid name pins the one the parameter had |
| `@openapi(version)` or `@openapi(server)` changed | compatible | compatible |
| An operation's success status changed, as when `201` is added to a binding that answered `200` | compatible | breaking |
| An error code added to an operation, by its own clause or its service's | compatible | note: a client generated from OLD may not handle it |
| An error code removed | compatible | compatible |
| An error code's body changed, added, or removed | compatible | breaking, as a changed response is |
| A field moved into or out of a header by `@openapi(header)`, or its header renamed, other than in letter case | compatible | breaking |
| A header field added to a request, required (not nullable, no default) | compatible | breaking |
| A header field added to a request, nullable or with a default, or added to a response | compatible | compatible |
| A header field's type changed | as for any field | as a parameter's type change: the JSON Schema column's verdict for the field |
| A header field renamed, its header unchanged, on a model OLD's operations take or answer with only as a whole | as for any field | compatible: the header is named by `@openapi(header)`; a model OLD also reaches through a field, a union member, or nesting is a component, and there the rename takes the JSON Schema column's verdict |
| `@openapi(auth)` or `@openapi(scopes)` changed so an operation requires more: a requirement where it had none, a scheme of another kind, a scheme taken from an either-list, or a scope added | compatible | breaking |
| `@openapi(auth)` or `@openapi(scopes)` changed so an operation requires less: `none`, a scheme added to an either-list, or a scope removed | compatible | compatible |
| A security scheme added | compatible | compatible |
| A security scheme removed, or `@openapi(api_key)` changed to another place or name, while an operation of OLD requires the scheme | compatible | breaking |
| `@openapi(oauth2_authorization_url)` added or removed while an operation of OLD requires `oauth2`, so the flow changes | compatible | breaking |
| `@openapi(oauth2_token_url)`, `@openapi(oauth2_authorization_url)`, or `@openapi(openid)` changed from one value to another, or the format `@openapi(bearer)` names | compatible | note: a client configured with the old value must change it |
| `@deprecated` added or removed on a service or an operation | note | note |
| `reserved` changed on a service | compatible | compatible |
| Schema removed | breaking when it declared a service; else as in the table above | breaking when it declared a service, else compatible |

Error responses are compared on each operation's whole list, its service's clause merged with its
own, so a code that moves from an operation's clause to its service's, with the same body, is no
change to that operation.

`@proto(package)` moves every method path in its schema too, and under the schema layout in every
schema of its reference cycle; it is already breaking (above).

`reserved` changes how a removal reads on proto only. Removing a field is compatible on the wire
regardless, but reported as a note unless the removed ordinal and name are both still `reserved` in
NEW — reserve both to clear the note, since a reserved number or name can no longer be handed to
something else by accident. Removing an enum value is breaking unless both are reserved, and then a
note, since old senders can still send the value. That an element was `@deprecated` in OLD never
changes the verdict on a change to it, on any target; it shapes the report instead: a change to
something OLD had deprecated reads `deprecated field 'created' removed` (or renamed, retyped, and so
on) in the human report, and carries `deprecatedInOld` in the JSON one.

## Reporting

A human report groups changes under the declaration (or schema) they belong to, one line per change,
followed by a verdict per target (`proto: compatible, sql: breaking, xsd: breaking, jsonschema:
breaking`). An option, attribute, doc, or deprecation change on a member names the member first
(`field 'id': { id } removed`). Every note and break also renders as its own diagnostic, with the
rulebook's message and help and the changed side's excerpt. A trailer gives the total change count
and a `breaking`/`note` count per selected target. A JSON report holds one entry per change (`kind`,
`path`, `old`, `new`, `file`, `line`, `deprecatedInOld`, and a `verdicts` object keyed by target), a
`summary` per target, and the `exitCode`. `kind` is one of `schema.added`, `schema.removed`,
`model.added`, `model.removed`, `model.kindChanged` (these three for any declaration: a model, an
enum, a union), `field.added`, `field.removed`, `field.renamed`, `field.typeChanged`,
`field.nullabilityChanged`, `field.defaultChanged`, `field.refinementChanged`, `enumValue.added`,
`enumValue.removed`, `enumValue.renamed`, `unionMember.added`, `unionMember.removed`,
`unionMember.typeChanged`, `reserved.changed`, `service.added`, `service.removed`,
`operation.added`, `operation.removed`, `operation.renamed`, `operation.moved`,
`operation.requestChanged`, `operation.responseChanged`, `operation.bindingChanged`,
`operation.statusChanged`, `operation.errorAdded`, `operation.errorRemoved`,
`operation.errorChanged` (an error code's body), `annotation.changed` (an option or an attribute),
`deprecation.changed`, and `doc.changed`; 2.0 renamed 1.x's `namespace.*` and `declaration.*` kinds.
`old` and `new` are the values as Schemata source, so a string reads `"eu"` with its quotes and a
type `string { max 100 }`. When the sides cannot be compared (`SCH2503`), the JSON report keeps that
shape — `changes` empty, every `summary` count zero, `exitCode` 1 — and adds an `errors` array, one
`{code, message, help, file, line}` per reason.

## Worked example

From `schemata-cli/src/test/resources/evolution/rename-pinned/old/s.schemata`:
```
schema s

model Order {
  #1 id   uuid    { id }
  #9 note string? { max 500 } @sql(column: "note") @xsd(name: "note") @jsonschema(name: "note")
}
```

From `schemata-cli/src/test/resources/evolution/rename-pinned/new/s.schemata`:
```
schema s

model Order {
  #1 id      uuid    { id }
  #9 comment string? { max 500 } @sql(column: "note") @xsd(name: "note") @jsonschema(name: "note")
}
```

`schemata diff old new` reports:

```text
s.Order
  field 'note' renamed to 'comment'    proto: note, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible

1 change
proto: 0 breaking, 1 note
sql: 0 breaking, 0 notes
xsd: 0 breaking, 0 notes
jsonschema: 0 breaking, 0 notes
openapi: 0 breaking, 0 notes

warning[SCH2502] (lossy): proto: s.Order.comment: field renamed from 'note' to 'comment'; this changes the JSON mapping
 --> new/s.schemata:5:6
  |
5 |   #9 comment string? { max 500 } @sql(column: "note") @xsd(name: "note") @jsonschema(name: "note")
  |      ^^^^^^^
  = help: pin the emitted name with @proto(name: "note")

0 errors, 1 warning
```

The declared name changed, but `@sql(column)`, `@xsd(name)`, and `@jsonschema(name)` already pin
what those three targets emit, so only proto — the one target left unpinned — reads the rename as a
change, and only as a note: proto keys the wire format by ordinal, so old and new messages still
decode into each other, but the JSON mapping Protobuf derives from the field name moves. Pinning
proto too (`@proto(name: "note")`, as the warning's help says) would make every target compatible.
The pins need not predate the rename: added in the same change, each target still compares the
name the old field emitted with the name the new one emits, and both are the name `note`, so
every target reads the rename as compatible.

A service is compared the same way. The two sides of this example differ only in their services,
and NEW adds a second service, `Audit`.

From `schemata-cli/src/test/resources/evolution/services/old/orders.schemata`:
```
service Orders {
  #1 get(OrderId): Order  get "/orders/{id}"
  #2 list(Filter): stream Order  get "/orders"
  #3 place(PlaceOrder): Order  post "/orders"
  #4 cancel(OrderId)  delete "/orders/{id}"
  #5 old(OrderId): Order
}
```

From `schemata-cli/src/test/resources/evolution/services/new/orders.schemata`:
```
service Orders {
  #1 fetch(OrderId): Order  get "/orders/{id}"
  #2 list(Filter): Order  get "/orders"
  #3 place(PlaceOrder): Order  post "/orders/new"
  @deprecated #5 old(OrderId): Order
  #6 count(): Count
  reserved #4, "cancel"
}
```

`schemata diff old new` reports, shortened here to the first two of its nine diagnostics:

```text
s.Orders
  operation 'get' renamed to 'fetch'    proto: breaking, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: breaking
  operation 'list' response changed from stream Order to Order    proto: breaking, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: breaking
  operation 'place' binding changed from post /orders to post /orders/new    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: breaking
  operation 'old': marked deprecated    proto: note, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: note
  operation 'count' added    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible
  operation 'cancel' removed    proto: breaking, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: breaking
  reserved changed    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible
s.Audit
  service added    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible

8 changes
proto: 3 breaking, 1 note
sql: 0 breaking, 0 notes
xsd: 0 breaking, 0 notes
jsonschema: 0 breaking, 0 notes
openapi: 4 breaking, 1 note

error[SCH2501]: openapi: s.Orders.fetch: the operation was renamed, so its operationId changes from Orders_get to Orders_fetch
  --> new/orders.schemata:14:6
   |
14 |   #1 fetch(OrderId): Order  get "/orders/{id}"
   |      ^^^^^
   = help: pin the operationId with @openapi(name: "Orders_get")

error[SCH2501]: proto: s.Orders.fetch: the operation was renamed, so its rpc path changes from /s.Orders/Get to /s.Orders/Fetch
  --> new/orders.schemata:14:6
   |
14 |   #1 fetch(OrderId): Order  get "/orders/{id}"
   |      ^^^^^
   = help: pin the rpc name with @proto(name: "Get")

7 errors, 2 warnings
```

Both rulebooks that write a service see the changes, and judge them by what each writes. `get`'s
rename moves its `operationId`, which generated clients call by name, and its rpc's method path,
from `/s.Orders/Get` to `/s.Orders/Fetch`; `@openapi(name: "Orders_get")` and
`@proto(name: "Get")`, as the two helps say, would keep both. Dropping `list`'s `stream` breaks
both too, and `old`'s deprecation is a note on both. `place`'s new path breaks openapi only, since
the proto keeps a binding in a note and its method path stays. Reserving `cancel` quiets the help
on its removal but not the break: a client that calls it still fails.

With both pins, added in the same change as the rename, the rename is compatible everywhere. Here
OLD's `Orders` holds only `#1 get(OrderId): Order  get "/orders/{id}"`.

From `schemata-cli/src/test/resources/evolution/services-pinned/new/orders.schemata`:
```
service Orders {
  @proto(name: "Get")
  @openapi(name: "Orders_get")
  #1 fetch(OrderId): Order  get "/orders/{id}"
}
```

`schemata diff old new` reports:

```text
s.Orders
  operation 'get' renamed to 'fetch'    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible
  operation 'fetch': @proto(name) added    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible
  operation 'fetch': @openapi(name) added    proto: compatible, sql: compatible, xsd: compatible, jsonschema: compatible, openapi: compatible

3 changes
proto: 0 breaking, 0 notes
sql: 0 breaking, 0 notes
xsd: 0 breaking, 0 notes
jsonschema: 0 breaking, 0 notes
openapi: 0 breaking, 0 notes

no diagnostics
```
