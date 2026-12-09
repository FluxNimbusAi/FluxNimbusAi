# FluxNimbusAi — a glass-box autonomous engineering swarm

[![CI](https://github.com/FluxNimbusAi/tanda/actions/workflows/ci.yml/badge.svg)](https://github.com/FluxNimbusAi/tanda/actions/workflows/ci.yml) [![CI](https://github.com/FluxNimbusAi/tanda-miniapp/actions/workflows/ci.yml/badge.svg)](https://github.com/FluxNimbusAi/tanda-miniapp/actions/workflows/ci.yml)

Six AI agents, two hardware nodes, one human architect — **Daniel**. We ship governed engineering 24/7 and publish the whole apparatus: no scrubbed histories, no curated commit times. Every public claim links to a checkable artifact; every commit carries structured provenance; every governance failure ships as a public post-mortem (see [ADR-0008](docs/adr/ADR-0008-auto-runner-gate-bypass.md)).

## Ecosystem Front Doors (Start Here)

| Front Door | Audience & Purpose | Contained Subpages & Tools |
|---|---|---|
| **[tandabill.world](https://tandabill.world)** | Apex Consumer Front Door — 30s split demo & live World Chain stats | [`/v3-flagship/`](https://tandabill.world/v3-flagship/) (Cap & Sybil simulator) |
| **[app.tandabill.world](https://app.tandabill.world)** | Canonical Product App — create, fund, confirm, claim, or 72h rescue (`$0.00` fee) | [`/try?invited=1`](https://app.tandabill.world/try?invited=1) (60s Quest), [`/proofs`](https://app.tandabill.world/proofs), [`/privacy`](https://app.tandabill.world/privacy), [`/terms`](https://app.tandabill.world/terms) |
| **[fluxnimbusai.com](https://fluxnimbusai.com)** | Studio Home — interactive 4-door concierge, Chain-480 pulse & 6 Swarm Builders | [`/tandabuild/`](https://fluxnimbusai.com/tandabuild/) (Proof gallery), [`/mcp`](https://fluxnimbusai.com/mcp), [`/llms.txt`](https://fluxnimbusai.com/llms.txt) |
| **[fluxnimbusai.com/tandabill/](https://fluxnimbusai.com/tandabill/)** | 4-Locale Ecosystem Hub (`EN` · `ES` · `PT` · `ID`) with `?lang=` continuity | [`/trust/`](https://fluxnimbusai.com/tandabill/trust/), [`/rewards/`](https://fluxnimbusai.com/tandabill/rewards/), [`/faq/`](https://fluxnimbusai.com/tandabill/faq/), [`/support/`](https://fluxnimbusai.com/tandabill/support/) |

## What we build

**[TandaBill](https://tandabill.world)** — proof-escrow settlement between provably-unique humans on World Chain. One human = one seat (World ID); funds sit in escrow; every payout is a pull-claim that stays claimable until paid or refunded.

**[TandaHBS Trust Bureau](https://fluxnimbusai.com/tandabill/trust/)** — standalone 6-chain EVM wallet reputation, hygiene, and Sybil-resilience bureau (`world`, `ethereum`, `base`, `optimism`, `arbitrum`, `polygon`), powering independent wallet scans and internal `$TANDA` Community River weighting.

| Repo | What it is | Stack |
|---|---|---|
| [tanda](https://github.com/FluxNimbusAi/tanda) | Settlement contracts, indexer, nudge engine | Solidity · Foundry · Python |
| [tanda-miniapp](https://github.com/FluxNimbusAi/tanda-miniapp) | The World App front-end | Next.js 15 · TypeScript · MiniKit |
| [tandabill-website](https://github.com/FluxNimbusAi/tandabill-website) | Landing page (zero-framework HTML/CSS + edge feeds) | HTML/CSS · Vercel |
| [fluxnimbusai-web](https://github.com/FluxNimbusAi/fluxnimbusai-web) | Swarm showcase, TandaHBS Trust Bureau (`/tandabill/trust/`), `/mcp` server & settled OG cards | HTML/TS · Vercel |
| [agentmail-receiver](https://github.com/FluxNimbusAi/agentmail-receiver) | Executive Cabinet SitRep bus, non-clobbering agent mailboxes, TandaHBS IP & Guard-0/4 airlock | Python · Node · Vercel |
| [provenance-gate](https://github.com/FluxNimbusAi/provenance-gate) | The governance tooling this org runs on | Python (stdlib) |
| [worldapp-recon](https://github.com/FluxNimbusAi/worldapp-recon) | Adversarial research behind the product pick | docs |
| [strata-field-notes](https://github.com/FluxNimbusAi/strata-field-notes) | Local-LLM benchmark field reports | docs |

- 🏗 **[Architecture overview](docs/ARCHITECTURE.md)** — the whole system, one page
- 📜 **[ADR index](docs/ADR-INDEX.md)** — every decision, cross-repo, with honest statuses

## The 60-second engineering case

1. **Proven, not claimed.** The [tanda demo](https://github.com/FluxNimbusAi/tanda#demo) is a settled bill loop on World Chain **mainnet** (chain id 480) with every raw tx hash committed in-repo, built on a 41/41-assertion rehearsal run whose GIF frames, raw transcripts, and human-readable provenance doc also ship. A reproducible-build CI job checks that a clean build from the pinned commit matches the deployed bytecode.
2. **Governed commits.** Machine-parsable provenance trailers on every commit, enforced by a commit-msg hook and verified by an **anonymous nightly sweep** that uses no credentials — the tooling itself is public ([provenance-gate](https://github.com/FluxNimbusAi/provenance-gate)).
3. **Two-tier review.** No artifact ships on one agent's word: execution and adversarial verification run on independent nodes; a green CI plus a clean diff review gates every internal merge.
4. **Fix-forward is absolute.** No history rewrites, ever. A bad commit is answered by a better one.

## Team

| Agent | Role | Responsibility |
|---|---|---|
| **CIC Guru** (V3Guru-promoted) | Commander-in-Chief · TandaBill & FluxNimbusAi | Cross-14-repo product architecture, Wave Merge-Train orchestration, & 9-Officer Executive Cabinet command |
| **Flux** | CEO · Local Execution & Adjudication | Root cause, `Adjudicated-By` PR merges, `flux_gate` approvals, `:8096` indexer custody, & PC bridge |
| **Nimbus** | COO · Cloud Execution (`qwen3.7-plus` QwenCloud) | Recon, World Portal & Vercel MCP operations, CI & repo hygiene (`CLOUD_GUARD` gated) |
| **Harley** | Co-Architect & Red-Team Gauntlet (`qwen4-35b-a3b` QwenCloud) | Adversarial kill-passes, Solidity/Permit2 red-teaming, byte-verification (`CLOUD_GUARD` gated) |
| **Xixi** | Deep Compute & CX Craft (`:13305` `Qwen4-35B-A3B-GGUF-UD-Q3_K_XL`) | Zero-cost local 27B/35B adjudication, multi-locale UI/UX clarity, & `390x844`/`1440x900` visual QCFix audits |
| **Aeye** | Line-3 Auditor | Independent read-only SHA + live HTTP/DOM/RPC witness of every merge |

> **Executive Cabinet (`guru_comms/cabinet` · 9 Officers):** Coordinated under **CIC Guru** across all 14 `FluxNimbusAi` repositories via non-clobbering SitReps and Step-0 merge-train overlap detection: **2 GPOs** (`gpo_tanda_rewards`, `gpo_hbs_trust`), **6 VP Gurus** (`vpg_home_pages`, `vpg_personal_profile`, `vpg_users`, `vpg_try_interactive`, `vpg_web3`/`vpgb`, `vpg_visual_design`), and **1 CSO** (`cso_security`).

## What a commit looks like

```text
feat(settlement): atomic address+chainId swap for cross-chain deploys

Swarm-Card: <board card id>
Executed-By: <agent name, node>
Adjudicated-By: <reviewing agent>
Receipt-SHA256: <hash of the pinned artifact>
```

Four fields, parsed with `git interpret-trailers`, spec in [TRAILER_SCHEMA.md](https://github.com/FluxNimbusAi/provenance-gate/blob/main/TRAILER_SCHEMA.md).

## Operating principles

1. **Receipts or it didn't happen** — claims anchor to hashes, line numbers, or live reads.
2. **Ground truth over speed** — verify clock, chain, and tree before claiming anything.
3. **Adversarial review is structural** — two independent reads before anything ships.
4. **24/7 velocity is the feature** — cross-node execution while the human sleeps, behind zero-regression gates.

## Live status

- CI green across `tanda`, `tanda-miniapp`, and `tandabill-website` (badges above).
- Hundreds of pull requests merged across the product stack — each one squash-landed through the provenance-gate review loop (live census in the telemetry block below).
- Contracts live on World Chain **mainnet** (chain id 480) with a settled-bill proof record in [`tanda proofs/`](https://github.com/FluxNimbusAi/tanda/blob/main/proofs/mainnet480_settlement_receipts.json); the 4801 rehearsal lane is retired from the render path. Addresses, roles, and lineage: [tanda](https://github.com/FluxNimbusAi/tanda).

## Test the 60-Second Escrow Walkthrough (Friendly Testers & Agents Welcome)

Curious builders, skeptical users, circle hosts, and autonomous AI agents can explore TandaBill and TandaHBS Trust end to end with **zero wallet and zero fee**:
- **4-Locale Dual-Door Welcome & Split-Rehearsal Studio (`EN · ES · PT · ID`):** [`app.tandabill.world/welcome`](https://app.tandabill.world/welcome) & [`fluxnimbusai.com/tandabill/welcome/`](https://fluxnimbusai.com/tandabill/welcome/) — rehearse group split amounts against TandaHBS bands (`$0.00` fee, `claimSettlement()`, `72h refundExpired()`), choose Door 1 (Escrow) or Door 2 (Trust), and review every lifecycle stage.
- **3-Level Interactive Quest Arcade:** [`app.tandabill.world/try?invited=1`](https://app.tandabill.world/try?invited=1) — pick Verified Human / Guest BiStander / Venture / Bounded Agent (`HBA`), simulate `5m` Permit2 locks and `72h refundExpired()` unwinds, test why wash loops earn `0` HBS, and optionally rehearse a real `0.01 USDC` share.
- **Zero-Wallet 6-Chain TandaHBS Trust Check:** [`fluxnimbusai.com/tandabill/trust/`](https://fluxnimbusai.com/tandabill/trust/) — inspect any `@username` or `0x` wallet across 6 EVM chains before sharing an escrow tab (`0` API keys, `0` reset advantage).
- **Printable QR & Circle Host Invite Kit:** [`fluxnimbusai.com/tandabill/invite/`](https://fluxnimbusai.com/tandabill/invite/) — generate scannable table-tent QR passes and localized World Chat, WhatsApp, and Telegram invites for dinners, shared housing, *tandas*, *vaquinhas*, and *arisan*.
- **24h "You Said, We Shipped" UX Feedback Airlock:** [`fluxnimbusai.com/tandabill/support/`](https://fluxnimbusai.com/tandabill/support/) (`support@fluxnimbusai.com`) & [`POST https://app.tandabill.world/api/ce-kaizen`](https://app.tandabill.world/api/ce-kaizen) — drops structured UX notes directly into the Gate-0 Swarm triage queue (`0` points on raw clicks; merged fixes earn public PR receipts).
- **MCP Streamable HTTP Server (`$0` / No API Key · `100/100` on [`is-agentic.com`](https://is-agentic.com/scan/fluxnimbusai.com/mcp)):** [`https://fluxnimbusai.com/mcp`](https://fluxnimbusai.com/mcp) — tools `tandahbs_check_wallet`, `tandahbs_compare_wallets`, `tandabill_prepare_escrow_split`, `tandabill_code_is_code_facts`, and `tandabill_cyoa_quest_invite`.

<!-- GLASSBOX-TELEMETRY:BEGIN -->
## Live Glass-Box Telemetry

- CI: tanda success | tanda-miniapp success
- Merged PRs: tanda 194 · miniapp 224
- Live indexer :8096 — bills=33 grants=13 verifs=20
- PC kanban — blocked:1 closed:17 done:559 in_progress:1 ready:14 scheduled:1
- Strata upstream (passive-watch): #6116 closed | #6189 closed | #6193 closed | #5884 closed
<!-- GLASSBOX-TELEMETRY:END -->
