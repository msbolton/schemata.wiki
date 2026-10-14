## Fields, builtin types, and options

A field is one line of a model: an optional ordinal, the field's name, its type, then an optional
block of options in braces, any attributes, and an optional default.

    [#n] name Type [{ options }] [@attributes] [= default]

`#3 sku string { max 64 } @proto(name: "SKU") = "N/A"` is all six parts. Options are the language's
own facts about the field, written in one block separated by spaces or commas: a bound (`min`,
`max`, `minItems`, `maxItems`), a pattern (`match`), a key (`id`), a constraint or an index
(`unique`, `index`), and embedding (`embed`, [Models](Declarations#models)). Attributes, written
with `@`, tune what one target writes ([Attributes](Attributes)). `fmt` prints a model body on the
line of its braces when it fits there in 100 columns and holds no nested declaration, comment, doc,
block attribute, or inline type, as many in this reference do, however it was written; otherwise it
writes one field per line and aligns the ordinal, the name, the type, and the rest in four columns.
An option written on a type that cannot carry it, or one the language does not know, is an error
(SCH1049).

| Type | Meaning | Protobuf | Postgres | XML Schema | JSON Schema | Bounds and pattern |
|---|---|---|---|---|---|---|
| `bool` | true or false | `bool` | `boolean` | `xs:boolean` | `boolean` | none |
| `int32` | 32-bit signed integer | `int32` | `integer` | `xs:int` | `integer`, within the int32 range | `min`, `max` |
| `int64` | 64-bit signed integer | `int64` | `bigint` | `xs:long` | `integer`, within the int64 range | `min`, `max` |
| `float32` | 32-bit floating point | `float` | `real` | `xs:float` | `number` | `min`, `max` |
| `float64` | 64-bit floating point | `double` | `double precision` | `xs:double` | `number` | `min`, `max` |
| `decimal(p, s)` | exact decimal with p digits, s after the point | `string` (lossy) | `numeric(p, s)` | `xs:decimal` | `string` with a digits pattern | `min`, `max` |
| `string` | text | `string` | `varchar` or `text` | `xs:string` | `string` | `min`, `max`, `match` |
| `bytes` | raw binary | `bytes` | `bytea` | `xs:base64Binary` | `string`, base64 content | `min`, `max` |
| `uuid` | a UUID | `string` (lossy) | `uuid` | `xs:string` with a pattern | `string`, `format: uuid`, with a pattern | none |
| `date` | a calendar date | `string` (lossy) | `date` | `xs:date` | `string`, `format: date` | none |
| `time` | a time of day without a date | `string` (lossy) | `time` | `xs:time` | `string` with a pattern | none |
| `instant` | a point in time, UTC | `google.protobuf.Timestamp` | `timestamptz` | `xs:dateTime` | `string`, `format: date-time` | none |
| `duration` | a span of time | `google.protobuf.Duration` | `interval` | `xs:duration` | `string`, `format: duration` | none |

For a number, `min` and `max` are bounds. For `string` and `bytes`, `min` and `max` are lengths,
and on a string `match` takes a regular expression. These bounds and the pattern are the type's
refinements, the word the diagnostics use. The compiler checks only that Java accepts the pattern;
keeping to the subset Postgres also accepts is your job. `decimal` takes its precision and scale in
parentheses, as part of the type: `decimal(19, 4)`, and `decimal(19, 4) { min 0 }` bounds it.
Postgres enforces refinements as column types or CHECK constraints; a `string { max 100 }` becomes
`varchar(100)`. Protobuf carries no constraints; a refined field lowers to its plain type and
reports SCH2001. A pattern matches anywhere in the value unless anchored with `^` or `$`, but an XSD
pattern always matches the whole value, so the XSD target wraps each unanchored side in `.*`:
`match "abc"` becomes `.*(abc).*`. XSD's `.` does not match a newline, so a multi-line value can
fail an XSD pattern that Java accepts. A `float32` bound must lie within ±3.4028235E38 and a
`float64` bound within ±1.7976931348623157E308, the types' finite ranges (SCH1038); a default must
too (SCH1042).

A string literal is written in double quotes on one line. It knows six escapes: `\"`, `\\`,
`\n`, `\t`, `\r`, and `\u{…}` with one to six hex digits naming a Unicode character, as in
`"caf\u{E9}"`. Any other character after a backslash is an error (SCH0004). The one exception is
the string of a `match` option, which is taken exactly as written apart from `\"`: a regex is full
of backslashes that mean something to the target, so `match "\d+"` is the regex `\d+`, not an
error. No string, a pattern included, may hold a control character below U+0020
other than tab, newline, and carriage return, nor U+FFFE or U+FFFF, whether typed as itself or
written `\u{…}` (SCH0005): XML cannot carry them. A tab typed between the quotes is a tab.

```schemata
schema shop.orders

model OrderLine {
  #1 id       int64          { id }
  #2 sku      string         { max 100 }
  #3 quantity int32          { min 0 }
  #4 price    decimal(19, 4)
  #5 code     string         { match "^[a-z]+$" }
}
```

## Nullability

`T?` means the field's value may be absent; it is the only way to say so, and there is no `required`
option. On a list, the `?` before `[]` is the element's and the one after it the list's: `T?[]` is a
list of nullable elements, `T[]?` a nullable list, `T?[]?` both. A nullable field always lowers to a
nullable column in Postgres. In Protobuf, a nullable scalar or enum lowers to proto3 `optional`; a
nullable `T[]?` or `map<K, V>?` lowers to a plain `repeated` or `map` and reports SCH2001, since an
empty collection already means absent; a nullable `Model?` or `Union?` lowers to a plain message
field, since a message field's presence in proto3 is already implicit, and a trailing `// schemata:
Order?` comment (likewise `instant?` and `duration?`) keeps the nullability. [How constructs
lower](Targets) shows all four. A map key may not be nullable. A nullable alias may not be marked
`?` again where it is used; [Aliases](#aliases) shows an alias declared nullable and a field that
uses it bare.

```schemata
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 note string?  #3 tags map<string, int32> }
```

```schemata error SCH1021
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 tags map<string?, int32> }
```

## Defaults

`= literal` at the end of a field's line gives it a default, after any options and attributes.
The literal must fit the type and any bounds or pattern its options give it. `= null` is an error;
write `T?` instead. An enum default names one of its values, of a declared enum or an inline one.
Postgres carries defaults into the column; Protobuf does not, and reports SCH2001.

```schemata
schema shop.orders

enum Status { #1 open #2 closed }

model OrderLine {
  #1 id       int64  { id }
  #2 active   bool   = true
  #3 quantity int32  = 1
  #4 sku      string = "N/A"
  #5 status   Status = open
}
```

```schemata error SCH1044
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 note string = null }
```

## Aliases

`alias Money = decimal(19, 4)` gives a type a name, and `alias Email = string { max 254 }` gives one
its options too: options on an alias apply wherever it is used. You use the alias by name; you may
not add options where it is used, only where it is declared (SCH1049). An alias may be marked
nullable, but the `?` belongs on the alias declaration itself; a field that uses the alias writes
its bare name.

```schemata
schema shop.orders

alias Money = decimal(19, 4)

alias OptionalMoney = decimal(19, 4)?

model OrderLine { #1 id int64 { id }  #2 price Money  #3 discount Money?  #4 tip OptionalMoney }
```

```schemata error SCH1049
schema shop.orders

alias Money = decimal(19, 4)

model OrderLine { #1 id int64 { id }  #2 price Money { max 5 } }
```
