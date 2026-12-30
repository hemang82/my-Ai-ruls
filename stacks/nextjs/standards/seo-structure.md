# Next.js SEO Structure Standard (`stacks/nextjs/standards/seo-structure.md`)

Consistent, crawl-friendly SEO rules for **Next.js App Router** projects — protecting search rankings across public pages while keeping private/auth pages properly excluded.

---

## 1. Indexable vs Private Routes (Crucial Split)
- **`(public)/` routes** (home, pricing, product, blog, about, contact): **Indexable** (`index: true, follow: true`) — full metadata, OG/Twitter tags, canonical URL, and `sitemap.ts` entry.
- **`(auth)/` & `(dashboard)/` routes** (login, register, admin, account, private settings): **`noindex, nofollow`** — exclude from `sitemap.ts`.

---

## 2. Metadata API (`metadata` / `generateMetadata`)
- Set global defaults (`metadataBase`, title template `%s | Site Name`, default OG image) once in `src/app/layout.tsx` using `src/config/site.ts`.
- Use the reusable helper `buildPageMetadata()` (starter: `stacks/nextjs/templates/seo-helpers.ts`) on every public page.
- Dynamic routes (e.g., `/blog/[slug]`, `/products/[id]`) must use `generateMetadata()` and handle missing items with `notFound()`.
- **Mandatory per public page:**
  - Unique `title` (**≤ 60 chars** recommended)
  - Unique `description` (**120–160 chars** recommended)
  - Absolute `canonical` URL (prevents duplicate-content issues with query params)
  - `openGraph` (`title`, `description`, `url`, `siteName`, `images`, `type`) & `twitter` card (`summary_large_image`)

---

## 3. Semantic HTML & Content Structure
- **Exactly one `<h1>` per page** matching the page's primary topic.
- Logical heading order (`h1 → h2 → h3`, do not skip levels just for styling).
- Use semantic landmarks (`<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<footer>`).
- Use descriptive link text (avoid generic *"click here"* / *"read more"* without context).

---

## 4. `sitemap.ts` & `robots.ts`
- **`src/app/sitemap.ts`:** List all public canonical URLs with accurate `lastModified` (dynamically fetch public slugs/products when applicable). Never include auth/dashboard URLs.
- **`src/app/robots.ts`:** Allow crawling of public routes, disallow private routes (`/api/`, `/dashboard/`, `/admin/`), and link to the absolute `sitemap` URL.

---

## 5. Images, Links, Performance & Structured Data
- Use **`next/image`** with descriptive `alt` text (`alt=""` only for purely decorative images), explicit `width`/`height` or `fill`, and `priority` only on the above-the-fold LCP hero image.
- Use **`next/link`** for internal navigation so crawlers discover links properly.
- Add **JSON-LD structured data** (`<script type="application/ld+json">`) on key public pages where relevant (e.g., `Organization`, `WebSite`, `Product`, `Article`, `BreadcrumbList`, `FAQPage`). Always serialize safely (`JSON.stringify`).
- Watch Core Web Vitals on high-traffic pages:
  - **LCP:** Server-render hero content, prioritize hero image, avoid blocking JS.
  - **CLS:** Reserve image/media/skeleton dimensions; use `next/font` with `display: 'swap'`.
  - **INP:** Keep `'use client'` lean; lazy-load heavy third-party widgets (`next/dynamic`).
- **Proper HTTP status codes:** Return real `404` (`notFound()`) for missing pages — never show a "Not Found" message with HTTP `200`.

---

## 6. Main Performance Goal: Lightweight & Fast Website
Every Next.js site must feel **fast, smooth, and lightweight** for real users and search engines (Core Web Vitals targets: **LCP `< 2.5s`**, **CLS `< 0.1`**, **INP `< 200ms`**):
- **Minimum Client JavaScript:** Default to **Server Components**; keep `'use client'` pushed down to tiny leaf interactive components only.
- **Lazy-Load Heavy Code:** Load charts, maps, rich editors, PDF viewers, and heavy modals via `next/dynamic` so initial page load stays light.
- **Defer Third-Party Scripts:** Wrap analytics/chat/widgets cleanly via `src/integrations/` and load non-critical scripts with `next/script` (`afterInteractive` or `lazyOnload`).
- **Lightweight Media & Fonts:** Use `next/image` (WebP/AVIF, right `sizes`, `priority` only on above-the-fold hero LCP image) and `next/font` (`display: 'swap'`, load only needed weights & subsets).
- **Zero Bundle Bloat:** Avoid duplicate/heavy npm libraries (check `package.json` first), use tree-shakeable imports, remove unused CSS/JS/dead code, and cache/revalidate public pages appropriately.

