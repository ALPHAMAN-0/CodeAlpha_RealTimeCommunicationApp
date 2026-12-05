---
status: accepted
date: 2026-08-20
decision-makers: project maintainers
---

# Use WebRTC mesh calls capped at four participants

## Context and Problem Statement

The app offers multi-user video calls and screen sharing. The repository has no media server. How should the media of a call of several people flow, and how many people should a call allow?

## Decision Drivers

* No media server to run, scale or secure.
* Uplink use grows with the number of participants, so the call size needs a limit.
* Media should not pass through the server.

## Considered Options

* WebRTC mesh: each participant connects to every other, signalling through Socket.IO, capped at four
* SFU media server
* Peer-to-peer calls with no relay
* Third-party calling service

## Decision Outcome

Chosen option: "WebRTC mesh, capped at four participants", because it needs no media server, and the cap keeps the uplink of each participant within what a browser can send.

Each call participant connects directly to every other participant, with one `RTCPeerConnection` per peer, managed by `MeshManager` and `PeerLink`. Socket.IO relays the offers, answers and ICE candidates. The server enforces a participant cap, `MAX_CALL_PARTICIPANTS`, which defaults to 4 and accepts 2 to 8. Calls use a public STUN server by default, and an optional coturn TURN relay behind a compose profile.

### Consequences

* Good, because there is no media server to run, and media does not pass through the server.
* Good, because screen sharing needs no renegotiation, since three transceivers are created up front (`apps/web/src/rtc/PeerLink.ts`).
* Bad, because each participant's IP address is visible to the others. `README.md` states this.
* Bad, because the cap is four in the shared constant, but the server reads its own setting, which accepts 2 to 8. The two values can disagree (see [11 Risks](../02-arc42/11-risks-and-technical-debt.md), R-05).
* Bad, because without TURN some real-world calls fail. `README.md` estimates 10 to 20 percent behind symmetric NAT.

### Confirmation

`apps/server/src/realtime/registry/CallRegistry.ts` and `apps/server/src/realtime/handlers/rtc.ts` enforce the cap, and `apps/server/src/__tests__/realtime.integration.test.ts` tests that a fifth participant is refused with `ROOM_FULL`. A future SFU or a larger cap needs a new ADR.

## Pros and Cons of the Options

### SFU media server

* Good, because uplink does not grow with the number of participants, so calls can be larger.
* Bad, because a media server must be run, scaled and secured. `docs/WEBRTC.md` and `README.md` name an SFU as the next step beyond about five participants. It is not built.

### Peer-to-peer calls with no relay

* Good, because there is no relay cost.
* Bad, because calls fail behind some symmetric NATs. The repository keeps this as the default path and adds an optional TURN relay in `docker-compose.yml`.

### Third-party calling service

* Good, because it is mature and maintained.
* Bad, because media and call metadata leave the project's control (inferred). The project's privacy model keeps data on its own server.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `apps/web/src/rtc/MeshManager.ts`, `apps/web/src/rtc/PeerLink.ts`, `apps/server/src/realtime/registry/CallRegistry.ts`, `packages/shared/src/constants.ts`, `docs/WEBRTC.md`. `MeshManager.ts` was added in commit `a993aa1` on 2026-08-20. The original reasoning was not recorded; points marked (inferred) are reconstructed.
