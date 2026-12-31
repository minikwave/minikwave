# Seunghyun "Minik" Kim

**Founder & CEO, Blockwave Labs · Seoul**
**6+ years founder-led BD and software engineering**

**AI · Finance · Cryptography · Stablecoin settlement infrastructure**

I work across these four areas with one thread: open, deterministic verification of payment and agent evidence — is it real, is it for this order, and may the agent continue?

---

## Four areas I work in

| Area | What I build | Public work |
| :--- | :--- | :--- |
| **AI** | Deterministic verification for AI agents — checking the evidence behind a payment or tool call before the agent acts | [verification-core](https://github.com/minikwave/verification-core) · [receipt-lab](https://github.com/minikwave/receipt-lab) · [agentshop-verify](https://github.com/minikwave/agentshop-verify) · [softagent-examples](https://github.com/minikwave/softagent-examples) · [softagent-report-recovery](https://github.com/minikwave/softagent-report-recovery) · [softaccess-demo](https://github.com/minikwave/softaccess-demo) |
| **Finance** | Payment reconciliation and settlement accounting — payout-close conformance, refund-to-payout tracing, payout evidence | [stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance) · [softledger-mcp](https://github.com/minikwave/softledger-mcp) · [nxtn-receipts](https://github.com/minikwave/nxtn-receipts) · [quote-to-payout](https://github.com/minikwave/quote-to-payout) |
| **Cryptography** | Applied cryptography and open standards — signed receipts, delegated authority, evidence binding | [ucan-receipt-loop](https://github.com/minikwave/ucan-receipt-loop) · [draft ERC (#30939)](https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939) · IETF WIMSE · Bitcoin BIPs |
| **Stablecoin settlement infrastructure** | Settlement receipt verification and payment evidence — read-only USDC checks for x402 (Base) and Arc (ERC-20 + EIP-7708 emitter pairing), offline verification primitives for agent payments, and a PayChain Testnet receipt adapter | [softledger-verify](https://github.com/minikwave/softledger-verify) · [paychain-receipt-adapter](https://github.com/minikwave/paychain-receipt-adapter) · [x402-evidence-check](https://github.com/minikwave/x402-evidence-check) · [arc-evidence-check](https://github.com/minikwave/arc-evidence-check) · [stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance) |

## Pinned repositories

| Repository | Area | What it is | In the repository |
| :--- | :--- | :--- | :--- |
| **[verification-core](https://github.com/minikwave/verification-core)** | AI | Deterministic tool-result verification for AI agents | v0.2.0 · 104 pinned evaluations (52 scenarios × 2 policies) · MIT |
| **[stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance)** | Finance · Settlement | Payout-close rules, synthetic cases with known answers, and a runner that checks an implementation | 47/47 conformance cases · Apache-2.0 |
| **[arc-evidence-check](https://github.com/minikwave/arc-evidence-check)** | Cryptography · Settlement | Read-only USDC receipt verifier for Arc (ERC-20 + EIP-7708 emitters, five-state model) | v0.1.0 · 75/75 tests · two live Arc testnet lookups `VERIFIED` · MIT |
| **[x402-evidence-check](https://github.com/minikwave/x402-evidence-check)** | Settlement | Independent on-chain settlement verification for x402 payments on Base USDC | v0.1.0 · MIT |
| **[agentshop-verify](https://github.com/minikwave/agentshop-verify)** | AI | Open agentic storefront that verifies payment evidence before it releases an order | 39 tests · MIT |
| **[ucan-receipt-loop](https://github.com/minikwave/ucan-receipt-loop)** | Cryptography | UCAN receipt evidence binding — EIP-712 varsig codec (secp256k1 delegations and invocations, WebAuthn P-256), proof-chain verifier and policy evaluation; receipt verifier not yet built | v0.2.1 · 158/158 tests · MIT |

Status labels above are taken from each repository's README (December 2026). Each README states its own scope and limits.

## SoftLedger open core (Apache-2.0)

Three layers: SoftAgent holds and recovers a paid action, SoftLedger decides with offline verdicts, and PayChain v2 carries the receipt envelope (`x402 · MPP · A2A · UCP`).

| Repository | Layer | What it is | In the repository |
| :--- | :--- | :--- | :--- |
| **[softledger-verify](https://github.com/minikwave/softledger-verify)** | SoftLedger · verification core | Offline, dependency-free verdicts for agent payments — x402 settlement reference and payTo readiness, MPP recipient binding, WIMSE attempt receipts and receiver verdict, W3C NOT_EVALUABLE authority order, CFRG ML-DSA context, block snapshot, settlement-asset guard, cross-chain receipt | v0.3.0 tag · handoff profile merged (PR #2, v0.4.0-draft) · 141 tests, 140 pass, 1 skipped · Apache-2.0 |
| **[paychain-receipt-adapter](https://github.com/minikwave/paychain-receipt-adapter)** | PayChain v2 · receipt adapter | Independent reference adapter for PayChain Testnet (`eip155:42472`) — maps ERC-20 transfer observations to `CrossChainReceiptV1` legs and delegates every verdict to `@softledgers/verify` | v0.2.0 · 52 tests, 51 pass, 1 skipped · Apache-2.0 |
| **[softagent-examples](https://github.com/minikwave/softagent-examples)** | SoftAgent · examples | Standalone examples of the hold → recover → verify pattern; no SoftAgent or SoftPay dependency and no network | Apache-2.0 |
| **[softagent-report-recovery](https://github.com/minikwave/softagent-report-recovery)** | SoftAgent · example | Recover a synthetic paid report across workers from the existing receipt and report instead of buying again; Archil sandbox adapter | Apache-2.0 |
| **[softaccess-demo](https://github.com/minikwave/softaccess-demo)** | SoftAccess · browser demo | Review studio over five synthetic review cases; no accounts, servers or network calls ([live demo](https://minikwave.github.io/softaccess-demo/)) | Apache-2.0 |

## Standards & open-source contributions (December 2026)

| Venue | Work | My part |
| :--- | :--- | :--- |
| **x402 Protocol** | [PR #4870](https://github.com/x402-foundation/x402/pull/4870) — `docs(schemes): correct per-network payment flow support` | Authored, merged (23 Dec 2026) |
| **Paradigm iron-proxy** | [PR #364](https://github.com/paradigmxyz/iron-proxy/pull/364) — `feat(tls): make the MITM leaf certificate key algorithm configurable` | Authored, merged (30 Dec 2026) |
| **x402 Protocol** | [#4891](https://github.com/x402-foundation/x402/issues/4891) — `SettleResponse.transaction` semantics · wg-identity [#69](https://github.com/x402-foundation/wg-identity/issues/69) — two-sided settlement evidence | Comment |
| **ChainAgnostic varsig** | [#27](https://github.com/ChainAgnostic/varsig/issues/27) — EIP-712 typed data for varsig and the inclusive `exp` time bound | Comment; adopted in `ucan-receipt-loop` v0.2.0–v0.2.1 |
| **MPP specs** | [PR #451](https://github.com/tempoxyz/mpp-specs/pull/451) — what an expected recipient means for an automated client | Review comment |
| **WIMSE delegation interop profile** | [PR #30](https://github.com/webMethodMan/wimse-delegation-interop-profile/pull/30) — `field_bindings` KAT fixtures and stdlib verifier | Authored, open |
| **Ethereum Magicians (ERCs)** | [Draft ERC-XXXX: Verifiable Abstention and Evidence Binding](https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939) (#30939) | Authored; consumer-profile co-author discussion with the ThoughtProof authors |
| **IETF WIMSE** | WGLC reply on `draft-ietf-wimse-arch-09` ([archive](https://mailarchive.ietf.org/arch/msg/wimse/QBmJaTJqnDJRXFI3y2ePZffYa6E/)) · EAGF-05 thread ([archive](https://mailarchive.ietf.org/arch/msg/wimse/My7thVRVwF59heqaiIpH8Vk6EEo/)) | Reply |
| **Bitcoin BIPs** | [PR #2435](https://github.com/bitcoin/bips/pull/2435) — BIP Draft: Scoped Authorization Delegation for P2MR · [PR #2430](https://github.com/bitcoin/bips/pull/2430) — bip360: harden p2mr.py structure checks | Review comments and an independent replay |
| **OWASP AI Exchange** | [PR #347](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/347) — task-conformance testing for consequential agent actions | Review comment |
| **OpenSSF AI/ML Security** | [#61](https://github.com/ossf/ai-ml-security/issues/61) — shared test vectors for checking agent actions against delegated authority | Comment |

**External pull requests, December 2026 (as of 31 Dec):** 40 opened — 2 merged, 37 open across 29 repositories. Selected open pull requests: [rust-bitcoin #7496](https://github.com/rust-bitcoin/rust-bitcoin/pull/7496) · [go-ethereum #36572](https://github.com/ethereum/go-ethereum/pull/36572) · [alloy #4716](https://github.com/alloy-rs/alloy/pull/4716) · [a16z/jolt #2672](https://github.com/a16z/jolt/pull/2672) · [hummingbot/gateway #792](https://github.com/hummingbot/gateway/pull/792) · [hummingbot #8699](https://github.com/hummingbot/hummingbot/pull/8699) · [nautilus_trader #6067](https://github.com/nautechsystems/nautilus_trader/pull/6067) · [flashbots/rbuilder #943](https://github.com/flashbots/rbuilder/pull/943) · [#944](https://github.com/flashbots/rbuilder/pull/944) · [flashbots/attested-tls #122](https://github.com/flashbots/attested-tls/pull/122) · [#123](https://github.com/flashbots/attested-tls/pull/123) · [fedimint #9776](https://github.com/fedimint/fedimint/pull/9776) · [stripe/ai #665](https://github.com/stripe/ai/pull/665) · [cloudflare/forge #265](https://github.com/cloudflare/forge/pull/265) · [AP2 #432](https://github.com/google-agentic-commerce/AP2/pull/432) · [#433](https://github.com/google-agentic-commerce/AP2/pull/433) · [a2a-x402 #267](https://github.com/google-agentic-commerce/a2a-x402/pull/267) · [electric-capital/open-dev-data #3286](https://github.com/electric-capital/open-dev-data/pull/3286).

## Research

| Paper | DOI | Code |
| :--- | :--- | :--- |
| Read the Contract First: The Interest Term Behind Funding Gaps Between Perpetual Venues (Zenodo, 2026) | [10.5281/zenodo.25596594](https://doi.org/10.5281/zenodo.25596594) | [wave-research-funding-gaps](https://github.com/minikwave/wave-research-funding-gaps) |
| Read the Contract First — 90-Day Forward Test Plan (Underway; Archival Registration) (OSF, 2026) | [10.17605/OSF.IO/KQXYC](https://doi.org/10.17605/OSF.IO/KQXYC) | — |

## Stack

`Rust` · `Python` · `TypeScript` · `Node.js` · `SQL`

## Links

[Website](https://www.blockwavelabs.io) · [LinkedIn](https://www.linkedin.com/in/minik-kim-175353310) · [ORCID](https://orcid.org/0009-0009-7364-1048) · [Email](mailto:contact@blockwavelabs.io)
