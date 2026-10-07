# CLI Overview

The CimPal CLI is the headless entry point into CimPal's core logic. It runs validation, SPARQL, conversion, comparison and generation from a terminal, a script or a CI job, without the GUI. The same JAR also runs as a local HTTP daemon (`serve`) and as an MCP server for Claude (`mcp`).

## How to run

```
java -jar CimPal-CLI.jar <command> [options]
```

`CimPal-CLI.jar` is a fat JAR (every dependency inside) and needs Java 25 or later. Download it from the GitHub releases, or build it with `mvn -B -pl CimPal-CLI -am package -DskipTests`, which writes `CimPal-CLI/target/CimPal-CLI.jar`.

Without a local Java, use the Docker image (see [[CLI-Docker]]):

```
docker run --rm -v "C:\Data:/data" ghcr.io/griddigit-ci/cimpal:latest <command> [options]
```

Help is built in:

```
java -jar CimPal-CLI.jar --help
java -jar CimPal-CLI.jar validate --help
java -jar CimPal-CLI.jar --version
```

## Commands

| Command | Purpose | Page |
|---|---|---|
| `validate` | SHACL validation of CIM/CGMES models (mapping and timestamped workflows) | [[CLI-validate]] |
| `sparql` | Run a SPARQL SELECT query against model files | [[CLI-sparql]] |
| `manifest` | Generate a DCAT/CGMES manifest Turtle file | [[CLI-manifest]] |
| `convert` | Convert or merge RDF files (RDF/XML, Turtle, JSON-LD) | [[CLI-convert]] |
| `rdfs2shacl` | Generate SHACL shapes from RDFS CIM profiles | [[CLI-rdfs2shacl]] |
| `compare` | Diff two RDFS profiles or SHACL/RDF files | [[CLI-compare]] |
| `compare-instances` | Diff two sets of CIM instance-data files | [[CLI-compare-instances]] |
| `excel2shacl` | Generate SHACL from an Excel constraint sheet plus RDFS | [[CLI-excel2shacl]] |
| `organize` | Split and reorganise SHACL files per an Excel template | [[CLI-organize]] |
| `gen-instances` | Generate RDF/XML instance data from an Excel template | [[CLI-gen-instances]] |
| `run` | Run a declarative JSON pipeline of the commands above | [[CLI-run]] |
| `serve` | Local HTTP daemon with REST endpoints and an async job API | [[CLI-serve]] |
| `mcp` | Model Context Protocol server on stdio, for Claude Desktop | [[CLI-mcp]] |

Related pages: [[CLI-Docker]] (container image) and [[CLI-CI-Pipeline]] (CI recipes).

The SHACL rule test (Conform / NonConform models) is GUI-only; there is no CLI command for it. `validate --workflow manual` was removed and exits with code 2.

## Exit codes

Scripts and CI should check the exit code, not the text output.

| Code | Meaning |
|---|---|
| `0` | Success, nothing found (no violations, no differences) |
| `1` | Ran correctly and found violations (`validate`) or differences (`compare`, `compare-instances`). This is a result, not a failure. |
| `2` | Bad input: missing required option, file not found, unknown value |
| `3` | Internal error, including running out of memory. Details are on stderr. |

Exit 3 for out of memory prints one line on stderr (`[ERROR] Out of memory (max heap N MB) ...`). It is never reported as exit 1.

PowerShell:

```powershell
java -jar CimPal-CLI.jar validate --config run.json
if ($LASTEXITCODE -eq 1) { Write-Warning "Violations found" }
if ($LASTEXITCODE -ge 2) { throw "CimPal failed to run" }
```

bash:

```bash
java -jar CimPal-CLI.jar validate --config run.json
rc=$?
[ $rc -eq 1 ] && echo "Violations found"
[ $rc -ge 2 ] && { echo "Tool error"; exit $rc; }
```

## Config files

Every command except `manifest` and `run` accepts `--config <file>`, a JSON file holding the command's parameters. Rules:

- **Flags win.** An option given on the command line overrides the same key in the config file.
- **Keys starting with `_`** (`_comment`, `_note_workflow`, ...) are documentation and are ignored.
- **Relative paths** in a config file resolve against the config file's own folder, not the working directory.
- **Key names** are camelCase and differ from the flag names in places (for example `--models` is `modelsDir` for `validate`, and `--max-results` is `maxResultsPerConstraint`). Each command page has a flag-to-key table.
- Unknown keys are silently ignored, so check spelling when an option seems to have no effect.
- `--dry-run` (on commands that have it) prints the resolved configuration and exits without running.

Templates for most commands are in `CimPal-CLI/configs/` in the repository (`validate-mapping-cgmes30.json`, `validate-timestamped.json`, `sparql-query.json`, `convert.json`, `rdfs2shacl.json`, `compare.json`, `compare-instances.json`, `excel2shacl.json`, `organize.json`, `gen-instances.json`, and two pipelines). Replace the `REPLACE_WITH_PATH` placeholders before use.

## Output conventions

- **Progress and warnings go to stderr.** Errors are prefixed `[ERROR]`, warnings `[WARN]`.
- **With `--format json`, stdout contains only the JSON document.** Redirect it safely with `> result.json`. Do not merge stderr into the same file (`2>&1`), or progress lines corrupt the JSON.
- **Report files** (Excel, Turtle, CSV) are written only where you point `--output`/`outputDir` at. The CLI never writes to the working directory on its own.
- `validate --export-turtle` writes `.ttl` validation reports next to the Excel report.

JSON-capable commands: `validate`, `sparql`, `compare`, `compare-instances` (and `run --format json`). The documents carry a `schema` field such as `cimpal-validate-summary/1`.

## Common options on JSON-capable commands

`validate`, `sparql`, `compare` and `compare-instances` share three options (config keys in brackets):

| Option | Meaning |
|---|---|
| `--stats` (`stats`) | Report resource use: wall time per phase, CPU time, peak heap, GC time, triples loaded, input bytes. In JSON mode it becomes a last field `stats`; otherwise one `[STATS] {...}` line goes to stderr. |
| `--summary-file <path>` (`summaryFile`) | Also write the exact JSON result to a file, atomically, creating parent folders. Works with any `--format`, and with `--output`. If the file cannot be written the command exits 3 and prints nothing on stdout. |
| `--violations-exit-code <0..255>` (`violationsExitCode`) | Replace exit code 1 ("violations or differences found"). With `0`, findings are data and the job succeeds; `hasViolations` in the JSON still says what happened. Exits 2 and 3 never change, and neither does exit 1 for a `validate` row that failed with an error, so an error is never turned into a pass. A non-integer or out-of-range value is exit 2. |

`serve`, `mcp` and `run` ignore `--violations-exit-code`: they report results through HTTP status, `isError` and step status instead.

## Security model for serve, mcp and run

These three commands run CimPal for a caller (an agent, a script, a pipeline) and restrict file access to allowed folders: `--root` (read and write, default the working directory), `--read-root`, `--write-root`, `--allow-unc`. Existing output files are only replaced when the request sets `"overwrite": true`. Direct use of the other commands is not restricted. See [[CLI-serve]].

## Environment variables

| Variable | Used by | Meaning |
|---|---|---|
| `GITHUB_TOKEN` | all | Token for fetching remote `owl:imports` from GitHub (rate limits, private repos) |
| `CIMPAL_API_TOKEN` | `serve` | Bearer token (32+ characters) instead of a generated token file |
| `JAVA_OPTS` | Docker image | Extra JVM options |

Remote `owl:imports` are fetched only from an allowlist of GitHub hosts. A failed import is reported as an error, never as a clean pass.

## Memory

Set the heap with `-Xmx` when running the JAR: `java -Xmx8g -jar CimPal-CLI.jar validate ...`. A CGMES 3.0 full-grid model needs roughly 2 to 4 GB per validation worker; use `--stats` to measure. The sizing guide in the repository gives figures by model size.

## Full reference

The complete reference is in the repository: [docs/cli/README.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/README.md) and [docs/cli/index.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/index.md).
