# CLI: serve

Starts a local HTTP daemon that exposes the CimPal commands as REST endpoints, with an asynchronous job API under `/v1`. Request bodies use the same keys as the commands' config files and return the commands' JSON. Use it when an agent or a scheduler calls CimPal many times, so the JVM stays warm, or when you need an HTTP integration.

**GUI equivalent:** none.

## Synopsis

```
java -jar CimPal-CLI.jar serve [--port 7474] [--host localhost] [--root <dir>] [options]
```

## Quick start

```
java -jar CimPal-CLI.jar serve --root C:/Data/CimPal
curl http://localhost:7474/health
```

On every start the server creates a new bearer token and writes it to a token file readable only by you: `%LOCALAPPDATA%\CimPal\serve.token` on Windows, `~/.cimpal/serve.token` elsewhere. The startup output shows the path, never the token. Every endpoint except `GET /health` needs `Authorization: Bearer <token>`.

```bash
TOKEN=$(cat ~/.cimpal/serve.token)
curl -H "Authorization: Bearer $TOKEN" http://localhost:7474/commands
curl -X POST -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" http://localhost:7474/shutdown
```

## Options

| Flag | Required | Default | Meaning |
|---|---|---|---|
| `--port`, `-p` | no | `7474` | Port to listen on |
| `--host` | no | `localhost` | Bind address; a non-loopback address also needs `--allow-remote` |
| `--allow-remote` | no | off | Allow a non-loopback `--host`. Traffic is plain HTTP; use only on a trusted network. |
| `--token-file <path>` | no | see above | Where to write the token. Unused when `CIMPAL_API_TOKEN` is set. |
| `--allow-origin <origin>` | no | none | Browser Origin allowed to call the server (repeatable); no CORS headers are ever sent |
| `--max-body-bytes` | no | `1048576` | Largest request body (max 64 MB) |
| `--queue-size` | no | `4` | Requests that may wait while one runs (max 64); more get 503 |
| `--request-timeout` | no | `PT30M` | Per-request timeout, ISO-8601, including queue wait; exceeded gets 504 |
| `--job-timeout` | no | `PT2H` | A `/v1` job running longer is marked `timed_out` (not interrupted) |
| `--max-jobs` | no | `1000` | Finished jobs kept in memory (100 to 100000) |
| `--job-ttl` | no | `PT24H` | How long a finished job is kept |
| `--job-log-lines` | no | `5000` | Progress lines kept per job (1 to 100000) |
| `--max-result-bytes` | no | `16777216` | Largest job result kept; larger gets 410 |
| `--job-store-bytes` | no | a quarter of the max heap | Memory for results and logs of finished jobs together (at least 1048576) |
| `--root <dir>` | no | the working directory | Folder whose files may be read and written (repeatable) |
| `--read-root <dir>` | no | none | Read-only folder (repeatable) |
| `--write-root <dir>` | no | none | Folder outputs may be written to; also readable (repeatable) |
| `--allow-unc` | no | off | Accept UNC paths (still must be under a root) |

| Environment variable | Meaning |
|---|---|
| `CIMPAL_API_TOKEN` | Use this token (32 or more characters) instead of generating one; no token file is written |

## Endpoints

Synchronous command endpoints (POST, JSON body, response is what `--format json` would print): `/validate`, `/sparql`, `/convert`, `/compare`, `/compare-instances`, `/rdfs2shacl`, `/organize`, `/excel2shacl`, `/gen-instances`, `/manifest`. `run`, `serve` and `mcp` are not exposed. The call stays open until the command ends.

Utility: `GET /health` (no token), `GET /commands`, `POST /shutdown`.

Job API (recommended for automation):

| Endpoint | Meaning |
|---|---|
| `POST /v1/jobs` | Submit `{"command": "validate", "config": {...}, "label": "..."}`; answers 202 with a job id |
| `GET /v1/jobs`, `GET /v1/jobs/<id>` | List jobs (`?status=`, `?limit=`); job status, `exitCode`, `hasViolations` |
| `GET /v1/jobs/<id>/result` | The command's JSON output; 409 while running, 410 if too large |
| `GET /v1/jobs/<id>/log` | Progress lines, poll with `?offset=<nextOffset>` |
| `DELETE /v1/jobs/<id>` | Cancel a queued job (a running job is never interrupted) |
| `GET /v1/health`, `GET /v1/openapi.json` | Health and the OpenAPI 3.1 document (no token) |

Job statuses: `queued`, `running`, then `succeeded` (exit 0 or 1), `failed` (exit 2 or 3), `timed_out`, or `cancelled`. Jobs live in memory and are lost on restart.

## Example

```bash
curl -s -X POST http://localhost:7474/validate \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"workflow":"mapping","mappingCsv":"/data/mapping.csv","modelsDir":"/data/models",
       "constraintsRoot":"/data/constraints","outputDir":"/data/out","samples":3}'
```

Async variant: `POST /v1/jobs` with `{"command":"validate","config":{...}}`, poll `/v1/jobs/<id>` until `status` is no longer `queued` or `running`, then fetch `/result`.

## HTTP status codes

| Code | Meaning |
|---|---|
| 200 | Command ran (exit 0 or 1; `hasViolations` in the body tells which) |
| 202 | Job accepted (`/v1`) |
| 400 | Invalid JSON or bad input (exit 2) |
| 401 | Missing or wrong token |
| 403 | Host or Origin not allowed, or a path outside the allowed roots, or an existing output without `"overwrite": true` |
| 404 / 405 | Unknown endpoint / wrong HTTP method |
| 409 / 410 | `/v1` job not finished or not cancellable / result too large |
| 413 / 415 | Body too large / not `application/json` |
| 500 | Internal error (exit 3); after out of memory the server stops with exit 3 |
| 503 | Queue full (`Retry-After` set) |
| 504 | Request timeout |

## Security summary

The server only trusts the local user: Host header must be `localhost`, `127.0.0.1` or `[::1]` with the server's port; a present Origin header must be allowed; every request needs the token (constant-time check); POST bodies must be `application/json`; file paths must be under the allowed roots (links, junctions, device names and UNC paths outside are refused). Relative paths resolve against the first `--root`. Existing output files are replaced only with `"overwrite": true`. A `violationsExitCode` in a request is ignored.

## Exit codes

The process runs until stopped. `Ctrl-C` or `POST /shutdown` end it cleanly. Exit code 3 after an out-of-memory request; restart with more heap.

## Pitfalls

- One command runs at a time (the validation code has static flags); concurrency means separate instances on different ports.
- A command that times out while running is not interrupted; restart the server if it hangs.
- Inside Docker use `--host 0.0.0.0 --allow-remote`, publish `-p 127.0.0.1:7474:7474` with the same port on both sides (a remapped port fails the Host check with 403), and pass the token through `CIMPAL_API_TOKEN`. See [[CLI-Docker]].
- Do not use `--allow-remote` on untrusted networks; the traffic is plain HTTP.
- If the working directory is your home folder or a drive root, `--root` is required.

## Full reference

[docs/cli/serve.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/serve.md)
