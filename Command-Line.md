`schemata` has eleven commands: `init`, `compile`, `check`, `import`, `targets`, `config`, `fmt`,
`upgrade`, `diff`, `migrate`, and `lsp`. This section covers `init`, `compile`, `check`, `targets`,
`config`, `fmt`, `upgrade`, and `lsp`; `import` is [Importing](Importing), `diff` [Evolving a
schema](Evolving-a-Schema), and `migrate` [Migrating a database](Migrating-a-Database). The
`schemata.toml` file that `config` prints is [Project configuration](Project-Configuration).

`compile <paths>...` compiles to `--out` (default `out`), for `--target` (a comma-separated list;
default `proto`, `sql`, `xsd`, `jsonschema`, and `openapi`), reporting diagnostics in `--format`
(`human`, to stderr, or `json`, to stdout), colored per `--color` (`auto`, `always`, or `never`),
and treating every warning as an error under `--strict`, which also reports any field, enum value,
union member, or operation left with an implicit ordinal. The openapi target writes nothing for a
schema without a service. A path may be a file or a directory, walked recursively for `.schemata`
files. `--proto-layout schema|type` chooses the Protobuf file layout: `schema`, the default, writes
one file per schema or reference cycle, and `type` writes one file per type in its own schema's
package directory, sharing a file only between types that reference each other in a cycle
([Attributes](Attributes)). It is a usage error when `--target` leaves `proto` out. `diff` takes the
same option for the packages of the gRPC method paths it reports ([Evolving a
schema](Evolving-a-Schema)). Every one of these options can take its default from a `schemata.toml`
found from the working directory upward, and the paths can be left out when the file's `[sources]`
names them; `--config FILE` reads that file instead, and `--no-config` ignores any ([Project
configuration](Project-Configuration)).

`check <paths>...` takes the same options except `--out`; it reports every diagnostic `compile`
would, for every target, without writing anything.

`targets` lists the targets, the attribute keys each accepts, and the diagnostic codes each can
report, under `--format` (`human` or `json`).

`config` prints the settings `schemata.toml` resolves to, each with the line of the file it came
from or `default`, and the attributes the file adds to the schemas it is given or that `[sources]`
names; [Project configuration](Project-Configuration) describes it.

`init [DIR]` writes a starter `schemata.toml` in `DIR` (default: the working directory): every key
commented out at its default with a line on what it sets, and `[sources] paths` naming the
directories that hold schema files. It never overwrites a file; when `DIR` has one, it says so and
exits 1 ([Project configuration](Project-Configuration)).

`schemata fmt PATHS...` rewrites schema files in the canonical layout and names each file it
changed; `schemata fmt --check PATHS...` writes nothing, prints a diff for each file that would
change, and exits 1 if any would, which is how CI keeps a repository formatted. Comments are kept:
one on its own line stays above the element that follows it, and a comment at the end of a line
stays on that line (after the element, or after the opening brace). Long lines are never wrapped,
except that an operation's binding moves to a line of its own ([Services](Services)). Doc-comment
text keeps its indentation beyond one space after `///`. A file that does not parse is reported like
`check` would and left untouched.

`schemata upgrade PATHS...` rewrites 1.x files in the 2.0 syntax, in place, and names each file it
changed; a file that already reads as 2.0 is left alone and not named. It takes `--check`,
`--format`, and `--color` exactly as `fmt` does, with the same exit codes, so `schemata upgrade
--check .` in CI fails while any 1.x file is left. Doc comments and line comments are kept. Each
name it renames because 2.0 keeps it as a keyword is reported as a warning (SCH0009), and a file it
cannot convert is reported and left untouched. [Upgrading from 1.x](Upgrading-from-1x) lists every
rewrite it makes, what it cannot convert, and the one change of meaning that comes with 2.0.

`lsp` runs the language server for an editor; [Editor support](Editor-Support) describes it. It
takes no options and writes nothing but protocol messages to stdout.

The exit code tells you what happened without reading the output: `0` when there is nothing to
report, `2` when every diagnostic is a warning, and `1` when any diagnostic is an error, or the
command line itself was wrong.

A human report goes to stderr, one diagnostic at a time, followed by a summary line. This is
`schemata check contacts.schemata` run against the `examples/contacts` file, shortened here; the
run reported eight warnings in total.

```text
warning[SCH2001] (lossy) (proto): enum 'Kind': proto3 requires a zero value; synthesized KIND_UNSPECIFIED = 0
 --> contacts.schemata:4:6
  |
4 | enum Kind { personal work }
  |      ^^^^
  = help: keep the synthesized zero value; proto3 reads an unset enum as 0

warning[SCH2105] (lossy) (sql): field 'Contact.tags': refinements on string[] { max 20 } are not enforced by Postgres
  --> contacts.schemata:14:3
   |
14 |   tags  string[] { max 20 }
   |   ^^^^^^^^^^^^^^^^^^^^^^^^^
   = help: use `@sql(strategy: table)` so the elements become rows with their own constraints

0 errors, 8 warnings
```

A JSON report is one document on stdout: the diagnostics, the files `compile` wrote, the targets it
skipped because they had errors, and the exit code. `check` never writes, so `written` and `skipped`
are always empty, as they are below. This is the same run as `--format json`, reformatted for
reading here and with the diagnostics array shortened to its first entry:

```json
{
  "diagnostics": [
    {
      "code": "SCH2001",
      "severity": "warning",
      "category": "lossy",
      "promoted": false,
      "target": "proto",
      "message": "enum 'Kind': proto3 requires a zero value; synthesized KIND_UNSPECIFIED = 0",
      "help": "keep the synthesized zero value; proto3 reads an unset enum as 0",
      "span": {"file": "contacts.schemata", "startLine": 4, "startColumn": 6, "endLine": 4, "endColumn": 9}
    }
  ],
  "written": [],
  "skipped": [],
  "exitCode": 2
}
```

A span's lines and columns count from 1 and its end is inclusive: `endColumn` is the column of the
span's last character, so `Kind` above runs from column 6 to 9. Columns count Unicode code points,
so an emoji is one column. A diagnostic at the end of input is one column wide and sits one column
past the last character.

`schemata --version` prints the compiler's version and exits.
