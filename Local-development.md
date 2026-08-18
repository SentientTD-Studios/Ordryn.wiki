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

## Releasing

Bump [`internal/version/version.go`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/internal/version/version.go):

```bash
make bump-patch   # also commit + annotated tag
make bump-minor
make bump-major
```

Dry-run (file only):

```bash
./scripts/bump-version.sh patch
./scripts/bump-version.sh set v1.2.3
```

Then `git push && git push --tags`. Bump `openapi.yaml` `info.version` only for large or breaking API contract changes.
