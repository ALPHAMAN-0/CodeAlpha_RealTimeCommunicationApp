# ADR-0006: Use WebRTC mesh calls capped at four participants

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The app offers multi-user video calls and screen sharing. The repository has no
media server. `packages/shared/src/constants.ts` sets `CALL.MAX_PARTICIPANTS` to 4.
`docs/WEBRTC.md` explains that mesh uplink grows with `n-1`. `README.md` says that
above about five participants a selective forwarding unit (SFU) is the right answer.

## Decision
Each call participant connects directly to every other participant with one
`RTCPeerConnection` per peer, managed by `MeshManager` and `PeerLink`. Socket.IO
relays the offers, answers and ICE candidates. The server enforces a participant
cap, `MAX_CALL_PARTICIPANTS`, which defaults to 4. Calls can use a STUN server
by default, and an optional coturn TURN relay behind a compose profile.

## Alternatives Considered
### Alternative 1: SFU media server
- **Pros**: Uplink does not grow with the number of participants, so calls can be larger.
- **Cons**: A media server to run, scale and secure.
- **Why not**: `docs/WEBRTC.md` and `README.md` name an SFU as the next step beyond about five participants. It is not built.

### Alternative 2: Peer-to-peer calls with no relay
- **Pros**: No relay cost.
- **Cons**: Calls fail behind some symmetric NATs.
- **Why not**: The repository keeps the option and adds an optional TURN relay in `docker-compose.yml`.

### Alternative 3: Third-party calling service
- **Pros**: Mature and maintained.
- **Cons**: Media and call metadata leave the project's control.
- **Why not**: (inferred) The project's privacy model keeps data on its own server.

## Consequences
### Positive
- No media server to run. Media does not pass through the server.
- Screen sharing needs no renegotiation, because three transceivers are created up front (see `apps/web/src/rtc/PeerLink.ts`).

### Negative
- Each participant's IP address is visible to the others. `README.md` states this.
- The cap is four in the shared constant, but the server reads its own `MAX_CALL_PARTICIPANTS`, which accepts 2 to 8. See the concerns in [../architecture/11-risks-and-technical-debt.md](../architecture/11-risks-and-technical-debt.md).

### Risks
- Without TURN, some real-world calls fail. `README.md` estimates 10 to 20 percent behind symmetric NAT.
