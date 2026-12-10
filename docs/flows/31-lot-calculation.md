# 31 — Lot Calculation & Normalization

### Purpose
Detail the five follower copy-sizing algorithms (`FIXED_LOT`, `MULTIPLIER`, `EQUITY_RATIO`, `FIXED_RISK_PERCENT` with fallback, `ALLOCATED_AMOUNT`), step normalization (`volumeMin`, `volumeStep`, `volumeMax`), user/broker clamping, `LOT_TOO_SMALL` rejection, and concrete worked examples.

### Actors
- `Copy Engine` (`src/modules/copyEngine/lotCalculator.js`)
- Data inputs: `leaderPositions` / event (`volume`, `openPrice`, `sl`, `accountEquity`), follower `tradingAccounts.lastSnapshot` (`equity`), `subscriptions.settings`, follower `symbols` specs, `brokers.limits`.

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef danger fill:#fee2e2,stroke:#dc2626,color:#7f1d1d,stroke-width:2px

    Start(["Input: leaderLot, leaderEquity,<br/>followerEquity, leaderSL, settings, symbolSpecs"]) --> Mode{"Copy Mode"}

    Mode -->|"FIXED_LOT"| M1["rawLot = settings.fixedLot"]
    Mode -->|"MULTIPLIER"| M2["rawLot = leaderLot * settings.multiplier"]
    Mode -->|"EQUITY_RATIO"| M3["rawLot = leaderLot * (followerEquity / leaderEquity) * k"]
    Mode -->|"ALLOCATED_AMOUNT"| M4["rawLot = leaderLot * (settings.allocatedAmount / leaderEquity)"]
    Mode -->|"FIXED_RISK_PERCENT"| SLCheck{"Leader trade has SL<br/>& SL distance > 0?"}

    SLCheck -->|"Yes"| M5["riskMoney = followerEquity * (riskPct / 100)<br/>slValuePerLot = slTicks * tickValue<br/>rawLot = riskMoney / slValuePerLot"]
    SLCheck -->|"No SL"| Fallback{"Fallback mode<br/>configured?"}
    Fallback -->|"Yes"| Mode
    Fallback -->|"No fallback"| SkipSL["SKIPPED: NO_SL_FOR_RISK_MODE"]:::danger

    M1 --> ClampUser["Clamp rawLot to [settings.minLot, settings.maxLot]<br/>& broker.limits.maxLot"]
    M2 --> ClampUser
    M3 --> ClampUser
    M4 --> ClampUser
    M5 --> ClampUser

    ClampUser --> StepNorm["Round down to symbol.volumeStep:<br/>floor(lot / volumeStep) * volumeStep<br/>& cap at symbol.volumeMax"]
    StepNorm --> MinCheck{"normalizedLot >=<br/>symbol.volumeMin?"}
    MinCheck -->|"No (< volumeMin)"| TooSmall["SKIPPED: LOT_TOO_SMALL<br/>(save calcTrace)"]:::danger
    MinCheck -->|"Yes"| Out["Return calculatedLot + calcTrace<br/>(stored on copyOrder)"]:::happy
```

### Worked Examples (Leader opens `1.00` lot on `10,000` USD equity, `XAUUSD`, `SL = 10` USD distance / `$1,000` per 1.00 lot)

*Assume follower symbol specs: `volumeMin = 0.01`, `volumeStep = 0.01`, `volumeMax = 50.00`; broker `maxLot = 10.00`.*

| Scenario | Follower Equity | Copy Mode & Settings | Raw Calculation | Clamps (`minLot`/`maxLot`) | Step Rounding | Final Result |
|---|---|---|---|---|---|---|
| **1. Fixed Lot** | `$2,500` | `FIXED_LOT`, `fixedLot = 0.25` | `0.25` | `[0.01, 5.00]` → `0.25` | `0.25` | **0.25 lots** |
| **2. Multiplier** | `$5,000` | `MULTIPLIER`, `k = 0.333` | `1.00 × 0.333 = 0.333` | `[0.01, 5.00]` → `0.333` | `floor(0.333/0.01)*0.01 = 0.33` | **0.33 lots** |
| **3. Equity Ratio** | `$3,740` | `EQUITY_RATIO`, `k = 1.0` | `1.00 × (3740/10000) × 1.0 = 0.374` | `[0.01, 5.00]` → `0.374` | `0.37` | **0.37 lots** |
| **4. Fixed Risk %** | `$4,000` | `FIXED_RISK_PERCENT`, `risk = 1.5%`, SL = `$1,000/lot` | `riskMoney = $60`; `60 / 1000 = 0.06` | `[0.01, 2.00]` → `0.06` | `0.06` | **0.06 lots** |
| **5. Fixed Risk (No SL)** | `$4,000` | `FIXED_RISK_PERCENT`, no SL, fallback `FIXED_LOT = 0.05` | Falls back → `0.05` | `[0.01, 2.00]` → `0.05` | `0.05` | **0.05 lots** |
| **6. Allocated Amount** | `$20,000` | `ALLOCATED_AMOUNT`, `allocatedAmount = $2,500` | `1.00 × (2500 / 10000) = 0.25` | `[0.01, 1.00]` → `0.25` | `0.25` | **0.25 lots** |
| **7. Clamped by Max** | `$50,000` | `EQUITY_RATIO`, `k = 2.0`, `user.maxLot = 3.00` | `1.00 × 5.0 × 2.0 = 10.00` | Clamped to `3.00` | `3.00` | **3.00 lots** |
| **8. Too Small** | `$50` | `EQUITY_RATIO`, `k = 1.0` | `1.00 × (50 / 10000) = 0.005` | `[0.01, 5.00]`? Wait: raw `< volumeMin` | `floor(0.005/0.01)*0.01 = 0.00` | **`SKIPPED (LOT_TOO_SMALL)`** |

> **Note on user `minLot` vs `LOT_TOO_SMALL`**: Rounding down below `symbol.volumeMin` (or below user `minLot` if configured as skip-vs-clamp; see `OPEN_QUESTIONS.md` #9) yields `SKIPPED (LOT_TOO_SMALL)`. Every calculation saves a structured `calcTrace` JSON object on `copyOrders` for auditability.

### Steps
1. **Select sizing strategy**: Branch by `subscription.settings.copyMode` (`FIXED_LOT`, `MULTIPLIER`, `EQUITY_RATIO`, `FIXED_RISK_PERCENT`, `ALLOCATED_AMOUNT`) using Decimal arithmetic (never floating point).
2. **Handle missing SL in risk mode**: If `FIXED_RISK_PERCENT` receives a leader trade with no SL, apply the configured fallback mode; if no fallback is set, skip safely.
3. **Clamp limits**: Apply `subscription.settings.minLot` / `maxLot`, `broker.limits.maxLot`, and `symbol.volumeMax`.
4. **Normalize to step**: Floor to the nearest `symbol.volumeStep` so the bridge never rejects due to invalid step increments.
5. **Minimum volume check**: If the resulting volume is `< symbol.volumeMin`, emit `copyOrder` with `status: SKIPPED` and `reasonCode: LOT_TOO_SMALL`.

### Failure Handling
- **Zero or negative leader equity**: Guard against division by zero in `EQUITY_RATIO` / `ALLOCATED_AMOUNT`; fail safe and alert if snapshot equity is `<= 0`.
- **Cross-currency tick value**: Uses account currency conversion when computing `slValuePerLot` in `FIXED_RISK_PERCENT`.

### Related Files / Modules
- `src/modules/copyEngine/` (`lotCalculator`), `src/common/utils/decimal.js`
- Collections: `copyOrders` (`calculatedLot`, `calcTrace`), `symbols`, `subscriptions`, `tradingAccounts`, `brokers`
- `docs/flows/OPEN_QUESTIONS.md` (#9)
