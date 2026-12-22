
### Write, finish the rebase, and push

```bash
cd ~/Projects/moe-skills

cat <<'EOF' > README.md
# Moe Skills Bundle (`/moe`, `/moe1`, `/moe2`, `/remove-ai-marks`)

Copyediting, humanizing, and provenance-hygiene agent skills for academic manuscripts, technical drafts, and outreach emails. All skills act as hygiene and revision aids, not authorship detectors.

## Which Skill to Use

- **`/moe`** — Baseline `WP:AISIGNS` audit and cleanup plus academic tell-removal and disclosure reminders.
- **`/moe1`** — Audit and rewrite with 2025–2026 prose/layout signals, US/UK spelling and notation checks, verbatim numeric/DOI/citation preservation, and a **Keep / Changed / Why** diff.
- **`/moe2`** — Two-pass surgical humanizing in place (voice anchors, causal verbs, uneven cadence, minimal paragraph regeneration) with a **Keep / Changed / Why** diff.
- **`/remove-ai-marks`** (alias: `/remove-claude-marks`) — Multi-vendor provenance and metadata hygiene (Layer A invisible Unicode, Layer B rewrite/watermark reduction, and container/C2PA cleanup). Thin client—requires the HTTP service (`WATERMARKS_SERVICE_URL`, default `http://127.0.0.1:8765`); `service/` and `references/` are not duplicated inside the skill folder.

## Repository Layout

```text
moe-skills/
├── README.md
├── skills/
│   ├── moe/
│   │   └── SKILL.md
│   ├── moe1/
│   │   └── SKILL.md
│   ├── moe2/
│   │   └── SKILL.md
│   └── remove-ai-marks/
│       └── SKILL.md
└── references/
    └── ai-disclosure-templates.md
