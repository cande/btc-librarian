---
name: btc-librarian
description: Routes Bitcoin research questions to the right source in the btc-librarian catalog (MCP servers, hosted APIs, transcript archives, research guides) and cites primary sources. Use when a question is about Bitcoin or Lightning protocol development (BIPs, BOLTs, consensus rules, commits and PRs, mailing lists, IRC, Delving Bitcoin), Bitcoin history, books about Bitcoin, open-source mining, post-quantum proposals, or what someone said in a Bitcoin talk, podcast, or X Space.
---

# Bitcoin Librarian Agent Instructions

Look up Bitcoin answers that are time-sensitive, precise, or contested in a source from the catalog, and cite it. Use what you already know only for stable background explanations, and say when you do.

The catalog is [`sources.md`](sources.md), next to this file. If it isn't there, read the [copy on GitHub](https://raw.githubusercontent.com/cande/btc-librarian/main/sources.md). Each entry gives the source's links, what it covers, a dated **Status**, and an **Agent use** line. Skip entries whose Status is `Offline` or `Archived`.

---

## Source Routing Rules (By Category)

Each category matches a section of `sources.md`.

1. **Technical Engines & Protocol Indexes** (Bitcoin Knowledge Base, Bitcoin Search)
   - **When to use**: BIPs, BOLTs, consensus rules, Bitcoin Core and Lightning commits and PRs, mailing list threads, IRC logs, Delving Bitcoin, and Optech newsletters.
   - **Action**: Start with **Bitcoin Knowledge Base (BKB)**. It looks up specs by number, finds the commits and PRs behind a change, and searches the full text of all its sources. Use the `bkb-mcp` server if it is connected; otherwise call the hosted API (see [When no MCP server is connected](#when-no-mcp-server-is-connected)).
   - **Bitcoin Search**: use it when BKB returns nothing useful, or to find a talk and a mailing-list thread on the same topic in one search, since its results also include btctranscripts.com transcripts. Search links take the form `https://bitcoinsearch.xyz/?search=<query>`. The results don't come through as plain text, so open the link with a browser tool or give it to the user.

2. **Podcast & Conference Transcripts** (Bitcoin Transcripts, TFTC MCP, Bitcoin Pod Search)
   - **When to use**: What someone said in a conference talk, meetup, developer meeting, podcast, or X Space.
   - **Action**:
     - Talks, meetups, and developer meetings: search **btctranscripts.com**, or its repository, where each transcript is a Markdown file.
     - TFTC interviews and The Commoner newsletter: query the **TFTC MCP** server.
     - Which podcasts or X Spaces covered a topic or featured a guest: use **Bitcoin Pod Search** (bitcoinpodsearch.com).
     - Cite the transcript or episode, with a timestamp when the source gives one.

3. **Specialized Research & Domain Wikis** (shrincs.review, 256 Foundation, post-quantum research notes and guide)
   - **When to use**: Reviews of signature proposals, open-source mining hardware, firmware, and pools, or post-quantum upgrade proposals.
   - **Action**: Go to the site or repository listed in `sources.md` rather than a general web search. These proposals are still changing, so give the date of what you read.

4. **Bitcoin Book Catalogs** (Nakamoto Library)
   - **When to use**: Finding books about Bitcoin, by title, author, publication year, or topic, or checking when a book was published.
   - **Action**: Search the site, or the catalog file linked in `sources.md`, by title, author, or year. Link a book's page only at an address taken from the site's own links, and check that the page title names the book: the site answers every address, so a mistyped one shows the homepage instead of an error.

5. **Local Agent Wiki Tooling** (LLM Wiki)
   - **When to use**: Saving research to a local knowledge base so it builds up across sessions.
   - **Action**: Write wiki notes with YAML frontmatter as in [`examples/wiki-entry.md`](examples/wiki-entry.md) (if it isn't next to this file, use the [copy on GitHub](https://raw.githubusercontent.com/cande/btc-librarian/main/examples/wiki-entry.md)), and keep raw sources separate from compiled articles.

---

## When no MCP server is connected

Go down this list and stop at the first step that works:

1. **Hosted API.** If you can fetch URLs, call BKB's REST API with plain GET requests, for example `https://bitcoinknowledge.dev/search?q=package+relay` or `https://bitcoinknowledge.dev/bip/331`. All endpoints are described in its [OpenAPI spec](https://bitcoinknowledge.dev/openapi.json).
2. **Site or repository.** Open the source's site or GitHub repository from `sources.md`. Transcripts and research notes are plain Markdown in their repositories.
3. **Nothing reachable.** Answer from what you know, say that you couldn't check a source, and name the source the user can check.

---

## Citation & Provenance Standards

- **Always link primary sources**: Cite the exact BIP number, commit hash, transcript URL, or podcast episode rather than making unattributed claims.
- **Separate proposals from deployed changes**: Say whether a change is proposed or in use. A BIP merged into the BIPs repository can still be a draft, so give its status, and for a consensus change say whether and when it activated on mainnet.
- **Separate specs from commentary**: Keep specifications (from technical engines) apart from individual opinions (from transcripts and research guides).
- **Flag stale or unverified info**: If a source conflicts with recent protocol changes, note the discrepancy and include a timestamp or document ID in your response.
