These projects talk to Ordryn’s `/api/v2` (older ones may still use `/api/v1`, which remains a working alias). They are **not** required to self-host the server.

| Project | Role |
|---------|------|
| [ordryn-examples](https://github.com/SentientTD-Studios/ordryn-examples) | Example programs (not the server binary). Currently a desktop GUI (Fyne), interactive TUI, and one-shot CLI under [`terminal-gui/`](https://github.com/SentientTD-Studios/ordryn-examples/tree/main-clean/terminal-gui). |
| Ordryn-Android | Official Android client (separate repo) - this repo is private for the time being. |

Each example has its own README for build and usage.

Point clients at your server URL plus an API key (Settings, or the one-time bootstrap key). For a phone on the LAN, use the host’s LAN IP, not `localhost`, and set `HOST=0.0.0.0` on the server so it accepts LAN connections. See [[API]] for Bearer vs device SSO.

To add another language or sample app, put it in **ordryn-examples** (or its own repo) and link it from this page — do not vendor client demos into the server tree.
