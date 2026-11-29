# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Syncpod is a single-purpose Docker image: one POSIX `sh` script (`shellscripts/copy-files.sh`) watches `/origin` with `inotifywait -m -e close_write`, waits until each new file's size stops changing (polled every 5s), then copies it to `/destination` as `YYMMDD_<original name>`. It is deployed on a Synology NAS to feed scanned documents into a Paperless-ngx incoming folder (see `docker-compose.yaml`: one service per source folder, all writing to the same destination).

There is no application code beyond that script, no test suite, and no linter config. Configuration is only the two bind mounts (`/origin` read-only, `/destination` read-write); there are no env vars.

## Commands

```bash
./local-build.sh        # docker build -t ghcr.io/fherling/syncpod:local . + smoke test (lists /shellscripts)
docker run --rm -v "$PWD/origin:/origin:ro" -v "$PWD/destination:/destination" ghcr.io/fherling/syncpod:local
                        # run the watcher against the repo's sample folders; drop a file into origin/ to trigger it
```

`build.sh` and `runitDocker.sh` use the legacy Docker Hub name `fherlingatpd/fherling-syncpod`; the canonical image is `ghcr.io/fherling/syncpod`, published by CI. `runitDocker.sh` overrides the entrypoint with a sleep loop, so it does not run the watcher.

## Build & release

- `Dockerfile`: `alpine:latest` + `inotify-tools` + `shadow`; creates non-root user `paperles` with UID/GID `1041`/`65539` (build args `USERNAME`, `USER_GROUP`, `USER_UID`, `USER_GID`). These IDs must match the owner of the NAS folders, or the container can't read `/origin` / write `/destination`.
- `.github/workflows/docker-build-push.yml`: builds on push to `main`/`master`, `v*` tags, PRs (build only, no push), and manual dispatch; pushes to GHCR with branch/tag/semver/sha tags plus `latest` on the default branch.
- `.dockerignore` excludes `origin/`, `destination/`, `*.md`, and the helper scripts, so only `Dockerfile` + `shellscripts/` reach the build context.

## Gotchas

- The script runs under Alpine/BusyBox `sh` and coreutils, so it must stay POSIX and use BusyBox-compatible flags (e.g. `stat -c %s`, not the macOS `stat -s`/`-f`). Test it inside the container, not on the macOS host.
- CI must build all platforms in a single `build-push-action` step (`platforms: linux/amd64,linux/arm64`). Splitting platforms into a matrix of jobs that push the same tags makes them overwrite each other instead of producing a multi-arch manifest.
- `origin/` and `destination/` hold committed sample files for local manual testing only.
