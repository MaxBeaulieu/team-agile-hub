# Command Center : handoff

Command Center (previously team-agile-hub) is our internal agile tool. For now, only Quick Retro is used and `/` redirects to it. This page is the starting point for whoever takes over the project : where it stands, what's left to do, and everything Mat Marini (DevOps) needs to host it.

The phase-by-phase details are in `SELFHOST_MIGRATION_PLAN.md` and the deeper design is in `docs/architecture/selfhost-migration.md`. If they disagree with this page, this page is the most recent (2026-12-07).

## Where are we at?

We moved off Supabase, Vercel and Fly.io. The app is now 4 containers started with Docker Compose :

- `postgres` : Postgres 17, never exposed outside the Docker network
- `backend` : .NET API + the SignalR hub for realtime (`/api/*` and `/hub/*`)
- `frontend` : Next.js
- `proxy` : Caddy, routes `/api/*` and `/hub/*` to the backend and everything else to the frontend

Supabase is completely gone from the code. The DB migrations run by themselves when the backend starts.

Login goes through one fixed test account (`POST /api/auth/dev-login`) until Entra ID is set up. Guest login (`POST /api/auth/guest`) is the real thing.

The images are in `docker-registry.ao1.amilia.com` (`command-center-backend` and `command-center-frontend`, tag `latest`) and match what's on `master`.

What was actually tested on the Docker stack : test login, guest login, Quick Retro and the realtime hub (including behind plain HTTP, the way it will run behind HAProxy). Everything else was converted but never walked through against Postgres.

## What's left on our side

1. Rotate the Jira OAuth client secret. What looks like the real ID and secret are committed in `backend/.env.example`. Rotate it in the Atlassian developer console, replace both values with placeholders, and give the new ones to Mat privately.
2. Entra ID login on the backend (Phase 2 in the plan). Replace `DevLogin` in `backend/Controllers/AuthController.cs` with the Entra login/callback and the JIT provisioning. Blocked until IT creates the app registration (see the section for Mat below).
3. Entra login on the frontend. The login page becomes a "Sign in with Microsoft" button pointing to `/api/auth/entra/login`, and the "Sign in" button in `frontend/src/app/retro/join/[code]/page.tsx` goes there too. Do this after step 2.
4. Add `GET /api/health` (spec in `docs/architecture/selfhost-migration.md` §1.9) and switch the backend healthcheck in `docker-compose.yml` to it. Not blocking, but it would give Mat a proper URL for his HAProxy check.
5. Full test pass on the hosted stack (Phase 7 in the plan). Treat it as a first integration, not a QA pass, since most features never ran against Postgres. The Entra checks wait on step 2.
6. Once the hostname is known, update the Jira redirect URI in the Atlassian developer console to `https://<hostname>/api/jira/callback`.
7. Cleanup (Phase 8) : delete the `supabase/` folder, remove the Supabase/Vercel/Fly.io parts of `README.md`, then delete the Vercel, Fly.io and Supabase projects and revoke their keys. No data to migrate, nobody used the app before.
8. Decide when we add backups. Right now there are none (see below), which is fine until real team data lands in it.
9. Optional : finish the rename to command-center. Only the Docker project, image names and JWT issuer/audience were renamed. The repo, folder, package names, C# namespaces and docs still say team-agile-hub.

## For Mat (DevOps)

Everything below can be sent as is.

### What is it?

It's not a single container but a small Docker Compose stack (project name `command-center`). Only the proxy needs to be reachable by HAProxy :

- `command-center-proxy-1` (Caddy) : the only one with a port published on the host
- `command-center-backend-1` and `command-center-frontend-1` : images from `docker-registry.ao1.amilia.com`
- `command-center-postgres-1` : `postgres:17`, internal only

### Files needed on the host

The simplest is to `git clone` the repo on the host. Otherwise, copy these 4 files keeping the folder structure :

- `docker-compose.yml`
- `Caddyfile`
- `postgres/init/01-create-app-role.sh`
- `.env.example`

The `.sh` file has to keep LF line endings. If it gets converted to CRLF (copied from a Windows checkout for example), Postgres won't create the app user and the backend won't start.

### Commands

```sh
docker login docker-registry.ao1.amilia.com   # only if the registry asks for it
cp .env.example .env                          # then fill it, see below
docker compose pull
docker compose up -d
docker compose ps                             # postgres, backend and frontend should be "healthy"
curl -i http://localhost:8080/auth/login      # should answer 200
```

To deploy a new version : `docker compose pull && docker compose up -d`. Logs : `docker compose logs -f backend` (or `frontend`, `proxy`).

Please don't scale the backend past 1 replica. Realtime and the startup migrations both assume a single instance.

### Ports

Only `8080` on the host, plain HTTP. HAProxy -> `http://<host>:8080`. Nothing else needs to be open.

### Environment variables (`.env`)

| Variable | Value |
|---|---|
| `DOMAIN` | `:80` (Caddy stays plain HTTP, HAProxy does TLS) |
| `PROXY_HTTP_PORT` | `8080` |
| `PROXY_HTTPS_PORT` | `127.0.0.1:8443` (nothing listens there, it just keeps 443 off the network) |
| `APP_PUBLIC_ORIGIN` | `https://<hostname>` |
| `POSTGRES_DB`, `POSTGRES_SUPERUSER`, `POSTGRES_APP_USER` | keep the defaults |
| `POSTGRES_SUPERUSER_PASSWORD`, `POSTGRES_APP_PASSWORD` | random, letters and digits only (no quotes) |
| `JWT_SIGNING_SECRET` | `openssl rand -base64 48` |
| `ENCRYPTION_KEY` | `openssl rand -hex 32` |
| `JIRA_CLIENT_ID`, `JIRA_CLIENT_SECRET` | sent privately |
| `JIRA_REDIRECT_URI` | `https://<hostname>/api/jira/callback` |
| `OPENAI_API_KEY` | sent privately |
| `ENTRA_TENANT_ID`, `ENTRA_CLIENT_ID`, `ENTRA_CLIENT_SECRET` | empty for now |
| `JWT_*_MINUTES`, `JWT_*_DAYS`, `REGISTRY`, `IMAGE_TAG` | keep the defaults |

Two things to know :

- The Postgres passwords are only applied the first time the volume is created. Changing them later in `.env` won't change them in the DB.
- `ENCRYPTION_KEY` encrypts the Jira tokens stored in the DB. Don't change it once set, or everyone will have to reconnect Jira.

### HAProxy

- HTTPS and HSTS on HAProxy are good with us. Keep HSTS without `includeSubDomains` / `preload` unless it's already your standard.
- `/hub/live` is a WebSocket (SignalR). It needs a long `timeout tunnel` (1h for example), otherwise realtime drops after the default timeout.
- Health check : `GET /auth/login`, expect 200. There's no `/api/health` yet (it's on our list).

### Data

The Postgres data lives in the `command-center_postgres_data` volume. There's no backup for now, which is OK since there's no real data yet. If you have a standard for Postgres backups, we'll take it before teams start using it for real.

Never run `docker compose down -v` : the `-v` deletes the volume, and with it the whole DB.

### What we need from IT

An Entra ID app registration for the login :

- single-tenant
- redirect URI `https://<hostname>/api/auth/entra/callback`, with `response_mode=form_post`
- scopes `openid`, `profile`, `email`
- we need the tenant ID, the client ID and a client secret (or a cert)

MFA, if wanted, is handled with Conditional Access on your side, nothing to do in the app.

### Open questions for Mat

- Who handles host hardening (firewall, SSH, OS updates)? If it's on your infra, we assume it's yours.
- Do we want a Jenkins job to deploy on merge to `master`, or do we keep it manual (`pull` + `up`) for now?
- Monitoring : can you alert on the containers being down and on disk space?
- Backups : see above.

## For developers

Run it locally :

1. Copy `.env.example` to `.env`. If 80/443 are already taken on your machine (Amilia's haproxy for example), set `PROXY_HTTP_PORT=8080` and `PROXY_HTTPS_PORT=8443`.
2. `docker compose up -d --build`
3. Open `https://localhost` (or `https://localhost:8443`), accept the self-signed cert and use "Continue with test account".

Ship a new version :

1. Connect to the VPN (the registry only resolves on it) and run `docker login docker-registry.ao1.amilia.com` once.
2. Run `scripts/build-and-push.ps1`. It pushes `latest`. With `-Tag v1.2.0` it pushes ONLY that tag, so Mat would then need `IMAGE_TAG=v1.2.0` in his `.env`.
3. Tell Mat so he runs `docker compose pull && docker compose up -d`.

If you have any questions, poke me (Max Beaulieu).
