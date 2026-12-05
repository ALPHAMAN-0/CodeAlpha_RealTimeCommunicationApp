# 12. Glossary

| Term | Meaning in this repository |
|------|----------------------------|
| AAD (additional authenticated data) | Metadata bound to a ciphertext. It is authenticated but not encrypted. See `packages/crypto/src/aad.ts` |
| AEAD | Authenticated encryption with associated data. Here, AES-256-GCM |
| Access token | Short-lived Ed25519 JWT that authorises HTTP and socket calls |
| Argon2id | Memory-hard password hash, used on both the browser and the server |
| authProof | The proof the browser sends at login, derived from the password with Argon2id. The password itself is not sent |
| Blind index | A keyed hash of a value, used for lookups without storing the value in plain form. Used for email addresses |
| `clientMsgId` | Identifier that the client creates once per message and reuses on retry |
| CipherEnvelope | The stored, encrypted message body: salt, IV, ciphertext, signature and key version |
| CSRF double-submit | A token in a cookie and in a header that must match. Here it is also bound to the refresh token family |
| DTLS-SRTP | The encryption used for WebRTC media |
| ECDH P-256 | Elliptic-curve key agreement used to derive shared secrets between users |
| ECDSA | Elliptic-curve signature. Each group message is signed by its sender |
| Epoch | A period in which one group secret is used. A membership change starts a new epoch |
| Envelope | See CipherEnvelope |
| `__Host-` prefix | Cookie name prefix that requires the `Secure` attribute, a root path and no `Domain` attribute |
| GridFS | MongoDB's file storage format, used for encrypted attachments |
| HKDF | Key derivation function, based on HMAC with SHA-256 |
| ICE | Process that finds a network path between two WebRTC peers |
| Mesh | Call topology in which each participant connects to every other participant |
| Outbox | Client-side queue of unsent messages, kept in local storage |
| `defineHandler` | The single wrapper that registers every socket event (`apps/server/src/realtime/handler.ts`) |
| Perfect negotiation | WebRTC pattern for resolving offer collisions between two peers. One side is polite |
| Presence | Whether a user is online. A user stays online while any tab is open |
| Recovery code | Key that recovers an account's encrypted keys after a password reset |
| Refresh token family | Chain of refresh tokens issued from one login. Reuse of a retired token revokes the family |
| Safety number | A fingerprint that two users compare to check they share the same keys |
| SDP | Session description: the offer and answer text exchanged to set up WebRTC |
| Seq | Per-conversation sequence number that orders messages |
| SerialQueue | Runs tasks one at a time for a given key |
| SFU | Selective forwarding unit. A media server that relays streams. Not used here |
| STUN | Server that tells a peer its public address. Used for call setup |
| TURN | Relay server for media when a direct path fails |
| Watermark | Per-user read position. A read receipt is a watermark, not a per-message flag |
| Whiteboard op | One recorded whiteboard action, ordered per board |
| Zod | Schema library used for validation on both sides |
| arc42 | Template for architecture documentation, with twelve sections |
| ADR | Architecture decision record |
| RTM | Requirements traceability matrix |
