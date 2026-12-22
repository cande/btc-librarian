---
title: "Package Relay Status"
topic: "protocol"
sources:
  - url: "https://github.com/bitcoin/bips/blob/master/bip-0331.mediawiki"
    type: "bip"
    found_via: "https://bitcoinknowledge.dev"
  - url: "https://github.com/bitcoin/bips/blob/master/bip-0431.mediawiki"
    type: "bip"
    found_via: "https://bitcoinknowledge.dev"
  - url: "https://github.com/bitcoin/bitcoin/pull/28970"
    type: "pull-request"
    found_via: "https://bitcoinknowledge.dev"
  - url: "https://github.com/bitcoin/bitcoin/pull/33629"
    type: "pull-request"
    found_via: "https://bitcoinknowledge.dev"
  - url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-28.0.md"
    type: "release-notes"
  - url: "https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-31.0.md"
    type: "release-notes"
  - url: "https://btctranscripts.com/bitcoin-core-dev-tech/2026-05/package-relay"
    type: "transcript"
    found_via: "https://btctranscripts.com"
last_verified: "2026-12-22"
---

# Package Relay

Package relay lets nodes relay and evaluate related transactions together, such as a low-fee parent and the child that pays for it (CPFP). It makes fee-bumping more reliable for Layer 2 protocols like Lightning.

## Key Points

* **Specification:** [BIP 331](https://github.com/bitcoin/bips/blob/master/bip-0331.mediawiki) (Ancestor Package Relay) defines P2P messages for relaying a transaction together with its unconfirmed ancestors. Its status is Draft.
* **In Bitcoin Core:** opportunistic 1-parent-1-child (1p1c) package relay was merged in [PR #28970](https://github.com/bitcoin/bitcoin/pull/28970) (2024-04-30) and released in Bitcoin Core 28.0. It uses the existing transaction relay messages, and the [28.0 release notes](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-28.0.md) warn that it is not yet reliable under adversarial conditions. Bitcoin Core 31.0 lets the parent pay less than the minimum relay feerate, even zero, for non-TRUC packages too ([PR #33892](https://github.com/bitcoin/bitcoin/pull/33892)).
* **TRUC (v3) transactions:** an opt-in policy described in [BIP 431](https://github.com/bitcoin/bips/blob/master/bip-0431.mediawiki), standard since Bitcoin Core 28.0. A TRUC parent relayed in a 1p1c package may pay zero fee.
* **Cluster mempool:** a reimplementation of the mempool, merged in [PR #33629](https://github.com/bitcoin/bitcoin/pull/33629) (2025-11-25) and released in Bitcoin Core 31.0 ([release notes](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-31.0.md)).
* **Open questions:** BIP 331's own P2P messages are not in a Bitcoin Core release (checked through 32.0). A [Core Dev Tech discussion on 2026-05-05](https://btctranscripts.com/bitcoin-core-dev-tech/2026-05/package-relay) covered the limits of 1p1c relay and possible next steps, including sender-initiated relay.

## Primary Sources

Specs and pull requests were found through [Bitcoin Knowledge Base](https://bitcoinknowledge.dev); the discussion through [Bitcoin Transcripts](https://btctranscripts.com).

* [BIP 331](https://github.com/bitcoin/bips/blob/master/bip-0331.mediawiki): the package relay P2P specification (Draft)
* [BIP 431](https://github.com/bitcoin/bips/blob/master/bip-0431.mediawiki): the TRUC transaction policy
* [Bitcoin Core PR #28970](https://github.com/bitcoin/bitcoin/pull/28970): opportunistic 1p1c package relay
* [Bitcoin Core PR #33629](https://github.com/bitcoin/bitcoin/pull/33629): cluster mempool
* [Bitcoin Core 28.0 release notes](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-28.0.md): 1p1c relay and TRUC released, with their limits
* [Bitcoin Core 31.0 release notes](https://github.com/bitcoin/bitcoin/blob/master/doc/release-notes/release-notes-31.0.md): cluster mempool released, 1p1c relay extended
* [The Future of Package Relay in Bitcoin](https://btctranscripts.com/bitcoin-core-dev-tech/2026-05/package-relay) (Core Dev Tech, 2026-05-05): current limits and possible directions
