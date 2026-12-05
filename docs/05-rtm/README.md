# Requirements traceability matrix

The requirements below come from the written feature list in `README.md` and `docs/FEATURE_MAP.md`, from the behaviour the code clearly implements, and from the security and reliability design in `docs/SECURITY.md` and `docs/RELIABILITY.md`. They were traced against commit `bc3364c` (the HEAD of the repository on 2026-12-06). The IDs of the earlier matrix (2026-12-05) are kept. Rows FR-15 to FR-19 and NFR-10 are new.

**Status legend:** `Implemented` (code exists and does what the requirement says) · `Partial` (some of it exists) · `Not implemented` (stated but missing in code) · `Unverified` (code exists, but reading it cannot tell whether it works) · `Removed` (dropped, kept for history).

Verification is by static reading. The tests were not run for this document, so a test path shows that a test exists, not that it passes.

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | Send and receive chat messages in real time, in one-to-one and group conversations | `README.md` | [§5](../02-arc42/05-building-block-view.md#level-2-the-server), [§6](../02-arc42/06-runtime-view.md#scenario-1-send-a-message), [ADR-0004](../04-adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `apps/server/src/realtime/handlers/message.ts`, `apps/server/src/services/message.service.ts`, `apps/web/src/realtime/chat.ts`, `apps/web/src/stores/messages.store.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-02 | Queue sends while offline and deliver them once, in order, on reconnect | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-1-send-a-message), [§8](../02-arc42/08-crosscutting-concepts.md#real-time-delivery-and-ordering) | `apps/web/src/realtime/Outbox.ts`, `apps/web/src/realtime/bindings.ts`, `apps/server/src/realtime/handlers/message.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-03 | Backfill missed messages after a reconnect | `README.md` | [§6](../02-arc42/06-runtime-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#real-time-delivery-and-ordering) | `apps/server/src/realtime/handlers/sync.ts`, `apps/server/src/services/message.service.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-04 | Show typing indicators and read receipts | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md) | `apps/server/src/realtime/handlers/typing.ts`, `apps/server/src/realtime/handlers/receipt.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-05 | Show whether each user is online, and keep a user online while any tab is open | `README.md` | [§5](../02-arc42/05-building-block-view.md#level-2-the-server) | `apps/server/src/services/presence.service.ts`, `apps/server/src/realtime/sidIndex.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-06 | Make multi-user video calls of up to four participants, with ICE restart and adaptive bitrate | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-3-join-a-call-and-set-up-media), [ADR-0006](../04-adr/0006-webrtc-mesh-calls-capped-at-four.md) | `apps/server/src/realtime/handlers/rtc.ts`, `apps/server/src/realtime/registry/CallRegistry.ts`, `apps/web/src/rtc/PeerLink.ts`, `apps/web/src/rtc/MeshManager.ts`, `apps/web/src/features/call/CallPanel.tsx` | `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-07 | Share the screen during a call, without renegotiation | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-3-join-a-call-and-set-up-media), [ADR-0006](../04-adr/0006-webrtc-mesh-calls-capped-at-four.md) | `apps/web/src/rtc/localMedia.ts`, `apps/web/src/rtc/MeshManager.ts`, `apps/web/src/rtc/PeerLink.ts` | None (no automated test) | Implemented |
| FR-08 | Share encrypted files of up to 25 MiB by default, and download them after a membership check | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-4-upload-and-download-an-encrypted-file), [§8](../02-arc42/08-crosscutting-concepts.md#cryptography), [ADR-0005](../04-adr/0005-mongodb-with-gridfs-storage.md) | `packages/crypto/src/file.ts`, `apps/server/src/http/routes/files.routes.ts`, `apps/server/src/services/attachment.service.ts`, `apps/server/src/storage/GridFsStorage.ts` | `apps/server/src/__tests__/realtime.integration.test.ts`, `packages/crypto/src/file.test.ts` | Implemented |
| FR-09 | Draw on a shared whiteboard, with undo per author and replay for late joiners | `README.md` | [§5](../02-arc42/05-building-block-view.md#level-2-the-server), [§8](../02-arc42/08-crosscutting-concepts.md) | `apps/server/src/services/whiteboard.service.ts`, `apps/server/src/realtime/handlers/whiteboard.ts`, `apps/web/src/whiteboard/CanvasRenderer.ts`, `apps/web/src/features/whiteboard/WhiteboardPanel.tsx` | `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-10 | Create an account and sign in with email and password, with a recovery code | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-2-sign-in), [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions) | `apps/server/src/http/routes/auth.routes.ts`, `apps/server/src/services/auth.service.ts`, `packages/crypto/src/account.ts`, `apps/web/src/features/auth/AuthScreen.tsx` | None (no automated test of the REST auth routes) | Implemented |
| FR-11 | Keep a session alive with rotating refresh tokens, and log out | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions), [ADR-0003](../04-adr/0003-single-origin-deployment.md) | `apps/server/src/http/routes/auth.routes.ts`, `apps/server/src/http/middleware/csrf.ts`, `apps/web/src/crypto/session.ts`, `apps/web/src/lib/api.ts` | None (no automated test) | Implemented |
| FR-12 | Rekey a group when its membership changes, so removed members lose access | `docs/FEATURE_MAP.md` | [§5](../02-arc42/05-building-block-view.md#level-2-the-crypto-package), [§8](../02-arc42/08-crosscutting-concepts.md#cryptography) | `packages/crypto/src/group.ts`, `apps/server/src/services/epoch.service.ts`, `apps/server/src/realtime/handlers/epoch.ts` | `packages/crypto/src/messaging.test.ts`, `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-13 | Create one-to-one and group conversations, and join them | `Inferred from code` | [§5](../02-arc42/05-building-block-view.md#level-2-the-server), [§6](../02-arc42/06-runtime-view.md) | `apps/server/src/http/routes/conversations.routes.ts`, `apps/server/src/realtime/handlers/room.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-14 | Show safety numbers and call verification codes, so users can check keys | `docs/FEATURE_MAP.md` | [§8](../02-arc42/08-crosscutting-concepts.md#cryptography) | `packages/crypto/src/fingerprint.ts`, `apps/web/src/features/call/CallPanel.tsx` | `packages/crypto/src/fingerprint.test.ts` | Implemented |
| FR-15 | Delete one's own message, which leaves a tombstone in the timeline. Others' messages cannot be deleted | `README.md` (per-author delete) | [§6](../02-arc42/06-runtime-view.md#scenario-1-send-a-message), [§8](../02-arc42/08-crosscutting-concepts.md#authorisation) | `apps/server/src/realtime/handlers/message.ts`, `apps/server/src/services/message.service.ts`, `packages/shared/src/events/client-to-server.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-16 | Change the account password while signed in | `Inferred from code` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions) | `apps/server/src/http/routes/auth.routes.ts` (`POST /api/auth/password`), `apps/server/src/services/auth.service.ts` | None (no automated test) | Implemented |
| FR-17 | Sign out of every session of the account at once | `Inferred from code` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions) | `apps/server/src/http/routes/auth.routes.ts` (`POST /api/auth/logout-all`), `apps/server/src/services/auth.service.ts` | None (no automated test) | Implemented |
| FR-18 | Signed-in users can see a directory of other accounts, with public profile fields only (no email address) | `README.md` (known limits) | [§8](../02-arc42/08-crosscutting-concepts.md#authorisation), [§11](../02-arc42/11-risks-and-technical-debt.md) R-03 | `apps/server/src/http/routes/users.routes.ts`, `apps/server/src/db/models/user.model.ts` | None (no automated test) | Implemented |
| FR-19 | Sign in with one-click demo accounts when demo mode is on | `README.md` (quickstart) | [§7](../02-arc42/07-deployment-view.md#environment-variables-names-only), [§11](../02-arc42/11-risks-and-technical-debt.md) R-02 | `apps/server/src/config/env.ts`, `apps/server/src/http/routes/health.routes.ts`, `apps/server/src/scripts/seed.ts`, `apps/web/src/App.tsx`, `apps/web/src/features/auth/AuthScreen.tsx` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | The server cannot read message content, attachments, whiteboard strokes or group titles | `docs/SECURITY.md` | [§8](../02-arc42/08-crosscutting-concepts.md#cryptography), [ADR-0004](../04-adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `packages/crypto/src/dm.ts`, `packages/crypto/src/group.ts`, `apps/web/src/crypto/e2ee.ts`, `apps/server/src/db/models/message.model.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-02 | A group member cannot forge a message as another member | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#cryptography), [ADR-0004](../04-adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `packages/crypto/src/group.ts`, `packages/crypto/src/messaging.test.ts` | `packages/crypto/src/messaging.test.ts` | Implemented |
| NFR-03 | A retried send is stored once, even when the retries run at the same time | `docs/RELIABILITY.md` | [§6](../02-arc42/06-runtime-view.md#scenario-1-send-a-message), [§10](../02-arc42/10-quality-requirements.md) | `apps/server/src/services/message.service.ts`, `apps/server/src/db/models/message.model.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-04 | Every HTTP body and socket payload is validated with strict schemas. Unknown fields are rejected | `docs/ARCHITECTURE.md` | [§8](../02-arc42/08-crosscutting-concepts.md#validation), [ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md) | `apps/server/src/http/middleware/validate.ts`, `apps/server/src/realtime/handler.ts`, `packages/shared/src/schemas/` | `packages/shared/src/schemas/schemas.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-05 | Passwords are hashed with Argon2id, and login attempts are rate limited per IP and per account | `docs/SECURITY.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-sessions), [§8 Rate limiting](../02-arc42/08-crosscutting-concepts.md#rate-limiting) | `apps/server/src/crypto/passwords.ts`, `apps/server/src/http/security.ts` | None (no automated test) | Implemented |
| NFR-06 | Every socket event checks rate limit, validation, token, membership and room join before its handler runs | `docs/ARCHITECTURE.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorisation), [ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md) | `apps/server/src/realtime/handler.ts`, `apps/server/src/realtime/handlers/index.ts` | `apps/server/src/__tests__/realtime.integration.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-07 | HTTP responses carry a strict Content Security Policy and related security headers | `docs/SECURITY.md` | [§8](../02-arc42/08-crosscutting-concepts.md#security-headers-and-browser-policy), [ADR-0003](../04-adr/0003-single-origin-deployment.md) | `apps/server/src/http/security.ts` | None (no automated test) | Implemented |
| NFR-08 | The server refuses to start with missing or placeholder secrets, or with unsafe settings in production | `docs/SECURITY.md` | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#configuration) | `apps/server/src/config/env.ts` | None (no automated test) | Implemented |
| NFR-09 | Messages from one sender in one conversation are applied in the order they were sent | `docs/RELIABILITY.md` | [§6](../02-arc42/06-runtime-view.md#scenario-1-send-a-message), [§8](../02-arc42/08-crosscutting-concepts.md#real-time-delivery-and-ordering) | `apps/server/src/realtime/SerialQueue.ts`, `apps/server/src/realtime/handler.ts` | `apps/server/src/realtime/SerialQueue.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-10 | On shutdown the server tells clients it is draining, closes its connections, and exits within 10 seconds | `Inferred from code` | [§7](../02-arc42/07-deployment-view.md#operations-notes) | `apps/server/src/main.ts` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 29 (19 FR, 10 NFR) |
| With an automated test | 18 (12 FR, 6 NFR) |
| Without an automated test | 11 (7 FR, 4 NFR) |
| Implemented / Partial / Not implemented / Unverified / Removed | 29 / 0 / 0 / 0 / 0 |

New in this update: FR-15 to FR-19 and NFR-10. FR-15 has a test (the tombstone and author-only delete tests in the chat integration test).

## Gaps

### Requirements without automated tests

- `FR-07` Screen sharing. The unit test covers only the helper logic in `apps/web/src/rtc/PeerLink.test.ts`.
- `FR-10` Sign-up and sign-in REST routes. Socket handshake tests exist, but no test calls `/api/auth/*`.
- `FR-11` Refresh and logout. No test covers `/api/auth/refresh` or `/api/auth/logout`.
- `FR-16` Password change, `FR-17` sign out everywhere, `FR-18` user directory and `FR-19` demo logins. No test calls these routes or the demo path.
- `NFR-05` Argon2id hashing and login throttling.
- `NFR-07` Security headers and CSP.
- `NFR-08` Fail-fast environment validation. `apps/server/src/config/env.ts` has no test.
- `NFR-10` Graceful shutdown. No test covers `apps/server/src/main.ts`.

### Documented features missing from the code

- A Redis Socket.IO adapter and a Redis-backed rate limit store. `README.md` and `docs/ARCHITECTURE.md` describe them as drop-in, but they are not built.
- An S3 or MinIO storage adapter. `apps/server/src/storage/StorageAdapter.ts` names it as the upgrade path, but it is not built.
- A media server (SFU) for calls. `docs/WEBRTC.md` says one is needed beyond the mesh cap. It is not built.

### Other gaps

- The README test count is 178. The static count of test cases is 165. The count was not run.
- No requirement states a call-quality target or a latency target. Those qualities are not measured in the repository.
