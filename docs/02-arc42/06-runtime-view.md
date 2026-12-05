# 6. Runtime view

This section follows four scenarios through the code. The names in the diagrams are the names used in the [C4 model](../03-c4-model/README.md).

## Scenario 1: send a message

A send is safe to retry. The client makes the `clientMsgId` once, and the database unique index on `(conversationId, clientMsgId)` turns a replay into a no-op. The socket wrapper runs the checks in [ADR-0007](../04-adr/0007-socket-events-through-one-typed-wrapper.md).

```mermaid
sequenceDiagram
    participant UI as "Web App"
    participant Crypto as "Browser Crypto"
    participant Sock as "Socket Gateway"
    participant Wrap as "Socket Wrapper"
    participant Svc as "Services"
    participant DB as "MongoDB"
    UI->>Crypto: seal text with the conversation key
    Crypto-->>UI: envelope
    UI->>Sock: message:send with clientMsgId and envelope
    Sock->>Wrap: dispatch event
    Wrap->>Wrap: rate limit, validate, check token
    Wrap->>Wrap: check membership and joined room
    Wrap->>Svc: sendMessage
    Svc->>DB: find by conversationId and clientMsgId
    Svc->>DB: increment messageSeq on the conversation
    Svc->>DB: insert message
    Svc-->>Wrap: stored message
    Wrap-->>UI: ack ok
    Sock-->>UI: message:new to the other members of the room
```

Notable points:

- The sequence number comes from an atomic `$inc` on the conversation (`apps/server/src/services/message.service.ts`).
- Two sends from one socket to one conversation run one at a time, in `SerialQueue` (`apps/server/src/realtime/SerialQueue.ts`).
- If the client has no connection, the message waits in the outbox and is retried with jittered backoff (`apps/web/src/realtime/Outbox.ts`).
- The retry behaviour is described in [docs/RELIABILITY.md](../RELIABILITY.md).

## Scenario 2: sign in

The password never leaves the browser in plain form. The browser derives a proof with Argon2id, and the server checks that proof with its own Argon2id pass. The access token comes back in the response body and is kept in memory. The refresh token goes in an HttpOnly cookie.

```mermaid
sequenceDiagram
    participant Browser as "Web App"
    participant API as "HTTP Routes"
    participant Svc as "Services"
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

Notable points:

- The `kdf-params` route is rate limited to 20 requests per 15 minutes per IP (`apps/server/src/http/security.ts`).
- Login is limited to 10 attempts per IP and 5 per account in 15 minutes. The account key uses the blind index, so no email address is held in memory.
- The server checks the proof with Argon2id (`apps/server/src/crypto/passwords.ts`).
- Cookie names and attributes are in `apps/server/src/http/middleware/csrf.ts`.

## Scenario 3: join a call and set up media

Calls are peer to peer. The server relays only offers, answers and ICE candidates, and it enforces the participant cap.

```mermaid
sequenceDiagram
    participant A as "Web App (Team member A)"
    participant Srv as "Socket Gateway"
    participant B as "Web App (Team member B)"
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

Notable points:

- The cap is checked in `apps/server/src/realtime/registry/CallRegistry.ts`. The default is 4, from `MAX_CALL_PARTICIPANTS`.
- The STUN servers are listed in `apps/server/src/http/routes/rtc.routes.ts`. TURN is added when `TURN_HOST` and the shared secret are set.
- The WebRTC design is in [docs/WEBRTC.md](../WEBRTC.md).

## Scenario 4: upload and download an encrypted file

The browser splits the file into 256 KiB chunks and encrypts each one before upload. The authenticated data of each chunk holds its index, the total count and the plaintext size. A truncated or reordered file therefore fails to decrypt.

```mermaid
sequenceDiagram
    participant Browser as "Web App"
    participant API as "HTTP Routes"
    participant Svc as "Services"
    participant Store as "Storage Adapters"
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

Notable points:

- The upload limit is 25 MiB by default (`MAX_UPLOAD_BYTES`). Uploads are limited to 30 per hour per user.
- The download is limited to 300 per hour per user, and it needs a membership check first.
- The chunk layout is in `packages/crypto/src/file.ts`. The routes are in `apps/server/src/http/routes/files.routes.ts`, and the service in `apps/server/src/services/attachment.service.ts`.

**Evidence:** `apps/server/src/services/message.service.ts`, `apps/server/src/realtime/SerialQueue.ts`, `apps/web/src/realtime/Outbox.ts`, `apps/server/src/http/routes/auth.routes.ts`, `apps/server/src/crypto/passwords.ts`, `apps/server/src/realtime/registry/CallRegistry.ts`, `apps/server/src/http/routes/rtc.routes.ts`, `packages/crypto/src/file.ts`, `apps/server/src/http/routes/files.routes.ts`
