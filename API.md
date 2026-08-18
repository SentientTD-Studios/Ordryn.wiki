JSON API for tasks, projects, tags, saved views, and account settings. Enable it in Admin (full mode) or with `GOTODO_BOOTSTRAP_ENABLE_API=true`. Redis must be up.

## Canonical contract

Do not treat this wiki page as the path-by-path reference.

* Source file: [`openapi.yaml`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/openapi.yaml) in the server repo
* On a running instance: `GET /openapi.yaml`
* In the Vue UI (full mode): `/docs/api/v1`

Breaking changes go to `/api/v2`; `/api/v1` stays additive.

## Authentication

Three mechanisms, same `/api/v1` resources:

| Mechanism | Who | How |
|-----------|-----|-----|
| **Bearer API key** | Scripts, Android, other clients | `Authorization: Bearer <key>` |
| **Session cookie** | Vue SPA | `POST /api/v1/auth/login` or register; httpOnly cookie; send credentials with requests |
| **Device SSO** | Native apps | `POST /api/v1/auth/device/code` (optional `"redirect_uri"`), user approves at `/auth/device`, app receives the token |

API keys are created under **Settings** (or bootstrap). The secret is shown **once** at creation. Revoked keys stop immediately.

Anonymous `GET /api/v1/me` returns HTTP 200 with JSON `null` when there is no session.

## Smoke tests

Health (no auth):

```bash
curl -s http://localhost:8080/api/v1/health | jq .
# Expect api_enabled=true, redis_ok=true when Redis is up
```

Session:

```bash
curl -s -c /tmp/gotodo.cookies -H 'Content-Type: application/json' \
  -d '{"email":"admin@example.com","password":"choose-a-strong-password"}' \
  http://localhost:8080/api/v1/auth/login | jq .

curl -s -b /tmp/gotodo.cookies http://localhost:8080/api/v1/me | jq .
```

Bearer:

```bash
export KEY='paste-key-here'
curl -s -H "Authorization: Bearer $KEY" http://localhost:8080/api/v1/me | jq .
curl -s -H "Authorization: Bearer $KEY" \
  -H 'Content-Type: application/json' \
  -d '{"title":"API smoke task"}' \
  http://localhost:8080/api/v1/tasks | jq .
```

Invite-only signup: pass `invite_token` on register, or disable invite-only as admin.

## Device authorization (apps)

1. Run Ordryn in `api` or `full` mode with API enabled and Redis.
2. Point the app at `http://<lan-ip>:8080` (not `localhost` on the phone).
3. Either paste a Bearer key, or start device SSO: `POST /api/v1/auth/device/code` with optional `"redirect_uri":"ordryn://auth-complete"` → open the verification URL → approve in the SPA at `/auth/device` → the browser returns to the app.

Sample programs: [[Example-clients]].
