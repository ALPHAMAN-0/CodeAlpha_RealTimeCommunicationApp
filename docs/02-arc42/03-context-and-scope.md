# 3. Context and scope

This section shows who and what Cipher talks to, and where its scope ends.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Team member | Sign-in proof, messages and files sealed in the browser, call signalling, whiteboard strokes | The app, decrypted content, membership and presence updates, call setup |
| Operator | Environment variables and secrets (names in [§7](07-deployment-view.md)) | Running service, health reports |
| Hosting platform (Render, in `render.yaml`) | The container image and its environment | Traffic on one origin |
| MongoDB host (MongoDB Atlas in `render.yaml`, or a local container in `docker-compose.yml`) | Documents, ciphertext and file chunks | Query results and file streams |
| Public STUN servers | Browser requests for the public address | The public address of the browser |

The server holds accounts, memberships and encrypted content. It cannot read the content.

## Technical context

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| REST API | HTTPS, JSON, routes under `/api/*` | Browser to Cipher Server |
| Real-time events | WebSocket, Socket.IO at `/socket.io`, typed events | Browser to Cipher Server |
| Static app | HTTPS, all other paths when `SERVE_STATIC=true` | Browser to Cipher Server |
| Database and file blobs | MongoDB wire protocol, GridFS | Cipher Server to MongoDB (`MONGO_URI`) |
| Call media | WebRTC, DTLS-SRTP, peer to peer | Browser to browser |
| NAT discovery | STUN (`stun.l.google.com` and `stun1.l.google.com` in `apps/server/src/http/routes/rtc.routes.ts`) | Browser to public STUN |
| Optional relay | TURN, coturn 4.6 behind the `turn` compose profile. The server builds the TURN URL from `TURN_HOST` | Browser to coturn |

Endpoints are named with environment variables (for example `MONGO_URI`, `TURN_HOST`, `APP_ORIGIN`). Their values are not in the repository.

## Context diagram

The diagram is kept once, in the C4 model: [C4 Level 1: System context](../03-c4-model/01-system-context.md).

## Scope

**In scope:** the chat, calls, screen sharing, files, whiteboard, accounts, session handling, the encrypted data model, deployment files and the tests.

**Out of scope, per the README:** server-side search, message previews on the conversation list, server-side antivirus, push notifications (the server cannot read message content), a Redis adapter for multiple server instances, and a media server (SFU). The Redis adapter and the S3 storage adapter are described as drop-in upgrades but are not built.

**Evidence:** `README.md`, `apps/server/src/http/routes/rtc.routes.ts`, `apps/server/src/realtime/index.ts`, `apps/server/src/app.ts`, `apps/server/src/storage/StorageAdapter.ts`, `docs/WEBRTC.md`
