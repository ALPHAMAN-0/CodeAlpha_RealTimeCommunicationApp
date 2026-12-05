# ADR-0005: Use MongoDB with Mongoose and GridFS

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app stores users, conversations, participants, messages, whiteboard
operations, epochs, attachments and refresh tokens. It also stores encrypted
file blobs. `docker-compose.yml` runs `mongo:8.0`, and `render.yaml` expects
MongoDB Atlas. `apps/server/src/storage/StorageAdapter.ts` says GridFS was
chosen because it needs no extra service, and that files and metadata share one
backup unit.

## Decision
We store documents in MongoDB through Mongoose 9. We store encrypted attachments
in GridFS, in the same database, behind a `StorageAdapter` interface. The
default adapter is `GridFsStorage`. `LocalDiskStorage` is a second implementation.

## Alternatives Considered
### Alternative 1: PostgreSQL with object storage
- **Pros**: Transactions and strong relational constraints.
- **Cons**: Two more services to run and configure.
- **Why not**: (inferred) The storage comment says the team wanted zero extra setup steps. The repository does not discuss PostgreSQL.

### Alternative 2: S3 or MinIO for attachments
- **Pros**: Scales better for large files and moves blobs off the database.
- **Cons**: Another service and more configuration.
- **Why not**: `StorageAdapter.ts` names S3 or MinIO as the documented upgrade path. It is not built.

### Alternative 3: Local disk for attachments
- **Pros**: Simple.
- **Cons**: Files stay on one machine and are lost with it.
- **Why not**: It is kept as a second adapter, not the default.

## Consequences
### Positive
- `docker compose up` starts one database that also holds the files.
- Unique indexes enforce invariants such as one message per `(conversationId, clientMsgId)`.

### Negative
- `docs/RELIABILITY.md` and `README.md` say MongoDB runs standalone, so there are no multi-document transactions. Sequence numbers can have gaps.
- Attachments are stored in the same database, so they use its storage (inferred).

### Risks
- Mongoose is set to `strict: 'throw'` and `strictQuery: true`, and `sanitizeFilter` is deliberately off. Input safety depends on typed parsing at every boundary (see `apps/server/src/db/connect.ts`).
