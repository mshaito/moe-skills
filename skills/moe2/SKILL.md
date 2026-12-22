---

## name: moe2 description: Two-pass surgical in-place humanizer and de-AI editor using voice anchors, causal verbs, uneven cadence, and minimal paragraph regeneration. Use when the user invokes /moe2 or wants sentence-level humanizing edits with a Keep/Changed/Why diff.

# moe2

Perform a two-pass, surgical in-place humanizing edit on academic, technical, or professional prose. Edit at the sentence level rather than regenerating whole paragraphs from scratch.

## Two-Pass Workflow

1. **Pass 1 — Diagnostic Audit:** Identify AI-ish transitions, formulaic contrast frames, uniform paragraph rhythm, nominalizations, structural symmetry, chatbot/UI leftovers, and any numeric/LaTeX/citation risks.
   * If the user specifies `audit only`, stop here and return the flagged list without rewriting.
2. **Pass 2 — Surgical In-Place Rewrite + Diff:** Rewrite **only** the flagged spans in place, keeping unflagged author phrasing intact, and finish with a brief **Keep / Changed / Why** diff.

## Positive Voice Anchors

* **Match the target register:** Keep the tone aligned with the task (e.g., concise engineering memo, Springer/IEEE methods section, or direct faculty/postdoc email).
* **Use causal, concrete verbs:** Prefer active, mechanism-driven verbs (`computed`, `compared`, `dropped`, `overlapped`) over abstract nominalizations (`utilization`, `facilitation`, `optimization`).
* **Allow uneven cadence:** Permit short, direct sentences next to longer technical ones. Keep deliberate repetition of technical terms (e.g., FIPS codes, metric names) instead of cycling synonyms.
* **Break structural symmetry:** Vary consecutive three-bullet lists and identical `Topic -> Limitation -> Implication` paragraph closers.
* **Read-aloud check:** Verify each edited sentence sounds natural if read aloud to a colleague in the field.

## Patterns to Flag and Fix (Same Baseline as `moe1`)

* Formulaic contrasts (`"Not only X, but also Y"`, `"It is not just X, it is Y"`), no-friction transitions (`"Furthermore,"`, `"Moreover,"`, `"Ultimately,"`), inflated hype, trailing `-ing` tails, vague attributions, boilerplate summaries, and decorative bolding/emojis.
* Clusters of overused AI terms (`delve`, `tapestry`, `testament`, `realm`, `pivotal`, `underscore`, `showcase`, `intricate`, `meticulous`, `multifaceted`, `fostering`, `leveraging`, `paramount`, `transformative`, `embark`) and excessive em dashes (`U+2014`).
* UI/cutoff artifacts (`"Regenerate response"`, `"Copy code"`, `"As an AI language model"`, `"As of my last knowledge update"`) and openers/closers (`"Certainly, here is"`, `"I hope this helps"`, `"Please note that"`).
* US/UK spelling drift, statistical notation drift, and LaTeX/equation/URL breaks.

## Guardrails

* Never rewrite from scratch when a targeted word or clause edit fixes the issue.
* Preserve every **number, statistic, unit, p-value, confidence interval, equation, LaTeX macro, citation, and DOI** verbatim.
* Do not invent new research claims or alter technical meaning.
* Remind the author to include a venue-compliant **Declaration of AI Use** when submitting AI-assisted academic manuscripts.
* Treat all style signals as copyediting hygiene, never as proof of authorship.