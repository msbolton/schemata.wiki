`import --from xsd` resolves an `xs:import` or `xs:include` by its own `schemaLocation` against the
directory of the document that carries it, whether that is an input or a document found by a
location, so an input never needs naming twice because another input imports it, and an input that
another input includes is merged into that one rather than imported on its own. The imports and
includes of a document found this way are followed in turn until the set is complete, so naming the
documents at the top of a schema set is enough. An import with no `schemaLocation`, or one whose
location names no file, still resolves when some document read declares its namespace. Otherwise it
is dropped (SCH2405, `import '<namespace>' not found; dropped`, with the help `add the schema that
declares it to the inputs`) and the document is imported anyway; a type that then cannot be resolved
is an error (SCH2401) whose help names the imports that were not found. There is no `--include` for
xsd.

The XML namespace (`http://www.w3.org/XML/1998/namespace`) and the XML Schema namespace are built in
and never read from a file. An import of either is skipped silently, and a document whose
`targetNamespace` is one of them is skipped (SCH2405, `namespace '<namespace>' is built in;
skipped`). `xml:lang`, `xml:base`, `xml:space`, and `xml:id` lower to `string?` attributes with no
note, and the attribute group `xml:specialAttrs` is built in too, lowering to those four. A second
document that declares a namespace an earlier one declared is dropped (SCH2405, `namespace
'<namespace>' is also declared by <first>; dropped`); the first is kept.

An XML Schema's `targetNamespace` names the output's schema. `urn:schemata:<name>` becomes
`schema <name>`, matching what the xsd target itself writes for a Schemata schema. Any other URI
becomes `schema <file stem>`, with `@xsd(namespace: "<uri>")` on the `schema` line to keep the real
one and a note, SCH2402, naming the schema name it derived; pass `--namespace` to choose the name
yourself and silence the note. An XML Schema with no `targetNamespace` uses the file stem alone,
without the attribute; the note still appears, and `--namespace` silences it. A set of documents
joined by `xs:include` is one schema, named as the root of its include graph would be, the input
no other input includes: `defaultStyle.xsd` includes `gml.xsd`, so the GML set is
`default_style`. Name that root as the only input and pass `--namespace` to choose another name.

### Types and facets

| XSD type(s) | Schemata type | Notes |
|---|---|---|
| `boolean` | `bool` | |
| `int`, `integer`, `short`, `byte`, `unsignedShort`, `unsignedByte` | `int32` | |
| `long`, `unsignedInt` | `int64` | |
| `unsignedLong`, `nonNegativeInteger` | `int64 { min 0 }` | |
| `positiveInteger` | `int64 { min 1 }` | |
| `negativeInteger` | `int64 { max -1 }` | |
| `nonPositiveInteger` | `int64 { max 0 }` | |
| `float` | `float32` | |
| `double` | `float64` | |
| `decimal` | `decimal(p, s)` | `p` and `s` are `totalDigits` and `fractionDigits`; without both, `decimal(38, 9)` (SCH2403) |
| `string`, `normalizedString`, `token`, `language`, `Name`, `NCName`, `NMTOKEN`, `ID`, `IDREF`, `ENTITY`, `anyURI` | `string` | |
| `IDREFS`, `NMTOKENS`, `ENTITIES` | `string[]` with `@xsd(list)` | SCH2404, on an element or an attribute |
| a `string` restricted by the UUID pattern | `uuid` | |
| `base64Binary` | `bytes` | |
| `hexBinary` | `bytes` | SCH2404 |
| `date`, `time`, `dateTime`, `duration` | `date`, `time`, `instant`, `duration` | |
| `anyType` | `string` with `@xsd(any_type)` | see Wildcards, open content, and mixed |
| any other builtin | `string` | SCH2404 |

`minInclusive`/`maxInclusive` and `minLength`/`maxLength`/`length` become `min`/`max`.
`minExclusive`/`maxExclusive` shift by one on an integer type (`minExclusive = 0` becomes
`min = 1`); on anything else, an exclusive bound has no Schemata equivalent and is dropped
(SCH2404). A facet whose value does not parse as the number or count it should be is dropped
(SCH2404), and so is a `minOccurs` or `maxOccurs` that is not a count, which then reads as `1`.
`pattern` carries over, with its anchoring reversed, since an XSD pattern always matches the whole
value and a Schemata pattern matches anywhere unless anchored. It is written as the regex it is,
every backslash kept (`[A-Z]{2}\d{4}` becomes `match "^[A-Z]{2}\d{4}$"`); one holding a lone
backslash before a quote, which no valid XSD regex does, has no literal and is dropped (SCH2404).
`enumeration` becomes an `enum`. `whiteSpace` and any other facet the table does not name are
dropped (SCH2404); a lone `totalDigits` or `fractionDigits` falls under the `decimal(38, 9)` note
above. A named simple type with none of this, just a restriction of a builtin, is inlined at its
use. List and union simple types have a subsection of their own below.

### Names

A named complex type becomes a `model`. A trailing `Type` is stripped when what is left is
UpperCamel (`OrderType` becomes `Order`); a name without that suffix, such as `Address`, imports as
given and is reported (SCH2403), because it will regenerate as `AddressType`. The one exception is a
name ending `Type` whose stem is not UpperCamel, such as `gpxType`: it becomes `model Gpx` with
`@xsd(name: "gpx")` restoring the original name, silently, since the override already makes the
round trip exact. The same naming applies to the other two named types: an enumerated simple type
becomes an `enum`, and a choice-only complex type a `union`, so `paymentType` becomes
`union Payment` with `@xsd(name: "payment")`.

The first global element naming a complex type marks that model as a root. Its name regenerates as
the model name in lower_snake (`Order` gives `order`), or as the `@xsd(name)` override; when the
element is named otherwise, the override is added if it alone makes the name exact, and otherwise
the mismatch is reported (SCH2403) with the name it will regenerate as. A global element that a
content model uses by `ref` is a property declaration, not a root, so the second-root and
other-namespace notes below are not reported for it; the first global element of a type still marks
the root. A global element with its own anonymous complex type becomes a top-level model named after
it, reported the same way when that name will not regenerate (`myThing` will regenerate as
`my_thing`); one whose model name a named type already owns, such as `gpx` beside `gpxType`, is an
error (SCH2401) and dropped, while one whose model name another global element's model already took,
such as `SecondDefiningParameter` after `secondDefiningParameter`, is numbered
(`SecondDefiningParameter2`, SCH2403). The xsd target writes one global element per model of its own
schema, so a second global element of the same type, and one of a simple type or of a type in
another XML namespace, are dropped (SCH2405). A complex type never used as a global element becomes
`@xsd(root: false)`. An anonymous complex type becomes a model nested under the element that uses
it, named after that element.

An element, attribute, or enum value name that is not a valid Schemata identifier lowers to
lower_snake with `@xsd(name: "…")` restoring the original, silently; an enumeration value that
cannot be an XML name at all, such as `2d`, is prefixed (`v2d`), keeps `@xsd(name: "2d")` so it
still regenerates exactly, and is reported (SCH2403). A name that is a Schemata
keyword, such as `true`, `stream`, or `import`, or the reserved name `null`, takes a `_value` suffix
the same way: an enumeration value `true` becomes `true_value` with `@xsd(name: "true")`, and a
default naming it follows. A model named after an element whose name starts with a digit is prefixed
with `V`, so `3d` gives `model V3d`. In an enumeration value, `+` is spelled `plus` and a `-` that
does not join two letters or digits is spelled `minus` (`+x-y` gives `plus_x_y`, `-x-y` gives
`minus_x_y`, while `paid-out` stays `paid_out`), and a value whose name an earlier value already
took is numbered (`v_2`). An element and an attribute of one model with the same name keep apart as
they do in XML: the element keeps the name and the attribute takes `<name>_attribute`, which the
regenerated attribute is then named too (SCH2403).

An attribute becomes an `@xsd(attribute)` field, placed after the element fields; a required
attribute (`use="required"`) is non-nullable, any other is `?`. A `fixed` value is imported as a
Schemata default (SCH2405), since Schemata has no equivalent of a value XML forces on every
instance; on a repeated element, which has no default, it is dropped (SCH2405). A default carries
over only when Schemata can write it as a literal: a number as a plain decimal (`.5` becomes `0.5`,
`1e5` becomes `100000`), a boolean's `1` and `0` as `true` and `false`, a string quoted, and an enum
value by its imported name. One with no Schemata literal, such as `INF`, a `dateTime`, a value of a
complex type, or a value its enum does not have, is dropped (SCH2403). `xs:documentation` becomes a
`///` doc comment, on a wildcard's field too, each line without the indentation the schema gave
it; `xs:appinfo` is dropped silently.

### Derivation and polymorphism

Schemata has no base-model relationship, so an `extension` flattens the base type's fields in
first, ahead of its own (SCH2403). A `restriction` of a complex type keeps only its own content and
inherits the base's attributes, less any it prohibits (SCH2403). An extension of `xs:anyType` has
an empty base. A `simpleContent` extension or restriction becomes a model with a `value` field of
the base's simple type, beside the type's attributes (SCH2403). When the base is itself a complex
type with simple content, the chain is followed to the simple type at its root, whose type `value`
takes with every facet along the way, and the attributes declared along the chain are inherited;
only a chain that reaches a type with element content imports `value` as `string` (SCH2403).

A `ref` to a global element that has no `type` and an anonymous complex type lowers to a reference,
by name, to the model that element becomes at the top level; across namespaces the name is
qualified and the namespace imported. Lowering always terminates. An inline type whose extension
base chain reaches a type whose content is being lowered is referenced by name instead of being
lowered again (SCH2403, `recursive content model; '<name>' referenced by name`, once per
declaration). XHTML's `div` and `Flow` cycle is an example: a `div` holds `Flow`, which holds `div`,
and the import still comes out finite.

What XSD expresses through derivation, a value that is one of several types, Schemata expresses as
a union, and the importer makes that union. A polymorphic head is either of two things:

- An abstract complex type. Its members are the non-abstract complex types that derive from it, at
  any depth and in any input; an abstract type in between stands for its own members.
- A substitution group's head element. Its members are the types of the global elements whose
  `substitutionGroup` chain reaches it, plus the head's own type when the head is not abstract.

A head with two or more members becomes a union of them, declared in the head's schema and
importing the schemas its members live in, and every element of the abstract type, and every
reference to the head element, holds that union (SCH2403; the regenerated XSD writes it as a
choice):

```xml
<xs:complexType name="ShapeType" abstract="true">
  <xs:sequence><xs:element name="label" type="xs:string"/></xs:sequence>
</xs:complexType>
<xs:complexType name="CircleType">
  <xs:complexContent><xs:extension base="ShapeType">
    <xs:sequence><xs:element name="radius" type="xs:double"/></xs:sequence>
  </xs:extension></xs:complexContent>
</xs:complexType>
<xs:complexType name="SquareType">
  <xs:complexContent><xs:extension base="ShapeType">
    <xs:sequence><xs:element name="side" type="xs:double"/></xs:sequence>
  </xs:extension></xs:complexContent>
</xs:complexType>
<xs:complexType name="DrawingType">
  <xs:sequence><xs:element name="shape" type="ShapeType" maxOccurs="unbounded"/></xs:sequence>
</xs:complexType>
<xs:element name="drawing" type="DrawingType"/>
```

imports as

```
union Shape = Circle | Square

model Circle {
  label  string
  radius float64

  @@xsd(root: false)
}

model Square {
  label string
  side  float64

  @@xsd(root: false)
}

model Drawing { shape Shape[] { minItems 1 } }
```

A substitution group's union is named after its head element, or `<Head>Choice` when a type or
another model of that schema already has that name; when the head element's type is an
abstract type with exactly the same members, the type's union serves both. A head with one member
lowers to that member's type wherever it is used, with no union (SCH2403). An abstract type with
no members stays a model, its `abstract` dropped (SCH2405), and a head element with no members
stays an element of its own type. An abstract type that no element or field names is written as a
plain model, not a union (SCH2405, `abstract type is not referenced; no union written`), and the
types derived from it stay models with its fields flattened in; one that some element or field names
keeps its union, and a substitution group's head is unaffected. A head element that is abstract, has
no type, and has no substituting element, which is what a NIEM augmentation point with nothing
plugged in looks like, is dropped where it is referenced (SCH2405, `abstract element '<name>' has
no type and no substituting element; dropped`); with one member it lowers to that member's type,
and with more, to the union. A member element declared with an inline type has no type a
union could name, and one of a simple type or of a type that cannot be resolved has no model a
union could hold, so each is left out of the union (SCH2405); a member element with no type at all
takes its head's. `block`, `final`, `blockDefault`, and `finalDefault` have no Schemata
equivalent and are dropped, once per document (SCH2405).

A note is kept once for each code, file, line, and text. When the same note is reported at a
declaration and again while a base's fields are flattened into a type derived from it, the one
reported at the declaration itself is kept.

Only an abstract type or a substitution group makes a union. A concrete base type stays a model
of its own fields, and each type derived from it a separate model with the base's fields flattened
in. An instance that uses `xsi:type` to put a derived type where the concrete base is declared is
therefore not valid against the regenerated XSD, and the derived type's extra fields have no place
in the base's model. If such variants matter, make the base abstract, or list the variants as a
substitution group or a choice, before importing.

### Wildcards, open content, and mixed

Open content becomes a field that holds the open part as text, with an `@xsd` key the xsd target
reads to write the same construct back:

- An `xs:any` becomes a field named `any` (`any_2`, `any_3` for a model's later wildcards) with
  `@xsd(any)`: `string`, `string?` with `minOccurs="0"`, or `string[]` when it repeats.
- An `xs:anyAttribute` becomes `attributes map<string, string>` with `@xsd(any_attribute)`.
- `mixed="true"` adds `text string?` with `@xsd(mixed)`, placed after the element fields, with no
  note, since the xsd target writes `mixed="true"` back from it.
- An element of type `xs:anyType`, or one declared with no type at all, becomes a `string` field
  with `@xsd(any_type)`.

A wildcard's `processContents` is kept as `@xsd(process: "strict")` or `@xsd(process: "skip")`.
The xsd target writes `lax` when the key is absent, so `lax` needs no key; XSD's own default when
the attribute is missing is `strict`, so a wildcard that says nothing gets
`@xsd(process: "strict")`. A namespace constraint other than `##any` is kept as
`@xsd(wildcard: "##other")`, or whatever list it names. When a declared element or attribute
already takes one of these names, the synthesized field gives way: `any_2`, `mixed_text`,
`any_attributes`.

```xml
<xs:complexType name="ParaType" mixed="true">
  <xs:sequence>
    <xs:element name="bold" type="xs:string" minOccurs="0" maxOccurs="unbounded"/>
    <xs:any namespace="##other" minOccurs="0" maxOccurs="unbounded"/>
    <xs:element name="extra" type="xs:anyType" minOccurs="0"/>
  </xs:sequence>
  <xs:attribute name="lang" type="xs:string"/>
  <xs:anyAttribute processContents="lax"/>
</xs:complexType>
<xs:element name="para" type="ParaType"/>
```

imports, with no diagnostics, as

```
model Para {
  bold       string[]
  any        string[]            @xsd(any) @xsd(process: "strict") @xsd(wildcard: "##other")
  extra      string?             @xsd(any_type)
  text       string?             @xsd(mixed)
  lang       string?             @xsd(attribute)
  attributes map<string, string> @xsd(any_attribute)
}
```

A wildcard that is a branch of a choice the importer makes a union has no type to be a member, so
it is dropped (SCH2405); a choice of nothing but wildcards makes a model of `@xsd(any)` fields
instead of a union.

### Content models

A `sequence`'s children become fields in order. An element with `maxOccurs` greater than one becomes
`T[]`, with `minItems`/`maxItems` from `minOccurs`/`maxOccurs`; `nillable="true"` adds `?` to the
element type, giving `T?[]`; a `default` on a repeated element is dropped (SCH2403), since a list
has no default. An element with `maxOccurs="0"` can never appear and is dropped (SCH2405). A single
element with `minOccurs="0"` becomes `T?`, unless it carries a `default`, which already implies
optional presence. An element with both a `type` and an inline type keeps the `type` (SCH2403).

An `xs:all` that is a type's content becomes a model with `@xsd(all)`, which the xsd target
writes back as `xs:all`; each element is required or, with `minOccurs="0"`, `?`, since `xs:all`
holds an element at most once. One reached through an extension's base is read as a sequence
(SCH2403), and one inside a group inside a sequence is flattened into the model (SCH2403). An
element inside `xs:all` with `maxOccurs` above one, which only XSD 1.1 allows, imports as a list
(SCH2403). Unique particle attribution is checked by neither the importer nor the xsd target: a
content model that breaks it imports as written, and a validator such as `xmllint` reports it.

A `sequence` nested inside another that occurs exactly once adds nothing, and its elements are
flattened in place, silently. One that is optional or repeats becomes a model nested in the type,
named after its first element (`<First>Group`), held by a field `<first>_group` that is `?` or a
list to match (SCH2403); a second one starting with the same element is numbered (`XGroup2`).

A complex type whose whole content model is a `choice` becomes a `union`, one member per branch:

- An element branch is its type. The branch element's own name is not kept, which is reported
  (SCH2403) when it differs from what its type's name would lower to.
- A `sequence` or `xs:all` branch becomes a top-level model with `@xsd(root: false)`, named after
  its first element (`<First>Group`), and the union lists it (SCH2403).
- A `choice` nested in the choice adds its branches to the union's own.
- An element branch of a list type cannot be a union member and imports as `string` (SCH2405); one
  with no type has nowhere to carry `@xsd(any_type)` and is a plain `string` (SCH2404).
- Two or more branches of one type could not be told apart, so each becomes a model of its own,
  named after its element, non-root, holding the type in a `value` field (`model ArchiveTimeStamp
  { value XAdESTimeStamp }`), and the union lists those models (SCH2403).
- A branch whose element or type cannot be resolved is an error (SCH2401) and no member; a choice
  left with no member at all is an empty model of the union's name, as a union needs one.

Only a choice that occurs once, in a type with no attributes, attribute wildcard, or mixed content,
makes a union; a choice that repeats, or a type carrying any of those, is a model instead,
holding the choice as an inline one (below) beside its attribute and text fields. A union has
nowhere to put `abstract`, so a choice-only type's is dropped (SCH2405). An inline `choice` nested
inside a `sequence` becomes, when every branch is a complex type, a synthesized union named
`<Model>Choice` held in a field called `choice` (SCH2403); otherwise each branch, a wildcard among
them, becomes its own optional field (SCH2403), a list when the choice repeats.

```xml
<xs:complexType name="SettingsType">
  <xs:all>
    <xs:element name="units" type="xs:string"/>
    <xs:element name="zoom" type="xs:int" minOccurs="0"/>
  </xs:all>
</xs:complexType>
<xs:complexType name="TrackType">
  <xs:sequence>
    <xs:element name="name" type="xs:string"/>
    <xs:sequence minOccurs="0" maxOccurs="unbounded">
      <xs:element name="lat" type="xs:double"/>
      <xs:element name="lon" type="xs:double"/>
    </xs:sequence>
  </xs:sequence>
</xs:complexType>
<xs:complexType name="PlaceType">
  <xs:choice>
    <xs:element name="code" type="xs:string"/>
    <xs:sequence>
      <xs:element name="street" type="xs:string"/>
      <xs:element name="city" type="xs:string"/>
    </xs:sequence>
  </xs:choice>
</xs:complexType>
<xs:element name="settings" type="SettingsType"/>
<xs:element name="track" type="TrackType"/>
<xs:element name="place" type="PlaceType"/>
```

imports as

```
model Settings {
  units string
  zoom  int32?

  @@xsd(all)
}

model Track {
  name      string
  lat_group LatGroup[]

  model LatGroup { lat float64  lon float64 }
}

union Place = string | StreetGroup

model StreetGroup {
  street string
  city   string

  @@xsd(root: false)
}
```

reporting the `lat`/`lon` sequence, the `code` branch's name, and the `street` branch's model
(SCH2403 each). A named `group` or `attributeGroup` expands in place wherever it is referenced; a
group reference that repeats becomes a model named after the group, held by a field of the same
name (SCH2403). The xsd target's own rendering of `map<K, V>` is recognized on the way back in and
becomes `map<K, V>` again, not a model.

### Simple types

An `xs:list` simple type becomes `T[]` of its item type, with `@xsd(list)` so the xsd target
writes it back as a whitespace-separated list rather than a repeated element; `length`,
`minLength`, and `maxLength` on a restricted list become the list's `min` and `max`, and any other
facet on it is dropped (SCH2404). An item type that is itself a list imports as `string` (SCH2403),
and a repeated element of a list type becomes a list of lists (SCH2403).

An `xs:union` simple type becomes what its members have in common, reported (SCH2403) either way:
the one builtin they all lower to (`xs:int xs:short` gives `int32`), or, when every member is an
enumeration, one enum of all their values in order, each value once. A named union of enumerations
is a top-level enum of that name; an inline one is nested in the model that uses it. Any other
union imports as `string`.

```xml
<xs:simpleType name="Ints"><xs:list itemType="xs:int"/></xs:simpleType>
<xs:simpleType name="AnySize"><xs:union memberTypes="Size Extra"/></xs:simpleType>
```

given `Size` with the values `s` and `m` and `Extra` with `xl`, a field of `AnySize` holds
`enum AnySize { s m xl }` and a field `chest` of type `Ints` is `chest int32[] @xsd(list)`.

### Forms and includes

The xsd target writes elements qualified and attributes unqualified. A schema whose
`elementFormDefault` or `attributeFormDefault` says otherwise carries
`@xsd(element_form: "unqualified")` or `@xsd(attribute_form: "qualified")` on its schema, which
the xsd target writes back. `elementFormDefault` is `unqualified` when a schema does not set it, so
a schema that says nothing gets `@xsd(element_form: "unqualified")`. A `form` on one element or
attribute that differs from its schema's default has no Schemata equivalent and is dropped
(SCH2403), as are an included document's own form defaults when they differ from the including
document's (SCH2403).

An `xs:include` merges the included document into the including one, and includes of includes in
turn; an include cycle stops at the first document it would visit twice. An included document with
no `targetNamespace` is a chameleon: it takes the including document's namespace, references and
all, so `type="Foo"` written inside it means the includer's `Foo`. An included document that
declares another namespace is an error (SCH2401), and so is one that declares a namespace when the
including document has none. `xs:redefine` and `xs:override` are read as includes of the documents
they name, and the redefinitions themselves are dropped (SCH2405). A `schemaLocation` with `..`
segments is normalized, so one that climbs out of its directory still finds an input.

An unresolved include or type reference is an error (SCH2401), as are two elements lowering to the
same field. (An import that resolves nowhere is only a warning, as described at the top of this
section.) So is a simple type, group, or attribute group whose references lead back to itself, a
construct missing an attribute it cannot be read without (a `group` with no `name`, an `extension`
with no `base`), and a document whose `DOCTYPE` names an external DTD, which the importer refuses to
read. A `DOCTYPE` with only an internal subset is read, and nothing external it names is ever
loaded.

### What each construct becomes

| XSD construct | Imported as | Code |
|---|---|---|
| a named complex type | a model | SCH2403 when its name will not regenerate |
| a global element of a named type | the type's model, marked as a root | SCH2403 when its name will not regenerate |
| a global element with an anonymous type | a top-level model | SCH2403 when its name will not regenerate |
| a second global element of one type, one of a simple type, one of another XML namespace's type | nothing | SCH2405 |
| an anonymous complex type | a model nested under the element | |
| an element | a field; `T?` when optional, `T[]` when repeated | |
| an element with both a `type` and an inline type | a field of the `type` | SCH2403 |
| `maxOccurs="0"` | nothing | SCH2405 |
| an attribute | an `@xsd(attribute)` field | |
| a `default` with a Schemata literal | a default | |
| a `default` without one, or on a repeated element | nothing | SCH2403 |
| `fixed` | a default; nothing on a repeated element | SCH2405 |
| an enumeration | an enum | |
| a facet | a refinement, per the type table | SCH2404 when dropped |
| `xs:documentation` | a doc comment | |
| `xs:appinfo` | nothing, silently | |
| a nested sequence occurring once | its elements, flattened | |
| an optional or repeated nested sequence | a nested `<First>Group` model | SCH2403 |
| `xs:all` as a type's content | an `@xsd(all)` model | |
| `xs:all` through an extension base, or in a group in a sequence | a sequence, flattened | SCH2403 |
| a choice as a type's whole content | a union | SCH2403 when a branch name differs |
| a choice with a member that names the type or element it declares | a model with one optional field per branch, a list for a repeated one | SCH2403 |
| a sequence or `xs:all` branch of a choice | a top-level `<First>Group` model the union lists | SCH2403 |
| two branches of one type | a model per branch holding `value` | SCH2403 |
| an inline choice in a sequence | a `<Model>Choice` union, or one optional field per branch | SCH2403 |
| a group or attribute group reference | its content, in place | |
| a repeated group reference | a model named after the group | SCH2403 |
| an extension | the base's fields flattened in | SCH2403 |
| a complex restriction | its own content and the base's attributes | SCH2403 |
| simple content | a model with a `value` field | SCH2403 |
| an abstract type with members that an element or field names | a union of them | SCH2403 |
| an abstract type with members that nothing names | a model, no union | SCH2405 |
| a substitution group with members | a union of them | SCH2403 |
| a head with one member | that member's type | SCH2403 |
| an abstract type with no members | a model | SCH2405 |
| a substitution member with an inline, simple, or unresolved type | nothing | SCH2405 |
| `abstract` on a choice-only type | nothing | SCH2405 |
| `block`, `final`, `blockDefault`, `finalDefault` | nothing | SCH2405 |
| `xs:any` | an `@xsd(any)` string field | |
| `xs:any` as a branch of a union | nothing | SCH2405 |
| `xs:anyAttribute` | an `@xsd(any_attribute)` map field | |
| `mixed="true"` | an `@xsd(mixed)` text field | |
| `xs:anyType`, or an element with no type | an `@xsd(any_type)` string field | |
| a list simple type | an `@xsd(list)` list | |
| a list of lists | `string` | SCH2403 |
| a union simple type | its shared builtin, an enum of its values, or `string` | SCH2403 |
| a choice branch of a list type | a `string` member | SCH2405 |
| a choice branch with no type | a `string` member | SCH2404 |
| `elementFormDefault`, `attributeFormDefault` | `@xsd(element_form)`, `@xsd(attribute_form)` | |
| a `form` that differs from the default | nothing | SCH2403 |
| `xs:import` | an `import` of the schema it lowers to, when the output names a type from it | |
| `xs:include` | the included declarations, merged | |
| `xs:redefine`, `xs:override` | the named document, merged; the redefinitions dropped | SCH2405 |
| `xs:notation` | nothing | SCH2405 |
| an identity constraint, other than the map form | nothing | SCH2405 |
