# Contributing to btc-librarian

Thanks for helping map Bitcoin's knowledge ecosystem. This repository is a catalog: it points to other projects rather than hosting their content, so most contributions are small edits to [sources.md](sources.md) or [SKILL.md](SKILL.md).

## Ways to contribute

| You want to… | Do this |
|---|---|
| Add a source (MCP server, dataset, wiki, transcript archive, search engine) | Open a PR that edits `sources.md`, or open an **Add a source** issue |
| Report a dead link, moved project, or outdated description | Open a **Broken or outdated source** issue, or fix it in a PR |
| Improve agent routing | Open a PR to `SKILL.md` and describe the question that was routed badly |
| Improve the templates | Open a PR to `examples/` |

Small PRs are easiest to review: one source or one routing change per PR.

## What fits in the catalog

- **Bitcoin-focused** (or with a substantial, clearly separated Bitcoin section).
- **Publicly reachable**. If access is paid or needs an account, say so in the entry.
- **Useful to an agent**: it has an MCP server, an API, a git repository, or a searchable site, or it is a canonical archive of primary sources.
- **Linked at its canonical location**: the project's own site, official repository, or official MCP endpoint, not a mirror or a post about it.

## Entry template

Add the entry under the matching section heading in `sources.md`. Leave out lines that don't apply.

```markdown
### <Name>
- **Site**: [example.org](https://example.org)
- **Repo**: [owner/repo](https://github.com/owner/repo)
- **MCP**: https://example.org/mcp
- **Type**: <hosted API, MCP server, markdown repository, search engine, …>
- **Scope**: <what data it covers, with approximate size if known>
- **Maintainer**: [@handle](https://x.com/handle)
- **Status**: <Live, Archived or Offline, and what you checked, e.g. "200 OK on /health">
- **Agent use**: <one sentence: when should a librarian agent query this?>
```

If your source doesn't fit an existing section, add a new section **and** a matching routing rule in `SKILL.md` in the same PR.

## Fixing or retiring a source

Don't delete an entry silently. Set **Status** to `Offline` or `Archived`, say what you checked, and name the replacement if there is one. Entries can be removed in a later cleanup.

## Review checklist

Reviewers check the same points as the PR template:

- Every added or changed link opens and points to the canonical location.
- The entry follows the template and sits under the right section.
- **Agent use** says *when* to use the source, without promotional wording.
- No third-party content is copied in: no transcripts, article text, screenshots, or logos.
- `SKILL.md` routing still matches the sections in `sources.md`.

## Automated link check

A link check ([lychee](https://github.com/lycheeverse/lychee)) runs on every PR that touches Markdown or `examples/`, and weekly on `main`. If a site blocks automated checkers, add it to `.lycheeignore` with a comment explaining why.

## AI-assisted contributions

Welcome: this project is built for agents. Point your agent at [AGENTS.md](AGENTS.md) before it edits anything. You are responsible for checking what it submits, especially links and claims about a project's status.

## License

By contributing, you agree that your contribution is released under [CC0 1.0](LICENSE), the same as the rest of the repository.
