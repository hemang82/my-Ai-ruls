# Page-Wise SEO Tracker (`docs/seo-tracker.md`)

> **Rule:** Never create or edit this file without explicit user confirmation. If stale, remind the user every **5 chats**.
> **Core Gate:** Uses our SEO manager (`src/lib/seo.ts` + `src/config/site.ts` + `sitemap.ts` + `robots.ts`). Check on **first add**, then re-test every **48 hours (2 days)** on live/staging URLs.

---

## Global SEO Manager Baseline
- **Global Metadata Defaults (`src/app/layout.tsx` + `src/config/site.ts`):** `[ ] Pass / [ ] Drift`
- **Metadata Helper (`src/lib/seo.ts` — `buildPageMetadata` + `safeJsonLd`):** `[ ] Pass / [ ] Drift`
- **`src/app/sitemap.ts` Active & Valid (public URLs only):** `[ ] Pass / [ ] Drift`
- **`src/app/robots.ts` Active & Valid (blocks `/api/`, private routes):** `[ ] Pass / [ ] Drift`
- **Last Global SEO Audit:** `<YYYY-MM-DDTHH:mmZ>` | **Next Due (+48h):** `<YYYY-MM-DDTHH:mmZ>`

---

## Page-Wise SEO Summary

| Page / Route | Indexable | Title (≤60c) | Desc (120–160c) | Single `<h1>` | Canonical | OG / Twitter | `alt` & Links | Sitemap | Status | Last Tested | Next Due (+48h) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- | :--- |
| `/` | `index` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Yes` | `Untested` | `-` | `-` |
| `/pricing` | `index` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Untested` | `Yes` | `Untested` | `-` | `-` |
| `/login` | `noindex` | `Untested` | `N/A` | `Untested` | `N/A` | `N/A` | `Untested` | `No` | `Untested` | `-` | `-` |
| `/dashboard` | `noindex` | `Untested` | `N/A` | `Untested` | `N/A` | `N/A` | `Untested` | `No` | `Untested` | `-` | `-` |

*Allowed Status values:* `Pass` | `Fail` | `Blocked` | `Untested` | `N/A`

---

## Exact Pass Conditions (Per Page — Copy Block for Each New Page)

### Page: `<Page Name>` (`<route>`)
- **Route Type:** `Public (index, follow)` | `Private / Auth (noindex, nofollow)`
- **Status:** `Untested` | **Last Tested:** `-` | **Next Due (+48h):** `-`
- **Conditions (Public pages — ALL applicable items required for `Pass`):**
  - [ ] **Uses Our SEO Helper:** Built via `buildPageMetadata()` (or dynamic `generateMetadata()`) — no missing/hardcoded duplicate tags
  - [ ] **Unique Title:** Present, descriptive, unique across site (**≤ 60 chars** recommended)
  - [ ] **Unique Meta Description:** Present, compelling, unique (**120–160 chars** recommended)
  - [ ] **Canonical URL:** Absolute, clean canonical URL set (no stray query params)
  - [ ] **Open Graph & Twitter:** `og:title`, `og:description`, `og:url`, `og:image` (`1200×630`), and `twitter:card` (`summary_large_image`) set
  - [ ] **Semantic Headings:** Exactly **one `<h1>`**, logical `h1 → h2 → h3` order (no skipped levels)
  - [ ] **Semantic Landmarks & Links:** Uses `<header>/<nav>/<main>/<footer>` and descriptive `next/link` text (no broken links)
  - [ ] **Image Optimization & `alt`:** Uses `next/image` with meaningful `alt` text (`priority` only on hero LCP image)
  - [ ] **Sitemap & Robots:** Public route included in `sitemap.ts`; private/auth routes excluded and marked `noindex, nofollow`
  - [ ] **Structured Data (JSON-LD):** Added via `safeJsonLd()` where applicable (`Organization`, `Article`, `Product`, `BreadcrumbList`, `FAQPage`) *(mark `N/A` if not needed)*
  - [ ] **HTTP Status & CWV Sanity:** Returns real `200` (and real `404` via `notFound()` for missing slugs); no obvious LCP/CLS blockers (`next/font` swap + image dimensions set)
  - [ ] **Lightweight & Fast Load:** Minimal `'use client'` JS, heavy widgets lazy-loaded (`next/dynamic`), non-critical scripts deferred (`next/script`), no heavy/duplicate bundle imports (targets: LCP `< 2.5s`, CLS `< 0.1`, INP `< 200ms`)
- **SEO Improvement & Ranking Suggestions (To Help Rank Higher):**
  - **High Impact:** `<e.g., align H1/title with target keyword intent, fix duplicate title/canonical, add missing schema>`
  - **Medium Impact:** `<e.g., strengthen description for CTR, add FAQ/comparison section, add internal links>`
  - **Low Impact:** `<e.g., tighten image alt text, optimize secondary subheadings>`
  *(Note: Final rankings also depend on competition, backlinks, domain authority, and Google Search Console data.)*
- **Notes / Issues:** `-`
