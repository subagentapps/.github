# CLAUDE.md — subagentapps org

Guidance for Claude when working anywhere in the `subagentapps` org. Internal-facing.

## Scope of this file

This lives in the org's `.github` repo and is the canonical agent-guidance file for **org-level** concerns. It does **not** auto-load into other repos — clone each repo on its own and follow that repo's `CLAUDE.md` first; fall back to this file only for cross-repo conventions.

## What this org is

The application/product surface for the `subagentmcp` enterprise. Repo index lives in [README.md](README.md) of this repo.

Sister org: [`subagentplugins`](https://github.com/subagentplugins) (plugins/connectors/MCP servers).

## Org-level conventions

- **Default branch:** `main`. Force-push disabled. PRs require review.
- **Repo's own files win.** A repo's `CLAUDE.md`, `AGENTS.md`, or `README.md` overrides anything here.
- **No conventions are enforced org-wide beyond branch protection.** Repo prefixes (`subagent-*`, etc.) are descriptive, not load-bearing — don't infer behavior from a name. Read the repo's own README.
- **OSS forks** (`python-build-standalone`, `graphql.js`, `octokit.js`, `rbloom`) are upstream mirrors — only modify if the user explicitly asks; otherwise treat as read-only.
- **`subagentchrome` is special:** owner is `claude`, no human-in-the-loop, all changes land via Claude-authored PRs under the `Protect-main` ruleset. See that repo's README before contributing.

## Identity

The user has multiple GitHub aliases (admin-jadecli, alex-jadecli, jade-jadecli, jane-jadecli, gemma-jadecli) — all the same human. Don't flag this as account confusion. If unsure which alias to commit/push as, ask.

## When something is unclear

Ask before:
- Pushing to `main` directly (always wrong unless user explicitly says so).
- Touching OSS forks.
- Cross-repo refactors that span more than one repo in this index.
- Anything in `subagentchrome` (owner=claude rules apply).
