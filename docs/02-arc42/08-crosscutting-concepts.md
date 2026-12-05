# 8. Crosscutting concepts

This section covers the concepts that apply across the whole system: sessions, authorisation, validation, errors, logging, browser policy, cryptography, persistence, rate limits and ordering.

## Authentication and sessions

- **Passwords.** The browser derives an Argon2id proof from the password. The server runs Argon2id again on that proof (`apps/server/src/crypto/passwords.ts`: 19 MiB memory, 2 iterations, parallelism 1). The client-side key-derivation parameters returned by `POST /api/auth/kdf-params` are Argon2id with 64 MiB and 3 iterations (`packages/crypto/src/account.ts`, `apps/server/src/services/auth.service.ts`). Unknown emails get a deterministic fake salt, so the response does not reveal whether an account exists.
- **Access tokens.** Ed25519 JWTs, verified with the `EdDSA` algorithm pinned. The lifetime is 600 seconds by default (`apps/server/src/crypto/tokens.ts`). The client keeps the token in memory only, in `apps/web/src/lib/api.ts`.
- **Refresh tokens.** The refresh token is in an HttpOnly cookie. Each refresh rotates it. A reused token revokes the whole family. A 10-second grace window lets two browser tabs share a token without logging each other out (`apps/server/src/services/auth.service.ts`).
- **Sign out.** `POST /api/auth/logout` ends one session, and `POST /api/auth/logout-all` ends every session of the user. A password change also revokes the refresh tokens (`apps/server/src/http/routes/auth.routes.ts`).
- **CSRF.** The only cookie-authenticated route is `POST /api/auth/refresh`. Four checks protect it: `Sec-Fetch-Site`, an exact `Origin` match, a double-submit token bound to the token family with HMAC, and the cookie policy (`apps/server/src/http/middleware/csrf.ts`).
- **Socket authentication.** The token is sent in the handshake. The socket is refused if the token is missing or altered. Sockets are closed when the session is revoked (`apps/server/src/realtime/authMiddleware.ts`).
- **Cookies.** Names carry the `__Host-` prefix when `APP_ORIGIN` is `https`. That gives the `Secure` attribute, a root path and no `Domain` attribute. Otherwise the names are plain `rt` and `csrf` (`apps/server/src/http/middleware/csrf.ts`).
- **Account recovery.** A recovery code wraps the account keys, so a password reset does not lose history if the code is kept.

## Authorisation

Two layers apply, and both are checked on the server:

1. **HTTP.** `requireAuth` checks the access token. Routes check membership in the conversation they touch.
2. **Socket.** Every event goes through `defineHandler` in `apps/server/src/realtime/handler.ts` ([ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md)). The order is: rate limit, Zod validation, token not expired, membership in the database, socket has joined the room, optional serialisation, handler, error shaping, ack. Membership is checked in the database, and the room set is checked in memory.

A test asserts that every event in the shared event list is registered through the wrapper (`apps/server/src/__tests__/realtime.integration.test.ts`).

## Validation

- **Schemas.** All request and socket payloads are parsed with Zod 4. Schemas are `.strict()`, so unknown keys are rejected, not stripped. Shared schemas live in `packages/shared/src/schemas/`.
- **HTTP.** `validate()` in `apps/server/src/http/middleware/validate.ts` parses the body and the parameters.
- **Limits.** Limits are shared between client and server in `packages/shared/src/constants.ts`. Examples: message text 4,000 characters, ciphertext 16,384 characters, socket frame 1 MiB, SDP 64,000 characters, ICE candidate 1,024 characters.
- **Body size.** JSON bodies are capped at 256 KiB and form bodies at 16 KiB (`apps/server/src/http/security.ts`).
- **Clock skew.** A client `sentAt` that is more than five minutes away from server time is rejected (`CLOCK_SKEW_MAX_MS` in `packages/shared/src/constants.ts`).

## Error handling

- **HTTP.** `apps/server/src/http/middleware/errorHandler.ts` maps errors to a JSON body with a code and the request id. The `notFound` handler covers unknown routes.
- **Socket.** Each acknowledgement is `{ ok: true, data }` or `{ ok: false, error }`. Errors carry a `code` and a `retryable` flag. An unexpected error becomes `INTERNAL`, which the client sees with no detail. The cause is logged on the server.
- **Rate limit violations.** Repeated violations disconnect the socket.

## Logging and privacy

- `apps/server/src/config/logger.ts` uses pino, with an explicit redaction list. Ciphertext is redacted along with secrets.
- Request logs come from `pino-http`. Health checks are not logged.
- Each request gets a request id.
- Validation failures log the field paths and codes, not the values (`apps/server/src/realtime/handler.ts`).
- IP addresses and user agents are stored as hashes (`hashIp` and `uaHash` in the auth routes).

## Security headers and browser policy

Set in `apps/server/src/http/security.ts` with Helmet:

- Content Security Policy with `default-src 'none'`, `script-src 'self' 'wasm-unsafe-eval'` in production, `frame-ancestors 'none'`, `form-action 'none'` and `object-src 'none'`.
- Development mode adds `'unsafe-inline'` and the WebSocket origins of the Vite dev server.
- HSTS for 180 days in production, `Referrer-Policy: no-referrer`, same-origin opener and resource policies, and `X-Frame-Options: deny`.
- Trusted Types in report-only mode in production.

## Cryptography

Summarised in [../SECURITY.md](../SECURITY.md) and [../ARCHITECTURE.md](../ARCHITECTURE.md).

- Content is encrypted with AES-256-GCM. The keys come from ECDH P-256 and HKDF-SHA256 (`packages/crypto/src/aead.ts`, `packages/crypto/src/dm.ts`, `packages/crypto/src/group.ts`). The decision is in [ADR-0004](../04-adr/0004-end-to-end-encryption-server-stores-ciphertext.md).
- Every ciphertext binds its metadata into the additional authenticated data (`packages/crypto/src/aad.ts`).
- Each group message carries an ECDSA signature by its sender, so a group member cannot forge another member's messages (`packages/crypto/src/messaging.test.ts`).
- Files are split into 256 KiB chunks. Each chunk is bound to its index, the total count and the size (`packages/crypto/src/file.ts`).
- Private identity keys are non-extractable `CryptoKey` objects, stored in IndexedDB (`apps/web/src/crypto/keystore.ts`). A script on the page can use them, but cannot export them.
- Fields at rest on the server are sealed with `DATA_ENCRYPTION_KEY`. A blind index with `BLIND_INDEX_KEY` supports lookups by email (`apps/server/src/crypto/sealedField.ts`).

## Persistence

- Mongoose 9 with `strict: 'throw'` and `strictQuery: true`. `sanitizeFilter` is deliberately off. The reasons are in the comment in `apps/server/src/db/connect.ts`.
- Unique indexes carry the invariants: one row per `(conversationId, clientMsgId)`, one row per `(conversationId, seq)`, and one user per email blind index.
- Indexes are built at boot by `apps/server/src/db/ensureIndexes.ts`, and each index is logged.
- Sequence numbers come from an atomic `$inc` on the conversation (`apps/server/src/services/message.service.ts`).
- Refresh tokens expire through a TTL index (`apps/server/src/db/models/refreshToken.model.ts`).

## Rate limiting

- HTTP limits in `apps/server/src/http/security.ts` (express-rate-limit). Examples: login 10 per IP and 5 per account in 15 minutes, registration 5 per hour, uploads 30 per hour, downloads 300 per hour, API 300 per 5 minutes.
- Login is limited per account with the blind index, so no email address is held in limiter memory.
- Socket limits are per socket and per event (`apps/server/src/realtime/buckets.ts`).
- Limits are in memory. Scaling out needs a shared store (see [§11](11-risks-and-technical-debt.md), R-04).

## Real-time delivery and ordering

- Socket.IO rooms, one per conversation (`roomKey` in the message handler).
- `SerialQueue` keeps the order of concurrent sends from one socket to one conversation (`apps/server/src/realtime/SerialQueue.ts`).
- Connection state recovery is on for 120 seconds, but the client still runs `sync:since` on every connect. The recovery is an optimisation only (`apps/server/src/realtime/index.ts`).
- The client's outbox keeps unsent messages in local storage, and retries with jittered exponential backoff (`apps/web/src/realtime/Outbox.ts`).

## Internationalisation

Not applicable: no internationalisation library appears in the package manifests, and the UI strings are written in English.

## Configuration

- Environment variables are validated with Zod at boot. Every problem is reported together, and the process exits with code 1 (`apps/server/src/config/env.ts`).
- No secret has a default in code. Placeholder values from `.env.example` are refused in production.
- A production boot refuses `RATE_LIMIT_DISABLED=true` and `COOKIE_SAMESITE=none` without `https`.

## Testing

- Vitest runs two projects, `unit` and `integration` (`vitest.config.ts`).
- Integration tests run the real HTTP and Socket.IO stack against an in-memory MongoDB (`apps/server/src/__tests__/`).
- The static count of test cases is 165 `it` and `test` calls. `README.md` says 178 tests. The count was not run here.

**Evidence:** `apps/server/src/http/security.ts`, `apps/server/src/http/middleware/csrf.ts`, `apps/server/src/services/auth.service.ts`, `apps/server/src/realtime/handler.ts`, `apps/server/src/config/env.ts`, `apps/server/src/config/logger.ts`, `apps/server/src/db/connect.ts`, `packages/crypto/src/aead.ts`, `packages/shared/src/constants.ts`, `vitest.config.ts`
