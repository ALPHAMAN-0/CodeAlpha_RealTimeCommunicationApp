---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Use MongoDB with Mongoose and GridFS

## Context and Problem Statement

The app stores users, conversations, participants, messages, whiteboard operations, epochs, attachments and refresh tokens. It also stores encrypted file blobs. Which database and which file store should hold them, with as few extra services as possible?

## Decision Drivers

* A small setup: one command should start everything the app needs.
* Files and their metadata should share one backup unit.
* Unique indexes should enforce the invariants of messages and sequence numbers.

## Considered Options

* MongoDB with Mongoose 9, and encrypted attachments in GridFS behind a storage adapter
* PostgreSQL with object storage
* S3 or MinIO for attachments
* Local disk for attachments

## Decision Outcome

Chosen option: "MongoDB with Mongoose 9, and encrypted attachments in GridFS behind a storage adapter", because one database holds both the documents and the files, so `docker compose up` starts one data service and there is one backup.

Documents are stored through Mongoose. Encrypted attachments are stored in GridFS, in the same database, behind a `StorageAdapter` interface. The default adapter is `GridFsStorage`. `LocalDiskStorage` is a second implementation.

### Consequences

* Good, because `docker compose up` starts one database that also holds the files.
* Good, because unique indexes enforce invariants, such as one message per `(conversationId, clientMsgId)`.
* Bad, because the repository says MongoDB runs standalone, so there are no multi-document transactions, and sequence numbers can have gaps.
* Bad, because attachments use the same database storage as the messages (inferred).
* Bad, because input safety depends on typed parsing at every boundary, since Mongoose is set to `strict: 'throw'` and `sanitizeFilter` is deliberately off.

### Confirmation

`docker-compose.yml` runs `mongo:8.0`. `apps/server/src/storage/StorageAdapter.ts` defines the interface, and `apps/server/src/storage/GridFsStorage.ts` implements it. `apps/server/src/db/connect.ts` sets the strict query options. The unique indexes are in `apps/server/src/db/models/message.model.ts` and built at boot by `apps/server/src/db/ensureIndexes.ts`.

## Pros and Cons of the Options

### PostgreSQL with object storage

* Good, because it gives transactions and strong relational constraints.
* Bad, because it needs two more services to run and configure.
* Neutral, because the storage comment says the team wanted zero extra setup steps (inferred). The repository does not discuss PostgreSQL.

### S3 or MinIO for attachments

* Good, because it scales better for large files and moves blobs off the database.
* Bad, because it is another service with more configuration. `StorageAdapter.ts` names it as the upgrade path, and it is not built.

### Local disk for attachments

* Good, because it is simple.
* Bad, because files stay on one machine and are lost with it. It is kept as a second adapter, not the default.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docker-compose.yml`, `apps/server/src/storage/StorageAdapter.ts`, `apps/server/src/storage/GridFsStorage.ts`, `apps/server/src/db/connect.ts`, `render.yaml`. `docker-compose.yml` was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.
