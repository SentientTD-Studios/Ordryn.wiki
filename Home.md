Ordryn (also called GoTodo) is a self-hosted task manager: Go, PostgreSQL, Redis, and a Vue 3 UI. One binary serves either the web app plus JSON API, or the API alone.

| Mode | Env / flag | Serves the Vue UI? | Typical use |
|------|------------|--------------------|-------------|
| **full** (default) | `GOTODO_MODE=full` or omit | Yes, at `/` (or `BASE_PATH`) when `web/dist` is built | Normal self-host |
| **api** | `GOTODO_MODE=api` or `--mode=api` | No | Headless hosts, mobile, and scripts |

You only need [this repository](https://github.com/SentientTD-Studios/Ordryn). Android and example clients live in other repos and are optional.

## Docs

* [[Self-hosting]] — install and first run
* [[Building-the-server]] — stamp the git tag into the binary (`make build`, systemd)
* [[Configuration]] — `.env`, bootstrap, email, site overlay
* [[Reverse-proxy]] — nginx, `BASE_PATH`, HTTPS
* [[Upgrading]] — migrations and required operator changes
* [[API]] — auth, keys, and the OpenAPI contract
* [[Example-clients]] — sample programs in other repositories
* [[Local-development]] — Vite, tests, releasing
* [[Troubleshooting]]

The machine-readable API contract is [`openapi.yaml`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/openapi.yaml) in the server repo (also served at `GET /openapi.yaml` on a running instance). A running **full** mode site also has in-app docs at `/docs/api/v1`.
