# Blocks Web Builder Skill

A Claude Code skill for building production-grade websites using the [Blocks.so](https://blocks.so/) design system — 70+ beautifully designed, accessible UI blocks built with React, Tailwind CSS, and shadcn/ui.

## What It Does

- **Uses existing Blocks components** from 11 categories (AI, Sidebar, Stats, Tables, Dialogs, etc.)
- **Creates custom components** matching Blocks' exact design language when needed
- **Composes full pages** — landing pages, dashboards, settings, auth flows
- **Follows Blocks design tokens** — oklch colors, correct radius, spacing, typography

## Install

### Claude Code
```bash
# Option 1: Install from .skill file
claude install-skill blocks-web-builder.skill

# Option 2: Copy manually
cp -r blocks-web-builder ~/.claude/skills/blocks-web-builder
```

### Other AI (ChatGPT, Gemini, Claude.ai)
Copy the content of `SKILL.md` + `references/` files and paste as System Prompt or Custom Instructions.

## Files

```
blocks-web-builder/
├── SKILL.md                          # Main skill instructions
├── references/
│   ├── component-catalog.md          # All 70+ blocks with IDs and use cases
│   └── design-system.md              # Design tokens, patterns, templates
└── evals/
    └── evals.json                    # Test cases for evaluation
```

## Benchmark Results

| Eval | With Skill | Without Skill |
|------|-----------|---------------|
| SaaS Landing Page | 75% | 50% |
| Dashboard | **100%** | 62.5% |
| Settings Page | **100%** | 87.5% |
| **Average** | **91.7%** | **66.7%** |

## Usage

Once installed, just mention "blocks" or "blocks.so" in your prompt:

> "สร้างหน้า landing page ใช้สไตล์ blocks"

> "Build a dashboard using blocks.so components"

## Tech Stack

- **Framework**: Next.js (App Router)
- **Styling**: Tailwind CSS
- **Components**: shadcn/ui (New York style)
- **Icons**: Tabler Icons
- **Colors**: oklch CSS custom properties

## License

MIT
