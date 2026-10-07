# CLI: excel2shacl

Generates SHACL constraint shapes from an Excel sheet of constraint definitions plus an RDFS profile that supplies the class and attribute vocabulary. Use it for spreadsheet-driven authoring of value constraints.

**GUI equivalent:** [[GUI-Constraints-Operations]]

## Synopsis

```
java -jar CimPal-CLI.jar excel2shacl --rdfs-file <profile.rdf> --excel-file <constraints.xlsx> --output <shapes.ttl> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--rdfs-file <file>` | yes | none | RDFS profile `.rdf` file |
| `--excel-file <file>` | yes | none | Excel `.xlsx` with the constraint definitions |
| `--output <file>` | yes | none | Output Turtle `.ttl` file |
| `--ns-prefix <s>` | no | empty | Namespace prefix for the generated shapes (for example `eu-nc`) |
| `--ns-uri <uri>` | no | empty | Namespace URI for the generated shapes (for example `https://cim.ucaiug.io/ns/nc#`) |
| `--cims-namespace <uri>` | no | `http://iec.ch/TC57/1999/rdf-schema-extensions-19990926#` | CIMS extensions namespace |
| `--cim-namespace <uri>` | no | `http://iec.ch/TC57/CIM100#` | CIM namespace; for CGMES 2.4 use `http://iec.ch/TC57/2013/CIM-schema-cim16#` |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

| Flag | Key |
|---|---|
| `--rdfs-file` | `rdfsFile` |
| `--excel-file` | `excelFile` |
| `--output` | `output` |
| `--ns-prefix` | `nsPrefix` |
| `--ns-uri` | `nsUri` |
| `--cims-namespace` | `cimsNamespace` |
| `--cim-namespace` | `cimNamespace` |

```json
{
  "rdfsFile": "EQ.rdf",
  "excelFile": "constraints.xlsx",
  "output": "constraints.ttl",
  "nsPrefix": "eu-nc",
  "nsUri": "https://cim.ucaiug.io/ns/nc#"
}
```

## Examples

```
java -jar CimPal-CLI.jar excel2shacl --rdfs-file EQ.rdf --excel-file constraints.xlsx \
  --output constraints.ttl --ns-prefix eu-nc --ns-uri "https://cim.ucaiug.io/ns/nc#"
```

From a config file, previewing first:

```
java -jar CimPal-CLI.jar excel2shacl --config excel2shacl.json --dry-run
java -jar CimPal-CLI.jar excel2shacl --config excel2shacl.json
```

CGMES 2.4:

```
java -jar CimPal-CLI.jar excel2shacl --rdfs-file EQ.rdf --excel-file constraints.xlsx --output out.ttl \
  --cim-namespace "http://iec.ch/TC57/2013/CIM-schema-cim16#"
```

## Excel format

The workbook has a data sheet at index 0 (one constraint per row; same format as the GUI's constraints tab) and an optional sheet named exactly `Config` with namespace prefix in column A and URI in column B. When the `Config` sheet is present its namespaces override the namespace flags; otherwise the flags are the fallback.

## Output

One Turtle file at `--output` containing `sh:PropertyShape` entries on matching `sh:NodeShape`s. These are explicit value constraints, a subset of what [[CLI-rdfs2shacl]] scaffolds.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Shape file generated |
| 2 | Bad input: file not found, required option missing |
| 3 | Internal error (RDFS parse or Excel read failure) |

## Pitfalls

- Base-profile (multi-tier inheritance) shapes are not supported in the CLI; use the GUI for that workflow.
- The option is `--excel-file`, not `--template-xlsx` (that name belongs to `organize` and `gen-instances`).
- Shape namespace URIs should end with `#` or `/`.
- Apply grouping and prefixes afterwards with [[CLI-organize]].

## Full reference

[docs/cli/excel2shacl.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/excel2shacl.md)
