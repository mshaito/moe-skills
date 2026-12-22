# Moe Skills Bundle (/moe, /moe1, /moe2)

Three copyediting and humanizing agent skills for academic manuscripts, technical drafts, and outreach emails. All three act as hygiene and revision aids, not authorship detectors.

## Which Skill to Use

- `/moe` - Baseline WP:AISIGNS audit and cleanup plus academic tell-removal and disclosure reminders.
- `/moe1` - Audit and rewrite with 2025-2026 prose/layout signals, US/UK spelling and notation checks, verbatim numeric/DOI/citation preservation, and a Keep / Changed / Why diff.
- `/moe2` - Two-pass surgical humanizing in place (voice anchors, causal verbs, uneven cadence, minimal paragraph regeneration) with a Keep / Changed / Why diff.

## Repository Layout

~~~text
moe-skills/
├── README.md
├── skills/
│   ├── moe/
│   │   └── SKILL.md
│   ├── moe1/
│   │   └── SKILL.md
│   └── moe2/
│       └── SKILL.md
└── references/
    └── ai-disclosure-templates.md
~~~

## Installation

### GitHub Copilot (Repo-Scoped)

~~~bash
mkdir -p .github/skills
cp -R skills/moe skills/moe1 skills/moe2 .github/skills/
~~~

### GitHub Copilot (Personal / All Repos)

~~~bash
mkdir -p ~/.copilot/skills
cp -R skills/moe skills/moe1 skills/moe2 skills/remove-ai-marks ~/.copilot/skills/
~~~

### ChatGPT Users

ChatGPT does not auto-load a `.github/skills/` folder tree. Paste the target skill rules into a dedicated Project (preferred over global Custom Instructions) or prepend them on demand for a single draft.

## Skills

- `remove-ai-marks` (`/remove-claude-marks`, `skills/remove-ai-marks/SKILL.md`): Multi-vendor provenance & metadata hygiene (Layer A Unicode, Layer B rewrite/watermark reduction, and container/C2PA cleanup). Thin client—requires the HTTP service (`WATERMARKS_SERVICE_URL`, default `http://127.0.0.1:8765`); `service/` and `references/` are not duplicated inside the skill folder.

## Guardrails

- Preserve numbers, statistics, units, p-values, confidence intervals, equations, LaTeX macros, citations, and DOIs verbatim.
- Do not over-sterilize domain terminology or introduce new AI tells during rewrites.
- Include a venue-compliant Declaration of AI Use whenever an LLM assisted with a submission.
<<<<<<< HEAD



=======
>>>>>>> b1178b0 (Fix README.md skills section and Copilot copy path)
