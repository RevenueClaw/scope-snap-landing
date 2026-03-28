# Invoice & Payment Tracker - Implementation Plan

A comprehensive technical specification for building a freelancer-focused invoice and payment management web application.

---

## 1. Tech Stack Recommendation

### Primary Stack: Next.js + Supabase

| Layer | Technology | Rationale |
|-------|------------|-----------|
| **Frontend** | Next.js 14 (App Router) | Server-side rendering, API routes, excellent DX |
| **Styling** | Tailwind CSS + shadcn/ui | Rapid UI development, accessible components |
| **Database** | Supabase (PostgreSQL) | Built-in auth, Row Level Security, real-time subscriptions |
| **Authentication** | Supabase Auth | Email/password, magic links, OAuth (Google/GitHub) |
| **File Storage** | Supabase Storage | PDF invoice storage, attachments |
| **Payments** | Stripe | Payment links, webhooks, no-code checkout pages |
| **Email** | Resend | Transactional emails, follow-up automation |
| **PDF Generation** | @react-pdf/renderer | Client-side PDF creation, template-based |
| **State Management** | React Query + Zustand | Server state caching, client state |
| **Deployment** | Vercel | Native Next.js support, edge functions |

### Alternative Stack (Self-Hosted)

- **Backend:** Node.js + Express
- **Database:** PostgreSQL + Prisma ORM
- **Auth:** NextAuth.js
- **Hosting:** Railway / Render / DigitalOcean

---

## 2. Database Schema

### Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   users     │     │   clients   │     │  invoices   │
├─────────────┤     ├─────────────┤     ├─────────────┤
│ id (UUID)   │◄────│ user_id     │◄────│ client_id   │
│ email       │     │ name        │     │ invoice_no  │
│ name        │     │ email       │     │ amount      │
│ created_at  │     │ company     │     │ status      │
└─────────────┘     │ address     │     │ due_date    │
                    │ phone       │     │ issued_at   │
                    │ created_at  │     │ paid_at     │
                    └─────────────┘     │ notes       │
                                         └─────────────┘
                          ┌─────────────┐     ┌─────────────┐
                          │ invoice_    │     │ payment_    │
                          │ items       │     │ links       │
                          ├─────────────┤     ├─────────────┤
                          │ invoice_id  │     │ invoice_id  │
                          │ description │     │ stripe_id   │
                          │ quantity    │     │ url         │
                          │ rate        │     │ expires_at  │
                          │ amount      │     │ created_at  │
                          └─────────────┘     └─────────────┘
```

### Detailed Schema

#### users
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email TEXT UNIQUE NOT NULL,
  full_name TEXT,
  business_name TEXT,
  business_address TEXT,
  business_email TEXT,
  business_phone TEXT,
  tax_id TEXT,
  default_payment_terms INTEGER DEFAULT 30, -- days
  logo_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### clients
```sql
CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  email TEXT,
  company TEXT,
  address TEXT,
  phone TEXT,
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_clients_user ON clients(user_id);
```

#### invoices
```sql
CREATE TABLE invoices (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  client_id UUID REFERENCES clients(id) ON DELETE SET NULL,
  invoice_number TEXT NOT NULL,
  status TEXT CHECK (status IN ('draft', 'sent', 'viewed', 'paid', 'overdue', 'cancelled')) DEFAULT 'draft',
  issue_date DATE DEFAULT CURRENT_DATE,
  due_date DATE NOT NULL,
  subtotal DECIMAL(12,2) DEFAULT 0,
  tax_rate DECIMAL(5,2) DEFAULT 0,
  tax_amount DECIMAL(12,2) DEFAULT 0,
  discount_amount DECIMAL(12,2) DEFAULT 0,
  total DECIMAL(12,2) DEFAULT 0,
  currency TEXT DEFAULT 'USD',
  notes TEXT,
  late_fee_percentage DECIMAL(5,2) DEFAULT 0,
  late_fee_applied BOOLEAN DEFAULT FALSE,
  payment_link_url TEXT,
  stripe_payment_intent_id TEXT,
  paid_at TIMESTAMPTZ,
  sent_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_invoices_user ON invoices(user_id);
CREATE INDEX idx_invoices_status ON invoices(status);
CREATE INDEX idx_invoices_due_date ON invoices(due_date);
```

#### invoice_items
```sql
CREATE TABLE invoice_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
  description TEXT NOT NULL,
  quantity DECIMAL(10,2) DEFAULT 1,
  rate DECIMAL(12,2) NOT NULL,
  amount DECIMAL(12,2) NOT NULL,
  sort_order INTEGER DEFAULT 0
);

CREATE INDEX idx_items_invoice ON invoice_items(invoice_id);
```

#### payment_links (Stripe Integration)
```sql
CREATE TABLE payment_links (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
  stripe_payment_link_id TEXT,
  stripe_checkout_url TEXT,
  stripe_session_id TEXT,
  amount DECIMAL(12,2) NOT NULL,
  currency TEXT DEFAULT 'USD',
  expires_at TIMESTAMPTZ,
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### email_templates
```sql
CREATE TABLE email_templates (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  subject TEXT NOT NULL,
  body TEXT NOT NULL,
  trigger_type TEXT CHECK (trigger_type IN ('7_day', '14_day', '30_day', 'custom')),
  is_active BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

#### invoice_history (Audit Log)
```sql
CREATE TABLE invoice_history (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  invoice_id UUID REFERENCES invoices(id) ON DELETE CASCADE,
  action TEXT NOT NULL,
  details JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

---

## 3. API Structure

### REST Endpoints

#### Authentication
```
POST   /api/auth/register     - Create new user account
POST   /api/auth/login        - Email/password login
POST   /api/auth/magic-link   - Send magic link
POST   /api/auth/logout       - End session
GET    /api/auth/me           - Get current user
```

#### Clients
```
GET    /api/clients           - List all clients (paginated)
POST   /api/clients           - Create new client
GET    /api/clients/:id       - Get client details
PUT    /api/clients/:id       - Update client
DELETE /api/clients/:id       - Delete client
```

#### Invoices
```
GET    /api/invoices          - List invoices (filters: status, date range, client)
POST   /api/invoices          - Create new invoice
GET    /api/invoices/:id      - Get invoice with items
PUT    /api/invoices/:id      - Update invoice
DELETE /api/invoices/:id      - Delete invoice
POST   /api/invoices/:id/send     - Mark as sent, trigger email
POST   /api/invoices/:id/mark-paid - Mark as paid
POST   /api/invoices/:id/apply-late-fee - Calculate and apply late fee
GET    /api/invoices/:id/pdf       - Generate PDF download
POST   /api/invoices/:id/payment-link - Create Stripe payment link
```

#### Dashboard
```
GET    /api/dashboard/summary     - Revenue stats, overdue counts
GET    /api/dashboard/overdue     - List overdue invoices
GET    /api/dashboard/revenue     - Revenue by period (chart data)
```

#### Settings
```
GET    /api/settings          - Get user settings
PUT    /api/settings          - Update business settings
GET    /api/settings/templates - Get email templates
PUT    /api/settings/templates/:id - Update template
```

#### Webhooks
```
POST   /api/webhooks/stripe   - Handle Stripe events (payment success/failure)
POST   /api/webhooks/resend   - Handle email events
```

### API Response Format

```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}
```

---

## 4. Core Component Breakdown

### Pages Structure

```
app/
├── (auth)/
│   ├── login/page.tsx
│   ├── register/page.tsx
│   └── magic-link/page.tsx
├── (dashboard)/
│   ├── layout.tsx
│   ├── page.tsx                    # Dashboard home
│   ├── invoices/
│   │   ├── page.tsx                # Invoice list
│   │   ├── [id]/page.tsx           # Invoice detail
│   │   ├── new/page.tsx            # Create invoice
│   │   └── [id]/edit/page.tsx      # Edit invoice
│   ├── clients/
│   │   ├── page.tsx                # Client list
│   │   ├── [id]/page.tsx           # Client detail
│   │   └── new/page.tsx            # Add client
│   ├── settings/
│   │   ├── page.tsx                # Business settings
│   │   ├── templates/page.tsx      # Email templates
│   │   └── integrations/page.tsx   # Stripe, etc.
│   └── reports/
│       └── page.tsx                # Revenue reports
├── api/
│   ├── invoices/
│   ├── clients/
│   ├── dashboard/
│   └── webhooks/
└── layout.tsx
```

### Key Components

#### Invoice Components
| Component | Purpose |
|-----------|---------|
| `InvoiceForm` | Main form with line items, client selection |
| `InvoiceLineItem` | Single line item row (description, qty, rate) |
| `InvoicePDF` | PDF template using @react-pdf/renderer |
| `InvoiceStatusBadge` | Visual status indicator (color-coded) |
| `InvoiceTimeline` | History of invoice events |

#### Dashboard Components
| Component | Purpose |
|-----------|---------|
| `DashboardStats` | Summary cards (total revenue, outstanding, overdue) |
| `RevenueChart` | Bar/line chart of revenue over time |
| `OverdueInvoiceList` | List of invoices past due date |
| `RecentActivity` | Feed of recent invoice events |

#### Client Components
| Component | Purpose |
|-----------|---------|
| `ClientForm` | Add/edit client details |
| `ClientCard` | Compact client info display |
| `ClientInvoiceHistory` | All invoices for a client |

#### Payment Components
| Component | Purpose |
|-----------|---------|
| `PaymentLinkButton` | Generate Stripe payment link |
| `PaymentStatusIndicator` | Visual payment state |
| `LateFeeCalculator` | Calculate late fees based on rules |

---

## 5. Key Features Implementation

### 5.1 Invoice Creation with PDF Export

```typescript
// PDF Generation using @react-pdf/renderer
import { Document, Page, Text, View, StyleSheet } from '@react-pdf/renderer';

const InvoicePDF = ({ invoice, business, client }) => (
  <Document>
    <Page size="A4" style={styles.page}>
      <View style={styles.header}>
        <Text>{business.business_name}</Text>
        <Text>INVOICE #{invoice.invoice_number}</Text>
      </View>
      <View style={styles.section}>
        <Text>Bill To:</Text>
        <Text>{client.name}</Text>
      </View>
      {/* Line items table */}
      {/* Totals section */}
    </Page>
  </Document>
);
```

**Flow:**
1. User creates invoice with line items
2. Save to database
3. On PDF download request, generate dynamic PDF
4. Stream to client browser

### 5.2 Payment Status Dashboard

Visual indicators by status:
| Status | Color | Icon |
|--------|-------|------|
| Draft | Gray | 📝 |
| Sent | Blue | 📤 |
| Viewed | Purple | 👁️ |
| Paid | Green | ✅ |
| Overdue | Red | ⚠️ |

**Dashboard Metrics:**
- Total Revenue (all time)
- Revenue This Month
- Outstanding Amount
- Overdue Count & Value
- Average Days to Payment

### 5.3 Automated Follow-Up Emails

**Template Triggers:**

```typescript
// Cron job runs daily at 9 AM
async function checkOverdueInvoices() {
  const today = new Date();
  
  // 7-day overdue
  const sevenDaysAgo = subDays(today, 7);
  const overdue7 = await getInvoicesOverdue(sevenDaysAgo);
  await sendFollowUp(overdue7, '7_day');
  
  // 14-day overdue
  const fourteenDaysAgo = subDays(today, 14);
  const overdue14 = await getInvoicesOverdue(fourteenDaysAgo);
  await sendFollowUp(overdue14, '14_day');
  
  // 30-day overdue
  const thirtyDaysAgo = subDays(today, 30);
  const overdue30 = await getInvoicesOverdue(thirtyDaysAgo);
  await sendFollowUp(overdue30, '30_day');
}
```

**Default Email Templates:**

*7-Day Reminder:*
> Subject: Friendly Reminder: Invoice #{number} is Due
> 
> Hi {client_name},
> 
> Just a quick reminder that Invoice #{invoice_number} for {amount} was due on {due_date}.
> 
> You can view and pay it here: {payment_link}
> 
> Thanks for your business!

*14-Day Follow-up:*
> Subject: Invoice #{number} - Payment Due
> 
> Hi {client_name},
> 
> Invoice #{invoice_number} ({amount}) was due 7 days ago. Please let us know if you have any questions or need the invoice resent.
> 
> Pay now: {payment_link}

*30-Day Final Notice:*
> Subject: Final Notice: Invoice #{number} - Action Required
> 
> Hi {client_name},
> 
> Invoice #{invoice_number} is now 30 days overdue. A late fee of {late_fee}% may apply.
> 
> Please contact us immediately to resolve this.
> 
> {payment_link}

### 5.4 Late Fee Calculator

```typescript
interface LateFeeConfig {
  type: 'percentage' | 'flat';
  percentage: number;  // e.g., 1.5%
  flatAmount: number;
  gracePeriodDays: number;
  compounding: 'daily' | 'monthly' | 'none';
}

function calculateLateFee(
  invoiceAmount: number,
  dueDate: Date,
  config: LateFeeConfig
): number {
  const today = new Date();
  const daysOverdue = differenceInDays(today, dueDate);
  
  if (daysOverdue <= config.gracePeriodDays) {
    return 0;
  }
  
  const effectiveDays = daysOverdue - config.gracePeriodDays;
  
  if (config.type === 'flat') {
    return config.flatAmount;
  }
  
  if (config.compounding === 'none') {
    return invoiceAmount * (config.percentage / 100);
  }
  
  if (config.compounding === 'daily') {
    const dailyRate = config.percentage / 100;
    return invoiceAmount * ((1 + dailyRate) ** effectiveDays - 1);
  }
  
  // monthly
  const monthsOverdue = Math.floor(effectiveDays / 30);
  return invoiceAmount * ((1 + config.percentage / 100) ** monthsOverdue - 1);
}
```

### 5.5 Stripe Payment Link Generation

```typescript
// Create Stripe Checkout session
import Stripe from 'stripe';
const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);

async function createPaymentLink(invoice: Invoice) {
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],
    line_items: [{
      price_data: {
        currency: invoice.currency.toLowerCase(),
        product_data: {
          name: `Invoice #${invoice.invoice_number}`,
          description: invoice.notes,
        },
        unit_amount: Math.round(invoice.total * 100),
      },
      quantity: 1,
    }],
    mode: 'payment',
    success_url: `${process.env.NEXT_PUBLIC_URL}/invoice/${invoice.id}/paid`,
    cancel_url: `${process.env.NEXT_PUBLIC_URL}/invoice/${invoice.id}`,
    metadata: {
      invoice_id: invoice.id,
      invoice_number: invoice.invoice_number,
    },
  });
  
  // Save payment link to database
  await savePaymentLink(invoice.id, session);
  
  return session.url;
}
```

**Webhook Handler:**
```typescript
// Handle successful payment
async function handleStripeWebhook(event: Stripe.Event) {
  if (event.type === 'checkout.session.completed') {
    const session = event.data.object as Stripe.Checkout.Session;
    const { invoice_id } = session.metadata;
    
    await updateInvoiceStatus(invoice_id, 'paid');
    await createInvoiceHistory(invoice_id, 'paid', { 
      stripe_session_id: session.id 
    });
  }
}
```

---

## 6. Development Roadmap

### MVP (Weeks 1-4)

**Week 1: Foundation**
- [ ] Project setup (Next.js, Supabase, Tailwind)
- [ ] Authentication flow (register, login, logout)
- [ ] Database schema setup in Supabase
- [ ] User settings (business info, logo)

**Week 2: Client Management**
- [ ] Client CRUD operations
- [ ] Client list with search/filter
- [ ] Client detail view with invoice history

**Week 3: Invoice Core**
- [ ] Invoice creation form with line items
- [ ] Invoice list with filters (status, date, client)
- [ ] Invoice detail view
- [ ] Edit/delete invoices

**Week 4: PDF & Payments**
- [ ] PDF generation and download
- [ ] Stripe checkout integration
- [ ] Payment status tracking
- [ ] Basic dashboard with stats

**MVP Deliverables:**
- User authentication
- Client management (CRUD)
- Invoice creation with line items
- PDF invoice export
- Basic Stripe payment links
- Dashboard with revenue summary

### v1.1 (Weeks 5-6)

**Week 5: Automation**
- [ ] Email template editor
- [ ] Automated follow-up scheduler (cron)
- [ ] Email sending via Resend

**Week 6: Late Fees & Refinements**
- [ ] Late fee calculator
- [ ] Apply late fees to overdue invoices
- [ ] Invoice history/audit log
- [ ] UI polish and bug fixes

**v1.1 Deliverables:**
- Automated email follow-ups (7/14/30 day)
- Late fee calculation
- Email template customization

### v2 Features (Weeks 7-12)

**Recurring Invoices**
- Recurring invoice templates
- Auto-generate invoices on schedule
- Subscription management

**Advanced Reporting**
- Revenue by period charts
- Client lifetime value
- Payment timing analytics
- Export to CSV/Excel

**Multi-Currency Support**
- Currency selection per invoice
- Exchange rate integration
- Multi-currency dashboards

**Client Portal**
- Client-facing invoice view
- Secure payment without login
- Invoice history for clients

**Team/Agency Features**
- Team member invitations
- Role-based access (view/edit/admin)
- Agency-level reporting

**Integrations**
- QuickBooks/Xero sync
- Zapier/Webhooks
- Time tracking integration

**Advanced Payments**
- Partial payments
- Payment plans
- Deposit requests
- Retainer management

---

## 7. Security Considerations

### Row Level Security (RLS)

```sql
-- Enable RLS
ALTER TABLE clients ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;

-- Clients: owner can only see their own
CREATE POLICY "Users can manage own clients"
  ON clients FOR ALL
  USING (auth.uid() = user_id);

-- Invoices: owner can only see their own
CREATE POLICY "Users can manage own invoices"
  ON invoices FOR ALL
  USING (auth.uid() = user_id);
```

### Additional Security
- API rate limiting
- Input validation with Zod
- XSS protection (React handles this)
- CSRF tokens (Supabase handles)
- Secure webhook signature verification

---

## 8. Development Phases Summary

| Phase | Features | Timeline |
|-------|----------|----------|
| **Setup** | Next.js, Supabase, Auth | Week 1 |
| **Clients** | CRUD, search, history | Week 2 |
| **Invoices** | Create, edit, list, PDF | Week 3 |
| **Payments** | Stripe, dashboard | Week 4 |
| **Automation** | Email follow-ups, late fees | Week 5-6 |
| **v2** | Recurring, reports, portal | Weeks 7-12 |

---

## 9. Recommended Development Tools

```json
{
  "devDependencies": {
    "typescript": "^5.0",
    "next": "^14.0",
    "@supabase/supabase-js": "^2.39",
    "@react-pdf/renderer": "^3.1",
    "stripe": "^14.0",
    "resend": "^2.0",
    "zod": "^3.22",
    "react-hook-form": "^7.49",
    "@tanstack/react-query": "^5.0",
    "zustand": "^4.4",
    "date-fns": "^2.30",
    "lucide-react": "^0.294"
  }
}
```

---

*Document Version: 1.0*  
*Generated for: RevenueClaw*  
*Stack: Next.js 14 + Supabase + Stripe*
