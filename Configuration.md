Canonical list: [`.env.example`](https://github.com/SentientTD-Studios/Ordryn/blob/main/.env.example) in the server repo. Environment variables always win over `config/config.json` for overlapping keys (including `BASE_PATH` / `USE_HTTPS`).

Most runtime settings (email, uploads, image hosting, GitHub, trash retention, registration) are **not** in `.env`. They live in the database and are edited in the Admin UI. See [[Admin-settings]].

## Required

The process will not start if `.env` is missing from the working directory or these are empty:

| Variable | Purpose |
|----------|---------|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | PostgreSQL |
| `SESSION_KEY` | Session cookies and encryption of stored secrets such as email, S3, and GitHub OAuth credentials (32+ characters) |

Redis is **not** required. Every `/api/v2` request needs a state store — sign-in lockouts, rate limits, device/SSO handshakes, undo tokens, and live updates — but that store can be your PostgreSQL database: set `STATE_STORE=postgres` (or leave everything unset and configure no Redis, and Postgres is chosen automatically).

## Optional

| Variable | Default | Purpose |
|----------|---------|---------|
| `STATE_STORE` | (auto) | `postgres` or `redis`. Unset: Redis when `REDIS_URL`/`REDIS_ADDR` is set, otherwise Postgres. `postgres` uses the main database — no extra service; live updates work across app instances via LISTEN/NOTIFY, which needs a direct or session-pooled connection, not PgBouncer transaction mode. |
| `REDIS_URL` | (unset) | Redis connection for the state store, e.g. `redis://localhost:6379/0`. Alternative: `REDIS_ADDR` plus optional `REDIS_PASSWORD`. |
| `PORT` | `8080` | Listen port |
| `HOST` | `127.0.0.1` | Listen address. The default only accepts local connections, which suits a reverse proxy on the same machine. Set `0.0.0.0` to reach the server directly from other machines, for example a phone on your LAN or a container port mapping. |
| `ORDRYN_MODE` | `full` | `full` = UI + API, `api` = JSON only. `--mode=api` on the command line wins. |
| `BASE_PATH` | `/` | Public URL prefix, e.g. `/gotodo` |
| `USE_HTTPS` | `false` | Marks session cookies Secure. Also Secure when `PUBLIC_URL` starts with `https://`. `ENV=production` alone does not set the flag. |
| `DB_SSLMODE` | `disable` | Set `require` (or `true`) to use SSL for PostgreSQL |
| `DB_MAX_CONNS` | `20` | Database pool size |
| `DB_STATEMENT_TIMEOUT` | `60s` | Per-statement limit in Postgres syntax; a statement running past it is cancelled. `0` disables. |
| `DB_IDLE_IN_TX_TIMEOUT` | `5min` | Kills sessions idle inside a transaction (Postgres syntax). `0` disables. |
| `PUBLIC_URL` | (unset) | Public origin of the site, including any path prefix, e.g. `https://todo.example.com/gotodo`. Used for links in emails such as password resets and for `{url}` task links in extension messages; without it those are built from the request's Host header, which a client can forge. Strongly recommended for any public site. |
| `TRUSTED_PROXIES` | `loopback` | Addresses allowed to set `X-Forwarded-For` (used for rate limits and sign-in lockouts): comma-separated IPs or CIDR ranges, `loopback` (a proxy on the same host), `private` (also private networks, e.g. nginx in another container), or `none`. The server warns when it sees `X-Forwarded-For` from an address that isn't listed. See [[Reverse-proxy]]. |
| `METRICS_TOKEN` | (unset) | Prometheus metrics at `/metrics`, off unless set. Scrape with `Authorization: Bearer <token>`. |
| `BACKUP_DIR`, `BACKUP_INTERVAL_HOURS`, `BACKUP_KEEP` | (off), `24`, `7` | Scheduled `pg_dump` backups of the database when `BACKUP_DIR` and `BACKUP_INTERVAL_HOURS` are set; keep the newest `BACKUP_KEEP`. Needs `pg_dump` installed, or set `PG_DUMP_PATH`. |
| `EXTENSIONS_DIR` | `data/extensions` | Where extension folders are loaded from. See [[Extensions]]. The old name `MODS_DIR` still works. |
| `ENV` | (unset) | `production` adds a `Strict-Transport-Security` header. Only set it when the site is served over HTTPS. |
| `GITHUB_REPO`, `GITHUB_TOKEN` | (unset) | `owner/repo` to pull the in-app changelog from GitHub Releases. The token only raises GitHub's rate limit. |
| `SITE_NAME`, `DEFAULT_TIMEZONE`, `SHOW_CHANGELOG`, `ASSET_VERSION` | (see example) | Branding overlay. Site version is the running binary (git tag), not an env/config field. See [[Building-the-server]]. |

Only `ORDRYN_MODE` keeps a legacy alias: `GOTODO_MODE` still works, and if both are set `ORDRYN_MODE` wins. No other variable has a `GOTODO_*` fallback.

## First-run setup

The old `ORDRYN_BOOTSTRAP_*` variables are gone. While the site has no user accounts, each start prints a **setup token** to the log instead:

* **Full mode**: open `/setup` in a browser and enter the token from the log.
* **API mode**: `POST /api/v2/setup` with JSON `{setup_token, email, user_name, password, confirm_password, timezone, site_name, site_mode, registration, enable_api}`. This creates the first admin account, signs it in, and applies those choices (`GET /api/v2/setup` only reports `{"setup_required": true|false}`).

The token **changes on every restart until setup is finished**, so always use the one from the most recent start. `enable_api` decides whether external REST API access is open from the outset; you can flip it later in **Admin → Site settings**. After setup, create personal keys under **Settings → API keys** — see [[Example-clients]].

## Email

Outbound mail (password resets, invites, notification email) is configured in **Admin → Email** (Mailgun or SMTP), not in `.env`. See [Admin-settings](Admin-settings#email).

Older installs that set `MAILGUN_API_KEY`, `MAILGUN_DOMAIN`, and `FROM_EMAIL` in `.env` are imported into Admin once, the first time the server starts with no email provider configured. After that the env values are ignored and can be removed.

**Rotating `SESSION_KEY` requires re-entering every stored secret**: the Mailgun API key or SMTP password, the S3 secret key, and the GitHub OAuth client secret.

## Site overlay JSON

[`config/config.json.example`](https://github.com/SentientTD-Studios/Ordryn/blob/main/config/config.json.example) is an optional overlay (`basePath`, `useHttps`, site name, timezone, changelog). Env still wins when both are set.
