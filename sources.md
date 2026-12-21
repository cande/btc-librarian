# Bitcoin Knowledge Sources & MCP Directory

A living, machine-readable index of open Bitcoin knowledge bases, transcripts, and MCP endpoints. **btc-librarian** acts as the switchboard—pointing your agent to the right specialized backend rather than duplicating their content.

---

## Technical Engines & Protocol Indexes
*Best for BIPs, BOLTs, commits, mailing lists, and deep protocol engineering.*

### Bitcoin Knowledge Base (BKB)
- **Site**: [bitcoinknowledge.dev](https://bitcoinknowledge.dev)
- **Repo**: [tnull/bitcoin-knowledge-base](https://github.com/tnull/bitcoin-knowledge-base)
- **Type**: Hosted REST/OpenAPI + local Rust MCP server (`bkb-mcp`)
- **Scope**: ~1.22M indexed technical documents (209 BIPs, ~196k commits, 422k+ GitHub comments, BitcoinTalk, Delving Bitcoin, mailing lists, IRC logs, Optech newsletters, and more)
- **Status**: Live hosted endpoint (200 OK on `/health`); codebase stable with low recent activity
- **Agent use**: Primary technical backbone for protocol history, BIP lookups, commit/PR cross-references, and developer discussions. Prefer this MCP or API first for protocol and code questions.

### Bitcoin Search
- **Site**: [bitcoinsearch.xyz](https://bitcoinsearch.xyz)
- **Repo**: [bitcoinsearch/bitcoinsearch-app](https://github.com/bitcoinsearch/bitcoinsearch-app) (org: [bitcoinsearch](https://github.com/bitcoinsearch))
- **Type**: Open-source search engine
- **Scope**: Bitcoin's technical ecosystem: documentation, mailing lists, and developer discussion
- **Status**: Live. The former ChatBTC interface (chat.bitcoinsearch.xyz) is offline and its repo `bitcoinsearch/chat-btc` was archived in 2026.
- **Agent use**: Secondary technical search corpus when Bitcoin Knowledge Base has no result.

---

## Podcast & Conference Transcripts
*Best for spoken commentary, historical talks, and guest insights.*

### Bitcoin Transcripts (Bryan Bishop et al.)
- **Primary**: [diyhpl.us/wiki/transcripts](https://diyhpl.us/wiki/transcripts/)
- **Also**: [btctranscripts.com](https://btctranscripts.com)
- **Type**: Open markdown repository (500–600+ talks)
- **Maintainer**: Bryan Bishop (kanzure) & community
- **Agent use**: Ingest or cite community-reviewed conference, meetup, and developer meeting transcripts. Strong for exact historical quotes.

### TFTC Podcast MCP
- **Site**: [tftc.io](https://tftc.io)
- **MCP**: https://mcp.tftc.io/mcp (search TFTC transcripts + related content; see tftc.io/ai)
- **Maintainer**: [@MartyBent](https://x.com/MartyBent)
- **Agent use**: Query TFTC transcripts and related material with citations and timestamps.

### Bitcoin Pod Search
- **Site**: [bitcoinpodsearch.com](https://www.bitcoinpodsearch.com)
- **Repo**: [matteopelleg/bitcoinpodsearch](https://github.com/matteopelleg/bitcoinpodsearch)
- **Type**: Podcast search engine (~30,000 episodes)
- **Maintainer**: [@matteopelleg](https://x.com/matteopelleg)
- **Agent use**: Cross-reference spoken discussions and guest appearances across the broader Bitcoin podcast ecosystem. Open source.

---

## Specialized Research & Domain Wikis
*Best for active proposals, post-quantum research, and mining infrastructure.*

### SHRINCS / signature proposal review
- **Site**: [shrincs.review](https://shrincs.review)
- **Type**: Agent-reviewed cryptographic proposal
- **Maintainer**: [@Rob1Ham](https://x.com/Rob1Ham)
- **Agent use**: Live example of agents reviewing cryptographic specs and filing structured findings.

### 256 Foundation / open mining stack
- **Site**: [256foundation.org](https://256foundation.org)
- **Type**: Open-source mining knowledge and project documentation
- **Maintainer**: 256 Foundation
- **Agent use**: Grounding answers on open-source mining hardware (Ember One), firmware (Mujina), control boards, pools (Hydrapool), and related ecosystem work.

### Post-quantum Bitcoin guides
- **NicolasDorier**: [NicolasDorier/bitcoin-ecc](https://github.com/NicolasDorier/bitcoin-ecc)
- **David Coen**: [theDavidCoen/bitcoin-pq-proposals](https://github.com/theDavidCoen/bitcoin-pq-proposals)
- **Type**: Curated GitHub research guides
- **Maintainers**: [@NicolasDorier](https://x.com/NicolasDorier) & [@theDavidCoen](https://x.com/theDavidCoen)
- **Agent use**: Canonical references for tracking quantum threats, signature proposals (SHRINCS, Tripwire, curve choices), and soft-fork discussion with primary-source links.

---

## Local Agent Wiki Tooling
*Tools to run your own personal librarian agent on top of these sources.*

### LLM Wiki
- **Repo**: [nvk/llm-wiki](https://github.com/nvk/llm-wiki)
- **Site**: [llm-wiki.net](https://llm-wiki.net)
- **Type**: Local AI wiki generator and agent skill
- **Maintainer**: [@nvk](https://x.com/nvk)
- **Agent use**: Spin up a local Markdown wiki maintained by your own agent, pulling from the endpoints and sources above. Git-friendly and Obsidian-compatible.

---

## Adding a source

Know a public Bitcoin MCP server, dataset, or knowledge repo missing from this list? Open a PR adding an entry with:

1. **Name & URL** (plus GitHub repo or MCP endpoint)
2. **Type & Scope** (what data it covers)
3. **Status** (what you opened or checked, and the result, e.g. "opened the site, `/health` returned 200")
4. **Agent use** (one sentence on when a librarian agent should query it)

Prefer linking the canonical location and any existing MCP or structured interface.

See [CONTRIBUTING.md](CONTRIBUTING.md#entry-template) for the full entry template and review checklist, or open an [Add a source](https://github.com/cande/btc-librarian/issues/new?template=add-source.yml) issue if you'd rather not write the PR yourself.