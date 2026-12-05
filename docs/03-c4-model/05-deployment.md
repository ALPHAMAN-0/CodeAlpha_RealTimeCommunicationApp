# C4 deployment: where the containers run

This supplementary diagram shows the two ways Cipher runs that the repository
defines: a developer machine with Docker Compose, and Render with MongoDB. It is
for developers and operators. Production hosting is the Render blueprint in
`render.yaml`; its database is MongoDB Atlas, set through `MONGO_URI`.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: Docker Compose]"]
        devApp["<b>Cipher Server and Web App</b><br/>[Container: image built from Dockerfile]<br/>Port 8080 on the host, 4000 in the container"]
        devDb[("<b>MongoDB</b><br/>[Container: mongo:8.0]<br/>Bound to 127.0.0.1")]
        devApp -->|"Reads and writes<br/>[MongoDB wire protocol]"| devDb
    end
    subgraph render ["Render web service cipher-rtc [Deployment node: Docker runtime, free plan, Oregon]"]
        prodApp["<b>Cipher Server and Web App</b><br/>[Container: image built from Dockerfile]<br/>Health check on /api/health/ready"]
    end
    subgraph atlas ["MongoDB Atlas M0 [Deployment node: managed MongoDB]"]
        prodDb[("<b>MongoDB</b><br/>[Container: MongoDB Atlas]<br/>Accounts, ciphertext, files")]
    end
    prodApp -->|"Connects with MONGO_URI<br/>[MongoDB wire protocol]"| prodDb

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class devApp,devDb,prodApp,prodDb c4container
    style dev fill:none,stroke:#444444
    style render fill:none,stroke:#444444
    style atlas fill:none,stroke:#444444
```

## Notes

- The Docker image is built from the `Dockerfile` on `node:22-bookworm-slim` and runs as user `node`. It is the same image for the compose stack and for Render.
- Compose adds a one-shot `seed` service and an optional `coturn` service behind the `turn` profile. The coturn box is not drawn above.
- The Render blueprint sets `TRUST_PROXY=1` because Render puts one proxy in front of the container.
- Render generates the six server secrets. The Ed25519 key pair and `MONGO_URI` are set in the dashboard.
- The Atlas tier and the TLS settings come from the repository comments in `render.yaml` and the README. They are not checked against the live service.

**Evidence:** `Dockerfile`, `docker-compose.yml`, `render.yaml`, `README.md`
