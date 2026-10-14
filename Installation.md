## Homebrew

On macOS (Apple silicon or Intel) and Linux x64 (glibc 2.34 or later), Homebrew is the short way:

```text
brew install msbolton/schemata/schemata
```

The formula installs the same binary the releases page attaches and is bumped by every release;
`brew upgrade schemata` moves to the latest one.

## Release downloads

Each release on the [releases page](https://github.com/msbolton/Schemata/releases) attaches a
native binary per platform and the jar:

| Asset | Runs on |
|---|---|
| `schemata-<version>-linux-x64.tar.gz` | Linux, x86-64 (glibc 2.34 or later) |
| `schemata-<version>-macos-arm64.tar.gz` | macOS 12 or later, Apple silicon |
| `schemata-<version>-macos-x64.tar.gz` | macOS 12 or later, Intel |
| `schemata-<version>-windows-x64.zip` | Windows, x86-64 (`schemata.exe`) |
| `schemata-<version>.jar` | any JDK 21 or later, with `java -jar` |

For example, on an Apple silicon Mac:

```text
curl -LO https://github.com/msbolton/Schemata/releases/download/v<version>/SHA256SUMS
curl -LO https://github.com/msbolton/Schemata/releases/download/v<version>/schemata-<version>-macos-arm64.tar.gz
tar -xzf schemata-<version>-macos-arm64.tar.gz
./schemata --version
```

The binaries need no JDK. A binary downloaded through a browser on macOS is quarantined by
Gatekeeper; `xattr -d com.apple.quarantine schemata` clears it, and the `curl` route above does
not trigger it.

## Checking a download

`SHA256SUMS` on the same release page lists every asset; check a download against it with:

```text
sha256sum -c SHA256SUMS --ignore-missing          # Linux
shasum -a 256 -c SHA256SUMS --ignore-missing      # macOS
certutil -hashfile schemata-<version>-windows-x64.zip SHA256   # Windows, compare by eye
```

## The jar

The jar runs anywhere a JDK 21 or later does, and behaves exactly like the native binaries:

```text
java -jar schemata-<version>.jar --version
```

Every command on these pages is written `schemata …`; with the jar, read it as
`java -jar schemata-<version>.jar …`.

## Building from source

From a checkout of [the repository](https://github.com/msbolton/Schemata), with JDK 21 or later:

- `./gradlew :schemata-cli:installDist` puts a `schemata` script under
  `schemata-cli/build/install/schemata/bin/`.
- `./gradlew build` produces a runnable jar at `schemata-cli/build/libs/schemata-<version>.jar`.
- With `JAVA_HOME` (or `GRAALVM_HOME`) pointing at a GraalVM JDK 21,
  `./gradlew :schemata-cli:nativeCompile` builds the native binary at
  `schemata-cli/build/native/nativeCompile/schemata`.

An untagged build prints `X.Y.Z-dev+<sha>` for `--version`; a release build prints its tag's
version.

## Editors

The language server ships inside the same binary (`schemata lsp`). [Editor support](Editor-Support)
covers the VS Code and Zed extensions that start it.

Next: [Getting started](Getting-Started).
