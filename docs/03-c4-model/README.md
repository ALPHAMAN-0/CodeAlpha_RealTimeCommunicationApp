# C4 model

The C4 model (https://c4model.com) shows the architecture as a set of maps at
different zoom levels. Each page here is one level. The diagrams are the single
source for the names used in [arc42](../02-arc42/README.md), the
[ADRs](../04-adr/README.md) and the [RTM](../05-rtm/README.md).

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | Cipher as one box, its users and the external systems it talks to | Everyone |
| 2 | [Container](02-container.md) | The Web App, the Cipher Server and MongoDB, and how they talk | Technical people |
| 3 | [Component](03-component.md) | The main parts inside the Web App and inside the Cipher Server | Developers |
| 4 | [Code](04-code.md) | The core data model (entities and their fields) | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run: a developer machine, and Render with MongoDB | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules used here

1. Every element shows its name, its type in brackets, its technology (for containers and
   components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol.
3. Every diagram has a heading that gives its level and scope.
4. A diagram has at most about 15 to 20 elements.
5. Names are the same at every level and in every other page.
6. Only what the code or configuration shows is drawn.

## Names used everywhere

| Name | Kind | Level |
|------|------|-------|
| Team member | Person | 1 |
| Other team member | Person | 1 (call peer) |
| Operator | Person | 1 and deployment |
| Cipher | Software system | 1 |
| Web App | Container (browser single-page app) | 2 |
| Cipher Server | Container (Node.js process) | 2 |
| MongoDB | Container (data store) | 2 |
| STUN Servers | External system | 1 and 2 |
| TURN Relay | External system, optional | 1 and 2 |
| HTTP Routes, HTTP Middleware, Socket Gateway, Socket Wrapper, Realtime Handlers, Call Registry, Services, Storage Adapters, Data Models, Server Crypto, Config and Logger | Components of the Cipher Server | 3 |
| Screens, Stores, Realtime Client, Mesh Calls, Whiteboard, Browser Crypto, API Client | Components of the Web App | 3 |

**Evidence:** `README.md`, `apps/server/src/app.ts`, `apps/web/src/App.tsx`, `docker-compose.yml`, `render.yaml`
