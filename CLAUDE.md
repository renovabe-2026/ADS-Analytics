# CLAUDE.md

## Project Overview

Claude Ads is a comprehensive paid advertising audit and optimization skill for Claude Code. It provides 190 audit checks across Google Ads, Meta Ads, YouTube Ads, LinkedIn Ads, TikTok Ads, and Microsoft Ads with industry-specific templates and parallel subagent delegation.

This is a content-based skill distribution — primarily Markdown skill definitions, reference data, and agent specs installed into `~/.claude/skills/` and `~/.claude/agents/`.

## Repository Structure

```
ads/                    Main orchestrator skill + 12 RAG reference files + research sources
skills/                 12 specialized sub-skills (ads-audit, ads-google, ads-meta, etc.)
  ads-plan/assets/      11 industry-specific templates (saas, ecommerce, local-service, etc.)
agents/                 6 parallel audit agents (audit-google, audit-meta, audit-creative, etc.)
scripts/                3 optional Python utilities (Playwright-based landing page analysis)
research/               Background research documents
assets/                 Banner image and demo GIF
```

## Architecture

- **Orchestrator pattern**: `/ads` routes commands to 12 specialized sub-skills
- **Parallel subagent delegation**: Full audits (`/ads audit`) spawn 6 agents concurrently
- **RAG pattern**: Reference files in `ads/references/` load on-demand, not all at startup
- **Hierarchical scoring**: 190 checks weighted by severity (Critical 5x, High 3x, Medium 1.5x, Low 0.5x) and category

## Key Files

| Path | Purpose |
|------|---------|
| `ads/SKILL.md` | Main orchestrator skill definition and routing logic |
| `ads/references/scoring-system.md` | Health score weighted algorithm |
| `ads/references/benchmarks.md` | Industry benchmarks by platform |
| `skills/*/SKILL.md` | Individual sub-skill definitions |
| `agents/audit-*.md` | Parallel audit agent specifications |
| `install.sh` / `install.ps1` | Installation scripts |
| `uninstall.sh` / `uninstall.ps1` | Uninstallation scripts |
| `requirements.txt` | Optional Python deps for landing page analysis |

## Installation & Usage

No build step required. Installation copies skill/agent Markdown files to `~/.claude/`:

```bash
./install.sh          # Unix/macOS/Linux
.\install.ps1         # Windows PowerShell
```

Usage within Claude Code:

```
/ads audit            Full multi-platform audit (spawns 6 parallel agents)
/ads google           Google Ads deep analysis
/ads meta             Meta Ads deep analysis
/ads youtube          YouTube Ads analysis
/ads linkedin         LinkedIn Ads analysis
/ads tiktok           TikTok Ads analysis
/ads microsoft        Microsoft/Bing Ads analysis
/ads creative         Cross-platform creative audit
/ads landing          Landing page assessment
/ads budget           Budget and bidding review
/ads plan <type>      Strategic planning (saas, ecommerce, local-service, etc.)
/ads competitor       Competitor analysis
```

## Development Guidelines

### No Build/Test Pipeline

This project has no automated build, test, or lint pipeline. Quality is validated manually through skill execution against reference data.

### Editing Skills and References

- Skill definitions are in `SKILL.md` files using Claude Code skill frontmatter (YAML between `---` delimiters)
- Sub-skills set `user-invocable: false` to avoid menu clutter — only the main orchestrator is user-invocable
- Agent frontmatter uses only official Claude Code spec fields: `name`, `description`, `model`, `maxTurns`, `tools`
- Reference files follow structured Markdown formats with check IDs (e.g., G1-G74, M1-M46, L1-L25, T1-T25, MS1-MS20)

### Audit Check Totals

| Platform | Checks | Reference File |
|----------|--------|----------------|
| Google Ads | 74 | `ads/references/google-audit.md` |
| Meta Ads | 46 | `ads/references/meta-audit.md` |
| LinkedIn Ads | 25 | `ads/references/linkedin-audit.md` |
| TikTok Ads | 25 | `ads/references/tiktok-audit.md` |
| Microsoft Ads | 20 | `ads/references/microsoft-audit.md` |
| **Total** | **190** | |

If adding or removing checks, update the count in `README.md`, `ads/SKILL.md`, `CHANGELOG.md`, and `ads/references/scoring-system.md`.

### Quality Gates (Hard Rules)

These rules must never be contradicted in any skill, agent, or reference:
- Never recommend Broad Match without Smart Bidding (Google)
- 3x Kill Rule: flag CPA >3x target for immediate pause
- Budget sufficiency: Meta ≥5x CPA/ad set, TikTok ≥50x CPA/ad group
- Learning phase protection: no edits during active learning
- Compliance: auto-check Special Ad Categories (housing/credit/finance)

### Scoring System

- Severity multipliers: Critical 5.0x, High 3.0x, Medium 1.5x, Low 0.5x
- Category-based weights vary by platform (e.g., Google: 25% conversion tracking, 20% wasted spend)
- A-F grade bands: A=90-100, B=75-89, C=60-74, D=40-59, F=<40
- Cross-platform aggregate weighted by budget share

### Python Scripts (Optional)

The `scripts/` directory contains optional utilities for live landing page analysis. Dependencies are in `requirements.txt` (Python 3.10+, Playwright). These are not required for core skill functionality.

### Conventions

- Version follows [Semantic Versioning](https://semver.org/)
- Changelog follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
- Generated reports (e.g., `*-REPORT.md`, `*-ACTION-PLAN.md`) are gitignored — never commit them
- `.gitattributes` overrides GitHub language detection to show Markdown (not PowerShell)
