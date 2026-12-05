# 7. Deployment view

This section shows how Cipher is built, run and hosted, using only the files in the repository. The diagram is in the [C4 deployment page](../03-c4-model/05-deployment.md).

## Build and run

### Quickstart (Docker)

From `README.md`:

```bash
cp .env.example .env && pnpm setup && docker compose up --build
```

Then open the app on port 8080 of the host. `pnpm setup` runs `scripts/bootstrap-env.mjs`, which fills in generated secrets in `.env`. Do not commit `.env`.

### Local development

From `README.md`:

```bash
pnpm install
pnpm setup
pnpm dev
```

`pnpm dev` starts only the `mongo` service with Docker, seeds the database if it is empty, and runs the server and the Vite dev server together. The API runs on port 4000 and Vite on port 5173. Vite proxies `/api` and `/socket.io` to the API.

### Checks

From the root `package.json` scripts: `pnpm typecheck` (all packages), `pnpm lint` (ESLint), `pnpm test` (Vitest, with `unit` and `integration` projects). The test count is not confirmed here; see [§10](10-quality-requirements.md) and R-13 in [§11](11-risks-and-technical-debt.md).

## Container image

`Dockerfile` has four stages on `node:22-bookworm-slim`:

| Stage | Purpose |
|-------|---------|
| `deps` | Installs all dependencies with `pnpm install --frozen-lockfile` |
| `build` | Runs the web build (`tsc` then Vite), then the server build (`tsup`) |
| `prod-deps` | Installs production dependencies only |
| `runtime` | Copies the built output and production dependencies, runs as user `node` |

Runtime settings: `NODE_ENV=production`, `SERVE_STATIC=true`, `WEB_DIST_DIR` set to the built web app, `PORT=4000`, port 4000 exposed. The health check calls `/api/health/ready`. The start command is `node dist/main.js`.

## Compose services

From `docker-compose.yml`:

| Service | Image or build | Notes |
|---------|----------------|-------|
| `mongo` | `mongo:8.0` | Bound to `127.0.0.1` only. Healthcheck with `mongosh` ping. Volume `mongo-data` |
| `app` | Built from `Dockerfile` | Host port 8080 maps to 4000. Read-only root filesystem, `/tmp` on tmpfs, all capabilities dropped, `no-new-privileges` |
| `seed` | Built from `Dockerfile` | One-shot. Runs `dist/scripts/seed.js --if-empty` after the app is healthy |
| `coturn` | `coturn/coturn:4.6` | Only with `--profile turn`. Host networking. Denies private IP ranges as TURN peers |

## Hosting: Render

`render.yaml` is a Render blueprint with one `web` service named `cipher-rtc`. It uses the Docker runtime, the free plan, the Oregon region and `/api/health/ready` as the health check path. `TRUST_PROXY` is set to `1` because Render puts one proxy in front of the container.

Render generates these secrets for each environment: `CSRF_KEY`, `PASSWORD_PEPPER`, `DATA_ENCRYPTION_KEY`, `BLIND_INDEX_KEY`, `IP_HASH_KEY` and `ENUM_KEY`. The values set in the dashboard are `MONGO_URI`, `APP_ORIGIN`, `ALLOWED_ORIGINS`, `JWT_PRIVATE_KEY_B64` and `JWT_PUBLIC_KEY_B64`.

`render.yaml` sets `DEMO_MODE` to `true`. See risk R-02 in [§11](11-risks-and-technical-debt.md).

Environments that the repository shows: a developer machine (compose or `pnpm dev`) and the Render service. Production hosting beyond these is not in the repository.

## Environment variables (names only)

Values come from `.env` locally, from the compose `env_file`, or from the hosting dashboard. This list names the variables that `apps/server/src/config/env.ts` reads. The defaults are the code defaults. Secrets have no default.

| Environment variable | Purpose | Default in code | Required |
|----------------------|---------|-----------------|----------|
| `NODE_ENV` | `development`, `test` or `production` | `development` | No |
| `PORT` | HTTP port | `4000` | No |
| `LOG_LEVEL` | Log level | `info` | No |
| `MONGO_URI` | MongoDB connection string | none | Yes |
| `MONGO_HOST_PORT` | Host port for the compose MongoDB (read by compose, not by the server) | `27017` | No |
| `APP_ORIGIN` | Browser origin, used for CSRF checks | none | Yes |
| `ALLOWED_ORIGINS` | Comma-separated origins for CORS and Socket.IO | none | Yes in production |
| `COOKIE_SAMESITE` | `strict`, `lax` or `none` | `strict` | No |
| `TRUST_PROXY` | Reverse-proxy hops to trust for client IPs | `0` | No |
| `JWT_PRIVATE_KEY_B64`, `JWT_PUBLIC_KEY_B64` | Ed25519 key pair, base64 PEM | none | Yes |
| `JWT_KID` | Key identifier | `k1` | No |
| `CSRF_KEY`, `PASSWORD_PEPPER`, `DATA_ENCRYPTION_KEY`, `BLIND_INDEX_KEY`, `IP_HASH_KEY`, `ENUM_KEY` | Server secrets, each at least 32 bytes | none | Yes |
| `ACCESS_TOKEN_TTL_S` | Access token lifetime in seconds | `600` | No |
| `REFRESH_TOKEN_TTL_S` | Refresh token idle lifetime | 14 days | No |
| `REFRESH_ABSOLUTE_TTL_S` | Refresh token absolute lifetime | 30 days | No |
| `MAX_UPLOAD_BYTES` | Upload size limit | 25 MiB | No |
| `MAX_CALL_PARTICIPANTS` | Participant cap for calls, 2 to 8 | `4` | No |
| `TURN_HOST`, `TURN_STATIC_AUTH_SECRET`, `TURN_TTL_S` | Optional TURN relay settings | `TURN_TTL_S` is `300` | No |
| `SERVE_STATIC`, `WEB_DIST_DIR` | Serve the built app from the server. `WEB_DIST_DIR` is the folder of the built web app | `false`, and a relative default to the web build output | No |
| `RATE_LIMIT_DISABLED` | Turns off HTTP rate limits. Refused in production | `false` | No |
| `SEED_PASSWORD` | Password for the demo accounts | a documented demo default (see R-02) | No |
| `DEMO_MODE` | Shows one-click demo logins | `false` | No |

## Operations notes

- `GET /api/health` and `GET /api/health/ready` report status. `GET /api/health/config` reports configuration values such as the demo flag and the participant cap.
- On `SIGTERM` or `SIGINT`, the server tells clients it is draining, closes Socket.IO and HTTP, then disconnects from MongoDB. A hard exit follows after 10 seconds (`apps/server/src/main.ts`).

**Evidence:** `Dockerfile`, `docker-compose.yml`, `render.yaml`, `README.md`, `apps/server/src/config/env.ts`, `apps/server/src/main.ts`, `apps/server/src/http/routes/health.routes.ts`, `package.json`
