<p align="center">
  <img src="apps/landing/public/assets/owl.png" width="120" height="120" alt="Vigil logo">
</p>

<h1 align="center">Vigil /ˈvɪdʒəl/</h1>

<p align="center">
  Self-hosted Network Video Recorder (NVR) that records RTSP/ONVIF cameras to your own disk with live viewing, timeline playback, and event alerts.
</p>

<p align="center">
  <a href="https://github.com/jR4dh3y/vigil/actions/workflows/mobile.yml"><img src="https://github.com/jR4dh3y/vigil/actions/workflows/mobile.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/jR4dh3y/vigil" alt="License: MIT"></a>
  <a href="https://github.com/jR4dh3y/vigil/releases"><img src="https://img.shields.io/github/v/release/jR4dh3y/vigil" alt="Latest Release"></a>
  <a href="server/go.mod"><img src="https://img.shields.io/github/go-mod/go-version/jR4dh3y/vigil?filename=server%2Fgo.mod" alt="Go Version"></a>
  <a href="https://github.com/jR4dh3y/vigil/compare/v0.0.2...main"><img src="https://img.shields.io/github/commits-since/jR4dh3y/vigil/latest" alt="Commits since latest release"></a>
  <a href="https://github.com/jR4dh3y/vigil/commits/main"><img src="https://img.shields.io/github/last-commit/jR4dh3y/vigil/main" alt="Last commit"></a>
  <a href="https://github.com/jR4dh3y/vigil/issues"><img src="https://img.shields.io/github/issues/jR4dh3y/vigil" alt="Open issues"></a>
</p>

<p align="center">
  <a href="https://vigil-owl.vercel.app">Website</a> ·
  <a href="docs/README.md">Docs</a> ·
  <a href="docs/quickstart.md">Quickstart</a> ·
  <a href="docs/architecture.md">Architecture</a> ·
  <a href="docs/configuration.md">Configuration</a>
</p>

## What is Vigil

Vigil is a self-hosted Network Video Recorder (NVR) for recording RTSP and ONVIF cameras to your own hardware and local disk, with no cloud middleman, subscription, or per-camera fees.

The core server (`nvrd`, under `server/`) is written in Go 1.26.5 using `chi` and `modernc.org/sqlite`. It pairs with MediaMTX for media ingestion, streaming, and local recording, and FFmpeg for stream probing and snapshots. Recorded video is stored in the local recordings directory while metadata lives in SQLite, with a default seven-day retention policy and optional background archiving to Google Drive.

Vigil is built for local networks and private remote access over Tailscale, a trusted VPN, or an HTTPS tunnel. Do not expose the recorder directly to the public internet.

This repository is the Vigil monorepo and includes the Go server, SvelteKit web dashboard, Expo mobile viewer app, Astro landing site, generated TypeScript API client, deployment files, and documentation. For internals, see [`docs/architecture.md`](docs/architecture.md), [`docs/database.md`](docs/database.md), and [`docs/operations.md`](docs/operations.md).

## Features

- **Camera management and discovery**: RTSP camera CRUD, ONVIF and local IPv4 network discovery, FFmpeg snapshots, and stream probing for reachability, codec, and resolution (with warnings on H.265 streams).
- **Live viewing**: Low-latency WHEP/WebRTC and HLS live streams backed by MediaMTX.
- **Local recording and timeline playback**: Local MediaMTX recording with automatic retention pruning (7 days by default), timeline playback across local and Drive-archived footage, and opt-in RAM-staged recordings (tmpfs with local dwell and eviction thresholds).
- **Optional Google Drive archive**: Encrypted background upload of up to 50 pending recordings on a 5-minute fallback schedule, with immediate nudges on completed segments and manual runs via Settings -> Run archive now (`POST /api/v1/storage/gdrive/archive`). Local copies are removed after Drive metadata commits.
- **Setup, authentication, and roles**: First-use web setup wizard and `nvrd setup` CLI, role-based users with argon2id password hashing, and authentication via `nvr_session` cookie, `Authorization: Bearer`, or `X-Session-Token`.
- **Events and alerts**: Real-time event delivery over WebSocket (`/api/v1/ws`) for camera online/offline, disk-low, and archive-complete events.
- **Full and slim deployment modes**: The default full build embeds the SvelteKit dashboard on a single origin with cookie authentication. The slim/headless build serves a connection page that deep-links to a hosted dashboard (`?server=`) using bearer tokens over HTTPS.
- **Mobile viewer app**: Expo app (`@nvr/mobile`) for Android and iOS supporting live viewing, picture-in-picture (PiP), recording history, events, foreground notifications, and SecureStore credentials. It is a viewer client rather than an admin surface.

## Monorepo layout

| Path | Description |
| --- | --- |
| [`server/`](server/) | Go 1.26.5 backend (`nvrd`, module `github.com/nvr/nvr/server`), `chi` HTTP API, `modernc.org/sqlite` store, migrations, and OpenAPI spec (`api/openapi.yaml`). |
| [`apps/dashboard/`](apps/dashboard/) | SvelteKit 2 / Svelte 5 web dashboard (`@nvr/dashboard`, Vite, Tailwind 4, static adapter). |
| [`apps/mobile/`](apps/mobile/) | Expo (~57) Android and iOS viewer client (`@nvr/mobile`). |
| [`apps/landing/`](apps/landing/) | Astro 7 landing site for [vigil-owl.vercel.app](https://vigil-owl.vercel.app). |
| [`packages/api-client/`](packages/api-client/) | TypeScript API client generated from `server/api/openapi.yaml`. |
| [`packages/typescript-config/`](packages/typescript-config/) | Shared TypeScript configuration for workspace packages. |
| [`deploy/`](deploy/) | Multi-stage `Dockerfile`, `docker-compose.yml`, `mediamtx.yml`, and `nvr.example.env`. |
| [`docs/`](docs/) | Documentation covering architecture, quickstart, configuration, authentication, API, database, backend, dashboard, mobile, landing, operations, and development. |
| [`tests/`](tests/) | Repository test suite. |
| [`tools/`](tools/) | Build script (`tools/build.sh`) and MediaMTX tooling (`tools/mediamtx/`). |

## Quick start

GitHub Releases do not ship prebuilt `nvrd` server or CLI binaries. Install the server via GHCR container images, Docker Compose, or building from source. For Android, release `v0.0.2` attaches [`vigil-v0.0.2.apk`](https://github.com/jR4dh3y/vigil/releases/download/v0.0.2/vigil-v0.0.2.apk) (debug-signed per workflow run, so reinstall if the key changes; not device-tested in that release).

### Docker Compose and GHCR images

Multi-architecture container images (`linux/amd64`, `linux/arm64`) are published to GHCR on `v*` tags via [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml) with `<version>`, `<major>.<minor>`, and `latest` tags for stable releases:

- `ghcr.io/jr4dh3y/vigil` (full image with the embedded web dashboard)
- `ghcr.io/jr4dh3y/vigil-slim` (slim/headless image without the embedded dashboard)

Pull a published image:

```bash
docker pull ghcr.io/jr4dh3y/vigil:latest
# or pin a release:
docker pull ghcr.io/jr4dh3y/vigil:0.0.2
```

To run the full stack with Docker Compose from this repository:

```bash
cd deploy
docker compose up --build
```

`deploy/docker-compose.yml` starts two services: `mediamtx` (`bluenviron/mediamtx:1.12.2`) and `nvr`, both using `network_mode: host` (no port mappings). Persistent volumes mount `nvr-data` at `/var/lib/nvr/data` and `nvr-recordings` at `/var/lib/nvr/recordings`. Container defaults set `NVR_HTTP_ADDR=:8080`, 7-day retention, and MediaMTX API/WebRTC/HLS/playback URLs on `127.0.0.1`. MediaMTX itself listens on API `:9997`, playback `:9996`, HLS `:8888`, WebRTC `:8889`, RTSP `:8554`, and WebRTC UDP `:8189`.

Verify service health:

```bash
curl http://localhost:8080/api/v1/health
# {"status":"ok"}
```

Open `http://localhost:8080` to finish first-use setup in the dashboard, or initialize the admin account with `nvrd setup` (see [CLI](#cli)).

To build images locally from the repository root (`debian` `bookworm-slim` runtime with `ca-certificates`, `ffmpeg`, and `curl`, entrypoint `nvrd`, `EXPOSE 8080`):

```bash
docker build -f deploy/Dockerfile -t vigil:local .
docker build --target runtime-slim -f deploy/Dockerfile -t vigil-slim:local .
```

### From source

Prerequisites: Bash, Bun 1.3.14, Node `>=18`, Go 1.26+, Make, MediaMTX, and FFmpeg.

Install dependencies and start the development stack (MediaMTX, Go API on `:8080`, and SvelteKit dashboard on `:5173`):

```bash
bun install
bun run dev
```

To build and run the single production binary with the embedded dashboard (`tools/build.sh` outputs `server/bin/nvrd`):

```bash
bun run build:bin
./server/bin/nvrd
```

To build the slim/headless binary (`server/bin/nvrd-slim`) without the embedded dashboard:

```bash
cd server
make build-slim
```

By default, `nvrd` stores data in `./data` and recordings in `./recordings` relative to the current working directory, not the binary path. Verify health with:

```bash
curl http://localhost:8080/api/v1/health
```

See [`docs/quickstart.md`](docs/quickstart.md) and [`docs/setup-and-authentication.md`](docs/setup-and-authentication.md) for full setup walkthroughs.

## CLI

`nvrd` is configured exclusively through environment variables. There is no configuration file and there are no serve-time flags.

- `nvrd`, `nvrd serve`, or `nvrd server`: starts the HTTP server.
- `nvrd setup`: runs first-use setup and exits without starting the server.
- Any unknown command prints `nvrd: unknown command "<name>"` and exits with status `2`.

### `nvrd setup`

Flags:

- `--username <name>`: initial admin username (defaults to `$NVR_ADMIN_USERNAME`).
- `--password-stdin`: read the admin password from `stdin`.
- `--public-url <url>`: public URL of the recorder (defaults to `$NVR_PUBLIC_URL`).
- `--hosted-url <url>`: hosted dashboard URL (defaults to `$NVR_HOSTED_DASHBOARD_URL`).
- `--non-interactive`: fail instead of prompting when required values are missing.
- `-h`, `--help`: display usage help.

Passwords are read in order from `--password-stdin`, then `NVR_ADMIN_PASSWORD`, then a hidden interactive prompt. Passwords are never accepted via a CLI flag or file, must be at least 8 runes, and are hashed with argon2id. Once an admin exists, credential-bearing reruns are rejected, while URL-only updates (`--public-url` / `--hosted-url`) remain allowed.

Interactive setup:

```bash
./server/bin/nvrd setup \
  --public-url https://recorder.example.com \
  --hosted-url https://nvr.example.com/dashboard
```

Non-interactive setup (from `server/`):

```bash
go run ./cmd/nvrd setup \
  --username admin \
  --password-stdin \
  --public-url https://recorder.example.com \
  --hosted-url https://nvr.example.com/dashboard \
  --non-interactive <<< 'a-strong-password'
```

You can also create the first admin through the dashboard setup form, or (only while the database has no users) by setting `NVR_ADMIN_USERNAME` and `NVR_ADMIN_PASSWORD` on first start and removing them afterward. Prefer `nvrd setup --password-stdin`.

## Configuration

`nvrd` reads configuration from environment variables.

| Variable | Default | Notes |
| --- | --- | --- |
| `NVR_HTTP_ADDR` | `:8080` | HTTP server listen address. |
| `NVR_DATA_DIR` | `./data` | SQLite and state directory, resolved relative to the current working directory (`/var/lib/nvr/data` in container images). |
| `NVR_RECORDINGS_DIR` | `./recordings` | Local recordings directory, resolved relative to the current working directory (`/var/lib/nvr/recordings` in container images). An empty value disables recording. |
| `NVR_SECRETS_KEY` | empty | Encrypts camera credentials and Google Drive tokens. Required before enabling Drive. If unset, those secrets are stored in plaintext (development only). |
| `NVR_LOG_LEVEL` | `info` | Log level: `debug`, `info`, `warn`, `warning`, or `error`. |
| `NVR_RETENTION_DAYS` | `7` | Number of days to retain local recordings. |
| `NVR_ARCHIVE_INTERVAL_SECONDS` | `300` | Google Drive archive fallback interval in seconds (minimum `15`). |
| `NVR_MAX_LOCAL_DWELL_MINUTES` | `0` | Maximum local dwell time in minutes for RAM-staged recordings (`0` disables). |
| `NVR_LOCAL_EVICT_THRESHOLD` | `0` | Used-percent (`0` to `100`) of the recordings volume at which oldest-first overflow eviction starts (`0` disables). |
| `NVR_MEDIAMTX_API_URL` | `http://127.0.0.1:9997` | MediaMTX API endpoint. |
| `NVR_MEDIAMTX_WEBRTC_URL` | `http://127.0.0.1:8889` | MediaMTX WebRTC/WHEP endpoint. |
| `NVR_MEDIAMTX_HLS_URL` | `http://127.0.0.1:8888` | MediaMTX HLS endpoint. |
| `NVR_MEDIAMTX_PLAYBACK_URL` | empty | MediaMTX playback endpoint (`http://127.0.0.1:9996` in Docker Compose). |
| `NVR_GOOGLE_CLIENT_ID`, `NVR_GOOGLE_CLIENT_SECRET`, `NVR_GOOGLE_REDIRECT_URL` | empty | Google Drive OAuth credentials (also configurable in Settings -> Google Drive). Redirect URL must match exactly (e.g., `http://localhost:8080/api/v1/storage/gdrive/callback`); scopes are `drive.file` and `userinfo.email`. |
| `NVR_PUBLIC_URL`, `NVR_HOSTED_DASHBOARD_URL` | empty | External recorder URL and hosted dashboard URL; overrides persisted `publicUrl` and `hostedDashboardUrl`. |
| `NVR_CORS_ORIGINS` | empty | Comma-separated exact allowed origins (no wildcards; non-local origins must use HTTPS). The hosted dashboard origin is automatically allowed. |
| `NVR_ADMIN_USERNAME`, `NVR_ADMIN_PASSWORD` | empty | First-start-only admin bootstrap when the database has no users (password at least 8 runes). Remove from the environment after startup. |

Database settings can override the recordings directory, whether recording is enabled, and the retention period. See [`docs/configuration.md`](docs/configuration.md) and [`deploy/nvr.example.env`](deploy/nvr.example.env) for all options and examples.

## Development

GitHub Actions workflows:

- [`.github/workflows/mobile.yml`](.github/workflows/mobile.yml): runs on pull requests, `main` (path-filtered), and manual dispatch for generated-code verification, lint, type checks, `bun test`, `go test`, and Expo checks.
- [`.github/workflows/docker-publish.yml`](.github/workflows/docker-publish.yml): runs on `v*` tags to run `go test` and dashboard checks before publishing multi-arch GHCR images.
- [`.github/workflows/mobile-apk.yml`](.github/workflows/mobile-apk.yml): manual workflow for building the Android APK.

Local development and quality commands:

- **Run services**: `bun run dev` (all), `bun run dev:server`, `bun run dev:mediamtx`, `bun run dev:dashboard`, `bun run dev:landing`, `bun run dev:mobile`
- **Codegen** (from `server/api/openapi.yaml`): `bun run gen:api && bun run gen:server`
- **Workspace checks**: `bun run lint`, `bun run check`, `bun run check-types`, `bun run format`
- **`server/`**: `cd server && go build ./... && go test ./...`
- **Binaries**: `bun run build:bin` (full binary with embedded UI; note `make build` in `server/` only embeds the UI if it was already copied in) and `cd server && make build-slim` (slim binary)

See [`docs/development.md`](docs/development.md) for the full development workflow.

## Contributing

Bug reports, feature discussions, and pull requests are welcome via [GitHub Issues](https://github.com/jR4dh3y/vigil/issues). Read [`docs/development.md`](docs/development.md) before opening a pull request.

Do not report security vulnerabilities in public issues. Report them privately through [GitHub Security Advisories](https://github.com/jR4dh3y/vigil/security/advisories/new).

## License

Vigil is licensed under the MIT License. See [LICENSE](LICENSE).

The mobile app under [`apps/mobile/`](apps/mobile/) is licensed under 0BSD; see [`apps/mobile/LICENSE`](apps/mobile/LICENSE).
