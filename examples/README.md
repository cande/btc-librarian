# Examples

Minimal working templates for connecting agents to the sources listed in `sources.md`.

## mcp-config.json

Example MCP server configuration.

- **tftc**: Remote HTTP MCP at `https://mcp.tftc.io/mcp`. Works immediately with no local install.
- **bkb**: Local `bkb-mcp` binary (install with `cargo install bkb-mcp`) pointed at the hosted Bitcoin Knowledge Base API via `BKB_API_URL`.

Alternative for ChatGPT: add an Action using the OpenAPI spec at `https://bitcoinknowledge.dev/openapi.json` (no binary required).

## wiki-entry.md

Example Markdown note with YAML frontmatter showing how synthesized research cites primary sources (BIPs, pull requests, release notes, transcripts) and records in `found_via` which catalog source led to each one. Follow the provenance rules in `SKILL.md`.
