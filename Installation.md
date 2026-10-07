# Installation

Each [release](https://github.com/griddigit-ci/CimPal/releases) publishes these files and a container image:

| What | For | Needs |
|---|---|---|
| `CimPal.exe` | The desktop application on Windows | Java 25 runtime, found through `JAVA_HOME` or `PATH` |
| `CimPal.jar` | The desktop application on any platform | Java 25 runtime (JavaFX is included) |
| `CimPal-CLI.jar` | The command line, `serve` and `mcp` (Windows, Linux, macOS) | Java 25 runtime |
| `ghcr.io/griddigit-ci/cimpal:<version>` | The CLI in a container (linux/amd64, linux/arm64) | Docker or Kubernetes |

Pick one release version and use it everywhere (scripts, configs, image tags). `latest` exists for the image, but pinned versions make runs repeatable.

## 1. Java 25

CimPal needs a Java 25 (or later) runtime, for example Eclipse Temurin 25. Check what you have:

```
java -version
```

- **Version 25 or later:** go to the next section.
- **Not installed:** install one.

  ```powershell
  winget install EclipseAdoptium.Temurin.25.JRE
  ```

  ```bash
  sudo apt-get install temurin-25-jre   # Debian/Ubuntu with the Adoptium repo; or download from https://adoptium.net
  ```
- **Installed, but `java -version` shows an older one:** put Java 25 first on `PATH`, or set `JAVA_HOME` to it ([guide](https://www.baeldung.com/java-home-on-windows-mac-os-x-linux)). Changing `JAVA_HOME` changes the default for every program that uses it, so check that nothing else depends on the old version.

## 2. The desktop application

- **Windows:** download `CimPal.exe` and start it. It finds Java through `JAVA_HOME`, then `PATH`.
- **Linux and macOS:** `java -jar CimPal.jar`.

Help is built in: press **F1**. See [[Getting-Started]] for a tour of the window.

## 3. The command line

1. Download `CimPal-CLI.jar` into a folder, for example `C:\Tools\CimPal` or `/opt/cimpal`.
2. Check it:

```
java -jar CimPal-CLI.jar --version
java -jar CimPal-CLI.jar --help
```

Nothing else needs installing. CimPal keeps only a fetch cache in your user profile (`%LOCALAPPDATA%\CimPal` or `~/.cimpal`). Next: [[CLI-Overview]].

## 4. Docker

```
docker pull ghcr.io/griddigit-ci/cimpal:<version>
docker run --rm ghcr.io/griddigit-ci/cimpal:<version> --version
```

The image runs as the non-root user `cimpal` (UID 10001), works on files mounted at `/data` and sizes the Java heap from the container memory limit. Details: [[CLI-Docker]].

## Verifying a download

GitHub shows a SHA-256 digest next to each release asset. Compare it with your copy:

```powershell
Get-FileHash CimPal-CLI.jar -Algorithm SHA256
```

```bash
sha256sum CimPal-CLI.jar
```

The binaries and the image are not yet signed.
