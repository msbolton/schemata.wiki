`schemata lsp` is a language server: an editor starts it and talks to it over its standard input
and output. It reports the diagnostics `schemata check` reports about the schemas themselves, with
the same codes and help lines, as you type. It runs no target, so the target checks (the `SCH2...`
codes) stay with the command line; run `check` or `compile` for those.

In VS Code, install the Schemata extension from its releases page (a `.vsix` file; "Extensions:
Install from VSIX..."). Its 2.x releases read the 2.0 syntax and need `schemata` 2.0.0 or later on
your `PATH`, or the path to it in the `schemata.path` setting; keep a 1.x extension for a 1.x
compiler.

In Zed, clone [zed-schemata](https://github.com/msbolton/zed-schemata) and run "zed: install dev
extension" on the clone; building it needs Rust installed through rustup. Its 2.x releases need
`schemata` 2.0.0 or later too, and runs `schemata lsp` from your `PATH` or from the path you give it
under `binary.path`. The two options `roots` and `strict`, which the VS Code extension takes too, go
under `initialization_options` in Zed's settings:

```json
{
  "lsp": {
    "schemata": {
      "binary": { "path": "/path/to/schemata" },
      "initialization_options": { "roots": ["model"], "strict": true }
    }
  }
}
```

Zed highlights with a tree-sitter grammar, which lives in
[tree-sitter-schemata](https://github.com/msbolton/tree-sitter-schemata) and is checked against
this repository's own schema files. A 1.x file opened in either editor shows one error, SCH0008,
until `schemata upgrade` rewrites it.

Any other editor with a language-server client can run `schemata lsp` itself.

What the server does:

| You do | You get |
|---|---|
| Open or edit a file | Diagnostics for every file of its schema set, open or not |
| Go to definition | A type name goes to its declaration, across files; the alias in `cust.Customer` goes to the import; an import goes to the `schema` line of each file that declares it; an enum default goes to the value; the field a back-reference names in `@relation(…)` goes to that reference on the other model |
| Hover | The declaration's kind and qualified name, the rest of a field or alias as written, and the doc comment; on an operation, its line as `fmt` writes it, less attributes, and its doc comment; on a builtin type name such as `int32` or `list`, a one-line description |
| Find references | Every use of a declaration, field, enum value, schema, or import alias in its set |
| Rename | The declaration and every use, in one edit; a service or an operation too |
| Format document | The same result as `schemata fmt` |
| Outline | The schema, its models and other declarations (an inline shape or enum under its hoisted name), and their fields and values; each service, with its operations |

**Schema sets.** Imports name a schema, not a file, so the server has to know which files belong
together. By default a file's set is every `.schemata` file in its own directory. When one schema
is spread over nested directories, list its top directory in `schemata.roots` (paths relative to
the first workspace folder); everything beneath a root is then one set, and a file under several
roots belongs to the nearest. Two sets never see each other's declarations, so a repository can
hold several schemas, or two versions of one, side by side.

Make a root the directory that holds the schema, not the repository: every `.schemata` file
beneath a root joins its set, copies in build output included, and a second copy of a schema
turns every declaration in it into a duplicate. Hidden directories such as `.git` are skipped.

**While a file does not parse.** You spend most of your typing time with a file that is not yet
valid. The file shows its syntax errors and nothing else. Once a file has parsed, the rest of its
set keeps using the last version of it that did, so files that import it do not light up with
errors that are not theirs; a file that has never parsed contributes nothing until it does. Go to
definition, hover, references, the outline, and formatting pause for the broken file itself and
resume when it parses again. A definition or reference that another file finds inside the broken
one comes from that last parsed version, so its location can be off until the file parses again.
Rename waits until every file of the set parses.

**Rename.** Rename changes names in the schema and nothing else. It does not add `@proto(name)`,
`@sql(column)`, `@openapi(name)`, or any other override, so the emitted names change with it;
`schemata diff` tells you what that breaks on each target ([Evolving a schema](Evolving-a-Schema)).
A reserved name string and an existing override are text, not uses of the name, and stay as they
are. A schema cannot be renamed, and neither can an inline shape or enum, which has no name in the
source: rename its field, or give it one with `@name`. Rename refuses a name that is not an
identifier, is a keyword, or is already taken where the old name lives, and a declaration may not
take a builtin type name, `list`, or `map`. A service's new name must be UpperCamel and an
operation's lower_snake, and a service and a declaration of one schema may not take each other's
name. Rename also tries the rename before it answers, and refuses one that would:

- change what another name refers to, as when a nested model renamed to `Item` would capture the
  uses of a top-level `Item`;
- add an error, as when an import without an alias makes the new name ambiguous;
- leave a use behind, because a type that mentions the old name has an error of its own (as in
  `map<Strng, Customer>`) and so was never looked up; fix that type first;
- edit a file that is not open and has changed on disk since the server read it; try again.

**Settings.** `schemata.path` is the `schemata` binary to run (default: the one on `PATH`).
`schemata.roots` lists schema-set roots. `schemata.strict` reports every field, enum value, union
member, or operation left with an implicit ordinal as an error, as `--strict` does; unlike
`--strict`, it does not turn other warnings into errors.

In Zed the same options are `binary.path` and the `roots` and `strict` entries of
`initialization_options`, as shown above.

**Project file.** When the editor sends no `roots`, the server takes them from the `[sources]` of
the nearest `schemata.toml` at or above the first workspace folder: each path is a root, and the
files on disk that `exclude` matches join no set. When the editor sends no `strict`, the server
takes `[compile] strict`. Roots the editor sends win over the file's, but an empty `roots` list
counts as none, since editors such as VS Code send one when the user has set no roots. When the
editor sends both non-empty `roots` and `strict: true`, the file has nothing left to supply, and the
server does not read it at all. `strict` works as `--strict` does: the editor or the file can turn
it on, and the editor's `false` does not turn the file's off. The server watches the file: when it
is created, changed, or deleted, the server reads it again and checks every open file under the new
settings. A file that turns out to have errors leaves the last settings in force. The watch covers
the workspace folder and below; a file found above the folder is read when the server starts, so
restart the server after changing that one. A file with errors is ignored with one line in the
editor's log; `schemata check` reports the errors themselves ([Project
configuration](Project-Configuration)).
