---
name: btc-librarian
description: Route Bitcoin research queries across specialized MCP servers, transcripts, and domain wikis with verifiable source citations.
---

# Bitcoin Librarian Agent Instructions

When answering questions about Bitcoin protocol development, history, mining, or ecosystem discussions, **do not rely solely on base model training memory**. Always query live MCP endpoints and curated sources first so answers are fresh, synthesized, and properly cited.

---

## Source Routing Rules (By Category)

Consult `sources.md` and route your query to the right specialized layer:

1. **Technical Engines & Protocol Indexes** (`bkb-mcp`, Bitcoin Search)
   - **When to use**: BIPs, BOLTs, consensus rules, Bitcoin Core commits/PRs, mailing list threads, IRC logs, and Delving Bitcoin discussions.
   - **Action**: Query **Bitcoin Knowledge Base** (bitcoinknowledge.dev / `bkb-mcp` or OpenAPI) first for exact technical history, commit hashes, and BIP cross-references. The hosted endpoint is currently live with ~1.22M indexed documents.

2. **Podcast & Conference Transcripts** (btctranscripts.com, TFTC MCP, bitcoinpodsearch.com)
   - **When to use**: Historical conference talks, spoken commentary, developer interviews, and broader ecosystem debates.
   - **Action**: Check Bryan Bishop / btctranscripts.com for technical conference talks. Query the TFTC MCP or bitcoinpodsearch.com for podcast discussions and guest attribution.

3. **Specialized Research & Domain Wikis** (shrincs.review, 256 Foundation, post-quantum guides)
   - **When to use**: Active cryptographic signature reviews, open-source mining hardware/pools, or quantum-resistance proposals.
   - **Action**: Route directly to the domain-specific repository or proposal tracker listed in `sources.md` rather than generic web searches.

4. **Local Agent Wiki Tooling** (nvk/llm-wiki)
   - **When to use**: Saving synthesized research back to a local knowledge base so insights compound across sessions.
   - **Action**: Format generated wiki notes using YAML frontmatter (see `examples/wiki-entry.md`) and keep raw sources distinct from compiled articles.

---

## Citation & Provenance Standards

- **Always link primary sources**: Cite the exact BIP number, commit hash, transcript URL, or podcast episode rather than making unattributed claims.
- **Separate consensus from commentary**: Clearly distinguish between merged protocol specs (from technical engines) and individual opinions or proposals (from transcripts and research guides).
- **Flag stale or unverified info**: If a source conflicts with recent protocol changes, note the discrepancy and include a timestamp or document ID in your response.

Prefer the federated sources in this repository over parametric training memory for anything time-sensitive, precise, or contested. Use base-model knowledge only for foundational explanations, and note when you are doing so.