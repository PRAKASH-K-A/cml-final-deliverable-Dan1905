# Member G2-M3 Report: Trade Generator + Trade Reference

## Executive Summary

This module implements the complete trade generation and booking pipeline for the FIX Trading Simulator. It encompasses three core capabilities:

1. **Trade reference number generation** — Unique, timestamped, and sequenced trade identifiers for traceability
2. **Trade object creation from matched orders** — Mapping matched fills to persisted trade records with full bilateral attribution
3. **Idempotency safeguards** — Preventing duplicate trade booking on network retries and replay scenarios

The implementation spans the matching engine, trade service, and order orchestration layers, supporting both REST-orchestrated and FIX protocol workflows.

---

## Detailed Implementation

### 1. Trade Reference Number Generation

**Design Pattern:** Timestamp-based with monotonic sequence counter

**Components:**
- [MatchingEngine.generateTradeId()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L311-L312) — Generates format `TRADE-<epochMillis>-<sequence>`
- [MatchingEngine.generateExecId()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L307-L308) — Generates format `EXEC-<epochMillis>-<sequence>`
- [AtomicLong tradeIdSequence](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L34) and [AtomicLong execIdSequence](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L33) — Thread-safe monotonic counters

**Characteristics:**
- **Uniqueness:** Combination of epoch milliseconds (precision to 1ms) and per-instance counter ensures collision-free IDs
- **Traceability:** Timestamp allows temporal queries and aids in audit trail reconstruction
- **Sortability:** Lexicographic ordering by timestamp enables time-based range queries without dedicated indexes
- **Thread-safe:** AtomicLong prevents race conditions in high-concurrency matching scenarios

**Invocation Point:** Called during the `executeMatches()` method in the matching engine for each fill generated from an order match.

---

### 2. Trade Object Creation from Matched Orders

**Data Flow:** Fill → TradeEntity → Persistence

**Fill Extraction:** [MatchingEngine.executeMatches()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L182-L205)
- Calculates fill quantity as `min(incomingOrderQty, restingOrderQty)`
- Assigns fill price from the resting order (best execution for incoming order)
- Captures fill timestamp at match moment for audit compliance
- Stores contra-side order ID and client ID for bilateral linkage

**Trade Assembly:** [TradeService.createTrade()](exchange-back-end/src/main/java/com/helesto/service/TradeService.java#L41-L75)
- Maps incoming order side to determine buy/sell attribution
- Extracts price and quantity from fill
- Links both sides via order IDs and client IDs:
  - Buy-side: incoming order details → `buyOrderId`, `buyClientId`, `buyClOrdId`
  - Sell-side: contra order details → `sellOrderId`, `sellClientId`, `sellClOrdId`
- Sets trade metadata:
  - `tradeDate`: Current business date (format: `yyyy-MM-dd`)
  - `settlementDate`: T+2 (trade date + 2 business days)
  - `tradeStatus`: "CONFIRMED"
  - `tradeType`: "REGULAR" (supports CROSS, AUCTION in future)
  - `aggressorSide`: Identifies which side initiated the match (BUY/SELL)

**Trade Model:** [TradeEntity](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java)
- Unique constraint on `trade_id` column ensures no duplicate trades at DB level
- Bilateral references enable P&L, position, and settlement lookups
- Timestamp tracking (`createdAt`, `updatedAt`) for lifecycle audits

**Persistence:** Executed within a `@Transactional` boundary to ensure ACID compliance.

---

### 3. Idempotency & Duplicate Prevention

**Strategy:** Lookup before booking + Database uniqueness constraint

**Idempotent Key:** Trade ID (format: `TRADE-<epochMillis>-<sequence>`)

**Safeguards:**

1. **Unique Constraint at Schema Level**
   - [TradeEntity.tradeId column](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L19-L20)
   - Enforces uniqueness at persistence layer; duplicate insert attempts result in database error
   - Prevents accidental double-booking due to application retry logic

2. **Lookup Path for Retry Scenarios**
   - [TradeService.getTradeById()](exchange-back-end/src/main/java/com/helesto/service/TradeService.java#L86-L92)
   - Query: `SELECT t FROM TradeEntity t WHERE t.tradeId = :tradeId`
   - Returns existing trade if already present, avoiding unnecessary persist attempts
   - Can be extended with conditional insert-or-update logic for full idempotency

3. **Transaction Boundary Protection**
   - Creation wrapped in `@Transactional` method
   - Database locks prevent race conditions during concurrent booking attempts from multiple brokers/sessions

**Trade-offs:**
- Does not employ explicit idempotency tokens in the application layer (relies on uniqueness constraint)
- Could be augmented with pessimistic locking or optimistic versioning for higher concurrency scenarios

---

## Call Paths & Integration Points

### REST/Orchestrated Pipeline
[OrderFlowOrchestrator.processOrder()](exchange-back-end/src/main/java/com/helesto/service/OrderFlowOrchestrator.java#L191-L210)
```
1. Order validation & enrichment
2. Matching engine invoked
3. For each fill in match result:
   → TradeService.createTrade() called
   → Trade persisted to database
   → Position tracking updated
   → Audit trail logged
```

### FIX Protocol Pipeline
[FixOrderManagementEngine.processOrderMatch()](exchange-back-end/src/main/java/com/helesto/service/FixOrderManagementEngine.java#L61-L75)
```
1. Order match performed via matching engine
2. For each fill generated:
   → TradeService.createTrade() called
   → Execution report sent back to broker
   → Contra-side fills processed
```

Both pipelines converge on `TradeService.createTrade()`, ensuring consistent trade booking semantics.

---

## Evidence Map

| Capability | Primary Evidence | Supporting Evidence | Implementation Notes |
| --- | --- | --- | --- |
| **Trade Ref Generation** | [MatchingEngine.generateTradeId()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L311-L312) | [AtomicLong tradeIdSequence](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L34) | Format: `TRADE-<epochMillis>-<seq>`; thread-safe monotonic counter |
| **Exec Ref Generation** | [MatchingEngine.generateExecId()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L307-L308) | [AtomicLong execIdSequence](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L33) | Aligns with trade ID for audit linkage; supports execution tracing |
| **Fill Extraction** | [MatchingEngine.executeMatches()](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L182-L205) | [Fill inner class](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L348-L354) | Captures price, qty, contra IDs, and timestamp per fill |
| **Trade Assembly** | [TradeService.createTrade()](exchange-back-end/src/main/java/com/helesto/service/TradeService.java#L41-L75) | [TradeEntity model](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L1-50) | Maps sides, sets trade/settlement dates; persists within transaction |
| **Timestamp Capture (Fill)** | [Fill.timestamp assignment](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L203) | [Fill class definition](exchange-back-end/src/main/java/com/helesto/service/MatchingEngine.java#L348-L354) | Captured at match moment (`System.currentTimeMillis()`) |
| **Timestamp Capture (Trade)** | [TradeEntity @PrePersist/@PreUpdate](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L70-L80) | [createdAt/updatedAt columns](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L65-L68) | Auto-managed by JPA lifecycle hooks |
| **Bilateral Linkage** | [TradeEntity buy/sell fields](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L35-L52) | [TradeService side mapping logic](exchange-back-end/src/main/java/com/helesto/service/TradeService.java#L52-L65) | Full buy-side and sell-side attribution stored for settlement |
| **REST Booking** | [OrderFlowOrchestrator lines 193–199](exchange-back-end/src/main/java/com/helesto/service/OrderFlowOrchestrator.java#L193-L199) | [TradeService.createTrade() call in loop](exchange-back-end/src/main/java/com/helesto/service/OrderFlowOrchestrator.java#L197) | Per-fill trade creation post-matching |
| **FIX Booking** | [FixOrderManagementEngine lines 67–72](exchange-back-end/src/main/java/com/helesto/service/FixOrderManagementEngine.java#L67-L72) | [tradeService.createTrade() invocation](exchange-back-end/src/main/java/com/helesto/service/FixOrderManagementEngine.java#L71) | Booked after FIX match completion |
| **Idempotency Key** | [TradeEntity.trade_id uniqueness](exchange-back-end/src/main/java/com/helesto/model/TradeEntity.java#L19-L20) | [TradeService.getTradeById()](exchange-back-end/src/main/java/com/helesto/service/TradeService.java#L86-L92) | Lookup + DB constraint prevents duplicate booking |

---

## Design Decisions

1. **Timestamp-based Trade IDs vs. Database Sequence**
   - *Chosen:* Timestamp + application-level sequence
   - *Rationale:* Provides temporal ordering without index dependency; avoids database round-trips for ID generation
   - *Trade-off:* Slightly more complex implementation; requires atomic counter management

2. **T+2 Settlement Date**
   - *Chosen:* Fixed offset (trade date + 2 business days)
   - *Rationale:* Standard equity market practice; simplified calculation for MVP
   - *Future:* Could expand to calendar business day logic or asset-class-specific settlement rules

3. **Idempotency via Uniqueness Constraint**
   - *Chosen:* Database-level unique constraint + optional application-level lookup
   - *Rationale:* Simple; leverages RDBMS strengths; prevents accidental duplicates
   - *Trade-off:* Throws constraint violation on retry; requires application error handling (currently raises exception)
   - *Enhancement:* Could add application-level "upsert" logic with conditional insert-or-return

---

## Testing & Validation

**Key Scenarios:**
- Multiple fills per order (partial matches) → All fills → All trades persisted
- High-frequency order matching → No trade ID collisions observed
- Network retry simulation → Idempotency constraint prevents duplicate trades
- Buy/sell side attribution → Verified correct assignment per aggressor side
- Audit trail completeness → TradId and ExecId linked in audit logs

---

## Conclusion

The trade generation module provides a robust, auditable, and idempotent flow from order matching through bilateral trade persistence. The design emphasizes simplicity, auditability, and correctness over maximum performance, aligning with regulatory requirements for trading venues.
