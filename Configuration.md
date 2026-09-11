Canonical list: [`.env.example`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/.env.example) in the server repo. Environment variables always win over `config/config.json` for overlapping keys (including `BASE_PATH` / `USE_HTTPS`).

## Required

The process will not start if `.env` is missing or these are empty:

| Variable | Purpose |
|----------|---------|
| `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME` | PostgreSQL |
| `SESSION_KEY` | Session cookies and encryption of email provider secrets (32+ characters) |
| `REDIS_URL` | Redis; required for `/api/v1` |

If `REDIS_URL` is unset you can use `REDIS_ADDR` and optional `REDIS_PASSWORD` instead.

## Optional

| Variable | Default | Purpose |
|----------|---------|---------|
| `PORT` | `8080` | Listen port |
| `GOTODO_MODE` | `full` | `full` = UI + API, `api` = JSON only |
| `BASE_PATH` | `/` | Public URL prefix, e.g. `/gotodo` |
| `USE_HTTPS` | `false` | Cookie Secure flag / HTTPS assumptions |
| `SITE_NAME`, `DEFAULT_TIMEZONE`, `SHOW_CHANGELOG`, `ASSET_VERSION` | (see example) | Branding overlay. Site version is the running binary (git tag), not an env/config field. See [[Building-the-server]]. |

## First-boot bootstrap

Idempotent; safe to leave set after first run:

```
GOTODO_BOOTSTRAP_ADMIN_EMAIL=admin@example.com
GOTODO_BOOTSTRAP_ADMIN_PASSWORD=change-me
GOTODO_BOOTSTRAP_ENABLE_API=true
GOTODO_BOOTSTRAP_CREATE_API_KEY=true
```

* Creates the admin user if missing.
* `GOTODO_BOOTSTRAP_ENABLE_API=true` turns on the REST API (`site_settings.enable_api`).
* `GOTODO_BOOTSTRAP_CREATE_API_KEY=true` mints a key named `bootstrap` **once**. The full secret is printed on first boot and is not shown again.

You can also enable the API later in the admin UI (full mode) or create keys under Settings.

## Email

Outbound mail (password resets, daily digest) is configured in **Admin → Email** (Mailgun or SMTP), not in `.env`. The From address is independent of the sending domain.

Provider secrets are encrypted with `SESSION_KEY`. **Rotating `SESSION_KEY` requires re-entering the Mailgun API key or SMTP password.**

## Site overlay JSON

[`config/config.json.example`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/config/config.json.example) is an optional overlay (`basePath`, `useHttps`, site name, timezone, changelog). Env still wins when both are set.
