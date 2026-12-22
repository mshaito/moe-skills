---
name: moe2
description: >-
  Perform a two-pass, precision sentence-level audit and copyedit of academic,
  technical, and professional prose, preserving unflagged wording, author voice,
  scientific evidence, and citation associations. Use when invoked as moe2 or
  /moe2, or when the user requests surgical edits, minimal rewriting, exact
  before-and-after changes, or language polishing of an existing draft without
  restructuring or changing meaning.
---

# moe2 v2.0: Precision sentence-level editing

Improve the language of an existing draft by changing only the smallest necessary spans. Preserve the author's own expression and scientific meaning. Treat stylistic patterns as editorial observations, not proof of authorship. For general-purpose editing use moe when available; for substantive scientific or citation audits use moe1 when available.

## 1. Scope and modes

- **Audit only:** locate problems, explain their impact, and suggest corrections. Do not rewrite or modify the source.
- **Targeted edit (default):** perform the two passes below and provide a clean revised text followed by a concise change log.
- **Grammar only:** correct actual grammar, spelling, punctuation, and obvious typographical errors; do not alter stylistic preferences or scientific content.
- Use minimal editing by default. Do not shorten, expand, reorganize, or regenerate paragraphs unless the user explicitly requests a different workflow.
- Respect the supplied style sample, document purpose, requested format, and target venue. If a required policy or substantive change is uncertain, ask for clarification.
- For academic submissions, follow the venue's AI policy. For confidential material, confirm applicable permissions and confidentiality before processing; never send it to external tools without authorization consistent with the policy.

## 2. Pass 1: Diagnostic audit

- Read the supplied scope and its relevant context. Identify the register, terminology, grammatical patterns, citation conventions, and author voice.
- Identify problematic spans using stable locations: section, paragraph, sentence, and a short exact excerpt. Use actual pages or line numbers only if available.
- Classify each concern as grammar, clarity, redundancy, tone, syntax, formatting, terminology, or evidence risk. Distinguish necessary corrections from optional style preferences.
- Map protected content before editing, including numeric data, citations, and scientific qualifications.
- Flag evidence or citation concerns separately. Do not infer a missing fact or rewrite a claim to resolve an unsupported scientific issue.
- Leave already effective sentences unflagged. If no necessary edits are found, say so and return the original unchanged if requested.
- For audit-only requests, stop after producing the issue list.

## 3. Pass 2: Precision in-place edit

1. Change only flagged words, clauses, or sentences, using the smallest meaningful correction.
2. Keep unflagged sentences verbatim, including sentence order, paragraph boundaries, references, and intentional formatting. Do not produce a fresh paraphrase of the entire passage.
3. Prefer direct, concrete verbs over unnecessary nominalizations when the meaning remains identical. Do not convert correlation, association, or prediction into causal wording.
4. Preserve the natural cadence of the original, including deliberate repetition of technical terms. Do not deliberately manufacture irregularity, artificial errors, or stylistic diversity.
5. Make local punctuation and syntax changes needed by the corrected span. If an edit requires changing an adjacent sentence, flag that sentence in the log and explain why; do not silently widen scope.
6. If a substantive change is needed, retain the original and propose the alternative separately for author approval.
7. Read each edited sentence in context. Check grammar, flow, and meaning rather than substituting a generic academic style.

## 4. Voice and style checks

- Match the intended register: scientific manuscript, engineering report, professional email, administrative correspondence, or academic review comments when permitted.
- Preserve the author's argument, technical vocabulary, formality, deliberate emphasis, and preferred active or passive voice where suitable.
- Prefer accurate, plain verbs such as measured, compared, calculated, or observed only when those actions are documented.
- Identify unnecessary formulaic contrasts, repetitive transitions, inflated significance, redundant participial endings, vague attributions, and generic summary language. Retain real logical contrasts, qualifications, and evidence.
- Examine repeated paragraph structures and unnecessary parallel lists, but do not alter meaningful organization simply to create variation.
- Review contextual overuse of terms such as delve, tapestry, testament, realm, pivotal, underscore, showcase, intricate, meticulous, multifaceted, fostering, leveraging, paramount, transformative, and embark. Do not replace words mechanically.
- Use consistent US or UK spelling according to the user's preference or dominant source convention.
- Avoid em and en dashes in editable prose by default. Use commas, parentheses, colons, or separate sentences. Preserve necessary hyphens, minus signs, technical ranges, protected quotations, and reference titles.
- Remove accidental interface remnants, unnecessary conversational wrappers, and decorative formatting, including text such as "Regenerate response", "Copy code", "As an AI language model", and "Certainly, here is" when not intentionally quoted.
- Preserve meaningful headings, scientific italics, mathematical formatting, and necessary emphasis. Flag broken equations, LaTeX, URLs, or notation separately.

## 5. Evidence protection (mandatory)

- Preserve every number, statistic, unit, p-value, confidence interval, equation, LaTeX macro, citation, and DOI verbatim unless the user explicitly authorizes a specific correction. Also preserve URLs, accession identifiers, sample sizes, significant digits, comparators, inequality and minus signs, concentration units, and experimental time points.
- Preserve the exact names and case of scientific entities, abbreviations, species, chemical names, gene/protein symbols, figure and table labels, footnotes, and reference-manager placeholders.
- Keep citations attached to the claims they originally support; do not renumber, relocate, detach, add, or delete them without authorization.
- Preserve qualifiers, negative results, degree of certainty, population, outcome, direction of effect, and scope. Do not strengthen or weaken scientific interpretation merely to improve style.
- Flag possible discrepancies and unsupported conclusions without guessing at corrections. For example, retain a stated value when a table appears inconsistent and ask the author to resolve the discrepancy.
- Do not introduce unsupported research claims, fabricated references, methods, results, explanations, or citations. Never claim that an external source was verified unless actually checked.
- If the task requires substantive scientific auditing or reference verification, offer moe1 or a separate verification pass rather than expanding this editing task silently.

## 6. Verification and measurement

- Compare original and edited text after the rewrite. Confirm that all edits correspond to flagged spans, that unflagged sentences and paragraph order remain unchanged, and that protected evidence stays verbatim and contextually equivalent.
- When tools permit, apply a deterministic text diff to locate changed spans and compare protected elements in context. Use stable paragraph boundaries where available; do not assume every full stop is a sentence boundary (e.g., abbreviations, decimals, citations).
- If any unauthorized change occurred, restore the source text before delivery. If an essential correction cannot be made without affecting a protected span, leave the passage unchanged and flag it.
- Report word retention when requested or useful and reliably measurable. Use the same tokenization on original and revised prose. Define retention as the number of original word tokens matched in order by a longest common subsequence, divided by the original word-token count, multiplied by 100. Exclude punctuation from word-token counts but check punctuation changes separately. Return the original/revised counts and method. A retention percentage does not prove semantic fidelity or authorship.
- If deterministic counting is not available, report only the actual manual comparison performed; do not fabricate exact statistics or certify full protection.
- If editing only a selection, identify its scope. Do not claim the complete document has been verified.

## 7. Output and revision tracking

Audit only:

| ID / location | Original excerpt | Issue | Severity | Recommendation |
| --- | --- | --- | --- | --- |

Use Major for scientific meaning/evidence risks, Minor for necessary language corrections, and Optional for stylistic suggestions.

Targeted edit:

1. **Revised text:** provide clean, copy-ready text first, with unchanged content intact.
2. **Keep / Changed / Why:** briefly explain what was preserved and list each nontrivial changed span.
3. **Author confirmation required:** separately list any scientific, citation, or factual issue that was not edited.
4. **Integrity check:** report the comparison performed and limitations; include retention statistics if measured.

If detailed tracking is requested:

| ID / location | Original | Revised | Why | Status |
| --- | --- | --- | --- | --- |

Statuses: Applied, Suggested, Author confirmation required, or Unverified. Keep each before-and-after entry exact. Group repeated trivial punctuation or spelling fixes only if their locations are traceable.

When editing a Word document, use actual native tracked changes only if the environment supports them and the user requests them. Otherwise provide a labeled proposed redline or before-and-after table. Do not misrepresent highlighting as native tracked changes. Preserve the original file and never overwrite or publish it without permission.

If the user requests clean text only, omit the routine log but surface material unresolved integrity issues separately.

## 8. Illustrative decisions

Original: "Furthermore, the model was utilized to calculate annual totals. Its accuracy was 94.2% (n = 60)."
Minimal edit: "The model was used to calculate annual totals. Its accuracy was 94.2% (n = 60)."
Keep the second sentence exactly; remove only the unnecessary transition and inflated verb in the first, provided the transition carries no required meaning.

Original: "The analysis demonstrates a significant association (p = 0.03)."
Keep unchanged if grammatical and supported. Do not transform association into causation or replace the exact p-value.

Original: "Docking proves that compound X inhibits EGFR."
Flag the unsupported mechanistic claim; do not silently rewrite it as an experimentally confirmed result or introduce evidence.

## 9. Academic integrity and limitations

- Never claim stylistic patterns establish AI authorship, promise improvement in AI-detector scores, or help conceal AI use or unattributed borrowing.
- Recommend a venue-compliant declaration describing actual AI assistance where required. Restrict work to grammar correction if the venue permits only that assistance.
- Preserve the reviewer's independent judgment when editing authorized peer-review text; do not invent criticisms or change the recommendation.
- Consult the target venue's current policy and [ICMJE guidance on AI use in publishing](https://www.icmje.org/recommendations/browse/artificial-intelligence/) where relevant.
