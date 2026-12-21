---
title: "Package Relay Status"
topic: "protocol"
sources:
  - url: "https://bitcoinknowledge.dev"
    type: "technical-index"
  - url: "https://btctranscripts.com"
    type: "transcript"
last_verified: "2026-12-18"
---

# Package Relay

Package relay allows nodes to transmit and evaluate groups of related transactions together (such as a parent transaction and its CPFP child), addressing fee-bumping limitations for Layer 2 protocols like Lightning.

## Key Points

* **Specification:** Core design is defined in **BIP-331** (Ancestor Package Relay) and related mempool policy proposals.
* **Implementation:** Incremental pieces—such as 1-parent-1-child (1p1c) opportunistic package relay—have been reviewed and merged across Bitcoin Core PRs.
* **Open Discussions:** Ongoing work covers v3 (TRUC) transaction policies, cluster mempool interactions, and broader multi-package relay.

## Primary Sources

* **BIP-331 & Core PR History:** Indexed via [Bitcoin Knowledge Base](https://bitcoinknowledge.dev)
* **Developer Talks & EdgeDev++ Sessions:** Searchable on [Bitcoin Transcripts](https://btctranscripts.com)