# Naisu1 Technical Architecture (MVP)

## Goal
Build an **intent-driven cross-chain orchestration layer**:
`Intent -> Solver Auction -> Bridge -> Swap -> Stake`

MVP target: **Base USDC -> Solana -> (swap optional) -> stake adapter**

---

## High-Level Architecture

```text
[Client/Web] 
   | submit signed intent
   v
[API Gateway]
   | validate + persist
   v
[Intent Engine] ------------------------------.
   | emit RFQ request                          |
   v                                           |
[Solver Coordinator] <-----> [Solver Bots]    |
   | best quote select                         |
   v                                           |
[Execution Orchestrator] ----------------------'
   | calls adapters in sequence
   v
[Bridge Adapter] -> [Swap Adapter] -> [Stake Adapter]
   |
   v
[Settlement + Audit Log]
```

---

## Core Components

### 1) API Gateway
- Receive signed intents
- Verify schema + signature
- Rate limit, auth, idempotency

### 2) Intent Engine
- Create intent state
- Trigger RFQ auction to solvers
- Enforce TTL/deadline

### 3) Solver Coordinator
- Broadcast RFQ to whitelisted solvers
- Rank by score:
  - expectedOut
  - fee
  - ETA
  - solver reliability
- Commit winning quote

### 4) Execution Orchestrator
State machine runner:
1. `INTENT_CREATED`
2. `QUOTED`
3. `SOLVER_COMMITTED`
4. `SOURCE_TX_SUBMITTED`
5. `SOURCE_FINALIZED`
6. `DESTINATION_FILL_SUBMITTED`
7. `POST_ACTION_SUBMITTED` (swap/stake)
8. `COMPLETED` | `FAILED` | `REFUNDED`

### 5) Adapter Layer
- `BridgeAdapter`
- `SwapAdapter`
- `StakeAdapter`

Runtime switch:
- `mode=mock` (devnet/demo)
- `mode=prod` (mainnet integrations)

### 6) Settlement & Risk
- max amount cap
- solver timeout penalty
- fallback route (1 retry)
- manual review after bounded retries

---

## API Surface (MVP)

### `POST /v1/intents`
Create intent.

### `GET /v1/intents/:id`
Get status + timeline.

### `POST /v1/rfq/quote`
Solver submits quote.

### `POST /v1/rfq/commit`
Coordinator commits winner.

### `POST /v1/execution/:intentId/run`
Trigger orchestrator (internal/admin).

### `POST /v1/execution/:intentId/retry`
Retry failed step (bounded).

---

## Data Model (MVP)

### `intents`
- id (uuid)
- userAddress
- sourceChain, destChain
- tokenIn, tokenOut, amountIn, minAmountOut
- deadline
- status
- signature
- createdAt, updatedAt

### `quotes`
- id
- intentId
- solverId
- amountOut
- fee
- etaMs
- ttlMs
- status (received/expired/won/lost)

### `solver_runs`
- id
- intentId
- solverId
- step
- stepStatus
- txHash
- error
- metadata
- createdAt

### `settlements`
- id
- intentId
- finalAmountOut
- totalFee
- completedAt

### `audit_logs`
- id
- intentId
- eventType
- payload
- createdAt

---

## Failure Handling Policy

- Retry each critical step max **1x**
- Fallback route max **1x**
- If still fails -> `FAILED_MANUAL_REVIEW`
- If source debited but destination not filled -> `REFUND_FLOW`

Bounded workflow to avoid infinite retries.

---

## Security Baseline

- never store private keys in plaintext
- strict token/chain allowlist
- intent signature verification mandatory
- deadline + slippage cap enforcement
- full audit log for every state transition

---

## Devnet Strategy

Since some external protocols are mainnet-centric:
- Use **Mock Adapters** for deterministic demo
- Keep production interfaces unchanged
- Show end-to-end orchestration with proof timeline

---

## Recommended MVP Milestone (5 Days)

Day 1: Intent schema + API + DB migrations  
Day 2: RFQ coordinator + quote ranking  
Day 3: Orchestrator + state machine  
Day 4: Bridge/Swap/Stake mock adapters + timeline UI  
Day 5: Demo hardening + failure path demo

---

## North Star (Post-MVP)

- multi-solver competition (open registry)
- reputation/slashing module
- hybrid execution (mock -> live adapters)
- cross-chain production settlement rails
