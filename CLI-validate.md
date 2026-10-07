# CLI: validate

Runs SHACL validation of CIM/CGMES model files against SHACL constraint files and writes an Excel report (plus optional Turtle validation reports and a JSON summary). Use it for nightly or CI quality checks of CGMES datasets.

**GUI equivalent:** [[GUI-SHACL-Validation]]. (The SHACL rule test against Conform/NonConform models is GUI-only and not part of this command.)

## Synopsis

```
java -jar CimPal-CLI.jar validate --config <run.json> [flags]
java -jar CimPal-CLI.jar validate --workflow mapping --mapping-csv <csv> --models <dir>
    --constraints-root <dir> --output <dir> [flags]
```

## Workflows

| Workflow | What it does |
|---|---|
| `mapping` (default) | Reads a CSV mapping that links model files to constraint files, validates each row and writes one aggregated Excel report plus ZIP bundles. |
| `timestamped` | Like `mapping`, but groups model files by the timestamp in their file names, runs the mapping per timestamp, and writes a report per timestamp, an aggregate summary and optionally a delta workbook against a previous run. |

The mapping CSV has three columns, no header needed: (1) comma-separated model file names relative to `--models` (or GitHub raw URLs), (2) constraint `.ttl` path relative to `--constraints-root`, (3) a free-text label for the report.

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--workflow` | no | `mapping` | `mapping` or `timestamped`. Anything else is exit 2 (`manual` was removed). |
| `--mapping-csv <file>` | yes | none | The CSV mapping file |
| `--models <dir>` | yes | none | Root folder of the model files (ZIP, XML); mapping entries resolve against it |
| `--constraints-root <dir>` | yes | none | Root folder of the constraint files |
| `--output <dir>` | yes | none | Folder for the Excel report, ZIPs and Turtle reports; created if missing |
| `--datatype-map` | no | `CGMES30NC25` | Preset `CGMES30NC25`, `CGMES30NC24`, `CGMES24NC22`, or a path to a `.properties` file |
| `--xml-base <uri>` | no | `http://iec.ch/TC57/CIM100` | Base URI for relative URIs in RDF/XML |
| `--engine` | no | `APACHE_JENA` | `APACHE_JENA`, `PYSHACL`, `PYSHACL_OXIGRAPH`, `RUST_SHACL` (the last three are experimental and need Python packages) |
| `--workers <n>` | no | `0` | Worker threads; `0` sizes them from the heap (about one per 6 GB, max 12) |
| `--max-results <n>` | no | `0` | Cap SHACL results per constraint; `0` is unlimited |
| `--format` | no | `text` | `text` or `json` |
| `--export-turtle` | no | off | Also write `*__report.ttl` validation reports next to the Excel report |
| `--samples <n>` | no | `3` when JSON is produced, else `0` | Focus-node samples per shape group in the JSON; `0` removes per-shape detail; a positive value switches on `--export-turtle` |
| `--previous-comparison <xlsx>` | no | none | Comparison workbook of a previous timestamped run, for the delta sheet |
| `--incremental-timestamps` | no | off | Timestamped only: reuse unaffected Jena findings between consecutive timestamps |
| `--stats` | no | off | Resource usage report, see [[CLI-Overview]] |
| `--summary-file <file>` | no | none | Also write the JSON result to a file |
| `--violations-exit-code <0..255>` | no | `1` | Exit code used when violations are found |
| `--dry-run` | no | off | Print the resolved configuration and exit |

## Config-file keys

| Flag | Config key |
|---|---|
| `--workflow` | `workflow` |
| `--mapping-csv` | `mappingCsv` |
| `--models` | `modelsDir` |
| `--constraints-root` | `constraintsRoot` |
| `--output` | `outputDir` |
| `--datatype-map` | `datatypeMap` |
| `--xml-base` | `xmlBase` |
| `--engine` | `engine` |
| `--workers` | `workers` |
| `--max-results` | `maxResultsPerConstraint` |
| `--format` | `format` |
| `--export-turtle` | `exportTurtle` |
| `--samples` | `samples` |
| `--previous-comparison` | `previousComparison` |
| `--stats` | `stats` |
| `--summary-file` | `summaryFile` |
| `--violations-exit-code` | `violationsExitCode` (must be a JSON integer) |

`--incremental-timestamps` has no config key; pass it as a flag.

```json
{
  "_comment": "Nightly CGMES 3.0 validation",
  "workflow": "mapping",
  "mappingCsv": "mapping.csv",
  "modelsDir": "models",
  "constraintsRoot": "constraints",
  "outputDir": "output",
  "datatypeMap": "CGMES30NC25",
  "xmlBase": "http://iec.ch/TC57/CIM100",
  "maxResultsPerConstraint": 0
}
```

## Examples

Mapping workflow from a config file, JSON for CI:

```
java -jar CimPal-CLI.jar validate --config nightly.json --format json > result.json
```

Flags only (bash line continuation shown):

```
java -jar CimPal-CLI.jar validate --workflow mapping \
  --mapping-csv /data/mapping.csv --models /data/models \
  --constraints-root /data/constraints --output /data/output \
  --datatype-map CGMES30NC25
```

Scheduler-friendly run where findings are data, with a summary file and resource statistics:

```
java -jar CimPal-CLI.jar validate --config nightly.json \
  --summary-file out/summary.json --violations-exit-code 0 --stats
```

Preview what would run, or do a quick check:

```
java -jar CimPal-CLI.jar validate --config nightly.json --dry-run
java -jar CimPal-CLI.jar validate --config nightly.json --max-results 10
```

## Datatype map and XML base

The datatype map types the CIM literals. Without the right one, numeric and boolean constraints silently pass because values stay plain strings. Use `CGMES30NC25` for current CGMES 3 work and `CGMES24NC22` for CGMES 2.4.

XML base values: CGMES 3.0 `http://iec.ch/TC57/CIM100` (default), CGMES 2.4 `http://iec.ch/TC57/2013/CIM-schema-cim16`, stable CIM `https://cim.ucaiug.io/ns`. A wrong base makes models load empty or rules that should fire stay silent.

## Output

- `validation_report__<date>_<time>.xlsx` in the output folder (always), ZIP bundles, and with `--export-turtle` one `*__report.ttl` per row.
- With `--format json`, stdout holds one document:

```json
{
  "schema": "cimpal-validate-summary/1",
  "run": { "timestamp": "...", "workflow": "mapping", "inputs": {}, "options": {} },
  "totals": { "conforming": 5, "violations": 42, "errors": 0, "total": 47 },
  "hasViolations": true,
  "shapes": [
    { "shapeId": "...", "constraint": "sh:MinCountConstraintComponent",
      "path": "...", "count": 15, "sampleFocusNodes": ["..."] }
  ],
  "report": "C:/Data/output/validation_report__20260918_103045.xlsx"
}
```

`totals` counts mapping rows. `shapes` appears when `--samples` is above 0 and is built from the Turtle reports. `report` is the Excel path.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Validated, no violations |
| 1 | Violations found (changeable with `--violations-exit-code`), see the report |
| 2 | Bad input: missing file or option, unknown workflow |
| 3 | Internal error, including out of memory |

A row that ends with an error (unreadable model, failed remote `owl:imports`) keeps exit 1 even with `--violations-exit-code 0`.

## Pitfalls

- Wrong `--xml-base` or `--datatype-map`: models appear empty or constraints silently pass. Check these first when results look too clean.
- `--max-results 10` marks shapes as partial; do not use it for official runs.
- `--workers 0` is memory-aware; lower it if you hit out of memory (each worker holds a full combined graph).
- Do not use `2>&1` when capturing JSON from stdout.
- `--samples` above 0 turns on Turtle report export; `--samples 0` keeps the JSON small.
- Experimental engines need Python (`pip install "pyshacl[oxigraph]" shacl`); the Docker image has none.
- Only `APACHE_JENA` is validated for production runs.

## Full reference

[docs/cli/validate.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/validate.md)
