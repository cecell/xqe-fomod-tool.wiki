```
fomod-tool validate <archive|folder> [--json] [--stop-patterns <file>] [--no-lint] [--strict]
fomod-tool lint <file.xml|archive|folder> [--json] [--no-schema] [--strict]
fomod-tool format <file.xml> [--indent N] [--write]
fomod-tool --version
```

Archives are anything libarchive reads: zip, 7z, rar, tar and others.

Exit codes:

| code | meaning |
|---|---|
| 0 | no errors (with `--strict`: no errors and no warnings) |
| 1 | problems found |
| 2 | usage or I/O error |

## validate

`validate` finds the FOMOD the way an install does: script discovery, the path prefix and file
lookups. It then reports everything that would go wrong, not only the first problem.

```
> fomod-tool validate MyMod.7z
MyMod.7z: script fomod\ModuleConfig.xml (XmlScript 5.0), loads in the installer
MyMod.7z:fomod\ModuleConfig.xml:37: error FOMOD020: Source file 'opts\missing.esp' is not in the archive (looked for 'opts\missing.esp').
1 error(s), 0 warning(s), 0 note(s)
```

Each line is `archive:file:line[:column]: severity CODE: message`.

`--json` prints the same report as the library's `validate_fomod` (see [[C ABI]]):

```json
{"valid":false,"loadable":true,"scriptPath":"fomod\\ModuleConfig.xml","scriptVersion":"5.0",
 "errors":1,"warnings":0,
 "diagnostics":[{"severity":"error","code":"FOMOD020","message":"...","file":"fomod\\ModuleConfig.xml","line":37,"column":0}]}
```

`--stop-patterns` takes a file holding either a JSON array of regular expressions or a game
file with a `stopPatterns` key, like fomod-installer's `skyrim.json`. Stop patterns only matter
for `script.xml` mods, where the installer finds the mod's root folder with them. The default
is the Skyrim set.

`--no-lint` turns off the style rules (the `LINT` codes).

## lint

`lint` runs these checks on one XML file, or on every `.xml` file in the `fomod` folder of an
archive or unpacked mod:

1. encoding;
2. well-formedness;
3. the schema, for `<config>` documents (`--no-schema` skips it);
4. the style rules.

It uses libxml2, the same engine as `xmllint`.

## format

`format` pretty-prints a file the way `xmllint --format` does: comments are kept and the output
is UTF-8. `--indent N` sets the indent width (default 2); `--indent 0` indents with tabs.
`--write` rewrites the file in place instead of printing it.

## Diagnostic codes

### Installer checks

| code | severity | meaning |
|---|---|---|
| FOMOD000 | info or warning | No installer script: the archive is installed as it is. A warning when a `fomod` folder exists. |
| FOMOD001 | warning | More than one installer script. Names the one used. |
| FOMOD002 | warning | A file is treated as the script only because its name *contains* `ModuleConfig.xml` or `script.xml`. |
| FOMOD003 | error | A root-level `script` or `script.txt` makes the installer try to load it as XML, which fails. |
| FOMOD004 | error | The script couldn't be read. |
| FOMOD005 | error | The stop patterns aren't valid regular expressions. |
| FOMOD010 | error | Not well-formed XML. |
| FOMOD011 | warning | A DOCTYPE is present. The installer rejects it when it validates the script. |
| FOMOD012 | error | `<config>` has no `xsi:noNamespaceSchemaLocation`, so no schema version can be found. |
| FOMOD013 | error | The schema location names an unsupported version. |
| FOMOD014 | error | Schema (XSD) violation. Every one is listed, with its position. |
| FOMOD015 | error | The installer can't load the script. Gives the installer's exact error. Info when FOMOD010 to FOMOD014 already explain it. |
| FOMOD016 | warning | Not valid UTF-8 and no byte order mark: non-ASCII text becomes U+FFFD. |
| FOMOD017 | warning | The installer ignores the XML declaration's encoding, and it disagrees with the bytes. |
| FOMOD020 | error | A `<file>` source isn't in the archive. |
| FOMOD021 | error | A `<file>` source is a folder. |
| FOMOD022 | warning | A `<folder>` source is empty or missing. |
| FOMOD023 | warning | An image isn't in the archive. |
| FOMOD024 | warning | A destination is absolute or climbs out with `..`. |
| FOMOD025 | error | A `<folder>` can't be installed ("Failed to install as folder"). |
| FOMOD026 | warning | `<moduleName>` is empty. |
| FOMOD030 | warning | A flag is tested but never set, so the condition can never be true. |
| FOMOD031 | info | A flag is set but never tested. |
| FOMOD032 | warning | Duplicate step, group or option names. Presets and saved choices select by name. |
| FOMOD033 | info | A SelectAtMostOne or SelectExactlyOne group has several Required options, so the installer changes its type. |
| FOMOD034 | error | `alwaysInstall` or `installIfUsable` is `1` or `0`: the schema allows it, the installer rejects it. |
| FOMOD035 | warning | `fomod/info.xml` isn't well-formed. |

### Style rules

On with `validate` (off with `--no-lint`), always on with `lint`.

| code | severity | meaning |
|---|---|---|
| LINT001 | info | Mixed CRLF and LF line endings. |
| LINT002 | info | Trailing whitespace. |
| LINT003 | info | Indentation mixes tabs and spaces. |
| LINT004 | info | No XML declaration. |
| LINT005 | warning | A `source` or `destination` has leading or trailing whitespace, which the installer keeps. |
| LINT006 | info | An option has an empty description. |
