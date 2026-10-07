# CLI: run

Executes a declarative JSON pipeline that chains CimPal commands. Steps run in order; by default the pipeline stops on errors but carries on through validation violations. Use it for repeatable multi-step jobs such as "convert, then validate" or "diff profiles, then generate fresh shapes".

**GUI equivalent:** none.

## Synopsis

```
java -jar CimPal-CLI.jar run <pipeline.json> [--dry-run] [--format text|json] [--root <dir>] [--read-root <dir>] [--write-root <dir>] [--allow-unc]
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `<pipeline.json>` | yes | none | Pipeline definition (positional argument) |
| `--dry-run` | no | off | List the steps with their IDs and commands, then exit |
| `--format` | no | `text` | `text` or `json`. JSON goes to stdout; step progress goes to stderr. |
| `--root <dir>` | no | working directory and the pipeline file's folder | Folder whose files steps may read and write (repeatable) |
| `--read-root <dir>` | no | none | Folder steps may only read (repeatable) |
| `--write-root <dir>` | no | none | Folder steps may write to; also readable (repeatable) |
| `--allow-unc` | no | off | Accept UNC network paths (they must still be under a root) |

## Pipeline file

Top-level keys:

| Key | Default | Meaning |
|---|---|---|
| `name` | `(unnamed)` | Label shown in progress output |
| `description` | none | Free text |
| `stopOnError` | `true` | Stop when a step exits with 2 or 3 |
| `stopOnViolations` | `false` | Stop when a step exits with 1. A step's `violationsExitCode` is ignored inside a pipeline. |
| `steps` | required | Ordered list of steps |

Step keys:

| Key | Required | Meaning |
|---|---|---|
| `command` | yes | Subcommand to run (`validate`, `convert`, `compare`, ...). `serve`, `mcp` and `run` are refused. |
| `id` | no | Identifier for output and JSON; default `step-N` |
| `name` | no | Display name; default the command name |
| `stopOnError`, `stopOnViolations` | no | Per-step overrides |
| `config` | no | Path to a base config. Currently not read by any command (known issue); put options inline. |
| any other key | no | Passed to the command exactly like its config-file keys (see each command page). Unknown keys are ignored. |

Relative paths in a step resolve against the pipeline file's folder.

## Example

```json
{
  "name": "Full profile validation",
  "steps": [
    { "id": "convert", "command": "convert",
      "input": "models/EQ.xml", "output": "canonical/EQ.ttl",
      "xmlBase": "http://iec.ch/TC57/CIM100", "sort": true },
    { "id": "validate", "command": "validate", "workflow": "mapping",
      "mappingCsv": "mapping.csv", "modelsDir": "models",
      "constraintsRoot": "constraints", "outputDir": "output",
      "datatypeMap": "CGMES30NC25", "format": "json" }
  ]
}
```

```
java -jar CimPal-CLI.jar run pipeline.json --dry-run
java -jar CimPal-CLI.jar run pipeline.json --format json > result.json
```

Ready-made pipelines are in `CimPal-CLI/configs/`: `pipeline-full-validation.json` and `pipeline-profile-migration.json`.

## Output

With `--format json`:

```json
{
  "schema": "cimpal-pipeline-result/1",
  "pipeline": "Full profile validation",
  "totalSteps": 2,
  "steps": [ { "id": "convert", "command": "convert", "exitCode": 0, "status": "OK" },
             { "id": "validate", "command": "validate", "exitCode": 1, "status": "VIOLATIONS" } ],
  "summary": { "passed": 1, "violations": 1, "failed": 0, "skipped": 0, "stopped": false }
}
```

## Allowed folders

Step paths must lie inside the allowed roots (default: the working directory and the pipeline file's folder, unless that is your home folder or a drive root, in which case pass `--root`). Each step is checked just before it runs, so a step can read what an earlier step wrote. Existing output files named in a step are replaced only when the step sets `"overwrite": true`; files a command creates inside its output folder are replaced anyway. A refused path fails the step with exit 2.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | All steps passed with no violations |
| 1 | All steps ran and at least one found violations |
| 2 | Bad input: pipeline missing or malformed, no steps, or a `serve`/`mcp`/`run` step |
| 3 | A step failed with 2 or 3 and `stopOnError` aborted the pipeline |

## Pitfalls

- Do not rely on the step `config` key; inline the options.
- `--violations-exit-code` has no effect inside a pipeline.
- A step that writes a file that already exists needs `"overwrite": true`.
- Dry-run also refuses `serve`, `mcp` and `run` steps, so use it to catch those early.

## Full reference

[docs/cli/run.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/run.md)
