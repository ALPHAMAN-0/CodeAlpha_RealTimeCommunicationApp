# C4 Level 1: System context, Cipher and its users

This diagram shows Cipher as one box, the people who use it, and the external
services that a browser talks to. It is for everyone.

```mermaid
flowchart TB
    member(["<b>Team member</b><br/>[Person]<br/>Chats, joins calls, shares files and draws on the whiteboard"])
    other(["<b>Other team member</b><br/>[Person]<br/>Takes part in the same calls"])
    operator(["<b>Operator</b><br/>[Person]<br/>Sets secrets and hosting, and runs the server"])
    cipher["<b>Cipher</b><br/>[Software System]<br/>End-to-end encrypted team chat with calls, files and a whiteboard"]
    stun["<b>STUN Servers</b><br/>[External System]<br/>Tell a browser its public address for call setup"]
    turn["<b>TURN Relay</b><br/>[External System, optional]<br/>Relays call media when no direct path exists"]

    member -->|"Uses the chat, calls and files in a browser<br/>[HTTPS, WSS]"| cipher
    operator -->|"Configures with environment variables and deploys<br/>[Docker, Render blueprint]"| cipher
    member -.->|"Looks up its public address<br/>[STUN]"| stun
    member -.->|"Relays call media when a direct path fails<br/>[TURN]"| turn
    member <-.->|"Exchanges call media directly<br/>[WebRTC, DTLS-SRTP]"| other

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class member,other,operator c4person
    class cipher c4system
    class stun,turn c4external
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Team member | Person | Web browser | Signs in, chats, calls, shares files and draws |
| Other team member | Person | Web browser | Member of the same call; receives media directly |
| Operator | Person | Docker, Render | Sets the environment variables and secrets, and deploys the image |
| Cipher | Software system | Node.js, React | The whole application described in these docs |
| STUN Servers | External system | Google public STUN (`stun.l.google.com`, `stun1.l.google.com`) | Reflect the public address of a browser |
| TURN Relay | External system, optional | coturn 4.6 (compose profile `turn`) | Relays media for browsers that cannot reach each other directly |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Team member | Cipher | Uses the chat, calls and files | HTTPS, WSS |
| Operator | Cipher | Configures and deploys | Environment variables, Docker |
| Team member | STUN Servers | Looks up its public address | STUN |
| Team member | TURN Relay | Relays media when no direct path exists | TURN |
| Team member | Other team member | Exchanges call media | WebRTC, DTLS-SRTP |

Cipher does not send media. Calls go directly between browsers, or through the
optional TURN relay. The server relays only call signalling (offers, answers and ICE candidates).

**Evidence:** `apps/server/src/http/routes/rtc.routes.ts` (STUN URLs), `apps/server/src/realtime/handlers/rtc.ts`, `docker-compose.yml` (`coturn` service), `render.yaml`, `docs/WEBRTC.md`
