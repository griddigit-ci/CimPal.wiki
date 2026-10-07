# CLI: manifest

Generates a DCAT/CGMES manifest Turtle (`.ttl`) file describing a folder or list of model files as a DCAT dataset. Some CGMES toolchains need this manifest next to the models.

**GUI equivalent:** [[GUI-Tools-Instance-Data-and-Models]] (manifest generation).

## Synopsis

```
java -jar CimPal-CLI.jar manifest --dir <folder> [--access-url <url>] [--output <file>]
java -jar CimPal-CLI.jar manifest --files <f1,f2,...> [--access-url <url>] [--output <file>]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--dir <folder>` | one of `--dir` / `--files` | none | Scan the folder for `.xml`, `.rdf` and `.ttl` model files |
| `--files <list>` | one of `--dir` / `--files` | none | Comma-separated model files to include |
| `--access-url <s>` | no | the `--dir` value, forward slashes | The `dcat:accessURL` written into the manifest |
| `--output <file>` | no | `manifest.ttl` in the parent of the models folder | Where to write the manifest |

There is no `--config` flag for this command. Under `serve`, `mcp` and `run` the same options are passed as JSON keys `dir`, `files`, `accessUrl` and `output`.

## Examples

From a folder (written to the parent folder as `manifest.ttl`):

```
java -jar CimPal-CLI.jar manifest --dir C:\Data\Grid\cimxml
```

From explicit files with an explicit output and access URL:

```
java -jar CimPal-CLI.jar manifest --files EQ.xml,TP.xml,SV.xml \
  --access-url "Instance/Belgovia/Grid/cimxml" --output manifest.ttl
```

## Output

One Turtle file. Typical layout, with the manifest one level above the models:

```
Grid/
  manifest.ttl
  cimxml/
    EQ.xml  TP.xml  SV.xml
```

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Manifest written |
| 2 | Bad input: no files found, folder missing |
| 3 | Internal error (parse or write failure) |

## Pitfalls

- With `--dir`, the default output goes to the parent of the folder, not inside it.
- The old root-level syntax `java -jar CimPal-CLI.jar --dir ...` no longer runs the command; always use `manifest --dir ...`.

## Full reference

[docs/cli/manifest.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/manifest.md)
