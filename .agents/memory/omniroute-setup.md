---
name: OmniRoute Setup
description: How OmniRoute (Next.js AI gateway) was installed and wired into the Replit artifact system
---

## What this is

OmniRoute is a cloned Next.js AI gateway (https://github.com/diegosouzapw/OmniRoute) running inside the monorepo, not a generated artifact. The app lives at `omniroute-app/` in the workspace root.

## Runtime details

- Port: 3000 (set via `PORT=3000` env var)
- Memory: needs `--max-old-space-size=4096` — 1024 caused OOM during webpack compilation
- SQLite DB: `/home/runner/workspace/.config/omniroute/storage.sqlite`
- Env file: `omniroute-app/.env` (JWT_SECRET, API_KEY_SECRET, INITIAL_PASSWORD=CHANGEME, PORT=3000, APP_LOG_TO_FILE=false)
- Active workflow: `artifacts/omniroute: web` (NOT the old standalone `OmniRoute` workflow)

## Artifact wiring

Artifact `artifacts/omniroute` is registered with `previewPath = "/"` and `localPort = 3000`, so the Replit proxy routes all `/` traffic to OmniRoute. The artifact.toml run command uses the absolute path:

```
run = "cd /home/runner/workspace/omniroute-app && NEXT_TELEMETRY_DISABLED=1 PORT=3000 node --max-old-space-size=4096 scripts/dev/run-next.mjs dev"
```

## npm install

Must use `--registry=https://registry.npmjs.org` to bypass Replit firewall blocking some packages (npm-run-path@6.0.0 etc.).

## Login

Default password: `CHANGEME` (set via INITIAL_PASSWORD in .env). Change in Settings after first login.

**Why:** OmniRoute is a fully self-contained Next.js app with its own instrumentation, SQLite, and background jobs. It does NOT use the monorepo's Postgres DB or api-server. The artifact wrapper is purely for Replit proxy routing.
