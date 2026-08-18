Public URLs can stay at the site root or under a prefix such as `/gotodo`. Set `BASE_PATH` to that path only (no host), for example `BASE_PATH=/gotodo`.

The usual nginx pattern **strips** the prefix before Go. Build the SPA on the host after setting `BASE_PATH`:

```bash
cd web && rm -rf node_modules && npm ci && npm run build
```

(or `npm run build:web` from the repo root).

```nginx
location /gotodo/ {
    proxy_pass http://127.0.0.1:9000/;  # strip /gotodo
    proxy_intercept_errors off;

    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

**Do not** turn on `proxy_intercept_errors` (or equivalent `error_page` rewriting) for this location. It replaces API JSON 400/401 responses with HTML.

Browser: `/gotodo/…` · Go receives: `/…` · the SPA still knows the public prefix via `<meta name="gotodo-base">`. The server rewrites Vite `./assets` URLs to `/gotodo/assets/…` so nested routes work without a `<base href>` (which would break in-page `#` anchors).

Strip and preserve-prefix proxies can both work if `BASE_PATH` matches the public URL. For a subpath demo, set `BASE_PATH=/gotodo` and proxy `/gotodo/` to the backend.

Set `USE_HTTPS=true` when the site is served over TLS (cookie Secure flag). Terminate TLS at the proxy; Go can still listen on HTTP locally.

Contributor notes for the Vue app live in [`web/README.md`](https://github.com/SentientTD-Studios/Ordryn/blob/dev/web/README.md).
