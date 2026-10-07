# CLI: sparql

Runs a SPARQL SELECT query against one or more RDF/CIM model files, merged into a single graph, and prints or saves the result table. Use it to inspect model data, look up focus nodes from a validation report, or script data extraction.

**GUI equivalent:** [[GUI-SPARQL-Query]]

## Synopsis

```
java -jar CimPal-CLI.jar sparql --models <f1,f2,...> --query <file-or-inline> [options]
java -jar CimPal-CLI.jar sparql --config <file>
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--config <file>` | no | none | JSON config file; flags override it |
| `--models <files>` | yes | none | Comma-separated model files (`.xml`, `.rdf`, `.ttl`, or `.zip` with RDF/XML). All are merged into one graph. |
| `--query <q>` | yes | none | Path to a `.sparql`/`.rq` file, or an inline query string. If the argument is an existing file it is read, otherwise it is used as the query text. |
| `--xml-base <uri>` | no | `http://iec.ch/TC57/CIM100` | Base URI for relative URIs in RDF/XML |
| `--output <file>` | no | stdout | `.xlsx` writes Excel, any other extension writes CSV |
| `--format` | no | `text` | stdout format: `text`, `json`, `csv`. Ignored when `--output` is set. |
| `--limit <n>` | no | `0` | If the query has no `LIMIT`, append `LIMIT n`. `0` adds nothing. A warning is printed when a large model (over 100k triples) is queried without a limit. |
| `--stats` | no | off | Resource usage report, see [[CLI-Overview]] |
| `--summary-file <file>` | no | none | Also write the JSON result to a file |
| `--violations-exit-code` | no | `1` | Accepted for consistency; `sparql` never reports violations, so it has no effect |

## Config-file keys

`models` (array of paths, or a comma-separated string), `query`, `xmlBase`, `output`, `format`, `stats`, `summaryFile`, `violationsExitCode`. Relative paths resolve against the config file. `--limit` has no config key.

```json
{
  "models": ["EQ.xml", "TP.xml"],
  "query": "queries/voltage-levels.sparql",
  "xmlBase": "http://iec.ch/TC57/CIM100",
  "output": "results.xlsx"
}
```

## Examples

Inline query, text table:

```
java -jar CimPal-CLI.jar sparql --models EQ.xml \
  --query "SELECT ?s ?p ?o WHERE { ?s ?p ?o } LIMIT 20"
```

Query file over several files, Excel result:

```
java -jar CimPal-CLI.jar sparql --models EQ.xml,TP.xml --query inspect.sparql --output results.xlsx
```

JSON for scripting, capped automatically:

```
java -jar CimPal-CLI.jar sparql --models EQ.xml --query count.sparql --format json --limit 1000 > rows.json
```

## Output

- **text:** pipe-separated table.
- **json:** `{"columns": ["s","type"], "rows": [{"s": "...", "type": "..."}]}` (plus `stats` with `--stats`).
- **csv / `.csv` file:** RFC 4180 with a header row. Cells starting with `=`, `+`, `-`, `@`, TAB or CR get a leading apostrophe so spreadsheets do not run them as formulas.
- **`.xlsx` file:** one sheet, headers in row 1.

Progress (file count, triple count) goes to stderr.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Query ran |
| 2 | Bad input: no models or query, file not found, empty model, not a SELECT query, or a query containing `SERVICE` |
| 3 | Internal error (parse failure, SPARQL syntax error), including out of memory |

## Pitfalls

- Federated queries are refused: any query containing `SERVICE` (also in sub-queries and `EXISTS`) exits 2 before it runs. CimPal also disables remote `SERVICE` everywhere else.
- Only SELECT queries are supported.
- A wrong `--xml-base` gives empty or odd subject URIs.
- Mistyped query file paths are treated as inline query text and fail as a syntax error (exit 3).
- Always add `LIMIT` (or `--limit`) when exploring large models.

## Full reference

[docs/cli/sparql.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/sparql.md)
