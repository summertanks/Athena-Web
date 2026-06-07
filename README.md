# Athena-Web

Web front-end for the [Athena-Build](https://github.com/summertanks/Athena-Build)
platform.  This project is a pure consumer of Athena-Build's HTTP API
(API-01) and carries no build-system code.

## API contract

- Server: `./build-system.sh --api` on the build host (binds
  `127.0.0.1:8765`; remote access via SSH tunnel / reverse proxy).
- Auth: `X-Api-Key` header — key lives at `config/api.key` on the host.
- Spec: `http://127.0.0.1:8765/openapi.json` (generate the typed client
  from this); interactive docs at `/docs`.
- Operator guide: `Athena-Build/docs/api.md`.

Surface highlights: pipeline state + flags, live progress aggregate
(rate/ETA/in-flight/delta residue), per-package signed build records,
`.buildlog` vs `.vbuildlog` (actual-vs-predicted) sidecars, windowed
container-log tails, redacted config, repo/mirror state, and a command
dispatcher (`POST /api/v1/command` → job + SSE stream).
