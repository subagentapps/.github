# subagentapps/.github

Internal index for the `subagentapps` GitHub org. Public org-page content lives in [profile/README.md](profile/README.md); this file is for engineers and agents working across the org.

The org is the **application/product surface** of the [`subagentmcp`](https://github.com/enterprises/subagentmcp) enterprise. Sister org for plugins/connectors: [`subagentplugins`](https://github.com/subagentplugins).

## Repositories

Authoritative state: `gh repo list subagentapps --limit 100`. Per-repo conventions live in each repo's own README — this index points, it does not document.

### Products & internal apps

- [subagent-products](https://github.com/subagentapps/subagent-products) — `subagentproducts.com`, autonomous orchestration via Chrome web agent sessions.
- [subagent-platform](https://github.com/subagentapps/subagent-platform) — platform repo.
- [subagents-platform-execution](https://github.com/subagentapps/subagents-platform-execution) — execution layer (Python).
- [subagent-mcp-app](https://github.com/subagentapps/subagent-mcp-app) — MCP app.
- [managedsubagents](https://github.com/subagentapps/managedsubagents) — `managedsubagents.com`, internal monorepo for skills/warehouse/jobs API docs.
- [managed-subagents](https://github.com/subagentapps/managed-subagents) — TypeScript.
- [cmux](https://github.com/subagentapps/cmux) — Ghostty-based macOS terminal with vertical tabs and notifications for AI coding agents (Swift).

### MCP / agent runtimes

- [subagentmcp](https://github.com/subagentapps/subagentmcp) — core MCP repo.
- [subagentmcp-chrome](https://github.com/subagentapps/subagentmcp-chrome) — Chrome surface (Python).
- [subagentchrome](https://github.com/subagentapps/subagentchrome) — autonomous knowledge base for the Claude Chrome extension. **OWNER=claude**, no human-in-the-loop, all changes via Claude-authored PRs under the `Protect-main` ruleset.
- [subagententerprise](https://github.com/subagentapps/subagententerprise) — enterprise surface (TypeScript).
- [subagentjobs](https://github.com/subagentapps/subagentjobs) — jobs (Python).

### Knowledge & data

- [subagent-organizations](https://github.com/subagentapps/subagent-organizations) — typed manifest of zsh + Ghostty + Claude Code packages (TypeScript, discriminated unions).
- [subagent-system-designs](https://github.com/subagentapps/subagent-system-designs) — meta-repo: manifests, ADRs, GraphQL schema, reusable workflows. Source-of-truth for the polyrepo.
- [subagent-prompts](https://github.com/subagentapps/subagent-prompts) — Rust.
- [subagent-crawls](https://github.com/subagentapps/subagent-crawls) — Python.
- [subagent-xml](https://github.com/subagentapps/subagent-xml) — Python.
- [warehouse](https://github.com/subagentapps/warehouse) — Python.
- [anthropic-docs-scraper](https://github.com/subagentapps/anthropic-docs-scraper) — Python.

### Plugins & tooling

- [knowledge-work-plugins](https://github.com/subagentapps/knowledge-work-plugins) — open-source plugins for knowledge workers in Claude Cowork (Python).
- [knowledge-work-plugins-cli](https://github.com/subagentapps/knowledge-work-plugins-cli) — Shell.
- [gh_dump_ext](https://github.com/subagentapps/gh_dump_ext) — Python.

### OSS forks (read-mostly)

- [python-build-standalone](https://github.com/subagentapps/python-build-standalone) — redistributable Python builds.
- [graphql.js](https://github.com/subagentapps/graphql.js) — GitHub GraphQL client.
- [octokit.js](https://github.com/subagentapps/octokit.js) — GitHub SDK.
- [rbloom](https://github.com/subagentapps/rbloom) — Bloom filter library (Rust).

### Org infrastructure

- [.github](https://github.com/subagentapps/.github) — this repo. Public org profile + shared GitHub config.
- [placeholder](https://github.com/subagentapps/placeholder) — reserved.

## Working in this org

- Default branch: `main`. PRs require review; force-push disabled.
- Identity aliases: see your global `~/.claude/CLAUDE.md` (admin-jadecli, alex-jadecli, jade-jadecli, jane-jadecli, gemma-jadecli — all the same human).
- Per-repo guidance lives in each repo's `README.md` / `CLAUDE.md` / `AGENTS.md`. Files in this repo do **not** auto-propagate to other repos.

## Agent guidance

See [CLAUDE.md](CLAUDE.md) and [AGENTS.md](AGENTS.md).
