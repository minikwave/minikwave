# Seunghyun "Minik" Kim

**Founder & CEO, Blockwave Labs · Seoul**
**6+ years founder-led BD and software engineering**

**AI · Finance · Cryptography · Stablecoin settlement infrastructure**

I work across these four areas with one thread: open, deterministic verification of payment and agent evidence — is it real, is it for this order, and may the agent continue?

---

## Four areas I work in

| Area | What I build | Public work |
| :--- | :--- | :--- |
| **AI** | Deterministic verification for AI agents — checking the evidence behind a payment or tool call before the agent acts | [verification-core](https://github.com/minikwave/verification-core) · [receipt-lab](https://github.com/minikwave/receipt-lab) · [agentshop-verify](https://github.com/minikwave/agentshop-verify) |
| **Finance** | Payment reconciliation and settlement accounting — payout-close conformance, refund-to-payout tracing, payout evidence | [stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance) · [softledger-mcp](https://github.com/minikwave/softledger-mcp) · [nxtn-receipts](https://github.com/minikwave/nxtn-receipts) · [quote-to-payout](https://github.com/minikwave/quote-to-payout) |
| **Cryptography** | Applied cryptography and open standards — signed receipts, delegated authority, evidence binding | [ucan-receipt-loop](https://github.com/minikwave/ucan-receipt-loop) · [draft ERC (#30939)](https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939) · IETF WIMSE · Bitcoin BIPs |
| **Stablecoin settlement infrastructure** | Read-only USDC settlement receipt verification for x402 (Base) and Arc (ERC-20 + EIP-7708 emitter pairing) | [x402-evidence-check](https://github.com/minikwave/x402-evidence-check) · [arc-evidence-check](https://github.com/minikwave/arc-evidence-check) · [stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance) |

## Pinned repositories

| Repository | Area | What it is | In the repository |
| :--- | :--- | :--- | :--- |
| **[verification-core](https://github.com/minikwave/verification-core)** | AI | Deterministic tool-result verification for AI agents | v0.2.0 · 104 pinned evaluations (52 scenarios × 2 policies) · MIT |
| **[stablecoin-settlement-conformance](https://github.com/minikwave/stablecoin-settlement-conformance)** | Finance · Settlement | Payout-close rules, synthetic cases with known answers, and a runner that checks an implementation | 47/47 conformance cases · Apache-2.0 |
| **[arc-evidence-check](https://github.com/minikwave/arc-evidence-check)** | Cryptography · Settlement | Read-only USDC receipt verifier for Arc (ERC-20 + EIP-7708 emitters, five-state model) | v0.1.0 · 75/75 tests · two live Arc testnet lookups `VERIFIED` · MIT |
| **[x402-evidence-check](https://github.com/minikwave/x402-evidence-check)** | Settlement | Independent on-chain settlement verification for x402 payments on Base USDC | v0.1.0 · MIT |
| **[agentshop-verify](https://github.com/minikwave/agentshop-verify)** | AI | Open agentic storefront that verifies payment evidence before it releases an order | 39 tests · MIT |
| **[ucan-receipt-loop](https://github.com/minikwave/ucan-receipt-loop)** | Cryptography | Spec-first scaffold (draft v0) for UCAN receipt evidence binding; EIP-712 varsig and WebAuthn (P-256) in scope | draft v0 · no implementation yet · MIT |

Status labels above are taken from each repository's README (December 2026). Each README states its own scope and limits.

## Standards & open-source contributions (December 2026)

| Venue | Work | My part |
| :--- | :--- | :--- |
| **x402 Protocol** | [PR #4870](https://github.com/x402-foundation/x402/pull/4870) — `docs(schemes): correct per-network payment flow support` | Authored, merged (23 Dec 2026) |
| **x402 Protocol** | [#4891](https://github.com/x402-foundation/x402/issues/4891) — `SettleResponse.transaction` semantics · wg-identity [#69](https://github.com/x402-foundation/wg-identity/issues/69) — two-sided settlement evidence | Comment |
| **Ethereum Magicians (ERCs)** | [Draft ERC-XXXX: Verifiable Abstention and Evidence Binding](https://ethereum-magicians.org/t/draft-erc-xxxx-verifiable-abstention-and-evidence-binding-feedback-and-co-authors-welcome/30939) (#30939) | Authored; consumer-profile co-author discussion with the ThoughtProof authors |
| **IETF WIMSE** | WGLC reply on `draft-ietf-wimse-arch-09` ([archive](https://mailarchive.ietf.org/arch/msg/wimse/QBmJaTJqnDJRXFI3y2ePZffYa6E/)) · EAGF-05 thread ([archive](https://mailarchive.ietf.org/arch/msg/wimse/My7thVRVwF59heqaiIpH8Vk6EEo/)) | Reply |
| **Bitcoin BIPs** | [PR #2435](https://github.com/bitcoin/bips/pull/2435) — BIP Draft: Scoped Authorization Delegation for P2MR · [PR #2430](https://github.com/bitcoin/bips/pull/2430) — bip360: harden p2mr.py structure checks | Review comments and an independent replay |
| **OWASP AI Exchange** | [PR #347](https://github.com/OWASP/www-project-ai-security-and-privacy-guide/pull/347) — task-conformance testing for consequential agent actions | Review comment |
| **OpenSSF AI/ML Security** | [#61](https://github.com/ossf/ai-ml-security/issues/61) — shared test vectors for checking agent actions against delegated authority | Comment |

## Research

| Paper | DOI | Code |
| :--- | :--- | :--- |
| Read the Contract First: The Interest Term Behind Funding Gaps Between Perpetual Venues (Zenodo, 2026) | [10.5281/zenodo.25596594](https://doi.org/10.5281/zenodo.25596594) | [wave-research-funding-gaps](https://github.com/minikwave/wave-research-funding-gaps) |
| Read the Contract First — 90-Day Forward Test Plan (Underway; Archival Registration) (OSF, 2026) | [10.17605/OSF.IO/KQXYC](https://doi.org/10.17605/OSF.IO/KQXYC) | — |

## Stack

`Rust` · `Python` · `TypeScript` · `Node.js` · `SQL`

## Links

[Website](https://www.blockwavelabs.io) · [LinkedIn](https://www.linkedin.com/in/minik-kim-175353310) · [ORCID](https://orcid.org/0009-0009-7364-1048) · [Email](mailto:contact@blockwavelabs.io)
