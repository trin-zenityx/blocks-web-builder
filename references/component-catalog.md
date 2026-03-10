# Blocks.so Component Catalog

Complete reference of all 70+ blocks available at blocks.so with their IDs, purposes, and when to use them.

## Table of Contents
1. [AI Components](#ai-components)
2. [Command Menu](#command-menu)
3. [Dialogs](#dialogs)
4. [File Upload](#file-upload)
5. [Form Layout](#form-layout)
6. [Grid List](#grid-list)
7. [Login & Signup](#login--signup)
8. [Onboarding](#onboarding)
9. [Sidebar](#sidebar)
10. [Stats](#stats)
11. [Tables](#tables)
12. [Base UI Components](#base-ui-components)

---

## AI Components

| Block ID | Name | Use When |
|----------|------|----------|
| ai-01 | AI Chat with Voice Input | Chat interface with voice/audio input, expandable composer |
| ai-02 | AI Chat with Model Selection | Chat with model switcher (GPT-5, GPT-4o, Claude), quick-prompt buttons |
| ai-03 | AI Chat Compact | Minimal chat with model/agent/performance dropdowns, compact footer |
| ai-04 | AI Chat with File Attachments | Landing-style chat with drag-drop file uploads, settings panel |
| ai-05 | AI Elements Chat | Full conversation view with markdown support, uses ai-elements subcomponents |

### AI Elements Sub-components
- `conversation.tsx` - Manages conversation state and message list
- `message.tsx` - Individual message bubble with markdown rendering
- `prompt-input.tsx` - Input area with attachments and quick prompts

---

## Command Menu

| Block ID | Name | Use When |
|----------|------|----------|
| command-menu-01 | Groups | Grouped commands by category (Workspace, Analytics, Settings) with icons |
| command-menu-02 | Keyboard Shortcuts | Extensive keyboard shortcut display with ⌘ combinations |
| command-menu-03 | Documentation Search | Search docs, pages, utilities, and color values with live filtering |

---

## Dialogs

| Block ID | Name | Use When |
|----------|------|----------|
| dialog-01 | Confirmation | Success confirmation (e.g., payment successful) with checkmark icon |
| dialog-02 | Warning | Destructive action alert (e.g., account deactivation) with warning icon |
| dialog-03 | Input Field | Single input editing (e.g., profile name) |
| dialog-04 | Two Buttons | Simple confirmation with dual actions (e.g., Deactivate/Cancel) |
| dialog-05 | Password Confirmation | Action requiring password verification (e.g., disable 2FA) |
| dialog-06 | Privacy Toggle | Form with toggle switch (e.g., workspace creation with privacy) |
| dialog-07 | Member List | Team/member display with role badges and invitation |
| dialog-08 | Email + Password | Two-field auth dialog (e.g., disable 2FA with email+password) |
| dialog-09 | Link Share + Toggles | Share modal with copyable link and permission toggles |
| dialog-10 | Calendar + Time Picker | Scheduling with date picker, time selector, attendees |
| dialog-11 | Multi-Step Wizard | Multi-section form with framework/tool selection (two-column layout) |
| dialog-12 | Avatar Upload | Profile creation with image upload, name, title fields |

---

## File Upload

| Block ID | Name | Use When |
|----------|------|----------|
| file-upload-01 | Preview | Multi-file with image thumbnails, progress bars, remove buttons |
| file-upload-02 | Simple | Basic single-file input (CSV/XLSX/XLS) |
| file-upload-03 | Multi-File Dropzone | Drag-drop zone with file list, accepts multiple types up to 50MB |
| file-upload-04 | Drag & Drop | Interactive drag-drop with progress tracking, file validation |
| file-upload-05 | With Progress | Upload with completion status, file metadata display |
| file-upload-06 | Status Sections | Separated uploading/completed sections with real-time progress |

---

## Form Layout

| Block ID | Name | Use When |
|----------|------|----------|
| form-layout-01 | Workspace Fields | Multi-column registration with name, email, address |
| form-layout-02 | Side Labels | Three-section form with left-aligned labels, right inputs |
| form-layout-03 | Checkbox Settings | Configuration with grouped checkboxes (Team, Usage fieldsets) |
| form-layout-04 | Package Selection | Radio card selection (Starter/Premium/Enterprise) with pricing |
| form-layout-05 | Plan Selection | Two-column: form inputs + feature highlights sidebar |

---

## Grid List

| Block ID | Name | Use When |
|----------|------|----------|
| grid-list-01 | With Dropdown | Horizontal cards with colored badges and action dropdown |
| grid-list-02 | With Links | Two-column grid showing people (avatar, name, role) |
| grid-list-03 | With Icons | Three-column grid with colored icon badges and descriptions |

---

## Login & Signup

| Block ID | Name | Use When |
|----------|------|----------|
| login-01 | Email + Google | Email input with Google OAuth, separator divider |
| login-02 | Email + Password + Google | Email/password fields plus Google OAuth |
| login-03 | Email + Password | Basic credentials with password reset link |
| login-04 | Social Buttons | GitHub + Google + email/password fallback |
| login-05 | Card Signup | Multi-field registration (name, email, password confirm, newsletter) |
| login-06 | Magic Link + SSO | Email-based magic link with SSO alternative |
| login-07 | Full Page with Icons | Icon-enhanced inputs, password visibility toggle, Google OAuth |
| login-08 | SSO | Card-based SSO with password reset option |
| login-09 | Signup with Role Selection | Signup with role dropdown (Designer/Developer/Manager) |

---

## Onboarding

| Block ID | Name | Use When |
|----------|------|----------|
| onboarding-01 | Checklist | Interactive step checklist with circular progress, expandable steps |

---

## Sidebar

| Block ID | Name | Use When |
|----------|------|----------|
| sidebar-01 | Collapsible Sections | Collapsible nav for favorites, teams, topics with search |
| sidebar-02 | Dashboard Inset | Dashboard with inset sidebar, team switcher, notifications |
| sidebar-03 | Dashboard Floating | Floating sidebar with collapsible icon state, animations |
| sidebar-04 | Double-Sided Mail | Dual-sidebar mail interface with email list and preview |
| sidebar-05 | Double-Sided | Dual-sidebar for complex multi-panel layouts |
| sidebar-06 | Replacement | Alternative sidebar pattern |

---

## Stats

| Block ID | Name | Use When |
|----------|------|----------|
| stats-01 | Trending | Grid with trend indicators (profit, payments, orders, costs) |
| stats-02 | Borders | Card-based with borders (active users, conversion, sessions) |
| stats-03 | Card Layout | Individual cards with percentage changes |
| stats-04 | Badges | Cards with colored trend badges and icons |
| stats-05 | Links | Cards with clickable "View more" footer links |
| stats-06 | Status | Regional stats with status indicators (observe/within/critical) |
| stats-07 | Circular Progress | Plan overview with radial progress charts |
| stats-08 | Circular Progress + Links | Budget items with circular visualization + action links |
| stats-09 | Progress Bars | Horizontal bars tracking usage limits (requests, credits, storage) |
| stats-10 | Area Chart | Stock/company data with area charts and performance metrics |
| stats-11 | Dashboard Progress | Multi-metric dashboard with segmented progress and budget controls |
| stats-12 | Usage Dashboard | Compact usage with donut charts and detailed breakdown |
| stats-13 | Segmented Progress | Stacked bar showing resource breakdown (docs, photos, videos) |
| stats-14 | Usage Breakdown | Resource summary with horizontal bar and categorized list |
| stats-15 | Value Breakdown | Investment projection table with percentage growth |

---

## Tables

| Block ID | Name | Use When |
|----------|------|----------|
| table-01 | Accordion | Expandable rows with nested child data |
| table-02 | Actions | Task management with inline action buttons |
| table-03 | Filters | Product inventory with category filtering |
| table-04 | Grouped Rows | Tasks organized by department with avatar stacks |
| table-05 | Data Table | Full-featured with sorting, pagination, search, selection |

---

## Base UI Components

These are the shadcn/ui primitives used across all blocks:

### Layout & Container
- `Card` (CardHeader, CardTitle, CardDescription, CardContent, CardFooter)
- `Separator`
- `AspectRatio`
- `ScrollArea`
- `Resizable` (ResizablePanel, ResizableHandle)

### Navigation
- `Sidebar` (SidebarProvider, SidebarInset, SidebarContent, SidebarGroup, etc.)
- `NavigationMenu`
- `Breadcrumb`
- `Tabs` (TabsList, TabsTrigger, TabsContent)
- `Pagination`
- `Menubar`

### Form Controls
- `Button` (variants: default, destructive, outline, secondary, ghost, link)
- `Input`
- `Textarea`
- `Select` (SelectTrigger, SelectContent, SelectItem)
- `Checkbox`
- `RadioGroup` (RadioGroupItem)
- `Switch`
- `Slider`
- `Label`
- `Form` (FormField, FormItem, FormLabel, FormControl, FormMessage)
- `InputOTP`
- `InputGroup`
- `Field`

### Overlay & Feedback
- `Dialog` (DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter)
- `AlertDialog`
- `Sheet` (SheetTrigger, SheetContent)
- `Drawer`
- `Popover` (PopoverTrigger, PopoverContent)
- `HoverCard`
- `Tooltip` (TooltipProvider, TooltipTrigger, TooltipContent)
- `ContextMenu`
- `DropdownMenu` (DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem, etc.)
- `Command` (CommandInput, CommandList, CommandGroup, CommandItem)
- `Sonner` (toast notifications)

### Display
- `Badge`
- `Avatar` (AvatarImage, AvatarFallback)
- `Progress`
- `Skeleton`
- `Spinner`
- `Calendar`
- `Chart` (with Recharts)
- `Accordion` (AccordionItem, AccordionTrigger, AccordionContent)
- `Collapsible` (CollapsibleTrigger, CollapsibleContent)
- `Alert` (AlertTitle, AlertDescription)
- `Carousel`
- `Toggle` / `ToggleGroup`
- `Kbd` (keyboard shortcut display)
- `Empty` (empty state)
- `Item` (list item)

### Icons
- Primary: **Tabler Icons** (`@tabler/icons-react`)
- Secondary: **Lucide React** (shadcn default)
