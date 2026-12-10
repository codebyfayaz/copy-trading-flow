# 34 — Leader SL/TP Modification & Proportional Partial Close

### Purpose
Document how `Copy Engine` mirrors leader SL/TP modifications (`POSITION_MODIFIED`) and proportional partial closes (`POSITION_PARTIAL_CLOSED`), including rounding the partial close volume to `symbol.volumeStep` and handling edge cases when the partial or remaining volume falls below `volumeMin`.

### Actors
`MT5 Bridge`, `Ark Bridge`, `Kafka`, `Normalizer`, `Copy Engine`, `MongoDB`, `Outbox Relay`, `Exec Results`, `Socket Gateway`

### Diagram A: SL/TP Modification & Proportional Partial Close Sequence

```mermaid
sequenceDiagram
    autonumber
    participant MT5Bridge as MT5 Bridge
    participant Kafka as Kafka
    participant Normalizer as Normalizer
    participant CopyEngine as Copy Engine
    participant MongoDB as MongoDB
    participant OutboxRelay as Outbox Relay
    participant ExecResults as Exec Results
    participant SocketGateway as Socket Gateway

    MT5Bridge->>Kafka: Raw modify or partial close -> mt5.trade.events
    Normalizer->>Kafka: Emit POSITION_MODIFIED or POSITION_PARTIAL_CLOSED -> trade.events.normalized
    Kafka->>CopyEngine: Consume event (ordered per leaderAccountId)
    CopyEngine->>MongoDB: Dedupe (processedEvents) & update leaderPositions (sl/tp or remaining volume)
    CopyEngine->>MongoDB: Load linked OPEN follower positions + subscriptions + symbol specs

    alt Event == POSITION_MODIFIED
        loop For each OPEN linked follower position
            alt slTpSource in [FOLLOW_LEADER, BOTH]
                CopyEngine->>CopyEngine: Resolve new SL/TP (tighter if BOTH, convert digits)
                CopyEngine->>MongoDB: Tx: Insert copyOrder (MODIFY, PENDING) + outbox MODIFY command
            else slTpSource in [OWN, NONE] or position DETACHED
                CopyEngine-->>CopyEngine: Skip modification (follower owns SL/TP)
            end
        end
    else Event == POSITION_PARTIAL_CLOSED
        CopyEngine->>CopyEngine: Compute closeRatio = closedVolume / (closedVolume + remainingVolume)
        loop For each OPEN linked follower position
            alt partialCloseMirroring == true AND closeStrategy permits
                CopyEngine->>CopyEngine: Round followerCloseVol = floor((followerOpenVol * closeRatio) / volumeStep) * volumeStep
                alt followerCloseVol < volumeMin
                    CopyEngine->>MongoDB: Record copyOrder SKIPPED (LOT_TOO_SMALL)
                else followerOpenVol - followerCloseVol < volumeMin
                    CopyEngine->>MongoDB: Tx: Enqueue full CLOSE (avoid sub-min dust) + outbox
                else Valid partial volume
                    CopyEngine->>MongoDB: Tx: Insert copyOrder (CLOSE, volume=followerCloseVol) + outbox
                end
            else partialCloseMirroring == false or MANUAL/DETACHED
                CopyEngine-->>CopyEngine: Ignore partial close
            end
        end
    end

    OutboxRelay->>Kafka: Publish MODIFY / CLOSE to copy.exec.commands.{platform}
    MT5Bridge->>Kafka: Publish result to copy.exec.results
    Kafka->>ExecResults: Update copyOrders, follower position SL/TP or remaining volume
    ExecResults-->>SocketGateway: Push position.modified / position.closed
```

### Proportional Partial Close Rounding Flowchart

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Start(["Leader Partial Close:<br/>closeRatio = closedVol / prevLeaderVol"]) --> Enabled{"partialCloseMirroring == true<br/>& position OPEN?"}
    Enabled -->|"No"| Ignore["Ignore partial close<br/>(keep full follower position)"]:::warn
    Enabled -->|"Yes"| Calc["rawClose = followerOpenVol * closeRatio<br/>stepped = floor(rawClose / volumeStep) * volumeStep"]
    Calc --> TooSmall{"stepped < volumeMin?"}
    TooSmall -->|"Yes"| Skip["SKIPPED: LOT_TOO_SMALL<br/>(leader remainder closes later)"]:::danger
    TooSmall -->|"No"| RemCheck{"followerOpenVol - stepped<br/>< volumeMin?"}
    RemCheck -->|"Yes (would leave dust)"| FullClose["CLOSE entire followerOpenVol<br/>(prevents uncloseable remainder)"]:::warn
    RemCheck -->|"No"| PartialCmd["CLOSE stepped volume<br/>(remaining stays OPEN)"]:::happy
```

### Steps
1. **Event normalization (1–4)**: `Normalizer` emits `POSITION_MODIFIED` or `POSITION_PARTIAL_CLOSED` (`closedVolume`, `remainingVolume`) to `trade.events.normalized`; `Copy Engine` deduplicates and updates `leaderPositions`.
2. **SL/TP modification mirroring (5–8)**: Only follower positions with `slTpSource` in `FOLLOW_LEADER` or `BOTH` and status `OPEN` receive `MODIFY` commands. In `BOTH` mode, the platform picks the tighter of the follower's own SL/TP and the updated leader SL/TP.
3. **Proportional partial close (9–15)**: When `partialCloseMirroring` is enabled, `Copy Engine` computes `closeRatio = closedVolume / (closedVolume + remainingVolume)` and floors `followerOpenVol × closeRatio` to `symbol.volumeStep`.
4. **Dust protection**: If the calculated partial volume `< volumeMin`, the partial step is `SKIPPED (LOT_TOO_SMALL)`; if closing `stepped` would leave a remainder `< volumeMin`, it closes the full `followerOpenVol` (see `OPEN_QUESTIONS.md` #11).
5. **Bridge execution (16–19)**: Commands flow through `Outbox Relay` → bridge → `copy.exec.results` → `Exec Results` → `Socket Gateway`.

### Failure Handling
- **Leader close arrives before partial close finishes**: Per-account key `brokerId:login` on `copy.exec.commands.{platform}` serializes execution commands on the follower account so `PARTIAL CLOSE` executes before `FULL CLOSE`.
- **Modify rejected (market too close / invalid stops)**: Logged on `copyOrder` (`REJECTED`) and surfaced to the follower; original SL/TP remains intact on the broker server.

### Related Files / Modules
- `src/modules/copyEngine/`, `src/modules/execution/`, `apps/copy-engine/index.js`, `apps/exec-results/index.js`
- Collections: `leaderPositions`, `positions`, `positionLinks`, `copyOrders`, `symbols`, `outbox`
- `docs/flows/OPEN_QUESTIONS.md` (#11)
