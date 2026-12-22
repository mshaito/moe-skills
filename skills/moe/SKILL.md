---

## name: moe description: Audit, humanize, and de-AI text using Wikipedia's Signs of AI writing (WP:AISIGNS) and pre-submission academic tell-cleaning rules. Use when the user invokes /moe, asks to audit or humanize text, remove AI writing tells, or rewrite prose to eliminate LLM phrasing, tone, or formatting habits.

# moe

Audit and revise text to eliminate patterns in Wikipedia's *Signs of AI writing* (`WP:AISIGNS`) and common academic copyediting red flags, producing direct, grounded prose.

## When to Use

* The user invokes `/moe` on a draft, paragraph, article, or document.
* The user asks to audit text for AI writing patterns or "tells."
* The user asks to humanize, de-AI, or rewrite prose to remove typical LLM phrasing, tone, or formatting habits.

## Checklist of Patterns to Detect and Fix

1. **Content & Meaning:** Remove inflated significance, symbolic over-interpretation, notability padding, superficial `-ing` clauses, promotional hype, vague attributions, overgeneralization, vague associations, boilerplate outlook sections, and compulsive summaries/hedges.
2. **Vocabulary & Style:**
   * Replace overused AI terms with plain academic/technical equivalents:
     * `delve` -> examine / investigate / explore
     * `tapestry` -> network / pattern / complexity
     * `testament` -> evidence / indicator / proof
     * `realm` -> field / domain / area
     * `pivotal` -> key / central / important
     * `underscore` -> highlight / emphasize / show
     * `showcase` -> present / demonstrate / display
     * `intricate` -> complex / detailed
     * `meticulous` -> careful / systematic / thorough
     * `multifaceted` -> diverse / layered / varied
     * `fostering` -> supporting / promoting / enabling
     * `leveraging` -> using / applying
     * `paramount` -> essential / critical / major
     * `transformative` -> major / substantial / significant
     * `embark` -> begin / initiate / conduct
     * Flag `landscape`, `beacon`, and `crucial` when used as filler.
   * Fix negative parallelisms, rule-of-three triplets, synonym cycling, and copula avoidance (`serves as` -> `is`).
   * Standardize US vs. UK spelling (`analyze` vs. `analyse`) and statistical notation (`p-value` vs. `P value`).
3. **Formatting & Artifacts:**
   * Trim excessive em dashes (`U+2014`); normalize curly quotes when needed; avoid bullet spam and decorative bold/italics/emojis.
   * Strip UI/cutoff artifacts (`"Regenerate response"`, `"Copy code"`, `"As an AI language model"`, `"As of my last knowledge update"`) and openers/closers (`"Certainly, here is"`, `"Sure, here is"`, `"Here is a revised version"`, `"I hope this helps"`, `"Let me know if you need"`, `"Please note that"`).

## Workflow & Guardrails

* Default to auditing and rewriting when text is provided; provide a diagnosis-only list if asked only to audit.
* Preserve every **number, statistic, unit, p-value, confidence interval, citation, and DOI** verbatim in academic/technical drafts.
* Do not over-sterilize domain terms or introduce new AI tells while rewriting.
* For AI-assisted submissions, remind the author to include a journal-compliant **Declaration of AI Use**.