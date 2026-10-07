# CLI: CI pipeline recipes

A condensed set of copy-paste commands for running CimPal in a CI job or scheduled script. Replace the placeholders with your own paths. For the full annotated collection see [docs/cli/ci-pipeline.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/ci-pipeline.md). Background on options and exit codes is in [[CLI-Overview]].

## Variables

```bash
JAR=/opt/cimpal/CimPal-CLI.jar            # or use the Docker image, see [[CLI-Docker]]
MODELS_DIR=/data/models                   # model ZIP/XML files
MAPPING_CSV=/data/mapping.csv             # 3 columns: model files | constraint .ttl | label
CONSTRAINTS_ROOT=/data/constraints        # mapping entries resolve against this
OUTPUT_DIR=/data/output                   # created if missing
DATATYPE_MAP=CGMES30NC25                  # CGMES30NC25, CGMES30NC24, CGMES24NC22 or a .properties path
XML_BASE=http://iec.ch/TC57/CIM100        # CGMES 2.4: http://iec.ch/TC57/2013/CIM-schema-cim16
```

A wrong `XML_BASE` loads models empty; a wrong `DATATYPE_MAP` makes typed constraints pass silently.

## 1. Manifest (only if your toolchain needs it)

```bash
java -jar "$JAR" manifest --dir "$MODELS_DIR" --output "$OUTPUT_DIR/manifest.ttl" || exit $?
```

See [[CLI-manifest]].

## 2. Validate and capture JSON

Keep stdout (JSON) and stderr (progress) separate. Do not use `2>&1` into the JSON file.

```bash
java -jar "$JAR" validate --workflow mapping \
  --mapping-csv "$MAPPING_CSV" --models "$MODELS_DIR" \
  --constraints-root "$CONSTRAINTS_ROOT" --output "$OUTPUT_DIR" \
  --datatype-map "$DATATYPE_MAP" --xml-base "$XML_BASE" \
  --format json --export-turtle > "$OUTPUT_DIR/validation-result.json" 2> "$OUTPUT_DIR/validation.log"
EXIT=$?
```

PowerShell:

```powershell
java -jar $JAR validate --config run.json --format json > "$OUTPUT_DIR\validation-result.json" 2> "$OUTPUT_DIR\validation.log"
$EXIT = $LASTEXITCODE
```

Alternatively let the tool write the JSON file itself, which also works with the default text output:

```bash
java -jar "$JAR" validate --config run.json --summary-file "$OUTPUT_DIR/validation-result.json"
```

## 3. Decide what a violation means

```bash
case $EXIT in
  0) echo "No violations." ;;
  1) echo "Violations found; see $OUTPUT_DIR"; exit 1 ;;   # drop 'exit 1' to only warn
  2) echo "Bad input"; exit 2 ;;
  *) echo "Internal error (exit $EXIT)"; exit $EXIT ;;
esac
```

If your scheduler fails on any non-zero exit and you want findings as data, add `--violations-exit-code 0` and read `hasViolations` from the JSON. Errors (exit 2 or 3, or a row that failed to load) still fail the job.

## 4. Read the summary

```bash
jq '{conforming: .totals.conforming, violations: .totals.violations, errors: .totals.errors, report: .report}' result.json
```

```powershell
$r = Get-Content result.json | ConvertFrom-Json
"$($r.totals.violations) violating rows; report $($r.report)"
```

## 5. Timestamped runs (trend tracking)

```bash
java -jar "$JAR" validate --workflow timestamped \
  --mapping-csv "$MAPPING_CSV" --models "$MODELS_DIR" --constraints-root "$CONSTRAINTS_ROOT" \
  --output "$OUTPUT_DIR" --previous-comparison "$PREV_XLSX" --format json > result.json
```

Omit `--previous-comparison` on the first run. `PREV_XLSX` is the `validation_comparison__*.xlsx` of the previous run.

## 6. Quick spot check (not for official runs)

```bash
java -jar "$JAR" validate --config run.json --max-results 10 --format json > quick.json
```

## 7. Inspect data with SPARQL

```bash
java -jar "$JAR" sparql --models EQ.xml,TP.xml --query inspect.sparql --output inspection.xlsx
```

See [[CLI-sparql]].

## 8. Convert to sorted Turtle for git

```bash
java -jar "$JAR" convert --input EQ.xml --output EQ.ttl --xml-base "$XML_BASE" --sort
java -jar "$JAR" convert --input-files EQ.xml,TP.xml,SV.xml --output merged.ttl --xml-base "$XML_BASE" --sort
```

See [[CLI-convert]].

## 9. Generate and diff shapes and profiles

```bash
java -jar "$JAR" rdfs2shacl --rdfs-files EQ.rdf,TP.rdf --output-dir generated --rdfs-format 2020
java -jar "$JAR" compare --file-a EQ-old.rdf --file-b EQ-new.rdf --normalize-cim-version --output diff.xlsx
java -jar "$JAR" compare --file-a shapes-v1.ttl --file-b shapes-v2.ttl --compare-type shacl --format json > diff.json
```

`compare` exits 0 when identical and 1 when different, so it can gate a profile change. See [[CLI-rdfs2shacl]] and [[CLI-compare]].

## 10. Other commands in a CI context

```bash
java -jar "$JAR" organize --shacl-files raw/EQ.ttl --template-xlsx template.xlsx --output-dir organized
java -jar "$JAR" excel2shacl --rdfs-file EQ.rdf --excel-file constraints.xlsx --output constraints.ttl
java -jar "$JAR" gen-instances --template-xlsx fixtures.xlsx --output EQ-conform.xml --xml-base "$XML_BASE"
```

All three are implemented; see [[CLI-organize]], [[CLI-excel2shacl]], [[CLI-gen-instances]].

## 11. One pipeline file instead of many steps

```bash
java -jar "$JAR" run pipeline.json --dry-run
java -jar "$JAR" run pipeline.json --format json > pipeline-result.json
```

See [[CLI-run]]. For a scheduler such as Airflow, the repository also has a guide and examples under `docs/guide/airflow.md` and `integrations/airflow/`.

## Config-file version of a run

Copy `CimPal-CLI/configs/validate-mapping-cgmes30.json`, fill the placeholders, commit it next to the shapes and mapping, and run `java -jar "$JAR" validate --config my-run.json --format json > result.json`. The same config plus the same inputs gives the same result.
