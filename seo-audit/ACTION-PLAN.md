# SEO Action Plan — fierileadership.com
**Generated:** 24 April 2026
**Overall SEO Health Score:** 47/100

---

## CRITICAL — Fix Immediately (This Week)

### 1. Redirect `/who-we-are-old` → Current Page
**Effort:** 30 min | **Impact:** High
- Add a permanent 301 redirect from `/who-we-are-old` to your current "Who We Are" page
- This page is indexed by Google and showing in search results with an "old" URL
- If on WordPress: use Redirection plugin or add to `.htaccess`
- If on Squarespace: add URL redirect in Pages settings

### 2. Noindex `/open-courses/`
**Effort:** 15 min | **Impact:** High
- The page title "Open Courses Coming soon" appears in Google results — damaging first impression
- Add `<meta name="robots" content="noindex, follow">` until the page has real content
- Or: redirect it to `/our-programmes/` if no plans to build it out soon

### 3. Fix or Redirect `/leadership-development-3/`
**Effort:** 15 min | **Impact:** Medium-High
- The `-3` suffix signals this is a CMS draft/duplicate that was accidentally published
- Either 301 redirect to `/leadership-development/` (the proper page) or noindex it

### 4. Fix Homepage `<title>` Tag
**Effort:** 20 min | **Impact:** High (CTR improvement)
- **Current:** "Leadership Development Home - Fieri Leadership"
- **Recommended:** "Leadership Development & Executive Coaching | Fieri"
  or "Leadership Training for Organisations | Fieri Leadership"
- Remove the word "Home" — it wastes a keyword slot and clicks

### 5. Add Organization + LocalBusiness JSON-LD Schema to Homepage
**Effort:** 1–2 hours | **Impact:** Very High
- No schema detected anywhere on the site — a complete gap
- Paste this into the `<head>` of the homepage:

```json
{
  "@context": "https://schema.org",
  "@type": ["Organization", "LocalBusiness"],
  "name": "Fieri Leadership and Development",
  "url": "https://fierileadership.com",
  "logo": "https://fierileadership.com/[your-logo-path].png",
  "description": "Leadership development and coaching for organisations. ILM Approved Centre, Ofsted-rated, operating in 22 countries.",
  "address": {
    "@type": "PostalAddress",
    "streetAddress": "The Stanley Building",
    "addressLocality": "London",
    "postalCode": "N1C 4AG",
    "addressCountry": "GB"
  },
  "telephone": "[your-phone]",
  "email": "info@fierileadership.com",
  "sameAs": [
    "https://uk.linkedin.com/company/fieri-leadership-and-development-ltd",
    "https://www.facebook.com/fierileadership/",
    "https://www.instagram.com/fieri_leadership/"
  ]
}
```

---

## HIGH — Fix Within 1 Week

### 6. Resolve the Split Domain Problem (app.fierileadership.com)
**Effort:** 1–3 days (dev work) | **Impact:** Very High (authority consolidation)

The following service pages live on `app.fierileadership.com` and are invisible to main-domain link equity:
- `/services/heat-hostile-environment-awareness-training/`
- `/the-performance-equation/`
- `/services/transition/`
- `/services/apprenticeships-level-3-5/`

**Action:** Move all service/marketing content to `fierileadership.com/services/[name]/` and 301 redirect the old app. URLs. Keep only the member login portal on `app.fierileadership.com`.

### 7. Fix NAP Inconsistency
**Effort:** 2–4 hours | **Impact:** High (local SEO, trust)

The website shows **London (N1C 4AG)** but Companies House has **Eastbourne (BN21 3NW)**.

- Decide on one primary business address for SEO purposes (London, as it's where you operate)
- Update the footer and contact page to use the same format consistently
- Match this exactly across: Google Business Profile, Bing Places, all directories
- If the Eastbourne address is outdated at Companies House, consider updating it

### 8. Resolve Duplicate Early Careers Pages
**Effort:** 1 hour | **Impact:** Medium-High

Three URLs appear to target the same service:
- `/early-careers/`
- `/levy-funded-training/`
- `/early-talent/`

**Action:**
- Pick one canonical URL (recommend `/early-careers/`)
- 301 redirect the others to it
- Ensure it has `<link rel="canonical">` pointing to itself

### 9. Create or Claim Google Business Profile
**Effort:** 1–2 hours | **Impact:** High (local pack visibility)
- Search "Google Business Profile" and claim/create your listing
- Use the London address (consistent with step 7)
- Add all services, hours, website, photos
- This is free and essential for appearing in "leadership coaching London" local pack

### 10. Add Service Schema to All Service Pages
**Effort:** 2–4 hours | **Impact:** High

Add `Service` JSON-LD to each service page:

```json
{
  "@context": "https://schema.org",
  "@type": "Service",
  "name": "Leadership Development Programmes",
  "provider": {
    "@type": "Organization",
    "name": "Fieri Leadership and Development"
  },
  "description": "Tailored leadership programmes from Junior Manager to CEO level.",
  "areaServed": "GB",
  "serviceType": "Leadership Development"
}
```

---

## MEDIUM — Fix Within 1 Month

### 11. Add BreadcrumbList Schema
**Effort:** 2 hours | **Impact:** Medium (SERP appearance)
- Add breadcrumb schema to all non-homepage pages
- This shows the URL path in Google results and improves CTR

### 12. Add BlogPosting Schema to All Blog Articles
**Effort:** 2–3 hours | **Impact:** Medium
- Each blog post should have `BlogPosting` JSON-LD with `author`, `datePublished`, `dateModified`, `image`, `description`
- Add visible author names and bios to all blog posts (E-E-A-T signal)

### 13. Update or Redirect `/leadership-skills-training-2024-ld-topics/`
**Effort:** 2 hours | **Impact:** Medium
- The slug contains "2024" which is now dated
- Option A: Update the post content for 2026, change the title (keep the slug to preserve any existing links)
- Option B: If evergreen content is added, redirect to a new non-dated URL

### 14. Build a Trustpilot Profile & Request Reviews
**Effort:** 1 week (ongoing) | **Impact:** High (E-E-A-T, GEO)
- Fieri has no third-party review platform presence
- Create a Trustpilot account and invite your existing clients to leave reviews
- Add review schema once you have aggregate ratings
- Also target Clutch.co (B2B service provider reviews)

### 15. Add FAQPage Schema to Service Pages
**Effort:** 3–4 hours | **Impact:** Medium-High (AI Overviews, rich results)
- Add 3–5 FAQs to each service page with `FAQPage` JSON-LD
- Example FAQs for Apprenticeships: "What is a Level 5 leadership apprenticeship?", "How is it funded through the levy?", "How long does it take?"
- FAQs can trigger expandable rich results in Google → higher CTR

### 16. Add `llms.txt` for AI Search Visibility
**Effort:** 30 min | **Impact:** Medium (emerging channel)
- Create `/llms.txt` at the root with a structured description of who Fieri is, what you do, and key facts
- This helps AI search engines (Perplexity, ChatGPT Search) accurately cite your brand

Example format:
```
# Fieri Leadership and Development
> Leadership development and coaching for organisations. ILM Approved Centre. Ofsted-rated.

## Services
- Leadership Development Programmes (all levels, Junior Manager to CEO)
- Executive Coaching & Workshops
- Leadership Apprenticeships (Levy-funded, Level 3 & 5, 95-100% government funded)
- Early Talent & Graduate Programmes
- Team Performance
- Assessment & Selection
- Hostile Environment Awareness Training (HEAT)

## Key Facts
- Founded: 2012 | Operating in 22 countries, 12 languages
- Accreditations: ILM Approved Centre, Ofsted-rated, DfE Apprenticeship Register
- Location: The Stanley Building, London, N1C 4AG, UK
- Email: info@fierileadership.com
```

### 17. Verify and Submit XML Sitemap
**Effort:** 1 hour | **Impact:** High (crawlability)
- Confirm sitemap exists at `/sitemap.xml`
- Ensure it excludes: `/who-we-are-old`, `/open-courses/`, `/leadership-development-3/`
- Submit to Google Search Console and Bing Webmaster Tools
- Add `Sitemap: https://fierileadership.com/sitemap.xml` directive to robots.txt

### 18. Create Dedicated "Reviews & Social Proof" Page
**Effort:** 2–3 hours | **Impact:** Medium (E-E-A-T, conversion)
- Centralise all testimonials, case study metrics, and quotes on one page
- Add `Review` and `AggregateRating` schema
- Link to it from the homepage and service pages

---

## LOW — Backlog (Next 3 Months)

### 19. Build a Content Cluster Around Your Military/Sport Differentiator
**Effort:** Ongoing | **Impact:** High long-term

Create a hub page + supporting blog posts:
- Hub: "Leadership Under Pressure" (target "high performance leadership")
- Spokes: "Decision-Making Under Stress" | "Lessons from Elite Sport for Business Leaders" | "How Military Leadership Principles Apply to the Boardroom"

### 20. Add More Case Studies
**Effort:** 2–4 hours per case study | **Impact:** High (E-E-A-T)
- Bakkavor, GSK, and any other clients willing to be named
- Each case study should have: Challenge → Approach → Results with metrics
- Add `CaseStudy`/`Article` schema and link from relevant service pages

### 21. Create a Dedicated "Leadership Coaching London" Landing Page
**Effort:** 3–4 hours | **Impact:** High (local search)
- Target: "executive coaching London", "leadership development London"
- Include: local context, team based in London, in-person availability, local testimonials
- Add `LocalBusiness` schema with London address

### 22. Set Up Google Search Console & Bing Webmaster Tools
**Effort:** 1 hour | **Impact:** High (ongoing monitoring)
- Verify ownership of both `fierileadership.com` and `app.fierileadership.com`
- Check for crawl errors, manual penalties, index coverage issues
- Review Core Web Vitals (CrUX) field data

### 23. Improve AI Crawler Access in robots.txt
**Effort:** 30 min | **Impact:** Medium (GEO)
Verify `robots.txt` does not block major AI crawlers:
```
User-agent: GPTBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: PerplexityBot
Allow: /
```

### 24. Run Performance Audit and Fix CWV
**Effort:** 4–8 hours | **Impact:** Medium (rankings, conversion)
- Use PageSpeed Insights manually on homepage + key service pages
- Fix top 3 issues identified (usually: image optimization, render-blocking JS, font loading)
- Target: all CWV in "Good" range

### 25. Get a Wikipedia/Wikidata Entry (Long-term)
**Effort:** Research + writing | **Impact:** Low-medium (brand authority, AI citation)
- Requires demonstrating notability (use Ofsted rating, GSK case study, press mentions)
- A Wikidata entity is easier to create and helps AI models recognize the brand

---

## Priority Matrix

| Priority | Action | Effort | Impact |
|----------|--------|--------|--------|
| 1 | Redirect `/who-we-are-old` | 30 min | High |
| 2 | Noindex `/open-courses/` | 15 min | High |
| 3 | Fix homepage title tag | 20 min | High |
| 4 | Add Organization schema | 1–2 hr | Very High |
| 5 | Fix `/leadership-development-3/` | 15 min | Med |
| 6 | Resolve app. subdomain split | 1–3 days | Very High |
| 7 | Fix NAP inconsistency | 2–4 hr | High |
| 8 | Claim Google Business Profile | 1–2 hr | High |
| 9 | Add Service schema | 2–4 hr | High |
| 10 | Resolve duplicate early careers pages | 1 hr | Med |

---

*Action Plan generated: 24 April 2026 | fierileadership.com*
