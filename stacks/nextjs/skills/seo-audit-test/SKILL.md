---
name: seo-audit-test
description: >-
  Run a strict page-wise SEO audit on Next.js (App Router) pages using our SEO
  manager (`lib/seo.ts`, `config/site.ts`, `sitemap.ts`, `robots.ts`),
  producing an accurate per-page report that includes concrete SEO improvement
  and ranking suggestions inside the report itself. Use when adding/updating a
  page or when the user asks for an SEO audit or ranking improvements.
---

# Next.js Page-Wise SEO Audit & Ranking Suggestions

Follow global `AGENTS.md`, `stacks/nextjs/RULES.md`, and `stacks/nextjs/standards/seo-structure.md`.
**Always audit page-wise.** Do not edit code or `docs/seo-tracker.md` without user confirmation.

## Steps

1. **Global SEO Manager Check (Once Per Run)**
   Check:
   - `src/app/layout.tsx` (`metadataBase`, title template `%s | Site Name`, default OG image)
   - `src/config/site.ts` (site name, base URL)
   - `src/lib/seo.ts` (`buildPageMetadata()`, `safeJsonLd()`)
   - `src/app/sitemap.ts` (public URLs only) & `src/app/robots.ts` (blocks `/api/`, private routes, links sitemap)
   - If missing or out of sync → stop and trigger the **`Yes / No` Pre-Work Standard-Sync Gate**.

2. **Classify & Audit EVERY Target Page Individually (Page-Wise)**
   - **Private / Auth / Dashboard pages** (`/login`, `/register`, `/dashboard/*`, `/admin/*`):
     - Verify `robots: { index: false, follow: false }`.
     - Verify **excluded** from `src/app/sitemap.ts`.
     - Verify clean single `<h1>` and zero accidental public OG leaks.
   - **Public / Marketing / Dynamic pages** (`/`, `/pricing`, `/blog/[slug]`, `/products/[id]`):
     1. Uses `buildPageMetadata()` or dynamic `generateMetadata()` (no duplicate/hardcoded tags).
     2. **Title:** present, unique across audited pages, **≤ 60 chars** recommended.
     3. **Meta Description:** present, unique, **120–160 chars** recommended.
     4. **Canonical URL:** absolute, clean (no stray query params).
     5. **Open Graph & Twitter:** `og:title`, `og:description`, `og:url`, `og:image` (`1200×630`), `twitter:card` (`summary_large_image`).
     6. **Semantic HTML:** exactly **one `<h1>`**, valid `h1 → h2 → h3` order, semantic landmarks (`<header>`, `<nav>`, `<main>`, `<footer>`).
     7. **Images & Links:** `next/image` with descriptive `alt`, `priority` only on above-the-fold hero image, valid `next/link` internal links with descriptive anchor text.
     8. **Structured Data (JSON-LD):** added via `safeJsonLd()` where relevant (`Organization`, `WebSite`, `Product`, `Article`, `BreadcrumbList`, `FAQPage`).
     9. **Sitemap & Status Code:** listed in `sitemap.ts` with `lastModified`; real `200` on valid route and real `404` (`notFound()`) on invalid slug/ID.
     10. **Lightweight & Fast Load:** minimal `'use client'` JS, heavy widgets lazy-loaded (`next/dynamic`), non-critical third-party scripts deferred (`next/script`), optimized `next/image` & `next/font` weights/subsets, no bloated/duplicate imports (CWV targets: LCP `< 2.5s`, CLS `< 0.1`, INP `< 200ms`).

3. **Runtime / Live HTML Check (When URL or Browser Is Available)**
   - Inspect actual rendered `<title>`, `<meta>`, `<link rel="canonical">`, `<h1>`, `/sitemap.xml`, `/robots.txt`, and HTTP status codes.
   - Run Lighthouse SEO / Core Web Vitals checks if Playwright/Chrome/Lighthouse is available.
   - **Honesty Rule:** If no running dev/live URL or browser tool is available, finish the static code audit and clearly mark runtime items as **`Skipped / Pending Live URL`**. Never fake a `Pass`.

4. **Generate Actionable Ranking & Improvement Suggestions (Inside Every Public Page Report!)**
   For **each public page**, include prioritized, practical suggestions explaining **what to improve to help rank higher** (grouped by **High / Medium / Low** impact):
   - **Search Intent & Keywords:** align `<h1>`, `title`, first paragraph, and URL slug with what users actually search.
   - **CTR Optimization:** sharper benefit-driven title/description (numbers, clarity, avoid truncation).
   - **Content & Structure:** fill thin content gaps, add scannable `<h2>` sections, concise FAQ block (+ `FAQPage` schema where fitting).
   - **Internal Linking:** link related pages/articles/products with descriptive anchor text.
   - **Rich Snippets / Schema:** recommend exact JSON-LD schema type for that page.
   - **Core Web Vitals (LCP / CLS / INP):** server-render key content, hero image `priority`, reserve dimensions, `next/dynamic` for heavy widgets.
   - **Trust / E-E-A-T Signals:** author/date/contact/reviews/clear pricing or policies where relevant.
   *(Note honestly: on-page & technical SEO raise ranking potential strongly, while final Google rank also depends on competition, backlinks, domain authority, and Search Console data — no guaranteed #1 claims.)*

5. **Output Accurate Page-Wise Report**
   - Summary table:
     | Page (Route) | Type | Title / Desc | H1 | OG / Canon | Sitemap | Status | Top Issue |
     | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
     | `<route>` | `Public/Private` | `Pass/Fail/N/A` | `Pass/Fail` | `Pass/Fail/N/A` | `Yes/No` | `Pass/Fail/Blocked` | `<detail or ->` |
   - Immediately below each public page row/block, list its **SEO Improvement & Ranking Suggestions** (`High` / `Medium` / `Low`).

6. **Next Actions (Strict Safety)**
   - Offer **Preview-First** fixes for any code/meta issue.
   - Ask explicit **`Yes / No` confirmation** before saving the report & suggestions into `docs/seo-tracker.md` (`lastTestedAt`, `nextDueAt = +48h`).
