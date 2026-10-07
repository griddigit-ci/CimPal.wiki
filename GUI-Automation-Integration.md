# Automation and Integration

The desktop GUI is one of several ways to run CimPal. For repeatable scripts, CI pipelines, local services and embedding, use the headless CLI, the local HTTP daemon, the MCP server or the Java builder API. This page is a short overview; the linked pages carry the details.

## Headless CLI
The CLI is a separate `CimPal-CLI.jar`; the desktop application neither installs nor starts it. Commands include `validate`, `sparql`, `convert`, `compare`, `compare-instances`, `rdfs2shacl`, `excel2shacl`, `organize`, `gen-instances`, `manifest`, `run`, `serve` and `mcp`; confirm what your JAR offers with `java -jar CimPal-CLI.jar --help`.

- Every command accepts `--config file.json`; relative paths resolve from the config file, command-line flags override JSON values, and keys starting with `_` are documentation and ignored.
- Progress goes to stderr and JSON results to stdout (`--format json`), so CI can capture a summary separately.
- Exit codes: `0` success/no violations, `1` completed but violations or warnings found, `2` invalid input or configuration, `3` unexpected internal failure.

See [[CLI-Overview]].

## HTTP daemon
`serve` keeps the validation runtime warm for repeated local automation. It binds to `localhost:7474` by default (a network address needs `--allow-remote`). Each start creates a new bearer token in `%LOCALAPPDATA%\CimPal\serve.token`; every endpoint except `GET /health` needs it, POST bodies must be JSON and requests from web pages (foreign Host or Origin) are refused. Command endpoints mirror the CLI commands (`/validate`, `/sparql`, `/convert`, `/compare`, `/compare-instances`, `/rdfs2shacl`, `/organize`, `/excel2shacl`, `/gen-instances`, `/manifest`), with `GET /commands` and `POST /shutdown` for management. Requests are processed one at a time; `--queue-size` (default 4) and `--request-timeout` (default 30 minutes) bound waiting, answered with 503 and 504.

See [[CLI-serve]].

## MCP tools
`mcp` exposes the same operations as typed tools over standard input/output for an MCP-capable desktop agent (it is not an HTTP service): `validate`, `sparql`, `compare`, `compare_instances`, `convert`, `rdfs_to_shacl`, `organize`, `excel_to_shacl`, `gen_instances` and `manifest`. Use absolute paths, raise the JVM heap (for example `-Xmx8g`) for large CGMES models and start it only for trusted local automation.

See [[CLI-mcp]].

## Java builder API
Applications embedding CimPal-Core can use immutable option builders: a validator for single datasets and a mapping validator for batch runs, each with CGMES 3.0 and 2.4.15 presets that supply the datatype map and XML base used by the GUI. A non-conformant report is a normal result; unreadable inputs or failed imports raise `IOException`. Choose worker counts with available heap in mind, since each worker can hold a substantial RDF graph.

## Related
- [[CLI-Overview]]
- [[CLI-serve]]
- [[CLI-mcp]]
- [[GUI-SHACL-Validation]]
