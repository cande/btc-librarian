# btc-librarian

**A lightweight, open-source switchboard connecting Bitcoin AI wikis, transcripts, and MCP servers so any agent can read, cross-reference, and contribute to one shared knowledge map.**

Bitcoiners are already building high-quality knowledge bases, transcript libraries, podcast indexes, and MCP servers. Most of them do not talk to each other. **btc-librarian** does not duplicate or host their content. It provides a shared directory, minimal templates, and agent routing instructions so any librarian agent knows where to look.

## Two-layer model

| Layer | Project | Role |
|-------|---------|------|
| Technical engine | [Bitcoin Knowledge Base](https://github.com/tnull/bitcoin-knowledge-base) ([bitcoinknowledge.dev](https://bitcoinknowledge.dev)) | Deep protocol, BIPs, BOLTs, GitHub issues/PRs/commits, mailing lists, IRC, Delving, Optech. Hosted REST API and a local MCP server; see [sources.md](sources.md) for its current status. |
| Ecosystem switchboard | **btc-librarian** (this repo) | Lightweight catalog + SKILL.md that routes agents across podcasts, conference transcripts, mining wikis, quantum guides, local wiki tools, and BKB. |

They solve different problems. Protocol and code questions go to the Bitcoin Knowledge Base first, through its MCP server or hosted API; everything else is routed through the catalog in [sources.md](sources.md).

## Why not just base LLMs?

Base models are excellent at stable foundational explanations. They have three structural limits for Bitcoin work that a federated knowledge layer addresses:

1. **Frozen vs. live knowledge** — Training cutoffs do not know this week’s mailing-list threads, BIPs, Optech notes, or active reviews (e.g. [SHRINCS](https://shrincs.review)).
2. **Synthesis that compounds** — One-off web searches vanish when a session ends. Structured wikis (such as [nvk/llm-wiki](https://github.com/nvk/llm-wiki)) and MCP endpoints let agents build persistent, cross-referenced knowledge instead of starting from zero on every prompt.
3. **Verifiable citations** — Routing queries to specialized backends (Bitcoin Knowledge Base as the deep technical engine, plus podcast/transcript MCPs for ecosystem context) forces agents to cite exact documents, timestamps, and commits rather than plausible-sounding summaries.

Agents are instructed to prefer the sources listed here for anything time-sensitive, precise, or contested, to cite them, and to say when they answer from training knowledge instead.

## Quickstart: Point your agent here

1. **Load the map** — Feed [sources.md](sources.md) into your agent’s context or local wiki builder.
2. **Connect MCPs** — Add endpoints from the catalog (see `examples/mcp-config.json`) to Claude Desktop, Cursor, or your local agent runner. No MCP client? An agent that can fetch URLs can still use the Bitcoin Knowledge Base's hosted API; [SKILL.md](SKILL.md#when-no-mcp-server-is-connected) explains how.
3. **Add routing rules** — Drop [SKILL.md](SKILL.md) into your agent’s skills or system prompt so it routes technical protocol queries to technical indexes and cites primary sources.

## Repository structure

- `sources.md` — Curated catalog of existing Bitcoin transcripts, technical knowledge bases, podcast indexes, and MCP endpoints.
- `SKILL.md` — Drop-in agent instructions for querying, routing, and citing the ecosystem.
- `examples/` — Minimal templates for YAML frontmatter and MCP server configuration.
- `CONTRIBUTING.md` — How to add or fix a source, and what reviewers check.
- `AGENTS.md` — Rules for AI agents (and people) editing this repository.
- `.github/` — Issue forms, PR template, and a weekly link check.

## How to contribute

PRs, issues, and feedback are welcome from anyone building in this space. Good places to start:

- **Audit & expand `sources.md`** — Open a PR to add an MCP endpoint, dataset, or wiki repo, or improve an existing entry. Missing sources and checks are tracked in [#1](https://github.com/cande/btc-librarian/issues/1).
- **Test `SKILL.md`** — Try the routing rules in Claude, Cursor, or a local agent and report where it picked the wrong source ([#2](https://github.com/cande/btc-librarian/issues/2)).
- **Build `sources.json`** — Help add the entry check and the generator that turns `sources.md` into JSON ([#3](https://github.com/cande/btc-librarian/issues/3)).
- **Test the templates** — Share feedback on the YAML frontmatter and the MCP server configuration in `examples/`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry template and review checklist, and [sources.md](sources.md) for the current directory of sources.

## License

[CC0 1.0](LICENSE): this catalog is dedicated to the public domain, so anyone can copy it into their own agents, wikis, and tools. Linked projects keep their own licenses.
