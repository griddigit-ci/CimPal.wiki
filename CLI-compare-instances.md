# CLI: compare-instances

Compares two sets of CGMES instance-data files (each set merged into one graph) and reports the differences. Use it to audit what changed between two model submissions, or to verify that a conversion or transformation kept all data.

**GUI equivalent:** [[GUI-Dataset-Comparison]]

## Synopsis

```
java -jar CimPal-CLI.jar compare-instances --models-a <f1,f2,...> --models-b <g1,g2,...> [options]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--models-a <list>` | yes | none | Comma-separated files of the first ("before") set |
| `--models-b <list>` | yes | none | Comma-separated files of the second ("after") set |
| `--xml-base <uri>` | no | `http://iec.ch/TC57/CIM100` | Base URI for RDF/XML. For CGMES 2.4 use `http://iec.ch/TC57/2013/CIM-schema-cim16`. |
| `--ignore-sv` | no | off | Ignore state-variable objects (`SvVoltage`, `SvPowerFlow`, `SvInjection`, `SvStatus`, `SvSwitch`, `SvTapStep`, `SvShuntCompensatorSections`, `TopologicalIsland`) |
| `--ignore-tp` | no | off | Ignore topology objects |
| `--ignore-dl` | no | off | Ignore diagram-layout objects |
| `--output <file>` | no | stdout | `.xlsx` for Excel, any other extension for CSV |
| `--format` | no | `text` | stdout format: `text`, `json`, `csv`. Ignored when `--output` is set. |
| `--stats` | no | off | Resource usage report, see [[CLI-Overview]] |
| `--summary-file <file>` | no | none | Also write the JSON result to a file |
| `--violations-exit-code <0..255>` | no | `1` | Exit code when differences are found |
| `--dry-run` | no | off | Print the resolved configuration and exit |

Input files may be `.xml`, `.rdf`, `.ttl` or `.zip`.

## Config-file keys

`modelsA`, `modelsB` (arrays), `xmlBase`, `ignoreSv`, `ignoreTp`, `ignoreDl`, `output`, `format`, `stats`, `summaryFile`, `violationsExitCode`.

```json
{
  "modelsA": ["before/EQ.xml", "before/TP.xml", "before/SV.xml"],
  "modelsB": ["after/EQ.xml", "after/TP.xml", "after/SV.xml"],
  "ignoreSv": true,
  "output": "diff.xlsx"
}
```

## Examples

Compare two full sets:

```
java -jar CimPal-CLI.jar compare-instances \
  --models-a before/EQ.xml,before/TP.xml,before/SV.xml \
  --models-b after/EQ.xml,after/TP.xml,after/SV.xml
```

Equipment only, ignoring re-simulated state and topology:

```
java -jar CimPal-CLI.jar compare-instances --models-a v1/EQ.xml --models-b v2/EQ.xml \
  --ignore-sv --ignore-tp --output eq-diff.xlsx
```

JSON for CI:

```
java -jar CimPal-CLI.jar compare-instances --models-a a/EQ.xml --models-b b/EQ.xml --format json > diff.json
```

## How it compares

Two passes over the merged graphs: objects of A are checked against B (additions and modifications), then objects of B against A (deletions). Power-flow results (`SvVoltage`, `SvPowerFlow` and so on) are compared by value with a numeric tolerance, not by string.

## Output

Same structure as [[CLI-compare]]: text table, CSV, Excel, or JSON `{"schema":"cimpal-compare-instances-result/1","totalDifferences":N,"differences":[...]}` (plus `stats` with `--stats`).

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Sets are identical |
| 1 | Differences found (changeable with `--violations-exit-code`) |
| 2 | Bad input: file not found, no files given |
| 3 | Internal error, including out of memory |

## Pitfalls

- Comparing two EQ snapshots from different time steps almost always needs `--ignore-sv`.
- A wrong `--xml-base` makes both sides load wrongly and can report everything as different.
- Large sets are merged in memory; size the heap accordingly and use `--stats` to check.

## Full reference

[docs/cli/compare-instances.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/compare-instances.md)
