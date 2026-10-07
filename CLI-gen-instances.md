# CLI: gen-instances

Generates CIM/RDF instance data (CGMES-compatible RDF/XML) from a CimPal Excel template in the "Advanced template" format. Use it to build small synthetic test models (for example conforming and non-conforming fixtures for shape development) without real grid data.

**GUI equivalent:** [[GUI-Generate-Instance-Data]]

## Synopsis

```
java -jar CimPal-CLI.jar gen-instances --template-xlsx <template.xlsx> --output <model.xml> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--template-xlsx <file>` | yes | none | CimPal Excel generation template |
| `--output <file>` | yes | none | Output RDF/XML file. The file name without extension becomes the model name in the header. |
| `--xml-base <uri>` | no | `http://iec.ch/TC57/CIM100` | Base URI of the model; must match the CGMES version |
| `--strip-prefixes` | no | off | Remove unused namespace prefix declarations |
| `--export-extensions` | no | off | Include columns marked as extensions (`IsExtension`) |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

`templateXlsx`, `output`, `xmlBase`, `stripPrefixes`, `exportExtensions`.

```json
{
  "templateXlsx": "my-network.xlsx",
  "output": "EQ.xml",
  "xmlBase": "http://iec.ch/TC57/CIM100",
  "stripPrefixes": true
}
```

## Template format

- A sheet named exactly `Config` with the namespace prefix to URI mappings (columns A, B, and C as Yes/No) and the class names to process (columns A and E).
- One sheet per class, named after the class (for example `ACLineSegment`), with property URIs as column headers and one object per data row. An `rdf:id` column must be present.

A blank template can be generated from an RDFS profile in the GUI's Generate Instance Data tab ([[GUI-Generate-Instance-Data]]).

## Examples

CGMES 3.0:

```
java -jar CimPal-CLI.jar gen-instances --template-xlsx my-network.xlsx --output EQ.xml
```

CGMES 2.4 with stripped prefixes:

```
java -jar CimPal-CLI.jar gen-instances --template-xlsx my-network.xlsx --output EQ.xml \
  --xml-base "http://iec.ch/TC57/2013/CIM-schema-cim16" --strip-prefixes
```

From config, previewing first:

```
java -jar CimPal-CLI.jar gen-instances --config gen-instances.json --dry-run
java -jar CimPal-CLI.jar gen-instances --config gen-instances.json
```

## Output

One RDF/XML file at `--output`. XML base values: CGMES 3.0 `http://iec.ch/TC57/CIM100`, CGMES 2.4 `http://iec.ch/TC57/2013/CIM-schema-cim16`, stable CIM `https://cim.ucaiug.io/ns`.

Fixture loop for the GUI's rule test: generate a conforming and a non-conforming file, zip each into `<suite>\<rule's sh:name>\Conform\` and `...\NonConform\`, then run the rule test in the GUI.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Instance data generated |
| 2 | Bad input: file not found, required option missing |
| 3 | Internal error (Excel parse, model building or write failure) |

## Pitfalls

- The `Config` sheet must be named exactly `Config`, and class sheets exactly after the class.
- A wrong `--xml-base` produces a model for the wrong CGMES version.
- Extension columns are skipped unless `--export-extensions` is set.

## Full reference

[docs/cli/gen-instances.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/gen-instances.md)
