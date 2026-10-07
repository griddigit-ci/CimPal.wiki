# CLI: compare

Compares two RDF files, either RDFS profiles or SHACL shape files (or any RDF graph), and reports what changed. Use it for profile version audits, shape-set reviews and change documentation.

**GUI equivalent:** [[GUI-RDF-Comparison]]

## Synopsis

```
java -jar CimPal-CLI.jar compare --file-a <before> --file-b <after> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--file-a <file>` | yes | none | Reference ("before") file |
| `--file-b <file>` | yes | none | Changed ("after") file |
| `--compare-type` | no | `auto` | `auto` (`.ttl` means `shacl`, `.rdf` means `rdfs`), `rdfs`, `rdfs-cimtool` (RDFS with CIMTool-style merged OWL artefacts), `shacl` (universal graph comparison) |
| `--normalize-cim-version` | no | off | Rename the `cim` namespace in file B to match file A before comparing (e.g. CIM16 vs CIM17) |
| `--normalize-profile-ns` | no | off | Rename the profile's own namespace in file B to match file A |
| `--ns-prefix <s>` | no | empty | Prefix to normalise when `--normalize-profile-ns` is set |
| `--output <file>` | no | stdout | `.xlsx` for Excel, any other extension for CSV |
| `--format` | no | `text` | stdout format: `text`, `json`, `csv`. Ignored when `--output` is set. |
| `--stats` | no | off | Resource usage report, see [[CLI-Overview]] |
| `--summary-file <file>` | no | none | Also write the JSON result to a file (works together with `--output`) |
| `--violations-exit-code <0..255>` | no | `1` | Exit code when differences are found |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

`fileA`, `fileB`, `compareType`, `normalizeCimVersion`, `normalizeProfileNs`, `nsPrefix`, `output`, `format`, `stats`, `summaryFile`, `violationsExitCode`.

```json
{
  "fileA": "EQ-v2024.rdf",
  "fileB": "EQ-v2026.rdf",
  "compareType": "rdfs",
  "normalizeCimVersion": false,
  "output": "profile-diff.xlsx"
}
```

## Examples

Two RDFS profile versions to stdout:

```
java -jar CimPal-CLI.jar compare --file-a EQ-v2024.rdf --file-b EQ-v2026.rdf
```

SHACL shape sets as JSON, with differences treated as data:

```
java -jar CimPal-CLI.jar compare --file-a QoCDC-v1.ttl --file-b QoCDC-v2.ttl \
  --compare-type shacl --format json --violations-exit-code 0 > diff.json
```

Profiles across CIM versions, to Excel:

```
java -jar CimPal-CLI.jar compare --file-a EQ-cim16.rdf --file-b EQ-cim17.rdf \
  --normalize-cim-version --output diff.xlsx
```

## Output

Each difference has `item` (URI of the class, property or association), `rdfType`, `property`, `valueA`, `valueB`. A value of `(not present)` on one side is an addition or deletion; two different values are a modification.

- **text:** pipe-separated table ending in a total line.
- **json:** `{"schema":"cimpal-compare-result/1","fileA":...,"fileB":...,"compareType":...,"totalDifferences":N,"differences":[...]}`.
- **csv:** header `item,rdfType,property,valueA,valueB`.
- **`.xlsx`:** one sheet, headers in row 1.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | No differences |
| 1 | Differences found (changeable with `--violations-exit-code`) |
| 2 | Bad input: file not found, unsupported format |
| 3 | Internal error, including out of memory |

## Pitfalls

- Comparing profiles of different CIM versions without `--normalize-cim-version` buries real changes under thousands of namespace-only differences.
- Use `rdfs` for profile diffs and `shacl` for shape sets; `auto` decides from the extension, which is wrong for a `.rdf` that is not a profile.
- `--format` is ignored when `--output` is given.

## Full reference

[docs/cli/compare.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/compare.md)
