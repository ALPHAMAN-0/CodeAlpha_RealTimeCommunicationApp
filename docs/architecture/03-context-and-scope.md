# 3. Context and scope

## Business context

A team member signs in, chats in one-to-one or group conversations, joins
calls, shares files and draws on a whiteboard. The server holds the account,
membership and encrypted content. It cannot read the content. Business
partners in the design are the hosting platform (Render in `render.yaml`), the
MongoDB host (Atlas in `render.yaml`, or a local container in `docker-compose.yml`)
and public STUN servers for call setup.

## Technical context

| Channel | Protocol and path | Peer |
|---------|-------------------|------|
| REST API | HTTPS, `/api/*` | Browser to Cipher server |
| Real-time events | WebSocket, Socket.IO at `/socket.io` | Browser to Cipher server |
| Static app | HTTPS, all other paths when `SERVE_STATIC=true` | Browser to Cipher server |
| Database and file blobs | MongoDB wire protocol, GridFS | Cipher server to MongoDB |
| Call media | WebRTC, DTLS-SRTP, peer to peer | Browser to browser |
| NAT discovery | STUN (`stun.l.google.com` and `stun1.l.google.com` in `apps/server/src/http/routes/rtc.routes.ts`) | Browser to public STUN |
| Optional relay | TURN and TURNS, coturn 4.6, behind the `turn` compose profile | Browser to coturn |

## Context diagram

```mermaid
flowchart LR
    User["Team member in a browser"]
    Server["Cipher server with SPA"]
    Mongo[("MongoDB with GridFS")]
    Stun["Public STUN servers"]
    Turn["coturn TURN relay, optional"]
    Peer["Other browsers in the call"]
    User -- "HTTPS REST and WSS Socket.IO" --> Server
    Server -- "MongoDB protocol" --> Mongo
    User -. "STUN lookups" .-> Stun
    User -. "TURN relay, optional" .-> Turn
    User <-. "Call media, DTLS-SRTP" .-> Peer
```

## Scope

**In scope:** the chat, calls, screen sharing, files, whiteboard, accounts,
session handling, the encrypted data model, deployment files and the tests.

**Out of scope, per the README:** server-side search, message previews on the
conversation list, server-side antivirus, push notifications (the server
cannot read message content), a Redis adapter for multiple server instances,
and a media server (SFU). The Redis adapter and the S3 storage adapter are
described as drop-in upgrades but are not built.
