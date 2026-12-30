# Next.js Folder Structure Standard (`stacks/nextjs/standards/folder-structure.md`)

A **developer-friendly, high-scale Next.js (App Router + TypeScript)** structure designed to stay easy to understand for any developer — from a small app to a **10,000+ daily users** production codebase with heavy third-party integrations.

> **Core Principles:**
> - **Create folders only when needed** (no empty placeholder bloat in small apps).
> - **Legacy / existing repos:** Never rename or move existing working folders without explicit user confirmation. Apply this structure to **new** modules/features only.
> - **Monorepo support:** Use `src/` for standalone Next.js apps, or `client/src/` for monorepos.

---

## Standard Folder Tree

```text
src/
├── app/                         # Routes, layouts, metadata & boundaries ONLY (thin!)
│   ├── (public)/                # Public / SEO pages (home, pricing, about, blog)
│   ├── (auth)/                  # Auth pages (login, register, forgot-password) — noindex
│   ├── (dashboard)/             # Protected app routes (nested layouts by role/section)
│   ├── api/                     # Route handlers / webhooks (only if Next.js serves them)
│   ├── sitemap.ts               # Dynamic/static SEO sitemap
│   ├── robots.ts                # Search engine crawl rules
│   ├── layout.tsx               # Root layout (next/font + <AppProviders />)
│   ├── loading.tsx              # Root loading boundary
│   ├── error.tsx                # Root error boundary
│   ├── not-found.tsx            # Custom 404 page
│   └── globals.css              # Design tokens (CSS variables) & Tailwind entry
│
├── features/                    # Domain modules (1 business feature = 1 folder)
│   └── <module>/                # e.g. auth, users, billing, orders, analytics
│       ├── components/          # UI used only by this feature
│       ├── hooks/               # Feature hooks (data fetching / state logic)
│       ├── services/            # Feature API calls (using lib/axios.ts)
│       ├── types.ts             # Feature TypeScript types
│       ├── schema.ts            # Zod validation schemas (forms + payloads)
│       ├── constants.ts         # Feature enums/constants (optional)
│       └── index.ts             # Public exports (other features import ONLY from here)
│
├── components/                  # Truly shared, business-free UI
│   ├── ui/                      # Atomic UI (Button, Input, Dialog, Card, Skeleton)
│   ├── layout/                  # Header, Sidebar, Footer, PageShell
│   └── shared/                  # Reusable composites (DataTable, EmptyState, ErrorState)
│
├── integrations/                # ALL third-party SDKs wrapped here (Adapter Pattern)
│   ├── analytics/               # GA4 / GTM / PostHog
│   ├── monitoring/              # Sentry / error tracking
│   ├── payments/                # Stripe / Razorpay client helpers
│   ├── storage/                 # S3 / Cloudinary helpers
│   ├── maps/                    # Google Maps / Mapbox
│   └── realtime/                # Socket.io / Pusher
│
├── services/                    # Shared API services used by 3+ features (optional)
│   ├── upload.service.ts
│   └── notification.service.ts
│
├── providers/                   # React context providers (keeps app/layout.tsx clean)
│   └── app-providers.tsx        # Theme, QueryClient, Auth, Toast, Analytics
│
├── store/                       # Global CLIENT state only (Zustand — UI/session, not API lists)
│
├── lib/                         # Pure infrastructure & reusable helpers
│   ├── axios.ts                 # Single Axios client + interceptors + 401 redirect
│   ├── api-types.ts             # ApiResponse<T, M>, PaginationMeta, NormalizedApiError
│   ├── seo.ts                   # buildPageMetadata() + JSON-LD helpers
│   ├── logger.ts                # Controlled logging (no stray console.log in prod)
│   ├── format.ts                # Date, currency, number formatters
│   └── utils.ts                 # cn() and tiny pure helpers
│
├── config/                      # Centralized app configuration
│   ├── env.ts                   # Zod-validated env (server-only vs NEXT_PUBLIC_)
│   ├── routes.ts                # All route paths (no hardcoded route strings)
│   ├── site.ts                  # Site name, base URL, default SEO meta
│   └── feature-flags.ts         # Safe feature toggles (optional)
│
├── hooks/                       # Generic shared hooks (useDebounce, useMediaQuery)
├── types/                       # Truly global TypeScript types
├── server/                      # Server-only code (`import 'server-only'`) — optional
└── proxy.ts (or middleware.ts)  # Auth redirects / security headers (match Next.js version)

tests/                           # Outside src/ (zero impact on production bundle)
├── e2e/                         # Playwright UI, SEO, functional & 2-day cron tests
└── unit/                        # Optional unit tests (schemas, formatters, helpers)
```

---

## Quick Decision Guide ("Where Does This File Go?")

| What are you adding? | Put it here |
| :--- | :--- |
| A new page/URL | `src/app/<group>/<route>/page.tsx` *(thin — renders feature component)* |
| A new business feature (e.g., `orders`) | `src/features/orders/` |
| A generic button, input, modal, badge | `src/components/ui/` |
| Navbar, sidebar, footer, app shell | `src/components/layout/` |
| Reusable table, empty/error state | `src/components/shared/` |
| An API call used only by `orders` | `src/features/orders/services/` |
| An API call shared by 3+ features | `src/services/` |
| Stripe, Razorpay, Sentry, GA4, Maps, S3 | `src/integrations/<vendor>/` |
| Theme / Query / Toast / Auth provider | `src/providers/` |
| Pure helper (date, money, `cn`) | `src/lib/` |
| Hardcoded route string or env var | `src/config/routes.ts` / `src/config/env.ts` |
| Playwright / E2E / smoke test | `tests/e2e/` |

---

## 4 Golden Boundary Rules (Prevents Spaghetti at Scale)
1. **Thin `app/` Layer:** Keep route files focused on routing, metadata, layouts, and composition — no heavy logic or giant JSX trees.
2. **Feature Isolation:** `features/A/` must **never** import internal files of `features/B/`. Import only from `features/B/index.ts` (public API) if cross-feature reuse is truly needed.
3. **Wrap Every Third-Party SDK:** Never scatter Stripe, Razorpay, Sentry, GA4, or Maps imports inside UI components. Wrapping them inside `integrations/<vendor>/` makes swaps and debugging painless.
4. **High-Traffic Performance Hygiene:**
   - Default to **Server Components**; keep `'use client'` pushed down to leaf interactive components.
   - Lazy-load heavy client widgets (charts, rich editors, maps, PDF viewers) with `next/dynamic`.
   - Keep server API cache in Server Components / TanStack Query — don't duplicate full API lists in `store/`.
