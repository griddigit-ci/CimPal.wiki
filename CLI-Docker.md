# CLI: Docker image

Every release publishes the CLI as a container image, so you can run CimPal without a local Java:

```
ghcr.io/griddigit-ci/cimpal:<version>      e.g. ghcr.io/griddigit-ci/cimpal:2026.10.1.1
ghcr.io/griddigit-ci/cimpal:latest
```

It holds the same `CimPal-CLI.jar` as the GitHub release on an Eclipse Temurin 25 JRE (Ubuntu 24.04), for `linux/amd64` and `linux/arm64`. The GUI is not included. Commands, flags, config files, JSON output and exit codes are identical to `java -jar CimPal-CLI.jar`; see [[CLI-Overview]].

## Quick start

```
docker pull ghcr.io/griddigit-ci/cimpal:latest
docker run --rm ghcr.io/griddigit-ci/cimpal:latest --version
docker run --rm ghcr.io/griddigit-ci/cimpal:latest validate --help
```

## Working with files

The container sees only what you mount. Mount your working folder at `/data` (the image's working directory) and use container paths everywhere, in flags and in config files.

```powershell
docker run --rm -v "C:\Data:/data" ghcr.io/griddigit-ci/cimpal:latest `
  validate --config /data/validate-mapping.json --format json
```

```bash
docker run --rm -v "$PWD:/data" ghcr.io/griddigit-ci/cimpal:latest \
  validate --config /data/validate-mapping.json --format json
```

- Paths are container paths (`/data/models`, not `C:\Data\models`) and are case-sensitive.
- `docker run` returns the CLI's exit code (0, 1, 2, 3), and with `--format json` stdout holds only the JSON.
- The image runs as the non-root user `cimpal` (UID 10001). On a Linux host add `--user "$(id -u):$(id -g)"` so output files belong to you.

## Memory and CPU

- The JVM uses up to 75 percent of the container's memory for the heap; set a limit with `--memory` and CPUs with `--cpus`.
- Out of memory ends the run immediately with exit 3.
- Change JVM options with `JAVA_OPTS` (for example `-e "JAVA_OPTS=-Xmx6g"`). Logging options in it must write to stderr or a file (`-Xlog:gc:stderr`); a bare `-Xlog:gc` or `-verbose:gc` writes to stdout and breaks JSON output and MCP.
- Never put secrets in `JAVA_OPTS` or `JAVA_TOOL_OPTIONS`.

```
docker run --rm --memory 8g --cpus 4 -v "C:\Data:/data" ghcr.io/griddigit-ci/cimpal:latest validate --config /data/run.json
```

## Read-only root filesystem

Works as long as `/tmp` is writable: `--read-only --tmpfs /tmp` (in Kubernetes `readOnlyRootFilesystem: true` plus a private `emptyDir` at `/tmp`). Without a writable `/tmp` the container stops with exit 2.

## Remote owl:imports and certificates

Remote imports are fetched only from `raw.githubusercontent.com`, `api.github.com` and `github.com`, so the container needs outbound HTTPS to them; pass a token with `-e GITHUB_TOKEN`. With `--network none` a remote import fails as an error, never as a pass.

If a proxy or antivirus re-signs HTTPS, mount its root certificate (PEM `.crt`) at `/certificates` and set `USE_SYSTEM_CA_CERTS=1`:

```
docker run --rm -e USE_SYSTEM_CA_CERTS=1 -v "C:\Certs:/certificates:ro" -v "C:\Data:/data" \
  ghcr.io/griddigit-ci/cimpal:latest validate --config /data/run.json --format json
```

## MCP server for Claude Desktop

Use `-i` (never `-t`), mount only what the tools need under `/data`, and give tool arguments as container paths:

```json
{
  "mcpServers": {
    "cimpal": {
      "command": "docker",
      "args": ["run", "-i", "--rm", "-v", "C:/Data:/data", "ghcr.io/griddigit-ci/cimpal:latest", "mcp"]
    }
  }
}
```

`/data` is the default `--root`. Prefer read-only inputs (`-v C:/Data/models:/data/models:ro`) and a separate writable output folder. Never mount your home folder or a drive root at `/data`. See [[CLI-mcp]].

## serve

In a container the server must listen on all interfaces, with a token handed in through the environment and the port published on the host loopback with the same number on both sides:

```bash
token=$(openssl rand -hex 32)
docker network create cimpal-serve
CIMPAL_API_TOKEN=$token docker run -d --rm --name cimpal-serve --network cimpal-serve \
  --user "$(id -u):$(id -g)" -p 127.0.0.1:7474:7474 -e CIMPAL_API_TOKEN \
  -v "$PWD/models:/data/models:ro" -v "$PWD/out:/data/out" \
  ghcr.io/griddigit-ci/cimpal:latest serve --host 0.0.0.0 --allow-remote
```

- `-e CIMPAL_API_TOKEN` without a value copies it from your environment; never write `-e CIMPAL_API_TOKEN=<value>`.
- Never publish with `-p 7474:7474` or `-P`; a remapped host port fails the Host check (403).
- Do not combine with `--network host`.
- Stop with `POST /shutdown` or `docker stop`. See [[CLI-serve]].

## Validation engines

The image has no Python, so only the default `APACHE_JENA` engine works; `PYSHACL`, `PYSHACL_OXIGRAPH` and `RUST_SHACL` fail.

## Image facts

| Item | Value |
|---|---|
| User | `10001:10001` (`cimpal`) |
| Working directory | `/data` |
| Default command | `--help` |
| Exposed ports | none |
| Example configs | `/opt/cimpal/configs/` (paths need changing to container paths) |
| Size | about 520 MB uncompressed |
| Attestations | SBOM and provenance on release images |

## Full reference

[docs/cli/docker.md](https://github.com/griddigit-ci/CimPal/blob/devel/docs/cli/docker.md)
