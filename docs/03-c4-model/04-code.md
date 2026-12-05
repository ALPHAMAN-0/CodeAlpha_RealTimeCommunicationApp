# C4 Level 4: Code, the core data model

This page shows the core entities that the Mongoose models define. It is for
developers. Only the fields that matter for the design are shown. Field values
(and any personal data) are never shown; sealed fields are named as sealed.

```mermaid
classDiagram
    class User {
        +ObjectId id
        +Buffer emailSealed
        +Buffer emailIndex
        +string displayName
        +string proofHash
        +KdfParams kdfParams
    }
    class IdentityKey {
        +number keyVersion
        +string spkiEcdh
        +string spkiEcdsa
        +string selfSig
    }
    class Conversation {
        +ObjectId id
        +string type
        +string dmKey
        +ObjectId[] memberIds
        +number messageSeq
        +number epoch
        +boolean rekeyPending
    }
    class Participant {
        +ObjectId conversationId
        +ObjectId userId
        +string role
        +number lastReadSeq
        +number lastDeliveredSeq
    }
    class Message {
        +ObjectId id
        +number seq
        +string clientMsgId
        +string kind
        +CipherEnvelope envelope
        +Date deletedAt
    }
    class Epoch {
        +number epoch
        +string reason
        +string sig
        +EpochWrap[] wraps
    }
    class Attachment {
        +ObjectId id
        +string storageId
        +number cipherSize
    }
    class WhiteboardOp {
        +number seq
        +string kind
        +string strokeId
        +CipherEnvelope envelope
    }
    class RefreshToken {
        +string familyId
        +string tokenHash
        +Date expiresAt
        +string revokedReason
    }
    User "1" --> "1..*" IdentityKey : publishes
    User "1" --> "*" Participant : joins
    Conversation "1" *-- "*" Participant : has
    Conversation "1" *-- "*" Message : holds
    Conversation "1" *-- "*" Epoch : keys
    Conversation "1" *-- "*" WhiteboardOp : records
    Message "0..1" --> "0..1" Attachment : carries
    User "1" --> "*" RefreshToken : owns
```

## Notes

- A direct conversation has a unique `dmKey`. A group has none. The unique index on `(conversationId, clientMsgId)` makes a retried send a no-op.
- `messageSeq` is a counter that the server increments atomically for each message. Sequence numbers can have gaps (see [ADR-0005](../04-adr/0005-mongodb-with-gridfs-storage.md)).
- The account email is stored sealed (`emailSealed`), and a keyed blind index (`emailIndex`) is the only way to find the account.
- Message bodies, titles, whiteboard strokes and key wraps are `CipherEnvelope` values. The server stores them without reading them.
- Refresh tokens are stored as hashes and grouped in a family. A TTL index removes expired rows.

**Evidence:** `apps/server/src/db/models/user.model.ts`, `apps/server/src/db/models/conversation.model.ts`, `apps/server/src/db/models/participant.model.ts`, `apps/server/src/db/models/message.model.ts`, `apps/server/src/db/models/epoch.model.ts`, `apps/server/src/db/models/attachment.model.ts`, `apps/server/src/db/models/whiteboardOp.model.ts`, `apps/server/src/db/models/refreshToken.model.ts`, `apps/server/src/db/models/envelope.schema.ts`
