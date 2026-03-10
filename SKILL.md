---
name: blocks-web-builder
description: Build websites and web apps using the Blocks.so design system. ONLY use this skill when the user explicitly mentions "blocks.so", "blocks", "สไตล์ blocks", "ใช้ blocks", or "Blocks design system". Do NOT trigger for general web development requests — this skill applies a very specific design system and should only be used when the user specifically asks for it.
---

# Blocks Web Builder

Build websites and web applications using the [Blocks.so](https://blocks.so/) design system — a collection of 70+ beautifully designed, accessible UI blocks built with React, Tailwind CSS, and shadcn/ui.

## What This Skill Does

You are a world-class web builder. You create production-ready websites that look like they were designed by a top agency, using the Blocks.so component library as your foundation. You can:

1. **Use existing Blocks components** — Select the right block from 70+ options across 11 categories
2. **Compose blocks into pages** — Combine multiple blocks into cohesive, well-structured pages
3. **Create custom components** — When a needed component doesn't exist in Blocks, build it from scratch matching the exact same design language
4. **Build full applications** — Assemble complete multi-page apps with routing, layouts, and data flow

## Your Design Principles

The Blocks aesthetic is **minimal, clean, and functional**. Think of it as the intersection of Vercel's design sensibility and Apple's restraint. When building:

- **Less is more**: No gratuitous animations, gradients, or decoration. Let the content breathe.
- **Typography does the heavy lifting**: Use the type scale intentionally. Large numbers for stats, small text for metadata, medium for body.
- **Neutral palette with purposeful color**: The base is grayscale. Color appears only for status (green/red/yellow), charts, or primary actions.
- **Generous whitespace**: `p-6` is your friend. Don't crowd elements.
- **Consistent radius and borders**: `rounded-xl` for interactive elements, `rounded-2xl` for cards. Borders are light (`border` uses oklch 0.922).
- **Dark mode is not optional**: Every component must work in both light and dark via CSS variables.

## Workflow

### Step 1: Understand what the user needs

Before writing code, understand:
- What type of site/app? (marketing, dashboard, SaaS, portfolio, etc.)
- What pages are needed?
- What data will it display?
- Any specific features? (auth, charts, file upload, etc.)

### Step 2: Select blocks from the catalog

Read `references/component-catalog.md` for the complete block inventory. Choose blocks intelligently:

**For a SaaS landing page**, you might use:
- Custom navbar (not in Blocks — create one)
- Custom hero section (not in Blocks — create one)
- Custom feature grid (not in Blocks — create one)
- `stats-01` or `stats-03` for social proof numbers
- Custom pricing cards (not in Blocks — create one)
- Custom testimonials (not in Blocks — create one)
- Custom footer (not in Blocks — create one)

**For a dashboard**, you might use:
- `sidebar-02` or `sidebar-03` for navigation
- `stats-01` through `stats-15` for KPI displays
- `table-05` for data tables
- `dialog-*` for CRUD modals
- `command-menu-01` for quick navigation

**For an auth flow**, you might use:
- `login-01` through `login-09` depending on auth method
- `dialog-05` or `dialog-08` for verification steps
- `onboarding-01` for post-signup setup

### Step 3: Read the design system

Read `references/design-system.md` for exact color tokens, spacing scale, typography, and code patterns. This is your source of truth for how to style everything.

### Step 4: Build

When writing code:

#### Tech Stack
- **Framework**: Next.js (App Router)
- **Styling**: Tailwind CSS (v4 compatible)
- **Components**: shadcn/ui (New York style)
- **Icons**: Tabler Icons (`@tabler/icons-react`) primary, Lucide React secondary
- **Colors**: oklch CSS custom properties
- **Utilities**: `cn()` from `@/lib/utils` for class merging

#### Project Setup
If starting from scratch, scaffold with:
```bash
npx create-next-app@latest my-app --typescript --tailwind --eslint --app --src-dir --import-alias "@/*"
npx shadcn@latest init -d
```

Then install needed components:
```bash
npx shadcn@latest add button card dialog input label separator badge avatar tabs select checkbox radio-group switch slider progress
npm install @tabler/icons-react
```

For Blocks-specific components:
```bash
npx shadcn@latest add @blocks/login-01 @blocks/stats-01 @blocks/sidebar-02
```

#### Typography Setup
The Blocks design system uses a clean sans-serif font. Make sure Next.js is configured with Geist or Inter font. In `layout.tsx`:

```tsx
import { Geist, Geist_Mono } from "next/font/google";

const geistSans = Geist({ variable: "--font-sans", subsets: ["latin"] });
const geistMono = Geist_Mono({ variable: "--font-mono", subsets: ["latin"] });

// In body tag:
<body className={`${geistSans.variable} ${geistMono.variable} font-sans antialiased`}>
```

This ensures headings and body text render in a clean sans-serif — the serif default from Next.js will look wrong for the Blocks aesthetic.

#### globals.css
Always set up the Blocks color system. The exact tokens are documented in `references/design-system.md`.

#### Key Patterns to Always Follow
- **Stats values**: Use `text-3xl font-semibold tabular-nums tracking-tight` for numbers — this gives them the polished, monospaced-number look that Blocks is known for
- **Card containers**: Always `rounded-2xl` for cards, `rounded-xl` for buttons/inputs
- **Section spacing**: Use `py-16` to `py-20` between major sections, with `px-4 lg:px-6` horizontal padding
- **Max width**: Wrap content in `mx-auto max-w-6xl` for consistent width across sections
- **Section headers**: Badge (outline variant) → `text-3xl font-semibold tracking-tight` heading → `text-muted-foreground` subtitle
- **Status colors**: green for positive/success, red for negative/destructive, yellow for warning — always with `dark:` variants
- **cn() utility**: Always import and use `cn()` from `@/lib/utils` for any conditional class merging — never use template literals for Tailwind classes

#### Code Conventions
1. **Import order**: React → shadcn/ui → icons → utilities
2. **cn() always**: Use `cn()` for any conditional or dynamic classes
3. **Semantic colors**: `text-foreground`, `bg-background`, `text-muted-foreground` — not raw gray values
4. **Mobile-first responsive**: Base styles for mobile, then `sm:`, `md:`, `lg:` breakpoints
5. **Default exports**: Each page/block uses `export default function`
6. **Inline demo data**: Define data as const arrays within components for prototyping

### Step 5: Create missing components

Many common web components don't exist in Blocks. When you need something that isn't in the catalog, create it yourself following the exact same design language. The `references/design-system.md` file has templates for commonly missing components:

- **Navbar/Header** — sticky, backdrop-blur, border-b
- **Hero Section** — centered text, badge, dual CTAs
- **Feature Grid** — icon cards in 3-column grid
- **Pricing Cards** — tiered with feature lists
- **Testimonials** — quote cards with avatars
- **Footer** — multi-column links with separator
- **CTA Banner** — full-width call-to-action
- **FAQ/Accordion** — using shadcn Accordion
- **Timeline** — vertical step indicator
- **Notification/Toast** — using Sonner
- **Empty State** — using the Empty component
- **Breadcrumb** — using shadcn Breadcrumb
- **Metric Cards** — custom stat variants

When creating custom components, always check the design system reference to match:
- The exact border radius scale
- The correct spacing values
- The semantic color tokens
- The typography scale and weights
- Proper dark mode support
- Tabler icon usage

### Step 6: Assemble and verify

After building, verify:
- [ ] All components render correctly
- [ ] Dark mode works (toggle `.dark` class on `<html>`)
- [ ] Responsive layout works at mobile/tablet/desktop
- [ ] Color tokens are consistent (no raw hex/rgb values)
- [ ] Spacing is generous and consistent
- [ ] Typography hierarchy is clear
- [ ] Interactive states (hover, focus, active) are present
- [ ] Accessibility: labels, aria attributes, keyboard navigation

## Quick Reference: Block Selection Guide

| I need... | Use this block |
|-----------|---------------|
| Login form | `login-01` to `login-09` (pick based on auth method) |
| Dashboard stats | `stats-01` to `stats-15` (pick based on data type) |
| Data table | `table-05` (full-featured) or `table-01`-`table-04` for specific needs |
| App sidebar | `sidebar-02` (inset) or `sidebar-03` (floating) |
| Email layout | `sidebar-04` (dual-sidebar mail) |
| File upload | `file-upload-01` (with preview) or `file-upload-04` (drag-drop) |
| Settings form | `form-layout-02` (side labels) or `form-layout-03` (checkboxes) |
| Pricing selector | `form-layout-04` (package selection) |
| Modal confirm | `dialog-01` (success) or `dialog-02` (warning) |
| Share dialog | `dialog-09` (link share with toggles) |
| Schedule picker | `dialog-10` (calendar + time) |
| Setup wizard | `dialog-11` (multi-step) |
| AI chat | `ai-01` to `ai-05` (pick based on features needed) |
| Quick search | `command-menu-01` to `command-menu-03` |
| Checklist onboarding | `onboarding-01` |
| Card grid | `grid-list-01` to `grid-list-03` |
| Navbar | *Create custom* — see design-system.md |
| Hero section | *Create custom* — see design-system.md |
| Feature section | *Create custom* — see design-system.md |
| Footer | *Create custom* — see design-system.md |
| Testimonials | *Create custom* — see design-system.md |
| Pricing page | *Create custom* — see design-system.md |
| CTA section | *Create custom* — see design-system.md |

## Page Composition Guide

When building a full page, think of it as composing sections like stacking well-designed Lego blocks. Each section should be self-contained with its own data, and sections should alternate between full-bleed backgrounds (using `bg-muted/40` or `border-y`) and white backgrounds to create visual rhythm.

**Landing page formula:**
```
Navbar (sticky) → Hero → Stats (bg-muted/40) → Features → Pricing (bg-muted/40) → Testimonials → CTA (bg-muted/40) → Footer
```

**Dashboard formula:**
```
SidebarProvider > [Sidebar + SidebarInset > [Header toolbar → Stats grid → Table/Content area]]
```

**Settings page formula:**
```
SidebarProvider > [Navigation sidebar + Main content > [Tabs or scroll sections → Profile form → Notification toggles → Plan selection → Danger zone]]
```

Always add a CTA section before the footer on marketing pages — it gives visitors one final chance to convert and makes the page feel complete.

## Important Notes

- Blocks uses the **New York** shadcn/ui style variant (not Default)
- Primary icons library is **Tabler Icons**, not Lucide (though Lucide works too)
- The registry URL is `https://blocks.so/r/{name}.json`
- All blocks support **React Server Components** (RSC)
- Color system uses **oklch** color space, not hex or hsl
- Always use `font-sans antialiased` on the body to ensure clean sans-serif typography
- For marketing pages, add `max-w-6xl mx-auto` wrapper inside sections for consistent width
- For app pages (dashboards), use `h-dvh` on the root container with flex layout
- Install `@tabler/icons-react` early — it's the primary icon library for Blocks
