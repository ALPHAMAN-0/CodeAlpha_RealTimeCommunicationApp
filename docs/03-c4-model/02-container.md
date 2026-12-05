# C4 Level 2: Container, the parts of Cipher and how they talk

This diagram opens the Cipher box. It has three containers: the Web App that
runs in the browser, the Cipher Server, and MongoDB. It is for technical people.

```mermaid
flowchart TB
    member(["<b>Team member</b><br/>[Person]<br/>Uses Cipher in a browser"])
    peer(["<b>Other team member</b><br/>[Person]<br/>Call participant"])
    stun["<b>STUN Servers</b><br/>[External System]<br/>Reflect the public address of a browser"]
    turn["<b>TURN Relay</b><br/>[External System, optional]<br/>Relays call media"]
    subgraph cipher ["Cipher [Software System]"]
        web["<b>Web App</b><br/>[Container: React 19, Vite, Zustand]<br/>Shows the screens, and encrypts and decrypts content in the browser"]
        server["<b>Cipher Server</b><br/>[Container: Node.js 22, Express 5, Socket.IO]<br/>Authenticates, authorises, orders and stores. Serves the Web App"]
        db[("<b>MongoDB</b><br/>[Container: MongoDB 8.0, Mongoose 9, GridFS]<br/>Accounts, memberships, ciphertext messages, encrypted files")]
    end

    member -->|"Uses the app<br/>[HTTPS]"| web
    server -->|"Serves the built app bundle<br/>[HTTPS]"| web
    web -->|"Calls the REST API and sends real-time events<br/>[JSON/HTTPS, Socket.IO over WSS]"| server
    server -->|"Reads and writes documents and encrypted files<br/>[MongoDB wire protocol]"| db
    web -->|"Looks up its public address<br/>[STUN]"| stun
    web -->|"Relays call media when a direct path fails<br/>[TURN]"| turn
    web <-.->|"Exchanges call media directly<br/>[WebRTC, DTLS-SRTP]"| peer

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class member,peer c4person
    class web,server,db c4container
    class stun,turn c4external
    style cipher fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container (single-page app) | React 19, Vite 8, Zustand 5, Tailwind CSS 4 | Screens, encryption and decryption, the WebRTC mesh, the whiteboard, the outbox of unsent messages |
| Cipher Server | Container (Node.js process) | Node.js 22.12 or later, Express 5, Socket.IO 4, Zod 4, jose | REST API, real-time events, access control, ordering, storage of ciphertext, serving the Web App |
| MongoDB | Container (data store) | MongoDB 8.0 (compose), Mongoose 9, GridFS | Users, conversations, messages (ciphertext), epochs, whiteboard operations, attachments, refresh tokens |
| STUN Servers | External system | Public STUN | NAT discovery for calls |
| TURN Relay | External system, optional | coturn 4.6 | Media relay for calls |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Team member | Web App | Uses the app | HTTPS |
| Cipher Server | Web App | Serves the built app when `SERVE_STATIC=true` | HTTPS |
| Web App | Cipher Server | Calls the REST API under `/api` and sends real-time events on `/socket.io` | JSON/HTTPS, Socket.IO over WSS |
| Cipher Server | MongoDB | Reads and writes documents and GridFS files | MongoDB wire protocol |
| Web App | STUN Servers | Looks up its public address | STUN |
| Web App | TURN Relay | Relays call media when a direct path fails (optional) | TURN |
| Web App | Other team member | Exchanges call media directly | WebRTC, DTLS-SRTP |

The Web App and the Cipher Server both use the shared packages `@rtc/shared` and
`@rtc/crypto` at build time. They are libraries, not containers, so they are not drawn here
(see [ADR-0002](../04-adr/0002-pnpm-monorepo-with-shared-source-packages.md)).

**Evidence:** `apps/server/src/app.ts`, `apps/server/src/realtime/index.ts`, `apps/web/vite.config.ts`, `apps/server/src/db/connect.ts`, `docker-compose.yml`, `Dockerfile`, `apps/web/package.json`, `apps/server/package.json`
