`import --from proto` reads proto2, proto3, and editions files. An `import` resolves among the
inputs by its path under their roots (the directories named on the command line), then beside the
importing file, then under each root on disk, then under each `--include` directory; a file found
that way is read, but it is written only when an input uses one of its types; a file under a
directory argument is always written. An import of protoc's own files under `google/protobuf/`,
`timestamp.proto` and `descriptor.proto` alike, needs no file at all, since their types are known by
name. Files under one root that declare one package are one package to `protoc`, so they import as
one schema, the package's, with each segment lower-snaked if need be (SCH2402). A language file
option that every file declaring it gives one value becomes a `@proto` key of that schema; a key
that the files give differing values is dropped, and each file whose value differs from the first
file of the package that declares the key gets SCH2405. When two or more files of the package
declare `java_outer_classname` and each gives its own stem in UpperCamel plus `Proto`, in a file
with `java_multiple_files = true` that is named for one of its own types or services
(`order.proto` holding `Order`, with `OrderProto`), the names are the ones the type layout writes
itself, so the key reads as nothing, without a warning. A package of one file keeps its name. Two
files whose schema names coincide but
whose packages differ are an error (SCH2401).

A name resolves as it does in `protoc`: against the file itself, the files it imports directly, and
the files those re-export with `import public`. A type declared in a file that the importing file
does not import is an error (SCH2401), and its help gives the line to add, `add import "<file>" to
<file>`. An `import` that resolves nowhere is a warning (SCH2405), `import '<path>' not found;
dropped`, and the file is imported anyway; so a file's option-only dependencies, such as
`validate/validate.proto` and the `udpa` and `xds` annotations, never need to be present. If a type
then fails to resolve, its error (SCH2401) names the imports that were not found, with the help `add
its directory with --include`. The `.schemata` written has an `import` for exactly the schemas whose
declarations it uses: an import used only for its options, an `import public`, and an unused import
give no `import` line, so compiling the result under the proto target and importing it again gives
the same schema.

| Protobuf type | Schemata type | Notes |
|---|---|---|
| `double`, `float` | `float64`, `float32` | |
| `int32`, `int64`, `bool`, `string`, `bytes` | the same | |
| `sint32`, `sfixed32` | `int32` | SCH2404 |
| `sint64`, `sfixed64` | `int64` | SCH2404 |
| `uint32`, `fixed32` | `int64 { min 0, max 4294967295 }` | SCH2404 |
| `uint64`, `fixed64` | `int64 { min 0 }` | SCH2404: values above `int64`'s range are lost |
| a message or enum | that type, spelled as Schemata resolves it from the field | |
| `google.protobuf.Timestamp`, `Duration` | `instant`, `duration` | |
| a wrapper, such as `google.protobuf.StringValue` | its scalar, `?` | SCH2403: the regenerated field is `optional`, not a wrapper |
| `google.protobuf.Any` | `bytes` | SCH2404 |
| `google.protobuf.Struct`, `Value`, `ListValue`, `FieldMask`, `Empty` | `string` | SCH2404 |
| any other `google.protobuf` type, such as `Api` | `string` | SCH2404 |

A proto3 field with no label is required, `T`; an `optional` one is `T?`; a `repeated` one is `T[]`.
A proto2 `required` field is `T`, and an `optional` one `T?` unless it has a `[default]`. A
message-typed field has presence on the wire whatever its label, so Protobuf alone cannot say
whether a Schemata field of a model type was `T` or `T?`: it imports as `T`, unless a note says `T?`
(below). Field numbers become ordinals, and names that are not lower_snake are lower-snaked with
`@proto(name: "…")` restoring them; a message or enum name that is not UpperCamel gets the same
treatment, and a field named after a keyword takes a `_value` suffix. Two fields, values, or
declarations that lower to one name are an error (SCH2401). Leading comments become doc comments,
with a trailing comment on the same line added after a blank line; a comment separated from its
declaration by a blank line is not a doc and is dropped silently.

A `map<K, V>` becomes `map<K, V>`. A `string`, `int32`, or `int64` key carries over; a `sint` or
`sfixed` key becomes `int32` or `int64`, and a `uint` or `fixed` key `int64` (SCH2404). Schemata has
no `bool` map key, so a map with one is dropped, field and all (SCH2405).

An enum loses what the Protobuf target adds to it. The target writes each value as
`<UPPER_SNAKE(Enum)>_<VALUE>` after a synthesized `<UPPER_SNAKE(Enum)>_UNSPECIFIED = 0`, so the
prefix comes off (`STATUS_PENDING` in `Status` becomes `pending`) and that zero value is dropped
silently. A zero value spelled another way that means "not set", such as `UNKNOWN`, `UNSET`, or
`LEVEL_UNKNOWN`, is dropped too, reported because the regenerated enum names it
`<PREFIX>_UNSPECIFIED` (SCH2403). A value the target would spell differently, such as `RED` in
`Color`, keeps its spelling in `@proto(name: "…")`. Value numbers become ordinals, unless one is
zero or negative after the zero value is set aside: then the values are renumbered in order and
carry no ordinals (SCH2403). A Schemata enum needs a value, so when the zero value is the only one,
it stays, under a spelling the target can write beside the zero value it synthesizes (SCH2403). An
alias, a second name for a number, is dropped (SCH2405).

A message that is exactly one `oneof`, with nothing else in it and members of distinct types, is
how the Protobuf target writes a union, and imports as one, its field numbers becoming the members'
ordinals. A `oneof` not named `kind` (SCH2403), or a member field named other than the target
would name it (SCH2403), is reported, since the regenerated message will differ; a member's
`deprecated` and default are dropped (SCH2405). Any other `oneof` becomes one nullable field per
member (SCH2403): at most one of them is set, which Schemata cannot say.

`reserved` numbers and ranges become `reserved` ordinals and reserved names become reserved names,
lower-snaked when need be (SCH2403). An enum's reserved numbers below 1 are dropped (SCH2403),
since Schemata ordinals start at 1; so are the reserved numbers of an enum whose values were
renumbered, because the numbers it reserved no longer mean anything (SCH2403). A zero value named
`Unspecified`, `Unknown`, or `Unset` is dropped in any case, as the upper-case spelling is.

Options steer how code is generated and how fields are encoded, not what the data is, so most are
ignored silently: file options such as `optimize_for` and `cc_enable_arenas`, message and enum
options, `packed`, editions `features`, and custom options in parentheses, except
`(validate.rules)`, read as described under Validate rules below. The language file options
(`java_package`, `go_package` and the rest that [Attributes](Attributes) lists with `@proto`) are
read as `@proto` keys on the schema line, after `@proto(package)` and in that order;
`java_multiple_files` with a value that is not `true` or `false` is dropped (SCH2405). Another is
read: `deprecated`, on a message, enum, field, or value, becomes `@deprecated`. `json_name` is
dropped (SCH2405), since Schemata derives every JSON name itself.

The Protobuf target's `// schemata:` comments are read back; a hand-written file may use them too.
A trailing `// schemata: <type>` after a field gives the Schemata type the proto type stands for,
with its refinements and nullability, and `; default = <literal>` after it, or
`// schemata: default = <literal>` alone, the default. The note applies only when it fits the field:
a proto `string` may carry `string`, `uuid`, `decimal`, `date`, or `time`; every other scalar only
itself; a message or enum field only that type's name; a list or map element by element. A note
that does not fit, or does not read as a type, is ignored (SCH2403), and so is a default that names
no value of its enum. A note is read in the 2.0 spelling the target writes; one in the 1.x
spelling, `int64(min = 0)`, does not read as a type, so re-import a 1.x compiler's output after
compiling it again with 2.0.

```proto
message Order {
  string id = 1;  // schemata: uuid
  Payment payment = 2;  // schemata: Payment?
  int64 points = 3;  // schemata: int64 { min 0, max 4294967295 }
}
```

gives `#1 id uuid`, `#2 payment Payment?`, and `#3 points int64 { min 0, max 4294967295 }`,
with no diagnostics.

A proto2 file is read the same way, with `[default = …]` carried when Schemata can write it as a
literal (a string, a boolean, a decimal or hex or octal integer, a decimal number, or an enum value
by its imported name) and dropped otherwise (SCH2403). Groups, `extensions` ranges, and `extend`
blocks are dropped (SCH2405). An editions file (`edition = "2023"`) is read as proto3, reported
once (SCH2403): a field is `T?` only when it says `optional`, whatever its features say.
`import public` re-exports its types to the files that import it, as in `protoc`, so a type
declared behind one resolves without a note; the written file imports the schema that declares it.

Most of the above, in one file, `protos/shop/orders.proto`:

```proto
syntax = "proto3";

package shop.orders;

import "google/protobuf/timestamp.proto";
import "google/protobuf/wrappers.proto";

option java_package = "com.example.shop";

enum Status {
  STATUS_UNSPECIFIED = 0;
  STATUS_PENDING = 1;
  STATUS_PAID = 2;
}

// One checkout.
message Order {
  string id = 1;  // schemata: uuid
  Status status = 2;
  repeated Line lines = 3;
  map<string, string> labels = 4;
  google.protobuf.Timestamp placed_at = 5;
  google.protobuf.StringValue note = 6;
  optional int32 priority = 7;
  Payment payment = 8;  // schemata: Payment?
  uint32 points = 9;
  reserved 10, 12 to 14;
  reserved "coupon";

  message Line {
    string sku = 1;
    int64 quantity = 2;
  }
}

message Payment {
  oneof kind {
    Card card = 1;
    string voucher = 2;
  }
}

message Card {
  string last4 = 1;
}
```

`schemata import --from proto protos` writes `out/import/shop/orders.schemata`:

```
schema shop.orders @proto(java_package: "com.example.shop")

enum Status { #1 pending #2 paid }

/// One checkout.
model Order {
  #1 id        uuid
  #2 status    Status
  #3 lines     Line[]
  #4 labels    map<string, string>
  #5 placed_at instant
  #6 note      string?
  #7 priority  int32?
  #8 payment   Payment?
  #9 points    int64               { min 0, max 4294967295 }

  model Line { #1 sku string  #2 quantity int64 }

  reserved #10, #12..#14, "coupon"
}

union Payment = #1 Card | #2 string

model Card { #1 last4 string }
```

and reports the wrapper (SCH2403), the `uint32` (SCH2404), and the `voucher` member, which the
regenerated `oneof` will name `string` (SCH2403).

A `service` imports as a service, named as a message would be, and each `rpc` as an operation; a
leading comment becomes a doc comment and `option deprecated = true` becomes `@deprecated`, on the
service and on the rpc alike. A service and a message or enum that lower to one name are an error
(SCH2401). An rpc's name is lower-snaked: `GetOrder` becomes `get_order`. The target writes an
operation's name back in UpperCamel, so when that does not give the rpc's name again, as `GetURL`
gives `get_url` and then `GetUrl`, the operation keeps `@proto(name: "GetURL")`, which writes the
exact name back, so nothing is reported. Two rpcs of a service that lower to one name are an
error (SCH2401).

A request or a response that names a message becomes a reference to the model or union it
imports as, `stream` kept. `google.protobuf.Empty` is no payload: an empty `()` for the request, no
`: Response` for the response. An operation carries only a model or a union, so an rpc is dropped
(SCH2405) when either side is anything else: an enum, a type that does not resolve, any other
`google.protobuf` type, or a `stream` of `google.protobuf.Empty`, which Schemata cannot write.

The notes the target writes on a service are read back. The note after an rpc gives its ordinal
and binding, `// schemata: #5; delete "/items/{name}"`, either part alone or both; a note line
inside the service, `// schemata: reserved #6, "archive"`, gives its `reserved`, and any other
`// schemata:` line there stays a doc comment. An operation with no ordinal in its note takes the
one after the ordinal of the operation before it, the first taking 1. A note that does not read
is ignored and the operation kept (SCH2403). An ordinal that an earlier operation of the service
already holds, or that the service reserves, gives way to the next free one above it, reported
with what holds it (SCH2403): `ordinal #2 is already used by rpc 'A'`, or `ordinal #2 is
reserved`. The operations after it follow on from the ordinal it took, so one collision is
reported once.

From `schemata-cli/src/test/resources/import/proto-kitchen/kitchen/services.proto`:

```proto
// The ordering API.
service Orders {
  rpc Get (kitchen.maps.Item) returns (kitchen.maps.Item);  // schemata: get "/items/{name}"
  rpc Watch (kitchen.maps.Item) returns (stream kitchen.maps.Item);
  // Forget an item.
  rpc Forget (kitchen.maps.Item) returns (google.protobuf.Empty) {  // schemata: #5; delete "/items/{name}"
    option deprecated = true;
  }
  rpc Submit (Request) returns (kitchen.maps.Item);  // schemata: #4
  rpc GetURL (Request) returns (Request);  // schemata: #7
  // schemata: reserved #6, "archive"
}
```

imports as:

```
/// The ordering API.
service Orders {
  #1 get(kitchen.maps.Item): kitchen.maps.Item  get "/items/{name}"
  #2 watch(kitchen.maps.Item): stream kitchen.maps.Item
  /// Forget an item.
  @deprecated #5 forget(kitchen.maps.Item)  delete "/items/{name}"
  #4 submit(Request): kitchen.maps.Item
  @proto(name: "GetURL") #7 get_url(Request): Request
  reserved #6, "archive"
}
```

and the service gives no report: `submit` takes the `#4` its note gives, and `get_url` keeps its
proto name in `@proto(name: "GetURL")`, which writes it back exactly.

### Validate rules

A field's `(validate.rules)`, from `protoc-gen-validate`, become Schemata options where Schemata has
one for the rule: a bound is `min` or `max`, a list's size is `minItems` or `maxItems`, a regular
expression is `match`, and `uuid` is the type `uuid`. The rules of a list's `items` and a map's
`keys` and `values` apply to the element. A rule with no option is dropped, and the file gets one
report for each rule it drops, `validate rule 'string.email' dropped on 3 fields` (SCH2405), not
one per field. A rule that imports with a change of meaning is noted on its field. A bound beyond
64 bits and a range whose minimum is above its maximum are dropped. `ignore_empty: true` drops
every rule on its field, because the rules do not apply to an empty value. A `// schemata:` note on
the field wins over a rule.

| Rule | Imported as | Code |
|---|---|---|
| number `gte`, `lte` | `min`, `max` | |
| integer `gt`, `lt` | `min N+1`, `max N-1` | |
| `float`, `double` `gt`, `lt` | `min`, `max`, which are inclusive | SCH2403 |
| number `const` | `min N, max N` | |
| number `in`, `not_in` | dropped | SCH2405 |
| string `min_len`, `max_len`, `len` | `min`, `max` | |
| string `min_bytes: 1` | `min 1` | |
| string `min_bytes: N`, N above 1 | `min` of N divided by 4, rounded up | SCH2404 |
| string `max_bytes` | `max N`; Schemata counts characters | SCH2404 |
| string `pattern` | `match "<re>"` | SCH2405 when it does not compile, and it is dropped |
| string `prefix`, `suffix`, `contains` | `match "^<s>"`, `"<s>$"`, `"<s>"`, escaped | |
| string `in` | `match "^(a\|b)$"`, escaped | |
| string `uuid: true` | the type `uuid` | |
| string `not_in`, `not_contains`, `well_known_regex`, `strict`, `email`, `hostname`, `ip*`, `uri*`, `address` | dropped | SCH2405 |
| two or more of `pattern`, `prefix`, `suffix`, `contains`, `in` | the first written of `pattern`, `prefix`, `suffix`, `contains`, `in` kept, in that order, the others dropped | SCH2405 |
| bytes `min_len`, `max_len`, `len` | `min`, `max` | |
| other bytes rules | dropped | SCH2405 |
| repeated `min_items`, `max_items` | `minItems`, `maxItems` | |
| repeated `items` | the scalar rows above, on the element | |
| repeated `unique` | dropped | SCH2405 |
| map `min_pairs`, `max_pairs` | `minItems`, `maxItems` | |
| map `keys`, `values` | the scalar rows above, on the key or value | |
| map `no_sparse` | dropped | SCH2405 |
| enum `defined_only` | nothing | |
| enum `const`, `in`, `not_in` | dropped | SCH2405 |
| bool `const` | dropped | SCH2405 |
| message `required` on a wrapper field | the `?` comes off; the wrapper's note stays | SCH2403 |
| message `required` on another message field or a `oneof` member, `skip`, any `required` | nothing; the field is already `T` | |
| `duration`, `timestamp` rules; any `in`, `not_in` | dropped | SCH2405 |
| `ignore_empty: true` | every rule on the field dropped | SCH2405 |

### What each construct becomes

| Protobuf construct | Imported as | Code |
|---|---|---|
| `syntax = "proto2"` or `"proto3"` | read | |
| `edition = "…"` | read as proto3 | SCH2403 |
| `package` | the schema name, or `@proto(package)` beside a path's | SCH2402 when derived |
| a language file option (`java_package`, `go_package`, …) | a `@proto` key of the schema, dropped with SCH2405 when the files of the package disagree | SCH2405 when dropped |
| `import` | an `import` of the schema the file lowers to, when a declaration uses it | SCH2401 when a type is unresolved |
| an `import` of a file found under `--include` | the file, written only when an input references one of its types | |
| an `import` that is found nowhere | dropped; the file is still imported | SCH2405 |
| `import public` | no `import`; its types are visible to the importer | |
| a message | a model, nested messages and enums nested in it | |
| a message that is exactly one `oneof` of distinct types | a union | SCH2403 when its names differ from the target's |
| any other `oneof` | one nullable field per member | SCH2403 |
| a field | a field with its number as its ordinal | |
| a field of a widened scalar or well-known type | per the type table | SCH2403, SCH2404 |
| a map with a `bool` key | nothing | SCH2405 |
| a map with another integer key | `map<int32, V>` or `map<int64, V>` | SCH2404 |
| an enum | an enum without the prefix and the synthesized zero value | |
| a zero value spelled another way, in any case (`Unknown`, `UNSET`) | nothing | SCH2403 |
| an enum value numbered 0 or below | values renumbered without ordinals; its reserved numbers dropped | SCH2403 |
| an alias | nothing | SCH2405 |
| `reserved` | `reserved` | SCH2403 when a name is renamed, or a number is below 1 or its enum was renumbered |
| `// schemata:` note | the type and default it gives; after an rpc, its ordinal and binding; in a service, its `reserved` | SCH2403 when ignored |
| a proto2 `[default]` | a default | SCH2403 when it has no Schemata literal |
| `[deprecated = true]`, `option deprecated = true` | `@deprecated`, on a service and an rpc too | SCH2405 on a union member |
| `json_name` | nothing | SCH2405 |
| `(validate.rules)` | options and refinements, per Validate rules | SCH2403, SCH2404, SCH2405 |
| `option (validate.required)` on a `oneof` | nothing | |
| any other option | nothing, silently | |
| a group | nothing | SCH2405 |
| `extensions`, `extend` | nothing | SCH2405 |
| a service | a service | |
| an `rpc` | an operation, its name lower-snaked | SCH2402 when `@proto(name)` keeps its spelling |
| an rpc's `google.protobuf.Empty` | no request or no response | |
| an rpc's request or response that is not a message of the inputs, or a `stream` of `Empty` | nothing; the rpc is dropped | SCH2405 |
| a doc comment | a doc comment | |
