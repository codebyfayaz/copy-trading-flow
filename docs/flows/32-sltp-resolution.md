# 32 — SL/TP Resolution & Native vs Virtual Stops

### Purpose
Explain how `Copy Engine` resolves Stop Loss and Take Profit prices for each follower order across `FOLLOW_LEADER`, `OWN`, `BOTH` (tighter of the two), and `NONE`, converts units (pips, price distance, money amount, % of equity), handles cross-broker digit differences, and decides between native bridge SL/TP vs virtual stops in `Market Guard`.

### Actors
- `Copy Engine` (`src/modules/copyEngine/`)
- `MT5 Bridge` / `Ark Bridge` (executes native SL/TP on order)
- `Market Guard` (`apps/market-guard`, enforces virtual SL/TP and subscription-level stops)

```mermaid
flowchart TD
    classDef happy fill:#d1fae5,stroke:#059669,color:#064e3b,stroke-width:2px
    classDef warn fill:#ffedd5,stroke:#ea580c,color:#7c2d12,stroke-width:2px
    classDef neutral fill:#e2e8f0,stroke:#475569,color:#0f172a,stroke-width:2px

    Start(["SL/TP Resolution<br/>(entryPrice, side, lot, symbolSpecs, leaderSL/TP, ownSettings)"]) --> Src{"slTpSource"}

    Src -->|"NONE"| None["nativeSL = null, nativeTP = null<br/>(no copy-level SL/TP)"]:::neutral
    Src -->|"FOLLOW_LEADER"| FL["Convert leader SL/TP to follower<br/>symbol digits (and invert if REVERSE)"]
    Src -->|"OWN"| Own["Convert user Own SL/TP units:<br/>pips / priceDist / money / % equity -> price"]
    Src -->|"BOTH"| Both["Compute BOTH:<br/>leaderPrice & ownPrice"]

    Both --> TightSL["Pick tighter SL<br/>(BUY: max(slA, slB); SELL: min(slA, slB))"]
    Both --> TightTP["Pick tighter TP<br/>(BUY: min(tpA, tpB); SELL: max(tpA, tpB))"]

    FL --> NativeCheck
    Own --> NativeCheck
    TightSL --> NativeCheck
    TightTP --> NativeCheck

    NativeCheck{"Platform supports native SL/TP<br/>AND stop distance >= broker stopsLevel?"}
    NativeCheck -->|"Yes"| Native["Set sl, tp directly on<br/>copy.exec.commands.{platform}<br/>(server-side protection)"]:::happy
    NativeCheck -->|"No (platform limit or<br/>equity/% virtual stop)"| Virtual["Set order sl/tp = null (or fallback)<br/>Register virtual SL/TP on position<br/>for Market Guard monitoring"]:::warn
```

### Unit Conversion Rules (`OWN` and `BOTH`)

| Unit Type | Formula to Price Offset (`delta`) | Resulting Price (`BUY` / `SELL`) |
|---|---|---|
| `PIPS` | `pips × pipSize` (derived from `symbol.digits`, e.g. `10 × tickSize` for 5-digit FX) | `BUY`: `SL = entry - delta`, `TP = entry + delta`; `SELL`: reversed |
| `PRICE_DISTANCE` | `distance` rounded to `symbol.tickSize` | `BUY`: `SL = entry - delta`, `TP = entry + delta`; `SELL`: reversed |
| `MONEY_AMOUNT` | `ticks = money / (lot × tickValue)`; `delta = ticks × tickSize` | Applied from expected entry price using account currency conversion |
| `PERCENT_EQUITY` | `money = followerEquity × (pct / 100)`; convert as `MONEY_AMOUNT` | Applied from expected entry price |

### Steps
1. **Determine source**: Inspect `subscription.settings.slTpSource` (`FOLLOW_LEADER`, `OWN`, `BOTH`, `NONE`).
2. **Leader normalization**: For `FOLLOW_LEADER` or `BOTH`, map the leader's SL/TP price to the follower symbol's `digits` and `tickSize` (handling suffix differences or `REVERSE` copy direction where SL and TP invert).
3. **Own unit conversion**: Convert `OWN` pips, price distance, money, or % equity into concrete price levels using `contractSize`, `tickSize`, `tickValue`, calculated `lot`, and account currency.
4. **Tighter selection (`BOTH`)**: For `BUY`, choose `max(leaderSL, ownSL)` (closer to entry) and `min(leaderTP, ownTP)`; for `SELL`, choose `min(leaderSL, ownSL)` and `max(leaderTP, ownTP)`.
5. **Native vs virtual placement**: Place native SL/TP on the bridge execution command whenever the platform supports it so protection survives platform downtime. Where native SL/TP cannot be represented (or for subscription-level equity stop / daily loss / TP target), register virtual stops monitored continuously by `Market Guard`.

### Failure Handling
- **Stop too close to market (broker `stopsLevel`)**: If native placement fails or violates minimum stop distance, either clamp/reject per symbol rules or fall back to virtual stop in `Market Guard`.
- **Entry slippage shift**: Once `Exec Results` receives the actual fill `price`, `OWN` distance/money/% stops can be anchored or adjusted if configured, and virtual stop thresholds update immediately.

### Related Files / Modules
- `src/modules/copyEngine/` (`slTpResolver`, unit converters for FX, metals, indices)
- `src/modules/marketGuard/`, `apps/market-guard/index.js`
- Collections: `subscriptions`, `symbols`, `copyOrders`, `positions`
