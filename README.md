# Syncpod

A lightweight, containerized file watcher that monitors a directory for new
files and copies them into a destination directory once they are fully
written, prefixing each filename with the current date. It was built to feed
scanned documents (e.g. from a Synology NAS scanner) into a
[Paperless-ngx](https://docs.paperless-ngx.com/) "incoming" folder, but it
works for any watch-and-copy use case.

## Overview

The container runs a single shell script (`shellscripts/copy-files.sh`) that:

1. Watches the `/origin` directory using `inotifywait -m -e close_write`.
2. When a new file appears, polls its size every 5 seconds until it stops
   changing, to avoid copying a file that is still being written (e.g. by a
   scanner or network transfer).
3. Once the size has stabilized, copies the file to `/destination`, renaming
   it to `YYMMDD_<original filename>`.

This makes it safe to point `/origin` at a raw scan/drop folder and
`/destination` at a folder consumed by another system (like Paperless),
without racing partially-written files.

## Features

- Minimal footprint: based on `alpine:latest` with only `inotify-tools`
  installed.
- Runs as a non-root user (`paperles`) for improved container security.
- Multi-platform images: `linux/amd64` (e.g. Mac/PC) and `linux/arm64`
  (e.g. Synology NAS).
- Waits for files to finish writing before copying (size-stabilization
  check).
- Adds a `YYMMDD_` date prefix to copied filenames for easy sorting/auditing.
- Automatically built and published via GitHub Actions on every push to
  `main`/`master` and on version tags.

## Image Details

| Property | Value |
|---|---|
| Base image | `alpine:latest` |
| Installed packages | `inotify-tools`, `shadow` |
| Runtime user | `paperles` (non-root) |
| Default UID / GID | `1041` / `65539` (overridable via Docker build args) |
| Watched path (inside container) | `/origin` |
| Destination path (inside container) | `/destination` |
| Entrypoint | `/bin/sh /shellscripts/copy-files.sh` |
| Registry | `ghcr.io/fherling/syncpod` |
| Supported architectures | `linux/amd64`, `linux/arm64` |

### Available Tags

- `ghcr.io/fherling/syncpod:latest` — always points to the latest build from
  the default branch.
- `ghcr.io/fherling/syncpod:<tag>` — a specific release version (e.g. a git
  tag such as `v1.0.0`).

> **Note:** `build.sh` and `runitDocker.sh` in this repo reference a legacy
> Docker Hub image name (`fherlingatpd/fherling-syncpod`). The canonical,
> actively published image is on GitHub Container Registry:
> `ghcr.io/fherling/syncpod`.

## Configuration

The container is configured entirely through two bind-mounted volumes; there
are no environment variables to set.

| Container path | Purpose | Recommended mount mode |
|---|---|---|
| `/origin` | Source directory to watch for new files | read-only (`ro`) |
| `/destination` | Directory where renamed copies are written | read-write (`rw`) |

Build-time arguments (used only when building the image yourself):

| Build arg | Default | Description |
|---|---|---|
| `USERNAME` | `paperles` | Name of the non-root user created in the image |
| `USER_GROUP` | `paperles` | Name of the group created in the image |
| `USER_UID` | `1041` | UID of the runtime user |
| `USER_GID` | `65539` | GID of the runtime group |

## Usage

### Pull the image

```bash
docker pull ghcr.io/fherling/syncpod:latest
```

### Run with `docker run`

```bash
docker run -d \
  --name syncpod \
  --restart unless-stopped \
  -v /path/to/source:/origin:ro \
  -v /path/to/destination:/destination:rw \
  ghcr.io/fherling/syncpod:latest
```

### Run with Docker Compose

`docker-compose.yaml` in this repo shows a real-world example with three
independent watchers, each syncing a different scanned-document category into
a shared Paperless "incoming" folder on a Synology NAS:

```yaml
services:
  syncjob-rechnung:
    image: ghcr.io/fherling/syncpod:latest
    platform: linux/amd64
    restart: unless-stopped
    volumes:
      - /volume1/scanned_documents/rechnung:/origin:ro
      - /volume1/docker/paperless/incoming:/destination:rw
  syncjob-versicherung:
    image: ghcr.io/fherling/syncpod:latest
    platform: linux/amd64
    restart: unless-stopped
    volumes:
      - /volume1/scanned_documents/versicherung:/origin:ro
      - /volume1/docker/paperless/incoming:/destination:rw
  syncjob-wohnen:
    image: ghcr.io/fherling/syncpod:latest
    platform: linux/amd64
    restart: unless-stopped
    volumes:
      - /volume1/scanned_documents/wohnen:/origin:ro
      - /volume1/docker/paperless/incoming:/destination:rw
```

Start it with:

```bash
docker-compose up -d
```

Each service watches its own source folder and drops renamed copies into the
same destination, so multiple scan categories can flow into a single
Paperless consolidation folder while keeping their origins on-disk isolated.

## Filename Convention

When a file is copied, it is renamed as:

```
<YYMMDD>_<original filename>
```

For example, `input_xxxd2s22eye.pdf` copied on May 27, 2024 becomes:

```
240527_input_xxxd2s22eye.pdf
```

The date prefix reflects when the copy happened, making it easy to sort or
audit incoming files chronologically regardless of their original name.

## Building Locally

- **`local-build.sh`** — builds a local test image
  (`ghcr.io/fherling/syncpod:local`) for the host architecture and runs a
  quick sanity check (`ls -la /shellscripts/`) inside the container.

  ```bash
  ./local-build.sh
  ```

- **`build.sh`** — builds and pushes a multi-arch image
  (`linux/amd64` and `linux/arm64/v8`) using `docker buildx`.

  ```bash
  ./build.sh
  ```

- **`runitDocker.sh`** — example commands for running the container
  interactively (kept alive with a sleep loop) for manual testing with local
  `origin`/`destination` folders.

## CI/CD

This project uses GitHub Actions (`.github/workflows/docker-build-push.yml`)
to:

1. Build multi-platform Docker images (`linux/amd64`, `linux/arm64`) using
   QEMU and Buildx.
2. Push images to the GitHub Container Registry (`ghcr.io`).
3. Apply tags automatically based on git branches, git tags, semver, and
   commit SHA, plus a `latest` tag for builds from the default branch.

Builds run on pushes to `main`/`master`, on `v*` tags, on pull requests
(build only, no push), and can also be triggered manually via
`workflow_dispatch`.

## Project Structure

```
.
├── Dockerfile                        # Alpine-based image definition
├── docker-compose.yaml               # Example multi-source deployment
├── build.sh                          # Multi-arch buildx build & push
├── local-build.sh                    # Local build & smoke test
├── runitDocker.sh                    # Manual/interactive run examples
├── shellscripts/
│   └── copy-files.sh                 # Core watch-stabilize-copy logic
├── origin/                           # Example/local source folder
├── destination/                      # Example/local destination folder
└── .github/workflows/
    └── docker-build-push.yml         # CI/CD: multi-arch build & push to GHCR
```

## License

No license file is currently included in this repository.
