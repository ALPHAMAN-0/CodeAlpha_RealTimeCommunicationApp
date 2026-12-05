# Architecture Decision Records

Each ADR records one architecture decision, its context and its trade-offs.
ADRs use the Nygard format. See [template.md](template.md) for the layout.

The ADRs in this folder were reconstructed from the code on 2026-12-05. Their
dates are `unknown` unless a file in the repository shows the date.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-pnpm-monorepo-with-shared-source-packages.md) | Use a pnpm monorepo with shared packages consumed as source | accepted | unknown |
| [0003](0003-single-origin-deployment.md) | Serve the API and the web app from one origin | accepted | unknown |
| [0004](0004-end-to-end-encryption-server-stores-ciphertext.md) | Encrypt content in the browser; the server stores ciphertext | accepted | unknown |
| [0005](0005-mongodb-with-gridfs-storage.md) | Use MongoDB with Mongoose and GridFS | accepted | unknown |
| [0006](0006-webrtc-mesh-calls-capped-at-four.md) | Use WebRTC mesh calls capped at four participants | accepted | unknown |

## Adding an ADR

1. Copy [template.md](template.md) to `NNNN-kebab-case-title.md`, using the next free number.
2. Fill in every section. Keep it readable in about two minutes.
3. Add a row to this table.
4. Link the new ADR from [../architecture/09-architecture-decisions.md](../architecture/09-architecture-decisions.md).
5. Never edit an accepted ADR's decision. Supersede it with a new ADR instead.
