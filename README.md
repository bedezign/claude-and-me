<p align="center">
  <img src="docs/images/logo-256.png" alt="Claude & Me" width="180">
</p>

# Claude & Me

## What is this?

There's no shortage of "super-powered Claude Code setups" out there — enormous rule files, hundreds of hooks, slash commands for everything. Most of them are other people's thinking bolted wholesale onto your workflow. I learned early that importing that is worse than starting from nothing.

The approach here was to evaluate first — better yet, to give the AI a way to anticipate what I would decide. After about a week I threw out everything and started over, determined to build — in cooperation with Claude — a virtual me: my principles, my opinions, how workflows should be structured, what technologies I reach for. A named, codified set of principles that captures how I think AI-assisted development should work. Not borrowed, not assembled from awesome-lists; built up by asking "does this actually fit how I reason?" for each piece.

Before anything goes into the harness, it gets weighed against that. The AI already has a good idea what my answer will be. What makes it through is evaluated further — if it's an entire repository with tooling, I have it assess everything it offers, flag what fits the workflow or would enhance it, and identify whether we can use it as-is or whether it needs to be refactored to fit.

Things that survive end up in a lean configuration: hooks that enforce decisions I've actually made, slash commands that encode procedures I actually run, agents briefed on problems I actually have. The plugins below are the same thing at a different layer — specific solutions to specific problems, not features added because they seemed useful.

The virtual me, combined with knowledge gathered from upstream repositories I deem interesting, gets distilled into a set of actual rules for workflow decisions. The philosophy comes first: when it needs refinement, the rules are re-derived from it — not the other way around.

The philosophy is what keeps the whole thing coherent. Without it, I'd be maintaining someone else's opinions. With it, every new tool or rule either fits or it doesn't, and I know which without much deliberation.

→ [What came out of it](docs/the-tools.md) · [What it looks like in practice](docs/the-harness.md) · [Build your own](docs/build-your-own.md)

---

[![Claude Code](https://img.shields.io/badge/Claude%20Code-marketplace-blueviolet)](https://code.claude.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Plugins

Add the marketplace, then install what you need:

```
/plugin marketplace add bedezign/claude-and-me
```

| Plugin | What it does | Install |
|--------|-------------|---------|
| [**codeatlas**](https://github.com/bedezign/codeatlas) | SQLite-backed codebase knowledge graph — incremental static analysis, AI narratives, and markdown maps | `/plugin install codeatlas@bedezign` |
| [**nephoscope**](https://github.com/bedezign/claude-nephoscope) | Records tool calls, learns permission rules from approvals, surfaces behavioural patterns for review | `/plugin install nephoscope@bedezign` |

---

## Utilities

**[claude-peers](https://github.com/bedezign/claude-peers)** — MCP server for multi-session coordination. Lets parallel Claude Code sessions on the same machine exchange messages, share summaries, and guard against concurrent destructive operations on shared state.

**[cairn](https://github.com/bedezign/mcp-cairn)** — MCP server + CLI for structured note and task capture. SQLite-backed, peer-scoped (one collection per project); exposes add, list, search, and delete to Claude as MCP tools, with a `cairn-defer` CLI for scripts and pipeline hooks that don't go through MCP.

---

## Worked examples

**[Owning the design](docs/owning-the-design.md)** — Auditing nephoscope against an external secrets-setup checklist; what owning the design changes about the work.

---

*More is being built. — B&E DeZign — [claude@8e.lv](mailto:claude@8e.lv)*
