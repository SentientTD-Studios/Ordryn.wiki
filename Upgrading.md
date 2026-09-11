Schema migrations run automatically when the process starts. You do not run a separate migrate step.

App version is the git tag, reported by `GET /api/v1/health` and Admin → Site version. GitHub Release binaries are already stamped. A `git pull` checkout reports the latest reachable tag. A binary copied out of the tree (systemd) must be built with `-ldflags` or it stays `"dev"` and the changelog is empty — see [[Building-the-server]]. `npm run build:web` does not set the Go version.

## Operator changes to expect

When moving a host forward, check these — they are the ones that require a config or process change, not just a binary replace:

* **`.env` is mandatory.** The process exits if the file is missing or required variables are empty.
* **Redis is required** for `/api/v1` (auth, rate limits, device SSO). Health JSON includes `redis_ok`.
* **`GOTODO_MODE`** — `full` (default, UI + API) or `api` (JSON only). Same database either way.
* **Vue UI** — `full` mode needs a built `web/dist`. Rebuild after UI changes (`npm run build:web`). Missing dist → 503 on the UI path.
* **UI URL** — the SPA is at `/` (or `BASE_PATH`). Old `/app/...` URLs redirect. Bookmarks and reverse-proxy rules that assume `/app/` as the mount should be updated.
* **`SESSION_KEY` rotation** — re-enter Mailgun API key or SMTP password in Admin → Email after changing the key.
* **API enablement** — REST is off until admin enables it or `GOTODO_BOOTSTRAP_ENABLE_API=true`. Clients see failures that look like “API missing” if this is still off.
* **OpenAPI `info.version`** in `openapi.yaml` is independent of the app version. It is bumped only for large or breaking API contract changes. Additive `/api/v1` changes do not require `/api/v2`.

## After replacing the binary

1. Keep the same `.env` (and Postgres / Redis).
2. Rebuild the SPA if you run `full` mode and the release includes UI changes.
3. Restart the process (migrations apply on boot).
4. `curl -s http://HOST:PORT/api/v1/health` and confirm `mode`, `api_enabled`, and `redis_ok`.

Cutting a server release (maintainers): merge to `main`, then publish a GitHub Release named `vX.Y.Z`. See [[Local-development]]. Operators who build on the host: [[Building-the-server]].
