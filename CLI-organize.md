# CLI: organize

Reorganises SHACL constraint files according to an Excel mapping template: constraints from one or more input files are split into multiple output files, each with its own namespace, group and canonical ordering. Use it to restore canonical formatting after manual edits, or to lay out generated shapes in a versioned structure.

**GUI equivalent:** [[GUI-Constraints-Operations]] (SHACL organizer)

## Synopsis

```
java -jar CimPal-CLI.jar organize --shacl-files <f1,f2,...> --template-xlsx <template.xlsx> --output-dir <dir> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--shacl-files <list>` | yes | none | Comma-separated SHACL `.ttl` or `.rdf` files, loaded as one combined shapes graph |
| `--template-xlsx <file>` | yes | none | Excel mapping template defining the output structure |
| `--output-dir <dir>` | yes | none | Root folder for the reorganised files; created if missing |
| `--xml-base <uri>` | no | empty | Base URI for loading `.rdf` SHACL files; leave empty for Turtle |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

`shaclFiles` (array), `templateXlsx`, `outputDir`, `xmlBase`.

```json
{
  "shaclFiles": ["raw/EQ.ttl", "raw/TP.ttl"],
  "templateXlsx": "organize-template.xlsx",
  "outputDir": "organized"
}
```

## Template format

One row per constraint:

| Column | Content |
|---|---|
| A | Constraint name; must match the `sh:name` in the loaded shapes |
| B | Sub-directory inside `--output-dir` |
| C | Output file name, without extension |
| D | Namespace prefix of the output file |
| E | Namespace URI of the output file; the value `skip` excludes the constraint |
| F | Base URI of the output file |
| G | Group URI |
| H | Group name |

This is the same template the GUI's SHACL organizer uses.

## Examples

```
java -jar CimPal-CLI.jar organize --shacl-files raw/EQ.ttl,raw/TP.ttl \
  --template-xlsx organize-template.xlsx --output-dir organized
```

```
java -jar CimPal-CLI.jar organize --config organize.json --dry-run
java -jar CimPal-CLI.jar organize --config organize.json
```

Typical chain: [[CLI-rdfs2shacl]], hand edits, `organize`, then [[CLI-validate]] against data.

## Output

Turtle files under `--output-dir`, laid out as the template says. Each constraint is copied with its related statements (property shapes, SPARQL queries, group links, blank nodes).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Reorganised |
| 2 | Bad input: file not found, required option missing |
| 3 | Internal error (parse or write failure) |

## Pitfalls

- Constraints named in the template but not found in the inputs are silently skipped, so a misspelt name in column A produces no output and no error.
- Constraints are matched by `sh:name`, not by shape URI.
- Existing output files are overwritten.

## Full reference

[docs/cli/organize.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/organize.md)
