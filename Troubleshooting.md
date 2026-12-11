| Symptom | Likely cause |
|---------|----------------|
| Process exits immediately | Missing `.env`, or a required variable empty/invalid. See [[Configuration]]. |
| UI returns **503** | `web/dist` not built. Run `npm run build:web` in `full` mode. |
| `/` is 404 | `ORDRYN_MODE=api`: there is no web UI. Use `full` or call `/api/v2` only. |
| Works on the server, connection refused from other machines | `HOST` defaults to `127.0.0.1`. Set `HOST=0.0.0.0`, or put a reverse proxy in front. |
| API 401/403 or "API disabled" | REST not enabled. **Admin → Site settings → Enable external REST API** (full mode), or tick it during first-time setup (`/setup`). |
| Process exits on startup with `redis state store: …`, `postgres state store: …`, or `STATE_STORE=redis needs REDIS_URL (or REDIS_ADDR)` | The configured state store can't be reached, or Redis is requested without a connection. Usually Redis is configured (`REDIS_URL`/`REDIS_ADDR`) but down or its credentials are wrong — fix Redis, or switch to Postgres: unset `STATE_STORE` along with the Redis variables and Postgres is chosen automatically (setting only `STATE_STORE=postgres` while `REDIS_URL` remains set also works). The third message means the Redis variables were cleared but `STATE_STORE=redis` was left behind. A running server can't lack a state store: startup fails if one isn't available. |
| 503 "Rate limiting is temporarily unavailable", or health returns `{"ok":false}` after a successful start | The state store connection was lost, or the database is unreachable. Check connectivity to Redis / Postgres. |
| Other users' changes only appear after a reload | The SSE stream (`/api/v2/events`) is buffered or cut by the proxy, or the state store (Redis or Postgres) is unreachable. See [Reverse-proxy](Reverse-proxy#live-updates-sse). |
| Attachment or image upload fails with **413** | Proxy body limit. Raise nginx `client_max_body_size`. See [Reverse-proxy](Reverse-proxy#upload-size). |
| No attach button on tasks | Attachments are off. Admin → Site settings → **Allow file attachments on tasks**. |
| Image paste or avatar upload fails | Image hosting is **None**, the **Local** directory isn't writable, or S3 credentials are wrong. See [Admin-settings](Admin-settings#image-hosting). |
| Search is slow on large sites | `pg_trgm` is missing. Check the startup log, then run `CREATE EXTENSION pg_trgm;` as a superuser and restart. |
| Cannot register | Invite-only is on. On a fresh site, finish first-time setup (`/setup`); otherwise use an invite, or ask an admin to turn invite-only off in Admin → Site settings. |
| JSON errors replaced with HTML | Reverse proxy `proxy_intercept_errors` / `error_page` rewriting API responses. See [[Reverse-proxy]]. |
| Assets 404 under a subpath | `BASE_PATH` does not match the public prefix, or SPA not rebuilt after changing it. |
| Old `/app/...` bookmarks | UI is at `/` (or `BASE_PATH`). Legacy `/app/` redirects; update proxies that mount only `/app`. |
| Email, S3, or GitHub stopped after changing secrets | Rotated `SESSION_KEY` without re-entering the stored secrets in Admin. |
| Extension missing from Admin → Extensions | Folder not in `EXTENSIONS_DIR`, folder name ≠ manifest `id`, or invalid manifest. Check the log for `extensions: failed …`, then **Reload Extensions**. |
| Extension messages have no task link | `PUBLIC_URL` not set. See [[Configuration]]. |
| Extension stopped posting | Deliveries marked `dead` after 8 failures. Fix the webhook URL, then retry from the project's Extensions tab. |
| GitHub link fails with a redirect error | OAuth app callback URL must be `https://<host><BASE_PATH>/api/v2/auth/github/callback`, and the proxy must forward `X-Forwarded-Proto`. |
| Setup POST fails with 403 `invalid_setup_token`, or 409 `setup_complete` | 403: the token is wrong — it changes on every restart until setup finishes, so copy the newest one from the server log (`GET /api/v2/setup` only reports whether setup is still required). 409 "This site has already been set up. Sign in instead.": setup already completed; sign in. |
| Admin Site version is `dev`, changelog empty | Binary was built without `-ldflags` (or systemd cwd is not the git checkout). Fetch tags, rebuild, restart. See [[Building-the-server]]. |
| Phone app cannot reach the server | Use the machine's LAN IP, not `localhost` on the device, and set `HOST=0.0.0.0`. |

`GET /api/v2/health` is the first check: it returns `{"ok":true}`, or 503 with `{"ok":false}` when Postgres or the state store is down. Version and per-backend detail are admin-only at `/api/v2/admin/system/health`.
