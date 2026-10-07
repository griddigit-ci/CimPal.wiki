# CLI: mcp

Starts a Model Context Protocol (MCP) server on stdin/stdout that exposes CimPal operations as typed tools a Claude agent can call, without shell invocations. Use it to give Claude Desktop (or another MCP client) direct access to validation, SPARQL, comparison and generation.

**GUI equivalent:** none.

## Synopsis

```
java -jar CimPal-CLI.jar mcp [--root <dir>] [--read-root <dir>] [--write-root <dir>] [--allow-unc] [--debug]
```

## Setup for Claude Desktop

Add a server block to `claude_desktop_config.json` (`%APPDATA%\Claude\` on Windows, `~/Library/Application Support/Claude/` on macOS), then restart Claude Desktop:

```json
{
  "mcpServers": {
    "cimpal": {
      "command": "java",
      "args": ["-Xmx8g", "-jar", "C:/Tools/CimPal/CimPal-CLI.jar", "mcp", "--root", "C:/Data/CimPal"]
    }
  }
}
```

Always pass `--root`: Claude Desktop starts the server in its own folder, and a working directory that is your home folder or a drive root is refused as a default root. Templates are in `CimPal-CLI/configs/claude-desktop-config.json` and `claude-desktop-config-docker.json`. For the Docker variant (`"command": "docker"`, `-i`, never `-t`) see [[CLI-Docker]].

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--debug` | no | off | Write every MCP message to stderr (protocol channel unaffected) |
| `--root <dir>` | no | working directory | Folder tools may read and write (repeatable) |
| `--read-root <dir>` | no | none | Read-only folder (repeatable) |
| `--write-root <dir>` | no | none | Folder outputs may be written to; also readable (repeatable) |
| `--allow-unc` | no | off | Accept UNC network paths (must be under a root) |

## Tools

| Tool | Equivalent command | Response |
|---|---|---|
| `validate` | `validate --format json` | Totals and per-shape violation groups |
| `sparql` | `sparql --format json` | Columns and rows |
| `compare` | `compare --format json` | Difference list |
| `compare_instances` | `compare-instances --format json` | Difference list |
| `convert` | `convert` | Exit code and output path |
| `rdfs_to_shacl` | `rdfs2shacl` | Exit code and output paths |
| `organize` | `organize` | Exit code |
| `excel_to_shacl` | `excel2shacl` | Exit code and output path |
| `gen_instances` | `gen-instances` | Exit code and output path |
| `manifest` | `manifest` | Exit code and manifest path |

Each tool takes a JSON object with the same keys as the command's config file (see the config-key table on each command page). Use absolute paths.

```json
{ "workflow": "mapping", "mappingCsv": "/data/mapping.csv", "modelsDir": "/data/models",
  "constraintsRoot": "/data/constraints", "outputDir": "/data/output", "samples": 5 }
```

## Responses

Results are returned as MCP text content holding a JSON string, with `isError` true when the command exits 2 or 3. Commands with JSON output return their full document; the others return an envelope such as `{"exitCode":0,"status":"OK"}` or `{"exitCode":2,"output":"...","isError":true}`. A `violationsExitCode` in the arguments is ignored; check `hasViolations`. A `summaryFile` argument is allowed (checked like any output path).

## Protocol

MCP 2024-11-05 over stdio (newline-delimited JSON-RPC 2.0). Supported methods: `initialize`, `notifications/initialized`, `tools/list`, `tools/call`, `ping`.

Quick test:

```bash
echo '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' | java -jar CimPal-CLI.jar mcp --root . 2>/dev/null
```

## Allowed folders

Tool paths must be under the allowed roots (including paths CimPal resolves itself, such as mapping CSV entries and `owl:imports`). A refused path gives `"isError": true` naming the path. Existing output files are replaced only when the arguments set `"overwrite": true`.

## Exit codes and memory

The server runs until stdin closes. If a tool call runs out of memory, it answers with JSON-RPC error `-32603` and exits with 3; the client restarts it. Size the heap with `-Xmx` in the client config.

## Pitfalls

- On Windows, a running MCP server locks `CimPal-CLI/target/CimPal-CLI.jar`; quit Claude Desktop before rebuilding.
- stdout carries only protocol messages; do not add JVM options that print to stdout (for example a bare `-Xlog:gc`).
- Without `--root` from a home or drive-root working directory the server refuses to start.
- The SHACL rule test (Conform/NonConform) is not available as a tool; it is GUI-only.

## Full reference

[docs/cli/mcp.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/mcp.md)
