# 03 — Deployment Topology (Dev & Production)

### Purpose
Illustrate both the local **development** environment (`docker-compose.yml` + `npm run dev`) and the **production** topology spanning Ubuntu Linux hosts (Docker, Nginx/Certbot, Kafka, MongoDB, Redis, Node.js apps), Windows Server(s) running the .NET MT5 Bridge, and the Ark Bridge host.

### Actors
- **Dev Environment**: Local machine running Docker Compose infra + `concurrently` Node processes.
- **Production Edge**: Nginx + Certbot TLS termination in front of `apps/api`.
- **Production App & Data**: Ubuntu server(s) with Docker containers, Doppler secrets injection, MongoDB replica set, Redis, Kafka (KRaft), S3, SMTP.
- **Bridge Hosts**: Windows Server hosting .NET MT5 Bridge instances (requires Windows MT5 Manager SDK) and Linux/Node host running Ark Bridge.

```mermaid
flowchart TB
    classDef dev fill:#fef3c7,stroke:#d97706,color:#78350f,stroke-width:2px
    classDef prod fill:#dbeafe,stroke:#2563eb,color:#1e3a8a,stroke-width:2px
    classDef win fill:#ede9fe,stroke:#7c3aed,color:#4c1d95,stroke-width:2px
    classDef store fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px

    subgraph Dev["Development Environment (docker-compose + npm run dev)"]
        direction LR
        DevApps["Node 20 (nodemon)<br/>api (:3000), copy-engine, exec-results,<br/>market-guard, scheduler, notifier"]:::dev
        DevMock["mock-bridge<br/>HTTP :3100 + Kafka"]:::dev
        DevMongo["mongo (RS)<br/>:27017"]:::store
        DevRedis["redis 7<br/>:6379"]:::store
        DevKafka["kafka (KRaft)<br/>:9092 + kafka-ui :8080"]:::store
        DevMail["mailpit<br/>SMTP :1025 / UI :8025"]:::dev
        DevMinio["minio (S3)<br/>API :9000 / UI :9001"]:::dev

        DevApps <--> DevMongo
        DevApps <--> DevRedis
        DevApps <--> DevKafka
        DevApps --> DevMail
        DevApps --> DevMinio
        DevMock <--> DevKafka
    end

    subgraph Prod["Production Environment"]
        direction TB
        Internet["Broker CRMs & Users (HTTPS/WSS)"] --> Nginx["Nginx + Certbot TLS<br/>:443 -> api instances"]:::prod

        subgraph Ubuntu["Ubuntu Server(s) — Docker + Doppler"]
            ProdApps["App Containers (doppler run -- node)<br/>api (xN), copy-engine (xN), exec-results,<br/>market-guard, scheduler, notifier"]:::prod
            ProdMongo[("MongoDB 7 Replica Set<br/>Primary + Secondaries")]:::store
            ProdRedis[("Redis 7<br/>AOF / Cluster")]:::store
            ProdKafka[["Kafka Cluster (KRaft)<br/>SASL/TLS"]]:::store
        end

        subgraph BridgeHosts["Broker Bridge Hosts"]
            WinMT5["Windows Server<br/>.NET MT5 Bridge Instances<br/>(MT5 Manager SDK)"]:::win
            NodeArk["Linux / Node Host<br/>Ark Bridge (.js)"]:::win
        end

        S3["S3 Object Storage"]:::store
        SMTP["Production SMTP Relay"]:::store

        Nginx --> ProdApps
        ProdApps <--> ProdMongo
        ProdApps <--> ProdRedis
        ProdApps <--> ProdKafka
        ProdApps --> S3
        ProdApps --> SMTP
        WinMT5 <-->|"Kafka TLS/SASL"| ProdKafka
        NodeArk <-->|"Kafka TLS/SASL"| ProdKafka
    end
```

### Steps
1. **Dev startup**: `docker compose up` starts `mongo` (auto-initiated single-node replica set), `redis`, `kafka` (KRaft), `kafka-ui`, `mailpit`, `minio`, and `mock-bridge`.
2. **Dev processes**: `npm run dev` launches `api`, `copy-engine`, `exec-results`, `market-guard`, `scheduler`, and `notifier` with `nodemon` reading `.env`.
3. **Production ingress**: Clients hit Nginx with Let's Encrypt TLS certificates managed by Certbot, terminating TLS and proxying HTTP + WebSocket upgrades (`Upgrade: websocket`) to scaled `api` containers.
4. **Production runtime**: Containers run multi-stage Docker images via `doppler run -- node apps/<service>/index.js`.
5. **Production bridges**: MT5 Bridge (.NET) runs on Windows Server near broker MT5 access servers and connects securely to Kafka; Ark Bridge (Node.js) connects to Kafka and Ark Trader servers.
6. **Horizontal scaling**: Multiple `api` instances share socket state via Redis adapter; multiple `copy-engine` and `exec-results` instances scale by Kafka partition count.

### Failure Handling
- **Single `api` container failure**: Nginx health-checks (`/health`, `/ready`) route traffic to healthy `api` replicas; Socket.IO clients reconnect transparently via Redis adapter.
- **MongoDB primary failover**: 3-node replica set elects a new primary automatically; Mongoose retries transient transaction errors.
- **Bridge host disconnect**: Detected within seconds via `bridge.heartbeat` timeout (5 s interval), tripping the broker circuit breaker.

### Related Files / Modules
- `docker-compose.yml`, `Dockerfile`, `.env.example`
- `src/config/`, `apps/*/index.js`
- `docs/flows/OPEN_QUESTIONS.md` (#2 on exact dev port bindings)
