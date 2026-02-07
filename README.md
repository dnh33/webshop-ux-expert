# Webshop UX Expert

> A Claude Code plugin that gives Claude deep, data-backed expertise in e-commerce UX, conversion optimization, agentic commerce, and 2026 web design — so every webshop you build converts at top-tier rates.

## What This Plugin Does

This plugin equips Claude with an **expert-level knowledge base** covering everything that makes the world's top webshops successful. It includes an autonomous **consultant agent** that can audit live webshop URLs and review code, plus a comprehensive **skill** with 7 deep-dive reference domains.

Every recommendation is backed by **specific 2026 research data** — not generic advice.

### Key Statistics Encoded

| Pattern | Conversion Impact | Source |
|---------|------------------|--------|
| Guest checkout | +25-40% (63% abandon without) | Baymard Institute |
| One-page checkout | +126% revenue | Case study |
| Product videos | +86% conversion | Multiple studies |
| Customer reviews (5+) | +270% conversion | Spiegel Research |
| AI personalization | +15-25% conversion | McKinsey/Envive |
| AR product views | +94% conversion | Shopify/multiple |
| Page load <2.5s | +17% (1% per 100ms) | Amazon/Google |
| Site search users | 2-3x more likely to convert | Algolia/multiple |
| Accessibility fixes | +15% overall conversion | Multiple studies |
| Dark mode support | +170% pages per session | Industry case study |

## Components

### Agent: `webshop-ux-consultant`

An autonomous consultant that performs comprehensive multi-dimensional analysis across 7 domains:

1. **Conversion Optimization** — Data-backed patterns from Amazon (10-15% CR), Baymard Institute findings, A/B test results
2. **Agentic Commerce** — Jakob Nielsen's 3rd UI paradigm, Amazon Rufus, Shopify Agentic Storefronts, trust patterns
3. **UX Psychology** — Cialdini's 7 principles, cognitive load reduction, color psychology, decision architecture
4. **Visual Design 2026** — Bento grids, nature-distilled palettes, dark glassmorphism, variable fonts, kinetic typography
5. **Technical Implementation** — Next.js/Remix/Astro, Core Web Vitals, headless commerce, modern CSS
6. **Accessibility** — WCAG 2.2 Level AA, ADA compliance, $13T market opportunity
7. **Emerging Technologies** — AR/VR, shoppable video, voice commerce, generative UI, WebGPU 3D

**Capabilities:**
- Reviews local webshop codebases (reads files, searches patterns)
- Audits live webshop URLs via Playwright (screenshots, accessibility snapshots, console errors, network requests)
- Provides prioritized recommendations with conversion impact estimates
- Generates implementation code for the specific tech stack
- Ensures accessibility compliance in every recommendation

**Triggers on:** "review webshop", "optimize conversion", "improve checkout", "product page design", "agentic commerce", "webshop accessibility", "audit my store"

### Skill: `webshop-ux-expertise`

A comprehensive knowledge base loaded during webshop development work. Includes:

- **Core SKILL.md** (~2,000 words) — Essential patterns, quick reference tables, implementation guidelines
- **7 Reference Files** (~3,000 words each) — Deep-dive knowledge on every domain

**Reference files:**
| File | Domain | Key Topics |
|------|--------|------------|
| `conversion-data-2026.md` | Conversion | Benchmarks by industry/device/region, cart abandonment, checkout optimization, site search |
| `agentic-commerce.md` | Agentic UX | 3rd UI paradigm, trust patterns, schema markup, UCP, production examples |
| `technical-implementation.md` | Technical | Framework comparison, headless commerce, Core Web Vitals, CSS, image optimization |
| `accessibility-wcag.md` | Accessibility | WCAG 2.2 AA checklist, ADA compliance, testing, ARIA patterns, lawsuit data |
| `psychology-persuasion.md` | Psychology | Cialdini's principles, cognitive load, color psychology, decision architecture |
| `visual-design-2026.md` | Design | Bento grids, typography, color trends, motion design, dark mode, neo-brutalism |
| `emerging-tech.md` | Emerging Tech | AR/VR, WebGPU 3D, shoppable video, voice commerce, generative UI, PWAs |

**Triggers on:** "optimize webshop", "e-commerce UX", "product page", "checkout flow", "shopping cart", "agentic commerce", "webshop accessibility"

### Agent: `jewelry-dropshipping-scout`

An autonomous product researcher that scouts jewelry dropshipping opportunities for the Danish market. Runs real-time web research and delivers structured reports.

**5 Operating Modes:**

| Mode | Trigger | What It Does |
|------|---------|-------------|
| Market Scan | "find jewelry opportunities" | Researches TikTok, Pinterest, Google Trends, Instagram. Scores categories 0-100. Checks suppliers. Calculates DKK margins. Saves full report. |
| Category Deep-Dive | "analyze pearl jewelry in Denmark" | Trend data, competitive landscape (Pilgrim, Pernille Corydon...), supplier options, full margin calc with 25% moms. |
| Supplier Evaluation | "evaluate CJdropshipping" | 8-factor scorecard (/40), samples 10 products, Danish landed cost breakdown, compliance check. |
| Product Validation | "should I sell minimalist gold rings?" | Trend verification, competitive check, margin math, EU/REACH compliance, go/no-go recommendation. |
| Trend Report | "weekly jewelry trends" | Scans all platforms, categorizes emerging/rising/peak/declining, seasonal context, action items. |

**Built-in Knowledge:**
- Danish consumer psychographics and DKK pricing psychology (299, 399, 499, 699...)
- Full margin calculator with 25% Danish VAT, shipping, customs, packaging, payment fees, return reserve
- EU REACH compliance (nickel limits, testing standards, labeling requirements)
- Competitor positioning map (Pilgrim, Pernille Corydon, Maanesten, Maria Black, Julie Sandlau, Sif Jakobs)
- Supplier comparison (CJdropshipping, Spocket, Modalyst, AliExpress, Nordic wholesale)
- Danish seasonal calendar (Jul = 30-40% of annual jewelry sales)

**Reports saved to:** `./jewelry-research/` with subdirectories for market-scans, categories, suppliers, trends, products.

### Skill: `jewelry-dropshipping-intelligence`

Deep reference knowledge for the jewelry scout agent, organized across 8 reference files:

| File | Content |
|------|---------|
| `danish-market-analysis.md` | Consumer behavior, cultural values, market leaders, pricing psychology |
| `eu-jewelry-compliance.md` | REACH regulations, nickel limits, customs/duty rates, labeling, consumer protection |
| `dropshipping-economics.md` | Full cost structure templates, margin benchmarks, pricing frameworks |
| `trend-research-guide.md` | TikTok/Pinterest/Google Trends/Instagram scouting techniques, scoring system |
| `supplier-database.md` | CJdropshipping, Spocket, Modalyst, AliExpress, Nordic wholesale evaluations |
| `competitive-intelligence.md` | Competitor analysis checklist, gap identification, positioning strategies |
| `seasonal-strategy.md` | Month-by-month calendar, inventory timing, promotional planning |
| `danish-dropshipping-partners.md` | Danish logistics, payment processors, legal requirements, tech stack |

> The jewelry agent is also available as a **standalone plugin** at [jewelry-dropshipping-scout](https://github.com/dnh33/jewelry-dropshipping-scout).

## Installation

### From Claude Code CLI

```bash
claude /plugin install <path-to-this-directory>
```

### Manual Installation

1. Clone this repository
2. In Claude Code, use `/plugin install` pointing to the cloned directory

## Usage Examples

### Comprehensive Site Review
```
"Review my webshop and suggest improvements"
```
The agent analyzes your code or live URL, then provides a prioritized report with conversion impact estimates.

### Building a Product Page
```
"I'm creating a product detail page for our electronics store"
```
The skill loads, guiding implementation with schema.org markup, accessible gallery patterns, video integration, and review sections.

### Checkout Optimization
```
"Our checkout abandonment is 75%, how do we fix this?"
```
The agent analyzes your checkout flow and provides proven strategies: guest checkout (63% abandon without), one-page layout (+126% revenue), mobile payment integration, trust signal placement.

### Agentic Commerce Integration
```
"How should we add AI shopping assistants to our store?"
```
Comprehensive guidance on implementation with trust-building patterns, schema markup requirements, Universal Commerce Protocol, and progressive autonomy design.

### Live URL Audit
```
"Audit the UX of https://example-store.com"
```
The agent navigates to the URL via Playwright, takes screenshots, checks accessibility, reviews network performance, and provides a full consultation report.

## Research Sources

This plugin synthesizes research from:

- **Baymard Institute** — E-commerce UX research (52,000+ mobile site elements reviewed)
- **Nielsen Norman Group** — State of UX 2026, AI experience design
- **Jakob Nielsen** — 18 Predictions for 2026, 3rd UI paradigm theory
- **McKinsey** — Agentic commerce opportunity ($3-5T by 2030)
- **Shopify** — Conversion benchmarks, Agentic Storefronts, Hydrogen
- **Amazon** — Rufus AI (250M+ users), performance benchmarks (100ms = 1% sales)
- **Google** — Universal Commerce Protocol, Core Web Vitals, WebGPU
- **Gartner** — Agentic AI project forecasts, customer interaction predictions
- **Spiegel Research Center** — Review impact studies (270% conversion increase)
- **Smashing Magazine / Vitaly Friedman** — Design trends, AI interfaces
- **Luke Wroblewski** — Mobile UX, AI product design
- **W3C** — WCAG 2.2, Design Tokens specification
- **BCG** — Agentic commerce retail transformation
- **Morgan Stanley** — Agentic shopper market sizing ($190-385B by 2030)

Full source URLs are documented in the research data collected during plugin development.

## Knowledge Domains at a Glance

### Conversion Optimization
Amazon converts at 10-15% (5-7x the 2.5-3% industry average). The plugin encodes every proven pattern that drives conversion: guest checkout, one-page checkout flows, product video (+86%), customer reviews (+270%), AI personalization (+15-25%), site search optimization (2-3x conversion multiplier), free shipping thresholds, mobile payment integration, and trust signal placement.

### Agentic Commerce (The 2026 Shift)
Jakob Nielsen calls 2026 "the year of AI agents" — the 3rd user-interface paradigm shifting from Conversational UI to Delegative UI. The plugin covers Amazon Rufus (250M+ users, 60% more likely to purchase), Shopify Agentic Storefronts, the Universal Commerce Protocol, trust calibration patterns, and structured data requirements (sites without schema markup lose 60% of AI visibility).

### Accessibility
WCAG 2.2 Level AA compliance is non-negotiable. With the April 2026 ADA Title II deadline, 70% of accessibility lawsuits targeting e-commerce, and penalties of $75-150K per violation, the plugin provides complete checklists, ARIA patterns, testing procedures, and remediation guidance. Bonus: accessibility fixes boost conversions ~15%.

### Technical Excellence
Framework-specific guidance for Next.js, Remix, and Astro. Core Web Vitals optimization (LCP <2.5s, INP <200ms, CLS <0.1). Headless commerce architecture (92% of US brands adopted). Modern CSS patterns (container queries, :has(), nesting). Image optimization (AVIF/WebP). Performance budgets and monitoring.

### Psychology-Driven Design
Cialdini's 7 principles applied ethically to e-commerce. Color psychology (orange CTAs outperform by 2.4-3.1%). Cognitive load reduction techniques. Social proof patterns backed by conversion data. Decision architecture for product pages. Ethical implementation guidelines — never dark patterns.

### Visual Design 2026
Current trends: bento grid layouts, nature-distilled palettes, dark glassmorphism, neo-brutalism matured, variable fonts (22% faster loads), kinetic typography, hand-drawn elements countering AI aesthetic. Dark mode support (82.7% adoption). Always accessible, always performance-conscious.

### Emerging Technologies
AR visualization (+94% conversion), WebGPU-powered 3D product viewers, shoppable video (3x conversion), voice commerce maturation, generative UI, Progressive Web Apps (33-76% conversion increases), social commerce ($1.2T market), and Zero-UI concepts.

## Contributing

Contributions welcome! If you have updated research data, new conversion studies, or improved implementation patterns:

1. Fork this repository
2. Create a feature branch
3. Add your changes with source citations
4. Submit a pull request

Please ensure all statistics include source citations and dates.

## License

MIT License — see [LICENSE](LICENSE) for details.

---

Built with extensive 2026 e-commerce UX research. Every recommendation backed by data, not opinion.
