---

## name: moe1 description: Audit, humanize, and de-AI academic, technical, and professional prose using 2025-2026 prose/layout signals, verbatim evidence protection, and a Keep/Changed/Why diff. Use when the user invokes /moe1 or requests a diagnostic hygiene audit plus structured rewrite.

# moe1

Audit and revise prose for 2025–2026 AI writing tells, formatting drift, and academic copyediting red flags. Treat all patterns as diagnostic hygiene signals, never as proof of authorship.

## Modes

* **Audit only:** List flagged phrases, location, and severity (`high-weight` vs. `lower-weight`) without rewriting.
* **Audit and rewrite (default):** Output the revised text first, followed by a brief **Keep / Changed / Why** diff.

## 1. High-Weight Prose and Structure Signals (2025–2026)

* **Formulaic contrast frames:** Rewrite `"Not only X, but also Y"` and `"It is not just X, it is Y"` into direct declarative sentences.
* **Uniform paragraph rhythm:** Vary sentence length and openings when consecutive paragraphs follow the same topic–evidence–wrap-up cadence.
* **No-friction transitions:** Cut overly neat bridges (`"Furthermore,"`, `"Moreover,"`, `"Ultimately,"`, `"Crucially,"`) when simple juxtaposition or a direct logical link works better.
* **Inflated significance and hype:** Replace unsubstantiated impact claims (`"pivotal moment"`, `"groundbreaking"`, `"seamless"`, `"robust"`) and brochure adjectives (`"vibrant"`, `"renowned"`) with verifiable specifics.
* **Superficial `-ing` clauses:** Remove trailing participle tails (`"highlighting..."`, `"underscoring..."`, `"fostering..."`, `"reflecting..."`) that merely restate the main clause.
* **Vague attributions and boilerplate endings:** Replace `"experts argue"` or `"observers note"` with named sources or direct claims; cut generic `"In summary"` or `"Future prospects"` filler.
* **Decorative formatting:** Strip random bolding on nouns inside body paragraphs, decorative bullet emojis, and repeated `"Bold Phrase:"` bullet spam in narrative sections.

## 2. Lower-Weight Hygiene Checks (Legacy Tells)

* **Overused AI vocabulary:** Flag clusters of `delve`, `tapestry`, `testament`, `realm`, `pivotal`, `underscore`, `showcase`, `intricate`, `meticulous`, `multifaceted`, `fostering`, `leveraging`, `paramount`, `transformative`, and `embark`. Replace with plain equivalents (`examine`, `network`, `evidence`, `field`, `key`, `show`, `present`, `complex`, `careful`, `varied`, `supporting`, `using`, `essential`, `major`, `begin`).
* **Em dashes:** Trim excessive em dashes (`U+2014`) only when they clutter sentence flow; replace with commas, periods, or parentheses.
* **Rule of three and synonym cycling:** Break up reflexive adjective triplets and keep consistent terminology for the same entity across adjacent sentences.
* **Copula avoidance:** Prefer `is`, `are`, and `was` over `serves as` or `stands as`.

## 3. Academic, Technical, and Artifact Checks

* **Chatbot and UI leftovers:** Delete `"Regenerate response"`, `"Copy code"`, `"As an AI language model"`, `"As of my last knowledge update"`, `"Certainly, here is"`, `"Sure, here is"`, `"Here is a revised version"`, `"I hope this helps"`, `"Let me know if you need"`, and `"Please note that"`.
* **Spelling and notation drift:** Standardize US vs. UK spelling (`analyze` vs. `analyse`) and statistical/technical notation (`p-value` vs. `P value`, `PM2.5` vs. subscripts).
* **LaTeX/technical drafts:** Flag missing symbols, misaligned equations, or broken URL line wraps separately from prose style edits.

## Guardrails

* Preserve every **number, statistic, unit, p-value, confidence interval, equation, LaTeX macro, citation, and DOI** verbatim.
* Do not over-sterilize domain-specific terminology or intentional author voice, and do not introduce new AI tells while rewriting.
* When auditing academic submissions where any AI or language tool assisted, remind the author to include a venue-compliant **Declaration of AI Use**.
* Never claim a draft is "AI-written" from style cues alone.