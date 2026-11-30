# Initial Technical SEO, AEO, GEO & Brand Reconnaissance Audit

**Product:** Admark Sticker Sheet Maker (`https://print.admarkdigitals.com/`)  
**Parent Company:** Admark Digitals (`https://admarkdigitals.com/`)  
**Audit Date:** November 30, 2026  
**Repository:** Local static workspace (`print-out`) deployed on Vercel  

---

## 1. Project Architecture & Technical Stack Reconnaissance

| Dimension | Verified Finding |
|---|---|
| **Architecture** | Pure static single-page HTML5 / CSS3 / Vanilla JavaScript utility web application |
| **Frontend Framework** | None (vanilla DOM manipulation in `app.js`, 2,130 lines, 71.6 KB; `styles.css`, 2,444 lines, 47.2 KB) |
| **Backend / Server** | None (static edge delivery via Vercel; `Server: Vercel`, `cleanUrls: true`) |
| **Routing Architecture** | Single root document (`index.html` served at `/`; `/index.html` redirects `308` → `/`; `http://` redirects `308` → `https://`) |
| **Rendering Strategy** | Static HTML delivered immediately from edge CDN (`X-Vercel-Cache: HIT`), enhanced client-side by `app.js` (dynamic 12-cell sticker grid hydrated into `#sheet-grid`) |
| **Client-Side Libraries** | `vendor/xlsx.full.min.js` (881.7 KB — SheetJS for `.xlsx`/`.xls`/`.csv` import), `vendor/jspdf.umd.min.js` (366.1 KB — jsPDF for multi-page PDF generation) |
| **Data Persistence** | 100% browser-local (`localStorage` keys: `sticker-sheet-v3`, `sticker-sheet-logo-v1`, `admark-consent-v1`); zero server upload or authentication |
| **Verification Assets** | `google8de393d0e5f0ec53.html` present locally (Google Search Console HTML file verification) |
| **Analytics & Consent** | DPDP Act 2023 cookie/analytics consent banner (`#consent-banner`) + `window.gtag("consent", "update", ...)` hook in `app.js` + CSP allowlist for GTM, GA4, and Meta Pixel; **however, no GTM/GA4/Meta Pixel loader script is currently embedded in `index.html`** |

### Verified Product Functionality (From Source Code)
- **Bulk Contact Import:** Imports `.csv`, `.xlsx`, and `.xls` up to 8 MB / 5,000 rows; auto-detects `Name`, `Address`, and `Phone` header aliases (`customer name`, `full name`, `mobile`, `phone number`, `addr`, `location`, etc.); automatically paginates across multiple sheets; auto-shrinks imported sticker font size from 14 pt down to 8 pt to prevent clipping; exports sample CSV template (`sticker-import-format.csv`).
- **Built-In & Custom Sheet/Sticker Sizes:** 7 locked built-in precut layouts (`21×30 cm` 12-up default `10×4.5 cm`, plus A4 `21×29.7 cm` presets: 14-up, 21-up, 8-up, 4-up, 10-up, 24-up), up to 8 saved custom sizes in centimeters (`1–100 cm` sheet, `0.5–100 cm` sticker), and an **Auto-Fit Page Budget** calculator (`fitToPageBudget`) to fit N contacts into M sheets.
- **Typography & Styling:** 7 built-in font stacks (Outfit, DM Sans, Libre Baskerville, Source Serif 4, Georgia, Courier, System) + custom local font upload (`.ttf`, `.otf`, `.woff`, `.woff2` up to 6 MB via `FontFace` API), font size 6–72 pt, Bold, Italic, horizontal alignment (left/center/right), vertical alignment (top/middle/bottom), 40-step Undo/Redo (`Ctrl/⌘Z`, `Ctrl/⌘⇧Z`).
- **Company Logo Overlay:** Optional uploaded logo (PNG, JPEG, WebP, GIF; compressed locally to 408×144 px) rendered top-right (`3.4 × 1.2 cm`) on every sticker in both print and PDF output.
- **True-Scale Printing & Multi-Page PDF Export:** Dynamic `@page { size: ... }` CSS rules for 100%-scale printing across multi-sheet print bundles, plus direct client-side multi-page PDF download (`sticker-sheets.pdf`) via `jsPDF`.

---

## 2. Public Route Inventory

| URL | Page Type | Indexability | Metadata | Canonical | Schema | SEO Issues |
|---|---|---|---|---|---|---|
| `https://print.admarkdigitals.com/` | Product Web App (Homepage / Single-Page Tool) | Indexable (HTTP 200; no `noindex`) | Title (77 chars, truncates in SERPs), Meta description (157 chars), partial OG/Twitter | `https://print.admarkdigitals.com` (missing trailing slash vs live `/` root) | Standalone `SoftwareApplication` only (no `@graph`, no `@id`, no parent `@id` link, no `WebSite`/`WebPage`/`BreadcrumbList`/`HowTo`) | Missing `robots.txt` (404), missing `sitemap.xml` (404), missing `llms.txt`/`llms-full.txt` (404), missing `og:image` & `twitter:image` despite `summary_large_image`, missing `robots` meta, missing `site.webmanifest`, 1.32 MB render-blocking JS, zero-TTL caching on static vendor/asset files, immediate `#admark-modal` interstitial on load |
| `https://print.admarkdigitals.com/index.html` | Alias / Redirect | 308 Permanent Redirect → `/` | N/A | Redirects to `/` | N/A | Clean redirect via Vercel `cleanUrls: true`; canonical should match `/` with trailing slash |
| `https://print.admarkdigitals.com/google8de393d0e5f0ec53.html` | Search Console Verification File (local, pending deploy) | Verification utility (exclude from sitemap) | None (plain verification string) | None | None | Must remain crawlable for GSC verification and MUST be excluded from `sitemap.xml` |
| `https://print.admarkdigitals.com/robots.txt` | Crawler Policy | **404 Not Found** | N/A | N/A | N/A | Missing file; crawlers have no explicit sitemap pointer or AI crawler directives |
| `https://print.admarkdigitals.com/sitemap.xml` | XML Sitemap | **404 Not Found** | N/A | N/A | N/A | Missing file |
| `https://print.admarkdigitals.com/llms.txt` | AI / LLM Discovery Overview | **404 Not Found** | N/A | N/A | N/A | Missing file |
| `https://print.admarkdigitals.com/llms-full.txt` | AI / LLM Full Documentation | **404 Not Found** | N/A | N/A | N/A | Missing file |

---

## 3. Parent Company Investigation: Admark Digitals (`https://admarkdigitals.com/`)

Live inspection of `https://admarkdigitals.com/`, `/robots.txt`, `/sitemap.xml`, `/llms.txt`, and `/llms-full.txt` verified the following authoritative entity data:

- **Canonical Organization `@id`:** `https://admarkdigitals.com/#organization`
- **Official Brand / Legal Name:** Admark Digitals (also styled `AdMark Digitals` on main site)
- **Official Website:** `https://admarkdigitals.com/` (redirects root to `https://www.admarkdigitals.com/` on HTTP request, while canonical/sitemap/schema use `https://admarkdigitals.com/`)
- **Headquarters:** Prashanth Plaza, 5th Cross, 4th Main, Saraswathipuram, Mysuru 570009, Karnataka, India
- **Operational Cities:** Mysore (Mysuru), Bengaluru (Bangalore), Hyderabad
- **Verified Contact Points:**
  - Product Privacy / Grievance Email (verified in `index.html`): `connect@admarkdigitals.com`
  - Parent Site Phone (verified on `admarkdigitals.com`): `+91 96866 58055` (`+919686658055`)
  - Official Instagram (verified in `index.html` & HTTP 200): `https://www.instagram.com/admarkdigitals/`
- **Leadership (verified on `admarkdigitals.com` JSON-LD & `llms.txt`):** Tejasvi Jois (Founder & CEO), Harshith V. Malipatil (Co-founder & COO), Revanth Kumar S (CTO), Prajwal B. P. (CFO), Prashanth (Advisory Board)
- **Core Services:** Business Websites, Custom Software Development, SaaS & ERP Systems, WhatsApp Automations & Chat Agents, AI/ML Solutions, App Development
- **Verified Parent-Site Gaps Found During Reconnaissance:**
  1. `https://admarkdigitals.com/logo.png` (referenced in `admarkdigitals.com`'s own JSON-LD) currently returns **HTTP 404 Not Found**. By contrast, `https://print.admarkdigitals.com/assets/admark-logo.png` returns **HTTP 200 OK** (`image/png`, `612×408`, 58.7 KB). Our schema will reference the verified HTTP 200 asset URL.
  2. Neither `https://admarkdigitals.com/` nor `https://admarkdigitals.com/work` nor `https://admarkdigitals.com/llms.txt` currently links to `https://print.admarkdigitals.com/`. Adding reciprocal internal/ecosystem links on `admarkdigitals.com` is a high-priority pending action.

---

## 4. Technical, Metadata, Structured Data, AEO/GEO & Performance Weaknesses

### Critical & High Severity
1. **Missing `robots.txt` and `sitemap.xml` (HTTP 404):** No crawl policy or sitemap discovery file exists on `print.admarkdigitals.com`.
2. **Missing `llms.txt` and `llms-full.txt` (HTTP 404):** AI retrieval agents and LLM crawlers have no structured machine-readable summary of the tool or its relationship to Admark Digitals.
3. **Broken Social Card Image Configuration:** `<meta name="twitter:card" content="summary_large_image" />` is declared without `twitter:image` or `og:image`. Because the app actively encourages WhatsApp sharing via the floating share FAB and post-print toast, shared links currently render without any preview image.
4. **Disconnected & Incomplete JSON-LD:** Current `SoftwareApplication` JSON-LD lacks `@graph`, `@id` identifiers, parent organization `@id` (`https://admarkdigitals.com/#organization`), `WebSite`, `WebPage`, `BreadcrumbList`, `HowTo`, `isAccessibleForFree`, `browserRequirements`, and several implemented features (PDF export, custom font upload, auto-fit page budget, 7 precut presets, 100% browser-local processing).
5. **1.32 MB of Render-Blocking JavaScript:** `vendor/xlsx.full.min.js` (881 KB), `vendor/jspdf.umd.min.js` (366 KB), and `app.js` (71 KB) all load synchronously (`renderBlockingStatus: "blocking"` in Chrome Performance API), delaying First Paint and First Contentful Paint (`FP/FCP = 168 ms` locally; substantially higher on mobile 4G). Neither SheetJS nor jsPDF is needed during initial render.
6. **Zero Browser Caching on Static Assets:** `vercel.json` applies `Cache-Control: public, max-age=0, must-revalidate` globally to `/(.*)`, forcing revalidation of 1.25 MB of vendor JS and static PNG assets on every repeat visit.

### Medium Severity
7. **Canonical & URL Trailing-Slash Inconsistency:** `<link rel="canonical">`, `og:url`, `twitter:url`, and JSON-LD `url` use `https://print.admarkdigitals.com` without a trailing slash, while Vercel serves and redirects the root to `https://print.admarkdigitals.com/`.
8. **Title Tag Truncation Risk:** Current `<title>` is 77 characters (`Free Sticker Sheet Maker — Print Address Labels from Excel | Admark Digitals`), exceeding ~60–65 character SERP display budgets and truncating the brand name.
9. **Missing Standard Head Directives:** No explicit `<meta name="robots">`, `<meta name="author">`, `<meta name="application-name">`, `<meta name="theme-color">`, `<link rel="apple-touch-icon">`, `<link rel="manifest">`, or `<link rel="sitemap">`.
10. **Heading Order Before `<h1>`:** Two modal `<h2>` elements (`#admark-modal-title` and `#guide-title`) appear in DOM source order before the page's sole `<h1>` (`Turn an Excel list into printed stickers.`). *Documented only — not modified to preserve existing DOM/UI.*

### UX / Page Experience / Analytics Notes (Documented Only — No UI Changes Performed)
11. **Immediate Promotional Modal Interstitial (`#admark-modal`):** On first page load, `#admark-modal` renders visibly over a full-screen blurred overlay before the user interacts with the tool. Under Google's Page Experience / intrusive interstitial guidance, full-screen promotional modals shown immediately on entry (especially on mobile) can negatively affect user experience and LCP. *Per absolute restrictions, UI behavior is untouched; recommended for future product approval to trigger only after import/print/exit intent.*
12. **`Referrer-Policy: no-referrer`:** Strips referral headers on outbound clicks to `https://admarkdigitals.com`, preventing `admarkdigitals.com` analytics from attributing referral traffic to `print.admarkdigitals.com`. *Preserved to respect existing security policy; switching to `strict-origin-when-cross-origin` is documented as a pending business decision.*
13. **Analytics Scripts Not Embedded:** Consent banner and CSP are prepared for GTM/GA4/Meta Pixel, but no container/measurement ID script is embedded in `index.html`.
14. **External Link Ecosystem:** Zero incoming backlinks from `admarkdigitals.com` or third-party directories.
