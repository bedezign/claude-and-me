# What it looks like in practice

The README describes a process. This is what that process produces — not as a template to copy, but as an example of what it looks like when you take the "virtual me" idea seriously and follow it through.

Everything here is derived, not assembled. The rules come from the philosophy. The agents come from recurring problems. The hooks enforce decisions already made. Nothing was added because it seemed useful.

---

## The philosophy lives in a wiki

The source of truth isn't files on disk — it's a self-hosted BookStack wiki. Rules are extracted from philosophy pages; the pages are edited first and the rules re-derived. This keeps the reasoning attached to the decision, not buried in a diff.

The on-disk rules are a cache. The wiki is the thing.

---

## Rules

Named principles, one file each. Before anything goes into the workflow, it gets weighed against these.

| Rule | Governs |
|------|---------|
| interaction | No epistemic shortcuts; design before implementation; ask-and-stop discipline |
| git-workflow | Commits only on explicit trigger; full pipeline enforced; no proactive staging |
| testing | 80% coverage minimum; TDD mandatory; doom-path enumeration before declaring done |
| security | Secrets never as literals in tool calls; env files never read without permission |
| performance | Lowest-capable model per task; delegate mechanical work to subagents |
| agents | Two-stage review gates; context isolation; Captain Mode on Opus sessions |
| coding-style | Small files, high cohesion; ruff + pyright on every change |
| code-quality | Per-PR complexity gate; periodic SonarQube snapshot; gate on deltas not absolutes |
| observability-hygiene | Silent hooks must emit heartbeats — invisible data loss is not resilience |
| bookstack | Write-through enforcement; cache-first lookup; rules derived, never edited directly |
| claude-peers | Multi-session coordination by working directory; routing protocol for shared resources |

---

## Agents

Specialists, not generalists. Each is briefed on a specific problem with a fixed tool set and the cheapest model that can do the job.

| Agent | Problem it solves | Model |
|-------|------------------|-------|
| doom-path-auditor | Adversarial test-gap check against 15 categories before every commit | Haiku |
| doc-updater | Documentation freshness + BookStack write-through chain | Haiku |
| code-reviewer | Quality, security, maintainability review after every change | Sonnet |
| code-simplifier | Clarity and consistency pass on recently modified code | Sonnet |
| python-reviewer | Python-specific audit: PEP 8, type hints, idioms, security | Sonnet |
| planner | Feature and refactor planning before any implementation | Opus |
| architect | System design, tradeoffs, scalability decisions | Opus |
| tdd-guide | TDD enforcement — red first, green second, no exceptions | Opus |
| security-reviewer | Vulnerability detection: SSRF, injection, unsafe crypto, OWASP Top 10 | Opus |

---

## Hooks

Decisions enforced at the harness level, not left to model discipline.

| Hook | Enforces |
|------|---------|
| commit-oath-guard | `git commit` blocked until the full /commit pipeline writes a matching marker |
| bookstack-write-guard | Derived files (rules, cache, harness) can't be edited until synced back to BookStack |
| session-start | BookStack health check, cache freshness, prior session archaeology, instinct loading |
| evaluate-session | Flags sessions with repeated errors or tool denials for pattern review |
| check-debug-stmts | Warns if debug statements are present before a commit |

---

## The commit pipeline

The clearest expression of the whole thing: nothing commits until a pipeline writes an oath marker. The pipeline runs doom-path audit → code review → simplification → typecheck → tests → Sonar gate → doc freshness, in that order, with a bounded fix loop. The model can't shortcut it — the hook checks the marker's SHA against the staged diff.

This isn't automation for its own sake. It's the philosophy, encoded.
