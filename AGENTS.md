# AGENTS.md

Instructions for AI agents (and people) who **edit** this repository. Agents that **use** the catalog to answer Bitcoin questions should read [SKILL.md](SKILL.md) instead.

## What this repository is

A switchboard, not a library. It lists other people's Bitcoin knowledge sources and tells agents when to use each one. It links to content; it never hosts copies of it.

## Hard rules

- **Link, don't copy.** No transcripts, article text, screenshots, logos, or social-card images from other projects. Link to the canonical source instead.
- **Verify before you write.** Open every URL you add or change and confirm it resolves. An MCP endpoint that answers a plain GET with `405` is fine. If you can't verify something, write "to be confirmed" rather than guessing.
- **Canonical locations only.** The project's own site, official repository, or official MCP endpoint, not a mirror, an aggregator, or a post about it.
- **No secrets.** Examples use environment variable names, never real API keys, tokens, or private endpoints.
- **Absolute dates** (`YYYY-MM-DD`). Numbers that go stale (document counts, episode counts) are approximate (`~`) and dated where possible.
- **Neutral wording.** Describe what a source covers and when to use it. No rankings or promotion. List maintainers by their public handle only.

## Entry format

Use the entry template in [CONTRIBUTING.md](CONTRIBUTING.md#entry-template). Don't delete a dead source silently: set its **Status** to `Offline` or `Archived`, with what you checked and the replacement if there is one.

## Keep these in sync

| If you change… | Also check… |
|---|---|
| A section in `sources.md` | The matching routing category in `SKILL.md`, and the **Section** dropdown in `.github/ISSUE_TEMPLATE/add-source.yml` |
| An MCP endpoint in `sources.md` | `examples/mcp-config.json` and `examples/README.md` |
| Files or folders | The "Repository structure" list in `README.md` |
| The entry template | `.github/ISSUE_TEMPLATE/add-source.yml`, `.github/PULL_REQUEST_TEMPLATE.md`, and the "Adding a source" list in `sources.md` |

## Pull requests

- One topic per PR: one new source, one fix, or one routing change.
- In the PR description, say what you verified and how (for example, "opened all three links, `/health` returned 200").
- Fill in the PR template checklist honestly; leave a box unchecked and explain why rather than ticking it.
