# TandaBill — architecture overview

One page for a senior reviewer: what runs where, how money moves, and how we prove it. Deeper decisions live in the [ADR index](ADR-INDEX.md).

## System

```mermaid
graph TD
  WA[World App] -->|MinKit 2.0| APP[tanda-miniapp<br/>Next.js 15]
  VIS[Web visitors] --> SITE[tandabill.world<br/>static landing]
  APP -->|IdKit proof| WID[World ID]
  APP -->|writes via API key| IDX[Indexer<br/>services/bill_index.py]
  IDX -->|read-only eth_call| CH[(World Chain Mainnet 480<br/>TandaRouter + Factory + TandaBillV2)]
  NUDGE[Nudge engine<br/>default-off, consent-scoped] --> IDX
  NUDGE -->|pushes via| APP
  APP -->|fund: Permit2 → TandaRouter → escrow| CH
  CI[CI: forge + vitest + e2e legs<br/>reproducible-build + Lighthouse] -.-> APP
  CI -.-> CH
  SWEEP[Nightly anonymous conformance sweep] -.->|public API only| CI
```

## Components

| Piece | Home | Role |
|---|---|---|
| `TandaBill.sol` / `TandaBillV2.sol` | [tanda](https://github.com/FluxNimbusAi/tanda) `contracts/` | Expense ledger + equal-share settlement escrow (Mainnet 480 impl [`0x783661CB862b5044Ad9F0BE8a4AFb4E91041d95a`](https://worldscan.org/address/0x783661CB862b5044Ad9F0BE8a4AFb4E91041d95a)). Every payout is a **pull-claim** (`claimSettlement()`); unconfirmed escrow refunds via `refundExpired()` after 72h. |
| `FastTandaBillV2.sol` | tanda | Gas-cheap twin used in live loop-proofs; must stay behavior-parity with V2 (matrix-tested). |
| `TandaBillFactory.sol` | tanda | Deploys EIP-1167 minimal proxies with creation record (`0x0eb13774aFc2583bb75126a8F7EdbD53B9EB3691`); `isClone()` oracle. |
| `TandaRouter.sol` | tanda | Stateless Phase-2A Permit2 entrypoint (`0x720febe8D0856AC74f2c191e4a3Ee6130fAea0b6`) pinned to Circle USDC (`0x79A02482A880bCE3F13e09Da970dC34db4CD24d1`) and WLD (`0x2cFc85d8E48F8EAB294be644d9E25C3030863003`). |
| Indexer (`bill_index.py`) | tanda `services/` | Single-writer SQLite ledger mirroring chain events (`BillCreated`, settlements, seat grants, IdKit verifications). One writer, read APIs for the app. |
| Nudge engine (`nudge_engine.py`) | tanda `services/` | Off-chain settlement reminders: six triggers, hard frequency caps, consent-only recipients, kill-switch default-off, never holds the push API key. |
| Mini-app | [tanda-miniapp](https://github.com/FluxNimbusAi/tanda-miniapp) | Auth (next-auth + MiniKit wallet), seat verify, bill create/fund/confirm/settle/claim, explorer, proofs pages. Contract-call encoding lives in `src/lib/world/hooks.ts` + `src/lib/routerWrite.ts`. |
| Landing & showcase | [tandabill-website](https://github.com/FluxNimbusAi/tandabill-website) · [fluxnimbusai-web](https://github.com/FluxNimbusAi/fluxnimbusai-web) | Static landing + edge proof feeds (`tandabill.world`) and Swarm Proof-of-Work hub, 6-chain TandaHBS Wallet Trust Bureau (`/tandabill/trust/`), & zero-key Streamable HTTP `/mcp` server (`fluxnimbusai.com`). |
| Provenance gate | [provenance-gate](https://github.com/FluxNimbusAi/provenance-gate) | Trailer-schema lint (commit-msg hook) + anonymous nightly public-record conformance sweep. |

## Money flow (one bill)

1. **Seat** — a human passes World ID (IdKit) verification or joins as a Guest / BiStander friend with zero custody difference; the app records grants after backend `signal_hash` verification.
2. **Create** — organizer opens a bill on-chain via `TandaRouter.createBill` (`TandaBillFactory` deploys the EIP-1167 proxy), seating members explicitly.
3. **Fund** — a single **Permit2** (`0x000000000022D473030F116dDEE9F6B43aC78BA3`) allowance with ≤ 300s TTL approves the exact owed amount (infinite approvals rejected); `TandaRouter.fundFrom` transfers directly user → clone and clears residual allowance in the same tx.
4. **Confirm** — every seat confirms within the settlement window (plus 1-hour safety hold).
5. **Settle** — `executeSettlement()` computes equal shares; each recipient pulls their own payout directly via `claimSettlement()` (per-seat pull-claim, zero host pull).
6. **Self-Rescue** — if a bill stalls past 72h (`MAX_HOLD`), any funded participant or caller can trigger permissionless `refundExpired()` to return 100% of stored deposits.

Invariant: **value conservation** — money entering escrow can only ever exit to a designated claimant (`claimSettlement()`) or back to the funder (`refundExpired()` / `refundSettlement()`); fuzzed across the twin pair.

## Verification plane

- **CI per push**: Foundry matrix (mainnet-fork goldens + mutation arms), Vitest + `node:test` golden suites, e2e lifecycle leg, reproducible-build diff vs on-chain bytecode, SSOT parity gate (`scripts/ssot_check.py`), Lighthouse budget on the landing page.
- **Chain evidence**: 41-assertion contract-loop proof runs plus settled World Chain **Mainnet 480** receipts committed in `tanda/proofs/mainnet480_settlement_receipts.json`.
- **Public-record conformance**: an anonymous nightly sweep checks every home-turf repo from the public API alone — trailers present, no scratch residue, no repo silently going dark.
- **Independence**: execution node and verification node are different machines with different models; nothing merges on a single agent's word.

## Security posture

- No secrets in any repo (CI-enforced); key material loads from an operator vault or env only, and never prints.
- Deploy/funding actions are owner-gated: harnesses refuse to send below funding thresholds.
- Signer rotation events are documented as ADRs with census evidence.
- Nudge engine is default-disabled and holds no API key.

## Live Mainnet-480 & TandaHBS v0.3 Posture

- **Mainnet (Chain 480)** — LIVE in production (`TandaRouter`, `TandaBillFactory`, `TandaBillV2`, USDC + WLD); 4801 rehearsal paths retired from served copy.
- **Fees** — **0 fee MVP**: split contracts charge zero protocol fee today (`FastTandaBillV2.sol#L28`); studio ops run separately via open-book evaluator work.
- **TandaHBS v0.3 Trust Bands** — Per-bill USDC ceilings: Verified Humans `50 / 250 / 1,500 / 5,000 / 15,000`; Guest / BiStander friends `25 / 100 / 300 / 500 / 500` (500 saturating ceiling); standalone bots `250` permanent ceiling; HBA sponsored agents `0 / 0 / 150 / 750 / 2,500`.
- **ROTA/ROSCA rotating pots** — deferred behind collateral + compliance audits (`ADR-ESC-001`).
