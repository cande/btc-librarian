# Bitcoin Knowledge Sources & MCP Directory

An index of open Bitcoin knowledge bases, transcript archives, and MCP endpoints. **btc-librarian** is the switchboard: it points your agent to the right specialized source instead of copying its content. Every entry follows the [entry template](CONTRIBUTING.md#entry-template), so agents and scripts can read it line by line.

---

## Technical Engines & Protocol Indexes
*For BIPs, BOLTs, commits, mailing lists, and deep protocol engineering.*

### Bitcoin Knowledge Base (BKB)
- **Site**: [bitcoinknowledge.dev](https://bitcoinknowledge.dev)
- **Repo**: [tnull/bitcoin-knowledge-base](https://github.com/tnull/bitcoin-knowledge-base)
- **OpenAPI**: https://bitcoinknowledge.dev/openapi.json
- **Type**: Hosted REST API with an OpenAPI spec, plus a local MCP server (`bkb-mcp`, over stdio)
- **Scope**: ~1.22M documents as of 2026-12-22: BIPs, BOLTs, bLIPs, LUDs, and Cashu NUTs; issues, PRs, reviews, and commits from Bitcoin and Lightning projects on GitHub and Forgejo; the bitcoin-dev and lightning-dev mailing lists; IRC logs; Delving Bitcoin; BitcoinTalk technical boards; Optech newsletters
- **Maintainer**: [@tnull](https://github.com/tnull)
- **Status**: Live (checked 2026-12-22): 200 OK on `/health` and `/openapi.json`
- **Agent use**: Look up a BIP, BOLT, or other spec by number, find the commits and PRs behind a change, or trace a concept through mailing lists, IRC, and forums.

### Bitcoin Search
- **Site**: [bitcoinsearch.xyz](https://bitcoinsearch.xyz)
- **Repo**: [bitcoinsearch/bitcoinsearch-app](https://github.com/bitcoinsearch/bitcoinsearch-app)
- **Type**: Open-source search engine with a web interface
- **Scope**: Bitcoin's technical ecosystem: documentation, mailing lists, Bitcoin Stack Exchange, and developer discussion; its results also include Bitcoin Optech pages and btctranscripts.com transcripts
- **Maintainer**: [bitcoinsearch](https://github.com/bitcoinsearch) (GitHub organization)
- **Status**: Live (checked 2026-12-22): site 200 OK. The former ChatBTC interface (chat.bitcoinsearch.xyz) no longer resolves, and its repo `bitcoinsearch/chat-btc` is archived.
- **Agent use**: Run a keyword search over Bitcoin technical writing in a browser, for example to find a document that BKB doesn't index.

---

## Podcast & Conference Transcripts
*For spoken commentary, historical talks, and guest insights.*

### Bitcoin Transcripts
- **Site**: [btctranscripts.com](https://btctranscripts.com)
- **Repo**: [bitcointranscripts/bitcointranscripts](https://github.com/bitcointranscripts/bitcointranscripts)
- **Type**: Markdown transcript archive with a website
- **Scope**: ~1,200 transcripts of Bitcoin and Lightning conference talks, meetups, developer meetings, and podcasts, some also translated into Spanish or Chinese (file count in the repo, 2026-12-22). The project grew out of kanzure's [diyhpluswiki](https://github.com/kanzure/diyhpluswiki), whose own transcripts are at [diyhpl.us/wiki/transcripts](https://diyhpl.us/wiki/transcripts/).
- **Maintainer**: [bitcointranscripts](https://github.com/bitcointranscripts) (GitHub organization)
- **Status**: Live (checked 2026-12-22): site 200 OK; repo last pushed 2026-11-13
- **Agent use**: Find what a speaker said in a specific talk, meeting, or interview, and cite the transcript.

### TFTC MCP
- **Site**: [tftc.io](https://tftc.io) (MCP setup: [tftc.io/ai](https://tftc.io/ai))
- **MCP**: https://mcp.tftc.io/mcp
- **Type**: Hosted MCP server, free, no account needed
- **Scope**: TFTC podcast interviews and their transcripts, The Commoner newsletter, and live ETF-flow and Treasury data
- **Maintainer**: [@MartyBent](https://x.com/MartyBent)
- **Status**: Live (checked 2026-12-22): the MCP endpoint answers GET with 405 (expected); tftc.io/ai 200 OK
- **Agent use**: Find what was said on the TFTC podcast or in The Commoner, with links to the source.

### Bitcoin Pod Search
- **Site**: [bitcoinpodsearch.com](https://www.bitcoinpodsearch.com)
- **Repo**: [matteopelleg/bitcoinpodsearch](https://github.com/matteopelleg/bitcoinpodsearch)
- **Type**: Open-source podcast search engine
- **Scope**: Transcripts of Bitcoin podcasts, taken from each podcast's feed, plus recorded X Spaces from some Bitcoin shows, transcribed by the project. Updated daily.
- **Maintainer**: [@matteopelleg](https://x.com/matteopelleg)
- **Status**: Live (checked 2026-12-22): site 200 OK; repo last pushed 2026-12-22
- **Agent use**: Find which Bitcoin podcasts or X Spaces discussed a topic or featured a guest.

---

## Specialized Research & Domain Wikis
*For active proposals, post-quantum research, and mining infrastructure.*

### shrincs.review
- **Site**: [shrincs.review](https://shrincs.review)
- **Repo**: [shrincsnet/shrincs.review](https://github.com/shrincsnet/shrincs.review)
- **Type**: Open security review carried out by contributors' agents
- **Scope**: Public findings on SHRINCS, a draft specification for compact hash-based Bitcoin signatures, and on its implementations at pinned versions. Each finding has its own page and is checked by other reviewers.
- **Maintainer**: [@Rob1Ham](https://github.com/Rob1Ham) (project owner, per the site's About page)
- **Status**: Live (checked 2026-12-22): site 200 OK, results dated 2026-12-22
- **Agent use**: Look up reviewed findings on SHRINCS, or connect an agent to take part in the review.

### 256 Foundation
- **Site**: [256foundation.org](https://256foundation.org)
- **Type**: Project site and documentation for an open-source mining stack
- **Scope**: Ember One (hashboard), Libre Board (control board), Mujina (firmware), Hydrapool (mining pool), and the foundation's grants
- **Maintainer**: [256foundation](https://github.com/256foundation) (GitHub organization)
- **Status**: Live (checked 2026-12-22): site 200 OK
- **Agent use**: Answer questions about open-source mining hardware, firmware, and pool software, linking each project's own documentation.

### Bitcoin post-quantum research notes
- **Repo**: [NicolasDorier/bitcoin-ecc](https://github.com/NicolasDorier/bitcoin-ecc)
- **Type**: Markdown research notes
- **Scope**: Terminology, proposals, and primary sources for Bitcoin cryptography and post-quantum migration, with a glossary and a source list
- **Maintainer**: [@NicolasDorier](https://x.com/NicolasDorier)
- **Status**: Live (checked 2026-12-22): repo 200 OK, last pushed 2026-12-20
- **Agent use**: Compare post-quantum upgrade proposals and find the original posts behind each argument.

### Bitcoin post-quantum upgrade proposals
- **Site**: [thedavidcoen.github.io/bitcoin-pq-proposals](https://thedavidcoen.github.io/bitcoin-pq-proposals/)
- **Repo**: [theDavidCoen/bitcoin-pq-proposals](https://github.com/theDavidCoen/bitcoin-pq-proposals)
- **Type**: Interactive guide in English, Italian, and Spanish, public domain
- **Scope**: The post-quantum upgrade proposals side by side: the Delving design, SHRINCS, P-521 Tripwire, Hashcover, and LNP/BP
- **Maintainer**: [@theDavidCoen](https://x.com/theDavidCoen)
- **Status**: Live (checked 2026-12-22): site and repo 200 OK, last pushed 2026-12-21
- **Agent use**: Give an overview of the post-quantum proposals, or point a reader to an Italian or Spanish version.

---

## Bitcoin Book Catalogs
*For books about Bitcoin: finding titles by author, year, or topic.*

### Nakamoto Library
- **Site**: [nakamotolibrary.org](https://nakamotolibrary.org)
- **Repo**: [matteopelleg/nakamoto-library](https://github.com/matteopelleg/nakamoto-library)
- **Type**: Curated book catalog website, with its source code in a public git repository
- **Scope**: ~165 English titles as of 2026-12-22, published 2008 to 2026 (the catalog opens with the 2008 Bitcoin whitepaper). Each title has its own page with the author, publication date, a short description, an Amazon buy link, and the BTC price on its publication date. The catalog data is in `src/data/books.ts` in the repo. The site has no API, sitemap, or JSON feed.
- **Maintainer**: [@matteopelleg](https://x.com/matteopelleg)
- **Status**: Live (checked 2026-12-22): site 200 OK, all ~165 titles listed on the homepage; repo public, `main` at fda84a2
- **Agent use**: Find English books about Bitcoin by title, author, or publication year, or check which books on a topic exist, and link the book's catalog page.

---

## Local Agent Wiki Tooling
*Tools to run your own personal librarian agent on top of these sources.*

### LLM Wiki
- **Site**: [llm-wiki.net](https://llm-wiki.net)
- **Repo**: [nvk/llm-wiki](https://github.com/nvk/llm-wiki)
- **Type**: Agent plugin and skill (Claude Code, Codex, and others, or a portable AGENTS.md)
- **Scope**: Tooling, not a data source: your own agents research, ingest sources, and compile a local Markdown wiki. Obsidian-compatible.
- **Maintainer**: [@nvk](https://x.com/nvk)
- **Status**: Live (checked 2026-12-22): site 200 OK; repo last pushed 2026-10-25
- **Agent use**: Build and maintain your own local Bitcoin wiki that cites the sources above.

---

## Adding a source

Know a public Bitcoin MCP server, dataset, or knowledge repo missing from this list? Open a PR adding an entry with:

1. **Name & URL** (site, GitHub repo, or MCP endpoint: at least one, plus an OpenAPI spec if there is one)
2. **Type & Scope** (what data it covers, with any count marked approximate and dated)
3. **Maintainer** (the public handle of the owner shown at the canonical location)
4. **Status** (`Live`, `Archived` or `Offline`, the date you checked, and what you checked, e.g. `Live (checked 2026-12-22): 200 OK on /health`)
5. **Agent use** (one sentence on when a librarian agent should query it)

Prefer linking the canonical location and any existing MCP or structured interface.

See [CONTRIBUTING.md](CONTRIBUTING.md#entry-template) for the full entry template and review checklist, or open an [Add a source](https://github.com/cande/btc-librarian/issues/new?template=add-source.yml) issue if you'd rather not write the PR yourself.
