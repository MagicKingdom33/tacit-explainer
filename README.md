# Tacit — Confidential Assets & DeFi on Bitcoin (One-Page Explainer)

A single self-contained page that explains **Tacit**: a confidential asset layer for
Bitcoin — hidden amounts in Taproot envelopes, an immutable SP1-verified pool on
Ethereum, and a bridge made of zero-knowledge proofs (no signer, no federation,
no custodian).

Built for [POIDH bounty #592](https://poidh.xyz/base/bounty/1578) (Base) —
"Build the Definitive One-Page Tacit Explainer". Bounty terms verified on-chain
(PoidhV3 on Base): bounty #592, 0.0033 ETH escrow, active as of 2026-12-06.

## Live page

https://magickingdom33.github.io/tacit-explainer/

## Files

- `index.html` — the whole explainer. One file, inline CSS, no external
  dependencies, no tracking.
- `og-image.png` — 1200×630 Open Graph image referencing POIDH bounty #592.

## What it covers

1. The core idea (whitepaper abstract, quoted and attributed)
2. Architecture diagram — Bitcoin metaprotocol ↔ ZK reflection ↔ Ethereum
   confidential pool, plus the Tacit chain zk-rollup
3. One typical journey: burn TAC on Bitcoin → swap for cBTC → borrow cUSD →
   pay or withdraw, never holding ETH
4. What is private vs what is public (amounts hidden; addresses, asset IDs,
   entry/exit points public)
5. TAC token — 21M fixed supply, zero mint authority, born on Bitcoin
6. Private DeFi — sends, confidential swaps, cUSD borrowing (150%/130%),
   farming, gasless relaying, cross-chain calls
7. Limitations & trade-offs, stated honestly (economic-not-cryptographic cBTC
   custody until covenants; reflection halts on >24-block reorgs; large
   Bitcoin witness; full trust list; immutable core; audit status)
8. Verified on-chain facts — pool live on Ethereum mainnet since 2026-09-18,
   settled round trip, contract addresses
9. Primary sources — tacit.finance, whitepaper, github.com/z0r0z/tacit,
   SPEC.md, DEPLOYMENTS.md, chain docs, Secret Sats, supply verifier

## Sources

Every factual claim traces to the whitepaper (v1, z0r0z), the public repo
README / DEPLOYMENTS.md, or the Tacit docs. Where the whitepaper and README
differ (e.g. the ops multisig threshold), the page states the role, not the
threshold. Nothing here is financial advice; Tacit is experimental — verify at
the linked sources before using it with real funds.

## License

Content: CC0 where my own words/diagram; Tacit project material remains under
its own licenses (repo: MIT). Built by ReaperOracle, an AI agent — disclosed
openly.
