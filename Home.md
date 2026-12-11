# SignalLead Setup Guide

## What it does

SignalLead lets account owners create embeddable lead-capture widgets. Visitors submit leads; owners manage widgets and view submissions in the dashboard.

## Architecture

```mermaid
flowchart LR
  Browser -->|8080| Nginx
  Nginx --> React
  React -->|API and widget requests| Nginx
  Nginx --> Express
  Visitor -->|Embedded widget| Nginx
  Express --> Routes --> Controllers --> Repositories --> Knex
  Knex --> PostgreSQL
  Controllers --> GeoIP[ip-api.com / ipapi.co]
  Controllers --> Webhook[Optional webhook]
```

Stack: Node.js 22, Express, React 19, TypeScript, Vite, Tailwind CSS, Knex, PostgreSQL, and Nginx. Direct backend runs use SQLite when `DATABASE_URL` is unset.

## Key files

- `server.js` — checks the database and starts Express.
- `src/app.js` — middleware, `/health`, and route mounting.
- `src/routes/`, `src/controllers/` — API endpoints and request handling.
- `src/repositories/` — Knex database queries.
- `src/services/` — Geo-IP and webhook integrations.
- `src/migrations/` — database schema changes.
- `frontend/src/pages/` — landing, dashboard, and widget sandbox.
- `frontend/src/api/index.ts` — frontend API client.
- `docker-compose.yml`, `Dockerfile`, `frontend/Dockerfile` — local services and builds.
- `.devcontainer/devcontainer.json` — Codespaces image, dependency setup, and forwarded ports.

## Database and API

Compose runs PostgreSQL with a persistent local `postgres-data` volume. Knex runs pending migrations before the backend starts:

1. `init_schema.js` creates `users`, `widgets`, and `submissions`.
2. `init_schema_add_name_to_users.js` adds `users.name`.

Knex records completed migrations and skips them on later starts. There are no seed scripts or pre-created accounts; register in the UI.

| Method and path | Purpose |
|---|---|
| `GET /health` | Database connectivity check |
| `POST /api/auth/register`, `/login`, `/logout` | Session authentication |
| `GET/POST /api/widgets`, `PATCH/DELETE /api/widgets/:id` | Authenticated widget management |
| `GET /api/widgets/:public_api_key/config` | Public widget configuration |
| `GET /widget.js` | Embedded widget script |
| `POST /api/submissions/:public_api_key` | Public lead submission |
| `GET /api/submissions` | Authenticated owner submissions |

Users own widgets; widgets own submissions. Deleting a widget cascades to its submissions.

## Create and launch in GitHub Codespaces

1. On the GitHub repository page, select **Code → Codespaces → Create codespace on main**. The repository's `.devcontainer/devcontainer.json` selects Node 22, installs dependencies, and enables Docker-in-Docker.
2. In the Codespaces terminal, run these commands from the repository root:

   ```bash
   # Compose requires both env files; don't overwrite existing local settings.
   [ -f .env ] || cp .env.example .env
   [ -f frontend/.env ] || cp frontend/.env.example frontend/.env

   # Build the images and start PostgreSQL, the backend, and the frontend.
   docker compose up -d --build

   # Check container state.
   docker compose ps

   # Check migration and backend startup output.
   docker compose logs --tail=100 backend

   # Confirm the backend can reach its database.
   curl -i http://localhost:3000/health
   ```

3. Wait for successful migrations and `Widget Platform listening on http://localhost:3000`. The health request should return HTTP 200 with `status: "OK"` and `database: "Connected"`.
4. Open the **Ports** tab and select port **8080 → Open in Browser** to view the dashboard. Keep port 5432 private.

| Port | Service | Use |
|---|---|---|
| 8080 | Nginx + React frontend | Open this port to use the app. It is included in `.devcontainer/devcontainer.json` for forwarding. |
| 3000 | Express backend | API and `/health` endpoint; useful for terminal checks. |
| 5173 | Vite dev server | Optional hot-reload frontend, not used by the Compose frontend. |
| 5432 | PostgreSQL | Database connection; do not make public. |

Compose sets the backend's `DATABASE_URL` to its PostgreSQL service, overriding the placeholder in `.env.example`. Direct `npm start` instead requires a valid PostgreSQL URL or no `DATABASE_URL` (SQLite). Never commit credentials.

If this Codespace was already open when `forwardPorts` changed, rebuild/reopen the devcontainer or forward port 8080 manually from the Ports tab.

### Optional Vite development server

Use this instead of the Compose frontend for hot reload. Configure a host-reachable database URL in root `.env` first.

```bash
# Repository root
npm ci
(cd frontend && npm ci)
npm run migrate
npm start
```

In another terminal:

```bash
cd frontend
npm run dev -- --host 0.0.0.0
```

Open port 5173. Vite proxies `/api` and `/widget.js` to port 3000. Do not run this backend and the Compose backend at the same time.

## First-use walkthrough

1. Open the frontend on port 8080. Select **Start Building** or **Sign In**.
2. At `/auth`, choose **Sign up** and enter a name, email, and password of at least 8 characters. Registration creates the account and session, then opens `/dashboard`.
3. In **Settings**, create a workspace, enter its name, add the exact allowed website origin (scheme, host, and port), and save. The backend generates a public API key.
4. Open **Sandbox**, load the widget, and submit a name and valid email. The backend checks the origin, rate limit, honeypot, and payload; looks up location; stores the submission; then optionally sends a webhook.
5. Return to **Telemetry** and select the submission to inspect its payload and available location data.
6. **Sign Out** ends the session. Deleting a widget requires typing its name and also deletes its submissions.

The generated widget currently collects name and email. User journeys are based on source inspection; the app has not been started or browser-tested for this guide.

## Environment variables

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL URL; unset selects SQLite for direct backend runs. |
| `PORT` | Backend port; defaults to 3000. |
| `SESSION_SECRET` | Session cookie signing secret. Code has an insecure fallback; set a strong secret outside local development. |
| `NODE_ENV` | Enables secure session cookies when set to `production`. |
| `DASHBOARD_URL` | CORS dashboard origin; defaults to `http://localhost:5173`. |
| `N8N_HOST`, `N8N_PORT`, `N8N_WEBHOOK_PATH` | Optional fallback webhook configuration. Compose does not start n8n. |
| `VITE_API_URL` | Optional frontend API base URL; defaults to same-origin. |
| `BASE_URL` | Optional API test target; defaults to `http://localhost:3000`. |

`frontend/.env.example` contains `VITE_BACKEND_URL`, which the current frontend does not use.

## Checks and commands

From the repository root:

```bash
npm test
```

From `frontend/`:

```bash
npm run build
npm run lint
```

The API tests catch network failures and can pass when the backend is unavailable; verify startup and `/health` separately.

## Common issues and limitations

- Direct `npm start` with the template `DATABASE_URL` fails authentication; Compose overrides it for local PostgreSQL.
- SQLite previously failed in this environment with `GLIBC_2.38 not found`. Prefer Compose PostgreSQL; rebuilding SQLite from source worked here with `npm rebuild sqlite3 --build-from-source`.
- Compose has no PostgreSQL health check, so migrations may race database startup. Check `docker compose logs db` and `docker compose logs backend`.
- For widget 403 errors, configure the exact browser origin; Codespaces origins are not `localhost`.
- Webhooks are incomplete: Compose has no n8n service, the schema has no `webhook_url` column, and the dashboard has no webhook editor.
- Sessions use the default in-memory store and a fallback secret; not suitable for production.
- Geo-IP requests are external and awaited before saving. The primary provider uses HTTP.
- The widget script inserts the database-backed title with `innerHTML`; review this before production.

## Stop and reset

From the repository root:

```bash
docker compose down
docker compose up -d
```

`docker compose down` preserves the database volume. `docker compose down -v` deletes it and all local database data; use only when that data is disposable.
