# 4. Solution strategy

The strategy is one idea applied in several places: the server routes and
stores, and it never reads content. The table lists the main choices. Each
choice with an accepted decision links to its ADR.

| Area | Choice | Why, in brief | Record |
|------|--------|---------------|--------|
| Language | TypeScript across the server, the browser and the shared packages | One contract and one set of types on both sides | [ADR-0002](../adr/0002-pnpm-monorepo-with-shared-source-packages.md) |
| Code layout | pnpm workspace with `apps/server`, `apps/web`, `packages/shared`, `packages/crypto` | Shared code is imported from source, with no build step between packages | [ADR-0002](../adr/0002-pnpm-monorepo-with-shared-source-packages.md) |
| Deployment shape | One origin. The API process also serves the SPA | Strict cookies and a self-only CSP work without exceptions | [ADR-0003](../adr/0003-single-origin-deployment.md) |
| Encryption | Content is sealed in the browser. The server stores ciphertext | The server cannot read content, even if it is compromised | [ADR-0004](../adr/0004-end-to-end-encryption-server-stores-ciphertext.md) |
| Data store | MongoDB with Mongoose. Attachments in GridFS | One database and one backup for documents and files | [ADR-0005](../adr/0005-mongodb-with-gridfs-storage.md) |
| Calls | WebRTC mesh, capped at four, with Socket.IO signalling | No media server to run | [ADR-0006](../adr/0006-webrtc-mesh-calls-capped-at-four.md) |
| Real-time transport | Socket.IO with one typed handler wrapper for every event | One place for rate limits, validation and authorisation | Not applicable: no separate ADR. See [08-crosscutting-concepts.md](08-crosscutting-concepts.md) |
| Input validation | Zod schemas, all `.strict()` | Unknown fields are rejected, so client and server cannot drift silently | Not applicable: no separate ADR. See [08-crosscutting-concepts.md](08-crosscutting-concepts.md) |
| Front end | React 19, Vite, Zustand, Tailwind CSS v4 | Component UI with small stores (versions from `apps/web/package.json`) | Not applicable: no separate ADR; a mainstream choice (inferred) |
| Server framework | Express 5 | HTTP routes and middleware (version from `apps/server/package.json`) | Not applicable: no separate ADR; a mainstream choice (inferred) |
| Account security | Argon2id on both sides, rotating refresh tokens | Password guesses are slow and sessions can be revoked | See [08-crosscutting-concepts.md](08-crosscutting-concepts.md) |

## Key trade-offs

The repository lists these trade-offs in `README.md` and `docs/ARCHITECTURE.md`.
They follow from the strategy and are accepted by the design.

- No server-side search, because search would need the server to read content.
- No message previews, for the same reason.
- Calls are limited to four, because mesh uplink grows with the number of participants.
- A forgotten password loses history unless the user kept the recovery code.

More detail is in [../ARCHITECTURE.md](../ARCHITECTURE.md) and [../SECURITY.md](../SECURITY.md).
