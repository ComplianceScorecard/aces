# ACES Project Context

**Project:** ACES — Automated Compliance Evidence Standard
**Repo:** https://github.com/ComplianceScorecard/aces
**Site:** https://aces.compliancescorecard.com
**Owner:** Compliance Scorecard (tim@compliancescorecard.com)
**Created:** 2026-03-22
**Type:** Open standards / documentation repo
**Stack:** MkDocs + Material theme, GitHub Pages, Apache 2.0

## What ACES Is

An open protocol spec for compliance evidence. NOT a SaaS product. NOT a Laravel app.
Think: OpenAPI spec, OSCAL, or CIS benchmark format — but for compliance evidence exchange.

## Key Decisions Made

- MkDocs + Material chosen over Jekyll/Docusaurus for compliance audience fit
- Apache 2.0 license (open, permissive, good for community standards)
- Community governed, CSC owned — RFC process via GitHub Issues + Discussions
- Domain: aces.compliancescorecard.com (CNAME to GitHub Pages)
- No auth, no database, no backend — pure docs/spec site

## Status (2026-03-22)

- Initial scaffold complete
- Draft spec pages created (schema, scoring, control mapping, MCP protocol)
- GitHub Actions deploy workflow ready
- CNAME configured

## What's NOT Done Yet

- Assets folder (logo, favicon) — MkDocs will warn until these are added
- Actual JSON schema files in /schema/ directory
- Framework mapping tables in /mappings/ directory
- Validator tool (future)
- Reference implementation (future)
- GitHub repo needs to be created and remote added
