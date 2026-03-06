# ADS Analytics — Claude Code Configuration

## Overview

This project provides a comprehensive paid advertising audit and optimization system powered by Claude Code. It includes **14 skills** (slash commands) and **6 specialized subagents** that work together to analyze ad accounts across all major platforms.

---

## How to Use

Type any command below in Claude Code and press Enter. You don't need autocomplete — just type the full command.

---

## Skills (Slash Commands)

### `/ads` — Main Orchestrator

The central command that routes to all sub-skills. Use this as your entry point.

| Command | What It Does |
|---------|-------------|
| `/ads audit` | Full multi-platform audit with parallel subagent delegation |
| `/ads google` | Google Ads deep analysis (Search, PMax, YouTube) |
| `/ads meta` | Meta Ads deep analysis (FB, IG, Advantage+) |
| `/ads youtube` | YouTube Ads specific analysis |
| `/ads linkedin` | LinkedIn Ads deep analysis (B2B, Lead Gen) |
| `/ads tiktok` | TikTok Ads deep analysis (Creative, Shop, Smart+) |
| `/ads microsoft` | Microsoft/Bing Ads deep analysis (Copilot, Import) |
| `/ads creative` | Cross-platform creative quality audit |
| `/ads landing` | Landing page quality assessment |
| `/ads budget` | Budget allocation and bidding strategy review |
| `/ads plan <type>` | Strategic ad plan with industry templates |
| `/ads competitor` | Competitor ad intelligence analysis |

---

### `/ads audit` — Full Multi-Platform Audit

**What it does:** Runs a complete audit across all active ad platforms (Google, Meta, LinkedIn, TikTok, Microsoft) using 6 parallel subagents. Generates an Ads Health Score (0-100) per platform and aggregate.

**Process:**
1. Collects account data (exports, screenshots, or manual input)
2. Detects business type automatically
3. Identifies active platforms
4. Delegates to 6 subagents in parallel
5. Calculates per-platform and aggregate scores
6. Generates prioritized action plan with Quick Wins

**Output files:**
- `ADS-AUDIT-REPORT.md` — Comprehensive multi-platform findings
- `ADS-ACTION-PLAN.md` — Prioritized recommendations
- `ADS-QUICK-WINS.md` — Items fixable in <15 minutes

**Scoring weights:**
| Platform | Conversion | Waste | Structure | Keywords | Ads/Creative | Settings/Audience |
|----------|-----------|-------|-----------|----------|-------------|------------------|
| Google | 25% | 20% | 15% | 15% | 15% | 10% |
| Meta | 30% (Pixel) | — | 20% | — | 30% | 20% (Audience) |
| LinkedIn | 25% (Tech) | — | — | — | 20% | 25% (Audience) + 15% (Lead Gen) + 15% (Budget) |
| TikTok | 25% (Tech) | — | 15% | — | 30% | 20% (Bidding) + 10% (Perf) |
| Microsoft | 25% (Tech) | — | 20% | — | 20% | 20% (Syndication) + 15% (Settings) |

**Grading:**
| Grade | Score | Action |
|-------|-------|--------|
| A | 90-100 | Minor optimizations only |
| B | 75-89 | Some improvement opportunities |
| C | 60-74 | Notable issues need attention |
| D | 40-59 | Significant problems |
| F | <40 | Urgent intervention required |

---

### `/ads google` — Google Ads Deep Analysis

**What it does:** Evaluates **74 checks** across 6 categories for Google Ads accounts including Search, Performance Max, Display, YouTube, and Demand Gen campaigns.

**Categories:**
- **Conversion Tracking (25%)** — gtag.js, Enhanced Conversions, Consent Mode v2, attribution model
- **Wasted Spend (20%)** — Search Terms, negative keywords, Broad Match + Smart Bidding, geo targeting
- **Account Structure (15%)** — Campaign organization, ad group theming, RSA count, PMax structure
- **Keywords (15%)** — Match type strategy, Quality Score (target >= 7), cannibalization, impression share
- **Ads (15%)** — RSA headlines (>= 8), ad strength (Good+), extensions (sitelinks, callouts), PMax assets
- **Settings (10%)** — Bid strategy, budget pacing, ad schedule, device bids, location targeting

**PMax Deep Dive:** Asset group diversity, audience signals, URL expansion, brand exclusions, search themes

**Key Thresholds:**
| Metric | Pass | Warning | Fail |
|--------|------|---------|------|
| Quality Score | >= 7 | 5-6 | < 5 |
| CTR (Search) | >= 6.66% | 3-6.66% | < 3% |
| CVR (Search) | >= 7.52% | 3-7.52% | < 3% |
| Wasted Spend | < 10% | 10-20% | > 20% |
| Ad Strength | Good+ | Average | Poor |

**Output:** `GOOGLE-ADS-REPORT.md`

---

### `/ads meta` — Meta Ads Deep Analysis

**What it does:** Evaluates **46 checks** across 4 categories for Facebook and Instagram advertising, including Advantage+ assessment.

**Categories:**
- **Pixel / CAPI Health (30%)** — Pixel, Conversions API, event deduplication (>= 90%), EMQ (>= 8.0), AEM
- **Creative (30%)** — Format diversity (>= 3), creatives per ad set (>= 5), fatigue detection, video specs, UGC
- **Account Structure (20%)** — CBO vs ABO, campaign consolidation, Learning Limited (< 30%), budget per ad set (>= 5x CPA)
- **Audience & Targeting (20%)** — Frequency caps, Custom/Lookalike audiences, Advantage+ Audience, exclusions

**Advantage+ Assessment:** ASC, Advantage+ Audience, Creative enhancements, Placements

**EMQ Guide:**
| EMQ Score | Status | Action |
|-----------|--------|--------|
| 8.0-10.0 | Excellent | Maintain |
| 6.0-7.9 | Good | Add more customer_information |
| 4.0-5.9 | Fair | Implement CAPI |
| < 4.0 | Poor | Critical: CAPI + Enhanced Matching |

**Output:** `META-ADS-REPORT.md`

---

### `/ads youtube` — YouTube Ads Analysis

**What it does:** Analyzes YouTube ad campaigns across all formats: Skippable In-Stream, Non-Skippable, Bumper, Shorts, and Demand Gen.

**What it evaluates:**
- **Creative Quality (30%)** — Hook analysis (first 5s), production quality, subtitles, creative volume (>= 3 variations)
- **Campaign Setup (25%)** — Campaign type selection, bidding strategy, format-specific settings
- **Audience Targeting (25%)** — Custom Intent, In-Market, Affinity, Customer Match, frequency capping
- **Measurement (20%)** — View rate, CPV, VTR, Brand Lift, view-through conversions

**Key Benchmarks:**
| Metric | Benchmark |
|--------|-----------|
| View Rate (skippable) | >= 15% |
| CPV (skippable) | $0.01-0.10 |
| CPM (non-skip) | $6-15 |
| CTR (Demand Gen) | >= 0.5% |

**Output:** `YOUTUBE-ADS-REPORT.md`

---

### `/ads linkedin` — LinkedIn Ads Deep Analysis

**What it does:** Evaluates **25 checks** for B2B advertising on LinkedIn, including Thought Leader Ads, ABM, and predictive audiences.

**Categories:**
- **Technical Setup (25%)** — Insight Tag, CAPI (2025), conversion events
- **Audience Targeting (25%)** — Job title targeting, company size, seniority, ABM lists, predictive audiences
- **Creative Quality (20%)** — Thought Leader Ads (>= 30% budget), format diversity, video ads, refresh cadence
- **Lead Gen & Performance (15%)** — Lead Gen Form (<= 5 fields, 13% CVR benchmark), CRM sync, A/B testing
- **Bidding & Budget (15%)** — CPS for Messages, Max Delivery for Content, daily budget >= $50

**Thought Leader Ads:** CPC $2.29-$4.14 vs $13.23 standard. CTR 2-3x higher.

**Output:** `LINKEDIN-ADS-REPORT.md`

---

### `/ads tiktok` — TikTok Ads Deep Analysis

**What it does:** Evaluates **25 checks** with emphasis on creative-first strategy, safe zone compliance, Smart+ campaigns, and TikTok Shop.

**Categories:**
- **Creative Quality (30%)** — >= 6 creatives/ad group, 9:16 vertical, native-looking, hook in 1-2s, Spark Ads, safe zone
- **Technical Setup (25%)** — Pixel, Events API + ttclid passback, standard events
- **Bidding & Budget (20%)** — Lowest Cost vs Cost Cap, daily budget >= 50x CPA, learning phase >= 50 conv/week
- **Structure & Settings (15%)** — Prospecting/retargeting split, Smart+ campaigns, Search Ads Toggle
- **Performance (10%)** — CTR >= 1.0%, 3x Kill Rule, watch time >= 6s

**Safe Zone:** X:40-940px, Y:150-1470px (900x1320px usable area)

**Smart+ Stats:** 42% adoption, 1.41-1.67 ROAS average

**Output:** `TIKTOK-ADS-REPORT.md`

---

### `/ads microsoft` — Microsoft/Bing Ads Deep Analysis

**What it does:** Evaluates **20 checks** with focus on Google import validation, Copilot integration, and cost advantage assessment.

**Categories:**
- **Technical Setup (25%)** — UET tag, Enhanced Conversions, Google import validation
- **Syndication & Bidding (20%)** — Search partners, Audience Network, bids 20-35% lower than Google
- **Campaign Structure (20%)** — Mirrors Google, budget proportional (20-30% of Google), LinkedIn profile targeting
- **Creative & Extensions (20%)** — RSA, Multimedia Ads, Action Extension, Filter Link Extension
- **Settings & Performance (15%)** — Copilot chat placement (73% CTR lift), native conversion goals

**Copilot Checkout:** Launched Jan 2026 — in-chat purchase capability

**Bing Demographics:** Older (35-65+), higher income, desktop-heavy, enterprise users

**Output:** `MICROSOFT-ADS-REPORT.md`

---

### `/ads creative` — Cross-Platform Creative Audit

**What it does:** Audits creative quality across all platforms for format diversity, fatigue signals, platform-native compliance, and production priorities.

**What it evaluates per platform:**
- **Google** — RSA quality, ad strength, extensions, PMax assets, YouTube video
- **Meta** — Format diversity (>= 3), creative volume (>= 5/ad set), fatigue (CTR drop > 20%), UGC
- **LinkedIn** — Thought Leader Ads, format diversity, video, refresh cadence (4-6 weeks)
- **TikTok** — >= 6 creatives, 9:16 vertical, native content, safe zone, Spark Ads, trending audio
- **Microsoft** — RSA completeness, Multimedia Ads, Bing-optimized copy

**Refresh Cadence:**
| Platform | Recommended Refresh |
|----------|-------------------|
| Google Search | Every 8-12 weeks |
| Meta | Every 2-4 weeks |
| LinkedIn | Every 4-6 weeks |
| TikTok | Every 5-7 days |
| Microsoft | Every 8-12 weeks |
| YouTube | Every 4-8 weeks |

**Output:** `CREATIVE-AUDIT-REPORT.md`

---

### `/ads landing` — Landing Page Assessment

**What it does:** Evaluates landing page quality for ad campaigns across message match, page speed, mobile experience, trust signals, and form optimization.

**What it evaluates:**
- **Message Match** — Headline, offer, CTA, visual, and keyword alignment between ad and page
- **Page Speed** — LCP < 2.5s, FID/INP < 100ms, CLS < 0.1, page weight < 2MB
- **Mobile Experience** — Tap targets >= 48px, font >= 16px, full-width CTA, no horizontal scroll
- **Trust Signals** — Social proof, security badges, testimonials, certifications
- **Form Optimization** — Field count vs CVR impact, multi-step forms, inline validation

**Output:** `LANDING-PAGE-REPORT.md`

---

### `/ads budget` — Budget & Bidding Strategy

**What it does:** Reviews budget allocation and bidding strategy across all platforms using the 70/20/10 rule, 3x Kill Rule, and 20% Scaling Rule.

**Key frameworks:**
- **70/20/10 Rule** — 70% proven channels, 20% scaling, 10% testing
- **3x Kill Rule** — Pause any campaign with CPA > 3x target
- **20% Scaling Rule** — Never increase budget by more than 20% at a time
- **MER (Marketing Efficiency Ratio)** — Total Revenue / Total Marketing Spend

**Bidding decision trees per platform:**
- Google: Maximize Clicks -> Maximize Conversions -> Target CPA -> Target ROAS
- Meta: Lowest Cost (volume) / Cost Cap (efficiency) / Bid Cap (control)
- LinkedIn: CPS (Messages) / Max Delivery (Content) / Manual CPC (budget control)
- TikTok: Lowest Cost (volume) / Cost Cap (efficiency)
- Microsoft: Mirror Google but bid 20-35% lower

**Output:** `BUDGET-STRATEGY-REPORT.md`

---

### `/ads plan <business-type>` — Strategic Ad Planning

**What it does:** Creates a complete strategic advertising plan with industry-specific templates, campaign architecture, budget planning, creative strategy, and phased implementation roadmap.

**Supported business types:** SaaS, E-commerce, Local Service, B2B Enterprise, Info Products, Mobile App, Real Estate, Healthcare, Finance, Agency

**Phases:**
1. **Foundation (Weeks 1-2)** — Tracking setup, campaign structure, initial audiences, creative production
2. **Launch (Weeks 3-4)** — Primary platforms first, conservative budgets, daily monitoring
3. **Optimize (Weeks 5-8)** — Data analysis, bidding adjustments, kill underperformers, launch secondary platforms
4. **Scale (Weeks 9-12)** — Scale winners (20% rule), expand to testing platforms, advanced strategies

**Output files:** `ADS-STRATEGY.md`, `CAMPAIGN-ARCHITECTURE.md`, `BUDGET-PLAN.md`, `CREATIVE-BRIEF.md`, `TRACKING-SETUP.md`, `IMPLEMENTATION-ROADMAP.md`

---

### `/ads competitor` — Competitor Intelligence

**What it does:** Analyzes competitor ad presence across all platforms using free intelligence sources (Google Ads Transparency Center, Meta Ad Library, LinkedIn Ad Library, TikTok Creative Center).

**Analysis framework:**
1. **Ad Copy Analysis** — Headlines, CTAs, offers, tone, USPs, pain points
2. **Creative Strategy** — Formats, visual style, video approach, volume, refresh frequency
3. **Messaging Themes** — Comparative matrix across competitors
4. **Keyword Intelligence** — Brand bidding, keyword overlap, gaps, match types
5. **Spend Estimation** — Directional spend estimates from auction insights

**Gap identification:** Platform gaps, messaging gaps, audience gaps, creative gaps

**Output files:** `COMPETITOR-INTELLIGENCE-REPORT.md`, `COMPETITIVE-GAPS.md`

---

## Subagents (Autonomous Specialists)

These agents run automatically when `/ads audit` is executed. They work in parallel to speed up the full audit.

### `audit-google` — Google Ads Specialist

**Model:** Sonnet | **Max Turns:** 20

Analyzes conversion tracking, wasted spend, account structure, keywords, Quality Score, ad assets, PMax, bidding, and settings. Runs all **74 checks** (G01-G74) from the Google audit checklist.

**Critical checks (5.0x multiplier):** G42 (conversions defined), G43 (Enhanced Conversions), G45 (Consent Mode v2), G13 (search term audit), G14 (negative keywords), G17 (no Broad Match + Manual CPC), G05 (brand separation)

**Output:** `google-audit-results.md`

---

### `audit-meta` — Meta Ads Specialist

**Model:** Sonnet | **Max Turns:** 20

Analyzes Pixel/CAPI health, EMQ scores, creative diversity and fatigue, account structure, learning phase, audience targeting, and Advantage+ campaigns. Runs all **46 checks** (M01-M46).

**Critical checks (5.0x multiplier):** M01 (Pixel installed), M02 (CAPI active), M03 (event dedup >= 90%), M04 (EMQ >= 8.0), M25 (creative diversity >= 3 formats), M28 (fatigue detection), M13 (Learning Limited < 30%)

**Output:** `meta-audit-results.md`

---

### `audit-creative` — Creative Quality Specialist

**Model:** Sonnet | **Max Turns:** 20

Audits ad creative across LinkedIn, TikTok, and Microsoft for format diversity, fatigue signals, platform-native content, and spec compliance. Runs **21 checks** (L10-L13, T05-T10, T20-T25, MS11-MS13, MS19-MS20).

**Focus areas:** TikTok safe zone compliance, vertical video format, native content style, Spark Ads adoption, LinkedIn Thought Leader Ads, Microsoft Multimedia Ads

**Output:** `creative-audit-results.md`

---

### `audit-tracking` — Conversion Tracking Specialist

**Model:** Sonnet | **Max Turns:** 20

Audits pixel installation, server-side tracking, event configuration, and attribution across LinkedIn, TikTok, and Microsoft. Runs **7 checks** (L01-L02, T01-T02, MS01-MS03) plus cross-platform consistency assessment.

**Key focus:** Server-side tracking (CAPI/Events API/Enhanced Conversions) — without it, 30-40% data loss post-iOS 14.5. TikTok ttclid passback is critical for attribution accuracy.

**Output:** `tracking-audit-results.md`

---

### `audit-budget` — Budget & Bidding Specialist

**Model:** Sonnet | **Max Turns:** 20

Audits budget allocation, bidding strategies, learning phase health, audience targeting, and campaign structure across LinkedIn, TikTok, and Microsoft. Runs **24 checks** (L03-L09, L16-L17, T03-T04, T11-T16, MS04-MS10).

**Key frameworks:** 70/20/10 allocation rule, 3x Kill Rule, 20% Scaling Rule, budget sufficiency per platform

**Output:** `budget-audit-results.md`

---

### `audit-compliance` — Compliance & Performance Specialist

**Model:** Sonnet | **Max Turns:** 20

Audits regulatory compliance, ad policies, privacy requirements, campaign settings, and performance benchmarks across LinkedIn, TikTok, and Microsoft. Runs **18 checks** (L14-L15, L18-L25, T17-T19, MS14-MS18) plus cross-platform compliance.

**Covers:** GDPR, CCPA/CPRA, Consent Mode v2, Special Ad Categories (housing, employment, credit, finance, healthcare), platform-specific policies

**Output:** `compliance-audit-results.md`

---

## Quality Gates (Hard Rules)

These rules are NEVER violated:

- Never recommend Broad Match without Smart Bidding (Google)
- **3x Kill Rule:** Flag any ad group/campaign with CPA > 3x target for pause
- **Budget sufficiency:** Meta >= 5x CPA per ad set, TikTok >= 50x CPA per ad group
- **Learning phase:** Never recommend edits during active learning phase
- **Compliance:** Always check Special Ad Categories for housing/employment/credit/finance
- **Creative:** Never run silent video ads on TikTok (sound-on platform)
- **Attribution:** Default to 7-day click / 1-day view (Meta), data-driven (Google)

---

## Industry Detection

The system auto-detects business type from ad account signals:

| Type | Signals |
|------|---------|
| SaaS | trial_start/demo_request events, pricing page targeting |
| E-commerce | purchase events, product catalog/feed, Shopping/PMax |
| Local Service | call extensions, location targeting, store visits |
| B2B Enterprise | LinkedIn Ads active, ABM lists, high CPA tolerance |
| Info Products | webinar/course funnels, lead gen forms |
| Mobile App | app install campaigns, in-app events |
| Real Estate | listing feeds, property-specific landing pages |
| Healthcare | HIPAA compliance flags, healthcare ad policies |
| Finance | Special Ad Categories, financial products compliance |
| Agency | multiple client accounts, white-label reporting |

---

## Reference Data

Available in `~/.claude/skills/ads/references/`:

| File | Contents |
|------|----------|
| `scoring-system.md` | Weighted scoring algorithm and grading thresholds |
| `benchmarks.md` | Industry benchmarks by platform (CPC, CTR, CVR, ROAS) |
| `bidding-strategies.md` | Bidding decision trees per platform |
| `budget-allocation.md` | Platform selection matrix, scaling rules, MER |
| `platform-specs.md` | Creative specifications across all platforms |
| `conversion-tracking.md` | Pixel, CAPI, EMQ, ttclid implementation |
| `compliance.md` | Regulatory requirements, ad policies, privacy |
| `google-audit.md` | 74-check Google Ads audit checklist |
| `meta-audit.md` | 46-check Meta Ads audit checklist |
| `linkedin-audit.md` | 25-check LinkedIn Ads audit checklist |
| `tiktok-audit.md` | 25-check TikTok Ads audit checklist |
| `microsoft-audit.md` | 20-check Microsoft Ads audit checklist |
