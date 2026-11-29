# TandaBill — architecture overview

One page for a senior reviewer: what runs where, how money moves, and how we prove it. Deeper decisions live in the [ADR index](ADR-INDEX.md).

## System

```mermaid
graph TD
  WA[World App] -->|MinKit 2.0| APP[tanda-miniapp<br/>Next.js 15]
  VIS[Web visitors] --> SITE[tandabill.world<br/>static landing]
  APP -->|IdKit proof| WID[World ID]
  APP -->|writes via API key| IDX[Indexer<br/>services/bill_index.py]
  IDX -->|read-only eth_call| CH[(World Chain Sepolia 4801<br/>TandaBillV2 impl + factory)]
  NUDGE[Nudge engine<br/>default-off, consent-scoped] --> IDX
  NUDGE -->|pushes via| APP
  APP -->|fund: Permit2 → escrow| CH
  CI[CI: forge + vitest + e2e legs<br/>reproducible-build + Lighthouse] -.-> APP
  CI -.-> CH
  SWEEP[Nightly anonymous conformance sweep] -.->|public API only| CI
```

## Components

| Piece | Home | Role |
|---|---|---|
| `TandaBill.sol` / `TandaBillV2.sol` | [tanda](https://github.com/FluxNimbusAi/tanda) `contracts/` | Expense ledger + equal-share settlement escrow. Every payout is a **pull-claim**; unconfirmed escrow refunds on a ladder. |
| `FastTandaBillV2.sol` | tanda | Gas-cheap twin used in live loop-proofs; must stay behavior-parity with V2 (matrix-tested). |
| `TandaBillFactory.sol` | tanda | Deploys minimal proxies with the settlement impl baked in; `isBill()` oracle. |
| Indexer (`bill_index.py`) | tanda `services/` | Single-writer SQLite ledger mirroring chain events (BillCreated, settlements, seat grants, IdKit verifications). One writer, read APIs for the app. |
| Nudge engine (`nudge_engine.py`) | tanda `services/` | Off-chain settlement reminders: six triggers, hard frequency caps, consent-only recipients, kill-switch default-off, never holds the push API key. |
| Mini-app | [tanda-miniapp](https://github.com/FluxNimbusAi/tanda-miniapp) | Auth (next-auth + MiniKit wallet), seat verify, bill create/fund/confirm/settle/claim, explorer, proofs pages. All contract-call encoding lives in one hooks layer (`src/lib/world/hooks.ts`); components render state, never a parallel encoder. |
| Landing site | [tandabill-website](https://github.com/FluxNimbusAi/tandabill-website) | Zero-JS static page + one server-side edge function. Copy carries only what is true today. |
| Provenance gate | [provenance-gate](https://github.com/FluxNimbusAi/provenance-gate) | Trailer-schema lint (commit-msg hook) + anonymous nightly public-record conformance sweep. |

## Money flow (one bill)

1. **Seat** — a human passes World ID (IdKit) verification; the app records the grant via the indexer after the backend re-verifies the proof's `signal_hash`.
2. **Create** — owner opens a bill on-chain (factory → proxy), members are invited seat-wallets.
3. **Fund** — a single **Permit2** signature approves exactly the owed amount; the contract pulls USDC into escrow (`fundEscrowFromPermit2`). No infinite approvals.
4. **Confirm** — both sides of each expense confirm within the window.
5. **Settle** — settlement computes equal shares; each payout is an independent **pull-claim** mask bit. One unpaid share cannot block the circle.
6. **Refund** — if a leg never completes, the escrow returns to its funder on the ladder; claims survive settlement (`postRefund` arms tested).

Invariant: **value conservation** — money entering escrow can only ever exit to a designated claimant or back to the funder; fuzzed across the twin pair.

## Verification plane

- **CI per push**: Foundry matrix (mainnet-fork goldens + mutation arms), vitest golden suite, an e2e lifecycle leg driving the shipped client modules with only the two external lanes stubbed, reproducible-build diff vs on-chain bytecode, Lighthouse budget on the landing page.
- **Chain evidence**: 41-assertion contract-loop proof runs, committed as transcripts + rendered GIF frames beside a human-readable provenance doc.
- **Public-record conformance**: an anonymous nightly sweep checks every home-turf repo from the public API alone — trailers present, no scratch residue, no repo silently going dark.
- **Independence**: execution node and verification node are different machines with different models; nothing merges on a single agent's word.

## Security posture

- No secrets in any repo (CI-enforced); key material loads from an operator vault or env only, and never prints.
- Deploy/funding actions are owner-gated: harnesses refuse to send below funding thresholds.
- Signer rotation events are documented as ADRs with census evidence.
- Nudge engine is default-disabled and holds no API key.

## Deferred (deliberately)

- **Mainnet** — package exists ([ADR-0014](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0014-mainnet-deploy-package-20261127.md)); execution awaits external review + owner funding.
- **Fees** — fee-free MVP until priced from real ticket data.
- **ROTA/ROSCA rotating pots** — deferred until collateral + compliance mechanics are designed.
