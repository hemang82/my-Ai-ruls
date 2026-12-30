# Next.js UI & Theme Sync Standard (`stacks/nextjs/standards/ui-theme-sync.md`)

Keeps **fonts, colors, spacing, components, dark/light mode, and responsive layouts 100% consistent** across every page and every Next.js project.

> **Default Approach:** Tailwind CSS variables (`globals.css`) + `next/font` (works natively with `shadcn/ui` and custom Tailwind).
> *(If a project uses **Ant Design**, map these same semantic colors/fonts into `ConfigProvider` `theme.token` in `src/providers/app-providers.tsx`.)*

---

## 1. Single Source of Truth for Design Tokens
- Define **all** semantic tokens once in `src/app/globals.css` (starter: `stacks/nextjs/templates/theme-tokens.css`):
  - Surfaces: `--background`, `--card`, `--muted`, `--popover`
  - Text: `--foreground`, `--muted-foreground`
  - Brand & Status: `--primary`, `--primary-foreground`, `--secondary`, `--accent`, `--success`, `--warning`, `--destructive`
  - Borders & Focus: `--border`, `--ring`
  - Radius: `--radius`
- **No random hardcoded hex/RGB colors** in feature components (e.g., avoid `#1d4ed8`, `#f5f5f5` inline). Always use semantic token classes (`bg-primary`, `text-muted-foreground`, `border-border`).
- **Dark / Light Sync:** Both themes define the exact same token names — no one-off `dark:bg-[#...]` overrides inside random pages.
- **End-to-End Project Sync:** Every page, layout, modal, drawer, dropdown, form, table, toast, and `Loading / Empty / Error` state across the **entire project** must consume these same tokens and `next/font` variables.
- **External Theme / Template Rule:** When bringing in any third-party theme or template, map it into **our** `globals.css` / `theme-tokens.css` first (after `Yes / No` confirmation) — never run two competing theme systems side-by-side.

---

## 2. Font Sync (`next/font` Only)
- Load fonts **once** in `src/app/layout.tsx` via `next/font/google` or `next/font/local` (zero external `<link>` font tags).
- Expose CSS variables (`--font-sans`, `--font-mono`, optional `--font-display`) and attach them on `<html>`.
- Map Tailwind font utilities to those variables so every heading, body, input, and button stays synced.
- Always set `display: 'swap'` to prevent invisible text during load (CLS/LCP friendly).

---

## 3. Consistent UI Hierarchy & Spacing
- Use a single predictable type scale (`text-xs` min for UI meta/badges, `text-sm` body/controls, clear `h1 > h2 > h3` hierarchy).
- Standard spacing rhythm (`gap-2`, `gap-4`, `gap-6`, consistent container padding `px-4 sm:px-6 lg:px-8`).
- Reuse `components/ui/`, `components/layout/`, and `components/shared/` **before** building any new card, modal, button, or table.
- Keep components focused (~200 lines max; split cleanly when larger).

---

## 4. Mandatory Responsive Breakpoints
Every page/feature UI must work cleanly without horizontal overflow at:
- **Mobile:** `375px` (single column, touch targets ≥ `40px`, readable text, no clipped buttons)
- **Tablet:** `768px` (balanced 2-column grids / collapsible nav)
- **Laptop:** `1280px` (standard desktop layout)
- **Wide Desktop:** `1440px` (max-width containers, no over-stretched lines)

---

## 5. Mandatory UI States & Accessibility
Every data-fetching or interactive screen must clearly handle:
1. **Loading** (skeleton or clean spinner — match layout shape to reduce CLS)
2. **Empty** (clear message + next action CTA when list/search has no results)
3. **Error** (human-friendly message + retry option)
4. **Disabled / Submitting** (prevent double-submit on buttons/forms)

Accessibility baseline:
- Proper `<label>` linked to inputs, clear inline Zod validation messages
- Semantic `<button>` / `<a href>` (`next/link`), never clickable `<div>`
- Visible keyboard focus rings (`focus-visible:ring`) and meaningful `alt` text on `next/image`
- Readable color contrast in both light and dark modes (WCAG AA target: `4.5:1` for body text)

---

## 6. Reference / Figma Sync Checklist
When a Figma link or screenshot is provided:
1. Check if Figma colors/fonts match existing project tokens first (ask before changing global tokens!).
2. Reuse existing shared components; only create new `components/ui/` primitives when genuinely missing.
3. Verify desktop **and** mobile layout states + hover/focus/error/loading states before marking ready.
