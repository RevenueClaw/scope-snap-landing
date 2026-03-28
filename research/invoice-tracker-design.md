# Invoice & Payment Tracker - UI/UX Design Specification

**Document Version:** 1.0  
**Date:** March 2026  
**Status:** Design Specification  
**Target Audience:** Freelancers, Independent Contractors, Small Agencies  

---

## 1. Design Philosophy & Inspiration

### 1.1 Core Influences

| Tool | Design Elements Adopted |
|------|------------------------|
| **Linear** | Dark mode priority, purple/indigo accent palette, subtle borders, generous whitespace, keyboard-first interactions |
| **Raycast** | Command palette (⌘K) navigation, minimal chrome, fast interactions, pro-native feel |
| **Stripe** | Professional trust signals, clear visual hierarchy, payment-focused micro-interactions, clean data presentation |
| **Vercel** | Monospace accents for numbers/data, minimalist approach, sharp typography |

### 1.2 Design Principles

1. **Speed as Feature** - Every interaction should feel instant; use optimistic UI updates
2. **Keyboard-First** - All primary actions accessible via keyboard shortcuts
3. **Data-Rich but Clean** - Dense information without visual clutter
4. **Professional Distinction** - Stand out from generic SaaS while remaining trustworthy
5. **Dark Mode Native** - Design dark first, adapt light as secondary

---

## 2. Color System

### 2.1 Dark Mode Palette (Primary)

```css
:root {
  /* Backgrounds - Layered depth */
  --bg-primary: #0D0D0F;        /* Deepest background */
  --bg-secondary: #141417;       /* Cards, panels */
  --bg-tertiary: #1A1A1E;        /* Hover states, elevated surfaces */
  --bg-quaternary: #222228;      /* Active/selected states */
  
  /* Borders - Subtle separation */
  --border-subtle: #2A2A30;
  --border-default: #3A3A42;
  --border-focus: #6B5CE7;       /* Purple focus ring */
  
  /* Text - Readable hierarchy */
  --text-primary: #FAFAFA;
  --text-secondary: #A1A1AA;
  --text-tertiary: #71717A;
  --text-disabled: #52525B;
  
  /* Accent - Primary brand color */
  --accent-primary: #8B5CF6;     /* Violet-500 */
  --accent-hover: #A78BFA;       /* Violet-400 */
  --accent-muted: #7C3AED;       /* Violet-600 */
  --accent-subtle: rgba(139, 92, 246, 0.15);
  
  /* Status Colors */
  --success: #10B981;            /* Emerald-500 */
  --success-bg: rgba(16, 185, 129, 0.15);
  --warning: #F59E0B;             /* Amber-500 */
  --warning-bg: rgba(245, 158, 11, 0.15);
  --danger: #EF4444;              /* Red-500 */
  --danger-bg: rgba(239, 68, 68, 0.15);
  --info: #3B82F6;                /* Blue-500 */
  --info-bg: rgba(59, 130, 246, 0.15);
  
  /* Payment Status Colors */
  --paid: #10B981;
  --pending: #F59E0B;
  --overdue: #EF4444;
  --partial: #6366F1;            /* Indigo-500 */
}
```

### 2.2 Light Mode Palette (Secondary)

```css
:root {
  /* Backgrounds */
  --bg-primary: #FFFFFF;
  --bg-secondary: #F9FAFB;
  --bg-tertiary: #F3F4F6;
  --bg-quaternary: #E5E7EB;
  
  /* Borders */
  --border-subtle: #E5E7EB;
  --border-default: #D1D5DB;
  --border-focus: #8B5CF6;
  
  /* Text */
  --text-primary: #111827;
  --text-secondary: #4B5563;
  --text-tertiary: #9CA3AF;
  --text-disabled: #D1D5DB;
  
  /* Accent - Slightly darker for contrast */
  --accent-primary: #7C3AED;
  --accent-hover: #6D28D9;
}
```

### 2.3 Semantic Color Usage

| Context | Color | Usage |
|---------|-------|-------|
| Invoice Paid | Success Green | Checkmarks, "Paid" badges, positive amounts |
| Invoice Pending | Warning Amber | "Pending" badges, upcoming due dates |
| Invoice Overdue | Danger Red | "Overdue" badges, late fees, urgent actions |
| Partial Payment | Indigo | "Partial" badges, payment progress |
| Primary Actions | Violet | Buttons, links, active states |
| Money/Numbers | White (dark) / Dark (light) | Amounts, totals, calculations |
| Labels | Tertiary Text | Metadata, timestamps, secondary info |

---

## 3. Typography

### 3.1 Font Stack

```css
/* Primary - Headings & UI */
--font-display: 'Satoshi', 'General Sans', system-ui, sans-serif;

/* Body - Readable content */
--font-body: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;

/* Monospace - Numbers & code */
--font-mono: 'JetBrains Mono', 'Fira Code', 'SF Mono', monospace;

/* Fallback hierarchy */
font-family: 'Satoshi', 'General Sans', 'Inter', system-ui, sans-serif;
```

### 3.2 Type Scale

```css
/* Display - Hero text, large numbers */
--text-display-xl: 3rem;    /* 48px, -0.02em tracking */
--text-display-lg: 2.25rem; /* 36px, -0.02em tracking */

/* Headings */
--text-h1: 1.875rem;         /* 30px, -0.02em tracking, font-weight: 600 */
--text-h2: 1.5rem;          /* 24px, -0.01em tracking, font-weight: 600 */
--text-h3: 1.25rem;         /* 20px, font-weight: 600 */
--text-h4: 1.125rem;       /* 18px, font-weight: 500 */

/* Body */
--text-body-lg: 1rem;       /* 16px, line-height: 1.6 */
--text-body-md: 0.875rem;   /* 14px, line-height: 1.5 */
--text-body-sm: 0.8125rem;  /* 13px, line-height: 1.4 */

/* Labels & Metadata */
--text-label: 0.75rem;      /* 12px, font-weight: 500, uppercase, tracking: 0.05em */
--text-caption: 0.6875rem;  /* 11px */
```

### 3.3 Typography Best Practices

- **Amounts**: Always use `font-mono` for invoice totals, line items, and calculations
- **Status badges**: Use `text-label` with uppercase and 0.05em letter-spacing
- **Headings**: Satoshi or General Sans with tight tracking (-0.02em)
- **Body text**: Inter at comfortable reading size (14-16px)
- **Contrast ratios**: Minimum 4.5:1 for body, 3:1 for labels

---

## 4. Layout Structure

### 4.1 Application Shell

```
┌─────────────────────────────────────────────────────────────┐
│  [Logo]  [Search ⌘K]           [New Invoice] [Bell] [Avatar]│  <- Header (56px)
├──────────┬──────────────────────────────────────────────────┤
│          │                                                  │
│  Sidebar │              Main Content Area                   │
│  (240px) │                                                  │
│          │  ┌────────────────────────────────────────────┐  │
│ • Dash   │  │  Page Header + Actions                    │  │
│ • Invoices│  ├────────────────────────────────────────┤  │
│ • Clients │  │                                            │  │
│ • Payments│  │  Content (Cards, Tables, Forms)          │  │
│ • Settings│  │                                            │  │
│          │  │                                            │  │
│ ───────  │  └────────────────────────────────────────┘  │
│          │                                                  │
│  [Trial] │              [Context Panel (slide-out)]       │
└──────────┴──────────────────────────────────────────────────┘
```

### 4.2 Responsive Breakpoints

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Desktop XL | ≥1440px | Full layout, expanded sidebar |
| Desktop | 1024-1439px | Standard layout |
| Tablet | 768-1023px | Collapsed sidebar, icon-only |
| Mobile | <768px | Bottom navigation, stacked content |

### 4.3 Spacing System

```css
--space-1: 0.25rem;   /* 4px */
--space-2: 0.5rem;    /* 8px */
--space-3: 0.75rem;   /* 12px */
--space-4: 1rem;      /* 16px */
--space-5: 1.25rem;   /* 20px */
--space-6: 1.5rem;    /* 24px */
--space-8: 2rem;      /* 32px */
--space-10: 2.5rem;   /* 40px */
--space-12: 3rem;     /* 48px */
--space-16: 4rem;     /* 64px */

/* Component-specific */
--sidebar-width: 240px;
--header-height: 56px;
--card-padding: 24px;
--input-height: 40px;
--button-height: 36px;
```

### 4.4 Grid System

- **12-column grid** for main content areas
- **4-column grid** for dashboard cards
- **Auto-fit** for flexible card layouts
- **Gap**: 16px (default), 24px (large sections)

---

## 5. Component Library

### 5.1 Buttons

#### Primary Button
```css
.btn-primary {
  background: var(--accent-primary);
  color: white;
  height: 36px;
  padding: 0 16px;
  border-radius: 8px;
  font-weight: 500;
  font-size: 14px;
  transition: all 150ms ease;
}
.btn-primary:hover {
  background: var(--accent-hover);
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(139, 92, 246, 0.3);
}
.btn-primary:active {
  transform: translateY(0);
}
```

#### Secondary Button
```css
.btn-secondary {
  background: var(--bg-tertiary);
  color: var(--text-primary);
  border: 1px solid var(--border-subtle);
  /* ... same dimensions */
}
.btn-secondary:hover {
  background: var(--bg-quaternary);
  border-color: var(--border-default);
}
```

#### Ghost Button
```css
.btn-ghost {
  background: transparent;
  color: var(--text-secondary);
}
.btn-ghost:hover {
  background: var(--bg-tertiary);
  color: var(--text-primary);
}
```

#### Danger Button
```css
.btn-danger {
  background: var(--danger);
  color: white;
}
```

#### Button Variants
| Variant | Height | Padding | Use Case |
|---------|--------|---------|----------|
| Large | 44px | 0 24px | Hero sections, CTAs |
| Default | 36px | 0 16px | Most actions |
| Small | 28px | 0 12px | Table row actions |
| Icon | 32px | 0 | Icon-only buttons |

### 5.2 Input Fields

```css
.input {
  height: 40px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
  padding: 0 12px;
  color: var(--text-primary);
  font-size: 14px;
  transition: all 150ms ease;
}
.input:hover {
  border-color: var(--border-default);
}
.input:focus {
  outline: none;
  border-color: var(--accent-primary);
  box-shadow: 0 0 0 3px var(--accent-subtle);
}
.input::placeholder {
  color: var(--text-disabled);
}
```

#### Input States
- **Default**: `--border-subtle` border
- **Hover**: `--border-default` border
- **Focus**: `--accent-primary` border + glow
- **Error**: `--danger` border + error message below
- **Disabled**: `--bg-tertiary` background, reduced opacity

#### Input Variants
| Type | Features |
|------|----------|
| Text | Standard input |
| Number | Monospace font, increment/decrement buttons |
| Currency | Prefix symbol ($), monospace, right-aligned |
| Date | Calendar picker, native or custom |
| Select | Dropdown with search |
| Textarea | Auto-resize, character count |
| File | Drag-and-drop zone |

### 5.3 Cards

```css
.card {
  background: var(--bg-secondary);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  padding: 24px;
  transition: all 200ms ease;
}
.card:hover {
  border-color: var(--border-default);
  box-shadow: 0 4px 24px rgba(0, 0, 0, 0.2);
}
.card-interactive {
  cursor: pointer;
}
.card-interactive:hover {
  transform: translateY(-2px);
}
```

### 5.4 Status Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 4px 10px;
  border-radius: 9999px;
  font-size: 12px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.05em;
}

/* Variants */
.badge-paid {
  background: var(--success-bg);
  color: var(--success);
}
.badge-pending {
  background: var(--warning-bg);
  color: var(--warning);
}
.badge-overdue {
  background: var(--danger-bg);
  color: var(--danger);
}
.badge-partial {
  background: rgba(99, 102, 241, 0.15);
  color: #818CF8;
}
.badge-draft {
  background: var(--bg-quaternary);
  color: var(--text-secondary);
}
```

### 5.5 Tables

```css
.table-container {
  background: var(--bg-secondary);
  border: 1px solid var(--border-subtle);
  border-radius: 12px;
  overflow: hidden;
}
.table {
  width: 100%;
  border-collapse: collapse;
}
.table th {
  text-align: left;
  padding: 12px 16px;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.05em;
  color: var(--text-tertiary);
  background: var(--bg-tertiary);
  border-bottom: 1px solid var(--border-subtle);
}
.table td {
  padding: 16px;
  font-size: 14px;
  color: var(--text-primary);
  border-bottom: 1px solid var(--border-subtle);
}
.table tr:last-child td {
  border-bottom: none;
}
.table tr:hover td {
  background: var(--bg-tertiary);
}
```

### 5.6 Command Palette (⌘K)

Inspired by Raycast:
- Centered modal overlay with backdrop blur
- Search input with icon
- Grouped results with keyboard navigation
- Action hints on right side
- Recent items section

```css
.command-palette {
  position: fixed;
  top: 20%;
  left: 50%;
  transform: translateX(-50%);
  width: 600px;
  max-width: 90vw;
  background: var(--bg-secondary);
  border: 1px solid var(--border-default);
  border-radius: 16px;
  box-shadow: 0 24px 48px rgba(0, 0, 0, 0.4);
  overflow: hidden;
  z-index: 1000;
}
```

### 5.7 Modals & Slide-overs

**Modal**: Centered, for confirmations, forms
**Slide-over**: Right-side panel (400px), for details, quick edits, context

```css
.modal {
  /* Centered, max 560px width */
}
.slide-over {
  position: fixed;
  top: 0;
  right: 0;
  width: 400px;
  height: 100vh;
  background: var(--bg-secondary);
  border-left: 1px solid var(--border-subtle);
  box-shadow: -8px 0 32px rgba(0, 0, 0, 0.3);
}
```

### 5.8 Toast Notifications

Position: Bottom-right, stacked
Duration: 4 seconds (auto-dismiss)
Variants: Success, Error, Warning, Info

```css
.toast {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px 16px;
  background: var(--bg-secondary);
  border: 1px solid var(--border-default);
  border-radius: 8px;
  box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
  animation: slideIn 200ms ease;
}
```

---

## 6. Page Designs

### 6.1 Dashboard (Home)

**Purpose**: At-a-glance financial overview

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Welcome back, [Name]                                       │
│  Here's what's happening with your invoices                │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐     │
│  │ Total    │ │ Paid     │ │ Pending  │ │ Overdue  │     │
│  │ Revenue  │ │ This     │ │ This     │ │ Amount   │     │
│  │ $47,250  │ │ Month    │ │ Month    │ │ $2,400   │     │
│  │ ↑ 12%    │ │ $12,400  │ │ $8,200   │ │ ⚠️       │     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘     │
│                                                             │
│  ┌──────────────────────────────────────┐ ┌────────────┐  │
│  │ Revenue Over Time (Chart)            │ │ Recent     │  │
│  │ [Line chart with trend]              │ │ Invoices   │  │
│  │                                      │ │ - Client A │  │
│  │                                      │ │ - Client B │  │
│  │                                      │ │ - Client C │  │
│  └──────────────────────────────────────┘ └────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐ │
│  │ Upcoming Due Dates                                   │ │
│  │ [Calendar mini-view or list]                         │ │
│  └──────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────┘
```

**Key Metrics Cards**:
- **Total Revenue**: All-time revenue (font-mono, large)
- **Paid This Month**: Current month collections
- **Pending This Month**: Outstanding invoices due
- **Overdue Amount**: Urgent collection needed

### 6.2 Invoices List

**Purpose**: Manage all invoices

**Features**:
- Filterable table (status, client, date range)
- Quick actions (view, edit, send, duplicate, delete)
- Bulk actions
- Search
- Sort by any column

**Columns**:
| Column | Width | Content |
|--------|-------|---------|
| Invoice # | 100px | INV-001 |
| Client | flex | Client name + avatar |
| Amount | 120px | $1,500.00 |
| Issued | 100px | Mar 15, 2026 |
| Due | 100px | Apr 15, 2026 |
| Status | 100px | Badge |
| Actions | 80px | ... menu |

**Features Bar**:
- [Filter dropdown] [Date range] [Search]
- [View toggle: Table/Grid]
- [New Invoice button]

### 6.3 Invoice Detail / Editor

**Purpose**: Create or view invoice

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  ← Back  |  Invoice INV-001  |  [Preview] [Download] [Send] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌─────────────────────┐  ┌─────────────────────────────┐ │
│  │ FROM                 │  │ TO                          │ │
│  │ [Your Business]     │  │ [Client Selector ▼]         │ │
│  │ address@email.com   │  │ client@company.com           │ │
│  └─────────────────────┘  └─────────────────────────────┘ │
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Invoice Details                                        ││
│  │ ┌─────────────┬──────────────────┬──────────────────┐ ││
│  │ │ Invoice #   │ Issue Date        │ Due Date         │ ││
│  │ │ INV-001     │ [Date picker]     │ [Date picker]    │ ││
│  │ └─────────────┴──────────────────┴──────────────────┘ ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Line Items                                     [+ Add] ││
│  │ ┌────────────┬──────────┬──────────┬──────────────┐   ││
│  │ │ Description│ Qty      │ Rate     │ Amount       │   ││
│  │ ├────────────┼──────────┼──────────┼──────────────┤   ││
│  │ │ Web Design │ 1        │ $2,000   │ $2,000.00    │   ││
│  │ │ Development│ 10       │ $150     │ $1,500.00    │   ││
│  │ └────────────┴──────────┴──────────┴──────────────┘   ││
│  │                                     Subtotal: $3,500   ││
│  │                                     Tax (0%): $0       ││
│  │                                     ───────────────    ││
│  │                                     TOTAL: $3,500     ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
│  ┌─────────────────────────────────────────────────────────┐│
│  │ Notes / Terms                              [Collapse ▼] ││
│  │ Payment due within 30 days...                          ││
│  └─────────────────────────────────────────────────────────┘│
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6.4 Clients

**Purpose**: Manage client database

**Layout**:
- Card grid view (default)
- List view option
- Client cards show: Name, Company, Total invoiced, Outstanding, Last invoice date
- Quick actions: Edit, View invoices, Send email

**Client Detail Slide-over**:
- Contact information
- Invoice history with that client
- Payment history
- Notes

### 6.5 Payments

**Purpose**: Track payments against invoices

**Features**:
- Payment log with amounts, dates, methods
- Partial payment tracking
- Payment link generation
- Receipt generation

**Payment Entry**:
- Amount
- Date
- Method (Bank transfer, Card, PayPal, Cash, Other)
- Reference/Transaction ID
- Notes

### 6.6 Automated Follow-ups

**Purpose**: Manage email sequences for outstanding invoices

**Layout**:
```
┌─────────────────────────────────────────────────────────────┐
│  Follow-up Templates                                        │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ [1] Friendly Reminder (3 days before due)            │  │
│  │ Subject: Reminder: Invoice #123 due in 3 days        │  │
│  │ [Edit] [Duplicate] [Activate]                        │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ [2] Due Today (On due date)                          │  │
│  │ Subject: Invoice #123 is due today                   │  │
│  │ [Edit] [Duplicate] [Activate]                        │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ [3] First Overdue (3 days overdue)                   │  │
│  │ Subject: Invoice #123 is overdue                      │  │
│  │ [Edit] [Duplicate] [Activate]                        │  │
│  └──────────────────────────────────────────────────────┘  │
│                                                             │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ [4] Final Notice (14 days overdue)                   │  │
│  │ Subject: Final Notice: Invoice #123 overdue          │  │
│  │ [+ Add Template]                                     │  │
│  └──────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

**Template Editor**:
- Subject line
- Body (rich text editor)
- Variables: {{client_name}}, {{invoice_number}}, {{amount}}, {{due_date}}, {{days_overdue}}
- Preview with sample data

### 6.7 Late Fee Calculator

**Purpose**: Calculate and apply late fees

**Design**:
```
┌─────────────────────────────────────────────────────────────┐
│  Late Fee Calculator                          [Settings ⚙] │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Default Rules:                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Late fee:  [  1.5  ]% per [ month ▼]               │   │
│  │ Grace period: [  0  ] days                         │   │
│  │ Cap at:     [  10  ]% of invoice total              │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  ─────────────────────────────────────────────────────────  │
│                                                             │
│  Calculate for Invoice #123:                               │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ Invoice Amount:      $3,500.00                     │   │
│  │ Due Date:             Feb 15, 2026                   │   │
│  │ Days Overdue:         35 days                       │   │
│  │                       ─────────────                  │   │
│  │ Late Fee:            $157.50                        │   │
│  │ Total Due:           $3,657.50                      │   │
│  │                       [Apply to Invoice]            │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 6.8 Payment Link Generation

**Purpose**: Generate shareable payment links (Stripe-like)

**Design**:
```
┌─────────────────────────────────────────────────────────────┐
│  Generate Payment Link                                      │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  Invoice: [INV-001 - $3,500.00 ▼]                          │
│                                                             │
│  Link Settings:                                            │
│  ┌─────────────────────────────────────────────────────┐   │
│  │ ┌─────────────────────────────────────────────────┐ │   │
│  │ │ Payment Link                                   │ │   │
│  │ │ https://pay.yourapp.com/i/inv-001              │ │   │
│  │ │                                          [Copy] │ │   │
│  │ └─────────────────────────────────────────────────┘ │   │
│  │                                                       │   │
│  │ Expiration: [Never ▼]  [30 days] [Custom date]     │   │
│  │                                                       │   │
│  │ Allow partial payments: [Toggle]                    │   │
│  │                                                       │   │
│  │ Require client info: [Toggle]                       │   │
│  │   - Name                                             │   │
│  │   - Email                                            │   │
│  │                                                       │   │
│  └─────────────────────────────────────────────────────┘   │
│                                                             │
│  [Generate Link]  [QR Code]                                │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 7. Visual Effects & Animations

### 7.1 Transitions

```css
--transition-fast: 100ms ease;
--transition-default: 150ms ease;
--transition-slow: 300ms ease;

/* Common transitions */
transition: background 150ms ease, border-color 150ms ease, transform 150ms ease;
```

### 7.2 Micro-interactions

| Element | Interaction |
|---------|-------------|
| Buttons | Subtle scale (0.98) on press, lift on hover |
| Cards | Lift + shadow on hover |
| Inputs | Border glow on focus |
| Badges | Subtle pulse for overdue items |
| Checkboxes | Smooth check animation |
| Dropdowns | Fade + slide in |

### 7.3 Loading States

- **Skeleton loaders**: Shimmer animation for content loading
- **Spinner**: Small, minimal spinner for inline loading
- **Progress**: Linear progress bar for bulk operations
- **Optimistic UI**: Immediate update, revert on failure

### 7.4 Empty States

```css
.empty-state {
  text-align: center;
  padding: 48px 24px;
  color: var(--text-tertiary);
}
.empty-state-icon {
  font-size: 48px;
  margin-bottom: 16px;
  opacity: 0.5;
}
.empty-state-title {
  font-size: 18px;
  font-weight: 600;
  color: var(--text-secondary);
  margin-bottom: 8px;
}
.empty-state-description {
  font-size: 14px;
  max-width: 320px;
  margin: 0 auto 24px;
}
```

---

## 8. Responsive Adaptations

### 8.1 Tablet (768-1023px)

- Sidebar collapses to icons only
- Dashboard cards: 2x2 grid
- Tables become scrollable horizontally

### 8.2 Mobile (<768px)

- **Navigation**: Bottom tab bar (Home, Invoices, Clients, Settings)
- **Dashboard**: Vertical stack, swipeable metric cards
- **Tables**: Card list view instead of table
- **Forms**: Full-width inputs, stacked labels
- **Actions**: Floating action button (FAB) for primary action

### 8.3 Mobile Navigation

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                    [Main Content Area]                      │
│                                                             │
├─────────┬─────────┬─────────┬─────────┬───────────────────┤
│   🏠    │   📄   │   👥   │   ⚙️   │                   │
│  Home   │ Invoices│ Clients│Settings│                   │
└─────────┴─────────┴─────────┴─────────┴───────────────────┘
```

---

## 9. Accessibility

### 9.1 Requirements

- **WCAG 2.1 AA** compliance minimum
- **Keyboard navigation**: All interactions accessible via keyboard
- **Focus indicators**: Visible focus rings on all interactive elements
- **Screen reader**: Proper ARIA labels, roles, and live regions
- **Color contrast**: Minimum 4.5:1 for text, 3:1 for UI components
- **Motion**: Respect `prefers-reduced-motion`

### 9.2 Implementation

```css
/* Focus styles */
:focus-visible {
  outline: 2px solid var(--accent-primary);
  outline-offset: 2px;
}

/* Skip link */
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--accent-primary);
  color: white;
  padding: 8px;
  z-index: 100;
}
.skip-link:focus {
  top: 0;
}
```

---

## 10. Implementation Notes

### 10.1 Tech Stack Recommendations

- **Framework**: React, Vue, or Svelte
- **Styling**: Tailwind CSS or CSS-in-JS (stitches, styled-components)
- **Icons**: Phosphor Icons, Heroicons, or Lucide
- **Charts**: Recharts, Tremor, or Nivo
- **Forms**: React Hook Form + Zod validation
- **Date handling**: date-fns

### 10.2 Component Architecture

```
components/
├── ui/                    # Base primitives
│   ├── Button/
│   ├── Input/
│   ├── Badge/
│   ├── Card/
│   ├── Modal/
│   └── ...
├── layout/
│   ├── Sidebar/
│   ├── Header/
│   └── PageContainer/
├── features/
│   ├── invoices/
│   ├── clients/
│   ├── payments/
│   └── dashboard/
└── templates/
    └── EmailTemplates/
```

### 10.3 Data Models (Reference)

```typescript
// Client
interface Client {
  id: string;
  name: string;
  company?: string;
  email: string;
  phone?: string;
  address?: string;
  notes?: string;
  createdAt: Date;
}

// Invoice
interface Invoice {
  id: string;
  number: string;
  clientId: string;
  status: 'draft' | 'pending' | 'paid' | 'partial' | 'overdue';
  issueDate: Date;
  dueDate: Date;
  lineItems: LineItem[];
  subtotal: number;
  tax: number;
  total: number;
  notes?: string;
  paidAmount: number;
  payments: Payment[];
  lateFee?: number;
}

// Payment
interface Payment {
  id: string;
  invoiceId: string;
  amount: number;
  date: Date;
  method: 'bank_transfer' | 'card' | 'paypal' | 'cash' | 'other';
  reference?: string;
  notes?: string;
}
```

---

## 11. Quick Reference Card

### Color Summary (Dark Mode)

| Purpose | Hex | Usage |
|---------|-----|-------|
| Background | #0D0D0F | App background |
| Surface | #141417 | Cards, panels |
| Border | #2A2A30 | Subtle dividers |
| Text Primary | #FAFAFA | Headings, body |
| Text Secondary | #A1A1AA | Descriptions |
| Accent | #8B5CF6 | Primary actions |
| Success | #10B981 | Paid, positive |
| Warning | #F59E0B | Pending |
| Danger | #EF4444 | Overdue |

### Typography Summary

| Element | Font | Size | Weight |
|---------|------|------|--------|
| Display | Satoshi | 48px | 700 |
| H1 | Satoshi | 30px | 600 |
| H2 | Satoshi | 24px | 600 |
| Body | Inter | 14-16px | 400 |
| Money | JetBrains Mono | 14-16px | 500 |
| Labels | Inter | 12px | 500 |

### Spacing Summary

- Base unit: 4px
- Card padding: 24px
- Section gaps: 24-32px
- Input height: 40px
- Button height: 36px

---

**End of Specification**
