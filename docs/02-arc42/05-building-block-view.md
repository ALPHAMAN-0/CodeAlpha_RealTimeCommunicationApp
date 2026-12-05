# 5. Building block view

This section shows the code blocks, from the four workspace packages down to the modules inside the server, the web app and the crypto package.

## Level 1: the whitebox of the whole system

The system has four workspace packages. The two apps depend on the two shared packages. The C4 view of the containers is [C4 Level 2](../03-c4-model/02-container.md).

```mermaid
flowchart TD
    subgraph Monorepo
        Shared["packages/shared (@rtc/shared)"]
        Crypto["packages/crypto (@rtc/crypto)"]
        Server["apps/server (@rtc/server)"]
        Web["apps/web (@rtc/web)"]
    end
    Web --> Shared
    Web --> Crypto
    Server --> Shared
    Server --> Crypto
```

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Shared contract | Branded ids, `Ack` results, limits, event names and payload types, Zod schemas, domain types | `packages/shared/src/` |
| Crypto core | WebCrypto primitives, identity keys, account key derivation, direct messages, group epochs, files, fingerprints. DOM-free | `packages/crypto/src/` |
| Server | Express REST API, Socket.IO handlers, services, MongoDB models, storage, seed script | `apps/server/src/` |
| Web app | React single-page app: screens, stores, socket client, WebRTC mesh, whiteboard, browser-side crypto | `apps/web/src/` |

## Level 2: the server

The server has eleven components in the [C4 Level 3](../03-c4-model/03-component.md#cipher-server) view.

```mermaid
flowchart TD
    Main["main.ts"] --> App["app.ts"]
    Main --> RT["realtime index"]
    App --> HTTP["http routes and middleware"]
    HTTP --> Services["services"]
    RT --> Handlers["realtime handlers"]
    Handlers --> Services
    Services --> Models["db models"]
    Services --> Storage["storage adapters"]
    Models --> Mongo[("MongoDB")]
    Storage --> Mongo
```

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry point | Connects to the database, builds indexes, starts HTTP and Socket.IO, shuts down cleanly | `apps/server/src/main.ts` |
| App factory | Express setup: security headers, CORS, rate limits, routes, static files | `apps/server/src/app.ts` |
| HTTP routes | Auth, keys, users, conversations, files, ICE configuration, health | `apps/server/src/http/routes/` |
| HTTP middleware | Request ids, error handling, validation, CSRF, auth check | `apps/server/src/http/middleware/` |
| HTTP security | Helmet CSP, CORS for `/api`, body limits, rate limit definitions | `apps/server/src/http/security.ts` |
| Socket setup | Socket.IO server, origin gate, connection and disconnect handling | `apps/server/src/realtime/index.ts` |
| Socket wrapper | The one registration path: rate limit, validate, token, membership, join, serialise, ack ([ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md)) | `apps/server/src/realtime/handler.ts` |
| Socket handlers | One module per feature: room, message, sync, receipt, typing, presence, RTC, whiteboard, file, epoch, session | `apps/server/src/realtime/handlers/` |
| Call registry | Tracks who is in each call and enforces the participant cap | `apps/server/src/realtime/registry/CallRegistry.ts` |
| Ordering queue | Runs one task at a time per socket and conversation | `apps/server/src/realtime/SerialQueue.ts` |
| Services | Business logic: auth, conversations, messages, presence, attachments, whiteboard, epochs, mappers | `apps/server/src/services/` |
| Models | Mongoose schemas: users, conversations, participants, messages, whiteboard ops, epochs, attachments, refresh tokens | `apps/server/src/db/models/` |
| Database setup | Connection, strict query settings, index creation at boot | `apps/server/src/db/` |
| Storage | `StorageAdapter` interface, GridFS implementation, local disk implementation | `apps/server/src/storage/` |
| Server crypto | Argon2id passwords, token signing and verification, sealed fields with blind indexes | `apps/server/src/crypto/` |
| Config | Environment validation (fail fast) and the redacting logger | `apps/server/src/config/` |
| Seed script | Creates demo accounts and messages through the real crypto code | `apps/server/src/scripts/seed.ts` |

## Level 2: the web app

The web app has seven components in the [C4 Level 3](../03-c4-model/03-component.md#web-app) view.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Screens | Sign-in and recovery, chat, sidebar, calls, whiteboard | `apps/web/src/features/` |
| Stores | Zustand stores for session, conversations, messages and calls | `apps/web/src/stores/` |
| Realtime client | Socket bindings, chat actions, persisted outbox with retry | `apps/web/src/realtime/` |
| Calls (WebRTC) | Peer connection per peer, mesh manager, local media and screen share | `apps/web/src/rtc/` |
| Whiteboard | Stroke batching, two-canvas renderer, stroke encryption | `apps/web/src/whiteboard/` |
| Browser crypto | Non-extractable key storage, session and single-flight refresh, sealing of messages | `apps/web/src/crypto/` |
| HTTP and socket clients | `fetch` wrapper that keeps the access token in memory, and the socket client | `apps/web/src/lib/` |

## Level 2: the crypto package

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Primitives | AEAD (AES-GCM), HKDF, ECDH, bytes | `packages/crypto/src/aead.ts`, `packages/crypto/src/bytes.ts` |
| Associated data | Canonical packing of bound fields | `packages/crypto/src/aad.ts` |
| Identity | Identity keys, key wrapping, signed key log | `packages/crypto/src/identity.ts` |
| Account | Password key derivation, domain separation, recovery code | `packages/crypto/src/account.ts` |
| Direct messages | One-to-one message sealing | `packages/crypto/src/dm.ts` |
| Groups | Epoch secrets, member wraps, rekey | `packages/crypto/src/group.ts` |
| Files | Chunked AES-GCM with positional binding | `packages/crypto/src/file.ts` |
| Fingerprints | Safety numbers and call verification codes | `packages/crypto/src/fingerprint.ts` |

## Important interfaces

- **REST API** under `/api`: auth, keys, users, conversations, files, `rtc/ice` and health. The routes validate every body and parameter with `validate()`.
- **Socket.IO events**: the event names and payload types are in `packages/shared/src/events/`. Each client-to-server event goes through `defineHandler`.
- **Storage adapter**: `StorageAdapter` lets the server swap GridFS for local disk without changing services.

Overview of the design: [../ARCHITECTURE.md](../ARCHITECTURE.md). The file-by-file map of each feature is in [../FEATURE_MAP.md](../FEATURE_MAP.md).

**Evidence:** `apps/server/src/main.ts`, `apps/server/src/app.ts`, `apps/server/src/realtime/handler.ts`, `apps/server/src/storage/StorageAdapter.ts`, `packages/shared/src/events/client-to-server.ts`, `packages/crypto/src/index.ts`
