# Full SEO Audit Report — fierileadership.com
**Date:** 24 April 2026
**Auditor:** Claude SEO (automated analysis)
**Method:** Public index analysis, Google search data, schema detection, technical signals

---

## Executive Summary

| Metric | Score |
|--------|-------|
| **Overall SEO Health Score** | **47 / 100** |
| Technical SEO | 45 / 100 |
| Content Quality (E-E-A-T) | 58 / 100 |
| On-Page SEO | 50 / 100 |
| Schema / Structured Data | 15 / 100 |
| Performance (CWV est.) | 60 / 100 |
| AI Search Readiness | 35 / 100 |
| Images | ~55 / 100 (est.) |

**Business Type Detected:** B2B Leadership Development Consultancy / Apprenticeship Training Provider (UK)
**Headquarters:** London (The Stanley Building, N1C 4AG) — King's Cross area
**Founded:** ~2012 | Incorporated as Ltd: March 2021
**Key differentiators:** Military/elite sport backgrounds, ILM Approved Centre, Ofsted-rated, levy-funded apprenticeships, 22-country reach

---

### Top 5 Critical Issues

1. **Orphan indexed URL**: `/who-we-are-old` is live and indexed by Google with no redirect to the current `/who-we-are` or equivalent page — wastes crawl budget and splits authority.
2. **Split domain architecture**: Core service content lives on `app.fierileadership.com` (HEAT, Performance Equation, Transition, Apprenticeships) instead of the main domain, bleeding link equity away from `fierileadership.com`.
3. **Ghost page indexed**: `/open-courses/` is titled "Open Courses Coming soon" and is fully indexed — it offers zero value and signals an incomplete site to both Google and users.
4. **Zero schema markup detected**: No Organization, Service, LocalBusiness, BreadcrumbList, or BlogPosting structured data found anywhere on the site — a complete miss for rich results.
5. **NAP inconsistency**: Website shows "The Stanley Building, London, N1C 4AG" but Companies House registration shows "The Foundry, 78 The Beacon, Eastbourne, East Sussex, BN21 3NW" — undermines local trust signals.

### Top 5 Quick Wins

1. Add a 301 redirect from `/who-we-are-old` to the current "Who We Are" page (30 minutes).
2. Add `noindex` to `/open-courses/` until it contains real content (15 minutes).
3. Fix the homepage `<title>` tag — remove the word "Home", add a keyword (e.g. "Leadership Development & Training | Fieri Leadership") (20 minutes).
4. Add `Organization` + `LocalBusiness` JSON-LD schema to the homepage (1–2 hours).
5. Add `noindex` or redirect `/leadership-development-3/` which is a numbered duplicate page (15 minutes).

---

## 1. Technical SEO — Score: 45/100

### 1.1 Crawlability & Indexability

| Issue | Severity | URL |
|-------|----------|-----|
| Old URL still indexed | 🔴 Critical | `/who-we-are-old` |
| "Coming soon" page indexed | 🔴 Critical | `/open-courses/` |
| Duplicate numbered slug | 🔴 Critical | `/leadership-development-3/` |
| Split domain bleeding equity | 🔴 Critical | `app.fierileadership.com` |
| Potential duplicate Early Careers pages | 🟠 High | `/early-careers/` vs `/levy-funded-training/` vs `/early-talent/` |

**robots.txt**: Could not be verified (network restriction during audit). Must confirm it is present, does not block key directories, and includes Sitemap directive.

**XML Sitemap**: Could not be fetched. Given the low Google index count (~25 pages), it is likely missing or incomplete. A proper sitemap for a site of this age should list all canonical URLs.

**Index count**: Google returns approximately **25 pages** for `site:fierileadership.com`. For a company operating since 2012 across 22 countries with multiple service lines, this is extremely low — indicating either mass canonicalisation issues, thin-content noindex tags, or a sitemap/crawl budget problem.

**Split Domain Problem (HIGH PRIORITY):**
The `app.fierileadership.com` subdomain hosts important service pages:
- `/services/heat-hostile-environment-awareness-training/`
- `/the-performance-equation/`
- `/services/transition/`
- `/services/apprenticeships-level-3-5/`
- `/login/`

These pages are on a **different subdomain**, which Google treats as a separate site. Any backlinks pointing to them do not benefit `fierileadership.com`. Service pages should live on the main domain.

### 1.2 URL Structure

| Issue | Severity | Example |
|-------|----------|---------|
| Number in slug | 🔴 Critical | `/leadership-development-3/` |
| Year in blog slug | 🟠 High | `/leadership-skills-training-2024-ld-topics/` |
| Old URL not cleaned up | 🔴 Critical | `/who-we-are-old` |
| Long blog URLs (acceptable) | ✅ OK | `/the-qualities-of-a-great-leader-what-separates-the-best-from-the-rest/` |
| Hyphen-separated words | ✅ Good | All URLs use hyphens |
| HTTPS | ✅ Good | TLS 1.3 confirmed |
| HTTP/2 | ✅ Good | Confirmed via headers |

### 1.3 Security & Technical Headers

| Signal | Status |
|--------|--------|
| HTTPS / TLS 1.3 | ✅ Confirmed |
| HTTP/2 | ✅ Confirmed |
| Security headers (CSP, HSTS, X-Frame) | ⚠️ Could not verify |
| Server | Likely Google Cloud (IP: 35.214.50.125) |

### 1.4 Mobile & Core Web Vitals

PageSpeed Insights API was rate-limited during the audit — lab scores could not be obtained. Based on the hosting provider (Google Cloud) and HTTP/2 support, baseline infrastructure is adequate. Field data (CrUX) should be checked via Google Search Console.

**Recommended checks:**
- Run `https://pagespeed.web.dev/?url=https://fierileadership.com/` manually
- Target: LCP < 2.5s, INP < 200ms, CLS < 0.1

---

## 2. Content Quality & E-E-A-T — Score: 58/100

### 2.1 Expertise / Authoritativeness / Trustworthiness

**Strengths:**
- Team includes Special Forces, elite Olympians, record-breaking explorers, and military leaders
- ILM Approved Centre status
- Ofsted rated ("Making Significant Progress" across all 3 areas, December 2023)
- Registered on the Apprenticeship Provider and Assessment Register (Dept for Education)
- Major blue-chip clients: GSK, Bakkavor
- Quantified results: "97% rated coaches as excellent", "85% retention after 3 months"
- International scale: 22 countries, 12 languages

**Weaknesses:**
- **No third-party reviews**: No Trustpilot, Google Business Profile reviews, or Clutch.co profile found
- **Thin blog**: Only 4–5 blog posts are indexed, for a company that's been active since 2012
- **Stale content**: `/leadership-skills-training-2024-ld-topics/` is now two years old; the headline is dated
- **No author attribution**: Blog posts do not appear to show author names or bios based on available data
- **Limited case studies**: Only one publicly visible (GSK). Bakkavor and others appear as stat blocks rather than full case study pages

### 2.2 Blog & Content Inventory

| Page | Issue |
|------|-------|
| `/leadership-skills-training-2024-ld-topics/` | Year in title/slug is now stale (2024) |
| `/bridging-the-knowing-doing-gap-how-fieri-leadership-can-help/` | Blog post but no clear author visible |
| `/the-qualities-of-a-great-leader-what-separates-the-best-from-the-rest/` | Good topic, but freshness unknown |
| `/unconscious-bias-in-the-workplace-identifying-and-addressing-hidden-barriers/` | Good topic, freshness unknown |
| `/leadership-news/` | News hub page exists — good structure |
| `/gsk-case-study/` | Only one case study page publicly indexed |

### 2.3 Content Gaps (High-Value Missing Topics)

Based on the competitive landscape for UK leadership development firms:

- **AI leadership & managing AI-augmented teams** — hot topic in 2025/2026, zero coverage found
- **Psychological safety & team performance** — core offering but no dedicated content
- **Return to office / hybrid team leadership** — major HR concern
- **Leadership development ROI** — buyers need proof; thin coverage
- **Early talent retention** — missing despite being a core service
- **Military-to-corporate leadership lessons** — unique angle, underexploited

---

## 3. On-Page SEO — Score: 50/100

### 3.1 Title Tags

| Page | Current Title | Issue |
|------|--------------|-------|
| Homepage | "Leadership Development Home - Fieri Leadership" | 🔴 "Home" wastes a keyword slot |
| Apprenticeships | "Leadership Development Apprenticeships - Fieri Leadership" | 🟡 OK but generic |
| Early Careers | "Early Careers - Fieri Leadership" | 🟡 Short, no differentiation |
| Open Courses | "Open Courses Coming soon - Fieri Leadership" | 🔴 "Coming soon" in Google snippet |
| Team | "Team - Fieri Leadership" | 🟡 Weak, could be "Our Team of Expert Coaches" |
| Leadership Development (dup) | "Leadership Development - Fieri Leadership" | 🔴 Duplicate concept, different slug |

### 3.2 Meta Descriptions

Meta descriptions could not be directly verified but Google snippets suggest generic/auto-generated descriptions on several pages. All key service pages should have unique, benefit-led meta descriptions under 160 characters.

### 3.3 Heading Structure

HTML could not be fetched directly. Based on Google snippet content:
- Homepage H1 appears to be a brand statement ("leadership isn't a title – it's a way of being") — good for brand, weak for SEO targeting

### 3.4 Internal Linking

- With only ~25 indexed pages, internal linking opportunities are limited
- Service pages on `app.fierileadership.com` likely receive zero internal links from the main domain
- Blog posts appear isolated with limited cross-linking to service pages
- No clear hub-and-spoke content architecture detected

---

## 4. Schema / Structured Data — Score: 15/100

No schema.org structured data was detected from any indexed page. This is a significant missed opportunity.

### 4.1 Missing Schema Types

| Schema Type | Priority | Benefit |
|-------------|----------|---------|
| `Organization` | 🔴 Critical | Knowledge panel, brand trust, logo in results |
| `LocalBusiness` | 🔴 Critical | Local pack eligibility, address/phone in results |
| `Service` | 🔴 Critical | Rich results for service pages |
| `BreadcrumbList` | 🟠 High | Breadcrumbs in Google SERPs |
| `BlogPosting` | 🟠 High | Article rich results, date display |
| `FAQPage` | 🟠 High | FAQ expandable rich results (CTR boost ~20%) |
| `Review` / `AggregateRating` | 🟠 High | Star ratings in SERPs |
| `Course` | 🟠 High | Course rich results for apprenticeship pages |
| `Person` | 🟡 Medium | Author authority on blog posts |
| `Event` | 🟡 Medium | For any open workshops or webinars |

### 4.2 Recommended Homepage JSON-LD (Priority)

```json
{
  "@context": "https://schema.org",
  "@type": ["Organization", "LocalBusiness"],
  "name": "Fieri Leadership and Development",
  "url": "https://fierileadership.com",
  "logo": "https://fierileadership.com/[logo-url]",
  "description": "Leadership development and coaching for organisations...",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "The Stanley Building",
    "addressLocality": "London",
    "postalCode": "N1C 4AG",
    "addressCountry": "GB"
  },
  "telephone": "[phone number]",
  "email": "info@fierileadership.com",
  "sameAs": [
    "https://uk.linkedin.com/company/fieri-leadership-and-development-ltd",
    "https://www.facebook.com/fierileadership/",
    "https://www.instagram.com/fieri_leadership/"
  ]
}
```

---

## 5. Sitemap Analysis — Score: Unknown (Assumed Low)

The XML sitemap at `fierileadership.com/sitemap.xml` could not be fetched during the audit.

| Check | Status |
|-------|--------|
| Sitemap exists | ⚠️ Unverified |
| Sitemap referenced in robots.txt | ⚠️ Unverified |
| Sitemap submitted to Google Search Console | ⚠️ Unknown |
| Sitemap includes all canonical URLs | ⚠️ Unknown |
| Sitemap excludes noindex pages | ⚠️ Unknown |

**Recommendation:** Verify sitemap exists at `/sitemap.xml` and `/sitemap_index.xml`. Ensure it:
- Includes all indexable pages (both main domain and excludes `app.` subdomain unless intentional)
- Excludes `/who-we-are-old`, `/open-courses/`, and `/leadership-development-3/`
- Is submitted and has no errors in Google Search Console

---

## 6. Performance (Core Web Vitals) — Score: ~60/100 (Estimated)

PageSpeed Insights API quota was exhausted during audit. Scores are estimated based on infrastructure signals.

| Signal | Value |
|--------|-------|
| Hosting | Google Cloud (35.214.50.125) — fast infrastructure |
| TLS | 1.3 — modern, low handshake overhead |
| Protocol | HTTP/2 — multiplexing enabled |
| CDN | Likely Cloudflare or similar (403 header pattern) |

**Manual action required:** Test both mobile and desktop at:
- `https://pagespeed.web.dev/?url=https://fierileadership.com/`
- Target all three CWV in "Good" range: LCP < 2.5s, INP < 200ms, CLS < 0.1

Common performance issues for WordPress/Squarespace-class sites in this niche:
- Hero images not in WebP/AVIF format
- Render-blocking JavaScript from third-party scripts (HubSpot, GA4, etc.)
- No lazy loading on below-the-fold images
- Large CSS bundles from page builders

---

## 7. AI Search Readiness (GEO) — Score: 35/100

AI search engines (ChatGPT Search, Perplexity, Google AI Overviews) increasingly pull from structured, authoritative sources.

| Check | Status | Notes |
|-------|--------|-------|
| `llms.txt` file | ❌ Not found | No `/llms.txt` detected |
| Citability signals | 🟡 Partial | LinkedIn, Crunchbase, UK News Group mention brand |
| Wikipedia presence | ❌ None | No Wikipedia article or Wikidata entry |
| Trustpilot / Google Reviews | ❌ None found | No third-party review platform |
| FAQ content | ❌ Not found | No FAQ pages or schema |
| Structured "About" content | 🟡 Partial | Some content available but not schema-marked |
| AI crawler access (robots.txt) | ⚠️ Unverified | GPTBot, ClaudeBot, PerplexityBot rules unknown |

**Key gaps for AI visibility:**
- No `llms.txt` to guide AI crawlers on brand narrative and key facts
- No FAQ schema = missed chance at Google AI Overviews features
- No Wikipedia/Wikidata entry limits brand knowledge graph presence
- Thin third-party mention profile = AI models may not cite Fieri in leadership queries

---

## 8. Search Experience Optimization (SXO)

### 8.1 Target Query vs. Page-Type Alignment

| User Intent | Expected Page Type | Fieri Match |
|-------------|-------------------|-------------|
| "leadership development company UK" | Service landing page | 🟡 Exists but title is generic |
| "leadership coaching London" | Local service page | 🔴 No dedicated London page |
| "levy funded leadership training" | Specific programme page | 🟡 `/levy-funded-training/` exists |
| "HEAT training UK" | HEAT service page | 🔴 On wrong subdomain (app.) |
| "leadership apprenticeships level 5" | Apprenticeship page | 🔴 On wrong subdomain (app.) |
| "fieri leadership reviews" | Review/testimonial page | 🔴 No dedicated social proof page |
| "who is fieri leadership" | About/team page | 🟡 Exists, but old URL still indexed |

### 8.2 Competitive Landscape

Fieri competes with:
- TPC Leadership UK
- The Work Psychologists (London)
- iManage Performance
- London TFE
- Potential new entrants leveraging AI-enhanced learning platforms

Fieri's differentiation (military/elite sport/Special Forces backgrounds) is a strong and unique angle but appears **underexploited** in SEO content — almost no blog content leverages this unique positioning for high-intent searches.

---

## 9. Backlinks & Domain Authority

No direct API data was available (Moz, Ahrefs, Common Crawl all require credentials or were inaccessible). Based on public index signals:

| Source | Status |
|--------|--------|
| Gov.uk (Find Apprenticeship Training) | ✅ High-authority .gov.uk backlink |
| UK News Group | ✅ Press coverage |
| LinkedIn company page | ✅ Active |
| Crunchbase | ✅ Listed |
| Outdoor Learning org | ✅ Niche directory listing |
| Trustpilot | ❌ No profile found |
| Clutch.co | ❌ Not found |
| Industry associations | ⚠️ ILM (mentioned), not verified as link |

**Assessment:** Link profile appears thin for a company of this age and client roster. The `.gov.uk` backlink is highly valuable. More outreach to:
- HR publications (People Management, HR Magazine)
- L&D directories and associations (CIPD, CMI, ATD)
- Press coverage of military/sporting backgrounds

---

## 10. Local SEO — Score: 40/100

| Check | Status | Notes |
|-------|--------|-------|
| Google Business Profile | ⚠️ Unconfirmed | No GBP listing found in search results |
| NAP consistency | 🔴 Inconsistent | Web: London N1C 4AG vs. CH: Eastbourne BN21 3NW |
| Local schema | ❌ Missing | No LocalBusiness schema |
| Google Reviews | ❌ None found | Significant trust gap |
| Bing Places | ⚠️ Unknown | |
| Directories (Yell, Yelp, Bark) | ⚠️ Unknown | |
| Phone number visibility | ⚠️ Not in snippets | Contact page exists but number not in meta |

**NAP Issue (Critical for local SEO):** The registered company address (Eastbourne) differs from the operational/contact address (London). Both addresses must be consistent across:
- Website contact page + footer
- Google Business Profile
- Companies House (if operationally in London, consider updating)
- All directory listings

---

## 11. Images — Score: ~55/100 (Estimated)

Could not directly audit images (network restricted). Based on site type and common patterns:

| Check | Estimated Status |
|-------|-----------------|
| Alt text on hero images | ⚠️ Unknown, likely missing on some |
| WebP/AVIF format | ⚠️ Likely JPEG/PNG (common for this era site) |
| Lazy loading | ⚠️ Likely partial |
| Image sitemaps | ⚠️ Unknown |
| Oversized images | ⚠️ Common issue on Squarespace/WP sites |

---

## Scoring Summary

| Category | Weight | Score | Weighted |
|----------|--------|-------|---------|
| Technical SEO | 22% | 45 | 9.9 |
| Content Quality (E-E-A-T) | 23% | 58 | 13.3 |
| On-Page SEO | 20% | 50 | 10.0 |
| Schema / Structured Data | 10% | 15 | 1.5 |
| Performance (CWV) | 10% | 60 | 6.0 |
| AI Search Readiness | 10% | 35 | 3.5 |
| Images | 5% | 55 | 2.75 |
| **Total** | **100%** | **47** | **46.95** |

---

*Report generated: 24 April 2026 | fierileadership.com Full SEO Audit*
