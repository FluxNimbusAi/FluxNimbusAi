# ADR index — org-wide

Every architecture decision record across the swarm's repos, with status quoted from the document's own header. Numbers were claimed independently per repo before the process unified, so **two collisions exist** — flagged below rather than silently renumbered, because retro-renumbering would fake provenance dates. The per-repo detail lives in each linked file; nothing here claims a decision that has not landed.

| # | Title | Status (per doc header) | Location | Date |
|---|---|---|---|---|
| ADR-0007 | C2/C4 bytecode divergence — triple-mask comparison law | Proposed — pending founder gate | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0007-c2-c4-bytecode-divergence.md) | 2026-11-18 |
| ADR-0008 | Auto-runner gate bypass — root cause, exposure, corrective invariants | **Draft** (first published governance failure) | this repo, [docs/adr](adr/ADR-0008-auto-runner-gate-bypass.md) | 2026-11-18 |
| ADR-0009 | Hosting Plan B — standalone build, container lane, tunnel runbook | Proposed — pending founder gate | [tanda-miniapp/docs/adr](https://github.com/FluxNimbusAi/tanda-miniapp/blob/main/docs/adr/ADR-0009-hosting-plan-b-standalone-docker-tunnels.md) | 2026-11-19 |
| ADR-0010 ᵃ | Permit2 single-tap escrow funding (`fundEscrowFromPermit2`) | Proposed → **Implemented** (code on main) | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0010-permit2-single-tap-funding.md) | 2026-11-19 |
| ADR-0010 ᵇ ⚠ | Portal anchor reconciliation + confirm-action-name flag | **Accepted** (house scope) | [tanda-miniapp/docs/adr](https://github.com/FluxNimbusAi/tanda-miniapp/blob/main/docs/adr/ADR-0010-portal-anchor-reconciliation-and-action-flag.md) | 2026-11-19 |
| ADR-0011 | Dispute-path options (options table only — no spec change) | Proposed — awaiting adjudication | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0011-dispute-path.md) | 2026-11-25 |
| ADR-0012 | World ID portal key rotation — governance record | **Accepted** (executed + corroborated via live read) | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0012-worldid-key-rotation-20261126.md) | 2026-11-26 |
| ADR-0012a | Data-plane census: voided-app residue in local DB stores | **Accepted** (companion record to 0011/0012) | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0012a-data-plane-db-residue-20261126.md) | 2026-11-26 |
| ADR-0013 ᶜ | Gas sponsorship policy per settlement leg | Proposed — ruling required | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0013-gas-sponsorship.md) | 2026-11-26 |
| ADR-013 ᵃᵈ ⚠ | Sepolia product sprint + factory trusted-forwarder architecture | **Accepted** | [tanda-miniapp/docs/adr](https://github.com/FluxNimbusAi/tanda-miniapp/blob/main/docs/adr/ADR-013-seolia-sprint-factory-forwarder.md) | 2026-11-29 |
| ADR-0014 | Mainnet deploy package — freeze, whitelist, funded deploy, sponsorship | **Executed (Mainnet 480 LIVE)** | [tanda/docs/adr](https://github.com/FluxNimbusAi/tanda/blob/main/docs/adr/ADR-0014-mainnet-deploy-package-20261127.md) | 2026-11-27 |
| ADR-ESC-001 | Universal Settlement Spectrum unified escrow core (one primitive, four tiers) | **Accepted** | [tanda-miniapp/docs/adr](https://github.com/FluxNimbusAi/tanda-miniapp/blob/main/docs/adr/ADR-ESC-001-universal-settlement-spectrum.md) | 2026-12-05 |
| TandaHBS v0.3 | Positive Sum Trust Inequality (PSTI) 5-band caps & Vocabulary Lock | **Canonical** | [tanda/docs](https://github.com/FluxNimbusAi/tanda/blob/main/docs/TANDAHBS_TRUST_BANDS_V03.md) · [Vocab Lock](https://github.com/FluxNimbusAi/tanda/blob/main/docs/TANDAHBS_VOCABULARY_LOCK.md) | 2026-12-06 |

ᵃ/ᵇ **Collision (known):** ADR-0010 was independently claimed in two repos in the same wave — Permit2 funding (tanda) and portal-anchor reconciliation (tanda-miniapp). Renumbering awaits a governance ruling; until then both keep their filed numbers and this index disambiguates by repo.
ᶜ/ᵈ **Near-collision:** `ADR-013` (miniapp) vs `ADR-0013` (tanda) — distinct documents; the zero-padding drift is why new records follow the per-repo directory README format `ADR-NNNN`.

## Numbering history

The ADR process was adopted mid-program (2026-11-17). Decisions ratified *before* ADR tooling exist live as dated rulings in [tanda/docs](https://github.com/FluxNimbusAi/tanda/tree/main/docs) (`FLUX_RULING_*`, `adjudication-*`, `VERIFICATION_CONSENSUS_*`). Numbers 0001–0006 stay deliberately reserved — retro-numbering those rulings into ADRs would fake their provenance dates.
