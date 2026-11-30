# Second-Stage Technical SEO Audit & Production Deployment Checklist

**Website:** `https://print.admarkdigitals.com/`  
**Parent Company:** `https://admarkdigitals.com/`  
**Audit Date:** November 30, 2026  
**Scope:** Independent verification of all newly created SEO files, JSON-LD entity graph, parent company alignment, canonicals, sitemap/robots, `llms.txt`/`llms-full.txt`, metadata conflicts, crawlable HTML, security/caching headers, and non-indexability of internal `/seo/` documents. Zero UI, content, layout, styling, or functional changes performed.

---

## 1. Ten-Point Verification Results

| # | Audit Check | Status | Verified Details |
|---|---|---|---|
| 1 | **Verify every newly created SEO file** | **PASS (Local)** | All 21 newly created files (`robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `site.webmanifest`, `assets/og-image.png`, `.vercelignore`, and all 14 files in `seo/`) exist, are non-empty, use clean UTF-8 (no BOM), and parse cleanly (12/12 JSON valid, 1/1 XML valid, PNG `1200×630` 55.2 KB). |
| 2 | **Validate all JSON-LD entities & relationships** | **PASS (Local)** | Exactly 1 `<script type="application/ld+json">` in `index.html`, byte-semantically identical to `seo/schema/graph.schema.json`. Each of the 6 modular files in `seo/schema/` matches its exact node in `@graph`. All 6 internal `@id` references resolve cleanly across 8 defined `@id`s; every URL is absolute `https://`; zero fabricated ratings, reviews, or claims. |
| 3 | **Verify Organization references actual Admark Digitals entity** | **PASS (Verified Live vs. Parent)** | `@id` is `https://admarkdigitals.com/#organization` — exact match to live `admarkdigitals.com` JSON-LD. `url` (`https://admarkdigitals.com/`), `alternateName` (`AdMark Digitals`), `telephone` (`+919686658055`), Mysuru HQ `PostalAddress`, `areaServed` (Mysuru, Bengaluru, Hyderabad), and `sameAs` (`https://www.instagram.com/admarkdigitals/`) match verified sources. `email` uses `connect@admarkdigitals.com` (verified in visible Privacy Policy). `logo` points to verified HTTP 200 `https://print.admarkdigitals.com/assets/admark-logo.png` (612×408), intentionally avoiding the broken 404 `https://admarkdigitals.com/logo.png`. Linked via `publisher`, `author`, `creator`, and `provider`. |
| 4 | **Verify all canonical URLs** | **PASS (Local)** | `<link rel="canonical">`, `og:url`, `twitter:url`, `sitemap.xml` `<loc>`, `llms.txt`, `llms-full.txt`, and JSON-LD root URLs all use `https://print.admarkdigitals.com/` consistently with trailing slash, matching Vercel's HTTPS + `cleanUrls` root resolution. Zero bare root URLs without trailing slash remain in SEO files. |
| 5 | **Verify sitemap and robots configuration** | **PASS (Local)** | `sitemap.xml` is valid XML (`sitemaps.org/schemas/sitemap/0.9`) with 1 canonical URL (`https://print.admarkdigitals.com/`, `lastmod: 2026-11-30`), excluding `/index.html`, `/google8de393d0e5f0ec53.html`, `/seo/*`, `/vendor/*`, and `/README.md`. `robots.txt` separates search engines, AI search/retrieval crawlers, and AI training crawlers, allows CSS/JS/assets and Google verification file, disallows `/seo/`, and points to `https://print.admarkdigitals.com/sitemap.xml`. |
| 6 | **Verify `llms.txt` and `llms-full.txt`** | **PASS (Local)** | Both serve HTTP 200 (`text/plain; charset=utf-8`), contain only source-verified facts (all 7 precut layouts, exact cm dimensions, header aliases, limits, logo placement, typography, DPDP privacy, parent entity), and expose zero secrets, keys, or private endpoints. |
| 7 | **Identify conflicting or duplicate metadata** | **PASS (0 Conflicts)** | Exactly 1 `<title>` (64 chars), 1 `<meta name="description">` (155 chars), 1 `<link rel="canonical">`, 1 `<script type="application/ld+json">`, zero duplicate `name`, `property`, or `http-equiv` meta tags (13 `name`, 13 `property`, 1 `http-equiv`). Title and description match `seo/metadata/metadata.config.json` identically. |
| 8 | **Verify crawlable HTML without JS** | **PASS (Local)** | Raw HTML (`index.html`) contains **955 crawlable words** before any JS executes, including the `<h1>`, 3-step summary, 5-step How It Works guide, all feature descriptions, all 4 use cases, 7 preset options, Admark Digitals CTA, and Privacy/Terms text. All 3 scripts (`xlsx.full.min.js`, `jspdf.umd.min.js`, `app.js`) are `defer` (`non-blocking`). |
| 9 | **Check security headers and caching rules** | **PASS (Hardened in Stage 2)** | All existing security headers preserved (`X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Permissions-Policy`, CSP). Stage-2 audit caught a regex pattern `/(robots\.txt|llms\.txt|llms-full\.txt)` in `vercel.json` and hardened it into three explicit literal rules (`/robots.txt`, `/llms.txt`, `/llms-full.txt`) for 100% deterministic Vercel matching. Static `/vendor/*` cached 30d + SWR; `/assets/*` cached 7d + SWR; HTML/CSS/JS remain `max-age=0, must-revalidate` with Vercel ETag 304 validation. |
| 10 | **Verify SEO audit documents are not publicly indexable** | **PASS (3-Layer Defense)** | Stage-2 audit added `.vercelignore` excluding `seo/` and `README.md` from Vercel production builds (returns **HTTP 404** in production so internal strategy docs are neither readable nor indexable), backed by `X-Robots-Tag: noindex, nofollow` on `/seo`, `/seo/(.*)`, and `/README.md` in `vercel.json`, plus `Disallow: /seo/` in `robots.txt`. |

### Minor Observations Noted (No Action Taken — Preserves Restrictions)
- `site.webmanifest` references `assets/admark-logo.png` (`612×408`, 3:2 ratio). Valid manifest syntax; if PWA installability banners are ever desired, add dedicated square `192×192` and `512×512` PNG icons in a future release.
- `#admark-modal` remains visible on initial page load (unchanged per UI restrictions); documented in deployment/UX backlog as an intrusive interstitial & mobile LCP recommendation.
- `Referrer-Policy: no-referrer` remains unchanged per security header preservation; documented for business review if cross-domain referral attribution to `admarkdigitals.com` is desired.
- GTM/GA4/Meta Pixel script tags are not embedded in `index.html` despite CSP and consent banner readiness; organic traffic measurement requires wiring a real GA4 measurement ID (respecting existing DPDP consent) once approved.

---

## 2. Production Deployment Checklist

### Pre-Deployment (Before Push / Release)
- [ ] Review all modified & newly created files locally (`index.html`, `vercel.json`, `.vercelignore`, `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`, `site.webmanifest`, `assets/og-image.png`, `google8de393d0e5f0ec53.html`, `seo/`).
- [ ] Confirm `google8de393d0e5f0ec53.html` is included in the deployment bundle so Google Search Console HTML file verification succeeds immediately after deploy.
- [ ] Confirm `.vercelignore` excludes `seo/` and `README.md` from the Vercel production build.
- [ ] Confirm whether GA4/GTM analytics snippet should be added (behind existing `admark-consent-v1` consent state) prior to or right after deploy.
- [ ] Confirm whether sample phone numbers in `app.js` (`downloadImportTemplate`, lines 1867–1871) should be replaced with synthetic placeholders before public promotion.

### Deployment Verification (Run Immediately After Vercel Deploy)
- [ ] Verify HTTP 200 + `Content-Type` + `Cache-Control` headers on production:
  - `https://print.admarkdigitals.com/` → `200`, `text/html; charset=utf-8`
  - `https://print.admarkdigitals.com/robots.txt` → `200`, `text/plain; charset=utf-8`
  - `https://print.admarkdigitals.com/sitemap.xml` → `200`, `application/xml; charset=utf-8`
  - `https://print.admarkdigitals.com/llms.txt` → `200`, `text/plain; charset=utf-8`
  - `https://print.admarkdigitals.com/llms-full.txt` → `200`, `text/plain; charset=utf-8`
  - `https://print.admarkdigitals.com/site.webmanifest` → `200`, `application/manifest+json; charset=utf-8`
  - `https://print.admarkdigitals.com/assets/og-image.png` → `200`, `image/png` (`Cache-Control: public, max-age=604800...`)
  - `https://print.admarkdigitals.com/vendor/xlsx.full.min.js` → `200` (`Cache-Control: public, max-age=2592000...`)
  - `https://print.admarkdigitals.com/google8de393d0e5f0ec53.html` → `200`
- [ ] Verify non-indexability / non-exposure of internal SEO files on production:
  - `https://print.admarkdigitals.com/seo/audit/initial-audit.md` → **404 Not Found** (via `.vercelignore`)
  - `https://print.admarkdigitals.com/README.md` → **404 Not Found** (via `.vercelignore`)
- [ ] Verify redirects remain clean single-hop 308s:
  - `http://print.admarkdigitals.com/` → `308` → `https://print.admarkdigitals.com/`
  - `https://print.admarkdigitals.com/index.html` → `308` → `/`
- [ ] Run external live validators on `https://print.admarkdigitals.com/`:
  - [Schema.org Validator](https://validator.schema.org/) — confirm 0 errors across all 6 `@graph` entities.
  - [Google Rich Results Test](https://search.google.com/test/rich-results) — confirm crawlable HTML, valid `BreadcrumbList`, valid `SoftwareApplication`, zero mobile rendering errors.
  - [PageSpeed Insights](https://pagespeed.web.dev/) (Mobile & Desktop) — record live baseline LCP, INP, CLS, FCP, TTFB.
  - Social Card Debuggers: test WhatsApp preview, [OpenGraph.xyz](https://www.opengraph.xyz/) / Meta Sharing Debugger, and X Card Validator to confirm `og-image.png` renders cleanly at `1200×630`.
- [ ] Smoke-test live app functionality on desktop & mobile: dismiss modal, import sample CSV/Excel, switch presets, upload logo, export PDF, open Print preview, check browser console for 0 errors.

### Search Engine Submission (Immediately Post-Deploy)
- [ ] Complete property verification in **Google Search Console** (`https://print.admarkdigitals.com/`) via `google8de393d0e5f0ec53.html` (or DNS TXT on `admarkdigitals.com` Domain Property).
- [ ] Submit `https://print.admarkdigitals.com/sitemap.xml` in GSC and request indexing via URL Inspection Tool.
- [ ] Verify property in **Bing Webmaster Tools** (supports direct GSC import), submit `sitemap.xml`, and optionally configure IndexNow for future updates.
