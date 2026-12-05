# Requirements traceability matrix

**Last updated:** 2026-12-05

## 1. Sources and status legend

**Where the requirements come from.** The functional requirements come from the
"What is built" table in `README.md`, and from the feature list in
`docs/FEATURE_MAP.md`, which refers to the CodeAlpha Task 4 brief. The brief
itself is not in the repository. Requirements marked `Inferred from code` have
no written source. They are features the code clearly implements. The
non-functional requirements come from `docs/SECURITY.md`, `docs/RELIABILITY.md`
and the security design in the code.

**Status legend**

| Status | Meaning |
|--------|---------|
| `Implemented` | The code that implements the requirement exists and matches the description, as far as static reading shows |
| `Partial` | Part of the requirement exists in code, and part is missing |
| `Not implemented` | Described in docs but missing in code |
| `Unverified` | Cannot be decided from static reading |

Test evidence here is static. The tests were not run for this document.

## 2. Requirements

### Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Send and receive chat messages in real time, in one-to-one and group conversations | `README.md` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md), [ADR-0004](../adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `apps/server/src/realtime/handlers/message.ts`, `apps/server/src/services/message.service.ts`, `apps/web/src/realtime/chat.ts`, `apps/web/src/stores/messages.store.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-02 | Queue sends while offline and deliver them once, in order, on reconnect | `README.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/web/src/realtime/Outbox.ts`, `apps/web/src/realtime/bindings.ts`, `apps/server/src/realtime/handlers/message.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-03 | Backfill missed messages after a reconnect | `README.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/realtime/handlers/sync.ts`, `apps/server/src/services/message.service.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-04 | Show typing indicators and read receipts | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/realtime/handlers/typing.ts`, `apps/server/src/realtime/handlers/receipt.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-05 | Show whether each user is online, and keep a user online while any tab is open | `README.md` | [§5](../architecture/05-building-block-view.md) | `apps/server/src/services/presence.service.ts`, `apps/server/src/realtime/sidIndex.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-06 | Make multi-user video calls of up to four participants, with ICE restart and adaptive bitrate | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-webrtc-mesh-calls-capped-at-four.md) | `apps/server/src/realtime/handlers/rtc.ts`, `apps/server/src/realtime/registry/CallRegistry.ts`, `apps/web/src/rtc/PeerLink.ts`, `apps/web/src/rtc/MeshManager.ts`, `apps/web/src/features/call/CallPanel.tsx` | `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-07 | Share the screen during a call, without renegotiation | `README.md` | [§6](../architecture/06-runtime-view.md), [ADR-0006](../adr/0006-webrtc-mesh-calls-capped-at-four.md) | `apps/web/src/rtc/localMedia.ts`, `apps/web/src/rtc/MeshManager.ts`, `apps/web/src/rtc/PeerLink.ts` | None (no automated test) | Implemented |
| FR-08 | Share encrypted files of up to 25 MiB by default, and download them after a membership check | `README.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-mongodb-with-gridfs-storage.md) | `packages/crypto/src/file.ts`, `apps/server/src/http/routes/files.routes.ts`, `apps/server/src/services/attachment.service.ts`, `apps/server/src/storage/GridFsStorage.ts` | `apps/server/src/__tests__/realtime.integration.test.ts`, `packages/crypto/src/file.test.ts` | Implemented |
| FR-09 | Draw on a shared whiteboard, with undo per author and replay for late joiners | `README.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/services/whiteboard.service.ts`, `apps/server/src/realtime/handlers/whiteboard.ts`, `apps/web/src/whiteboard/CanvasRenderer.ts`, `apps/web/src/features/whiteboard/WhiteboardPanel.tsx` | `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-10 | Create an account and sign in with email and password, with a recovery code | `README.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/http/routes/auth.routes.ts`, `apps/server/src/services/auth.service.ts`, `packages/crypto/src/account.ts`, `apps/web/src/features/auth/AuthScreen.tsx` | None (no automated test of the REST auth routes) | Implemented |
| FR-11 | Keep a session alive with rotating refresh tokens, and log out | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-single-origin-deployment.md) | `apps/server/src/http/routes/auth.routes.ts`, `apps/server/src/http/middleware/csrf.ts`, `apps/web/src/crypto/session.ts`, `apps/web/src/lib/api.ts` | None (no automated test) | Implemented |
| FR-12 | Rekey a group when its membership changes, so removed members lose access | `docs/FEATURE_MAP.md` | [§5](../architecture/05-building-block-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `packages/crypto/src/group.ts`, `apps/server/src/services/epoch.service.ts`, `apps/server/src/realtime/handlers/epoch.ts` | `packages/crypto/src/messaging.test.ts`, `apps/server/src/__tests__/realtime.integration.test.ts` | Implemented |
| FR-13 | Create one-to-one and group conversations, and join them | `Inferred from code` | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `apps/server/src/http/routes/conversations.routes.ts`, `apps/server/src/realtime/handlers/room.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| FR-14 | Show safety numbers and call verification codes, so users can check keys | `docs/FEATURE_MAP.md` | [§8](../architecture/08-crosscutting-concepts.md) | `packages/crypto/src/fingerprint.ts`, `apps/web/src/features/call/CallPanel.tsx` | `packages/crypto/src/fingerprint.test.ts` | Implemented |

### Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | The server cannot read message content, attachments, whiteboard strokes or group titles | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `packages/crypto/src/dm.ts`, `packages/crypto/src/group.ts`, `apps/web/src/crypto/e2ee.ts`, `apps/server/src/db/models/message.model.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-02 | A group member cannot forge a message as another member | `README.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-end-to-end-encryption-server-stores-ciphertext.md) | `packages/crypto/src/group.ts`, `packages/crypto/src/messaging.test.ts` | `packages/crypto/src/messaging.test.ts` | Implemented |
| NFR-03 | A retried send is stored once, even when the retries run at the same time | `docs/RELIABILITY.md` | [§6](../architecture/06-runtime-view.md), [§10](../architecture/10-quality-requirements.md) | `apps/server/src/services/message.service.ts`, `apps/server/src/db/models/message.model.ts` | `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-04 | Every HTTP body and socket payload is validated with strict schemas. Unknown fields are rejected | `docs/ARCHITECTURE.md` | [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/http/middleware/validate.ts`, `apps/server/src/realtime/handler.ts`, `packages/shared/src/schemas/` | `packages/shared/src/schemas/schemas.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-05 | Passwords are hashed with Argon2id, and login attempts are rate limited per IP and per account | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/crypto/passwords.ts`, `apps/server/src/http/security.ts` | None (no automated test) | Implemented |
| NFR-06 | Every socket event checks rate limit, validation, token, membership and room join before its handler runs | `docs/ARCHITECTURE.md` | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `apps/server/src/realtime/handler.ts`, `apps/server/src/realtime/handlers/index.ts` | `apps/server/src/__tests__/realtime.integration.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |
| NFR-07 | The HTTP responses carry a strict Content Security Policy and related security headers | `docs/SECURITY.md` | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-single-origin-deployment.md) | `apps/server/src/http/security.ts` | None (no automated test) | Implemented |
| NFR-08 | The server refuses to start with missing or placeholder secrets, or with unsafe settings in production | `docs/SECURITY.md` | [§7](../architecture/07-deployment-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/config/env.ts` | None (no automated test) | Implemented |
| NFR-09 | Messages from one sender in one conversation are applied in the order they were sent | `docs/RELIABILITY.md` | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `apps/server/src/realtime/SerialQueue.ts`, `apps/server/src/realtime/handler.ts` | `apps/server/src/realtime/SerialQueue.test.ts`, `apps/server/src/__tests__/chat.integration.test.ts` | Implemented |

## 3. Coverage summary

- **Functional requirements:** 14 (`FR-01` to `FR-14`).
- **Non-functional requirements:** 9 (`NFR-01` to `NFR-09`).
- **Total:** 23 requirements.
- **With automated tests:** 17 of 23 (11 functional, 6 non-functional). The test files were not run.
- **Without automated tests:** 6 (`FR-07`, `FR-10`, `FR-11`, `NFR-05`, `NFR-07`, `NFR-08`).
- **Partial:** 0.
- **Not implemented:** 0 requirements. Several items are described as future work in the docs, and they are listed as gaps below.

## 4. Gaps

### Requirements without automated tests

- `FR-07` Screen sharing. The unit test covers only the helper logic in `apps/web/src/rtc/PeerLink.test.ts`.
- `FR-10` Sign-up and sign-in REST routes. Socket handshake tests exist, but no test calls `/api/auth/*`.
- `FR-11` Refresh and logout. No test covers `/api/auth/refresh` or `/api/auth/logout`.
- `NFR-05` Argon2id hashing and login throttling.
- `NFR-07` Security headers and CSP.
- `NFR-08` Fail-fast environment validation. `apps/server/src/config/env.ts` has no test.

### Documented features missing from the code

- A Redis Socket.IO adapter and a Redis-backed rate limit store. `README.md` and `docs/ARCHITECTURE.md` describe them as drop-in, but they are not built.
- An S3 or MinIO storage adapter. `apps/server/src/storage/StorageAdapter.ts` names it as the upgrade path, but it is not built.
- A media server (SFU) for calls. `docs/WEBRTC.md` says one is needed beyond the mesh cap. It is not built.

### Other gaps

- The README test count is 178. The static count of test cases is 165. The count was not run.
