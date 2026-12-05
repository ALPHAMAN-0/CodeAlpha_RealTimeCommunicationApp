# 4. Solution strategy

This section gives the main technology choices and how the quality goals are met. The server routes and stores, and it never reads content.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language across the stack | TypeScript in the server, the browser and the shared packages. One contract and one set of types on both sides | [ADR-0002](../04-adr/0002-pnpm-monorepo-with-shared-source-packages.md) |
| Code layout | pnpm workspace with `apps/server`, `apps/web`, `packages/shared` and `packages/crypto`. Shared code is imported from source, with no build step between packages | [ADR-0002](../04-adr/0002-pnpm-monorepo-with-shared-source-packages.md) |
| Deployment shape (quality: installability) | One origin. The API process also serves the single-page app | [ADR-0003](../04-adr/0003-single-origin-deployment.md) |
| Confidentiality (quality goal 1) | Content is sealed in the browser. The server stores ciphertext | [ADR-0004](../04-adr/0004-end-to-end-encryption-server-stores-ciphertext.md) |
| Storage | MongoDB with Mongoose. Encrypted attachments in GridFS, behind a storage adapter | [ADR-0005](../04-adr/0005-mongodb-with-gridfs-storage.md) |
| Calls | WebRTC mesh capped at four, with Socket.IO for signalling. No media server | [ADR-0006](../04-adr/0006-webrtc-mesh-calls-capped-at-four.md) |
| Authorisation and validation (quality goal 2) | One typed wrapper for every socket event: rate limit, validation, token, membership, room | [ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md) |
| Input validation | Zod schemas, all `.strict()`, so unknown fields are rejected and client and server cannot drift silently | Not applicable: no separate ADR. See [§8](08-crosscutting-concepts.md#validation) |
| Front end | React 19, Vite, Zustand, Tailwind CSS v4 (versions from `apps/web/package.json`) | Not applicable: no separate ADR. A mainstream choice (inferred) |
| Server framework | Express 5 for HTTP routes and middleware (version from `apps/server/package.json`) | Not applicable: no separate ADR. A mainstream choice (inferred) |
| Account security (quality goal 4) | Argon2id on both sides, rotating refresh tokens with reuse detection | [§8 Authentication and sessions](08-crosscutting-concepts.md#authentication-and-sessions) |
| Reliability (quality goal 3) | A client-made `clientMsgId` makes a retry a no-op. One serial queue per socket and conversation | [§6 Runtime view](06-runtime-view.md#scenario-1-send-a-message) |

## Key trade-offs

The repository lists these trade-offs in `README.md` and `docs/ARCHITECTURE.md`. They follow from the strategy and are accepted by the design.

- No server-side search, because search would need the server to read content.
- No message previews, for the same reason.
- Calls are limited to four, because mesh uplink grows with the number of participants.
- A forgotten password loses history unless the user kept the recovery code.

More detail is in [../ARCHITECTURE.md](../ARCHITECTURE.md) and [../SECURITY.md](../SECURITY.md).

**Evidence:** `README.md`, `docs/ARCHITECTURE.md`, `apps/server/package.json`, `apps/web/package.json`, `apps/server/src/realtime/handler.ts`, `docs/04-adr/` (ADR files)
