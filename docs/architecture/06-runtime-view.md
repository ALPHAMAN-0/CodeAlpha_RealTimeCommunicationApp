# 6. Runtime view

Four scenarios show the main flows. Each diagram follows the code path, so
the names match the source.

## Scenario 1: send a message

A send is safe to retry. The client mints the `clientMsgId` once, and the
database unique index on `(conversationId, clientMsgId)` makes a replay a no-op.
See `apps/server/src/services/message.service.ts` and
[../RELIABILITY.md](../RELIABILITY.md).

```mermaid
sequenceDiagram
    participant UI as "Web client"
    participant Crypto as "Browser crypto"
    participant Sock as "Socket.IO server"
    participant Wrap as "defineHandler wrapper"
    participant Svc as "message service"
    participant DB as "MongoDB"
    UI->>Crypto: seal text with the conversation key
    Crypto-->>UI: envelope
    UI->>Sock: message:send with clientMsgId and envelope
    Sock->>Wrap: rate limit, validate, check token
    Wrap->>Wrap: check membership and joined room
    Wrap->>Svc: sendMessage
    Svc->>DB: find by conversationId and clientMsgId
    Svc->>DB: increment messageSeq on the conversation
    Svc->>DB: insert message
    Svc-->>Wrap: stored message
    Wrap-->>UI: ack ok
    Sock-->>UI: message:new to the other members of the room
```

## Scenario 2: sign in

The password never leaves the browser in plain form. The browser derives a
proof with Argon2id, and the server checks that proof with its own Argon2id
pass. The access token is returned in the response body and kept in memory.
The refresh token goes in an HttpOnly cookie. See
`apps/server/src/http/routes/auth.routes.ts` and
`apps/server/src/crypto/passwords.ts`.

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant API as "Auth routes"
    participant Svc as "Auth service"
    participant DB as "MongoDB"
    Browser->>API: POST kdf-params with email
    API->>Svc: getKdfParams
    Svc-->>Browser: Argon2id parameters, fake values for unknown emails
    Browser->>Browser: derive authProof locally
    Browser->>API: POST login with email and authProof
    API->>Svc: login
    Svc->>DB: load user and check proof
    Svc->>DB: store new refresh token family
    API-->>Browser: access token, identity wrap, cookies rt and csrf
```

## Scenario 3: join a call and set up media

Calls are peer to peer. The server only relays offers, answers and ICE
candidates. The server enforces the participant cap. See
`apps/server/src/realtime/handlers/rtc.ts`,
`apps/server/src/realtime/registry/CallRegistry.ts` and
[../WEBRTC.md](../WEBRTC.md).

```mermaid
sequenceDiagram
    participant A as "Browser A"
    participant Srv as "Socket.IO server"
    participant B as "Browser B"
    A->>Srv: GET rtc ice for STUN and TURN settings
    A->>Srv: call:join
    Srv-->>A: current participants, or ROOM_FULL
    Srv-->>B: participant joined
    A->>Srv: rtc:describe with SDP offer to B
    Srv-->>B: relay offer
    B->>Srv: rtc:describe with SDP answer to A
    Srv-->>A: relay answer
    A->>Srv: rtc:ice candidates
    Srv-->>B: relay candidates
    Note over A,B: media flows directly, DTLS-SRTP
```

## Scenario 4: upload and download an encrypted file

The browser splits the file into chunks and encrypts each one before upload.
The chunk authentication data includes the index, the total count and the
plaintext size, so a truncated or reordered file fails to decrypt. See
`packages/crypto/src/file.ts`, `apps/server/src/http/routes/files.routes.ts` and
`apps/server/src/services/attachment.service.ts`.

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant API as "Files routes"
    participant Svc as "Attachment service"
    participant Store as "GridFS storage"
    Browser->>Browser: encrypt file in chunks
    Browser->>API: POST files with conversation id, multipart file field
    API->>API: auth, upload rate limit, id check
    API->>Svc: check membership and store
    Svc->>Store: put encrypted stream
    Store-->>Svc: storage id and size
    API-->>Browser: attachment record
    Browser->>API: GET files with attachment id
    API->>Svc: check membership
    API-->>Browser: encrypted stream, decrypted in the browser
```
