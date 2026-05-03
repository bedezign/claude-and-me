# Build your own

The README describes a process. This walks through how to start one of your own. Not a tutorial to follow — there's no setup to import — but a methodology that produces something that fits you.

---

## What this document actually is

The thing you're going to build is not a document for you to read. It's a structured representation of how you think, written for an LLM to internalize. You will be the source material. The LLM is the audience.

That reframe matters because the natural reflex is to write a manifesto — something polished, principled, satisfying to read back. That's the wrong shape. What you actually need is something a fresh session can load and use to predict what you'd decide. Coherent over impressive; precise over pretty.

---

## The starting recipe

Three steps to start.

1. **Write down what matters.** Plain text. No structure. The things that are important to you in how you work — preferences, hard rules, the way you do X, the way you refuse to do Y. Don't try to be exhaustive. Twenty minutes of raw notes is plenty for a starting point.

2. **Open a chat with Opus.** The web interface is fine; you don't need Claude Code for this. Sonnet won't do — the iteration degrades into transcription. Use the strongest model available.

3. **Hand it over with this framing prompt:**

   > "I want to work on a philosophy document with you that allows you to estimate how I think. These are things that are important to me. How should we get started?"

   Then add two standing instructions:

   - When I say "I always do X" / "I never do Y" / similar pattern-decisions, propose adding it to the philosophy.
   - When something I say is dubious or could be read multiple ways, ask for clarity before absorbing it.

That's the whole starting kit. The rest is iteration.

---

## What grows over time

This isn't a one-day exercise. The philosophy grows continuously — every session is potentially a session that surfaces a new pattern. Mine has accumulated dozens of pages and counting; I don't expect it to feel "done."

What you produce, page by page, is **rules with context** — a rule plus the reasoning behind it. The reasoning is load-bearing: it's how the LLM judges edge cases later, and it's how you re-derive a rule when the world changes. Once the corpus gets big enough, it pays to split layers — full philosophy in long-form somewhere (a wiki, a doc folder), a skinnied-down abstract that loads with each session. Same source of truth, two presentations.

---

## What it will and won't look like

The output will not be elegant. Mine reads like a senior engineer writing down rules that have repeatedly been violated, with zero patience for ambiguity. Hard absolutes ("never commit unless I say so"). References to specific incidents that bought the rule. Operational detail — exact commands, specific failure modes, when-to-use tables.

That's the shape, not a defect. This is **defensive architecture**, not inspiration. You're not cataloguing principles you wish you had — you're cataloguing the things that keep biting you, then writing rules that prevent them. The order is **failure → rule → tool → practice → philosophy**, not principles down. If you start by enshrining ideals, you'll write a manifesto and put it on a shelf.

---

## Pair it with structure

Rules don't enforce themselves. The other half of mine is hooks, agents, scripts, and pipelines that make breaking the rules structurally hard. A rule "always test first" is advice. A pre-commit pipeline that won't stage code without a green run is enforcement. A rule "verify migrations by row counts" is advice. A script that fails the deploy when the counts don't match is enforcement.

Plan for both halves. The philosophy tells the LLM how to reason; the structure makes the wrong reasoning structurally hard. Either alone is incomplete.

---

## Final note

Don't import this one. The whole point is that it's mine — built from my failures, my preferences, my workflow. Yours will look different, sit on different infrastructure, enforce different things. The methodology above is reproducible; the output isn't.

Start with what keeps biting you.
