## Models

`model Order { … }` declares a model: its fields, one per line as [Fields, builtin types, and
options](Fields-and-Types#fields-builtin-types-and-options) lays them out, then any `reserved`
lines, then the model's block attributes, written with `@@` to close the body (`@@id`, `@@unique`,
`@@index`, `@@timestamps`, and each target's model-level keys, [Attributes](Attributes)). Models
nest: `model Order { model Line { … } }` declares `Line` inside `Order`. A field inside `Order`
refers to it as `Line`; anything outside refers to it as `Order.Line`. A nested model is its own
named type even when another has the same fields. Protobuf derives a JSON name from each field's
name by dropping every underscore and capitalising the letter after it, so two fields of one model
that derive the same one, such as `a_1` and `a1`, are an error for the Protobuf target (SCH2008).

```schemata
schema shop.orders

model Order {
  #1 id         int64 { id }

  model Line { #1 sku string  #2 quantity int32 }

  #2 first_line Line
}
```

```schemata
schema shop.orders

model Order {
  #1 id int64 { id }

  model Line { #1 id int64 { id }  #2 quantity int32 }
}

model Shipment { #1 id int64 { id }  #2 line Order.Line }
```

### Keys, uniqueness, and indexes

A model is a value type unless it declares a key: the option `{ id }` on a field, on several fields
for a composite key in declaration order, or `@@id(a, b)` to give a composite key its own order. A
key field is a non-null scalar or enum on every target: `{ id }` on a nullable field, a list, a
map, a union, or a reference is SCH1049, and `@@id` naming one is SCH1018. When a model writes
`@@id(a, b)`, `{ id }` may repeat exactly the fields it names or sit on none of them (SCH1049).
An inline shape is part of its model and has no key: `{ id }` or `@@id` inside one is SCH1049, and
a nested model declared by name is the way to give it one. `{ unique }` and `{ index }` put a
unique constraint or an index on a field's column, or on every column the field produces when it
is an embedded model, a union, or an inline shape; neither goes on a list or a map (SCH1049),
except that `{ unique }` on a list of a keyed model makes it a set: Postgres adds a unique over
the parent's key and the copied key in the list's child table.
Written `{ embed }`, or lowered under `@sql(strategy: json)`, such a list holds no copied key to
constrain, so the option is reported (SCH2105) and enforces nothing.
`@@unique(a, b)` and `@@index(a, b)` span several fields. The Postgres target is the one that
writes keys, constraints, and indexes; to the others a key matters only through the references
to its model (below). A top-level model with no key that no field uses is an error for the
Postgres target (SCH2106); this is why the models in this guide's examples all declare a key.

```schemata
schema shop.teams

model Membership {
  #1 tenant int64
  #2 member int64
  #3 team   string { max 32 }
  #4 email  string { unique, max 254 }
  #5 region string { index }

  @@id(tenant, member)
  @@unique(member, team)
  @@index(region, team)
}
```

```schemata error SCH2106
schema shop.orders

model Orphan { #1 id int64 }
```

### Inline shapes and enums

A field's type may be written in place. `shipping { street string { max 200 }  city string { max 100
} }` declares a shape, and `status enum { pending paid shipped } = pending` an enum. Each is hoisted
to a declaration nested in the model and named `<Model><Field>` in UpperCamel (`OrderShipping`,
`OrderStatus`), so every target, `diff`, `migrate`, and the editor see an ordinary nested model or
enum; `@name("Address")` on the field gives it that name instead. A hoisted name that the model
already declares is an error (SCH1053), and so is one the model could already see from outside, at
the schema's top level or in a model it is nested in, since every bare use of that name inside the
model would then mean the hoisted type. Shapes nest, and their names chain: a shape `geo` inside
`OrderAddress` is `OrderAddressGeo`. An inline type is legal only as a field's type, directly or as
the element of its list (`{ … }[]`); a union member, an alias, a payload, or a type argument names a
declared type. Enum values are written without commas, in an inline enum as in a declared one.

### Timestamps

`@@timestamps` appends two fields after the declared ones, `created_at instant` and
`updated_at instant?`, numbered after the last explicit ordinal, or by position when the model's
ordinals are implicit. They are ordinary fields on every target, and `diff` sees them as fields.
Schemata writes no trigger; setting them is the application's job. Without a pin they take the next
two ordinals after the last field, so a field added later renumbers them, which `diff` reports as
renames and type changes. Write `@@timestamps(#11, #12)` to pin the two ordinals where they must
stay put; a model with explicit ordinals that leaves them unpinned gets SCH1054. On a model with
implicit ordinals a pin holds until the field count reaches it, after which SCH1019 fires.

```schemata
schema shop.orders

model Order {
  #1 id       uuid { id }
  #2 status   enum { pending paid shipped } = pending
  #3 shipping { street string { max 200 }  city string { max 100 } }
  #4 billing  { street string { max 200 }  city string { max 100 } } @name("Address")

  @@timestamps(#5, #6)
}
```

```schemata error SCH1053
schema shop.orders

model Order {
  #1 status enum { pending paid }

  model OrderStatus { #1 code int32 }
}
```

### Relations

A field whose type is a model with a key is a **reference**, and every target stores the
referenced model's key, never a copy of the model. Postgres writes a foreign key, its columns named
`<field>_<key field>`. Protobuf, XSD, JSON Schema, and OpenAPI write the same key: a one-field key
as one field `<field>_<key field>` of the key's type, carrying the reference's ordinal,
nullability, and doc, and a composite key as one field `<field>` of a `<Model>Key` type, declared
once beside the model and holding the key fields in key order. A list of a keyed model is a list
of its keys (a child table of key copies in Postgres), and a union member or a map value typed as a
keyed model is referenced the same way. A service's request or response that names a model is
still the whole model, since it is the document itself; one that names a union carries keys like
any union. A field typed as a model without a key is composition, as before: the model's columns
are embedded in the containing table, and the other targets nest it. A name `<field>_<key>` the
model has `reserved` is an error (SCH1020), since old readers still know it as the retired field.

`{ embed }` on a reference, or on a union member, asks for the copy instead, and means the same on
every target: Protobuf, XSD, JSON Schema, and OpenAPI write the whole model in place, and Postgres
copies the model's columns, its key among them, under the field's prefix with no foreign key, as
1.x's `@sql(strategy = embed)` did. On a list of a keyed model, Postgres copies each element's
columns into the list's child table.

A **back-reference** is a field typed `Model[]` or `Model` that carries `@relation(field)`, naming a
reference on that model back to this one: `orders Order[] @relation(customer)` on `Customer`. It
stores nothing. No target writes it, the editor goes from the field its `@relation` names to that
reference, and `diff` reports it like any field. A bare `@relation` follows the one reference the
other model has to this one. The named field must exist and reference this model (SCH1050), and a
bare `@relation` must name one when the other model has several (SCH1051). A one-to-one is a
reference with `{ unique }` and a singular back-reference.

`@relation(onDelete: cascade | restrict | set_null)` on a reference says what deleting the
referenced row does in Postgres, which writes it as the foreign key's `ON DELETE` clause; the
other targets have no deletes and ignore it. `restrict` is the default and writes no clause, since
Postgres refuses the delete without one. `set_null` needs a nullable reference (SCH1052). A child
table, the rows of a list, always cascades from its parent. A reference with no foreign key, one
lowered to jsonb by `@sql(strategy: json)` or copied with `{ embed }`, has nothing to act on a
delete: `cascade` or `set_null` on it is reported (SCH2105).

```schemata
schema shop.orders

model Customer {
  #1 id     uuid    { id }
  #2 orders Order[] @relation(customer)
}

model Order {
  #1 id       uuid      { id }
  #2 customer Customer  @relation(onDelete: cascade)
  #3 referrer Customer? @relation(onDelete: set_null)
}
```

```schemata error SCH1051
schema shop.orders

model Customer {
  #1 id     uuid    { id }
  #2 bought Order[] @relation
}

model Order {
  #1 id     uuid     { id }
  #2 buyer  Customer
  #3 seller Customer
}
```

```schemata error SCH1052
schema shop.orders

model Customer { #1 id uuid { id } }

model Order {
  #1 id       uuid     { id }
  #2 customer Customer @relation(onDelete: set_null)
}
```

```schemata
schema shop.orders

model Customer { #1 id uuid { id }  #2 name string }

model Order {
  #1 id       uuid     { id }
  #2 customer Customer
  #3 billed   Customer { embed }
}
```

## Enums

`enum Status { #1 pending #2 paid }` declares an enum; its values are lower_snake, separated by
spaces or line breaks, and `fmt` drops the commas 1.x wrote between them. A field may declare its
enum in place ([Models](#models)). The compiler always synthesizes a zero value for proto3 and
reports SCH2001. Postgres stores the value as `text`, with a CHECK restricting it to the declared
values.

```schemata
schema shop.orders

enum Status { #1 pending #2 paid }

model OrderLine { #1 id int64 { id }  #2 status Status = pending }
```

## Unions

`union Payment = #1 Card | #2 BankTransfer | #3 Cash` declares a union; each member carries an
ordinal like a field does. A member must be a named type, meaning a model, an enum, or another
union, or a scalar; it may not be nullable and may not be a collection. A scalar member takes its
bounds in an option block of its own: `union Code = #1 int32 | #2 string { max 5 }`. A member typed
as a keyed model is held by its key on every target ([Models](#models)). A union inside a union
stays a nominal member: Protobuf nests the `oneof`, XSD and JSON Schema nest the choice, and
Postgres reports it (SCH2110). Nullability belongs on the field that holds the union, not on a
member. Protobuf lowers a union to a message holding a `oneof`, and the field holds that message; a
member named `Kind` would collide with the `oneof` itself, always named `kind` (SCH2004). Postgres
lowers a union to a discriminator column plus each member's columns, with a CHECK tying the
discriminator to the columns that member requires. A member named `Kind` collides on the Postgres
side too: its own CHECK constraint takes the same name as the discriminator's (SCH2111).

```schemata
schema shop.orders

model Card { #1 id int64 }

model BankTransfer { #1 id int64 }

model Cash { #1 id int64 }

union Payment = #1 Card | #2 BankTransfer | #3 Cash

model OrderLine { #1 id int64 { id }  #2 payment Payment }
```

```schemata error SCH1027
schema shop.orders

model Card { #1 id int64 { id } }

union Payment = #1 Card | #2 string[]
```

## Collections

`T[]` is a list of `T`, and `map<K, V>` a map; a map key must be `string`, `int32`, or `int64`.
`minItems` and `maxItems` bound a list's or a map's count; on a list field, `min`, `max`, and
`match` constrain the elements, so `string[] { maxItems 20, max 16 }` is at most twenty tags of at
most sixteen characters each. A map's key and value carry their own options inside the type
arguments: `map<string { max 8 }, int32 { min 0 }>`. Postgres lowers a list of scalars to an array
column, a list of models without a key to a child table named `<parent>_<field>` with a
`<parent>_<key>` column and a `position` column, a list of keyed models to a child table of their
keys ([Models](#models)), and `map` to `jsonb`; `@sql(strategy)` changes each of these, as
[Attributes](Attributes) shows. Postgres does not enforce a collection's `minItems` or `maxItems`
either way; the bound is dropped and reported as SCH2105, the same as any other unenforced
refinement. A list of lists is written `list<T[]>`, since a type takes one `[]`, and so is a list of
maps that bound their own size, `list<map<string, int32> { maxItems 3 }> { maxItems 10 }`, whose two
bounds could not share one block; `fmt` writes every other `list<T>` as `T[]`, except one whose type
argument holds a field flag (`id`, `unique`, `index`, `embed`), which stays as written so `check`
still reports the flag (SCH1049) instead of reading it as the list's own. A collection nested inside
another collection has no Protobuf form (SCH2005), and no relational form unless the outer
collection takes `@sql(strategy: json)`.

```schemata
schema shop.orders

model OrderLine {
  #1 id    int64              { id }
  #2 tags  string[]           { maxItems 20 }
  #3 attrs map<string, int32>
}
```

```schemata error SCH2005 SCH2110
schema shop.orders

model OrderLine { #1 id int64 { id }  #2 grid list<int32[]> }
```

## Reserved

`reserved #11, "legacy_ref"` and `reserved #5..#9`, written inside a model, an enum, or a service,
mark ordinals and names that may never be used again. In a model they follow the fields and come
before the block attributes. A range is written low`..`high, inclusive on both ends. Reusing a
reserved ordinal or name is an error. A reserved name is a former field, enum value, or operation
name, so it is lower_snake like one (SCH1003 in a model or a service, SCH1028 in an enum).

```schemata
schema shop.orders

model OrderLine {
  #1 id       int64 { id }
  #2 quantity int32
  reserved #11, "legacy_ref"
  reserved #5..#9
}
```

```schemata error SCH1020
schema shop.orders

model OrderLine {
  #1 id       int64 { id }
  reserved #2
  #2 quantity int32
}
```

## Ordinals

`#n` numbers a field, an enum value, a union member, or an operation, and leads its line. Within
one declaration or service, every element carries an explicit ordinal or none do; `--strict`
rejects one that leaves them implicit. Implicit ordinals are assigned in declaration order,
starting at `#1`. A field's ordinal becomes its Protobuf field number, and the field a reference
emits on the other targets keeps it; no target numbers an operation, whose ordinal is its identity
for `diff`.

```schemata
schema shop.orders

model OrderLine { id int64 { id }  quantity int32 }
```

```schemata error SCH1013
schema shop.orders

model OrderLine { #1 id int64 { id }  quantity int32 }
```
