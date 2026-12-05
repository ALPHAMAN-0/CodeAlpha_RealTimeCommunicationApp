# C4 Level 3: Component, the parts inside the two main containers

This page zooms into the two containers with real internal structure: the
Cipher Server and the Web App. It is for developers. The MongoDB container is a
data store with no internal structure to show.

## Cipher Server

```mermaid
flowchart TB
    web["<b>Web App</b><br/>[Container: React]"]
    db[("<b>MongoDB</b><br/>[Container: MongoDB 8.0]")]
    subgraph serverBoundary ["Cipher Server [Container: Node.js, Express 5, Socket.IO]"]
        routes["<b>HTTP Routes</b><br/>[Component: Express Router]<br/>Auth, keys, users, conversations, files, ICE config, health"]
        mw["<b>HTTP Middleware</b><br/>[Component: Express middleware]<br/>Security headers, CSRF, requireAuth, Zod validation, errors"]
        gateway["<b>Socket Gateway</b><br/>[Component: Socket.IO server]<br/>Handshake token check, origin check, connection recovery"]
        wrapper["<b>Socket Wrapper</b><br/>[Component: defineHandler]<br/>Rate limit, validate, token, membership, room, ack"]
        handlers["<b>Realtime Handlers</b><br/>[Component: TypeScript modules]<br/>Room, message, sync, receipt, typing, presence, RTC, whiteboard, file, epoch, session"]
        calls["<b>Call Registry</b><br/>[Component: in-memory registry]<br/>Who is in each call, and the participant cap"]
        services["<b>Services</b><br/>[Component: TypeScript]<br/>Auth, conversations, messages, presence, attachments, whiteboard, epochs"]
        storage["<b>Storage Adapters</b><br/>[Component: StorageAdapter]<br/>GridFS and local disk implementations"]
        models["<b>Data Models</b><br/>[Component: Mongoose schemas]<br/>Users, conversations, participants, messages, epochs, attachments, tokens"]
        crypto["<b>Server Crypto</b><br/>[Component: node-rs Argon2id, jose]<br/>Password hashing, token signing, sealed fields, blind index"]
        config["<b>Config and Logger</b><br/>[Component: Zod, pino]<br/>Fail-fast environment check, redacting logger"]
    end

    web -->|"Calls the REST API<br/>[HTTPS]"| routes
    web -->|"Sends events<br/>[Socket.IO over WSS]"| gateway
    routes -->|"Passes requests through"| mw
    gateway -->|"Dispatches each event to"| wrapper
    wrapper -->|"Runs the handler"| handlers
    handlers -->|"Joins and leaves calls in"| calls
    routes -->|"Calls"| services
    handlers -->|"Calls"| services
    services -->|"Persists through"| models
    services -->|"Stores encrypted files through"| storage
    services -->|"Hashes passwords and signs tokens with"| crypto
    models -->|"Reads and writes<br/>[MongoDB wire protocol]"| db
    storage -->|"Stores file chunks in<br/>[GridFS]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class web,db c4container
    class routes,mw,gateway,wrapper,handlers,calls,services,storage,models,crypto,config c4component
    style serverBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| HTTP Routes | Component | Express 5 routers | Auth, keys, users, conversations, files, ICE config, health | `apps/server/src/http/routes/` |
| HTTP Middleware | Component | Express middleware, Helmet, express-rate-limit | Security headers, CSRF, auth check, validation, error mapping | `apps/server/src/http/middleware/`, `apps/server/src/http/security.ts` |
| Socket Gateway | Component | Socket.IO 4 | Origin check at the upgrade, token check in the handshake, connection recovery for 120 seconds | `apps/server/src/realtime/index.ts`, `apps/server/src/realtime/authMiddleware.ts` |
| Socket Wrapper | Component | `defineHandler` | The one registration path for every event | `apps/server/src/realtime/handler.ts` |
| Realtime Handlers | Component | TypeScript modules | One module per feature | `apps/server/src/realtime/handlers/` |
| Call Registry | Component | In-memory map | Tracks call participants and enforces the cap | `apps/server/src/realtime/registry/CallRegistry.ts` |
| Services | Component | TypeScript | Business logic | `apps/server/src/services/` |
| Storage Adapters | Component | `StorageAdapter` | Encrypted file storage in GridFS or on local disk | `apps/server/src/storage/` |
| Data Models | Component | Mongoose 9 | Schemas and indexes | `apps/server/src/db/models/` |
| Server Crypto | Component | `@node-rs/argon2`, `jose`, Node crypto | Argon2id passwords, Ed25519 tokens, sealed fields | `apps/server/src/crypto/` |
| Config and Logger | Component | Zod, pino | Environment validation, redacted logs | `apps/server/src/config/` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web App | HTTP Routes | Calls the REST API | HTTPS |
| Web App | Socket Gateway | Sends real-time events | Socket.IO over WSS |
| Socket Gateway | Socket Wrapper | Dispatches each event | In-process call |
| Socket Wrapper | Realtime Handlers | Runs the handler after the checks | In-process call |
| Realtime Handlers | Call Registry | Joins and leaves calls | In-process call |
| Services | Data Models | Persists through | Mongoose |
| Services | Storage Adapters | Stores encrypted file streams | In-process call |
| Data Models | MongoDB | Reads and writes | MongoDB wire protocol |

**Evidence:** `apps/server/src/main.ts`, `apps/server/src/app.ts`, `apps/server/src/realtime/handler.ts`, `apps/server/src/http/security.ts`, `apps/server/src/services/`, `apps/server/src/storage/`

## Web App

```mermaid
flowchart TB
    subgraph webBoundary ["Web App [Container: React 19, Vite]"]
        screens["<b>Screens</b><br/>[Component: React]<br/>Sign-in and recovery, sidebar, chat, calls, whiteboard"]
        stores["<b>Stores</b><br/>[Component: Zustand]<br/>Session, conversations, messages, calls"]
        rtclient["<b>Realtime Client</b><br/>[Component: socket.io-client]<br/>Socket bindings, chat actions, persisted outbox with retry"]
        mesh["<b>Mesh Calls</b><br/>[Component: RTCPeerConnection]<br/>One peer link per participant, local media, screen share"]
        board["<b>Whiteboard</b><br/>[Component: Canvas]<br/>Stroke batching, two-canvas renderer, stroke encryption"]
        bcrypto["<b>Browser Crypto</b><br/>[Component: WebCrypto, idb]<br/>Non-extractable keys in IndexedDB, session refresh, sealing"]
        api["<b>API Client</b><br/>[Component: fetch]<br/>Keeps the access token in memory"]
    end
    server["<b>Cipher Server</b><br/>[Container: Node.js]"]
    peer["<b>Other team member</b><br/>[Person]"]

    screens -->|"Reads and changes"| stores
    screens -->|"Opens calls with"| mesh
    screens -->|"Draws with"| board
    stores -->|"Sends and receives through"| rtclient
    stores -->|"Seals and opens content with"| bcrypto
    rtclient -->|"Sends events and receives them<br/>[Socket.IO over WSS]"| server
    api -->|"Calls the REST API<br/>[HTTPS]"| server
    stores -->|"Requests data through"| api
    mesh -->|"Signals offers and ICE through"| rtclient
    mesh <-.->|"Exchanges call media<br/>[WebRTC, DTLS-SRTP]"| peer
    board -->|"Encrypts strokes with"| bcrypto

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    class server c4container
    class screens,stores,rtclient,mesh,board,bcrypto,api c4component
    class peer c4person
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Screens | Component | React 19 | Sign-in and recovery, sidebar, chat, calls, whiteboard | `apps/web/src/features/` |
| Stores | Component | Zustand 5 | Session, conversations, messages and calls | `apps/web/src/stores/` |
| Realtime Client | Component | socket.io-client 4 | Socket bindings, chat actions, outbox with jittered retry | `apps/web/src/realtime/`, `apps/web/src/lib/socket.ts` |
| Mesh Calls | Component | WebRTC | One peer connection per participant, local media, screen share | `apps/web/src/rtc/` |
| Whiteboard | Component | Canvas, WebCrypto | Stroke batching, rendering, stroke encryption | `apps/web/src/whiteboard/` |
| Browser Crypto | Component | WebCrypto, IndexedDB | Key storage, session and single-flight refresh, sealing messages | `apps/web/src/crypto/` |
| API Client | Component | `fetch` | Requests with the in-memory access token | `apps/web/src/lib/api.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Screens | Stores | Reads and changes state | In-process |
| Stores | Realtime Client | Sends and receives messages | In-process |
| Stores | Browser Crypto | Seals and opens content | In-process |
| Realtime Client | Cipher Server | Sends and receives events | Socket.IO over WSS |
| API Client | Cipher Server | Calls the REST API | HTTPS |
| Mesh Calls | Other team member | Exchanges call media | WebRTC, DTLS-SRTP |

**Evidence:** `apps/web/src/App.tsx`, `apps/web/src/features/`, `apps/web/src/stores/`, `apps/web/src/realtime/`, `apps/web/src/rtc/`, `apps/web/src/whiteboard/`, `apps/web/src/crypto/`, `apps/web/src/lib/api.ts`

## Shared packages

`@rtc/shared` (event names, Zod schemas, limits) and `@rtc/crypto` (the WebCrypto
and Argon2id code) are used by both containers. They are drawn here as
libraries only in the text: the Web App and the Cipher Server both import them
from source (see [ADR-0002](../04-adr/0002-pnpm-monorepo-with-shared-source-packages.md)).
