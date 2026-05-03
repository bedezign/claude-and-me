# Owning the design

There's a gap between a tool that solves your problem and a tool built *for* your problem. The distinction matters most when you need to understand what it covers — and when you need to extend it.

---

## The audit that wrote itself

A [thread by @zodchiii](https://x.com/zodchiii/status/2049779422291460576) laid out what a complete Claude Code secrets setup should look like: deny rules for specific file patterns, runtime output isolation, a pre-commit hook, the full list. The question was how much of it nephoscope already handled.

With an off-the-shelf tool, that question is uncomfortable. You dig through source code, infer intent, check what the maintainer decided was in scope. You're reverse-engineering someone else's mental model of the problem.

With nephoscope, it was mechanical. The credential protection layer is plain YAML — one file, `credential_leaks.yaml`, one entry per pattern, clear semantics. Reading it against the article's list took minutes. The result: seven patterns already covered, nine missing, two categories (runtime output scanning, pre-commit hooks) explicitly outside the current architecture.

Nine missing patterns. Nine lines of YAML to add them. And because nephoscope's mirror reconcile writes those patterns into the user's `settings.json` automatically, closing the gap in the YAML closes it at the enforcement layer too — both at once, no separate step. That's what happened: the YAML now carries twenty-two patterns.

That analysis was only possible because the design was transparent. Not transparent because it was well-documented, but because it was built to match the problem as understood, not as inherited from someone else's abstraction.

---

## What off-the-shelf doesn't give you

Most security tools for this category have opinions baked in — what counts as a secret, which paths matter, what the enforcement boundary is. Those opinions are usually reasonable but they're not yours. When something's missing you have to work out whether it's a gap or a deliberate choice, whether extending it is supported or a hack, whether the extension point you need was designed for this or accidentally available.

None of that applied here. The gap was visible. The extension was cheap. The feedback loop was tight because the architecture was legible.

The other half of the gap — runtime output scanning, pre-commit companion — was genuine architectural work, already on the roadmap. The audit didn't reshuffle priorities, but it accelerated the runtime piece: output scanning shipped within days as a PostToolUse hook that redacts credential patterns from tool output before the model sees them. Pre-commit companion is still outstanding.

---

## The pattern

Build the thing that matches how you think about the problem. When you do, understanding what it covers is reading, not archaeology. Extending it is addition, not workaround. And when an external audit comes along — an article, a colleague's review, a new threat model — you can map it against your design precisely because it's yours.

This is the same reason the philosophy comes first here. Every rule, hook, and agent in the harness was derived from something already decided — not assembled because it seemed useful. The audit of nephoscope worked because nephoscope was built that way too.
