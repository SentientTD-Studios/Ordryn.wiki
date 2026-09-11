## Vue hot reload

Terminal 1 — API (Redis required; API must be enabled):

```bash
GOTODO_MODE=full go run .
```

Terminal 2 — Vite (proxies `/api` → `:8080`):

```bash
npm run dev:web
```

Open http://localhost:5173/

From `web/`: `npm ci && npm run dev`. Production build: `npm run build:web` (output `web/dist/`). Details: [`web/README.md`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/web/README.md).

## Tests

No `.env` file is required for tests; a test session key is used automatically under `go test`.

```bash
go test ./...
```

OpenAPI coverage (registered `/api/v1` routes must appear in `openapi.yaml`):

```bash
go test ./internal/server/ -run 'TestOpenAPI|TestServerAPIV1' -count=1
```

CI builds the SPA on pushes/PRs (`.github/workflows/build-assets.yml` and `go-test.yml`).

## Building locally

`make run` and `make build` stamp `version.Version` from `git describe --tags --abbrev=0`. Plain `go run .` / `go build` without `-ldflags` do not. Production binaries copied out of the git tree: [[Building-the-server]].

## Releasing

The git tag is the version; nothing in source is bumped.

1. Merge the intended changes to `main`.
2. Publish a GitHub Release named `vX.Y.Z` targeting `main` (creates the tag). That is enough; CI stamps server binaries and attaches `web-dist`.
3. Hosts that `git pull` then rebuild must fetch tags and stamp `-ldflags` if the binary is stored outside the checkout. See [[Building-the-server]].

Do not move or reuse published version tags. Bump `openapi.yaml` `info.version` only for large or breaking API contract changes.
