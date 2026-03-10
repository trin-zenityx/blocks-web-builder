# Blocks.so Design System Reference

Complete design tokens, patterns, and code conventions for building websites that match the Blocks.so aesthetic.

## Table of Contents
1. [Color System](#color-system)
2. [Typography](#typography)
3. [Spacing & Layout](#spacing--layout)
4. [Border Radius](#border-radius)
5. [Component Patterns](#component-patterns)
6. [Code Conventions](#code-conventions)
7. [Creating Custom Components](#creating-custom-components)

---

## Color System

Blocks uses CSS custom properties with oklch color space for precise, perceptually uniform colors.

### Light Mode (`:root`)
```css
--background: oklch(1 0 0);           /* Pure white */
--foreground: oklch(0.145 0 0);       /* Near black */
--card: oklch(1 0 0);
--card-foreground: oklch(0.145 0 0);
--popover: oklch(1 0 0);
--popover-foreground: oklch(0.145 0 0);
--primary: oklch(0.205 0 0);          /* Very dark gray (primary buttons) */
--primary-foreground: oklch(0.985 0 0); /* Near white text on primary */
--secondary: oklch(0.97 0 0);         /* Light gray */
--secondary-foreground: oklch(0.205 0 0);
--muted: oklch(0.97 0 0);
--muted-foreground: oklch(0.556 0 0); /* Medium gray for secondary text */
--accent: oklch(0.97 0 0);
--accent-foreground: oklch(0.205 0 0);
--destructive: oklch(0.577 0.245 27.325); /* Red */
--border: oklch(0.922 0 0);           /* Light gray border */
--input: oklch(0.922 0 0);
--ring: oklch(0.708 0 0);
```

### Dark Mode (`.dark`)
```css
--background: oklch(0.145 0 0);
--foreground: oklch(0.985 0 0);
--card: oklch(0.205 0 0);
--card-foreground: oklch(0.985 0 0);
--primary: oklch(0.985 0 0);
--primary-foreground: oklch(0.205 0 0);
--secondary: oklch(0.269 0 0);
--secondary-foreground: oklch(0.985 0 0);
--muted: oklch(0.269 0 0);
--muted-foreground: oklch(0.708 0 0);
--destructive: oklch(0.396 0.141 25.723);
--border: oklch(1 0 0 / 10%);         /* White at 10% opacity */
--input: oklch(1 0 0 / 15%);
--ring: oklch(0.556 0 0);
```

### Chart Colors
```css
--chart-1: oklch(0.646 0.222 41.116);  /* Orange */
--chart-2: oklch(0.6 0.118 184.714);   /* Teal */
--chart-3: oklch(0.398 0.07 227.392);  /* Dark blue */
--chart-4: oklch(0.828 0.189 84.429);  /* Yellow */
--chart-5: oklch(0.769 0.188 70.08);   /* Gold */
```

### Sidebar-specific Colors
```css
--sidebar: oklch(0.985 0 0);
--sidebar-foreground: oklch(0.145 0 0);
--sidebar-primary: oklch(0.205 0 0);
--sidebar-primary-foreground: oklch(0.985 0 0);
--sidebar-accent: oklch(0.97 0 0);
--sidebar-accent-foreground: oklch(0.205 0 0);
--sidebar-border: oklch(0.922 0 0);
--sidebar-ring: oklch(0.708 0 0);
```

### Status/Semantic Colors (used inline)
```
Positive/Success: text-green-800 dark:text-green-400, bg-green-100 dark:bg-green-900
Negative/Error: text-red-800 dark:text-red-400, bg-red-100 dark:bg-red-900
Warning: text-yellow-800 dark:text-yellow-400, bg-yellow-100 dark:bg-yellow-900
Info: text-blue-800 dark:text-blue-400, bg-blue-100 dark:bg-blue-900
```

---

## Typography

### Font Families
- **Sans**: `var(--font-sans)` — System sans-serif stack
- **Mono**: `var(--font-mono)` — Berkeley Mono Variable or system monospace

### Text Scale (Tailwind classes)
```
text-xs    → 0.75rem (12px)   — Badges, metadata, secondary info
text-sm    → 0.875rem (14px)  — Body text, form labels, descriptions
text-base  → 1rem (16px)      — Standard body
text-lg    → 1.125rem (18px)  — Section headers
text-xl    → 1.25rem (20px)   — Card titles, dialog titles
text-2xl   → 1.5rem (24px)    — Page section headers
text-3xl   → 1.875rem (30px)  — Stat values, hero numbers
```

### Font Weights
```
font-normal   → 400 — Body text
font-medium   → 500 — Labels, navigation items
font-semibold → 600 — Headings, card titles, stat labels
font-bold     → 700 — Rare, only for extreme emphasis
```

### Key Typography Patterns
- Stat values: `text-3xl font-semibold tabular-nums tracking-tight`
- Card titles: `text-xl font-semibold` or `font-medium`
- Body/descriptions: `text-sm text-muted-foreground`
- Labels: `text-sm font-medium`
- Metadata/badges: `text-xs font-medium`
- Links: `underline underline-offset-4` or `hover:underline`

---

## Spacing & Layout

### Container Pattern
```
p-4 sm:p-6          — Card/section content padding
p-10                 — Page-level wrapper padding
px-4 lg:px-6         — Horizontal padding with responsive increase
py-10                — Vertical page padding
```

### Grid Patterns
```
grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4    — Stats grid
grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-4    — Card grid
grid grid-cols-2 gap-4                                    — Two-column form
```

### Flex Patterns
```
flex items-center justify-between       — Header/toolbar rows
flex items-center gap-2                 — Inline elements with icon
flex flex-col gap-4                     — Vertical stack
flex flex-col-reverse md:flex-row       — Mobile-first responsive
```

### Spacing Scale
```
gap-0.5 / space-x-0.5  — Tight inline (icon + text in badge)
gap-1 / space-x-1      — Compact inline elements
gap-2 / space-x-2      — Standard inline spacing
gap-3                   — Between form fields
gap-4 / space-y-4      — Between cards/sections
gap-6 / space-y-6      — Between major sections
gap-8                   — Large section separation
```

### Full-page Layout
```
min-h-dvh                              — Full viewport height
flex flex-col items-center justify-center — Centered content (login pages)
h-dvh w-full                           — Full screen layouts (sidebar apps)
```

---

## Border Radius

### Radius Tokens
```css
--radius: 0.625rem;  /* 10px base */
```
```
rounded-sm  → calc(var(--radius) - 4px) = 6px
rounded-md  → calc(var(--radius) - 2px) = 8px
rounded-lg  → var(--radius) = 10px
rounded-xl  → calc(var(--radius) + 4px) = 14px — Buttons, inputs
rounded-2xl                                     — Cards
rounded-3xl                                     — Dialogs, large cards
rounded-full                                    — Avatars, circular elements
```

### Where Each Radius Is Used
- **rounded-xl**: Buttons, input fields, select triggers
- **rounded-2xl**: Cards, dropdown menus
- **rounded-3xl**: Dialog content, large modal panels
- **rounded-full**: Avatars, circular badges, toggle switches

---

## Component Patterns

### Card with Stats
```tsx
<Card className="rounded-xl">
  <CardContent className="p-4 sm:p-6">
    <p className="text-sm text-muted-foreground">Label</p>
    <p className="text-3xl font-semibold tabular-nums tracking-tight">$12,345</p>
    <Badge variant="outline" className={cn(
      changeType === "positive"
        ? "text-green-800 dark:text-green-400"
        : "text-red-800 dark:text-red-400"
    )}>
      {change}
    </Badge>
  </CardContent>
</Card>
```

### Dialog Pattern
```tsx
<Dialog open={open} onOpenChange={setOpen}>
  <DialogContent className="gap-0 p-0 sm:max-w-md">
    <DialogHeader className="p-6 pb-0">
      <DialogTitle>Title</DialogTitle>
      <DialogDescription>Description text</DialogDescription>
    </DialogHeader>
    <div className="p-6 space-y-4">
      {/* Form content */}
    </div>
    <DialogFooter className="border-t p-4">
      <Button variant="outline">Cancel</Button>
      <Button>Confirm</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

### Form Layout Pattern
```tsx
<div className="space-y-6">
  <div className="grid grid-cols-2 gap-4">
    <div className="space-y-2">
      <Label htmlFor="name">Name</Label>
      <Input id="name" placeholder="John Doe" />
    </div>
    <div className="space-y-2">
      <Label htmlFor="email">Email</Label>
      <Input id="email" type="email" placeholder="john@company.com" />
    </div>
  </div>
</div>
```

### Sidebar App Layout
```tsx
<SidebarProvider>
  <div className="relative flex h-dvh w-full">
    <AppSidebar />
    <SidebarInset className="flex flex-col">
      {/* Main content */}
    </SidebarInset>
  </div>
</SidebarProvider>
```

### Status Badge Pattern
```tsx
<Badge variant="outline" className={cn(
  "gap-1",
  status === "active" && "text-green-800 dark:text-green-400",
  status === "pending" && "text-yellow-800 dark:text-yellow-400",
  status === "blocked" && "text-red-800 dark:text-red-400"
)}>
  <IconPoint className="size-3 fill-current" />
  {status}
</Badge>
```

---

## Code Conventions

### Import Ordering
```tsx
// 1. React and framework imports
import { useState } from "react";

// 2. shadcn/ui components
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";

// 3. Icons (Tabler preferred, Lucide secondary)
import { IconArrowUp, IconSettings } from "@tabler/icons-react";

// 4. Utilities
import { cn } from "@/lib/utils";
```

### Component Pattern
```tsx
// Default export for blocks
export default function BlockName() {
  // State at the top
  const [open, setOpen] = useState(true);

  // Data arrays inline (for demo)
  const items = [
    { id: 1, name: "Item", value: 100 },
  ];

  return (
    // Outermost wrapper
    <div className="p-10">
      {/* Component tree */}
    </div>
  );
}
```

### Key Conventions
1. **cn() for conditional classes**: Always use `cn()` from `@/lib/utils` for dynamic class merging
2. **Tailwind-only styling**: No inline styles, no CSS modules, no styled-components
3. **Semantic color tokens**: Use `text-foreground`, `text-muted-foreground`, `bg-background` etc.
4. **Responsive mobile-first**: Start with mobile layout, add `sm:`, `md:`, `lg:` breakpoints
5. **Dark mode via .dark class**: All colors should work in both modes via CSS variables
6. **Icon sizing**: `size-4` (16px) for inline, `size-5` (20px) for buttons, `size-6` (24px) for emphasis
7. **Data inline**: Demo data defined as const arrays within the component
8. **Default exports**: Blocks use `export default function`

---

## Creating Custom Components

When a needed component doesn't exist in Blocks, create one matching these principles:

### Style Matching Checklist
1. Use the same oklch color tokens (not hex/rgb)
2. Use the same border-radius scale (rounded-xl for interactive, rounded-2xl for containers)
3. Match the spacing scale (p-4/p-6 for content, gap-2/gap-4 for elements)
4. Use text-sm as default body size, text-muted-foreground for secondary text
5. Include dark mode support via CSS variable colors
6. Use Tabler Icons primarily, Lucide as fallback
7. Add hover states: `hover:bg-accent` for interactive elements
8. Use `transition-colors` for smooth state changes
9. Include `focus-visible:ring-2 focus-visible:ring-ring` for accessibility
10. Match the minimal, clean aesthetic — no unnecessary decoration

### Missing Component Templates

**Pricing Card** (not in Blocks):
```tsx
<Card className="rounded-2xl">
  <CardHeader className="p-6">
    <Badge variant="outline" className="w-fit">{tier}</Badge>
    <CardTitle className="text-2xl">{name}</CardTitle>
    <CardDescription>{description}</CardDescription>
    <p className="text-3xl font-semibold tracking-tight">${price}<span className="text-sm font-normal text-muted-foreground">/mo</span></p>
  </CardHeader>
  <CardContent className="p-6 pt-0 space-y-3">
    {features.map(f => (
      <div key={f} className="flex items-center gap-2 text-sm">
        <IconCheck className="size-4 text-green-600" />
        {f}
      </div>
    ))}
  </CardContent>
  <CardFooter className="p-6 pt-0">
    <Button className="w-full">{cta}</Button>
  </CardFooter>
</Card>
```

**Hero Section** (not in Blocks):
```tsx
<section className="flex flex-col items-center justify-center gap-6 py-20 px-4 text-center">
  <Badge variant="outline" className="gap-1">
    <IconSparkles className="size-3" />
    New Release
  </Badge>
  <h1 className="text-4xl font-semibold tracking-tight sm:text-5xl lg:text-6xl">
    {headline}
  </h1>
  <p className="max-w-2xl text-lg text-muted-foreground">
    {subheadline}
  </p>
  <div className="flex gap-3">
    <Button size="lg">{primaryCta}</Button>
    <Button size="lg" variant="outline">{secondaryCta}</Button>
  </div>
</section>
```

**Navbar** (not in Blocks):
```tsx
<header className="sticky top-0 z-50 border-b bg-background/80 backdrop-blur-sm">
  <div className="flex h-14 items-center justify-between px-4 lg:px-6">
    <div className="flex items-center gap-6">
      <a href="/" className="font-semibold">{logo}</a>
      <nav className="hidden md:flex items-center gap-4 text-sm">
        {links.map(l => (
          <a key={l.href} href={l.href} className="text-muted-foreground hover:text-foreground transition-colors">
            {l.label}
          </a>
        ))}
      </nav>
    </div>
    <div className="flex items-center gap-2">
      <Button variant="ghost" size="sm">Sign in</Button>
      <Button size="sm">Get Started</Button>
    </div>
  </div>
</header>
```

**Footer** (not in Blocks):
```tsx
<footer className="border-t py-12 px-4 lg:px-6">
  <div className="grid grid-cols-2 gap-8 md:grid-cols-4">
    {sections.map(section => (
      <div key={section.title} className="space-y-3">
        <h3 className="text-sm font-semibold">{section.title}</h3>
        <ul className="space-y-2">
          {section.links.map(link => (
            <li key={link.href}>
              <a href={link.href} className="text-sm text-muted-foreground hover:text-foreground transition-colors">
                {link.label}
              </a>
            </li>
          ))}
        </ul>
      </div>
    ))}
  </div>
  <Separator className="my-8" />
  <p className="text-sm text-muted-foreground">&copy; 2026 Company. All rights reserved.</p>
</footer>
```

**Testimonial** (not in Blocks):
```tsx
<Card className="rounded-2xl">
  <CardContent className="p-6 space-y-4">
    <p className="text-sm leading-relaxed">&ldquo;{quote}&rdquo;</p>
    <div className="flex items-center gap-3">
      <Avatar className="size-10">
        <AvatarImage src={avatar} />
        <AvatarFallback>{initials}</AvatarFallback>
      </Avatar>
      <div>
        <p className="text-sm font-medium">{name}</p>
        <p className="text-xs text-muted-foreground">{title}</p>
      </div>
    </div>
  </CardContent>
</Card>
```

**Feature Grid** (not in Blocks):
```tsx
<section className="py-16 px-4">
  <div className="text-center space-y-2 mb-12">
    <h2 className="text-3xl font-semibold tracking-tight">{title}</h2>
    <p className="text-muted-foreground max-w-xl mx-auto">{subtitle}</p>
  </div>
  <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
    {features.map(f => (
      <Card key={f.title} className="rounded-2xl">
        <CardContent className="p-6 space-y-3">
          <div className="flex size-10 items-center justify-center rounded-xl bg-primary/10">
            <f.icon className="size-5 text-primary" />
          </div>
          <h3 className="font-semibold">{f.title}</h3>
          <p className="text-sm text-muted-foreground">{f.description}</p>
        </CardContent>
      </Card>
    ))}
  </div>
</section>
```
