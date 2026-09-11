| Symptom | Likely cause |
|---------|----------------|
| Process exits immediately | Missing `.env`, or a required variable empty/invalid. See [[Configuration]]. |
| UI returns **503** | `web/dist` not built. Run `npm run build:web` in `full` mode. |
| `/` is 404 | `GOTODO_MODE=api` — there is no web UI. Use `full` or call `/api/v1` only. |
| API 401/403 or “API disabled” | REST not enabled. Admin UI, or `GOTODO_BOOTSTRAP_ENABLE_API=true`, then restart. |
| Auth / rate limit failures, `redis_ok: false` | Redis down or `REDIS_URL` wrong. Redis is required for `/api/v1`. |
| Cannot register | Invite-only is on. Use an invite, bootstrap an admin, or turn invite-only off in Admin. |
| JSON errors replaced with HTML | Reverse proxy `proxy_intercept_errors` / `error_page` rewriting API responses. See [[Reverse-proxy]]. |
| Assets 404 under a subpath | `BASE_PATH` does not match the public prefix, or SPA not rebuilt after changing it. |
| Old `/app/...` bookmarks | UI is at `/` (or `BASE_PATH`). Legacy `/app/` redirects; update proxies that mount only `/app`. |
| Email stopped after changing secrets | Rotated `SESSION_KEY` without re-entering Mailgun/SMTP password in Admin → Email. |
| Bootstrap key missing on later boots | The `bootstrap` key is printed **once**. Create a new key in Settings. |
| Admin Site version is `dev`, changelog empty | Binary was built without `-ldflags` (or systemd cwd is not the git checkout). Fetch tags, rebuild, restart. See [[Building-the-server]]. |
| Phone app cannot reach the server | Use the machine’s LAN IP, not `localhost` on the device. |

`GET /api/v1/health` is the first check: `mode`, `api_enabled`, `redis_ok`.
