# Architecture Decision Records

This folder records the significant technical decisions of Cipher in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-pnpm-monorepo-with-shared-source-packages.md) | Use a pnpm monorepo with shared packages consumed as source | accepted | 2026-08-20 |
| [0003](0003-single-origin-deployment.md) | Serve the API and the web app from one origin | accepted | 2026-08-20 |
| [0004](0004-end-to-end-encryption-server-stores-ciphertext.md) | Encrypt content in the browser; the server stores ciphertext | accepted | 2026-08-20 |
| [0005](0005-mongodb-with-gridfs-storage.md) | Use MongoDB with Mongoose and GridFS | accepted | 2026-08-20 |
| [0006](0006-webrtc-mesh-calls-capped-at-four.md) | Use WebRTC mesh calls capped at four participants | accepted | 2026-08-20 |
| [0007](0007-socket-events-through-one-typed-wrapper.md) | Register every Socket.IO event through one typed wrapper | accepted | 2026-08-20 |

The dates of ADR-0002 to ADR-0007 are the earliest git evidence for each decision
(the date the file that shows it was first added). Each record says which files
are its evidence.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and commit it with the code change (or open a pull request that holds both).
3. Set `status: accepted` when the change is merged, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
