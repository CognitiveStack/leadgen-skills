# leadgen-skills

CogStack B2C lead generation skills — scraping, classification, enrichment, and webhook submission for the [cogstack-leadgen](https://github.com/CognitiveStack/cogstack-leadgen) pipeline.

## Skills

| Skill | Purpose |
|---|---|
| `leadgen-pipeline` | Orchestrator chaining scrape → classify → enrich → submit |
| `leadgen-scraper` | Source-specific scrapers (Gumtree via Scrapling, HelloPeter via Exa+DynamicFetcher) |
| `lead-classifier` | Classifies scraped rows as BUYER vs OTHER for vehicle tracking outreach |
| `leadgen-search` | Enrichment via Exa for missing names/phones |
| `webhook-submit` | Sends final leads to n8n webhook → Notion |

## Layout
.claude/skills/
├── lead-classifier/
├── leadgen-pipeline/
├── leadgen-scraper/
├── leadgen-search/
└── webhook-submit/

## Symlink convention

This repo is consumed via per-skill symlinks at `~/ugolino/.claude/skills/`:

```bash
for skill in lead-classifier leadgen-pipeline leadgen-scraper leadgen-search webhook-submit; do
  ln -sfn ~/leadgen-skills/.claude/skills/$skill ~/ugolino/.claude/skills/$skill
done
```

Generic skills (e.g., `agent-browser`, `e2e-test`) live in [claude-code-template](https://github.com/journeyman33/claude-code-template) and are symlinked from there.

## History

This repo has fresh history starting from the recovered file state. The original 6-commit development history is preserved at:

> [`journeyman33/claude-code-template`](https://github.com/journeyman33/claude-code-template) → branch [`leadgen-recovery`](https://github.com/journeyman33/claude-code-template/tree/leadgen-recovery)

The leadgen-recovery branch captures commits `caaf2c8` through `33014ee` (April 2026), which were orphaned during a "myworkshop-clean" merge in claude-code-template. This repo is the canonical home going forward.

## Stack

- Python 3.12+ (managed via `uv`)
- Scrapling for Gumtree
- Exa + DynamicFetcher for HelloPeter
- httpx + Pydantic for n8n webhook submission

## Status

Recovered and rehomed: 2026-05-06. Awaiting conversion-rate measurement work and source decision per [tomorrow's PRD scope](#).
