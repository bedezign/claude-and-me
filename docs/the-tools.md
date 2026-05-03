# What came out of it

The philosophy described in the README isn't just a framing device — it's a filter with an output. Every tool here exists because something in the workflow was missing, and nothing made it through without a clear answer to "what specific problem does this solve?"

---

## codeatlas

Every session starts fresh. Claude has no structural memory of the codebase — not the call graph, not which code is actually used, not how the pieces connect. A skill called `explore-codebase` could generate that map on demand, but it did it from scratch each time. Same analysis, same cost, discarded at session end.

The map needed to persist. codeatlas makes it persistent — incremental static analysis builds the graph once, updates it on change, and attaches AI-authored narratives to the structure. A fresh session inherits the map rather than re-deriving it.

**What it does:** SQLite-backed codebase knowledge graph — incremental static analysis, AI narratives, and markdown maps.

→ [github.com/bedezign/codeatlas](https://github.com/bedezign/codeatlas)

---

## nephoscope

Auto-mode — Claude Code running autonomously without confirmation — is reserved for the most capable models. On cheaper models, the same coherence has to be assembled deliberately: record what happened, recognise what worked, propose rules that bake the lesson in. Nothing in the default setup does that.

nephoscope is that loop. It records sessions, tracks permission decisions, and captures the behavioural patterns the harness needs to learn from. The instincts that surface at session start come from this layer. An earlier `continuous-learning-v2` skill was the first attempt at the learning role on top of the recording; that's been retired, and the same role is being built into nephoscope itself.

**What it does:** Records tool calls, learns permission rules from approvals, surfaces behavioural patterns for review.

→ [github.com/bedezign/claude-nephoscope](https://github.com/bedezign/claude-nephoscope)

---

## claude-peers

The workflow shifted from one Claude session to several — one in this repo, another in that one, sometimes two in the same project. They had no way to know about each other. Concurrent operations on shared state, both running the same tests, neither aware of the other.

If multi-session is the workflow, the sessions need to be able to talk. Not orchestration, not a swarm — just messages, summaries, and a guard against stepping on each other. Claude-peers is the smallest thing that makes parallel sessions stop being dangerous.

It works well within one constraint: one session per project. Development is complete; it will be superseded by **agora**, which lifts that limit.

**What it does:** MCP server for multi-session coordination — message passing, shared summaries, and guards against concurrent destructive operations.

→ [github.com/bedezign/claude-peers](https://github.com/bedezign/claude-peers)

---

## cairn

Notes accumulate across projects — observations from a session, things to defer for later, jots from a script that runs during a commit. Plain text files for any of this don't scale: no search, no structure, no concurrent-write safety, no way to query across projects without grep.

cairn is the data store. SQLite, peer-scoped (one collection per project), with two interfaces: a small MCP server that exposes add, list, search, and delete to Claude as tools, and a `cairn-defer` CLI for scripts and pipeline hooks that don't go through MCP.

**What it does:** SQLite-backed note and task store with an MCP server for AI agents and a `cairn-defer` CLI for scripts.

→ [github.com/bedezign/mcp-cairn](https://github.com/bedezign/mcp-cairn)
