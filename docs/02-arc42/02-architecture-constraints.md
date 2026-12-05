# 2. Architecture constraints

This section lists the limits the team did not choose: runtimes, platforms, hosting, the course context and the coding rules.

## Technical constraints

| Constraint | Background / evidence |
|------------|----------------------|
| Node.js 22.12 or later (`engines`). The Docker image is based on `node:22-bookworm-slim` | `package.json`, `Dockerfile` |
| pnpm 10.5.1, pinned with `packageManager`. npm and yarn are not used | `package.json`, `CLAUDE.md` |
| TypeScript 5.9.3 across the workspace | `package.json` |
| React 19 in the browser, Express 5 and Socket.IO 4 on the server, Zod 4 for validation, Mongoose 9 for MongoDB | `apps/web/package.json`, `apps/server/package.json`, `packages/shared/package.json` |
| MongoDB 8.0 in compose. The database runs standalone, with no multi-document transactions | `docker-compose.yml`, `README.md` |
| Browser cryptography uses WebCrypto. The account key derivation runs Argon2id compiled to WebAssembly (`hash-wasm`) | `packages/crypto/src/account.ts`, `packages/crypto/package.json` |
| Access tokens are Ed25519 JWTs (EdDSA), verified with `jose` | `apps/server/src/crypto/tokens.ts`, `apps/server/src/config/env.ts` |
| The Content Security Policy must allow WebAssembly compilation (`'wasm-unsafe-eval'`) and nothing broader | `apps/server/src/http/security.ts` |
| Calls are peer to peer. The server relays only signalling | `docs/WEBRTC.md`, `apps/server/src/realtime/handlers/rtc.ts` |
| Single server instance. Socket registries and rate limiters live in memory | `README.md`, `apps/server/src/realtime/buckets.ts` |
| Vercel cannot host the backend, because it has no long-lived WebSocket support | `README.md`, `render.yaml` |
| The free hosting tier sleeps after about 15 minutes idle | `render.yaml`, `README.md` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|----------------------|
| The project is a course deliverable (CodeAlpha Task 4) | `README.md` |
| Licence is MIT | `LICENSE` |
| No CI workflow is in the repository. There is no `.github` folder | Repository listing |
| The demo must run with one command, and reviewers use it | `README.md` quickstart |

## Conventions

| Convention | Background / evidence |
|------------|----------------------|
| ES modules everywhere. Import specifiers use explicit `.js` extensions, even in `.ts` files | `CLAUDE.md`, `apps/server/src/main.ts` |
| Internal packages use `workspace:*` and are not duplicated | `CLAUDE.md`, `apps/server/package.json` |
| No secret has a default value in code. Missing or placeholder secrets stop the server at boot in production | `apps/server/src/config/env.ts` |
| Every client-to-server event takes `(payload, ack)`, and every schema is `.strict()` | `apps/server/src/realtime/handler.ts`, `docs/ARCHITECTURE.md` |
| The seed script and the tests use the same crypto code that the browser uses | `apps/server/src/scripts/seed.ts` |
| Language of the UI and docs: English. No i18n library is in the manifests | Observed in the UI and docs (inferred) |

**Evidence:** `package.json`, `Dockerfile`, `docker-compose.yml`, `render.yaml`, `apps/server/src/config/env.ts`, `apps/server/src/http/security.ts`, `CLAUDE.md`
