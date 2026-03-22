# ACES — Claude Code Instructions

## Project Overview

**Project:** ACES — Automated Compliance Evidence Standard
**Service:** ACES Standard
**GitHub:** https://github.com/ComplianceScorecard/aces
**Site:** https://aces.compliancescorecard.com
**Contact:** tim@compliancescorecard.com
**Copyright:** © 2026 ComplianceRisk.io Inc. dba Compliance Scorecard

## What This Project Is

ACES is an open compliance MCP protocol standard. It defines:
- A machine-readable evidence schema (JSON)
- A control mapping system (evidence → framework controls)
- A scoring model (compliance scores from evidence)
- An MCP protocol (AI-native compliance queries)

This is a **documentation/specification repository**, not a Laravel app. No database, no auth, no backend.

## Tech Stack

| Tool | Purpose |
|------|---------|
| MkDocs + Material | Static site generator for docs |
| GitHub Pages | Hosting |
| GitHub Actions | Auto-deploy on push to main |
| Python | MkDocs toolchain only |
| Markdown | All content |

## Directory Structure

```
aces-csc/
├── docs/                   ← All MkDocs source content (edit these)
│   ├── index.md            ← Home page
│   ├── getting-started.md
│   ├── specification/      ← The actual ACES spec
│   ├── examples/           ← Framework-specific examples
│   ├── contributing.md
│   └── changelog.md
├── mkdocs.yml              ← Site config, nav, theme
├── requirements.txt        ← Python deps (mkdocs-material)
├── CNAME                   ← aces.compliancescorecard.com
├── .github/workflows/      ← GitHub Actions deploy
├── .claude/                ← Claude Code config (this session's memory)
├── claude_wip/             ← Claude working directory (gitignored)
└── tim_wip/                ← Source materials (gitignored)
```

## How to Work on This Project

### Run Locally
```bash
pip install -r requirements.txt
mkdocs serve
# Site live at http://localhost:8000
```

### Build
```bash
mkdocs build
# Output in site/ (gitignored)
```

### Deploy
Push to `main` — GitHub Actions auto-deploys to GitHub Pages.

## Content Guidelines

- All spec content lives in `docs/specification/`
- All examples live in `docs/examples/`
- Use admonitions (`!!! warning`, `!!! note`) for draft/WIP sections
- Keep examples as valid JSON — no ellipsis shortcuts in schema examples
- Changelog updated with every meaningful change

## Claude Code Behavior for This Project

- This is NOT a Laravel project — do not apply PSR-12, Eloquent, or multi-tenant patterns
- Do not create PHP files, migrations, or controllers
- Do not add .env files
- Schema changes should be reflected in both the spec page AND the relevant examples
- Keep spec pages under 400 lines
- All content should be accurate for compliance practitioners (CIS, CMMC, SOC 2 audience)

## Community Standards

- Contributions via GitHub Issues and PRs
- RFC process documented in contributing.md
- Minimum 7-day review for non-trivial spec changes
- Code of conduct: professional, evidence-based discussion
