## Requirements

* Go 1.24+
* PostgreSQL
* Redis (required for `/api/v1` auth, rate limits, and device SSO)
* Node.js + npm (to build or develop the Vue UI)

## Quick start (full mode)

Default path: one process serves `/api/v1` and the Vue UI at `/` (or under `BASE_PATH`, for example `/gotodo/`).

1. Copy the example env file and edit values:

```bash
cp .env.example .env
```

**`.env` is required.** The process exits on startup if the file is missing from the working directory, or if any required variable is empty or invalid.

Required values:

```
DB_HOST=localhost
DB_PORT=5432
DB_USER=youruser
DB_PASSWORD=yourpassword
DB_NAME=gotodo
SESSION_KEY=your-32-char-or-longer-secret-key!!
REDIS_URL=redis://localhost:6379/0
```

Optional keys and bootstrap flags are listed in [[Configuration]] and [`.env.example`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/.env.example).

2. Build the Vue UI (without `web/dist`, the UI path returns **503**):

```bash
npm run build:web
```

3. Run the server (`make run` stamps the latest git tag into the process):

```bash
make run
```

Or `go run .` from a tagged checkout (version is resolved from `git describe` at start). For a binary you will copy out of the tree (systemd, `/var/www/…`), stamp the tag at compile time — see [[Building-the-server]]:

```bash
make build
./GoTodo
```

Open http://localhost:8080/

## API-only mode

Run the JSON API without serving the UI:

```bash
export GOTODO_MODE=api
export GOTODO_BOOTSTRAP_ADMIN_EMAIL=admin@example.com
export GOTODO_BOOTSTRAP_ADMIN_PASSWORD='choose-a-strong-password'
export GOTODO_BOOTSTRAP_ENABLE_API=true
export GOTODO_BOOTSTRAP_CREATE_API_KEY=true
# Also set DB_*, SESSION_KEY, REDIS_URL in .env

go run . --mode=api
curl -s http://localhost:8080/api/v1/health
```

On first boot, bootstrap may print a one-time API key named `bootstrap`. Use `Authorization: Bearer <key>` against `/api/v1`. See [[API]].

In `api` mode, `/` is not the web app (expect 404).

## Database

Migrations run automatically on startup (`internal/storage/migrations.go`). You do not run a separate migrate command.

## Next

* [[Building-the-server]] to stamp the git tag into a production binary
* [[Configuration]]
* [[Reverse-proxy]] for a public URL or subpath
* [[Local-development]] for Vite hot reload and tests
